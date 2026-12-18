---
components: [src/sentinel/incidents/__init__.py, src/sentinel/incidents/repository.py, src/sentinel/handlers/__init__.py, src/sentinel/handlers/incident_flow.py, src/sentinel/handlers/zabbix_event.py, src/sentinel/handlers/generic_event.py, src/sentinel/worker/__init__.py, src/sentinel/worker/registry.py, src/sentinel/worker/main.py, src/sentinel/cli.py, compose.yaml, tests/helpers.py, tests/integration/test_event_handlers.py, tests/integration/test_alert_flow.py]
---
# Chapter 6: The worker and incidents

**You will:** build the cook: a program that takes jobs and turns raw events into incidents.
**Before this:** [chapter 5](05-receiver.md).

## The problem
Jobs are piling up with nobody to do them. And raw events are a poor way to think. Look at this night:

```
02:00 problem    disk almost full     (event 101)
02:30 recovery   disk almost full     (event 101)
```

Two events, but a person would say "the disk was almost full for half an hour". That one thing is an
**incident**: it has a start, an end and a story. The worker's job is to turn events into incidents: open one on a
problem, close it on the recovery, and ignore repeats.

Real nights are messier. A trigger that keeps switching on and off is called **flapping**; chapter 8 handles it.
Messages can also arrive in the wrong order; this chapter handles that.

## The options
| Question | Options | We use |
|---|---|---|
| Who does the work? | Inside the receiver / a ready-made system such as Celery / **our own small loop** | Our own loop |
| How are jobs found? | The queue calls the worker / **the worker asks every second** | Asking |
| How does a job type find its code? | A long `if` chain / **a table from job type to function** | A table |

## Why this one
- **The project recorded:** receiver, queue and worker are separate in the proposal. Slow work must not stop new
  alerts coming in ([D8](../decisions/d8-receiver-queue-worker.md)).
- **In general:** Celery is good, but it wants its own message broker, and we decided against one in chapter 4.
  With the queue done, the loop is short.

## Words you need
| Word | Plain meaning |
|---|---|
| Handler | The function that does one type of job |
| `source_key` | Names one problem event: "this exact alarm" (`zabbix:28`) |
| `trigger_key` | Names the thing that raised it: "this alarm bell" (`zabbix:25227`) |
| Idempotent | Doing it twice has the same result as doing it once |

## Build it
### Step 1: one new setting
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    http_timeout_s: float = 10
```

The worker keeps one HTTP client for handlers that call other services. Nothing calls out yet; chapter 11 uses
it to read Zabbix history. Regenerate the example file: `uv run sentinel settings --example > .env.example`.

### Step 2: remember incidents
The `incidents` table came with chapter 3's migration. This repository is the only code that touches it.

```python
# file: src/sentinel/incidents/__init__.py
"""Incidents: one row per problem, opened, reopened (flapping) and resolved."""
```

```python
# file: src/sentinel/incidents/repository.py
"""Save and look up incidents. Runs inside the caller's transaction.

Times are timezone-aware UTC in Python and naive UTC in the database (sessions run
in UTC, see sentinel.db.engine).
"""

from dataclasses import dataclass
from datetime import UTC, datetime
from typing import Any

from sqlalchemy import insert, select, update
from sqlalchemy.engine import Connection, Row

from sentinel.db.tables import incidents
from sentinel.receiver.schemas import Severity


@dataclass
class Incident:
    id: int
    source: str
    source_key: str
    trigger_key: str
    severity: str
    subject: str
    title: str
    status: str
    opened_at: datetime
    resolved_at: datetime | None
    flap_count: int
    detail: dict[str, Any]
    indexed_at: datetime | None

    @property
    def severity_level(self) -> Severity:
        return Severity.parse(self.severity)


def _aware(value: datetime | None) -> datetime | None:
    return None if value is None else value.replace(tzinfo=UTC)


def _to_db(value: datetime) -> datetime:
    if value.tzinfo is None:
        raise ValueError("incident times must be timezone-aware")
    return value.astimezone(UTC).replace(tzinfo=None)


def _incident(row: Row[Any]) -> Incident:
    opened = _aware(row.opened_at)
    assert opened is not None
    return Incident(
        id=row.id,
        source=row.source,
        source_key=row.source_key,
        trigger_key=row.trigger_key,
        severity=row.severity,
        subject=row.subject,
        title=row.title,
        status=row.status,
        opened_at=opened,
        resolved_at=_aware(row.resolved_at),
        flap_count=row.flap_count,
        detail=dict(row.detail),
        indexed_at=_aware(row.indexed_at),
    )


def get(conn: Connection, incident_id: int) -> Incident | None:
    row = conn.execute(select(incidents).where(incidents.c.id == incident_id)).first()
    return None if row is None else _incident(row)


