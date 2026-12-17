---
components: [src/sentinel/notify/, src/sentinel/handlers/]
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
### Step 1: settings
```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # Email (chapter 7)
    smtp_host: str = "mailpit"
    smtp_port: int = 1025
    smtp_starttls: bool = False
    smtp_user: str = ""
    smtp_password: SecretStr = SecretStr("")
    mail_from: str = "sentinel@example.com"
    mail_to: str = "oncall@example.com"
    min_severity: str = "high"
```

**SMTP** is the language mail servers speak. **STARTTLS** switches the connection to encrypted; turn it on with a
real mail server.

### Step 2: write the email
```python
# file: src/sentinel/notify/messages.py
from email.message import EmailMessage
from typing import Any


def one_line(text: str) -> str:
    """A line break in a mail header could smuggle in extra headers."""
    return " ".join(text.split())


def incident_email(
    incident: dict[str, Any], kind: str, sender: str, recipient: str
) -> EmailMessage:
    label = "RESOLVED" if kind == "resolved" else incident["severity"].upper()
    message = EmailMessage()
    message["From"] = sender
    message["To"] = recipient
    message["Subject"] = one_line(
        f"[Sentinel] {label} {incident['subject']}: {incident['title']}"
    )
    message["Message-ID"] = message_id(incident["id"], kind)
    if kind == "resolved":
        # Mail programs show a reply together with the email it answers.
        message["In-Reply-To"] = message_id(incident["id"], "problem")
        message["References"] = message_id(incident["id"], "problem")

    lines = [
        f"Severity: {incident['severity']}",
        f"Subject:  {incident['subject']}",
        f"Problem:  {incident['title']}",
        f"Detail:   {incident['detail'] or '-'}",
        f"Started:  {incident['opened_at']:%Y-%m-%d %H:%M:%S} UTC",
    ]
    if incident["resolved_at"]:
        lines.append(f"Ended:    {incident['resolved_at']:%Y-%m-%d %H:%M:%S} UTC")
    message.set_content("\n".join(lines) + "\n")
    return message


def message_id(incident_id: int, kind: str) -> str:
    return f"<sentinel-incident-{incident_id}-{kind}@sentinel.local>"

```

### Step 3: send it
```python
# file: src/sentinel/notify/smtp_mail.py
import smtplib
import ssl
from email.message import EmailMessage

from sentinel.settings import get_settings


def send(message: EmailMessage) -> None:
    settings = get_settings()
    with smtplib.SMTP(settings.smtp_host, settings.smtp_port, timeout=15) as smtp:
        if settings.smtp_starttls:
            smtp.starttls(context=ssl.create_default_context())
        if settings.smtp_user:
            smtp.login(settings.smtp_user, settings.smtp_password.get_secret_value())
        smtp.send_message(message)
```

Note the `timeout`. Without one, a mail server that never answers would freeze the worker for ever.

### Step 4: the handler
```python
# file: src/sentinel/handlers/notify_email.py
from pymysql.cursors import DictCursor

from sentinel.incidents import repository
from sentinel.notify import messages, smtp_mail
from sentinel.queue import jobs
from sentinel.settings import get_settings


def notify_email(cursor: DictCursor, job: jobs.Job) -> None:
    settings = get_settings()
    incident = repository.get(cursor, job.payload["incident_id"])
    kind = job.payload["kind"]
    record(cursor, job, incident["id"], kind, "sent")
    smtp_mail.send(
        messages.incident_email(incident, kind, settings.mail_from, settings.mail_to)
    )


def record(
    cursor: DictCursor, job: jobs.Job, incident_id: int, kind: str, status: str
) -> None:
    cursor.execute(
        "INSERT INTO notifications (job_id, incident_id, kind, status)"
        " VALUES (%s, %s, %s, %s)",
        (job.id, incident_id, kind, status),
    )
```

**Why save first and send last?** The database change becomes real only when the handler ends well. If sending
fails, the record is undone and the job is retried. One gap remains: if the computer dies in the instant after
sending, the email goes out again on retry. That cannot be closed, because an email cannot be un-sent. So we
choose: **a warning twice is better than a warning lost**.

### Step 5: connect it
Replace the whole file:

```python
# file: src/sentinel/handlers/incident_flow.py
from pymysql.cursors import DictCursor

from sentinel.incidents import repository
from sentinel.queue import jobs
from sentinel.receiver.schemas import SEVERITY_ORDER, Event
from sentinel.settings import get_settings


def handle_event(cursor: DictCursor, job: jobs.Job) -> None:
    apply_event(cursor, Event.model_validate(job.payload))


def apply_event(cursor: DictCursor, event: Event) -> None:
    trigger_key = f"{event.source}:{event.subject}:{event.title}"
    if event.status == "problem":
        kind = "problem"
        incident_id = repository.open_or_reopen(cursor, trigger_key, event)
    else:
        kind = "resolved"
        incident_id = repository.resolve(cursor, trigger_key)
    if incident_id is None:
        return  # nothing changed

    if is_serious(event.severity, get_settings().min_severity):
        jobs.add(
            cursor,
            "notify_email",
            "alerts",
            {"incident_id": incident_id, "kind": kind},
            dedup_key=f"notify:{incident_id}:{kind}",
        )


def is_serious(severity: str, minimum: str) -> bool:
    return SEVERITY_ORDER.index(severity) >= SEVERITY_ORDER.index(minimum)
```

The `dedup_key` does a lot here: however often an incident flaps, it can have only one "problem" email and one
"resolved" email.

```python
# file: src/sentinel/worker/registry.py
from collections.abc import Callable

from pymysql.cursors import DictCursor

from sentinel.handlers.incident_flow import handle_event
from sentinel.handlers.notify_email import notify_email
from sentinel.queue.jobs import Job

Handler = Callable[[DictCursor, Job], None]

HANDLERS: dict[str, Handler] = {
    "generic_event": handle_event,
    "notify_email": notify_email,
}
```

```yaml
# add to: compose.yaml (under services)
  mailpit:
    image: axllent/mailpit:v1.35.1
    ports:
      - "127.0.0.1:8025:8025"
```

### Step 6: tests
```python
# file: tests/test_notify.py
from datetime import datetime

from sentinel.handlers.incident_flow import is_serious
from sentinel.notify.messages import incident_email

INCIDENT = {
    "id": 7,
    "severity": "high",
    "subject": "payment-server",
    "title": "Disk almost full\nBcc: everyone@example.com",
    "detail": "97 %",
    "opened_at": datetime(2026, 1, 1, 2, 0),
    "resolved_at": datetime(2026, 1, 1, 2, 5),
}


def test_only_serious_incidents_send_mail():
    assert is_serious("disaster", "high")
    assert not is_serious("warning", "high")


def test_resolved_mail_answers_the_problem_mail():
    mail = incident_email(INCIDENT, "resolved", "a@example.com", "b@example.com")
    assert mail["In-Reply-To"] == "<sentinel-incident-7-problem@sentinel.local>"


def test_no_header_can_be_smuggled_in():
    mail = incident_email(INCIDENT, "problem", "a@example.com", "b@example.com")
    assert mail["Bcc"] is None
```

## Check it works
Run the four checks, then:

```bash
docker compose up -d --build receiver worker-alerts mailpit
event 10 problem high web-server "Not responding"; sleep 3
event 10 recovery high web-server "Not responding"
```

Open <http://localhost:8025>: two emails, the second one a reply to the first.

Prove that a broken mail server loses nothing:

```bash
docker compose stop mailpit
event 11 problem high web-server "Very slow"; sleep 5
db "SELECT id, status, attempts, last_error FROM jobs WHERE job_type = 'notify_email' ORDER BY id DESC LIMIT 1"
docker compose start mailpit
```

The job is `pending` again with an error text. Within a minute of Mailpit coming back, the email arrives.

Commit: `git add -A && git commit -m "feat: warning emails"`.

## Lessons from the real build
- **Know what you have not tested.** The real project has only ever delivered to Mailpit. The company mail server
  is still an open question, written in the [blocked list](../development/run-logs/blocked.md).
- **Plain text on purpose.** The emails have no HTML version. There is less to go wrong, and nothing from outside
  can be displayed as a fake button.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/notify/messages.py`, `smtp_mail.py` | Same paths |
| `src/sentinel/handlers/notify_email.py` | Same path |
| Mailpit | `compose.yaml`, profile `mail-test` |

Next: [chapter 8, the storm guard](08-storm-guard.md).
