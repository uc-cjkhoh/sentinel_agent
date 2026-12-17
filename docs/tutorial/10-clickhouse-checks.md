---
components: [clickhouse/, config/rules/, src/sentinel/rules/, src/sentinel/scheduler/, src/sentinel/sources/]
---
# Chapter 10: ClickHouse checks

**You will:** watch numbers inside a database, with rules that anyone can edit in a text file.
**Before this:** [chapter 8](08-storm-guard.md) (chapter 9 is not required).

## The problem
All servers are green, yet the shop sells nothing: a payment provider stopped answering, and sales fell from 100
per second to 3. Zabbix watches *machines*. Nobody watches the *business numbers*, which sit in an analytics
database.

We need something that asks a question regularly ("how many transactions per second in the last 10 minutes?") and
warns when the answer is bad.

## The options
| Question | Options | We use |
|---|---|---|
| Who remembers the time? | `cron` on the host / a scheduler product / **our own tiny loop** | A loop that only adds jobs |
| Where do rules live? | In the code / in a database with a screen / **in a YAML file** | A file, reviewed and versioned in Git |
| What is "unusual"? | Machine learning / **a fixed threshold** | A threshold: easy to understand and explain |

**ClickHouse** is a database made for analysing very large tables quickly. In this chapter it is not *our* storage;
it stands in for the company's data.

