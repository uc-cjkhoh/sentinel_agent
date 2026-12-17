---
components: [src/sentinel/incidents/, src/sentinel/handlers/]
---
# Chapter 8: The storm guard

**You will:** hold back a flood of emails without hiding anything.
**Before this:** [chapter 7](07-email.md).

## The problem
One network switch dies, and 200 servers behind it "fail" at the same moment. Your program works perfectly and
sends 200 emails. People make a filter to get their inbox back, and the next real warning goes straight into a
folder nobody reads. **Too many warnings is as bad as none.** The real project lists alert floods first under
"must not happen".

## The options
| Option | Good | Bad for us |
|---|---|---|
| Send everything | Simple | The flood |
| Drop everything above a limit | Simple | Hides problems: unacceptable |
| Always send one summary per 5 minutes | No flood | Even a single urgent warning waits |
| **Send the first few at once, summarise the rest** | Urgent news is fast, nothing is hidden | A little more code |

## Why this one
- **The project recorded:** the limits are a builder's choice in the
  [design](../architecture/design.md#behaviour-rules): at most 10 emails in 5 minutes, the rest in one summary.
- **In general:** this is called **rate limiting**. Fifty problems become ten emails and one list of forty. That
  list is the **digest**.

Chapter 6 already removed another kind of flood: a flapping trigger stays one incident, and the `dedup_key`
`notify:<incident>:<kind>` allows it one email of each kind.

## Build it
### Step 1: settings
```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # Storm guard (chapter 8)
    storm_limit: int = 10
    storm_window_s: int = 300
```

### Step 2: the rule, as plain arithmetic
```python
# file: src/sentinel/incidents/storm_guard.py
def may_send(sent_in_window: int, limit: int) -> bool:
    return sent_in_window < limit


def slot_end(now: float, window_s: int) -> int:
    """Time is cut into fixed slots. Returns when the current slot ends."""
    return (int(now) // window_s + 1) * window_s
```

These functions know nothing about databases or email, so they are trivial to test. Keeping decisions apart from
actions is one of the best habits you can learn.

```python
# file: tests/test_storm_guard.py
from sentinel.incidents.storm_guard import may_send, slot_end


def test_limit():
    assert may_send(9, limit=10)
    assert not may_send(10, limit=10)


def test_slot_end():
    assert slot_end(301.5, window_s=300) == 600
    assert slot_end(600, window_s=300) == 900
```

### Step 3: the digest email
```python
# add to: src/sentinel/notify/messages.py (at the end)
def digest_email(
    held: list[dict[str, Any]], sender: str, recipient: str
) -> EmailMessage:
    message = EmailMessage()
    message["From"] = sender
    message["To"] = recipient
    message["Subject"] = f"[Sentinel] {len(held)} warnings held during an alert storm"
    message.set_content(
        "\n".join(
            f"- {row['kind']}: {row['severity']} {row['subject']}: {row['title']}"
            for row in held
        )
        + "\n"
    )
    return message
```

### Step 4: hold, then summarise
Replace the whole file:

```python
# file: src/sentinel/handlers/notify_email.py
import time

from pymysql.cursors import DictCursor

from sentinel.incidents import repository, storm_guard
from sentinel.notify import messages, smtp_mail
from sentinel.queue import jobs
from sentinel.settings import get_settings


def notify_email(cursor: DictCursor, job: jobs.Job) -> None:
    settings = get_settings()
    incident = repository.get(cursor, job.payload["incident_id"])
    kind = job.payload["kind"]

    cursor.execute(
        "SELECT COUNT(*) AS n FROM notifications"
        " WHERE status = 'sent' AND created_at > NOW(6) - INTERVAL %s SECOND",
        (settings.storm_window_s,),
    )
    row = cursor.fetchone()
    sent = row["n"] if row else 0

    if storm_guard.may_send(sent, settings.storm_limit):
        record(cursor, job, incident["id"], kind, "sent")
        smtp_mail.send(
            messages.incident_email(
                incident, kind, settings.mail_from, settings.mail_to
            )
        )
        return

    record(cursor, job, incident["id"], kind, "held")
    now = time.time()
    end = storm_guard.slot_end(now, settings.storm_window_s)
    jobs.add(
        cursor,
        "notify_digest",
        "alerts",
        {},
        dedup_key=f"digest:{end}",
        delay_s=end - int(now),
    )


def record(
    cursor: DictCursor, job: jobs.Job, incident_id: int, kind: str, status: str
) -> None:
    cursor.execute(
        "INSERT INTO notifications (job_id, incident_id, kind, status)"
        " VALUES (%s, %s, %s, %s)",
        (job.id, incident_id, kind, status),
    )


def notify_digest(cursor: DictCursor, job: jobs.Job) -> None:
    settings = get_settings()
    cursor.execute(
        "SELECT n.id, n.kind, i.severity, i.subject, i.title FROM notifications n"
        " JOIN incidents i ON i.id = n.incident_id WHERE n.status = 'held' ORDER BY n.id"
    )
    held = list(cursor.fetchall())
    if not held:
        return
    cursor.execute("UPDATE notifications SET status = 'digested' WHERE status = 'held'")
    smtp_mail.send(messages.digest_email(held, settings.mail_from, settings.mail_to))
```

All emails held in one slot share **one** digest job, because its `dedup_key` contains the moment the slot ends.
The job is added with a delay, so the queue from chapter 4 is also our alarm clock.

### Step 5: register it
```python
# file: src/sentinel/worker/registry.py
from collections.abc import Callable

from pymysql.cursors import DictCursor

from sentinel.handlers.incident_flow import handle_event
from sentinel.handlers.notify_email import notify_digest, notify_email
from sentinel.queue.jobs import Job

Handler = Callable[[DictCursor, Job], None]

HANDLERS: dict[str, Handler] = {
    "generic_event": handle_event,
    "notify_email": notify_email,
    "notify_digest": notify_digest,
}
```

## Check it works
Run the four checks, then make a storm:

```bash
docker compose up -d --build worker-alerts
for n in $(seq 101 115); do event $n problem high "server-$n" "Unreachable"; done
sleep 20; db "SELECT status, COUNT(*) FROM notifications GROUP BY status"
```

At most 10 emails go out (fewer if you already sent some in the last 5 minutes) and the rest are `held`.
Within 5 minutes <http://localhost:8025> shows one digest listing them, and their status becomes `digested`.

**You now have a complete alerting product.** Commit, and mark the moment with a **tag**, a name for this exact
version:

```bash
git add -A && git commit -m "feat: storm guard" && git tag v0.1.0
```

## Lessons from the real build
- **A storm that never ended.** Emails inside a digest were at first counted as emails of the *next* window, so a
  storm that was over kept holding mail. The fix was one new column marking them as already handled. Here the
  status `digested` does that.
- **One worker keeps the count honest.** We count, then send. Two `alerts` workers could both count 9 and both
  send. The real project also runs exactly one, and says so.
- **A rule can be right and still surprise you.** A trigger that fires every few minutes keeps reopening the same
  incident and never emails again. Whether that is wanted is a question for the users, not for the programmer.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/incidents/storm_guard.py` | Same path |
| `src/sentinel/handlers/notify_email.py` | Same path |
| `notifications.status = 'digested'` | Column `digest_job_id`, added by migration `0002_notification_digest_job.py` |

Next: [chapter 9, Zabbix](09-zabbix.md).