def get_by_source_key(conn: Connection, key: str) -> Incident | None:
    row = conn.execute(select(incidents).where(incidents.c.source_key == key)).first()
    return None if row is None else _incident(row)


def latest_by_trigger_key(conn: Connection, key: str) -> Incident | None:
    row = conn.execute(
        select(incidents)
        .where(incidents.c.trigger_key == key)
        .order_by(incidents.c.opened_at.desc(), incidents.c.id.desc())
        .limit(1)
    ).first()
    return None if row is None else _incident(row)


def open_incident(
    conn: Connection,
    *,
    source: str,
    source_key: str,
    trigger_key: str,
    severity: Severity,
    subject: str,
    title: str,
    opened_at: datetime,
    detail: dict[str, Any],
) -> Incident:
    result = conn.execute(
        insert(incidents).values(
            source=source,
            source_key=source_key,
            trigger_key=trigger_key,
            severity=severity.name.lower(),
            subject=subject[:255],
            title=title[:512],
            status="problem",
            opened_at=_to_db(opened_at),
            detail=detail,
        )
    )
    new_id = result.inserted_primary_key[0] if result.inserted_primary_key else None
    assert new_id is not None
    found = get(conn, int(new_id))
    assert found is not None
    return found


def reopen(
    conn: Connection, incident_id: int, detail: dict[str, Any] | None = None
) -> None:
    """Back to problem after a flap: flap_count + 1, resolved_at cleared."""
    values: dict[str, Any] = {
        "status": "problem",
        "resolved_at": None,
        "flap_count": incidents.c.flap_count + 1,
    }
    if detail is not None:
        values["detail"] = detail
    conn.execute(
        update(incidents).where(incidents.c.id == incident_id).values(**values)
    )


def resolve(conn: Connection, incident_id: int, at: datetime) -> None:
    conn.execute(
        update(incidents)
        .where(incidents.c.id == incident_id)
        .values(status="resolved", resolved_at=_to_db(at))
    )


def set_detail(conn: Connection, incident_id: int, detail: dict[str, Any]) -> None:
    conn.execute(
        update(incidents).where(incidents.c.id == incident_id).values(detail=detail)
    )


def clear_indexed(conn: Connection, incident_id: int) -> None:
    conn.execute(
        update(incidents).where(incidents.c.id == incident_id).values(indexed_at=None)
    )


def mark_indexed(conn: Connection, incident_id: int, at: datetime) -> None:
    conn.execute(
        update(incidents)
        .where(incidents.c.id == incident_id)
        .values(indexed_at=_to_db(at))
    )
```

This is the whole real file, so later chapters need not touch it. Three functions wait for later: `reopen` is used
by flapping in chapter 8, and `clear_indexed` and `mark_indexed` by the incident memory in chapter 11.

- **Two keys.** `source_key` (unique) names one problem event, so a repeated event finds its incident.
  `trigger_key` names the alarm bell, so a *new* event from the same bell can be linked to the last incident
  (chapter 8 needs that). Event ids alone cannot do this, because each new firing gets a new id.
- **Times.** Python works with UTC times that carry a time zone; the database stores them without one, in UTC.
  `_to_db` and `_aware` convert at the border, and `_to_db` refuses a time without a zone.
- **Lengths.** `subject[:255]` and `title[:512]` cut text to the column sizes, so a long name can never make the
  insert fail.
- No function commits. They all run inside the transaction of whoever calls them, like the queue in chapter 4.

### Step 3: what every handler gets
```python
# file: src/sentinel/handlers/__init__.py
"""Job handlers: one function per job type, run by the worker inside one transaction.

Every handler has the signature (ctx, payload) -> None. It writes its results with
ctx.conn and leaves the commit to the worker, which also marks the job done in the
same commit; so a handler that raises leaves nothing behind, and running a job
twice is safe.
"""

from collections.abc import Callable
from dataclasses import dataclass
from email.message import EmailMessage

import httpx
from sqlalchemy.engine import Connection

from sentinel.settings import Settings


@dataclass
class HandlerContext:
    conn: Connection
    settings: Settings
    http: httpx.Client
    mailer: Callable[[EmailMessage], None]
    job_id: int
