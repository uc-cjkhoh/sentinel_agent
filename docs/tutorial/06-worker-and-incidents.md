---
components: [src/sentinel/worker/, src/sentinel/handlers/, src/sentinel/incidents/]
---
# Chapter 6: The worker and incidents

**You will:** build the cook: a program that takes jobs and turns raw events into incidents.
**Before this:** [chapter 5](05-receiver.md).

## The problem
Jobs are piling up with nobody to do them. And raw events are a poor way to think. Look at this night:

```
02:00 problem    disk almost full
02:01 recovery   disk almost full
02:02 problem    disk almost full
02:03 recovery   disk almost full
```

Four events, but a person would say "the disk has been wobbling since two o'clock". That one thing is an
**incident**: it has a start, an end and a story. A trigger that keeps switching on and off is called
**flapping**.

## The options
| Question | Options | We use |
|---|---|---|
| Who does the work? | Inside the receiver / a ready-made system such as Celery / **our own small loop** | Our own loop |
| How are jobs found? | The queue calls the worker / **the worker asks every second** | Asking |
| Flapping | A new incident each time / **reopen the recent one** | Reopen within 5 minutes |

## Why this one
- **The project recorded:** receiver, queue and worker are separate in the proposal. Slow work must not stop new
  alerts coming in ([D8](../decisions/d8-receiver-queue-worker.md)). The flapping rule is a builder's choice in
  the [design](../architecture/design.md#behaviour-rules).
- **In general:** Celery is good, but it wants its own message broker, and we decided against one in chapter 4.
  With the queue done, the loop is about 30 lines.

## Build it
### Step 1: remember incidents
```python
# file: src/sentinel/incidents/repository.py
from typing import Any

from pymysql.cursors import DictCursor

from sentinel.receiver.schemas import Event

FLAP_WINDOW_S = 300


def open_or_reopen(cursor: DictCursor, trigger_key: str, event: Event) -> int | None:
    """Returns the incident id, or None when it is already open."""
    cursor.execute(
        "SELECT id FROM incidents WHERE trigger_key = %s AND status = 'problem'",
        (trigger_key,),
    )
    if cursor.fetchone():
        return None

    cursor.execute(
        "SELECT id FROM incidents WHERE trigger_key = %s"
        " AND resolved_at > NOW(6) - INTERVAL %s SECOND ORDER BY id DESC LIMIT 1",
        (trigger_key, FLAP_WINDOW_S),
    )
    recent = cursor.fetchone()
    if recent:
        cursor.execute(
            "UPDATE incidents SET status = 'problem', resolved_at = NULL,"
            " flap_count = flap_count + 1, indexed_at = NULL WHERE id = %s",
            (recent["id"],),
        )
        return recent["id"]

    cursor.execute(
        "INSERT INTO incidents (source, trigger_key, severity, subject, title, detail)"
        " VALUES (%s, %s, %s, %s, %s, %s)",
        (
            event.source,
            trigger_key,
            event.severity,
            event.subject,
            event.title,
            event.detail,
        ),
    )
    return cursor.lastrowid


def resolve(cursor: DictCursor, trigger_key: str) -> int | None:
    """Returns the incident id, or None when nothing was open."""
    cursor.execute(
        "SELECT id FROM incidents WHERE trigger_key = %s AND status = 'problem'",
        (trigger_key,),
    )
    row = cursor.fetchone()
    if row is None:
        return None
    cursor.execute(
        "UPDATE incidents SET status = 'resolved', resolved_at = NOW(6),"
        " indexed_at = NULL WHERE id = %s",
        (row["id"],),
    )
    return row["id"]


def get(cursor: DictCursor, incident_id: int) -> dict[str, Any]:
    cursor.execute("SELECT * FROM incidents WHERE id = %s", (incident_id,))
    row = cursor.fetchone()
    if row is None:
        raise LookupError(f"incident {incident_id} does not exist")
    return row
```

The `trigger_key` answers "is this the same trouble as before?". Event ids cannot, because each new problem gets
a new one.

### Step 2: decide what an event means
```python
# file: src/sentinel/handlers/incident_flow.py
from pymysql.cursors import DictCursor

from sentinel.incidents import repository
from sentinel.queue.jobs import Job
from sentinel.receiver.schemas import Event


def handle_event(cursor: DictCursor, job: Job) -> None:
    apply_event(cursor, Event.model_validate(job.payload))


def apply_event(cursor: DictCursor, event: Event) -> None:
    trigger_key = f"{event.source}:{event.subject}:{event.title}"
    if event.status == "problem":
        repository.open_or_reopen(cursor, trigger_key, event)
    else:
        repository.resolve(cursor, trigger_key)
```

### Step 3: which handler does which job
```python
# file: src/sentinel/worker/registry.py
from collections.abc import Callable

from pymysql.cursors import DictCursor

from sentinel.handlers.incident_flow import handle_event
from sentinel.queue.jobs import Job

Handler = Callable[[DictCursor, Job], None]

HANDLERS: dict[str, Handler] = {
    "generic_event": handle_event,
}
```

A new kind of work later needs one new handler and one new line here. Nothing else changes.

### Step 4: the loop
```python
# file: src/sentinel/worker/shutdown.py
import signal
import threading


def stop_event() -> threading.Event:
    """Becomes set when Docker asks the program to stop."""
    stop = threading.Event()
    signal.signal(signal.SIGTERM, lambda *_: stop.set())
    signal.signal(signal.SIGINT, lambda *_: stop.set())
    return stop
```

```python
# file: src/sentinel/worker/main.py
import logging

from sentinel.db.connection import transaction
from sentinel.queue import jobs
from sentinel.worker.registry import HANDLERS
from sentinel.worker.shutdown import stop_event

log = logging.getLogger(__name__)


def run(lane: str) -> None:
    stop = stop_event()
    with transaction() as cursor:
        jobs.delete_old(cursor)
    log.info("worker ready, lane %s", lane)
    while not stop.is_set():
        if not run_one(lane):
            stop.wait(1)


def run_one(lane: str) -> bool:
    """Do one job. Returns False when there was nothing to do."""
    with transaction() as cursor:
        jobs.reap_expired(cursor)
        job = jobs.claim(cursor, lane)
    if job is None:
        return False

    try:
        with transaction() as cursor:
            HANDLERS[job.job_type](cursor, job)
            jobs.complete(cursor, job)
        log.info("job %s %s done", job.id, job.job_type)
    except Exception as error:
        log.exception("job %s %s failed", job.id, job.job_type)
        with transaction() as cursor:
            jobs.fail(cursor, job, error)
    return True
```

The heart of it is the second `with transaction()`. The handler's changes and "this job is done" are saved
**together**. If the power fails in the middle, neither is saved, the job goes back to the queue, and it runs again
from a clean start. "Running a job twice must be safe" is a rule of the real project too.

When Docker stops a container it first sends a polite signal (`SIGTERM`). We finish the current job, then leave.

### Step 5: the command and the container
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def worker(lane: str) -> None:
    """Do the jobs of one lane: alerts, checks or slow."""
    import logging

    from sentinel.worker.main import run

    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(message)s")
    run(lane)
```

```yaml
# add to: compose.yaml (under services)
  worker-alerts:
    <<: *app
    command: worker alerts
```

## Check it works
```bash
docker compose up -d --build receiver worker-alerts
db "SELECT id, subject, title, status, flap_count FROM incidents"
```

The event from chapter 5 was waiting in the queue, and is now an incident. Make it flap, then look again:

```bash
event 1 recovery high payment-server "Disk almost full"; sleep 2
event 2 problem  high payment-server "Disk almost full"; sleep 2
event 2 recovery high payment-server "Disk almost full"; sleep 2
db "SELECT id, subject, title, status, flap_count FROM incidents"
```

Still **one** incident, now `resolved`, with `flap_count` 1.

**The crash test.** This is why the queue exists:

```bash
docker compose stop worker-alerts
event 3 problem high mail-server "Not responding"   # still answers 202
docker compose start worker-alerts; sleep 3
db "SELECT id, subject, status FROM incidents"
```

The alert that came in while the worker was down is there. Nothing was lost.

Watch the worker with `docker compose logs -f worker-alerts` (Ctrl+C to leave). Run the four checks and commit:
`git add -A && git commit -m "feat: worker and incidents"`.

## Lessons from the real build
- **Messages can arrive in the wrong order.** If a problem's job fails and is retried, its recovery may be handled
  first. The problem would then open an incident that never closes. The real code records a resolved "placeholder"
  for the early recovery. Ours does not, which makes it a good exercise.
- **Run exactly one `alerts` worker.** Looking up an incident and then changing it are two steps, and two workers
  could step on each other. The real project writes this limit down instead of pretending it is solved.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/worker/main.py`, `registry.py` | Same paths; the command is `sentinel worker --lanes alerts` |
| `src/sentinel/handlers/incident_flow.py` | Same path, plus `zabbix_event` and `generic_event` |
| `src/sentinel/incidents/repository.py` | Same path |
| All the rules | [design.md, Behaviour rules](../architecture/design.md#behaviour-rules) |

Next: [chapter 7, email](07-email.md).
