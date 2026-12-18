---
components: [src/sentinel/queue/__init__.py, src/sentinel/queue/backoff.py, src/sentinel/queue/repository.py, src/sentinel/settings.py, tests/unit/test_backoff.py, tests/integration/test_queue.py]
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
The `jobs` table already exists: you created it with the first migration in chapter 3. Its columns are `id`,
`job_type`, `lane`, `dedup_key` (unique), `payload` (JSON), `status` (`pending`, `processing`, `done`, `dead`),
`attempts`, `available_at`, `locked_until`, `last_error`, `created_at` and `updated_at`. This chapter writes
the code that uses it.

### Step 1: four new settings
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    lock_timeout_s: int = 300
    max_attempts: int = 8
    backoff_base_s: float = 10
    backoff_cap_s: float = 600
```

- `lock_timeout_s`: how long a worker may hold a job before others assume it died.
- `max_attempts`: how many tries a job gets before it is given up.
- `backoff_base_s` and `backoff_cap_s`: the first wait after a failure, and the longest wait.

Then regenerate the example file, as every chapter that adds settings does:

```bash
uv run sentinel settings --example > .env.example
```

### Step 2: how long to wait after a failure
Waiting longer after every failure is called **exponential backoff**. It gives a broken mail server room to
recover.

```python
# file: src/sentinel/queue/backoff.py
"""Retry waits: start at base_s, double each attempt, never above cap_s."""


def retry_delay(attempts: int, base_s: float = 10, cap_s: float = 600) -> float:
    if attempts < 1:
        raise ValueError(f"attempts must be >= 1, got {attempts}")
    # Limit the exponent so a very large attempt count cannot overflow a float.
    exponent = min(attempts - 1, 64)
    return min(cap_s, base_s * 2**exponent)
```

With the defaults the waits are 10, 20, 40, 80, 160, 320, then 600 seconds for every try after that. The test
below needs no database. A **parametrized** test runs the same check once per pair of values:

```python
# file: tests/unit/test_backoff.py
"""Retry waits double and stop at the cap (no services needed)."""

import pytest

from sentinel.queue.backoff import retry_delay


@pytest.mark.parametrize(
    "attempts,expected", [(1, 10), (2, 20), (3, 40), (6, 320), (7, 600), (8, 600)]
)
def test_retry_delay_doubles_and_caps(attempts, expected):
    assert retry_delay(attempts) == expected


def test_retry_delay_rejects_zero():
    with pytest.raises(ValueError):
        retry_delay(0)


def test_retry_delay_huge_attempts_stays_capped():
    assert retry_delay(10_000) == 600
```

### Step 3: the queue, part 1: adding a job
The queue lives in one file, `repository.py`. A **repository** is a module that is the only place allowed to read
and write one table. We write it in four pieces. First the package's description and the start of the file:

```python
# file: src/sentinel/queue/__init__.py
"""Job queue on a MariaDB table (D10).

- repository.py: enqueue, claim, complete, fail, reap_expired, stats, purge
- backoff.py: retry_delay() for retry waits
"""
```

```python
# file: src/sentinel/queue/repository.py
"""The job queue: one row per job in the MariaDB `jobs` table (D10).

Transactions: `claim` runs and commits its own transaction, so it must be called
with no transaction open. Every other function works inside the caller's
transaction and leaves the commit to the caller, so a handler can write its
results and finish its job in one commit.

Attempts: `claim` counts the try (attempts + 1), so a job whose worker dies
before calling `fail` still uses up its tries; `reap_expired` marks it dead once
it reaches max_attempts. The attempt number returned by `claim` is the worker's
token: `complete` and `fail` only act on a job still processing with that same
attempt, and raise JobNotHeld otherwise (lock expired and the job moved on).

Times: all queue times are computed in SQL with NOW(6). Sessions run in UTC
(see sentinel.db.engine), and a Python datetime passed in must be timezone-aware.
"""

from dataclasses import dataclass
from datetime import UTC, datetime
from typing import Any

from sqlalchemy import func, insert, select, text, update
from sqlalchemy.engine import Connection
from sqlalchemy.exc import IntegrityError

from sentinel.db.tables import jobs
from sentinel.queue.backoff import retry_delay