```

A **context** is one bag with everything a handler may need: the database connection (already inside a
transaction), the settings, an HTTP client, a way to send email, and the id of the job being run. `mailer` is a
function that takes an email and sends it; it gets a real job in chapter 7. Passing these in, instead of each
handler making its own, is what lets tests hand in fakes.

### Step 4: decide what an event means
Every source (Zabbix, other programs, and in chapter 10 the small ClickHouse checks) follows the same problem and recovery
rules, so they live in one shared file. This is a **reduced** version: chapter 7 adds the email jobs, chapter 8
adds flapping, and chapter 11 adds the incident memory. Each of those chapters gives the whole file again.

```python
# file: src/sentinel/handlers/incident_flow.py
"""Shared problem/recovery rules for every event source (Zabbix and generic events).

- A problem whose incident is already open does nothing.
- Otherwise a new incident opens.
- A recovery resolves the incident. A recovery for an incident Sentinel never
  recorded is kept as an already resolved placeholder (the job still finishes).

`event_ref` is the source's own id for the problem event. One incident can cover
several (each flap brings a new Zabbix event id), so they are kept in
detail["event_ids"] and a recovery for any of them finds the incident.
"""

import logging
from datetime import datetime
from typing import Any

from sqlalchemy.engine import Connection

from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.incidents.repository import Incident
from sentinel.receiver.schemas import Severity

log = logging.getLogger(__name__)


def find_for_event(
    conn: Connection, source_key: str, trigger_key: str, event_ref: str
) -> Incident | None:
    found = incidents.get_by_source_key(conn, source_key)
    if found is not None:
        return found
    latest = incidents.latest_by_trigger_key(conn, trigger_key)
    if latest is not None and event_ref in latest.detail.get("event_ids", []):
        return latest
    return None


def apply_problem(
    ctx: HandlerContext,
    *,
    source: str,
    source_key: str,
    trigger_key: str,
    event_ref: str,
    severity: Severity,
    subject: str,
    title: str,
    at: datetime,
    detail: dict[str, Any],
) -> Incident | None:
    """Returns the incident opened, or None when nothing changed."""
    conn = ctx.conn
    if find_for_event(conn, source_key, trigger_key, event_ref) is not None:
        log.info("repeat problem ignored", extra={"source_key": source_key})
        return None
    inc = incidents.open_incident(
        conn,
        source=source,
        source_key=source_key,
        trigger_key=trigger_key,
        severity=severity,
        subject=subject,
        title=title,
        opened_at=at,
        detail={**detail, "event_ids": [event_ref]},
    )
    log.info(
        "incident opened",
        extra={
            "incident_id": inc.id,
            "severity": inc.severity,
        },
    )
    return inc


def apply_recovery(
    ctx: HandlerContext,
    *,
    source: str,
    severity: Severity,
    subject: str,
    title: str,
    source_key: str,
    trigger_key: str,
    event_ref: str,
    at: datetime,
    detail_update: dict[str, Any] | None = None,
) -> Incident | None:
    """Returns the incident resolved, or None when there was nothing to resolve."""
    conn = ctx.conn
    inc = find_for_event(conn, source_key, trigger_key, event_ref)
    if inc is None:
        # Sentinel never recorded this problem (it was down, or the problem job is
        # still waiting for a retry). Record it as already resolved, with no email:
        # if the problem job runs later it is then a repeat, not a forever-open incident.
        placeholder = incidents.open_incident(
            conn,
            source=source,
            source_key=source_key,
            trigger_key=trigger_key,
            severity=severity,
            subject=subject,
            title=title,
            opened_at=at,
            detail={
                **(detail_update or {}),
                "event_ids": [event_ref],
                "recovery_only": True,
            },
        )
        incidents.resolve(conn, placeholder.id, at)
        log.info(
            "recovery for an unknown problem: recorded as resolved, no email",
            extra={"source_key": source_key},
        )
        return None
    if inc.status == "resolved":
        log.info("repeat recovery ignored", extra={"incident_id": inc.id})
        return None
    if detail_update:
        incidents.set_detail(conn, inc.id, {**inc.detail, **detail_update})
    incidents.resolve(conn, inc.id, at)
    log.info("incident resolved", extra={"incident_id": inc.id})
    return incidents.get(conn, inc.id)
```

How the rules play out:

| Event | What happens |
|---|---|
| A problem we have not seen | A new incident, `status = problem`, with the event's id in `detail["event_ids"]` |
| The same problem again | Nothing (it is idempotent) |
| Its recovery | The incident becomes `resolved`, with `resolved_at` |
| The same recovery again | Nothing |
| A recovery for a problem we never saw | A **placeholder**: an incident that is already resolved, marked `recovery_only` |
| That problem, arriving late | A repeat of the placeholder, so nothing |

The placeholder matters because the queue retries failed jobs. If a problem's job fails once and waits for its
retry, its recovery can be handled first. Without the placeholder, the late problem would open an incident that no
recovery ever closes.

What this reduced file leaves out, and where it comes back:
- Chapter 7: queue a "problem" email job at or above `min_severity`, and a "resolved" email only when a problem
  email was queued (`notify_key`, `_queue_notification`, `_problem_was_queued`).
- Chapter 8: a problem whose trigger resolved a short while ago **reopens** that incident instead of opening a new
  one (`should_reopen`, `incidents.reopen`).
- Chapter 11: every change queues an `index_incident` job for the incident memory (`queue_index`).

### Step 5: one handler per source
```python
# file: src/sentinel/handlers/zabbix_event.py
"""zabbix_event jobs: a Zabbix problem or recovery from the webhook."""

