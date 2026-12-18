---
components: [src/sentinel/incidents/storm_guard.py, src/sentinel/handlers/notify_email.py, src/sentinel/handlers/incident_flow.py, src/sentinel/notify/messages.py, src/sentinel/worker/registry.py, migrations/versions/0002_notification_digest_job.py]
---
# Chapter 8: The storm guard

**You will:** hold back a flood of emails without hiding anything, and keep a trigger that flickers on and off
from filling the inbox.
**Before this:** [chapter 7](07-email.md).

## The problem
One network switch dies, and 200 servers behind it "fail" at the same moment. Your program works perfectly and
sends 200 emails. People make a filter to get their inbox back, and the next real warning goes straight into a
folder nobody reads. **Too many warnings is as bad as none.** The real project lists alert floods first under
"must not happen".

A smaller flood comes from one trigger. A disk hovers around 90 %: the problem fires, clears, fires again. Each
firing is a new event, and chapter 7 would open a new incident and send a new pair of emails each time. This is
called **flapping**.

## The options
| Option | Good | Bad for us |
|---|---|---|
| Send everything | Simple | The flood |
| Drop everything above a limit | Simple | Hides problems: unacceptable |
| Always send one summary per 5 minutes | No flood | Even a single urgent warning waits |
| **Send the first few at once, summarise the rest** | Urgent news is fast, nothing is hidden | A little more code |

For flapping: either a new incident every time (many emails), or **reopen the incident that just closed** (one
incident, a counter of how often it came back).