ERROR_MAX_CHARS = 1000
LOCK_EXPIRED_ERROR = "worker lock expired (worker died or overran) on every try"


class JobNotHeld(Exception):
    """The job is no longer processing under this attempt: another run owns or finished it."""


@dataclass
class Job:
    id: int
    job_type: str
    lane: str
    payload: dict[str, Any]
    attempts: int


@dataclass
class EnqueueResult:
    job_id: int
    created: bool


@dataclass
class QueueStats:
    pending: int
    processing: int
    dead: int
    oldest_pending_age_s: float | None


def _to_db_time(value: datetime) -> datetime:
    if value.tzinfo is None:
        raise ValueError("available_at must be timezone-aware")
    return value.astimezone(UTC).replace(tzinfo=None)


def _existing(conn: Connection, dedup_key: str) -> int | None:
    return conn.execute(select(jobs.c.id).where(jobs.c.dedup_key == dedup_key)).scalar()


def enqueue(
    conn: Connection,
    job_type: str,
    lane: str,
    payload: dict[str, Any],
    dedup_key: str | None = None,
    available_at: datetime | None = None,
) -> EnqueueResult:
    """Add a job. A repeated dedup_key returns the existing job, created=False."""
    values: dict[str, Any] = {
        "job_type": job_type,
        "lane": lane,
        "payload": payload,
        "dedup_key": dedup_key,
    }
    if available_at is not None:
        values["available_at"] = _to_db_time(available_at)
    if dedup_key is not None:
        found = _existing(conn, dedup_key)
        if found is not None:
            return EnqueueResult(found, created=False)
    try:
        with conn.begin_nested():
            result = conn.execute(insert(jobs).values(**values))
    except IntegrityError:
        # Another process inserted the same key between our check and insert.
        if dedup_key is None:
            raise
        found = _existing(conn, dedup_key)
        if found is None:
            raise
        return EnqueueResult(found, created=False)
    job_id = result.inserted_primary_key[0] if result.inserted_primary_key else None
    assert job_id is not None
    return EnqueueResult(int(job_id), created=True)
```

Read the docstring at the top slowly: it holds the three rules the rest of the project depends on.

- **Who commits.** A **transaction** is a group of changes the database saves all together or not at all
  (**commit** saves, **rollback** throws away). `claim` commits on its own. Every other function leaves the
  commit to whoever called it. Chapter 6 uses this: a handler's work and "this job is done" are saved in one
  commit.
- **The `dedup_key`.** The column is `UNIQUE`, so the database itself refuses a second row with the same key. The
  receiver (chapter 5) builds the key from the event, so a sender that repeats itself gets the job it already
  has, with `created=False`.
- **The race inside `enqueue`.** We first look for the key, then insert. Between those two steps another process
  might insert the same key. The insert then fails with an `IntegrityError`, and we look again.
  `begin_nested()` opens a **savepoint**, a small transaction inside the caller's one, so the failed insert can
  be undone without throwing away the caller's other work.
- **Times are UTC.** `available_at` must carry a time zone, or `_to_db_time` refuses it. The database
  session runs in UTC (chapter 3's `make_engine`), so Python and SQL agree on what "now" means.

### Step 4: the queue, part 2: taking a job
```python
# add to: src/sentinel/queue/repository.py (at the end)
def claim(conn: Connection, lane: str, lock_timeout_s: int) -> Job | None:
    """Take the oldest due job on a lane, skipping rows other workers hold."""
    with conn.begin():
        row = conn.execute(
            select(
                jobs.c.id, jobs.c.job_type, jobs.c.lane, jobs.c.payload, jobs.c.attempts
            )
            .where(
                jobs.c.lane == lane,
                jobs.c.status == "pending",
                jobs.c.available_at <= func.now(6),
            )
            .order_by(jobs.c.id)
            .limit(1)
            .with_for_update(skip_locked=True)
        ).first()
        if row is None:
            return None
        conn.execute(
            text(
                "UPDATE jobs SET status = 'processing', attempts = attempts + 1, "
                "locked_until = NOW(6) + INTERVAL :s SECOND WHERE id = :id"
            ),
            {"s": int(lock_timeout_s), "id": row.id},
        )
    return Job(row.id, row.job_type, row.lane, dict(row.payload), row.attempts + 1)