from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.incident_flow import apply_problem, apply_recovery
from sentinel.receiver.schemas import ZabbixEvent


def handle_zabbix_event(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    ev = ZabbixEvent.model_validate(payload)
    trigger_key = f"zabbix:{ev.trigger_id}"
    url = None if ev.event_url is None else str(ev.event_url)
    if ev.event_value == 1:
        apply_problem(
            ctx,
            source="zabbix",
            source_key=f"zabbix:{ev.event_id}",
            trigger_key=trigger_key,
            event_ref=ev.event_id,
            severity=ev.severity,
            subject=ev.host,
            title=ev.trigger_name,
            at=ev.event_time,
            detail={
                "trigger_id": ev.trigger_id,
                "item_value": ev.item_value,
                "event_url": url,
            },
        )
    else:
        assert ev.problem_event_id is not None  # checked by the schema
        apply_recovery(
            ctx,
            source="zabbix",
            severity=ev.severity,
            subject=ev.host,
            title=ev.trigger_name,
            source_key=f"zabbix:{ev.problem_event_id}",
            trigger_key=trigger_key,
            event_ref=ev.problem_event_id,
            at=ev.event_time,
            detail_update={"recovery_item_value": ev.item_value},
        )
```

```python
# file: src/sentinel/handlers/generic_event.py
"""generic_event jobs: a problem or recovery from another component via POST /events."""

from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.incident_flow import apply_problem, apply_recovery
from sentinel.receiver.schemas import GenericEvent


def handle_generic_event(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    ev = GenericEvent.model_validate(payload)
    source_key = f"{ev.source}:{ev.source_event_id}"
    trigger_key = f"{ev.source}:{ev.subject}"
    if ev.status == "problem":
        apply_problem(
            ctx,
            source=ev.source,
            source_key=source_key,
            trigger_key=trigger_key,
            event_ref=ev.source_event_id,
            severity=ev.severity,
            subject=ev.subject,
            title=ev.detail or ev.subject,
            at=ev.occurred_at,
            detail={"detail": ev.detail},
        )
    else:
        apply_recovery(
            ctx,
            source=ev.source,
            severity=ev.severity,
            subject=ev.subject,
            title=ev.detail or ev.subject,
            source_key=source_key,
            trigger_key=trigger_key,
            event_ref=ev.source_event_id,
            at=ev.occurred_at,
            detail_update={"recovery_detail": ev.detail},
        )
```

Each handler only translates its source's words into the shared ones. The payload is checked again with the same
schema the receiver used, so a handler never trusts what is in the table. A Zabbix recovery names its problem with
`problem_event_id`; a generic recovery reuses the problem's `source_event_id`. Both end at the same `source_key`.

### Step 6: which handler does which job
```python
# file: src/sentinel/worker/__init__.py
"""Worker: takes jobs from the queue and runs the handler for each job type."""
```

```python
# file: src/sentinel/worker/registry.py
"""Job type to handler. Each lane has its own worker process (see compose.yaml)."""

from collections.abc import Callable
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.zabbix_event import handle_zabbix_event

Handler = Callable[[HandlerContext, dict[str, Any]], None]

HANDLERS: dict[str, Handler] = {
    "zabbix_event": handle_zabbix_event,
    "generic_event": handle_generic_event,
}
```

A new kind of work later needs one new handler and one new line here. Chapters 7, 8, 10 and 11 each add one.

### Step 7: the loop
```python
# file: src/sentinel/worker/main.py
"""The job loop.

One job at a time: claim (its own transaction), run the handler on the same
connection, then complete in the handler's transaction, so the handler's writes and
"done" commit together. A handler that raises is rolled back and the job is failed
with the error text (retried with backoff, dead after max_attempts).
"""

import logging
import threading
import time
from collections.abc import Callable
from email.message import EmailMessage

import httpx
from sqlalchemy.engine import Connection, Engine
from sqlalchemy.exc import SQLAlchemyError

from sentinel.handlers import HandlerContext
from sentinel.queue.repository import (
    Job,
    JobNotHeld,
    claim,
    complete,
    fail,
    purge,
    reap_expired,
)
from sentinel.settings import Settings
from sentinel.worker.registry import HANDLERS

log = logging.getLogger(__name__)
IDLE_SLEEP_S = 1.0
REAP_EVERY_S = 30.0
PURGE_EVERY_S = 86400.0
ERROR_SLEEP_S = 5.0


def _error_text(exc: BaseException) -> str:
    return f"{type(exc).__name__}: {exc}"


def _no_mailer(msg: EmailMessage) -> None:
    """Stand-in until chapter 7: no job sends email yet."""
    raise RuntimeError("email arrives in chapter 7")


def _claim_any(conn: Connection, lanes: list[str], lock_timeout_s: int) -> Job | None:
    for lane in lanes:
        job = claim(conn, lane, lock_timeout_s)
        if job is not None:
            return job
    return None


def run_once(
    engine: Engine,
    lanes: list[str],
    settings: Settings,
    client: httpx.Client,
    mailer: Callable[[EmailMessage], None],
) -> bool:
    """Claim and run at most one job. Returns whether a job ran."""
    with engine.connect() as conn:
        job = _claim_any(conn, lanes, settings.lock_timeout_s)
        if job is None:
            return False
        extra = {"job_id": job.id, "job_type": job.job_type, "attempt": job.attempts}
        try:
            handler = HANDLERS.get(job.job_type)
            if handler is None:
                raise LookupError(f"no handler for job type {job.job_type!r}")
            handler(HandlerContext(conn, settings, client, mailer, job.id), job.payload)
            complete(conn, job.id, attempt=job.attempts)
            conn.commit()
            log.info("job done", extra=extra)
        except JobNotHeld:
            conn.rollback()
            log.warning(
                "job lock expired and another run took it; result dropped", extra=extra
            )
        except Exception as exc:  # noqa: BLE001 - any handler failure becomes a retry
            conn.rollback()
            try:
                status = fail(
                    conn,
                    job.id,
                    _error_text(exc),
                    attempt=job.attempts,
                    max_attempts=settings.max_attempts,
                    base_s=settings.backoff_base_s,
                    cap_s=settings.backoff_cap_s,
                )
                conn.commit()
            except JobNotHeld:
                conn.rollback()
                log.warning("job failed after its lock expired", extra=extra)
            else:
                level = logging.ERROR if status == "dead" else logging.WARNING
                log.log(
                    level,
                    "job failed",
                    extra={**extra, "status": status, "error": _error_text(exc)},
                )
        return True


def _housekeeping(engine: Engine, settings: Settings, do_purge: bool) -> None:
    with engine.begin() as conn:
        reaped = reap_expired(conn, settings.max_attempts)
        purged = purge(conn) if do_purge else 0
    if reaped or purged:
        log.info("housekeeping", extra={"reaped": reaped, "purged": purged})


def run(
    engine: Engine, lanes: list[str], settings: Settings, stop: threading.Event
) -> None:
    """Loop until `stop` is set (the CLI sets it on SIGTERM and SIGINT)."""
    mailer = _no_mailer
    last_reap = last_purge = 0.0
    log.info("worker started", extra={"lanes": lanes})
    with httpx.Client(timeout=settings.http_timeout_s) as client:
        while not stop.is_set():
            try:
                now = time.monotonic()
                if now - last_reap >= REAP_EVERY_S:
                    do_purge = now - last_purge >= PURGE_EVERY_S
                    _housekeeping(engine, settings, do_purge)
                    last_reap = now
                    if do_purge:
                        last_purge = now
                if not run_once(engine, lanes, settings, client, mailer):
                    stop.wait(IDLE_SLEEP_S)
            except SQLAlchemyError:
                log.exception("database error; retrying shortly")
                stop.wait(ERROR_SLEEP_S)
    log.info("worker stopped")
```

This is the real file with one change: the real `run` sets `mailer = partial(send_email, settings)`, which needs
chapter 7's `notify/smtp_mail.py`. Until then `_no_mailer` stands in. No job type sends email yet, so it is never
called; if something did call it, the job would fail with a clear message instead of silently sending nothing.
Chapter 7 swaps it for the real sender.

The heart of it is `run_once`:

1. `claim` takes a job and commits on its own (chapter 4).
2. The handler runs on the **same connection**. Its writes are not saved yet.
3. `complete` marks the job done, and `conn.commit()` saves the handler's writes and "done" **together**.

If the power fails in the middle, neither is saved, the lock runs out, and the job runs again from a clean start.
That is why handlers must be idempotent. "Running a job twice must be safe" is a rule of the real project.

When anything in the handler raises, `rollback` throws its writes away and `fail` records the error and the next
try time. An unknown job type is treated the same way: it is retried and ends `dead`, never silently dropped.
`JobNotHeld` means our lock ran out and someone else has the job, so we drop our result.

Around the loop: `_housekeeping` runs `reap_expired` every 30 seconds and `purge` once a day. A database error
(MariaDB restarting, say) is logged, and the loop waits 5 seconds and tries again instead of crashing. When there
is no work, `stop.wait(1)` sleeps one second, but wakes at once if `stop` is set.

### Step 8: the command
```python
# add to: src/sentinel/cli.py (at the end)
LANES = ("alerts", "checks", "slow")


@app.command()
def worker(
    lanes: str = typer.Option(
        "alerts", "--lanes", help="Comma-separated: alerts,checks,slow"
    ),
) -> None:
    """Run a worker on the given lanes until SIGTERM."""
    import signal
    import threading

    from sentinel.db.engine import make_engine
    from sentinel.log import configure_logging
    from sentinel.settings import get_settings
    from sentinel.worker.main import run

    chosen = [lane.strip() for lane in lanes.split(",") if lane.strip()]
    unknown = sorted(set(chosen) - set(LANES))
    if not chosen or unknown:
        raise typer.BadParameter(f"lanes must be from {LANES}; got {unknown or chosen}")
    configure_logging()
    settings = get_settings()
    stop = threading.Event()
    signal.signal(signal.SIGTERM, lambda *_: stop.set())
    signal.signal(signal.SIGINT, lambda *_: stop.set())
    run(make_engine(settings.db_url.get_secret_value()), chosen, settings, stop)
```

- `sentinel worker --lanes alerts` works on one lane; `--lanes alerts,slow` on two. A misspelt lane is refused
  before anything starts.
- A **signal** is a short message the operating system sends a program. When Docker stops a container it first
  sends `SIGTERM` ("please stop"); Ctrl+C sends `SIGINT`. Both only set the `threading.Event` called `stop`. The
  loop notices it, finishes the current job, and leaves.

### Step 9: the container
```yaml
# add to: compose.yaml (under services)
  worker-alerts:
    <<: *app
    profiles: [core]
    command: ["worker", "--lanes", "alerts"]
    restart: unless-stopped
    stop_grace_period: 30s
```

`stop_grace_period: 30s` gives the worker 30 seconds to finish its job after `SIGTERM` before Docker forces it.
The worker publishes no port: nobody calls it, it calls the database.

### Step 10: tests
Tests import shared helpers with `from tests.helpers import ...`. That works because chapter 2 made `tests` a
package with an empty `tests/__init__.py`.

Chapter 2 started `tests/helpers.py` with `make_settings`. Add a handler context and a few payload builders. First
the imports, at the top of the file next to the ones already there:

```python
# add to: tests/helpers.py (with the imports at the top)
import json
from pathlib import Path

import httpx
from sqlalchemy import select
from sqlalchemy.engine import Connection

from sentinel.db.tables import jobs
from sentinel.handlers import HandlerContext

FIXTURES = Path(__file__).resolve().parent / "fixtures"
```

Then the helpers, at the end:

```python
# add to: tests/helpers.py (at the end)
def make_ctx(conn: Connection, job_id: int = 1, **over: Any) -> HandlerContext:
    return HandlerContext(
        conn=conn,
        settings=over.pop("settings", make_settings()),
        http=over.pop("http", httpx.Client()),
        mailer=over.pop("mailer", lambda msg: None),
        job_id=job_id,
    )


def fixture(name: str) -> dict[str, Any]:
    return json.loads((FIXTURES / name).read_text())


def zabbix_problem(**over: Any) -> dict[str, Any]:
    return {**fixture("zabbix_problem.json"), **over}


def zabbix_recovery(**over: Any) -> dict[str, Any]:
    return {**fixture("zabbix_recovery.json"), **over}


def queued(conn: Connection, job_type: str) -> list[Any]:
    return list(
        conn.execute(
            select(jobs).where(jobs.c.job_type == job_type).order_by(jobs.c.id)
        ).all()
    )
```

The default `mailer` here, `lambda msg: None`, is a stand-in: chapter 7 adds a `FakeMailer` that records every
email and makes it the default. `queued` lists the jobs of one type; chapter 7 uses it to check email jobs.

The handler tests call the handlers directly inside one transaction, with no worker. The real file has 12 tests;
these seven need neither email nor flapping. Chapter 7 adds the checks on email jobs, and chapter 8 the flapping
tests.

```python
# file: tests/integration/test_event_handlers.py
"""Event handlers: incidents opened, repeated, flapping, resolved; notifications queued."""

from datetime import UTC, datetime, timedelta

from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.zabbix_event import handle_zabbix_event
from sentinel.incidents import repository as incidents
from sentinel.receiver.schemas import ZabbixEvent
from tests.helpers import make_ctx, zabbix_problem, zabbix_recovery

T0 = datetime(2026, 12, 15, 15, 0, tzinfo=UTC)


def payload(raw: dict) -> dict:
    """What the receiver stores: the validated event as JSON."""
    return ZabbixEvent.model_validate(raw).model_dump(mode="json")


def at(seconds: int) -> str:
    return (T0 + timedelta(seconds=seconds)).isoformat()


def problem(event_id: str = "1201", t: int = 0, **over) -> dict:
    return payload(zabbix_problem(event_id=event_id, event_time=at(t), **over))


def recovery(problem_id: str = "1201", event_id: str = "1207", t: int = 60) -> dict:
    return payload(
        zabbix_recovery(
            event_id=event_id, problem_event_id=problem_id, event_time=at(t)
        )
    )


def test_problem_opens_incident(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
    assert inc is not None and inc.status == "problem" and inc.severity == "high"
    assert inc.trigger_key == "zabbix:25227" and inc.subject == "sentinel-testbed"
    assert inc.opened_at == T0
    assert inc.detail["event_ids"] == ["1201"]


def test_repeat_problem_is_noop(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), problem())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.flap_count == 0


def test_recovery_resolves(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), recovery())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
    assert inc is not None and inc.status == "resolved"
    assert inc.resolved_at == T0 + timedelta(seconds=60)


def test_repeat_recovery_is_noop(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), recovery())
        handle_zabbix_event(make_ctx(conn), recovery())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.status == "resolved"


