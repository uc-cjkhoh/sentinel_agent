---
components: [src/sentinel/notify/messages.py, src/sentinel/notify/smtp_mail.py, src/sentinel/handlers/notify_email.py, src/sentinel/handlers/incident_flow.py, src/sentinel/worker/main.py, src/sentinel/worker/registry.py, tests/helpers.py, compose.yaml]
---
# Chapter 7: Email

**You will:** send one clear email when a problem starts and one when it ends.
**Before this:** [chapter 6](06-worker-and-incidents.md).

## The problem
We know about incidents, but nobody gets told. Three things make "just send an email" harder than it looks:
- A problem and its solution should sit together in the inbox, not as two unrelated messages.
- The text comes from other programs, so it may contain tricks.
- We must never send test emails to real people while building.

## The options
**How do we reach people?**

| Option | Good | Bad for us |
|---|---|---|
| SMS | Hard to miss | Costs money per message, needs a provider |
| Chat app (Teams, Slack) | Where people already are | See below |
| **Email** | Everyone has it; needs only a mail server | Easy to ignore when there is too much |

**How do we test without real mailboxes?** **Mailpit** is a pretend mail server. It accepts every email, delivers
none, and shows them on a web page.

## Why this one
- **The project recorded:** Microsoft Teams came first ([D11](../decisions/d11-teams-phased-delivery.md)). A
  chatbot there needed a public internet address, registrations with Microsoft and an administrator's approval.
  The user replaced it with email and a small web page "to keep things simple"
  ([D17](../decisions/d17-email-warnings-web-chat.md)).
- **In general:** a choice that depends on three other teams is slower than one you can finish today.

## Build it
Five pieces: settings, the text of the email, the code that sends it, the job that ties them together, and the
rule that decides which incidents get an email at all.

### Step 1: settings
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    smtp_host: str | None = None
    smtp_port: int = 587
    smtp_user: str | None = None
    smtp_password: SecretStr | None = None
    smtp_starttls: bool = True
    smtp_timeout_s: float = 10
    mail_from: str | None = None
    mail_to: str | None = None  # comma-separated addresses
    min_severity: str = "high"
```

```python
# add to: src/sentinel/settings.py (inside the class, after the _token_long_enough validator)
    @field_validator("min_severity")
    @classmethod
    def _known_severity(cls, value: str) -> str:
        from sentinel.receiver.schemas import Severity

        return Severity.parse(value).name.lower()
```

- **SMTP** is the language mail servers speak. A program hands its email to an SMTP server (the **relay**), and
  the relay delivers it.
- **STARTTLS** switches the connection to encrypted. The defaults (port 587, STARTTLS on) suit a real company
  relay. Mailpit speaks plain SMTP on port 1025, so we turn it off for testing.
- `mail_to` takes several addresses separated by commas.
- `min_severity` is the floor: only incidents at this severity or above send an email. All of them are still
  stored. The validator turns `"High"` or `"4"` into `"high"` and refuses a word it does not know, so a typo in
  `.env` stops the program at start instead of silently sending nothing.
- The `import` sits inside the function, so `settings.py` loads `receiver/schemas.py` (chapter 5) only when this
  check runs. The code records no reason for that; it does no harm, and `Severity` stays defined in one place.

The real file lists these fields right after `events_token`, before the queue settings. The order changes
nothing in how the program runs, only the order of the lines in the generated `.env.example`. Put the Mailpit values in `.env`, and regenerate the example file:

```bash
cat >> .env <<'EOF_ENV'
SENTINEL_SMTP_HOST=mailpit
SENTINEL_SMTP_PORT=1025
SENTINEL_SMTP_STARTTLS=false
SENTINEL_MAIL_FROM=sentinel@example.test
SENTINEL_MAIL_TO=oncall@example.test
EOF_ENV
uv run sentinel settings --example > .env.example
```

`mailpit` is the name of a compose service (step 6), so only programs inside compose can reach it. That is fine:
the worker runs there.

### Step 2: write the email
```python
# file: src/sentinel/notify/messages.py
"""Builds warning, resolved and digest emails. No outside calls.

Plain text only, never HTML. Every value that goes into a header has CR and LF
replaced, so an event field cannot add a header. The Message-ID is fixed per
incident and kind, and a resolved email replies to the problem email, so mail
clients show them as one thread.
"""

from datetime import UTC, datetime
from email.message import EmailMessage
from email.utils import format_datetime, parseaddr
from typing import Literal

from sentinel.incidents.repository import Incident
from sentinel.settings import Settings

FALLBACK_DOMAIN = "sentinel.invalid"
Kind = Literal["problem", "resolved"]


def one_line(value: object) -> str:
    return str(value).replace("\r", " ").replace("\n", " ")


def utc_text(value: datetime) -> str:
    return value.astimezone(UTC).strftime("%Y-%m-%d %H:%M:%S UTC")


def _domain(mail_from: str | None) -> str:
    address = parseaddr(mail_from or "")[1]
    domain = address.rpartition("@")[2]
    return domain if address and domain else FALLBACK_DOMAIN