```

`with_for_update(skip_locked=True)` is how SQLAlchemy writes `SELECT ... FOR UPDATE SKIP LOCKED`. The job is
marked `processing`, its try is counted, and `locked_until` is set to now plus the timeout. Then the transaction
commits and the row lock is released *before* the work starts, so a slow job never holds a database lock.

Notice `:s` and `:id`. These are **bound parameters**: the values travel to the database separately from the SQL
text and are never glued into it. If someone sends the subject `'; DROP TABLE jobs; --`, it is stored as harmless
text. Gluing strings together would let them run commands in your database. This attack is called **SQL
injection**.

The real project makes this a golden rule: check anything that comes from outside, and pass it as a parameter,
before it reaches a query, a command or a prompt ([coding standards](../development/coding-standards.md), rule
2). There is exactly one exception. In phase 6 the chat model writes SQL itself
([D26](../decisions/d26-llm-data-agent.md), [chapter 16](16-data-agent.md)). That SQL is not passed as
parameters. It runs only after a guard (`agent/guard.py`) accepts it, and it always runs read only.

### Step 5: the queue, part 3: finishing a job
```python
# add to: src/sentinel/queue/repository.py (at the end)
def _held(job_id: int, attempt: int) -> Any:
    return (
        (jobs.c.id == job_id)
        & (jobs.c.status == "processing")
        & (jobs.c.attempts == attempt)
    )


def complete(conn: Connection, job_id: int, attempt: int) -> None:
    """Mark a claimed job done. `attempt` is Job.attempts from claim."""
    result = conn.execute(
        update(jobs)
        .where(_held(job_id, attempt))
        .values(status="done", locked_until=None)
    )
    if result.rowcount != 1:
        raise JobNotHeld(f"job {job_id} attempt {attempt}")


def fail(
    conn: Connection,
    job_id: int,
    error: str,
    attempt: int,
    max_attempts: int,
    base_s: float,
    cap_s: float,
) -> str:
    """Record a failed try. Returns the new status: 'pending' (retry later) or 'dead'.

    `attempt` is Job.attempts from claim; it already counts this try.
    """
    values: dict[str, Any] = {
        "last_error": error[:ERROR_MAX_CHARS],
        "locked_until": None,
    }
    if attempt >= max_attempts:
        status = "dead"
    else:
        status = "pending"
        delay_us = int(retry_delay(attempt, base_s, cap_s) * 1_000_000)
        values["available_at"] = text(
            f"NOW(6) + INTERVAL {delay_us} MICROSECOND"  # int, computed here, not input
        )
    values["status"] = status
    result = conn.execute(update(jobs).where(_held(job_id, attempt)).values(**values))
    if result.rowcount != 1:
        raise JobNotHeld(f"job {job_id} attempt {attempt}")
    return status
```

**The attempt number is a ticket.** `_held` only matches a job that is still `processing` *with the same attempt
number* the worker got from `claim`. If a worker freezes and its lock runs out, the job goes back to the queue and
someone else claims it with a higher number. The slow worker's old ticket no longer matches, so `complete` and
`fail` raise `JobNotHeld` instead of quietly overwriting the other worker's result.

The f-string in `fail` looks like the gluing we just warned about. It is safe here because `delay_us` is a whole
number our own code computed; nothing from outside reaches it. The comment says so, so the next reader does not
have to wonder.

A job that runs out of tries becomes `dead`. It stays in the table, with its `last_error`, so a person can see
what went wrong.

