---
components: [clickhouse/setup_test_clickhouse.sh, config/rules/example.yaml, src/sentinel/rules/, src/sentinel/scheduler/, src/sentinel/sources/clickhouse.py, src/sentinel/handlers/clickhouse_check.py]
---
# Chapter 10: ClickHouse checks

**You will:** watch numbers inside a database, with rules that anyone can edit in a text file.
**Before this:** [chapter 8](08-storm-guard.md) (chapter 9 is not required).

> **Read this first: this chapter builds the phase 3 version.** It is cut from the ClickHouse checks as they were at
> tag `v0.4.0`. The trend rule `api_tps_drop` and its tests came in a later commit (`d80eb66`), so
> `git show 0965c69:<path>` has every file this chapter is cut from. The files exist in the real project's history:
> `git show v0.4.0:<path>` shows them at the tag. The commit `9d21ab8` removed them from `main`.
>
> **Phase 5 ([D24](../decisions/d24-data-em-anomalies.md)) removed all of it from `main`:** `config/rules/`,
> `src/sentinel/rules/`, `handlers/clickhouse_check.py`, `clickhouse/` and the test ClickHouse. It replaced them with:
> - a scheduler that finds settled batch days of the table `data_em` (`scheduler/batches.py`), and the jobs
>   `em_day`, `index_em_day` and `em_day_mail`;
> - `anomaly/`, where the product's own threshold rules are read from ClickHouse itself (`rules.py`,
>   `em_source.py`, `evaluate.py`, `repository.py`, `texts.py`);
> - new tables `source_batches`, `em_hourly`, `em_hourly_failures` and `anomalies` (migration `0004`; migration
>   `0003` closes the open incidents of the removed checks);
> - one summary email per day instead of one email per breach;
> - a rewritten `sources/clickhouse.py`: an HTTPS cluster with a fallback host, `readonly=1` and limits sent
>   with every query, and no test ClickHouse (tests use `FakeClickHouse` in `tests/helpers.py`).
>
> **Why the small version stays here.** It teaches the same ideas: a regular question, a threshold, and a breach
> that becomes an incident. You also need a ClickHouse to try things on, and the one you start in step 1 is
> that. [Chapter 16](16-data-agent.md), the data agent, uses this chapter's `test.tps` table. Where a sentence
> below is no longer true of the real project, the text says so. The last section lists what became of each file.

## The problem
All servers are green, yet the shop sells nothing: a payment provider stopped answering, and sales fell from 100
per second to 3. Zabbix watches *machines*. Nobody watches the *business numbers*, which sit in an analytics
database.

We need something that asks a question regularly ("how many transactions per second in the last 10 minutes?") and
warns when the answer is bad. **TPS** means transactions per second.

## The options
| Question | Options | We use |
|---|---|---|
| Who remembers the time? | `cron` on the host / a scheduler product / **our own tiny loop** | A loop that only adds jobs |
| Where do rules live? | In the code / in a database with a screen / **in a YAML file** | A file, reviewed and versioned in Git |
| What is "unusual"? | Machine learning / **a threshold, or a comparison of two time windows** | Both are one `SELECT`: easy to understand and explain |

**ClickHouse** is a database made for analysing very large tables quickly. In this chapter it is not *our* storage;
it stands in for the company's data.

