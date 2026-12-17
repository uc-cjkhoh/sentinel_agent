---
components: [src/sentinel/queue/]
---
# Chapter 4: The job queue

**You will:** build a to-do list that survives crashes and never hands the same task to two workers.
**Before this:** [chapter 3](03-docker-and-database.md).

## The problem
An alert arrives. We must look things up, save an incident and send an email. Say that takes 5 seconds. If 100
alerts arrive in one second and we handle each one while the sender waits, senders give up and alerts are lost,
exactly when things are going wrong.

The fix is the restaurant rail from the cover page: write the order down, say "got it", cook later. That rail is
a **message queue**. A good one needs five properties:

| Property | Because |
|---|---|
| Nothing is lost in a crash | An alert that disappears is the worst failure we can have |
| The same message twice counts once | Senders repeat themselves when unsure |
| Two workers never take the same job | Or people get two emails |
| A failed job is tried again, later | The mail server may be down for a minute |
| A hopeless job stops eventually | Or it blocks the kitchen for ever |

## The options
| Option | Good | Bad for us |
|---|---|---|
| A Python list in memory | Trivial | Gone after a restart |
| Redis Streams | Fast, made for this | One more service to run, secure and watch |
| RabbitMQ | A real message broker | Same, with more to learn |
| Kafka | Huge volumes, many readers | Far too big for one host |
| **A table in MariaDB** | No new service; a saved row survives crashes | Slower, though far faster than we need |

## Why this one
- **The project recorded** ([D10](../decisions/d10-mariadb-queue.md)): nothing extra to install, the expected load
  is far below what a table can handle, a queued message is a saved row, and a warning can be linked to the
  message that caused it. Redis Streams is the written-down backup plan if the load ever stays at hundreds of
  messages per second.
- **In general:** use what you already run until you can show it is not enough.

## The trick: `SKIP LOCKED`
Two workers look for work at the same moment. Both see job 7 as "pending". Without care, both take it.

A database can **lock** a row while you work on it. Normally the second worker then *waits* for the lock. With
`FOR UPDATE SKIP LOCKED` it skips locked rows and takes the next free one. It is like two cooks at the rail: if
someone's hand is on a slip, take the next one.

## Build it
### Step 1: how long to wait after a failure
Waiting longer after every failure is called **exponential backoff**. It gives a broken mail server room to
recover.

```python
# file: src/sentinel/queue/retry.py
MAX_ATTEMPTS = 8


def wait_seconds(attempt: int) -> int:
    """10, 20, 40, ... seconds, never more than 10 minutes."""
    return min(10 * 2 ** (attempt - 1), 600)
```

```python
# file: tests/test_retry.py
from sentinel.queue.retry import wait_seconds


def test_wait_doubles_and_stops_at_ten_minutes():
    assert [wait_seconds(n) for n in (1, 2, 3)] == [10, 20, 40]
    assert wait_seconds(8) == 600
```

### Step 2: the queue itself
```python
# file: src/sentinel/queue/jobs.py
import json
from dataclasses import dataclass
from typing import Any

import pymysql
from pymysql.cursors import DictCursor

from sentinel.queue.retry import MAX_ATTEMPTS, wait_seconds

DUPLICATE_KEY = 1062  # MariaDB's error number for "this unique value exists"


class JobNotHeld(Exception):
    """This worker was too slow, and the job was given to someone else."""


@dataclass(frozen=True)
class Job:
    id: int
    job_type: str
    payload: dict[str, Any]
    attempt: int


def add(
    cursor: DictCursor,
    job_type: str,
    lane: str,
    payload: dict[str, Any],
    dedup_key: str | None = None,
    delay_s: int = 0,
) -> tuple[int, bool]:
    """Returns (job id, True if it is new)."""
    try:
        cursor.execute(
            "INSERT INTO jobs (job_type, lane, payload, dedup_key, available_at)"
            " VALUES (%s, %s, %s, %s, NOW(6) + INTERVAL %s SECOND)",
            (job_type, lane, json.dumps(payload), dedup_key, delay_s),
        )
        return cursor.lastrowid, True
    except pymysql.err.IntegrityError as error:
        if error.args[0] != DUPLICATE_KEY:
            raise
        cursor.execute("SELECT id FROM jobs WHERE dedup_key = %s", (dedup_key,))
        row = cursor.fetchone()
        assert row is not None
        return row["id"], False


def claim(cursor: DictCursor, lane: str, lock_s: int = 300) -> Job | None:
    """Take the next due job of a lane, or None when there is nothing to do."""
    cursor.execute(
        "SELECT id, job_type, payload, attempts FROM jobs FORCE INDEX (take_next)"
        " WHERE lane = %s AND status = 'pending' AND available_at <= NOW(6)"
        " ORDER BY available_at, id LIMIT 1 FOR UPDATE SKIP LOCKED",
        (lane,),
    )
    row = cursor.fetchone()
    if row is None:
        return None
    cursor.execute(
        "UPDATE jobs SET status = 'processing', attempts = attempts + 1,"
        " locked_until = NOW(6) + INTERVAL %s SECOND WHERE id = %s",
        (lock_s, row["id"]),
    )
    return Job(
        id=row["id"],
        job_type=row["job_type"],
        payload=json.loads(row["payload"]),
        attempt=row["attempts"] + 1,
    )


def complete(cursor: DictCursor, job: Job) -> None:
    cursor.execute(
        "UPDATE jobs SET status = 'done', locked_until = NULL"
        " WHERE id = %s AND status = 'processing' AND attempts = %s",
        (job.id, job.attempt),
    )
    if cursor.rowcount == 0:
        raise JobNotHeld(f"job {job.id}")


def fail(cursor: DictCursor, job: Job, error: Exception) -> None:
    """Try again later, or give up after MAX_ATTEMPTS."""
    status = "dead" if job.attempt >= MAX_ATTEMPTS else "pending"
    cursor.execute(
        "UPDATE jobs SET status = %s, locked_until = NULL, last_error = %s,"
        " available_at = NOW(6) + INTERVAL %s SECOND"
        " WHERE id = %s AND status = 'processing' AND attempts = %s",
        (
            status,
            f"{type(error).__name__}: {error}"[:500],
            wait_seconds(job.attempt),
            job.id,
            job.attempt,
        ),
    )


def reap_expired(cursor: DictCursor) -> None:
    """Give back jobs whose worker died in the middle."""
    cursor.execute(
        "UPDATE jobs SET status = IF(attempts >= %s, 'dead', 'pending'),"
        " locked_until = NULL"
        " WHERE status = 'processing' AND locked_until < NOW(6)",
        (MAX_ATTEMPTS,),
    )


def delete_old(cursor: DictCursor) -> None:
    """Keep the table small."""
    cursor.execute(
        "DELETE FROM jobs WHERE (status = 'done' AND updated_at < NOW(6) - INTERVAL 14 DAY)"
        " OR (status = 'dead' AND updated_at < NOW(6) - INTERVAL 90 DAY)"
    )
```