def message_id(incident_id: int, kind: str, mail_from: str | None) -> str:
    return f"<sentinel-incident-{incident_id}-{kind}@{_domain(mail_from)}>"


def recipients(settings: Settings) -> list[str]:
    return [a.strip() for a in (settings.mail_to or "").split(",") if a.strip()]


def _base(settings: Settings, subject: str) -> EmailMessage:
    msg = EmailMessage()
    msg["From"] = settings.mail_from or f"sentinel@{FALLBACK_DOMAIN}"
    msg["To"] = ", ".join(recipients(settings))
    msg["Subject"] = one_line(subject)
    msg["Date"] = format_datetime(datetime.now(UTC))
    return msg


def _severity_word(incident: Incident) -> str:
    return incident.severity_level.name.replace("_", " ")


def render_email(incident: Incident, kind: Kind, settings: Settings) -> EmailMessage:
    prefix = "[Sentinel] RESOLVED" if kind == "resolved" else "[Sentinel]"
    subject = (
        f"{prefix} {_severity_word(incident)} {one_line(incident.subject)}: "
        f"{one_line(incident.title)}"
    )
    msg = _base(settings, subject)
    msg["Message-ID"] = message_id(incident.id, kind, settings.mail_from)
    if kind == "resolved":
        parent = message_id(incident.id, "problem", settings.mail_from)
        msg["In-Reply-To"] = parent
        msg["References"] = parent

    detail = incident.detail
    lines = [
        "Sentinel Agent warning" if kind == "problem" else "Sentinel Agent: resolved",
        "",
        f"Severity: {incident.severity_level.label}",
        f"Subject: {one_line(incident.subject)}",
        f"Problem: {one_line(incident.title)}",
    ]
    if detail.get("item_value") not in (None, ""):
        lines.append(f"Value: {one_line(detail['item_value'])}")
    if detail.get("value") is not None:
        lines.append(f"Value: {one_line(detail['value'])}")
    if detail.get("detail"):
        lines.append(f"Detail: {one_line(detail['detail'])}")
    lines.append(f"Started: {utc_text(incident.opened_at)}")
    if kind == "resolved" and incident.resolved_at is not None:
        lines.append(f"Resolved: {utc_text(incident.resolved_at)}")
    if incident.flap_count:
        lines.append(
            f"Fired again {incident.flap_count} time(s) within the storm window"
        )
    lines.append(f"Incident: #{incident.id} ({one_line(incident.source)})")
    if detail.get("event_url"):
        lines.append(f"Open in Zabbix: {one_line(detail['event_url'])}")
    msg.set_content("\n".join(lines) + "\n")
    return msg
```

The ideas in it:
- **Header injection.** An email header ends at a line break. If a trigger name contained
  `"CPU high\r\nBcc: someone@else"`, a careless program would add a hidden `Bcc` header. `one_line` replaces
  every CR and LF with a space before a value goes into the subject.
- **Threads.** Every email has a `Message-ID`. Ours is fixed: `<sentinel-incident-7-problem@example.test>`. The
  resolved email says `In-Reply-To` that id, and mail programs show the two together. The part after `@` comes
  from `mail_from`, with `sentinel.invalid` as a fallback (`.invalid` is a name reserved for "not a real domain").
- **Plain text, built from fields.** Each line comes from a known field of the incident. The `Value`, `Detail`
  and `Open in Zabbix` lines appear only when that source sent them: Zabbix sends `item_value` and `event_url`
  (chapter 9), a generic event sends `detail`, a ClickHouse check sends `value` (chapter 10).
- `incident.severity_level` is the `Severity` from chapter 5. `.name` gives `HIGH` for the subject, `.label`
  gives `High` for the body.
- `flap_count` is always 0 until chapter 8, so that line stays quiet for now.

The real file also has `render_digest`, the summary email. It needs settings from chapter 8, so chapter 8 adds
it. It has one more function, `render_em_day`, the daily summary of phase 5 ([chapter 10](10-clickhouse-checks.md)
explains where that came from). Its import line is `from typing import Any, Literal`; only `render_em_day` uses
`Any`, so the block above keeps `Literal` alone (an unused import would fail `ruff check`).

### Step 3: send it
```python
# file: src/sentinel/notify/smtp_mail.py
"""Sends one email through the SMTP relay (standard-library smtplib)."""

import smtplib
from email.message import EmailMessage

from sentinel.notify.messages import recipients
from sentinel.settings import Settings


class MailError(Exception):
    """Sending failed; the job is retried. The text never holds a password."""


def send_email(settings: Settings, msg: EmailMessage) -> None:
    if not settings.smtp_host or not settings.mail_from or not recipients(settings):
        raise MailError("SMTP not configured")
    try:
        with smtplib.SMTP(
            settings.smtp_host, settings.smtp_port, timeout=settings.smtp_timeout_s
        ) as smtp:
            if settings.smtp_starttls:
                smtp.starttls()
            if settings.smtp_user:
                password = settings.smtp_password
                smtp.login(
                    settings.smtp_user,
                    "" if password is None else password.get_secret_value(),
                )
            smtp.send_message(msg)
    except smtplib.SMTPException as exc:
        # The server's reply text is left out: an auth error could echo what was sent.
        code = getattr(exc, "smtp_code", None)
        raise MailError(f"SMTP error {type(exc).__name__} code {code}") from None
    except OSError as exc:  # refused, unreachable, timed out
        raise MailError(
            f"SMTP connection failed: {type(exc).__name__}: {exc}"
        ) from None