## Why this one
- **The project recorded:** the proposal gives ClickHouse as an example of data to watch. The scheduler never runs
  checks itself; it only queues them ([design](../architecture/design.md#parts)). The proposal also asks for
  trends, and the project found that a rule query can compare two windows, so a trend rule needed no new code
  (commit `d80eb66`). Smarter detection is a [later feature](../development/backlog/later-features.md).
- **In general:** because the scheduler only adds jobs, a slow query cannot delay the clock, and a failed check is
  retried by the queue you already have.

## Build it
### Step 1: a test ClickHouse with a read-only user
```bash
uv add clickhouse-connect pyyaml
uv add --dev types-pyyaml
echo "SENTINEL_CLICKHOUSE_PASSWORD=$(openssl rand -hex 16)" >> .env
mkdir -p clickhouse config/rules src/sentinel/rules src/sentinel/scheduler src/sentinel/sources
```

The real project started its test ClickHouse with a script, not from `compose.yaml`
([D16](../decisions/d16-clickhouse-testenv.md), since superseded by D24). The script joins the compose network under the name `clickhouse`,
so our containers reach it as `http://clickhouse:8123`.

```bash
# file: clickhouse/setup_test_clickhouse.sh
#!/bin/bash
# Test ClickHouse in a container from the official ClickHouse image.
#
#   clickhouse/setup_test_clickhouse.sh                 start or create, configure (idempotent)
#   clickhouse/setup_test_clickhouse.sh --seed normal   + replace test.tps with 30 min at ~100 TPS
#   clickhouse/setup_test_clickhouse.sh --seed breach   + same, but the last 10 min at ~5 TPS
#   clickhouse/setup_test_clickhouse.sh --stop          stop the container (test only; shared host)
#
# The container joins the compose network as "clickhouse" for the worker.
# The password of the read-only user comes from .env (SENTINEL_CLICKHOUSE_PASSWORD) and is
# never printed.
set -euo pipefail
cd "$(dirname "$0")/.."

NAME=sentinel-clickhouse-test
IMAGE=clickhouse/clickhouse-server:26.11
NETWORK=sentinel_default
changes=()

if [ "${1:-}" = "--stop" ]; then
    docker stop "$NAME" >/dev/null && echo "stopped $NAME"
    exit 0
fi

PASSWORD=$( (grep -E '^SENTINEL_CLICKHOUSE_PASSWORD=' .env || true) | head -1 | cut -d= -f2-)
# .env may quote the value; pydantic-settings strips the quotes, so strip them here too.
PASSWORD=${PASSWORD#[\"\']}
PASSWORD=${PASSWORD%[\"\']}
[ -n "$PASSWORD" ] || { echo "SENTINEL_CLICKHOUSE_PASSWORD missing from .env" >&2; exit 1; }

in_ct() { docker exec -i "$NAME" bash -c "$1"; }

# 1. Container
if ! docker container inspect "$NAME" >/dev/null 2>&1; then
    docker network inspect "$NETWORK" >/dev/null 2>&1 \
        || { echo "network $NETWORK missing: start the core profile first" >&2; exit 1; }
    docker run -d --name "$NAME" --hostname clickhouse-test \
        --network "$NETWORK" --network-alias clickhouse \
        -p 127.0.0.1:8123:8123 -v sentinel-clickhouse-data:/var/lib/clickhouse \
        "$IMAGE" >/dev/null
    changes+=("container created")
elif [ "$(docker container inspect -f '{{.State.Running}}' "$NAME")" != true ]; then
    docker start "$NAME" >/dev/null
    changes+=("container started")
fi
for _ in $(seq 1 60); do
    in_ct 'clickhouse-client --query "SELECT 1" >/dev/null 2>&1' && break
    sleep 1
done

# 2. (The real script installs ClickHouse here; the official image already has it.)

# 3. Config: "default" only from inside the container;
#    sentinel_ro with SELECT on test.* only and profile sentinel_readonly. A readonly = 1
#    user cannot change any setting per query, so the query limits live in the profile,
#    where the server enforces them: 10 s per query, 10000 result rows (the client
#    library reads ~2000 rows of system.settings when it connects; the app itself
#    accepts only one row).
HASH=$(printf '%s' "$PASSWORD" | sha256sum | cut -d' ' -f1)
put_file() {  # put_file <path in container> ; content on stdin
    local want; want=$(cat)
    if [ "$(in_ct "cat $1 2>/dev/null" || true)" != "$want" ]; then
        printf '%s\n' "$want" | in_ct "cat > $1"
        changes+=("wrote $1")
    fi
}
in_ct 'mkdir -p /etc/clickhouse-server/users.d'
put_file /etc/clickhouse-server/users.d/sentinel.xml <<XML
<clickhouse>
    <profiles>
        <sentinel_readonly>
            <readonly>1</readonly>
            <max_execution_time>10</max_execution_time>
            <max_result_rows>10000</max_result_rows>
            <result_overflow_mode>throw</result_overflow_mode>
        </sentinel_readonly>
    </profiles>
    <users>
        <default>
            <networks replace="replace"><ip>::1</ip><ip>127.0.0.1</ip></networks>
        </default>
        <sentinel_ro>
            <password_sha256_hex>$HASH</password_sha256_hex>
            <networks><ip>::/0</ip></networks>
            <profile>sentinel_readonly</profile>
            <quota>default</quota>
            <grants><query>GRANT SELECT ON test.*</query></grants>
        </sentinel_ro>
    </users>
</clickhouse>
XML
in_ct 'chown clickhouse: /etc/clickhouse-server/users.d/sentinel.xml'

# 4. Database and table (the admin user "default" works only inside the container)
q() { in_ct "clickhouse-client --query \"$1\""; }
if [ "$(q "EXISTS TABLE test.tps")" != 1 ]; then
    q "CREATE DATABASE IF NOT EXISTS test"
    q "CREATE TABLE IF NOT EXISTS test.tps (ts DateTime, service LowCardinality(String), tps Float64) ENGINE = MergeTree ORDER BY (service, ts)"
    changes+=("table test.tps created")
fi

# 5. Seed
case "${1:-}" in
    --seed)
        mode=${2:-}
        case "$mode" in
            normal) recent=100 ;;
            breach) recent=5 ;;
            *) echo "--seed normal|breach" >&2; exit 2 ;;
        esac
        q "TRUNCATE TABLE test.tps"
        # One row per 10 s for 30 minutes, services api and batch; jitter +-3 TPS.
        q "INSERT INTO test.tps SELECT now() - toIntervalSecond(number * 10) AS ts, s AS service,
             if(s = 'api' AND number < 60, $recent, 100) + (rand() % 7) - 3 AS tps
           FROM numbers(180) ARRAY JOIN ['api', 'batch'] AS s"
        changes+=("seeded $mode")
        ;;
esac

if [ ${#changes[@]} -eq 0 ]; then echo "no changes"; else printf 'changes:\n'; printf -- '- %s\n' "${changes[@]}"; fi
```

Make it runnable: `chmod +x clickhouse/setup_test_clickhouse.sh`. (The `# file:` line sits above `#!/bin/bash` only
on this page; in your file, `#!/bin/bash` must be the first line. Or run it as `bash clickhouse/...`.)

What the script does, in order:
- **Reads the password** from `.env` without printing it. It strips quotes the same way our settings do, and stops
  with a clear message when the password is missing.
- **Starts the container** on the compose network `sentinel_default` (compose names it after `name: sentinel`), so
  the core profile must be up first.
- **Creates `sentinel_ro`**, a user that may only `SELECT` from the `test` database, for at most 10 seconds per
  query. The password is stored as a SHA-256 hash, never as plain text. If our code has a bug, or someone writes a
  harmful rule, the *database* says no. Never rely on your own code alone to be careful. This is the idea of
  **least privilege**.
- **Creates `test.tps`**: one row per 10 seconds, per service, with that moment's TPS.
- **`--seed`** fills 30 minutes of data for the services `api` and `batch`. With `breach`, the last 10 minutes of
  `api` drop to about 5 TPS.

Running it twice changes nothing and prints `no changes`. A script with that property is **idempotent**.

**What we changed from the real script.** The real script starts the in-house image
`clickhouse-testenv:almalinux9-systemd` (AlmaLinux 9 with systemd, [D16](../decisions/d16-clickhouse-testenv.md)),
which needs `--cgroupns=host` and a cgroup mount. ClickHouse is not in that image, so the real script installs it
from the official RPM repository, writes a `config.d/sentinel-listen.xml` so the server listens on every interface,
and enables and starts it with `systemctl`. We use the official image instead: anyone can download it, ClickHouse
is already in it, and it listens on every interface already. Ours publishes port 8123 on your own computer only (`127.0.0.1`). The real script
was later changed to `0.0.0.0` (see [chapter 3](03-docker-and-database.md)). *Unverified:* we have not run this version. The `26.11` tag exists on Docker Hub (checked 2026-12-17). That ClickHouse picks up
a new file in `users.d/` without a restart, and how the official image limits the `default` user, are from
ClickHouse's documentation, not tested here. If `sentinel_ro` is refused right after the first run,
`docker restart sentinel-clickhouse-test` once.

Add the settings. The password is optional (`None`), so the program still starts where there is no ClickHouse:

```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    # Phase 3: database checks and incident memory
    rules_file: str = "config/rules/example.yaml"
    clickhouse_url: str = "http://clickhouse:8123"
    clickhouse_user: str = "sentinel_ro"
    clickhouse_password: SecretStr | None = None
    clickhouse_timeout_s: float = 15
```

Then regenerate the template: `uv run sentinel settings --example > .env.example`.

### Step 2: rules in a file
```yaml
# file: config/rules/example.yaml
# Threshold rules for ClickHouse checks. Each query runs as the read-only user and
# must return one number. The scheduler queues a check every interval_s (min 60).
# comparison: lt, le, gt, ge (value <comparison> threshold means a breach).
rules:
  - id: api_tps_low
    description: Average TPS of service api over the last 10 minutes is below 20
    query: >-
      SELECT avg(tps) FROM test.tps
      WHERE service = 'api' AND ts > now() - INTERVAL 10 MINUTE
    interval_s: 60
    comparison: lt
    threshold: 20
    severity: high
    subject: api

  # A trend rule: the last 10 minutes compared with the 20 minutes before them.
  # Fires when TPS falls to less than half of its recent level, whatever that level is.
  - id: api_tps_drop
    description: TPS of service api fell below half of its level in the 20 minutes before
    query: >-
      SELECT avgIf(tps, ts > now() - INTERVAL 10 MINUTE)
        / nullIf(avgIf(tps, ts <= now() - INTERVAL 10 MINUTE AND ts > now() - INTERVAL 30 MINUTE), 0)
      FROM test.tps WHERE service = 'api'
    interval_s: 60
    comparison: lt
    threshold: 0.5
    severity: high
    subject: api
```

Two kinds of rule, same format:
- **`api_tps_low`** is a fixed **threshold**: below 20 is bad.
- **`api_tps_drop`** is a **trend**: it divides the last 10 minutes by the 20 minutes before. 0.5 means "fell to
  half". `avgIf(x, condition)` is ClickHouse's average of only the rows that meet the condition, and
  `nullIf(..., 0)` turns a zero into "no value", so the division never divides by zero. A shop that normally sells
  10 per second and one that sells 10,000 both trigger it when sales halve.

`>-` is YAML for "the indented lines below are one text, joined by spaces".

The loader checks every rule before the scheduler uses it:

```python
# file: src/sentinel/rules/__init__.py
"""Threshold rules for database checks (phase 3): rule files and their evaluation."""
```

```python
# file: src/sentinel/rules/loader.py
"""Load and check rule files (YAML).

A rule file holds `rules:`, a list of rules. Each query must be one SELECT (or
WITH ... SELECT) statement that returns one number; it runs as the read-only
ClickHouse user, so the database also refuses any write. Comments and a second
statement are refused here, because they could hide one.
"""

import re
from dataclasses import dataclass
from pathlib import Path
from typing import Any, Literal

import yaml
from pydantic import BaseModel, ConfigDict, Field, ValidationError, field_validator

from sentinel.receiver.schemas import Severity, SeverityField

Comparison = Literal["lt", "le", "gt", "ge"]
MIN_INTERVAL_S = 60
_FIRST_WORD = re.compile(r"^\s*(\w+)")


class RuleError(ValueError):
    """A rule file that cannot be used; the message names the rule and the reason."""


@dataclass(frozen=True)
class Rule:
    id: str
    description: str
    query: str
    interval_s: int
    comparison: Comparison
    threshold: float
    severity: Severity
    subject: str


def check_query(query: str) -> str:
    """Return the query without a trailing semicolon, or raise RuleError."""
    text = query.strip()
    if text.endswith(";"):
        text = text[:-1].rstrip()
    first = _FIRST_WORD.match(text)
    if first is None or first.group(1).upper() not in ("SELECT", "WITH"):
        raise RuleError("query must be a single SELECT statement")
    if ";" in text:
        raise RuleError("query must be a single statement (no ';')")
    if "--" in text or "/*" in text or "#" in text:
        raise RuleError("query must not contain comments")
    return text


class _RuleSpec(BaseModel):
    model_config = ConfigDict(extra="forbid")

    # id and subject end up in incident keys (255 characters with a timestamp).
    id: str = Field(pattern=r"^[a-z0-9_-]{1,64}$")
    description: str = Field(min_length=1, max_length=512)
    query: str
    interval_s: int = Field(ge=MIN_INTERVAL_S)
    comparison: Comparison
    threshold: float
    severity: SeverityField
    subject: str = Field(min_length=1, max_length=120)

    @field_validator("query", mode="before")
    @classmethod
    def _one_select(cls, value: Any) -> str:
        return check_query(value if isinstance(value, str) else "")


def load_rules(path: Path) -> list[Rule]:
    try:
        data: Any = yaml.safe_load(path.read_text())
    except (OSError, yaml.YAMLError) as exc:
        raise RuleError(f"{path}: cannot read rules: {exc}") from None
    items = data.get("rules") if isinstance(data, dict) else None
    if not isinstance(items, list):
        raise RuleError(f"{path}: expected a 'rules:' list")
    rules: list[Rule] = []
    seen: set[str] = set()
    for n, item in enumerate(items, start=1):
        try:
            spec = _RuleSpec.model_validate(item)
        except ValidationError as exc:
            reasons = "; ".join(
                f"{'.'.join(str(p) for p in e['loc']) or 'rule'}: {e['msg']}"
                for e in exc.errors(include_url=False)
            )
            raise RuleError(f"{path}: rule {n}: {reasons}") from None
        if spec.id in seen:
            raise RuleError(f"{path}: duplicate rule id {spec.id!r}")
        seen.add(spec.id)
        rules.append(Rule(**spec.model_dump()))
    return rules
```

How it fits together:
- **`_RuleSpec`** is the strict checker: pydantic tests every field, and `extra="forbid"` refuses a misspelt key
  such as `treshold` instead of silently ignoring it. `SeverityField` is the same severity parser the receiver uses
  (chapter 5), so `high`, `High` and `4` all work.
- **`Rule`** is the plain, frozen result the rest of the program uses.
- **`check_query`** accepts one `SELECT` (or `WITH ... SELECT`). It refuses a second statement after `;`, and it
  refuses comments, because `--` or `/* */` could hide one. The read-only user is the real wall; this check is the
  early, friendly error.
- **`safe_load`** matters: plain YAML loading can create arbitrary Python objects from a file.
- Every error names the file, the rule number and the reason, such as `rule 2: interval_s: Input should be greater
  than or equal to 60`.

The comparison itself has its own small file, with no outside calls, so it is easy to test:

```python
# file: src/sentinel/rules/evaluate.py
"""Threshold comparison. No outside calls."""

import logging

from sentinel.rules.loader import Rule

log = logging.getLogger(__name__)


def breached(value: float | None, rule: Rule) -> bool:
    """Whether `value` breaks the rule. No value (no rows) is not a breach."""
    if value is None:
        log.warning("rule returned no value; not a breach", extra={"rule_id": rule.id})
        return False
    match rule.comparison:
        case "lt":
            return value < rule.threshold
        case "le":
            return value <= rule.threshold
        case "gt":
            return value > rule.threshold
        case "ge":
            return value >= rule.threshold
```

### Step 3: the clock
```python
# file: src/sentinel/scheduler/__init__.py
"""Scheduler: queues a check job for each rule when it is due. Never runs checks itself."""
```

```python
# file: src/sentinel/scheduler/main.py
"""The scheduler loop.

Every rule has fixed slots of interval_s seconds (epoch seconds // interval_s). One
clickhouse_check job per rule and slot, by dedup key check:<rule_id>:<slot>, so a
restart or a second scheduler never queues the same check twice. The rule file is
reloaded when it changes; a broken file keeps the last good rules and logs an error.
"""

import logging
import threading
from datetime import UTC, datetime
from pathlib import Path

from sqlalchemy.engine import Engine
from sqlalchemy.exc import SQLAlchemyError

from sentinel.queue.repository import enqueue
from sentinel.rules.loader import Rule, RuleError, load_rules
from sentinel.settings import Settings

log = logging.getLogger(__name__)
TICK_S = 5.0
LANE = "checks"


def schedule_due(engine: Engine, rules: list[Rule], now: datetime) -> int:
    """Queue this slot's check for every rule. Returns how many jobs were new."""
    created = 0
    with engine.begin() as conn:
        for rule in rules:
            slot = int(now.timestamp()) // rule.interval_s
            result = enqueue(
                conn,
                "clickhouse_check",
                LANE,
                {"rule_id": rule.id},
                dedup_key=f"check:{rule.id}:{slot}",
            )
            created += int(result.created)
    return created


class _RuleFile:
    def __init__(self, path: Path) -> None:
        self.path = path
        self.mtime = path.stat().st_mtime
        self.rules = load_rules(path)  # a broken file at start stops the scheduler

    def current(self) -> list[Rule]:
        try:
            mtime = self.path.stat().st_mtime
            if mtime != self.mtime:
                self.rules = load_rules(self.path)
                self.mtime = mtime
                log.info("rules reloaded", extra={"count": len(self.rules)})
        except (OSError, RuleError) as exc:
            log.error(
                "rule file unusable; keeping the last good rules",
                extra={"error": str(exc)},
            )
        return self.rules


def run(engine: Engine, settings: Settings, stop: threading.Event) -> None:
    rules = _RuleFile(Path(settings.rules_file))
    log.info("scheduler started", extra={"rules": [r.id for r in rules.rules]})
    while not stop.is_set():
        try:
            created = schedule_due(engine, rules.current(), datetime.now(UTC))
            if created:
                log.info("checks queued", extra={"count": created})
        except SQLAlchemyError:
            log.exception("database error; retrying shortly")
        stop.wait(TICK_S)
    log.info("scheduler stopped")
```

It looks every 5 seconds, yet each rule runs once a minute:
- **The slot.** `int(now.timestamp()) // rule.interval_s` is the number of whole minutes since 1970 (for
  `interval_s: 60`). It changes only once per interval.
- **The dedup key.** `check:api_tps_low:<slot>` is the same for the whole minute, and the queue's `enqueue`
  (chapter 4) drops a job whose `dedup_key` already exists. `result.created` says whether the job was new. Even two
  schedulers by mistake, or a restart in the middle of a minute, queue each check once.
- **Reloading.** `_RuleFile` looks at the file's change time (`st_mtime`) on every tick and reads it again only when
  it changed. A broken file at start stops the scheduler, so you see the mistake at once. A broken file later is
  logged and the last good rules keep running, so a typo does not switch off every check.
- **`stop.wait(TICK_S)`** sleeps 5 seconds, but wakes at once when the stop signal comes, as the worker does
  (chapter 6).

### Step 4: ask, compare, decide
```python
# file: src/sentinel/sources/__init__.py
"""Read-only clients for data sources (ClickHouse, Zabbix API)."""
```

```python
# file: src/sentinel/sources/clickhouse.py
"""Read-only ClickHouse client for rule checks.

The account is read-only on the server (profile readonly = 1, SELECT on the watched
tables only), and the query limits live in that profile: max_execution_time 10 s and
max_result_rows. A readonly = 1 user cannot change settings per query, so nothing is
sent with the query. This module checks the result's shape: one row, one number.
"""

import math
from decimal import Decimal
from typing import Any, Protocol
from urllib.parse import urlsplit

import clickhouse_connect

from sentinel.settings import Settings


class SourceError(Exception):
    """The source could not answer; the job is retried. Never holds a password."""


class QueryClient(Protocol):
    def query(self, query: str) -> Any: ...


def make_client(settings: Settings) -> QueryClient:
    if settings.clickhouse_password is None:
        raise SourceError("ClickHouse not configured (SENTINEL_CLICKHOUSE_PASSWORD)")
    url = urlsplit(settings.clickhouse_url)
    try:
        return clickhouse_connect.get_client(
            host=url.hostname or "localhost",
            port=url.port or (8443 if url.scheme == "https" else 8123),
            secure=url.scheme == "https",
            username=settings.clickhouse_user,
            password=settings.clickhouse_password.get_secret_value(),
            connect_timeout=settings.clickhouse_timeout_s,
            send_receive_timeout=settings.clickhouse_timeout_s,
        )
    except Exception as exc:  # noqa: BLE001 - any client failure is a source failure
        raise SourceError(f"ClickHouse connect failed: {type(exc).__name__}") from None


def query_value(client: QueryClient, sql: str) -> float | None:
    """The single number `sql` returns; None for no rows, NULL or NaN (avg of no rows)."""
    try:
        rows = client.query(sql).result_rows
    except Exception as exc:  # noqa: BLE001 - any client failure is a source failure
        raise SourceError(
            f"ClickHouse query failed: {type(exc).__name__}: {exc}"
        ) from None
    if not rows:
        return None
    if len(rows) != 1 or len(rows[0]) != 1:
        raise SourceError("rule query must return one row with one column")
    value = rows[0][0]
    if value is None:
        return None
    if isinstance(value, bool) or not isinstance(value, int | float | Decimal):
        raise SourceError(f"rule query returned {type(value).__name__}, not a number")
    number = float(value)
    return None if math.isnan(number) else number
```

Points to notice:
- **`SourceError`** makes the job fail, so the queue retries it later with backoff (chapter 4). The connect error
  message carries only the error's type name, never the password.
- **`QueryClient`** is a `Protocol`: "anything with a `query` method". Tests pass a fake with that one method, and no
  ClickHouse is needed.
- **Three kinds of "no answer"** all become `None`: no rows, `NULL`, and `NaN` ("not a number", which is what
  `avg` of no rows gives). `None` means "nothing to judge", never "zero".
- **`Decimal`** is accepted because ClickHouse may return exact decimal numbers. `bool` is refused even though Python
  counts `True` as the number 1.

Now the handler that ties it together:

```python
# file: src/sentinel/handlers/clickhouse_check.py
"""clickhouse_check jobs: run one rule, open or resolve its incident.

Same incident rules as events (handlers/incident_flow.py): an open incident is not
opened twice, a breach soon after a recovery reopens the last incident (flapping),
emails go through notify_email. No value (no rows, NULL, NaN) changes nothing.
"""

import logging
from datetime import UTC, datetime
from pathlib import Path
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.incident_flow import apply_problem, apply_recovery
from sentinel.incidents import repository as incidents
from sentinel.rules.evaluate import breached
from sentinel.rules.loader import load_rules
from sentinel.sources.clickhouse import make_client, query_value

log = logging.getLogger(__name__)
SOURCE = "clickhouse"


def handle_clickhouse_check(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    rule_id = str(payload["rule_id"])
    rule = {r.id: r for r in load_rules(Path(ctx.settings.rules_file))}.get(rule_id)
    if rule is None:
        log.warning("rule no longer exists; check skipped", extra={"rule_id": rule_id})
        return
    value = query_value(make_client(ctx.settings), rule.query)
    trigger_key = f"clickhouse:{rule.id}:{rule.subject}"
    latest = incidents.latest_by_trigger_key(ctx.conn, trigger_key)
    is_open = latest is not None and latest.status == "problem"
    now = datetime.now(UTC)
    log.info(
        "rule checked",
        extra={"rule_id": rule.id, "value": value, "open": is_open},
    )
    if value is None:
        return
    detail = {
        "rule_id": rule.id,
        "value": value,
        "comparison": rule.comparison,
        "threshold": rule.threshold,
    }
    if breached(value, rule):
        if is_open:
            return
        source_key = f"{trigger_key}:{now.isoformat()}"
        apply_problem(
            ctx,
            source=SOURCE,
            source_key=source_key,
            trigger_key=trigger_key,
            event_ref=source_key,
            severity=rule.severity,
            subject=rule.subject,
            title=rule.description,
            at=now,
            detail=detail,
        )
    elif is_open and latest is not None:
        apply_recovery(
            ctx,
            source=SOURCE,
            severity=rule.severity,
            subject=rule.subject,
            title=rule.description,
            source_key=latest.source_key,
            trigger_key=trigger_key,
            event_ref=latest.source_key,
            at=now,
            detail_update={"recovery_value": value},
        )
```

How a check becomes an incident:
- **The rule is read again** from the file for every job, so a rule edited after the job was queued uses its new
  query. A rule deleted in the meantime is skipped, and the job still finishes.
- **The trigger key** `clickhouse:api_tps_low:api` plays the role Zabbix's trigger id plays in chapter 9: "this
  check, on this subject". The `clickhouse:` prefix keeps it apart from other sources.
- **A breach** opens an incident only when none is open. ClickHouse has no event id, so the handler makes one: the
  trigger key plus the time (`source_key`).
- **A healthy value** resolves the open incident, using that incident's own `source_key`. A healthy value with
  nothing open does nothing.
- **No value** changes nothing: late data must not open *or* close an incident.

This is the reward for good structure: incidents, flapping, emails and the storm guard all work for ClickHouse with
**no new code**, because the check ends in the same `apply_problem` and `apply_recovery` as a Zabbix event (chapters
6-8). The email already shows the number: the real `render_email` (chapter 7) prints `Value: ...` when the
incident's detail has a `value`.

One limit of this version: renaming or deleting a rule leaves an incident it opened open, because nothing checks
it any more. Resolve it by hand; there is no tool for it. The real project met this at its largest: when phase 5
removed the checks, migration `0003` closed every incident they had left open.

Register it. This is the whole `registry.py`; only the `clickhouse_check` lines are new:

```python
# file: src/sentinel/worker/registry.py
"""Job type to handler. Each lane has its own worker process (see compose.yaml)."""

from collections.abc import Callable
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.clickhouse_check import handle_clickhouse_check
from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.notify_email import handle_notify_digest, handle_notify_email
from sentinel.handlers.zabbix_event import handle_zabbix_event

Handler = Callable[[HandlerContext, dict[str, Any]], None]

HANDLERS: dict[str, Handler] = {
    "zabbix_event": handle_zabbix_event,
    "generic_event": handle_generic_event,
    "notify_email": handle_notify_email,
    "notify_digest": handle_notify_digest,
    "clickhouse_check": handle_clickhouse_check,
}
```

Chapter 11 adds one more line and gives the final file of the Mini Sentinel. The real `main` has since dropped
the `clickhouse_check` line and added `em_day`, `index_em_day` and `em_day_mail` instead.

### Step 5: the command and the containers
```python
# add to: src/sentinel/cli.py (after the worker command)
@app.command()
def scheduler() -> None:
    """Queue rule checks when they are due, until SIGTERM."""
    import signal
    import threading

    from sentinel.db.engine import make_engine
    from sentinel.log import configure_logging
    from sentinel.scheduler.main import run
    from sentinel.settings import get_settings

    configure_logging()
    settings = get_settings()
    stop = threading.Event()
    signal.signal(signal.SIGTERM, lambda *_: stop.set())
    signal.signal(signal.SIGINT, lambda *_: stop.set())
    run(make_engine(settings.db_url.get_secret_value()), settings, stop)
```

It is built like the `worker` command from chapter 6: logging, settings, a stop event that `SIGTERM` (sent by
`docker compose stop`) and `Ctrl+C` set, then the loop.

```yaml
# add to: compose.yaml (under services, after worker-alerts)
  # --- Phase 3: rule checks. Rules are mounted, so editing them needs no rebuild. ---
  scheduler:
    <<: *app
    profiles: [checks]
    command: ["scheduler"]
    restart: unless-stopped
    volumes:
      - ./config/rules:/app/config/rules:ro

  worker-checks:
    <<: *app
    profiles: [checks]
    command: ["worker", "--lanes", "checks"]
    restart: unless-stopped
    stop_grace_period: 30s
    volumes:
      - ./config/rules:/app/config/rules:ro
```

- **The `checks` lane gets its own worker.** A slow ClickHouse query then never delays an email on the `alerts`
  lane.
- **The rules folder is mounted read-only** (`:ro`) over the copy inside the image, so you can edit a rule without a
  rebuild, and the containers cannot change it.
- **Both containers need MariaDB.** That is why the `mariadb` service in chapter 3 already lists the `checks`
  profile: `profiles: [core, tools, checks, chat]`.

## Check it works
Start the core containers and the test mailbox, then ClickHouse with healthy data:

```bash
docker compose --profile core --profile mail-test up -d --build
./clickhouse/setup_test_clickhouse.sh --seed normal
docker compose --profile core --profile checks up -d --build scheduler worker-checks
docker compose logs -f worker-checks
```

Every minute you should see `rule checked` twice, once per rule, with a value near 100 for `api_tps_low` and near
1.0 for `api_tps_drop`. Nothing is open. Press `Ctrl+C` to stop following the log. Now sales collapse:

```bash
./clickhouse/setup_test_clickhouse.sh --seed breach
```

Both rules see it: the average is about 5 (below 20), and 5 against 100 before is far below half. Within about a
minute, **two** warnings arrive in Mailpit (<http://localhost:8025>), one per rule. Then the healthy data again:

```bash
./clickhouse/setup_test_clickhouse.sh --seed normal
```

Two "RESOLVED" replies follow. *Unverified* for this tutorial's version; the real project recorded the threshold
rule's email 27 s after seeding a breach, and the trend rule's 16 s after
([metrics-monitoring.md](../concepts/metrics-monitoring.md#seen-working-on-the-testbed)).

Now prove that the read-only user really is read-only. This reads the password from `.env` without printing it,
and talks to ClickHouse over HTTP:

```bash
PW=$(grep '^SENTINEL_CLICKHOUSE_PASSWORD=' .env | cut -d= -f2-)
curl -s -u "sentinel_ro:$PW" http://127.0.0.1:8123/ --data-binary 'SELECT count() FROM test.tps'
curl -s -u "sentinel_ro:$PW" http://127.0.0.1:8123/ --data-binary 'DROP TABLE test.tps'
unset PW
```

The first prints 360 (180 rows for each of two services). The second must be refused. *Unverified:* the exact
error text; `sentinel_ro` has no right to drop anything, so expect a message about privileges or readonly mode.
You can also see the first lesson below for yourself: `SELECT 1 SETTINGS max_execution_time = 100` (a query that
tries to raise its own time limit) should be refused too.

Add the tests. This is the real `tests/unit/test_rules.py` as it was before phase 5, trimmed: the real file also
tested `WITH` queries, a trailing `;`, a too-short interval, bad field values, a missing file, and every comparison.

```python
# file: tests/unit/test_rules.py
"""Rule files: loading, checks, threshold evaluation (no services)."""

from pathlib import Path

import pytest

from sentinel.receiver.schemas import Severity
from sentinel.rules.evaluate import breached
from sentinel.rules.loader import Rule, RuleError, load_rules

ROOT = Path(__file__).resolve().parent.parent.parent
EXAMPLE = ROOT / "config" / "rules" / "example.yaml"

GOOD = """
rules:
  - id: api_tps_low
    description: API TPS low
    query: SELECT avg(tps) FROM test.tps WHERE service = 'api'
    interval_s: 60
    comparison: lt
    threshold: 20
    severity: high
    subject: api
"""


def write(tmp_path, text: str) -> Path:
    p = tmp_path / "rules.yaml"
    p.write_text(text)
    return p


def rule(**over) -> Rule:
    base = {
        "id": "r",
        "description": "d",
        "query": "SELECT 1",
        "interval_s": 60,
        "comparison": "lt",
        "threshold": 20.0,
        "severity": Severity.HIGH,
        "subject": "api",
    }
    return Rule(**{**base, **over})


def test_example_rule_loads():
    r = load_rules(EXAMPLE)[0]
    assert r.id == "api_tps_low" and r.comparison == "lt" and r.threshold == 20
    assert r.severity is Severity.HIGH and r.interval_s == 60 and r.subject == "api"
    assert "10 MINUTE" in r.query.upper()


@pytest.mark.parametrize(
    "query",
    [
        "INSERT INTO test.tps VALUES (now(), 'x', 1)",
        "ALTER TABLE test.tps DELETE WHERE 1",
        "DROP TABLE test.tps",
        "SYSTEM SHUTDOWN",
        "",
    ],
)
def test_non_select_rejected(tmp_path, query):
    with pytest.raises(RuleError, match="SELECT"):
        load_rules(
            write(
                tmp_path,
                GOOD.replace(
                    "SELECT avg(tps) FROM test.tps WHERE service = 'api'", query
                ),
            )
        )


@pytest.mark.parametrize(
    "query",
    [
        "SELECT 1; DROP TABLE test.tps",
        "SELECT 1; SELECT 2",
        "SELECT 1 -- comment",
        "SELECT /* x */ 1",
    ],
)
def test_multi_statement_rejected(tmp_path, query):
    with pytest.raises(RuleError):
        load_rules(
            write(
                tmp_path,
                GOOD.replace(
                    "SELECT avg(tps) FROM test.tps WHERE service = 'api'", query
                ),
            )
        )


def test_duplicate_ids_rejected(tmp_path):
    body = GOOD.split("rules:\n", 1)[1]
    with pytest.raises(RuleError, match="duplicate"):
        load_rules(write(tmp_path, "rules:\n" + body + body))


def test_comparisons():
    assert breached(19.9, rule(comparison="lt", threshold=20)) is True
    assert breached(20, rule(comparison="lt", threshold=20)) is False
    assert breached(20, rule(comparison="le", threshold=20)) is True


def test_no_rows_is_not_breach(caplog):
    assert breached(None, rule()) is False
    assert "no value" in caplog.text


def test_example_rules_load():
    from pathlib import Path

    from sentinel.rules.loader import load_rules

    rules = load_rules(Path("config/rules/example.yaml"))
    assert [r.id for r in rules] == ["api_tps_low", "api_tps_drop"]
```

And the real `tests/integration/test_checks_flow.py` of that time, trimmed. It needs MariaDB (the `engine` fixture from
chapter 3) but no ClickHouse: a fake client answers instead. It uses `make_ctx`, `make_settings`, `FakeMailer` and
`queued` from `tests/helpers.py` (chapters 6 and 7). The real file also sends the email through the worker (with the
`drain` helper from `tests/integration/test_alert_flow.py`, built in chapters 6 and 7; left out here to keep
the file short), and tests more value shapes, a
repeated breach, "no value", a healthy value with nothing open, a ClickHouse error and an unknown rule.

```python
# file: tests/integration/test_checks_flow.py
"""ClickHouse checks: fake ClickHouse breach to incident and email; scheduler slots."""

import math
from datetime import UTC, datetime
from pathlib import Path

import pytest
from sqlalchemy import select

from sentinel.db.tables import jobs
from sentinel.handlers import clickhouse_check
from sentinel.handlers.clickhouse_check import handle_clickhouse_check
from sentinel.incidents import repository as incidents
from sentinel.rules.loader import load_rules
from sentinel.scheduler.main import schedule_due
from sentinel.sources.clickhouse import SourceError, query_value
from tests.helpers import FakeMailer, make_ctx, make_settings, queued

ROOT = Path(__file__).resolve().parent.parent.parent
RULES = ROOT / "config" / "rules" / "example.yaml"


class FakeResult:
    def __init__(self, rows):
        self.result_rows = rows


class FakeClickHouse:
    """Returns the queued rows, or raises the queued exception, one per query."""

    def __init__(self, *answers):
        self.answers = list(answers)
        self.queries: list[str] = []

    def query(self, sql):
        self.queries.append(sql)
        answer = self.answers.pop(0)
        if isinstance(answer, Exception):
            raise answer
        return FakeResult(answer)


@pytest.fixture
def clickhouse(monkeypatch):
    fake = FakeClickHouse()
    monkeypatch.setattr(clickhouse_check, "make_client", lambda settings: fake)
    return fake


def settings():
    return make_settings(rules_file=str(RULES))


def check(engine, job_id=1, mailer=None):
    with engine.begin() as conn:
        handle_clickhouse_check(
            make_ctx(conn, job_id, settings=settings(), mailer=mailer or FakeMailer()),
            {"rule_id": "api_tps_low"},
        )


def open_incident(conn):
    return incidents.latest_by_trigger_key(conn, "clickhouse:api_tps_low:api")


def test_query_value_shapes():
    assert query_value(FakeClickHouse([(5.5,)]), "SELECT 1") == 5.5
    assert query_value(FakeClickHouse([]), "SELECT 1") is None
    assert query_value(FakeClickHouse([(None,)]), "SELECT 1") is None
    assert (
        query_value(FakeClickHouse([(math.nan,)]), "SELECT 1") is None
    )  # avg of no rows


@pytest.mark.parametrize("rows", [[(1,), (2,)], [(1, 2)], [("text",)], [(True,)]])
def test_query_value_rejects_other_shapes(rows):
    with pytest.raises(SourceError):
        query_value(FakeClickHouse(rows), "SELECT 1")


def test_breach_opens_incident_and_email(engine, clickhouse):
    clickhouse.answers = [[(5.0,)]]
    check(engine)
    assert "avg(tps)" in clickhouse.queries[0]
    with engine.begin() as conn:
        inc = open_incident(conn)
        assert (
            inc is not None and inc.status == "problem" and inc.source == "clickhouse"
        )
        assert inc.severity == "high" and inc.subject == "api"
        assert inc.detail["value"] == 5.0 and inc.detail["threshold"] == 20
        notes = queued(conn, "notify_email")
    assert [n.payload["kind"] for n in notes] == ["problem"]


def test_recovery_resolves(engine, clickhouse):
    clickhouse.answers = [[(5.0,)], [(100.0,)]]
    check(engine, 1)
    check(engine, 2)
    with engine.begin() as conn:
        inc = open_incident(conn)
        assert inc is not None and inc.status == "resolved"
        assert [n.payload["kind"] for n in queued(conn, "notify_email")] == [
            "problem",
            "resolved",
        ]


def test_scheduler_dedups_slot(engine):
    rules = load_rules(RULES)[:1]  # api_tps_low only
    t = datetime(2026, 12, 15, 10, 0, 5, tzinfo=UTC)
    assert schedule_due(engine, rules, t) == 1
    assert schedule_due(engine, rules, t.replace(second=50)) == 0  # same 60 s slot
    assert schedule_due(engine, rules, t.replace(minute=1)) == 1
    with engine.connect() as conn:
        rows = conn.execute(select(jobs).order_by(jobs.c.id)).all()
    assert [(r.job_type, r.lane) for r in rows] == [("clickhouse_check", "checks")] * 2
    assert rows[0].dedup_key == f"check:api_tps_low:{int(t.timestamp()) // 60}"
    assert rows[0].payload == {"rule_id": "api_tps_low"}
```

`monkeypatch.setattr(clickhouse_check, "make_client", ...)` swaps the real `make_client` in the handler's module
for one that returns the fake, for this test only.

Run the four checks. Then stop the test containers, since they are only for testing:

```bash
docker compose --profile checks stop scheduler worker-checks
./clickhouse/setup_test_clickhouse.sh --stop
git add -A && git commit -m "feat: ClickHouse checks"
```

## Lessons from the real build
- **A read-only user cannot change its own limits.** ClickHouse refuses any per-query setting from a
  `readonly = 1` user, so the time and row limits live in the user's profile, where the server enforces them
  (commit `a41b5fd`). That fits a test user made `readonly = 1` by its profile. Phase 5 faced the opposite case:
  the account given for the real cluster can write, so the rewritten client sends `readonly=1` and the limits
  with every query instead ([D24](../decisions/d24-data-em-anomalies.md)).
- **The row limit is 10,000, not 1.** The client library reads about 2,000 rows of `system.settings` when it
  connects, and that counts against the same user's limit. So the server's limit leaves room, and the app itself
  accepts only one row (`a41b5fd`).
- **"No answer" needs its own meaning.** The average of no rows is `NaN`. Treated as 0, it would raise a false
  alarm whenever data is late. It counts as "no value" and changes nothing (`a41b5fd`).
- **Keys need the source's name.** ClickHouse trigger keys were first `<rule id>:<subject>`. The review prefixed
  them with `clickhouse:`, so they can never collide with another source's keys (`6368a65`).
- **A script under `set -e` can fail silently.** `grep` returns an error code when it finds nothing, and `set -e`
  stops the script at the first error. So the setup script exited without a word when the password was missing
  from `.env`. The `|| true` keeps it going to the clear message, and the script now strips quotes the way
  pydantic-settings does (`6368a65`).
- **A trend is just another query.** The trend rule `api_tps_drop` was added later with no code change, only a
  rule and a test (`d80eb66`).
- **Not against production (at `v0.4.0`).** These checks worked against the test ClickHouse only, because the
  real cluster and a read-only account were not yet available. Phase 5 later read the real cluster `ch_cluster`,
  read only, for the table `data_em`. Its `scheduler` and `worker-checks` still stay stopped until a read-only
  account exists (open question 4, [blocked.md](../development/run-logs/blocked.md)).

## Where this is in the real project
This chapter's files, as they are in `main` today. "Gone" means the file is not in `main`; it exists in Git
history (the note at the top says how to read it).

| Mini Sentinel | Real code repository (`main`) |
|---|---|
| `clickhouse/setup_test_clickhouse.sh` | Gone (the in-house AlmaLinux image with systemd and the RPM install, D16). No test ClickHouse exists: tests use `FakeClickHouse` in `tests/helpers.py` |
| `config/rules/example.yaml` | Gone. The rules now come from the product's own table `roam353_report_celcom.thresholds`, read by `src/sentinel/anomaly/rules.py` |
| `src/sentinel/rules/loader.py`, `rules/evaluate.py` | Gone. Descendants: `anomaly/rules.py` (reads and checks the rules) and `anomaly/evaluate.py` (compares one hour with the hour before) |
| `rules_file` and the `clickhouse_*` lines in `settings.py` | `rules_file` is gone. `clickhouse_url` now defaults to `https://10.168.49.13:8443` and `clickhouse_timeout_s` to 150. New: `clickhouse_fallback_url`, `clickhouse_verify_tls`, `clickhouse_ca_file`, `clickhouse_send_limits`, the `batch_*` settings (poll and settle times, backfill email) and the `em_*` settings (minimum events, trend mode) |
| `src/sentinel/scheduler/main.py` | Same path, rewritten: every `SENTINEL_BATCH_POLL_S` seconds it asks `system.parts` for new batch days and queues `em_day` jobs. The finding logic is the new `scheduler/batches.py` |
| `src/sentinel/sources/clickhouse.py` | Same path, rewritten: HTTPS to `ch_cluster` with a fallback host, values as server-side parameters, `readonly=1` and limits with every query |
| `src/sentinel/handlers/clickhouse_check.py` | Gone. Descendants: `handlers/em_day.py` (one batch day), `index_em_day.py` (table cards in Qdrant, chapter 11) and `em_day_mail.py` (the daily email), with `anomaly/em_source.py`, `anomaly/repository.py` and `anomaly/texts.py` |
| `tests/unit/test_rules.py`, `tests/integration/test_checks_flow.py` | Gone. Descendants include `tests/unit/test_threshold_rules.py`, `test_evaluate.py`, `test_em_source.py`, `test_clickhouse_source.py` and `tests/integration/test_batches.py`, `test_em_day.py` |
| `scheduler` command in `cli.py` | Same command; its description now reads "Find new data_em batch days and queue them" |
| The `clickhouse:` incidents | Closed by migration `0003`; the phase 5 results are anomalies in the `anomalies` table, not incidents |
| The compose `scheduler` and `worker-checks` | Same services, with no mounted `config/rules` folder |
| How it behaves now | [metrics-monitoring.md, data_em anomalies](../concepts/metrics-monitoring.md#data_em-anomalies) |
| The phase 3 history | [metrics-monitoring.md, seen working](../concepts/metrics-monitoring.md#seen-working-on-the-testbed) and [D24](../decisions/d24-data-em-anomalies.md) |

Next: [chapter 11, embeddings and Qdrant](11-embeddings-and-qdrant.md).