### Step 6: the queue, part 4: housekeeping
```python
# add to: src/sentinel/queue/repository.py (at the end)
def reap_expired(conn: Connection, max_attempts: int) -> int:
    """Jobs whose worker lock ran out: back to pending, or dead when out of tries."""
    result = conn.execute(
        text(
            "UPDATE jobs SET "
            "status = IF(attempts >= :max, 'dead', 'pending'), "
            "last_error = IF(attempts >= :max, :err, last_error), "
            "locked_until = NULL "
            "WHERE status = 'processing' AND locked_until < NOW(6)"
        ),
        {"max": int(max_attempts), "err": LOCK_EXPIRED_ERROR},
    )
    return result.rowcount


def stats(conn: Connection) -> QueueStats:
    """Counts by status, and how long the oldest due pending job has waited."""
    counts: dict[str, int] = dict(
        conn.execute(
            text(
                "SELECT status, COUNT(*) FROM jobs "
                "WHERE status IN ('pending', 'processing', 'dead') GROUP BY status"
            )
        ).all()
    )
    age = conn.execute(
        text(
            "SELECT TIMESTAMPDIFF(MICROSECOND, MIN(available_at), NOW(6)) / 1e6 "
            "FROM jobs WHERE status = 'pending' AND available_at <= NOW(6)"
        )
    ).scalar()
    return QueueStats(
        pending=int(counts.get("pending", 0)),
        processing=int(counts.get("processing", 0)),
        dead=int(counts.get("dead", 0)),
        oldest_pending_age_s=None if age is None else float(age),
    )


def purge(conn: Connection, done_days: int = 14, dead_days: int = 90) -> int:
    """Delete finished jobs: done after done_days, dead after dead_days."""
    result = conn.execute(
        text(
            "DELETE FROM jobs WHERE "
            "(status = 'done' AND updated_at < NOW(6) - INTERVAL :done DAY) OR "
            "(status = 'dead' AND updated_at < NOW(6) - INTERVAL :dead DAY)"
        ),
        {"done": int(done_days), "dead": int(dead_days)},
    )
    return result.rowcount
```

- `reap_expired` gives back jobs whose worker died in the middle. Because `claim` already counted the try, a job
  that kills its worker every time still reaches `dead` after `max_attempts`.
- `stats` counts jobs by status and says how long the oldest due job has waited. The receiver shows it on
  `/healthz/queue` in chapter 5, so Zabbix can notice a stuck queue.
- `purge` keeps the table small: `done` rows go after 14 days, `dead` rows after 90. The worker calls it once a
  day (chapter 6).

The life of a job:

```mermaid
stateDiagram-v2
  [*] --> pending: enqueue
  pending --> processing: claim (attempts + 1)
  processing --> done: complete
  processing --> pending: fail, wait longer
  processing --> pending: reap_expired, lock ran out
  processing --> dead: 8 tries used up
  done --> [*]: purge after 14 days
  dead --> [*]: purge after 90 days
```

### Step 7: lanes
Each job has a `lane`. Ours are `alerts`, `checks` and `slow`, each with its own worker later. `claim` only looks
at one lane, so a slow AI task never stands in front of an urgent alert, like a separate counter for quick orders.

### Step 8: tests against the real database
These tests need MariaDB running and use the `engine` fixture from chapter 3's `tests/conftest.py`, which builds a
fresh, empty `sentinel_test` database for each test. The real file has 24 tests; here are six of them.