def test_recovery_for_unknown_problem_is_done_without_email(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), recovery("999"))  # returns normally
        placeholder = incidents.get_by_source_key(conn, "zabbix:999")
        assert placeholder is not None and placeholder.status == "resolved"
        assert placeholder.detail["recovery_only"] is True


def test_problem_after_its_recovery_stays_closed(engine):
    """The problem job was retried and ran after its recovery: no forever-open incident."""
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), recovery("1201", "1207", t=60))
        handle_zabbix_event(make_ctx(conn), problem("1201", t=0))
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.status == "resolved"


def generic(status: str, event_id: str = "inv-42", t: int = 0, sev: str = "high"):
    return {
        "source": "billing",
        "source_event_id": event_id,
        "status": status,
        "severity": sev,
        "subject": "invoice-runner",
        "detail": "queue depth 900",
        "occurred_at": at(t),
    }


def test_generic_problem_and_recovery(engine):
    with engine.begin() as conn:
        handle_generic_event(make_ctx(conn), generic("problem"))
        inc = incidents.get_by_source_key(conn, "billing:inv-42")
        assert inc is not None and inc.source == "billing"
        assert inc.trigger_key == "billing:invoice-runner"
        assert inc.title == "queue depth 900"
        handle_generic_event(make_ctx(conn), generic("recovery", t=60))
        inc = incidents.get_by_source_key(conn, "billing:inv-42")
        assert inc is not None and inc.status == "resolved"