```

- **The timeout.** Without one, a mail server that never answers would freeze the worker for ever.
- **One kind of error.** Every failure becomes a `MailError`. The worker from chapter 6 catches any exception,
  rolls back and retries the job later with backoff, so a mail server that is down for an hour loses nothing.
- **No secrets in errors.** The error text becomes the job's `last_error` and a log line. A mail server's
  "authentication failed" reply can repeat what was sent, so the reply text is dropped and only the error type
  and code are kept. `from None` also hides the original exception, which would carry the same text.
- **Not configured is an error, not a silent skip.** With no host, sender or recipient the job fails, and the
  failure shows in the queue.

### Step 4: the job that sends
```python
# file: src/sentinel/handlers/notify_email.py
"""notify_email jobs: send, record. Chapter 8 adds the storm guard and the digest.

Delivery is at least once: the email is sent, then its row is written in the job's
transaction. A crash between the two sends that one email again on the retry; a
re-run after the commit finds the row for its job id and sends nothing.
"""

import logging
from typing import Any

from sqlalchemy import func, insert, select
from sqlalchemy.engine import Connection

from sentinel.db.tables import notifications
from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.notify.messages import render_email

log = logging.getLogger(__name__)


def _done_by_job(conn: Connection, job_id: int) -> bool:
    found = conn.execute(
        select(notifications.c.id).where(notifications.c.job_id == job_id)
    ).first()
    return found is not None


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
```

The handler never calls `send_email` directly. It calls `ctx.mailer`, the field of `HandlerContext` that
chapter 6 left waiting. The worker fills it with the real sender (step 5), and the tests fill it with a fake that
only collects the emails.

**Why send first and record after?** Look at the order: the email goes out, then the `notifications` row is
written in the job's transaction, and the worker commits that row together with "job done".
- If sending fails, nothing is written, and the job is retried.
- If the job runs again after a successful commit (chapter 4: a job may run twice), `_done_by_job` finds the row
  with this job's id and sends nothing. The `job_id` column is unique, so there can only ever be one.
- One gap stays open. If the computer dies after sending but before the commit, the retry sends that email
  again. That cannot be closed, because an email cannot be un-sent. **A warning twice is better than a warning
  lost**, and the project's design accepts exactly this ("at-least-once delivery").

The real file has a second handler, `handle_notify_digest`, and the storm guard in the middle of this one. They
need `slot_end`, the digest email and a new column, so chapter 8 gives the whole real file.

### Step 5: decide who gets an email, and connect the mailer
Replace the whole file. New since chapter 6: `notify_key`, `_queue_notification`, `_problem_was_queued` and the
severity floor in `apply_problem`.

```python
# file: src/sentinel/handlers/incident_flow.py
"""Shared problem/recovery rules for every event source (Zabbix and generic events).

- A problem whose incident is already open does nothing.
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

Three rules live here:
- **The severity floor.** `Severity` is an `IntEnum`, so `severity >= floor` compares numbers: `HIGH` (4) passes a
  `high` floor, `WARNING` (2) does not. The incident is stored either way.
- **One email of each kind per incident.** The job's `dedup_key` is `notify:<incident id>:<kind>`. The queue
  (chapter 4) refuses a second job with the same key, so whatever happens, one incident gets at most one
  "problem" email and one "resolved" email.
- **No "resolved" without a "problem".** If the problem was below the floor, nobody heard about it, and an email
  saying it is over would only confuse. `_problem_was_queued` looks for the problem's job by its key.

The real file has two more things: the flapping rule in `apply_problem` (chapter 8) and `queue_index`, which
saves each change for the chatbot (chapter 11). The docstring loses its flapping line until chapter 8.

Register the new job type:

```python
# file: src/sentinel/worker/registry.py
"""Job type to handler. Each lane has its own worker process (see compose.yaml)."""

from collections.abc import Callable
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.notify_email import handle_notify_email
from sentinel.handlers.zabbix_event import handle_zabbix_event

Handler = Callable[[HandlerContext, dict[str, Any]], None]

HANDLERS: dict[str, Handler] = {
    "zabbix_event": handle_zabbix_event,
    "generic_event": handle_generic_event,
    "notify_email": handle_notify_email,
}
```

The real import line also brings in `handle_notify_digest` (chapter 8). Now give the worker the real mailer. In
chapter 6, `worker/main.py` used a stand-in `_no_mailer` that raised "email arrives in chapter 7". Replace the
whole file with the real one: the only changes are the two imports (`partial`, `send_email`), the line
`mailer = partial(send_email, settings)` in `run`, and `_no_mailer` is gone.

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
from functools import partial

import httpx
from sqlalchemy.engine import Connection, Engine
from sqlalchemy.exc import SQLAlchemyError

from sentinel.handlers import HandlerContext
from sentinel.notify.smtp_mail import send_email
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
    mailer = partial(send_email, settings)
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

`partial(send_email, settings)` makes a new function that already has `settings` filled in, so the handler only
passes the message: `ctx.mailer(msg)`.

### Step 6: the test mailbox
```yaml
# add to: compose.yaml (under services, after worker-alerts)
  # --- Test mailbox: catches every email, so nothing leaves the testbed. ---
  mailpit:
    image: axllent/mailpit:v1.35.1
    profiles: [mail-test]
    ports:
      - "127.0.0.1:8025:8025"  # web page and API; SMTP 1025 only inside compose
```

- Mailpit has its own **profile**, `mail-test`, so it starts only when you ask for it. A test mailbox has no
  place next to a real relay.
- Only the web page (8025) is published. The SMTP port 1025 stays inside compose, where the worker reaches it as
  `mailpit:1025`. This is why the settings say `mailpit`, and why `uv run sentinel worker` on your own computer
  could not send to it.
- The real file publishes 8025 on `0.0.0.0` (see [chapter 3](03-docker-and-database.md)). Mailpit has no login,
  so keep `127.0.0.1` on your own computer.

### Step 7: tests
First the shared test helpers. Replace the whole file with the real one: the new piece is `FakeMailer`, a stand-in
for `send_email` that keeps the emails in a list (or raises, to act out a broken mail server). `make_ctx` now
uses it as its default mailer, and `make_settings` has a sender, two recipients and a mail host, so the email
tests below have something to put in the headers.

```python
# file: tests/helpers.py
"""Shared test helpers: settings without .env, a handler context, payload builders."""

import json
from email.message import EmailMessage
from pathlib import Path
from typing import Any

import httpx
from sqlalchemy import select
from sqlalchemy.engine import Connection

from sentinel.db.tables import jobs
from sentinel.handlers import HandlerContext
from sentinel.settings import Settings

FIXTURES = Path(__file__).resolve().parent / "fixtures"


def make_settings(**over: Any) -> Settings:
    base: dict[str, Any] = {
        "db_url": "mysql+pymysql://unused@127.0.0.1:1/unused",
        "zabbix_token": "zabbix-test-token",
        "events_token": "events-test-token",
        "mail_from": "sentinel@example.test",
        "mail_to": "ops@example.test,oncall@example.test",
        "smtp_host": "smtp.example.test",
    }
    return Settings(_env_file=None, **{**base, **over})  # type: ignore[call-arg]


class FakeMailer:
    def __init__(self, fail: Exception | None = None) -> None:
        self.sent: list[EmailMessage] = []
        self.fail = fail

    def __call__(self, msg: EmailMessage) -> None:
        if self.fail is not None:
            raise self.fail
        self.sent.append(msg)


def make_ctx(conn: Connection, job_id: int = 1, **over: Any) -> HandlerContext:
    return HandlerContext(
        conn=conn,
        settings=over.pop("settings", make_settings()),
        http=over.pop("http", httpx.Client()),
        mailer=over.pop("mailer", FakeMailer()),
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

The real `tests/helpers.py` has two more classes after `queued`: `FakeClickHouse` and `FakeClickHouseResult`.
They came with phase 5, when the test ClickHouse was removed, and answer a query by a marker found in its SQL.
Chapter 10 builds its tests differently (its own small fake), so you do not need them here.

Unit tests for the email text. They need no database.

```python
# file: tests/unit/test_messages.py
"""Email content: subject, plain-text body, Message-ID, reply headers, no secrets."""

from datetime import UTC, datetime

from sentinel.incidents.repository import Incident
from sentinel.notify.messages import message_id, render_email
from tests.helpers import make_settings

SECRETS = {
    "zabbix_token": "zt-SECRET-1111111111",
    "events_token": "et-SECRET-2222222222",
    "smtp_password": "pw-SECRET-333",
    "smtp_user": "mailer",
}


def incident(**over) -> Incident:
    base = {
        "id": 7,
        "source": "zabbix",
        "source_key": "zabbix:1201",
        "trigger_key": "zabbix:23901",
        "severity": "high",
        "subject": "sentinel-testbed",
        "title": "Trigger file /tmp/sentinel_trigger exists",
        "status": "problem",
        "opened_at": datetime(2026, 12, 15, 15, 0, tzinfo=UTC),
        "resolved_at": None,
        "flap_count": 0,
        "detail": {
            "item_value": "1",
            "event_url": "http://127.0.0.1:8081/tr_events.php?eventid=1201",
            "event_ids": ["1201"],
        },
        "indexed_at": None,
    }
    return Incident(**{**base, **over})


def test_email_has_required_fields():
    msg = render_email(incident(), "problem", make_settings())
    assert msg["From"] == "sentinel@example.test"
    assert msg["To"] == "ops@example.test, oncall@example.test"
    assert msg["Subject"] == (
        "[Sentinel] HIGH sentinel-testbed: Trigger file /tmp/sentinel_trigger exists"
    )
    assert msg["Message-ID"] == "<sentinel-incident-7-problem@example.test>"
    assert msg["Date"]
    body = msg.get_content()
    for text in (
        "Severity: High",
        "Subject: sentinel-testbed",
        "Problem: Trigger file /tmp/sentinel_trigger exists",
        "Value: 1",
        "2026-12-15 15:00:00 UTC",
        "Open in Zabbix: http://127.0.0.1:8081/tr_events.php?eventid=1201",
    ):
        assert text in body


def test_email_contains_no_secrets():
    msg = render_email(incident(), "problem", make_settings(**SECRETS))
    text = msg.as_string()
    for name, value in SECRETS.items():
        if name != "smtp_user":
            assert value not in text


def test_resolved_email_replies_to_problem():
    problem = render_email(incident(), "problem", make_settings())
    inc = incident(
        status="resolved", resolved_at=datetime(2026, 12, 15, 15, 5, tzinfo=UTC)
    )
    resolved = render_email(inc, "resolved", make_settings())
    assert resolved["Subject"].startswith("[Sentinel] RESOLVED HIGH sentinel-testbed")
    assert resolved["In-Reply-To"] == problem["Message-ID"]
    assert resolved["References"] == problem["Message-ID"]
    assert "Resolved: 2026-12-15 15:05:00 UTC" in resolved.get_content()


def test_email_is_plain_text_only():
    msg = render_email(incident(), "problem", make_settings())
    types = [part.get_content_type() for part in msg.walk()]
    assert types == ["text/plain"]


def test_newline_in_trigger_name_adds_no_header():
    inc = incident(
        title="CPU high\r\nBcc: attacker@example.test", subject="h\nX-Evil: 1"
    )
    msg = render_email(inc, "problem", make_settings())
    assert msg["Bcc"] is None and msg["X-Evil"] is None
    assert "\n" not in msg["Subject"] and "\r" not in msg["Subject"]


def test_message_id_domain_falls_back():
    assert (
        message_id(3, "problem", None)
        == "<sentinel-incident-3-problem@sentinel.invalid>"
    )
```

The real file has two more tests: one checks that an email without `event_url` has no "Open in Zabbix" line, and
one checks the digest email (chapter 8 adds that one).

The settings test that chapter 2 left out: an unknown `min_severity` is refused, and a known one is stored in
lower case.

```python
# add to: tests/unit/test_settings.py (at the end)
def test_bad_min_severity_rejected():
    import pytest
    from pydantic import ValidationError

    from tests.helpers import make_settings

    with pytest.raises(ValidationError, match="min_severity"):
        make_settings(min_severity="hihg")
    assert make_settings(min_severity="Average").min_severity == "average"
```

Integration tests for the handler and the SMTP client. They need MariaDB, like the tests in chapters 4 and 6.

```python
# file: tests/integration/test_notify.py
"""Notification handlers and the SMTP client: storm guard, digest, re-runs, failures."""

import smtplib
from datetime import UTC, datetime
from typing import ClassVar

import pytest
from sqlalchemy import select, text, update

from sentinel.db.tables import jobs, notifications
from sentinel.handlers.notify_email import handle_notify_email
from sentinel.incidents import repository as incidents
from sentinel.notify.smtp_mail import MailError, send_email
from sentinel.queue import repository as q
from sentinel.receiver.schemas import Severity
from tests.helpers import FakeMailer, make_ctx, make_settings


def new_incident(conn, n: int = 1):
    return incidents.open_incident(
        conn,
        source="zabbix",
        source_key=f"zabbix:{1000 + n}",
        trigger_key=f"zabbix:{n}",
        severity=Severity.HIGH,
        subject=f"host-{n}",
        title=f"Problem {n}",
        opened_at=datetime(2026, 12, 15, 15, 0, tzinfo=UTC),
        detail={"item_value": "1", "event_url": None, "event_ids": [str(1000 + n)]},
    )


def rows(conn):
    return list(conn.execute(select(notifications).order_by(notifications.c.id)).all())


def test_send_records_notification(engine):
    mailer = FakeMailer()
    with engine.begin() as conn:
        inc = new_incident(conn)
        handle_notify_email(
            make_ctx(conn, 11, mailer=mailer),
            {"incident_id": inc.id, "kind": "problem"},
        )
        got = rows(conn)
    assert len(mailer.sent) == 1
    assert [(r.incident_id, r.kind, r.status, r.job_id) for r in got] == [
        (inc.id, "problem", "sent", 11)
    ]
    assert got[0].sent_at is not None


def test_rerun_same_job_does_not_send_twice(engine):
    mailer = FakeMailer()
    with engine.begin() as conn:
        inc = new_incident(conn)
        for _ in range(2):
            handle_notify_email(
                make_ctx(conn, 11, mailer=mailer),
                {"incident_id": inc.id, "kind": "problem"},
            )
    assert len(mailer.sent) == 1


def test_mailer_failure_records_nothing(engine):
    mailer = FakeMailer(fail=MailError("relay down"))
    with engine.connect() as conn:
        inc = new_incident(conn)
        conn.commit()
        with pytest.raises(MailError):
            handle_notify_email(
                make_ctx(conn, 11, mailer=mailer),
                {"incident_id": inc.id, "kind": "problem"},
            )
        conn.rollback()
        assert rows(conn) == []


class FakeSMTP:
    instances: ClassVar[list[FakeSMTP]] = []
    fail_with: ClassVar[Exception | None] = None

    def __init__(self, host, port, timeout):
        if FakeSMTP.fail_with is not None:
            raise FakeSMTP.fail_with
        self.args = (host, port, timeout)
        self.calls: list[str] = []
        FakeSMTP.instances.append(self)

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        return False

    def starttls(self):
        self.calls.append("starttls")

    def login(self, user, password):
        self.calls.append(f"login:{user}")

    def send_message(self, msg):
        self.calls.append("send")


@pytest.fixture
def fake_smtp(monkeypatch):
    FakeSMTP.instances = []
    FakeSMTP.fail_with = None
    monkeypatch.setattr(smtplib, "SMTP", FakeSMTP)
    return FakeSMTP


def a_message():
    from email.message import EmailMessage

    msg = EmailMessage()
    msg["Subject"] = "x"
    msg.set_content("y")
    return msg


def test_send_email_uses_starttls_and_login(fake_smtp):
    s = make_settings(
        smtp_port=587, smtp_user="mailer", smtp_password="pw", smtp_timeout_s=7
    )
    send_email(s, a_message())
    (smtp,) = fake_smtp.instances
    assert smtp.args == ("smtp.example.test", 587, 7)
    assert smtp.calls == ["starttls", "login:mailer", "send"]


def test_send_email_plain_without_login(fake_smtp):
    send_email(make_settings(smtp_starttls=False), a_message())
    assert fake_smtp.instances[0].calls == ["send"]


@pytest.mark.parametrize("missing", ["smtp_host", "mail_from", "mail_to"])
def test_send_email_not_configured_raises(fake_smtp, missing):
    with pytest.raises(MailError, match="SMTP not configured"):
        send_email(make_settings(**{missing: None}), a_message())
    assert fake_smtp.instances == []


def test_smtp_error_text_has_no_password(fake_smtp):
    fake_smtp.fail_with = smtplib.SMTPAuthenticationError(535, b"bad pw-SECRET-333")
    with pytest.raises(MailError) as info:
        send_email(make_settings(smtp_password="pw-SECRET-333"), a_message())
    assert "pw-SECRET-333" not in str(info.value)


def test_smtp_down_ends_dead_after_8_attempts(engine):
    settings = make_settings()
    mailer = FakeMailer(fail=MailError("relay down"))
    with engine.begin() as conn:
        inc = new_incident(conn)
        job_id = q.enqueue(
            conn, "notify_email", "alerts", {"incident_id": inc.id, "kind": "problem"}
        ).job_id
    status = None
    with engine.connect() as conn:
        for _ in range(8):
            conn.execute(update(jobs).values(available_at=text("NOW(6)")))
            conn.commit()
            job = q.claim(conn, "alerts", settings.lock_timeout_s)
            assert job is not None and job.id == job_id
            with pytest.raises(MailError) as info:
                handle_notify_email(make_ctx(conn, job.id, mailer=mailer), job.payload)
            conn.rollback()
            status = q.fail(
                conn,
                job.id,
                str(info.value),
                job.attempts,
                settings.max_attempts,
                settings.backoff_base_s,
                settings.backoff_cap_s,
            )
            conn.commit()
        assert status == "dead"
        assert q.stats(conn).dead == 1
```

- **`monkeypatch`** is a pytest tool that swaps something for the length of one test. Here it puts `FakeSMTP` in
  place of `smtplib.SMTP`, so `send_email` runs for real but talks to the fake.
- `ClassVar[list[FakeSMTP]]` names the class inside its own body without quotes. Python 3.14 reads annotations
  only when asked, so that works.
- The last test acts out a mail server that never comes back: after 8 tries the job is `dead`, and it shows up
  in the queue counts from chapter 4.

The real file also tests a connection error and a timeout (both become `MailError`), and the storm guard and the
digest, which chapter 8 adds.

Chapter 6's handler tests left out their email half. Replace the whole file: the tests now also check which
`notify_email` jobs were queued, and two new ones check the severity floor (`test_low_severity_stored_without_notification`)
and the "no resolved without a problem" rule (`test_recovery_after_unsent_problem_sends_nothing`).

```python
# file: tests/integration/test_event_handlers.py
"""Event handlers: incidents opened, repeated, flapping, resolved; notifications queued."""

from datetime import UTC, datetime, timedelta

from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.zabbix_event import handle_zabbix_event
from sentinel.incidents import repository as incidents
from sentinel.receiver.schemas import ZabbixEvent
from tests.helpers import make_ctx, queued, zabbix_problem, zabbix_recovery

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


def test_problem_opens_incident_and_queues_notification(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        notes = queued(conn, "notify_email")
    assert inc is not None and inc.status == "problem" and inc.severity == "high"
    assert inc.trigger_key == "zabbix:25227" and inc.subject == "sentinel-testbed"
    assert inc.opened_at == T0
    assert inc.detail["event_ids"] == ["1201"]
    assert [n.payload for n in notes] == [{"incident_id": inc.id, "kind": "problem"}]
    assert notes[0].lane == "alerts"


def test_low_severity_stored_without_notification(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem(severity="Warning"))
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.severity == "warning"
        assert queued(conn, "notify_email") == []


def test_repeat_problem_is_noop(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), problem())
        assert len(queued(conn, "notify_email")) == 1
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.flap_count == 0


def test_recovery_resolves_and_notifies(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), recovery())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        notes = queued(conn, "notify_email")
    assert inc is not None and inc.status == "resolved"
    assert inc.resolved_at == T0 + timedelta(seconds=60)
    assert [n.payload["kind"] for n in notes] == ["problem", "resolved"]


def test_repeat_recovery_is_noop(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem())
        handle_zabbix_event(make_ctx(conn), recovery())
        handle_zabbix_event(make_ctx(conn), recovery())
        assert len(queued(conn, "notify_email")) == 2


def test_recovery_for_unknown_problem_is_done_without_email(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), recovery("999"))  # returns normally
        assert queued(conn, "notify_email") == []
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
        assert queued(conn, "notify_email") == []


def test_recovery_after_unsent_problem_sends_nothing(engine):
    with engine.begin() as conn:
        handle_zabbix_event(make_ctx(conn), problem(severity="Average"))
        handle_zabbix_event(make_ctx(conn), recovery())
        inc = incidents.get_by_source_key(conn, "zabbix:1201")
        assert inc is not None and inc.status == "resolved"
        assert queued(conn, "notify_email") == []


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
        assert [n.payload["kind"] for n in queued(conn, "notify_email")] == [
            "problem",
            "resolved",
        ]
```

This is the real file without its three flapping tests, which chapter 8 adds.

The end-to-end tests from chapter 6 must change too: a high-severity problem now queues an email job, so `drain`
runs two jobs, not one, and chapter 6's `test_problem_event_becomes_incident` would fail. Replace the whole file
with the real one. It sends a Zabbix problem through the receiver and the worker and finds exactly one email in
the `FakeMailer`, checks that problem and recovery make one thread, that a mail failure leaves the job `pending`
with its error text, and that a failed job leaves no `notifications` row behind.

```python
# file: tests/integration/test_alert_flow.py
"""Event to job to incident to a fake SMTP send, through the receiver and the worker."""

import threading
import time

import httpx
from fastapi.testclient import TestClient
from sqlalchemy import select

from sentinel.db.tables import jobs
from sentinel.notify.smtp_mail import MailError
from sentinel.queue import repository as q
from sentinel.receiver.app import create_app
from sentinel.worker.main import run, run_once
from tests.helpers import FakeMailer, make_settings, zabbix_problem, zabbix_recovery


def drain(engine, settings, mailer, lanes=("alerts",)) -> int:
    ran = 0
    with httpx.Client() as client:
        while run_once(engine, list(lanes), settings, client, mailer):
            ran += 1
            assert ran < 50
    return ran


def post(c, body, token="zabbix-test-token"):
    return c.post("/webhooks/zabbix", json=body, headers={"X-Sentinel-Token": token})


def test_problem_event_reaches_inbox_once(engine):
    settings = make_settings()
    mailer = FakeMailer()
    with TestClient(create_app(settings, engine)) as c:
        assert post(c, zabbix_problem()).status_code == 202
        assert post(c, zabbix_problem()).status_code == 200  # Zabbix retried
    assert drain(engine, settings, mailer) == 2  # zabbix_event, notify_email
    assert len(mailer.sent) == 1
    assert mailer.sent[0]["Subject"].startswith("[Sentinel] HIGH sentinel-testbed")
    with engine.connect() as conn:
        alerts = conn.execute(select(jobs).where(jobs.c.lane == "alerts")).all()
        assert {r.status for r in alerts} == {"done"}


def test_problem_then_recovery_two_emails_one_thread(engine):
    settings = make_settings()
    mailer = FakeMailer()
    with TestClient(create_app(settings, engine)) as c:
        post(c, zabbix_problem())
        drain(engine, settings, mailer)
        post(c, zabbix_recovery())
        drain(engine, settings, mailer)
    assert len(mailer.sent) == 2
    assert mailer.sent[1]["In-Reply-To"] == mailer.sent[0]["Message-ID"]


def test_unknown_job_type_fails_job(engine):
    settings = make_settings()
    with engine.begin() as conn:
        job_id = q.enqueue(conn, "no_such_type", "alerts", {}).job_id
    assert drain(engine, settings, FakeMailer()) == 1
    with engine.connect() as conn:
        row = conn.execute(select(jobs).where(jobs.c.id == job_id)).one()
    assert row.status == "pending" and "no_such_type" in row.last_error


def test_handler_exception_records_last_error(engine):
    settings = make_settings()
    with TestClient(create_app(settings, engine)) as c:
        post(c, zabbix_problem())
    mailer = FakeMailer(fail=MailError("SMTP not configured"))
    drain(engine, settings, mailer)
    with engine.connect() as conn:
        rows = conn.execute(
            select(jobs).where(jobs.c.lane == "alerts").order_by(jobs.c.id)
        ).all()
    assert [r.status for r in rows] == ["done", "pending"]
    assert rows[1].last_error == "MailError: SMTP not configured"
    assert rows[1].attempts == 1


def test_handler_failure_rolls_back_its_writes(engine):
    """A notify job that fails leaves no notifications row behind."""
    settings = make_settings()
    with TestClient(create_app(settings, engine)) as c:
        post(c, zabbix_problem())
    drain(engine, settings, FakeMailer(fail=MailError("down")))
    with engine.connect() as conn:
        assert conn.exec_driver_sql("SELECT COUNT(*) FROM notifications").scalar() == 0


def test_lanes_are_kept_apart(engine):
    settings = make_settings()
    with engine.begin() as conn:
        q.enqueue(conn, "no_such_type", "slow", {})
    assert drain(engine, settings, FakeMailer(), lanes=("alerts",)) == 0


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

## Check it works
Run the four checks (`uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest`),
then start the stack with the test mailbox. Send events with the `event` helper from chapter 5 and look inside
the database with `db` from chapter 3 (paste both again if this is a new terminal).

```bash
docker compose --profile core --profile mail-test up -d --build
event 10 problem high web-server "Not responding"; sleep 3
event 10 recovery high web-server "Not responding"
```

Open <http://localhost:8025>: two emails, `[Sentinel] HIGH web-server: Not responding` and
`[Sentinel] RESOLVED HIGH web-server: Not responding`, the second shown as a reply to the first.

Now a low one: `event 12 problem warning web-server "Slow"`. No email, but the incident is there:
`db "SELECT id, severity, status FROM incidents ORDER BY id DESC LIMIT 1"`.

Prove that a broken mail server loses nothing:

```bash
docker compose --profile mail-test stop mailpit
event 11 problem high web-server "Very slow"; sleep 5
db "SELECT id, status, attempts, last_error FROM jobs WHERE job_type = 'notify_email' ORDER BY id DESC LIMIT 1"
docker compose --profile mail-test start mailpit
```

The job is `pending` again, with `attempts` 1 and a `last_error` that starts with `MailError: SMTP connection
failed`. The retry waits 10 seconds, then 20, then 40, so within about a minute of Mailpit coming back the email
arrives. Mailpit keeps mail in memory only, so the two earlier emails are gone after the restart. (*Unverified*:
these steps were not run for this tutorial. The real project's phase 2 sign-off did the same kind of check by
stopping the worker during a problem: one email after the restart.)

Commit: `git add -A && git commit -m "feat: warning emails"`.

## Lessons from the real build
- **Know what you have not tested.** The real project has only ever delivered to Mailpit. The company mail relay
  is still an open question (number 9), written in the [blocked list](../development/run-logs/blocked.md). Until
  it is answered, nobody knows whether the relay wants STARTTLS, a login, or allows the sender address.
- **An error message can leak a password.** The comment in `smtp_mail.py` says why the server's reply is
  dropped: an authentication error could echo what was sent. A test (`test_smtp_error_text_has_no_password`)
  keeps it that way.
- **A queue makes a missing setting harmless.** On the first live run the mail settings were not filled in yet.
  The `notify_email` job simply failed with `MailError: SMTP not configured` and waited for its next try. Once
  Mailpit was set up, the backlogged emails went out, each one once (phase 2 ledger, steps 2.6 and 2.8).
- **Refuse bad settings at the start.** The phase 2 review (commit `2531cd9`) added the `min_severity` check: an
  unknown word now stops the program at once, instead of running with a floor nobody meant.
- **Plain text on purpose.** The emails have no HTML version (the docstring of `messages.py` says so). There is
  less to go wrong, and nothing from outside can be displayed as a fake button or link text.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/notify/messages.py` | Same path; the real file also has `render_digest` (chapter 8) and `render_em_day` (phase 5), and imports `Any` for it |
| `src/sentinel/notify/smtp_mail.py` | Same path, same file |
| `src/sentinel/handlers/notify_email.py` | Same path; the real file adds the storm guard and `handle_notify_digest` (chapter 8) |
| `src/sentinel/handlers/incident_flow.py` | Same path; the real file adds flapping (chapter 8) and `queue_index` (chapter 11) |
| `src/sentinel/worker/main.py` | Same path, same file |
| `tests/helpers.py` | Same path; the real file adds `FakeClickHouse` and `FakeClickHouseResult` at the end (phase 5) |
| `tests/integration/test_alert_flow.py` | Same path, same file |
| `tests/unit/test_messages.py`, `tests/integration/test_notify.py`, `tests/integration/test_event_handlers.py` | Same paths; the real files have the tests chapter 8 adds, and a few more. `test_messages.py` also has `test_em_day_email` (phase 5) |
| Mailpit | `compose.yaml`, service `mailpit`, profile `mail-test` |
| The rules (severity floor, one email of each kind, at-least-once) | [design.md, behaviour rules](../architecture/design.md#behaviour-rules) |

Next: [chapter 8, the storm guard](08-storm-guard.md).