```python
# file: tests/integration/test_queue.py
"""Job queue: dedup, SKIP LOCKED claims, retries, dead jobs, stale workers (needs MariaDB)."""

import pytest
from sqlalchemy import select, text

from sentinel.db.tables import jobs
from sentinel.queue import repository as q


def _row(conn, job_id):
    return conn.execute(select(jobs).where(jobs.c.id == job_id)).one()


def _count(conn):
    return conn.execute(text("SELECT COUNT(*) FROM jobs")).scalar()


def test_enqueue_duplicate_returns_existing(engine):
    with engine.connect() as conn:
        first = q.enqueue(conn, "zabbix_event", "alerts", {"a": 1}, dedup_key="k1")
        conn.commit()
        second = q.enqueue(conn, "zabbix_event", "alerts", {"a": 2}, dedup_key="k1")
        conn.commit()
        assert second.job_id == first.job_id and second.created is False
        assert _count(conn) == 1


def test_two_connections_claim_different_jobs(engine):
    """Proves FOR UPDATE SKIP LOCKED works on this MariaDB: B skips the row A holds."""
    with engine.connect() as setup:
        a_id = q.enqueue(setup, "t", "alerts", {}).job_id
        b_id = q.enqueue(setup, "t", "alerts", {}).job_id
        setup.commit()
    with engine.connect() as conn_a, engine.connect() as conn_b:
        conn_b.execute(text("SET SESSION innodb_lock_wait_timeout = 2"))
        conn_b.commit()
        conn_a.begin()
        held = conn_a.execute(
            select(jobs.c.id)
            .order_by(jobs.c.id)
            .limit(1)
            .with_for_update(skip_locked=True)
        ).scalar()
        assert held == a_id
        job = q.claim(conn_b, "alerts", lock_timeout_s=300)
        conn_a.rollback()
    assert job is not None and job.id == b_id


def _make_due(conn, job_id):
    conn.execute(
        text("UPDATE jobs SET available_at = NOW(6) WHERE id=:i"), {"i": job_id}
    )
    conn.commit()


def test_fail_backs_off_then_dead(engine):
    with engine.connect() as conn:
        jid = q.enqueue(conn, "t", "alerts", {}).job_id
        conn.commit()
        statuses, waits = [], []
        for _ in range(8):
            _make_due(conn, jid)
            job = q.claim(conn, "alerts", lock_timeout_s=300)
            assert job is not None and job.id == jid
            statuses.append(
                q.fail(
                    conn,
                    jid,
                    "boom",
                    attempt=job.attempts,
                    max_attempts=8,
                    base_s=10,
                    cap_s=600,
                )
            )
            conn.commit()
            waits.append(
                conn.execute(
                    text(
                        "SELECT TIMESTAMPDIFF(MICROSECOND, NOW(6), available_at) / 1e6 "
                        "FROM jobs WHERE id=:i"
                    ),
                    {"i": jid},
                ).scalar()
            )
        row = _row(conn, jid)
    assert statuses == ["pending"] * 7 + ["dead"]
    assert row.attempts == 8 and row.last_error == "boom"
    for got, want in zip(waits[:7], [10, 20, 40, 80, 160, 320, 600], strict=True):
        assert want - 1 <= got <= want


def test_crash_looping_job_ends_dead(engine):
    """A job whose worker dies every time (never calls fail) must still reach dead."""
    with engine.connect() as conn:
        jid = q.enqueue(conn, "t", "alerts", {}).job_id
        conn.commit()
        for _ in range(3):
            job = q.claim(conn, "alerts", lock_timeout_s=300)
            assert job is not None
            conn.execute(
                text(
                    "UPDATE jobs SET locked_until = NOW(6) - INTERVAL 1 SECOND WHERE id=:i"
                ),
                {"i": jid},
            )
            conn.commit()
            q.reap_expired(conn, max_attempts=3)
            conn.commit()
        row = _row(conn, jid)
        conn.commit()
        assert q.claim(conn, "alerts", lock_timeout_s=300) is None
    assert (
        row.status == "dead" and row.attempts == 3 and "lock expired" in row.last_error
    )


def test_stale_worker_cannot_complete_reclaimed_job(engine):
    """Worker A overran its lock; the job was reaped and claimed by B. A must not finish it."""
    with engine.connect() as conn:
        jid = q.enqueue(conn, "t", "alerts", {}).job_id
        conn.commit()
        first = q.claim(conn, "alerts", lock_timeout_s=300)
        conn.execute(
            text(
                "UPDATE jobs SET locked_until = NOW(6) - INTERVAL 1 SECOND WHERE id=:i"
            ),
            {"i": jid},
        )
        conn.commit()
        q.reap_expired(conn, max_attempts=8)
        conn.commit()
        second = q.claim(conn, "alerts", lock_timeout_s=300)
        assert second.attempts == first.attempts + 1
        with pytest.raises(q.JobNotHeld):
            q.complete(conn, jid, attempt=first.attempts)
        conn.rollback()
        assert _row(conn, jid).status == "processing"
        q.complete(conn, jid, attempt=second.attempts)
        conn.commit()
        assert _row(conn, jid).status == "done"


def test_dedup_keys_differing_only_in_case_are_different_jobs(engine):
    """/events takes free-form ids: Ab and ab are different events, neither may be dropped."""
    with engine.connect() as conn:
        a = q.enqueue(conn, "generic_event", "alerts", {}, dedup_key="g:Ab:problem")
        b = q.enqueue(conn, "generic_event", "alerts", {}, dedup_key="g:ab:problem")
        c = q.enqueue(conn, "generic_event", "alerts", {}, dedup_key="g:áb:problem")
        conn.commit()
    assert a.created and b.created and c.created
    assert len({a.job_id, b.job_id, c.job_id}) == 3
```