```

Two test names lost their email half for now: the real ones are `test_problem_opens_incident_and_queues_notification`
and `test_recovery_resolves_and_notifies`, and they also check the `notify_email` jobs. The real repeat tests count
those jobs too.

Finally the whole path, receiver to worker, without Docker. `run_once` is called until the queue is empty. The
real file has seven tests, most of them about email; these three are about the loop itself.

```python
# file: tests/integration/test_alert_flow.py
"""Event to job to incident to a fake SMTP send, through the receiver and the worker."""

import threading
import time

import httpx
from fastapi.testclient import TestClient
from sqlalchemy import select

from sentinel.db.tables import jobs
from sentinel.queue import repository as q
from sentinel.receiver.app import create_app
from sentinel.worker.main import run, run_once
from tests.helpers import make_settings, zabbix_problem


def drain(engine, settings, mailer, lanes=("alerts",)) -> int:
    ran = 0
    with httpx.Client() as client:
        while run_once(engine, list(lanes), settings, client, mailer):
            ran += 1
            assert ran < 50
    return ran


def post(c, body, token="zabbix-test-token"):
    return c.post("/webhooks/zabbix", json=body, headers={"X-Sentinel-Token": token})


def test_problem_event_becomes_incident(engine):
    settings = make_settings()
    with TestClient(create_app(settings, engine)) as c:
        assert post(c, zabbix_problem()).status_code == 202
        assert post(c, zabbix_problem()).status_code == 200  # Zabbix retried
    assert drain(engine, settings, lambda msg: None) == 1  # zabbix_event
    with engine.connect() as conn:
        alerts = conn.execute(select(jobs).where(jobs.c.lane == "alerts")).all()
        assert {r.status for r in alerts} == {"done"}