The life of a job:

```mermaid
stateDiagram-v2
  [*] --> pending: add
  pending --> processing: claim (attempt + 1)
  processing --> done: complete
  processing --> pending: fail, wait longer
  processing --> pending: worker died, lock ran out
  processing --> dead: 8 attempts used up
```

Three details worth a second look:
- **`%s` placeholders.** Values are never glued into the SQL text. If someone sends the subject
  `'; DROP TABLE jobs; --`, it is stored as harmless text. Gluing strings together would let them run commands
  in your database. This attack is called **SQL injection**.
- **The `dedup_key`.** The column is `UNIQUE`, so the database itself refuses the second copy. No timing
  accident can get around it.
- **The attempt number is a ticket.** If a worker freezes and its lock runs out, someone else gets the job with a
  higher number. The slow worker's old ticket no longer works, so it cannot mark the job done.

### Step 3: lanes
Each job has a `lane`. Ours are `alerts`, `checks` and `slow`, each with its own worker later. A slow AI task then
never stands in front of an urgent alert, like a separate counter for quick orders.

## Check it works
Run the four checks from chapter 2. Then see `SKIP LOCKED` with your own eyes. Make two jobs:

```bash
db "INSERT INTO jobs (job_type, lane, payload) VALUES ('demo','demo','{}'), ('demo','demo','{}')"
```

Open **two terminals** in the project folder. In both, start a database session:

```bash
docker compose exec mariadb sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"'
```

Type this in the first, and then the same in the second:

```sql
START TRANSACTION;
SELECT id FROM jobs FORCE INDEX (take_next)
WHERE lane = 'demo' AND status = 'pending' AND available_at <= NOW(6)
ORDER BY available_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

The two sessions show **different** ids. Nobody waited and nobody shared. Type `ROLLBACK;` and `exit` in both,
then clean up: `db "DELETE FROM jobs WHERE lane = 'demo'"`.

Commit: `git add -A && git commit -m "feat: job queue in MariaDB"`.

## Lessons from the real build
- **Count the attempt when the job is taken, not when it fails.** At first only failures counted. A job that
  *killed* its worker never reported a failure, so it would have been retried for ever.
- **The isolation level matters.** With MariaDB's default, a repeated event racing another one could fail instead
  of finding the existing row. `READ COMMITTED` (set in chapter 3) fixes that.
- **Eight attempts last about 21 minutes.** A longer mail outage leaves warning emails in `dead`. The real
  project has a [backlog item](../development/backlog/later-features.md) for a command that requeues them.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/queue/` | `src/sentinel/queue/`, with `claim`, `complete`, `fail`, `reap_expired` and `JobNotHeld` |
| The two-terminal experiment | An automatic test, `test_two_connections_claim_different_jobs` |
| Why and how | [D10](../decisions/d10-mariadb-queue.md), [D8](../decisions/d8-receiver-queue-worker.md) |

Next: [chapter 5, the receiver](05-receiver.md).