The stale-worker test is shorter than the real one: the real test also checks that the old ticket cannot `fail`
the job either. Among the tests we left out, each checking one thing: claim ignores other lanes and future jobs, a long error
is cut to 1000 characters, the `stats` counts, the `purge` ages, READ COMMITTED sessions, and a duplicate that races
another commit.

## Check it works
Make sure MariaDB is running (`docker compose --profile core up -d mariadb`), then run the four checks:

```bash
uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
```

Now try the queue by hand. This adds the same job twice:

```bash
uv run python -c '
from sentinel.db.engine import make_engine
from sentinel.queue.repository import enqueue
from sentinel.settings import get_settings

engine = make_engine(get_settings().db_url.get_secret_value())
with engine.begin() as conn:
    print(enqueue(conn, "demo", "demo", {"n": 1}, dedup_key="demo:1"))
    print(enqueue(conn, "demo", "demo", {"n": 1}, dedup_key="demo:1"))
'
```

Expected: `EnqueueResult(job_id=1, created=True)`, then the same id with `created=False`. (The id may be higher
if you have added jobs before.)

Then see `SKIP LOCKED` with your own eyes. Add one more job with the `db` helper from chapter 3, so there are two
in lane `demo`:

```bash
db "INSERT INTO jobs (job_type, lane, payload) VALUES ('demo', 'demo', '{}')"
```

Open **two terminals** in the project folder. In both, start a database session:

```bash
docker compose exec mariadb sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"'
```

Type this in the first, and then the same in the second:

```sql
START TRANSACTION;
SELECT id FROM jobs
WHERE lane = 'demo' AND status = 'pending' AND available_at <= NOW(6)
ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

The two sessions show **different** ids. Nobody waited and nobody shared. Type `ROLLBACK;` and `exit` in both,
then clean up: `db "DELETE FROM jobs WHERE lane = 'demo'"`.
*(The commands in this section were not run for this tutorial; the expected results come from the code and
its tests.)*

Commit: `git add -A && git commit -m "feat: job queue in MariaDB"`.

## Lessons from the real build
- **Count the try when the job is taken, not when it fails.** The first version counted only failures. A review
  found that a job which *killed* its worker never reported a failure, so it would have been retried for ever.
  The fix (code commit `13674b6`) moved the count into `claim` and taught `reap_expired` to mark such a job `dead`.
- **A slow worker must not finish someone else's job.** The same review found that a worker whose lock had run
  out could still mark the job done after another worker took it. The attempt number became the ticket, and
  `JobNotHeld` the refusal (`13674b6`).
- **The isolation level matters.** With MariaDB's default (REPEATABLE READ), a repeated event racing another commit
  could fail instead of finding the existing row. Every session now runs at `READ COMMITTED`, set in chapter 3's
  `make_engine` (`13674b6`).
- **Keys must compare byte for byte.** The server's default collation ignores case and accents, so two `/events`
  ids that differed only in case counted as one event, and the second was dropped. The key columns now use
  `utf8mb4_bin` (`f516c11`); the last test above guards it.
- **Prove the trick on the real database.** `SKIP LOCKED` was confirmed on the `mariadb:12.3` container (12.3.4)
  by `test_two_connections_claim_different_jobs` before anything was built on it
  ([D10](../decisions/d10-mariadb-queue.md)).
- **Eight tries last about 21 minutes** (10 + 20 + 40 + 80 + 160 + 320 + 600 seconds). A longer mail outage leaves
  warning emails in `dead`. The real project has a [backlog item](../development/backlog/later-features.md) for a
  command that requeues them.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/queue/backoff.py`, `repository.py` | Same paths, same code |
| Four queue settings | Same names in `src/sentinel/settings.py` |
| `tests/integration/test_queue.py` | Same path; the real file has 24 tests |
| The two-terminal experiment | An automatic test, `test_two_connections_claim_different_jobs` |
| Why and how | [D10](../decisions/d10-mariadb-queue.md), [D8](../decisions/d8-receiver-queue-worker.md) |

Next: [chapter 5, the receiver](05-receiver.md).