## Why this one
- **The project recorded:** both limits are a builder's choice, written in the
  [design](../architecture/design.md#behaviour-rules): at most 10 emails within 5 minutes, the rest in one
  summary; a trigger that fires again within those 5 minutes reopens its last incident and sends nothing new.
- **In general:** this is called **rate limiting**. Fifty problems become ten emails and one list of forty. That
  list is the **digest**.

Chapter 7 already stopped part of the flood: the `dedup_key` `notify:<incident>:<kind>` allows one incident one
email of each kind. Reopening an incident instead of opening a new one makes that rule cover a flapping trigger
too.

## Build it
### Step 1: settings
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    storm_limit: int = 10
    storm_window_s: int = 300
```

The real file has these two right after `min_severity`. Run `uv run sentinel settings --example > .env.example`
again.

### Step 2: the rules, as plain arithmetic
```python
# file: src/sentinel/incidents/storm_guard.py
"""Storm guard and flapping rules. No outside calls; times are timezone-aware UTC."""

from datetime import datetime, timedelta
from typing import Literal


def notify_decision(sent_in_window: int, limit: int) -> Literal["send", "hold"]:
    """Send while fewer than `limit` emails went out in the window; hold the rest."""
    return "hold" if sent_in_window >= limit else "send"


def should_reopen(
    last_resolved_at: datetime | None, now: datetime, window_s: int
) -> bool:
    """A trigger that fires again within the window reopens its last incident."""
    if last_resolved_at is None:
        return False
    return now - last_resolved_at <= timedelta(seconds=window_s)


def window_end(first_held_at: datetime, window_s: int) -> datetime:
    """When the digest of emails held from `first_held_at` goes out."""
    return first_held_at + timedelta(seconds=window_s)
```

These functions know nothing about databases or email, so they are trivial to test. Keeping decisions apart from
actions is one of the best habits you can learn. `Literal["send", "hold"]` tells mypy that only these two words
can come back.

```python
# file: tests/unit/test_storm_guard.py
"""Storm guard and flapping decisions (pure)."""

from datetime import UTC, datetime, timedelta

from sentinel.incidents.storm_guard import notify_decision, should_reopen, window_end

NOW = datetime(2026, 12, 15, 10, 0, tzinfo=UTC)


def test_tenth_sends_eleventh_holds():
    assert notify_decision(0, 10) == "send"
    assert notify_decision(9, 10) == "send"
    assert notify_decision(10, 10) == "hold"
    assert notify_decision(25, 10) == "hold"


def test_reopen_inside_window():
    assert should_reopen(NOW - timedelta(seconds=299), NOW, 300) is True
    assert should_reopen(NOW - timedelta(seconds=300), NOW, 300) is True
    assert should_reopen(NOW - timedelta(seconds=301), NOW, 300) is False
    assert should_reopen(None, NOW, 300) is False


def test_window_end():
    assert window_end(NOW, 300) == NOW + timedelta(seconds=300)
```

Look at the edges: 9 sent means the tenth may go, 10 sent means the eleventh is held; exactly 300 seconds still
counts as "within the window". Edges are where bugs live, so test them.

### Step 3: a column that remembers the digest
When held emails finally go out in a digest, their rows must not be counted again as ten fresh emails, or a storm
that is over would keep holding mail. Each such row gets the id of the digest job that sent it. Add the column at
the end of the `notifications` table:

```python
# add to: src/sentinel/db/tables.py (inside the notifications Table, after the job_id column)
    # Set when a held row went out inside a digest: such rows are not counted again
    # by the storm guard (the digest row itself is).
    Column("digest_job_id", BigInteger, nullable=True),
```

A new column needs a **migration** (chapter 3). Let Alembic write it by comparing `tables.py` with the database,
then tidy it the way the project does, because generated code fails ruff's defaults:

```bash
docker compose --profile core up -d mariadb
uv run alembic revision --autogenerate --rev-id 0002 -m notification_digest_job
uv run ruff check --fix . && uv run ruff format .
```

Always read what was generated. It should look like this (your `Create Date` differs):

```python
# file: migrations/versions/0002_notification_digest_job.py
"""notification_digest_job

Revision ID: 0002
Revises: 0001
Create Date: 2026-12-15 03:40:38.039437

"""

from collections.abc import Sequence

import sqlalchemy as sa
from alembic import op

# revision identifiers, used by Alembic.
revision: str = "0002"
down_revision: str | Sequence[str] | None = "0001"
branch_labels: str | Sequence[str] | None = None
depends_on: str | Sequence[str] | None = None


def upgrade() -> None:
    """Upgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.add_column(
        "notifications", sa.Column("digest_job_id", sa.BigInteger(), nullable=True)
    )
    # ### end Alembic commands ###


def downgrade() -> None:
    """Downgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_column("notifications", "digest_job_id")
    # ### end Alembic commands ###
```

`down_revision = "0001"` chains it after the first migration. `downgrade` is the way back. Apply it with
`uv run sentinel migrate`. The tests need nothing extra: the `engine` fixture from chapter 3 runs every
migration on the empty `sentinel_test` database, 0002 included.

### Step 4: the digest email
```python
# add to: src/sentinel/notify/messages.py (at the end)
def render_digest(
    incidents: list[Incident], window_end: datetime, settings: Settings
) -> EmailMessage:
    msg = _base(
        settings, f"[Sentinel] {len(incidents)} warnings held during an alert storm"
    )
    stamp = int(window_end.timestamp())
    msg["Message-ID"] = f"<sentinel-digest-{stamp}@{_domain(settings.mail_from)}>"
    lines = [
        (
            f"More than {settings.storm_limit} warnings were due within "
            f"{settings.storm_window_s} seconds, so these were held and are sent together."
        ),
        f"Window ended: {utc_text(window_end)}",
        "",
    ]
    for inc in incidents:
        state = "resolved" if inc.status == "resolved" else "problem"
        lines.append(
            f"- [{_severity_word(inc)}] {one_line(inc.subject)}: {one_line(inc.title)} "
            f"({state}, started {utc_text(inc.opened_at)}, incident #{inc.id})"
        )
    msg.set_content("\n".join(lines) + "\n")
    return msg
```

It reuses `_base` and `one_line` from chapter 7, so the digest is protected against header tricks in the same
way. Each line shows the incident's state *now*: a problem that ended while it was held says "resolved".

### Step 5: hold, then summarise
Replace the whole file with the real one.

```python
# file: src/sentinel/handlers/notify_email.py
"""notify_email and notify_digest jobs: storm guard, send, record.

Delivery is at least once: the email is sent, then its row is written in the job's
transaction. A crash between the two sends that one email again on the retry; a
re-run after the commit finds the row for its job id and sends nothing.
"""

import logging
from datetime import UTC, datetime
from typing import Any

from sqlalchemy import func, insert, select, text, update
from sqlalchemy.engine import Connection

from sentinel.db.tables import jobs, notifications
from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.incidents.storm_guard import notify_decision, window_end
from sentinel.notify.messages import render_digest, render_email
from sentinel.queue.repository import enqueue

log = logging.getLogger(__name__)


def _db_now(conn: Connection) -> datetime:
    value = conn.execute(select(func.now(6))).scalar_one()
    return value.replace(tzinfo=UTC)


def _done_by_job(conn: Connection, job_id: int) -> bool:
    found = conn.execute(
        select(notifications.c.id).where(notifications.c.job_id == job_id)
    ).first()
    return found is not None


def _job_status(conn: Connection, job_id: int) -> str | None:
    return conn.execute(select(jobs.c.status).where(jobs.c.id == job_id)).scalar()


def _sent_in_window(conn: Connection, window_s: int) -> int:
    """Emails that went out in the window: single emails and digests, each counted once."""
    return int(
        conn.execute(
            text(
                "SELECT COUNT(*) FROM notifications WHERE status = 'sent' "
                "AND digest_job_id IS NULL AND sent_at >= NOW(6) - INTERVAL :w SECOND"
            ),
            {"w": int(window_s)},
        ).scalar_one()
    )


def slot_end(now: datetime, window_s: int) -> datetime:
    """End of the fixed window slot `now` falls in. Every hold in one slot shares
    one digest job (dedup key digest:<slot end>), however many workers run."""
    start = int(now.timestamp()) // window_s * window_s
    return window_end(datetime.fromtimestamp(start, UTC), window_s)


def handle_notify_email(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    conn, settings = ctx.conn, ctx.settings
    if _done_by_job(conn, ctx.job_id):
        log.info(
            "notification already recorded for this job", extra={"job_id": ctx.job_id}
        )
        return
    kind = payload["kind"]
    if kind not in ("problem", "resolved"):
        raise ValueError(f"unknown notification kind {kind!r}")
    incident_id = int(payload["incident_id"])
    inc = incidents.get(conn, incident_id)
    if inc is None:
        raise LookupError(f"incident {incident_id} not found")

    decision = notify_decision(
        _sent_in_window(conn, settings.storm_window_s), settings.storm_limit
    )
    if decision == "send":
        ctx.mailer(render_email(inc, kind, settings))
        conn.execute(
            insert(notifications).values(
                incident_id=inc.id,
                kind=kind,
                status="sent",
                sent_at=func.now(6),
                job_id=ctx.job_id,
            )
        )
        log.info("email sent", extra={"incident_id": inc.id, "kind": kind})
        return

    conn.execute(
        insert(notifications).values(
            incident_id=inc.id, kind=kind, status="held", job_id=ctx.job_id
        )
    )
    now = _db_now(conn)
    end = slot_end(now, settings.storm_window_s)
    stamp = end.isoformat()
    queued = enqueue(
        conn,
        "notify_digest",
        "alerts",
        {"window_end": stamp},
        dedup_key=f"digest:{stamp}",
        available_at=end,
    )
    if not queued.created and _job_status(conn, queued.job_id) in ("done", "dead"):
        # The digest for this slot already ran (or died): queue another, so this row
        # and any other row still held go out.
        enqueue(
            conn,
            "notify_digest",
            "alerts",
            {"window_end": stamp},
            dedup_key=f"digest:{stamp}:after:{ctx.job_id}",
            available_at=now,
        )
    log.warning(
        "storm guard: email held for the digest",
        extra={"incident_id": inc.id, "kind": kind, "window_end": stamp},
    )


def handle_notify_digest(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    conn = ctx.conn
    if _done_by_job(conn, ctx.job_id):
        return
    held = conn.execute(
        select(notifications.c.id, notifications.c.incident_id)
        .where(notifications.c.status == "held")
        .order_by(notifications.c.id)
        .with_for_update()
    ).all()
    if not held:
        log.info("digest: nothing held")
        return
    found = [incidents.get(conn, row.incident_id) for row in held]
    items = [inc for inc in found if inc is not None]
    try:
        end = datetime.fromisoformat(payload["window_end"])
    except KeyError, TypeError, ValueError:
        end = _db_now(conn)
    ctx.mailer(render_digest(items, end, ctx.settings))
    conn.execute(
        update(notifications)
        .where(notifications.c.id.in_([row.id for row in held]))
        .values(status="sent", sent_at=func.now(6), digest_job_id=ctx.job_id)
    )
    conn.execute(
        insert(notifications).values(
            incident_id=None,
            kind="digest",
            status="sent",
            sent_at=func.now(6),
            job_id=ctx.job_id,
        )
    )
    log.info("digest sent", extra={"count": len(items)})
```

How it fits together:
- **Counting.** `_sent_in_window` counts rows with status `sent` in the last `storm_window_s` seconds. Rows that
  went out inside a digest have `digest_job_id` set and are skipped; the digest's own row (kind `digest`) counts
  as one email. So a storm of 50 counts as 11 emails: 10 single ones and 1 digest.
- **Holding.** Over the limit, the row is written with status `held` and no email goes out.
- **One digest per slot.** Time is cut into fixed **slots** of `storm_window_s` seconds, counted from 1970 (epoch
  seconds divided by the window). `slot_end` finds the end of the current slot. Every hold in one slot asks for a
  `notify_digest` job with the same key, `digest:<slot end>`, so the queue keeps only one. `available_at=end`
  makes the job wait until the slot ends: the queue from chapter 4 is also our alarm clock.
- **Database time.** `_db_now` asks MariaDB for the time instead of reading the computer's clock, so the slot and
  the `NOW(6)` in the count use one clock.
- **No stranded email.** If the digest for this slot already ran (or died), the queue answers `created=False`
  and no new job would come. The handler then queues a second digest with its own key, due at once.
- **The digest job** locks every `held` row (`with_for_update`), sends one email listing them, marks them `sent`
  with its own job id in `digest_job_id`, and records itself as a `digest` row. Like the single email, it checks
  `_done_by_job` first, so running it twice sends nothing twice.
- `except KeyError, TypeError, ValueError:` is not a typo. Since Python 3.14 the brackets around several
  exception types may be left out. A missing or bad `window_end` falls back to the database time.

### Step 6: flapping
Replace the whole file. New since chapter 7: the import of `should_reopen` and the block in `apply_problem` that
reopens a recently resolved incident.

```python
# file: src/sentinel/handlers/incident_flow.py
"""Shared problem/recovery rules for every event source (Zabbix and generic events).

- A problem whose incident is already open does nothing.
- A problem whose trigger resolved within the storm window reopens that incident
  (flap_count + 1) and sends nothing.
- Otherwise a new incident opens; at or above min_severity a notification is queued.
- A recovery resolves the incident and queues a "resolved" email only when a
  "problem" email was queued for it. A recovery for an incident Sentinel never
  recorded does nothing (the job still finishes).

`event_ref` is the source's own id for the problem event. One incident can cover
several (each flap brings a new Zabbix event id), so they are kept in
detail["event_ids"] and a recovery for any of them finds the incident.
"""

import logging
from datetime import datetime
from typing import Any

from sqlalchemy import select
from sqlalchemy.engine import Connection

from sentinel.db.tables import jobs
from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.incidents.repository import Incident
from sentinel.incidents.storm_guard import should_reopen
from sentinel.queue.repository import enqueue
from sentinel.receiver.schemas import Severity

log = logging.getLogger(__name__)
ALERTS = "alerts"


def notify_key(incident_id: int, kind: str) -> str:
    return f"notify:{incident_id}:{kind}"


def _queue_notification(conn: Connection, incident_id: int, kind: str) -> None:
    enqueue(
        conn,
        "notify_email",
        ALERTS,
        {"incident_id": incident_id, "kind": kind},
        dedup_key=notify_key(incident_id, kind),
    )


def _problem_was_queued(conn: Connection, incident_id: int) -> bool:
    found = conn.execute(
        select(jobs.c.id).where(jobs.c.dedup_key == notify_key(incident_id, "problem"))
    ).first()
    return found is not None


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
    """Returns the incident opened or reopened, or None when nothing changed."""
    conn = ctx.conn
    if find_for_event(conn, source_key, trigger_key, event_ref) is not None:
        log.info("repeat problem ignored", extra={"source_key": source_key})
        return None
    latest = incidents.latest_by_trigger_key(conn, trigger_key)
    if (
        latest is not None
        and latest.status == "resolved"
        and should_reopen(latest.resolved_at, at, ctx.settings.storm_window_s)
    ):
        new_detail = {
            **latest.detail,
            "event_ids": [*latest.detail.get("event_ids", []), event_ref],
        }
        incidents.reopen(conn, latest.id, new_detail)
        log.info("flapping incident reopened", extra={"incident_id": latest.id})
        return incidents.get(conn, latest.id)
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
    floor = Severity.parse(ctx.settings.min_severity)
    if severity >= floor:
        _queue_notification(conn, inc.id, "problem")
    log.info(
        "incident opened",
        extra={
            "incident_id": inc.id,
            "severity": inc.severity,
            "notify": severity >= floor,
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
    if _problem_was_queued(conn, inc.id):
        _queue_notification(conn, inc.id, "resolved")
    log.info("incident resolved", extra={"incident_id": inc.id})
    return incidents.get(conn, inc.id)
```

Follow one flapping trigger through it:
1. Problem (event 1201) opens incident 7 and queues its "problem" email.
2. Recovery resolves incident 7 and queues its "resolved" email.
3. Within 5 minutes the trigger fires again, as a **new** event 1203. No incident has that event, but the latest
   incident for the same `trigger_key` was resolved 30 seconds ago, so `should_reopen` says yes.
   `incidents.reopen` (in `incidents/repository.py` since chapter 6) sets it back to `problem`, clears
   `resolved_at`, adds 1 to `flap_count`, and stores 1203 in `detail["event_ids"]`. No email is queued.
4. The recovery of 1203 finds incident 7 through `event_ids` and resolves it. `_queue_notification` asks for
   `notify:7:resolved` again, and the queue says that key already exists. Still one pair of emails.

A trigger that fires again *after* the window opens a new incident, with `flap_count` 0. So the line "Fired
again 1 time(s) within the storm window", which chapter 7 prepared, shows only in an email rendered after a
reopen: one that was still waiting in the queue when the flap happened, for example held in a storm or delayed
while the worker was down. `queue_index` and its calls are still left out until chapter 11.

### Step 7: register the digest job
```python
# file: src/sentinel/worker/registry.py
"""Job type to handler. Each lane has its own worker process (see compose.yaml)."""

from collections.abc import Callable
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.notify_email import handle_notify_digest, handle_notify_email
from sentinel.handlers.zabbix_event import handle_zabbix_event

Handler = Callable[[HandlerContext, dict[str, Any]], None]

HANDLERS: dict[str, Handler] = {
    "zabbix_event": handle_zabbix_event,
    "generic_event": handle_generic_event,
    "notify_email": handle_notify_email,
    "notify_digest": handle_notify_digest,
}
```

### Step 8: tests
Every setting that chapter 2's settings tests waited for now exists. Add the real first test, which pins the
defaults of the queue (chapter 4) and of the email rules (chapters 7 and 8):

```python
# add to: tests/unit/test_settings.py (after the import line, before the first test)
def test_defaults_match_spec(monkeypatch):
    for k in ("DB_URL", "ZABBIX_TOKEN", "EVENTS_TOKEN"):
        monkeypatch.setenv(f"SENTINEL_{k}", "x" * 16)
    s = Settings(_env_file=None)
    assert (s.min_severity, s.storm_limit, s.storm_window_s) == ("high", 10, 300)
    assert (s.max_attempts, s.backoff_base_s, s.backoff_cap_s, s.lock_timeout_s) == (
        8,
        10,
        600,
        300,
    )
```

and put back the real last line of `test_example_env_parses_back_into_settings`, in place of the token check:

```python
# add to: tests/unit/test_settings.py (replace the last line of test_example_env_parses_back_into_settings)
    assert s.storm_limit == 10 and s.smtp_host is None and s.smtp_starttls is True
```

The digest email, at the end of the unit tests from chapter 7. Change the import line to bring in
`render_digest` too:

```python
# add to: tests/unit/test_messages.py (replace the messages import; add the test at the end)
from sentinel.notify.messages import message_id, render_digest, render_email


def test_digest_lists_incidents():
    end = datetime(2026, 12, 15, 15, 5, tzinfo=UTC)
    items = [incident(id=i, title=f"T{i}") for i in range(1, 4)]
    msg = render_digest(items, end, make_settings())
    assert msg["Subject"] == "[Sentinel] 3 warnings held during an alert storm"
    body = msg.get_content()
    assert all(f"T{i}" in body for i in range(1, 4))
    assert "2026-12-15 15:05:00 UTC" in body
```

The storm itself, in the integration tests from chapter 7. Replace two import lines, then add the tests at the
end. A window of 86400 seconds (one day) keeps the whole test inside one slot, whatever the time of day.

```python
# add to: tests/integration/test_notify.py (replace the two imports; add the tests at the end)
from sentinel.handlers.notify_email import handle_notify_digest, handle_notify_email
from tests.helpers import FakeMailer, make_ctx, make_settings, queued


def test_eleventh_in_window_is_held_and_one_digest_job_queued(engine):
    mailer = FakeMailer()
    settings = make_settings(storm_window_s=86400)  # one slot for the whole test
    with engine.begin() as conn:
        for n in range(1, 13):
            inc = new_incident(conn, n)
            handle_notify_email(
                make_ctx(conn, 100 + n, mailer=mailer, settings=settings),
                {"incident_id": inc.id, "kind": "problem"},
            )
        statuses = [r.status for r in rows(conn)]
        digests = queued(conn, "notify_digest")
    assert len(mailer.sent) == 10
    assert statuses == ["sent"] * 10 + ["held"] * 2
    assert len(digests) == 1
    assert digests[0].dedup_key.startswith("digest:") and digests[0].lane == "alerts"


def hold_two(conn, mailer, settings):
    for n in range(1, 13):
        inc = new_incident(conn, n)
        handle_notify_email(
            make_ctx(conn, 100 + n, mailer=mailer, settings=settings),
            {"incident_id": inc.id, "kind": "problem"},
        )
    return queued(conn, "notify_digest")[0]


def test_digest_sends_once_and_marks_sent(engine):
    mailer = FakeMailer()
    settings = make_settings(storm_window_s=86400)
    with engine.begin() as conn:
        digest_job = hold_two(conn, mailer, settings)
        handle_notify_digest(
            make_ctx(conn, digest_job.id, mailer=mailer, settings=settings),
            dict(digest_job.payload),
        )
        got = rows(conn)
    assert len(mailer.sent) == 11
    assert (
        mailer.sent[-1]["Subject"] == "[Sentinel] 2 warnings held during an alert storm"
    )
    assert [r.status for r in got] == ["sent"] * 12 + ["sent"]
    assert got[-1].kind == "digest" and got[-1].incident_id is None
    assert got[-1].job_id == digest_job.id
    assert [r.digest_job_id for r in got[10:12]] == [digest_job.id] * 2


def test_digested_rows_do_not_count_toward_next_window(engine):
    mailer = FakeMailer()
    settings = make_settings(storm_window_s=86400)
    with engine.begin() as conn:
        digest_job = hold_two(conn, mailer, settings)
        handle_notify_digest(
            make_ctx(conn, digest_job.id, mailer=mailer, settings=settings),
            dict(digest_job.payload),
        )
        # 10 single emails + 1 digest counted; the 2 digested rows are not.
        conn.execute(text("UPDATE notifications SET sent_at = NOW(6) - INTERVAL 2 DAY"))
        inc = new_incident(conn, 50)
        handle_notify_email(
            make_ctx(conn, 500, mailer=mailer, settings=settings),
            {"incident_id": inc.id, "kind": "problem"},
        )
    assert len(mailer.sent) == 12


def test_hold_after_digest_finished_queues_a_new_digest(engine):
    mailer = FakeMailer()
    settings = make_settings(storm_window_s=86400)
    with engine.begin() as conn:
        digest_job = hold_two(conn, mailer, settings)
        conn.execute(
            update(jobs).where(jobs.c.id == digest_job.id).values(status="dead")
        )
        inc = new_incident(conn, 60)
        handle_notify_email(
            make_ctx(conn, 600, mailer=mailer, settings=settings),
            {"incident_id": inc.id, "kind": "problem"},
        )
        digests = queued(conn, "notify_digest")
    assert len(digests) == 2 and digests[1].status == "pending"
```

The real file has two more digest tests: running the digest job twice sends once, and a digest with nothing held
sends nothing.

Finally the flapping tests, the three that chapter 7 left out of the handler tests. They go after
`test_repeat_recovery_is_noop`, as in the real file, but anywhere in the file works. `problem(event_id, t)` and
`recovery(problem_id, event_id, t)` build Zabbix events `t` seconds after a fixed start time.

```python
# add to: tests/integration/test_event_handlers.py (after test_repeat_recovery_is_noop)
def test_flap_within_window_reopens_silently(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem("1201", t=0))
        handle_zabbix_event(make_ctx(conn), recovery("1201", "1202", t=30))
        handle_zabbix_event(make_ctx(conn), problem("1203", t=60))
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.status == "problem" and inc.flap_count == 1
        assert inc.resolved_at is None
        assert incidents.get_by_source_key(conn, "zabbix:1203") is None
        # The new event's recovery finds the reopened incident, and sends nothing more.
        handle_zabbix_event(make_ctx(conn), recovery("1203", "1204", t=90))
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.status == "resolved"
        assert [n.payload["kind"] for n in queued(conn, "notify_email")] == [
            "problem",
            "resolved",
        ]


def test_flap_three_times_counts_two(engine):
    with engine.begin() as conn:
        for i in range(3):
            handle_zabbix_event(make_ctx(conn), problem(str(1300 + 2 * i), t=40 * i))
            handle_zabbix_event(
                make_ctx(conn),
                recovery(str(1300 + 2 * i), str(1301 + 2 * i), t=40 * i + 20),
            )
        inc = incidents.get_by_source_key(conn, "zabbix:1300")
        assert inc is not None and inc.flap_count == 2
        assert len(queued(conn, "notify_email")) == 2


def test_flap_after_window_opens_new_incident(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem("1201", t=0))
        handle_zabbix_event(make_ctx(conn), recovery("1201", "1202", t=30))
        handle_zabbix_event(make_ctx(conn), problem("1203", t=30 + 301))
        old = incidents.get_by_source_key(conn, "zabbix:1201")
        new = incidents.get_by_source_key(conn, "zabbix:1203")
        assert old is not None and old.status == "resolved" and old.flap_count == 0
        assert new is not None and new.status == "problem"
        assert len(queued(conn, "notify_email")) == 3
```

The first follows the four steps above. The second flaps three times and counts 2 (the first firing is not a
flap). The third waits 301 seconds, one more than the window, and gets a new incident and a new email.

## Check it works
Run the four checks. Then rebuild, so the containers get the new code, and make a storm. The image has the
migration too; `uv run sentinel migrate` in step 3 has already applied it to the database. Use the `event`
helper from chapter 5 and `db` from chapter 3 again.

```bash
docker compose --profile core --profile mail-test up -d --build
for n in $(seq 101 115); do event $n problem high "server-$n" "Unreachable"; done
sleep 20
db "SELECT kind, status, digest_job_id IS NOT NULL AS in_digest, COUNT(*) FROM notifications GROUP BY 1, 2, 3"
```

At most 10 emails go out (fewer if you sent some in the last 5 minutes) and the rest are `held`. When the
current 5-minute slot ends, <http://localhost:8025> shows one digest, `[Sentinel] 5 warnings held during an alert
storm` or similar. Run the query again: the held rows are now `sent` with `in_digest` 1, and there is one row of
kind `digest`.

Now a flapping trigger, well after the storm (more than 5 minutes later, or the storm guard holds these too):

```bash
event 200 problem high db-server "Down"; sleep 3
event 200 recovery high db-server "Down"; sleep 3
event 201 problem high db-server "Down"; sleep 3
event 201 recovery high db-server "Down"; sleep 3
db "SELECT id, status, flap_count FROM incidents WHERE subject = 'db-server'"
```

One incident with `flap_count` 1, and only one pair of emails in Mailpit. (*Unverified*: these steps were not
run for this tutorial. The real project's phase 2 sign-off did both checks on the testbed; see the last lesson
below.)

**You now have a complete alerting product.** Commit, and mark the moment with a **tag**, a name for this exact
version:

```bash
git add -A && git commit -m "feat: storm guard" && git tag v0.1.0
```

This tutorial numbers its own tags. The real project tagged one version per phase at first: `v0.1.0` after the
foundations (chapters 2-4) and `v0.2.0` after Zabbix to email (chapters 5-9). The tags went on through `v0.5.0`
(phase 5) and `v0.7.0` (phase 6). Two kinds of tag are not phases: `v0.6.0` is the chat page redo, and `v0.7.1` to
`v0.7.4` are fixes ([chapter 1](01-big-picture-and-tools.md) has the table).

## Lessons from the real build
- **Held email must never be stranded.** The phase 2 review (commit `2531cd9`) found a gap: an email held after
  its slot's digest had already run (or died) would wait for ever, because the queue refused a second job with
  the same key. The fix is the second `enqueue` with the key `digest:<slot end>:after:<job id>`, and a test
  (`test_hold_after_digest_finished_queues_a_new_digest`) keeps it.
- **Count each email once.** The same commit that built the storm guard (`81c8f33`) added migration 0002 for
  `digest_job_id`: rows sent inside a digest are not counted again, the digest itself counts as one. Without it,
  the end of a storm would look like a new storm.
- **One worker keeps the count honest.** We count, then send. Two `alerts` workers could both count 9 and both
  send, and two could both reopen the same flapping incident. Neither takes a lock, so the real project runs
  exactly one `worker-alerts` and says so in its design and README. Scaling it out needs a lock first.
- **Test the edges on the real system.** The phase 2 sign-off (phase 2 ledger, step 2.8) made a real Zabbix
  trigger fire and clear three times within the window: one incident, `flap_count` 2, and still only one pair of
  emails. Then it sent 12 High events through `/events` right after 4 other emails: 6 were sent (10 in the
  window), 6 were held, and one digest, "6 warnings held during an alert storm", went out at the slot end.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/incidents/storm_guard.py` | Same path, same file |
| `src/sentinel/handlers/notify_email.py` | Same path, same file |
| `src/sentinel/handlers/incident_flow.py` | Same path; the real file also has `queue_index` (chapter 11) |
| `src/sentinel/notify/messages.py` | Same path; the real file also has `render_em_day`, the phase 5 daily summary email, and imports `Any` for it |
| `src/sentinel/worker/registry.py` | Same path; chapters 10 and 11 add job types. The real one has since replaced `clickhouse_check` with `em_day`, `index_em_day` and `em_day_mail` |
| `digest_job_id` | `src/sentinel/db/tables.py` and `migrations/versions/0002_notification_digest_job.py` |
| Tests | `tests/unit/test_storm_guard.py`, `tests/unit/test_messages.py` (which also has `test_em_day_email` for phase 5), `tests/integration/test_notify.py`, `tests/integration/test_event_handlers.py` |
| The rules | [design.md, behaviour rules](../architecture/design.md#behaviour-rules) |

Next: [chapter 9, Zabbix](09-zabbix.md).