## Why this one
- **The project recorded:** the proposal gives ClickHouse as an example of data to watch. The scheduler never runs
  checks itself; it only queues them ([design](../architecture/design.md#parts)). Smarter detection is a
  [later feature](../development/backlog/later-features.md).
- **In general:** because the scheduler only adds jobs, a slow query cannot delay the clock, and a failed check is
  retried by the queue you already have.

**One simplification:** the real test database runs in a special in-house image
([D16](../decisions/d16-clickhouse-testenv.md)). We use the official ClickHouse image, which anyone can download.

## Build it
### Step 1: a test ClickHouse with a read-only user
```bash
uv add clickhouse-connect pyyaml
uv add --dev types-pyyaml
cat >> .env <<EOF_ENV
CLICKHOUSE_ADMIN_PASSWORD=$(openssl rand -hex 16)
SENTINEL_CLICKHOUSE_PASSWORD=$(openssl rand -hex 16)
EOF_ENV
printf '%s\n' 'CLICKHOUSE_ADMIN_PASSWORD=<random>' 'SENTINEL_CLICKHOUSE_PASSWORD=<random>' >> .env.example
mkdir -p clickhouse
```

```bash
#!/bin/bash
# file: clickhouse/init.sh
set -eu
clickhouse-client --user "$CLICKHOUSE_USER" --password "$CLICKHOUSE_PASSWORD" <<SQL
CREATE DATABASE IF NOT EXISTS test;
CREATE TABLE IF NOT EXISTS test.tps (ts DateTime, tps Float64)
    ENGINE = MergeTree ORDER BY ts;
CREATE USER IF NOT EXISTS sentinel_ro IDENTIFIED BY '$SENTINEL_CLICKHOUSE_PASSWORD'
    SETTINGS max_execution_time = 10, max_result_rows = 10000, readonly = 1;
GRANT SELECT ON test.* TO sentinel_ro;
SQL
```

Make it runnable: `chmod +x clickhouse/init.sh`.

`sentinel_ro` may only read, for at most 10 seconds. If our code has a bug, or someone writes a harmful rule, the
*database* says no. Never rely on your own code alone to be careful. This is the idea of **least privilege**.

```yaml
# add to: compose.yaml (under services)
  clickhouse:
    image: clickhouse/clickhouse-server:26.11
    profiles: [checks]
    environment:
      CLICKHOUSE_USER: admin
      CLICKHOUSE_PASSWORD: ${CLICKHOUSE_ADMIN_PASSWORD:?}
      CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT: 1
      SENTINEL_CLICKHOUSE_PASSWORD: ${SENTINEL_CLICKHOUSE_PASSWORD:?}
    volumes:
      - clickhouse:/var/lib/clickhouse
      - ./clickhouse/init.sh:/docker-entrypoint-initdb.d/init.sh:ro

  scheduler:
    <<: *app
    command: scheduler
    profiles: [checks]
    volumes: ["./config:/app/config:ro"]

  worker-checks:
    <<: *app
    command: worker checks
    profiles: [checks]
    volumes: ["./config:/app/config:ro"]
```

Add `clickhouse:` under `volumes:` at the bottom.

```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # ClickHouse checks (chapter 10)
    clickhouse_host: str = "clickhouse"
    clickhouse_port: int = 8123
    clickhouse_user: str = "sentinel_ro"
    clickhouse_password: SecretStr = SecretStr("")
    rules_file: str = "config/rules/example.yaml"
```

### Step 2: rules in a file
```yaml
# file: config/rules/example.yaml
- id: shop_tps_low
  description: Fewer than 20 transactions per second
  query: SELECT avg(tps) FROM test.tps WHERE ts > now() - INTERVAL 10 MINUTE
  interval_s: 60
  comparison: lt
  threshold: 20
  severity: high
  subject: shop
```

```python
# file: src/sentinel/rules/loader.py
import operator
from pathlib import Path
from typing import Literal

import yaml
from pydantic import BaseModel, Field, TypeAdapter, field_validator

from sentinel.receiver.schemas import Severity

COMPARE = {"lt": operator.lt, "le": operator.le, "gt": operator.gt, "ge": operator.ge}


class Rule(BaseModel):
    id: str = Field(pattern=r"^[a-z0-9_]{1,64}$")
    description: str = Field(min_length=1, max_length=200)
    query: str
    interval_s: int = Field(ge=60)
    comparison: Literal["lt", "le", "gt", "ge"]
    threshold: float
    severity: Severity
    subject: str = Field(min_length=1, max_length=200)

    @field_validator("query")
    @classmethod
    def one_select_only(cls, query: str) -> str:
        if not query.strip().upper().startswith("SELECT") or ";" in query:
            raise ValueError("a rule is exactly one SELECT, without ';'")
        return query

    def is_breached(self, value: float) -> bool:
        return COMPARE[self.comparison](value, self.threshold)


def load_rules(path: str) -> list[Rule]:
    data = yaml.safe_load(Path(path).read_text(encoding="utf-8"))
    return TypeAdapter(list[Rule]).validate_python(data)
```

`safe_load` matters: plain YAML loading can create arbitrary Python objects from a file.

### Step 3: the clock
```python
# file: src/sentinel/scheduler/main.py
import logging
import time

import yaml

from sentinel.db.connection import transaction
from sentinel.queue import jobs
from sentinel.rules.loader import load_rules
from sentinel.settings import get_settings
from sentinel.worker.shutdown import stop_event

log = logging.getLogger(__name__)


def run() -> None:
    stop = stop_event()
    path = get_settings().rules_file
    rules = load_rules(path)
    while not stop.is_set():
        try:
            rules = load_rules(path)
        except (OSError, ValueError, yaml.YAMLError):
            log.exception("rule file is broken, keeping the last good rules")
        with transaction() as cursor:
            for rule in rules:
                slot = int(time.time()) // rule.interval_s
                jobs.add(
                    cursor,
                    "clickhouse_check",
                    "checks",
                    {"rule_id": rule.id},
                    dedup_key=f"check:{rule.id}:{slot}",
                )
        stop.wait(5)
```

It looks every 5 seconds, yet each rule runs once a minute. The `slot` number changes only once per interval, and
the `dedup_key` drops all the repeats. Even two schedulers by mistake would do no harm.

### Step 4: ask, compare, decide
```python
# file: src/sentinel/sources/clickhouse.py
import math

import clickhouse_connect

from sentinel.settings import get_settings


def single_number(query: str) -> float | None:
    """Runs a rule's query. None means there is no data to judge."""
    settings = get_settings()
    client = clickhouse_connect.get_client(
        host=settings.clickhouse_host,
        port=settings.clickhouse_port,
        username=settings.clickhouse_user,
        password=settings.clickhouse_password.get_secret_value(),
    )
    try:
        rows = client.query(query).result_rows
    finally:
        client.close()
    if not rows:
        return None
    if len(rows) != 1 or len(rows[0]) != 1:
        raise ValueError("a rule must return exactly one value")
    if rows[0][0] is None:
        return None
    value = float(rows[0][0])
    return None if math.isnan(value) else value
```

```python
# file: src/sentinel/handlers/clickhouse_check.py
from pymysql.cursors import DictCursor

from sentinel.handlers.incident_flow import apply_event
from sentinel.queue.jobs import Job
from sentinel.receiver.schemas import Event
from sentinel.rules.loader import load_rules
from sentinel.settings import get_settings
from sentinel.sources.clickhouse import single_number


def clickhouse_check(cursor: DictCursor, job: Job) -> None:
    rules = {rule.id: rule for rule in load_rules(get_settings().rules_file)}
    rule = rules.get(job.payload["rule_id"])
    if rule is None:
        return  # the rule was deleted after this job was queued
    value = single_number(rule.query)
    if value is None:
        return  # no data is not the same as a bad value
    apply_event(
        cursor,
        Event(
            source="clickhouse",
            source_event_id=rule.id,
            status="problem" if rule.is_breached(value) else "recovery",
            severity=rule.severity,
            subject=rule.subject,
            title=rule.description,
            detail=f"value {value:.2f}, limit {rule.comparison} {rule.threshold:g}",
        ),
    )
```

This is the reward for good structure: incidents, flapping, emails and the storm guard all work for ClickHouse with
**no new code**, because the check ends in the same `apply_event`.

Register it in `src/sentinel/worker/registry.py`: add
`from sentinel.handlers.clickhouse_check import clickhouse_check` to the imports, and the entry
`"clickhouse_check": clickhouse_check,` inside `HANDLERS`. Then the command:

```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def scheduler() -> None:
    """Queue every rule when it is due."""
    import logging

    from sentinel.scheduler.main import run

    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(message)s")
    run()
```

## Check it works
```bash
docker compose --profile checks up -d --build
ch() { docker compose exec clickhouse sh -c 'exec clickhouse-client --user "$CLICKHOUSE_USER" --password "$CLICKHOUSE_PASSWORD" --query "$1"' sh "$1"; }
ch "INSERT INTO test.tps SELECT now() - number, 100 FROM numbers(300)"
```

100 per second is healthy, so nothing happens. Now sales collapse:

```bash
ch "TRUNCATE TABLE test.tps"
ch "INSERT INTO test.tps SELECT now() - number, 5 FROM numbers(300)"
```

Within about a minute the warning arrives in Mailpit. Run the two healthy lines again (`TRUNCATE` first), and the
"RESOLVED" reply follows. Then prove that the read-only user really is:

```bash
docker compose exec clickhouse sh -c 'clickhouse-client --user sentinel_ro --password "$SENTINEL_CLICKHOUSE_PASSWORD" --query "DROP TABLE test.tps"'
```

It must be refused. Add a test for the rules, run the four checks, stop the
containers (`docker compose --profile checks stop clickhouse scheduler worker-checks`) and commit.

```python
# file: tests/test_rules.py
import pytest

from sentinel.rules.loader import load_rules


def test_example_rules_load_and_compare():
    rule = load_rules("config/rules/example.yaml")[0]
    assert rule.is_breached(5)
    assert not rule.is_breached(100)


def test_dangerous_query_is_refused(tmp_path):
    text = open("config/rules/example.yaml").read().replace("SELECT avg", "DROP avg")
    (tmp_path / "bad.yaml").write_text(text)
    with pytest.raises(ValueError):
        load_rules(str(tmp_path / "bad.yaml"))
```

## Lessons from the real build
- **A read-only user cannot change its own limits.** The code first tried to set the time limit with each query, and
  ClickHouse refused. So the limits belong to the *user*, as in `init.sh`.
- **"No answer" needs its own meaning.** The average of no rows is `NaN`, "not a number". Treated as 0, it would
  raise a false alarm whenever data is late.
- **Deleting a rule leaves its incident open for ever**, because nothing checks it any more. This is a known limit
  in the real project too.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `config/rules/example.yaml` | Same path, with a trend rule `api_tps_drop` as well |
| `src/sentinel/handlers/clickhouse_check.py`, `sources/clickhouse.py` | Same paths |
| `clickhouse/init.sh` | `clickhouse/setup_test_clickhouse.sh` |
| How it behaves | [metrics-monitoring.md, ClickHouse rules](../concepts/metrics-monitoring.md#clickhouse-rules) |

Next: [chapter 11, embeddings and Qdrant](11-embeddings-and-qdrant.md).