def test_unknown_job_type_fails_job(engine):
    settings = make_settings()
    with engine.begin() as conn:
        job_id = q.enqueue(conn, "no_such_type", "alerts", {}).job_id
    assert drain(engine, settings, lambda msg: None) == 1
    with engine.connect() as conn:
        row = conn.execute(select(jobs).where(jobs.c.id == job_id)).one()
    assert row.status == "pending" and "no_such_type" in row.last_error


def test_sigterm_stops_loop(engine):
    settings = make_settings()
    stop = threading.Event()
    t = threading.Thread(target=run, args=(engine, ["alerts"], settings, stop))
    t.start()
    time.sleep(0.3)
    started = time.monotonic()
    stop.set()
    t.join(timeout=5)
    assert not t.is_alive() and time.monotonic() - started < 2
```

The first test is a reduced form of the real `test_problem_event_reaches_inbox_once`: in the real one `drain` runs
**two** jobs (the event, then its email) and the fake mailer holds one email. Chapter 7 restores it. Where the real
tests pass `FakeMailer()`, these pass `lambda msg: None` until then.

## Check it works
Run the four checks:

```bash
uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
```

Then start the receiver and the worker:

```bash
docker compose --profile core up -d --build receiver worker-alerts
sleep 3
db "SELECT id, source, subject, title, status FROM incidents"
```

The event you sent in chapter 5 was waiting in the queue, and is now an incident with status `problem`. Close it,
then look again (`event` is the helper from chapter 5; paste it again in a new terminal):

```bash
event 1 recovery high payment-server "Disk almost full"; sleep 2
event 1 recovery high payment-server "Disk almost full"; sleep 2
db "SELECT id, subject, status, opened_at, resolved_at FROM incidents"
db "SELECT id, job_type, status FROM jobs"
```

One incident, now `resolved`. The second recovery was stopped at the door: the receiver answered `200` with
`"duplicate":true`, so the jobs table has a single `done` recovery job. The handler's own protection against a
repeat (a second job for the same recovery changes nothing) is what `test_repeat_recovery_is_noop` checks.

**A recovery from nowhere.** Send a recovery for a problem the worker never saw:

```bash
event 9 recovery high mail-server "Not responding"; sleep 2
db "SELECT id, subject, status, JSON_VALUE(detail, '$.recovery_only') AS placeholder FROM incidents"
```

A new incident, already `resolved`, with `placeholder` `true`.

**The crash test.** This is why the queue exists:

```bash
docker compose stop worker-alerts
event 3 problem high mail-server "Not responding"   # still answers 202
docker compose start worker-alerts; sleep 3
db "SELECT id, subject, status FROM incidents"
```

The alert that came in while the worker was down is there. Nothing was lost.

Watch the worker with `docker compose logs -f worker-alerts` (Ctrl+C to leave). Each line is one JSON object, such
as `"message": "job done"` with the job's id and type. *(The commands in this section were not run for this
tutorial; the expected results come from the code and its tests.)*

Commit: `git add -A && git commit -m "feat: worker and incidents"`.

## Lessons from the real build
- **Messages can arrive in the wrong order.** The phase 2 review found that a problem job waiting for a retry could
  run after its recovery, and open an incident nothing would ever close. The fix was the resolved placeholder
  (code commit `2531cd9`); `test_problem_after_its_recovery_stays_closed` guards it.
- **One incident, several event ids.** Zabbix gives every new firing a new event id. The commit that built the
  handlers (`a6a6059`) records the choice to keep every id an incident covers in `detail["event_ids"]`, so the
  recovery of any of them finds the incident. Chapter 8 depends on this.
- **The crash test was done for real.** At the phase 2 sign-off on the testbed, the worker was stopped while a
  Zabbix problem fired; after it started again the incident was made and its email went out once
  ([CHANGELOG](../../CHANGELOG.md), 2026-12-15).
- **Run exactly one `alerts` worker.** Two steps in this lane read and then write without a lock: the email
  storm count (chapter 8) and reopening a flapping incident (chapter 8). Two workers could step on each other, so
  compose runs exactly one `worker-alerts`. The real project writes this limit down
  ([design.md](../architecture/design.md#behaviour-rules)) instead of pretending it is solved.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/incidents/repository.py`, `handlers/__init__.py`, `zabbix_event.py`, `generic_event.py` | Same paths, same code |
| `src/sentinel/handlers/incident_flow.py` | Same path; the real file also queues emails (ch. 7), reopens flapping incidents (ch. 8) and queues indexing (ch. 11). Its docstring names Zabbix and generic events as the sources, which is what the block above says |
| `src/sentinel/worker/main.py` | Same path; the real one sends email with `partial(send_email, settings)` |
| `src/sentinel/worker/registry.py` | Same path; the real one has eight job types: the five from chapters 6-8 and 11 (`zabbix_event`, `generic_event`, `notify_email`, `notify_digest`, `index_incident`) and three from phase 5 (`em_day`, `index_em_day`, `em_day_mail`). It has no `clickhouse_check` any more (chapter 10 explains) |
| `sentinel worker --lanes alerts` and `worker-alerts` | Same in `cli.py` and `compose.yaml` |
| All the rules | [design.md, Behaviour rules](../architecture/design.md#behaviour-rules) |

Next: [chapter 7, email](07-email.md).
