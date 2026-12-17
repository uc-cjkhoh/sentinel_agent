---
components: [src/sentinel/receiver/]
---
# Chapter 5: The receiver

**You will:** build the front door: a small web server that checks each message and puts it in the queue.
**Before this:** [chapter 4](04-job-queue.md).

## The problem
Other programs must be able to tell us "something is wrong". They may be written in any language and run on other
computers. And a front door needs a doorman, because a message might be:
- from a stranger,
- garbage, or too large,
- a repeat of one we already have.

## Words you need
| Word | Plain meaning |
|---|---|
| HTTP | The language browsers and web servers speak |
| `GET` / `POST` | "Give me something" / "here is something for you" |
| JSON | Text that describes data, like `{"severity": "high"}` |
| API | The list of requests a program understands |
| Webhook | "When something happens, call this address." The other side calls us |
| Status code | The short answer: 200 fine, 202 accepted for later, 401 who are you?, 422 I don't understand |

## The options
| Option | Good | Bad for us |
|---|---|---|
| We ask every system regularly (polling) | No front door needed | Slow to notice; must know how to talk to each system |
| Flask | Small and well known | Checking input is extra work |
| Django | Has everything | Much more than one door needs |
| **FastAPI** | Describe the data you expect and it refuses the rest | One more library to learn |

## Why this one
- **The project recorded:** FastAPI is in the proposal, with no reason given ([D5](../decisions/d5-fastapi.md)).
  The split into receiver, queue and worker also comes from the proposal
  ([D8](../decisions/d8-receiver-queue-worker.md)).
- **In general:** the input checking is the best part. You write down the shape of a valid message once, and
  everything else is rejected before your code sees it.

**The golden rule: the receiver never does the work.** It checks, adds one job, and answers.

## Build it
```bash
uv add fastapi uvicorn
uv add --dev httpx
```

`uvicorn` is the program that runs a FastAPI app. `httpx` is needed for testing it.

### Step 1: describe a valid event
```python
# file: src/sentinel/receiver/schemas.py
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field

Severity = Literal["information", "warning", "average", "high", "disaster"]
SEVERITY_ORDER = ["information", "warning", "average", "high", "disaster"]


class Event(BaseModel):
    """What another program may tell us. Anything else is refused."""

    model_config = ConfigDict(extra="forbid")

    source: str = Field(pattern=r"^[a-z0-9_-]{1,32}$")
    source_event_id: str = Field(min_length=1, max_length=200)
    status: Literal["problem", "recovery"]
    severity: Severity
    subject: str = Field(min_length=1, max_length=200)
    title: str = Field(min_length=1, max_length=200)
    detail: str = Field(default="", max_length=1024)
```

A problem and its recovery use the **same** `source_event_id`; only `status` differs.

### Step 2: the web server
```python
# file: src/sentinel/receiver/app.py
import secrets
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException, Response

from sentinel.db.connection import transaction
from sentinel.queue import jobs
from sentinel.receiver.schemas import Event
from sentinel.settings import get_settings

app = FastAPI(title="Mini Sentinel receiver")


def require_token(x_sentinel_token: Annotated[str, Header()] = "") -> None:
    expected = get_settings().webhook_token.get_secret_value()
    if not secrets.compare_digest(x_sentinel_token.encode(), expected.encode()):
        raise HTTPException(status_code=401, detail="bad token")


@app.post("/events", status_code=202, dependencies=[Depends(require_token)])
def post_event(event: Event, response: Response) -> dict[str, int]:
    with transaction() as cursor:
        job_id, is_new = jobs.add(
            cursor,
            "generic_event",
            "alerts",
            event.model_dump(),
            dedup_key=f"{event.source}:{event.source_event_id}:{event.status}",
        )
    if not is_new:
        response.status_code = 200
    return {"job_id": job_id}


@app.get("/healthz")
def healthz() -> dict[str, str]:
    with transaction() as cursor:
        cursor.execute("SELECT 1")
    return {"status": "ok"}


@app.get("/healthz/queue")
def queue_health() -> dict[str, int]:
    with transaction() as cursor:
        cursor.execute("SELECT status, COUNT(*) AS n FROM jobs GROUP BY status")
        counts = {row["status"]: row["n"] for row in cursor.fetchall()}
    return {name: counts.get(name, 0) for name in ("pending", "processing", "dead")}
```

- A **token** is a shared password for programs, sent in a header next to the message.
- `secrets.compare_digest` always takes the same time. An ordinary `==` stops at the first wrong letter, and a
  patient attacker could measure that.
- `/healthz` lets others check on *us*. Who watches the watchman? Zabbix will, in chapter 9.

### Step 3: the command and the container
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def receiver() -> None:
    """Run the web server that accepts events."""
    import uvicorn

    uvicorn.run("sentinel.receiver.app:app", host="0.0.0.0", port=8080)
```

```yaml
# add to: compose.yaml (under services)
  receiver:
    <<: *app
    command: receiver
    ports:
      - "127.0.0.1:8080:8080"
```

`127.0.0.1:8080:8080` means "port 8080 on this computer only leads to port 8080 in the container". Without the
`127.0.0.1:`, everyone on your network could knock.

### Step 4: tests without a database
A test replaces the database with a stand-in (a **fake**), so it is quick and needs nothing running.

```python
# file: tests/conftest.py
import os

# Harmless values, so that tests never need the real .env file.
os.environ.setdefault("SENTINEL_DB_PASSWORD", "test-only")
os.environ.setdefault("SENTINEL_WEBHOOK_TOKEN", "test-only-token-123")
```

```python
# file: tests/test_receiver.py
from contextlib import nullcontext

import pytest
from fastapi.testclient import TestClient

from sentinel.receiver import app as receiver
from sentinel.settings import get_settings

EVENT = {
    "source": "shop",
    "source_event_id": "42",
    "status": "problem",
    "severity": "high",
    "subject": "payment-server",
    "title": "Disk almost full",
}


@pytest.fixture
def client(monkeypatch):
    seen = set()

    def fake_add(cursor, job_type, lane, payload, dedup_key):
        is_new = dedup_key not in seen
        seen.add(dedup_key)
        return 1, is_new

    monkeypatch.setattr(receiver, "transaction", lambda: nullcontext(None))
    monkeypatch.setattr(receiver.jobs, "add", fake_add)
    return TestClient(receiver.app)


def token():
    return {"X-Sentinel-Token": get_settings().webhook_token.get_secret_value()}


def test_new_event_then_repeat(client):
    assert client.post("/events", json=EVENT, headers=token()).status_code == 202
    assert client.post("/events", json=EVENT, headers=token()).status_code == 200


def test_stranger_is_refused(client):
    assert client.post("/events", json=EVENT).status_code == 401


def test_garbage_is_refused(client):
    bad = EVENT | {"severity": "very bad"}
    assert client.post("/events", json=bad, headers=token()).status_code == 422
```

## Check it works
Run the four checks, then start it for real:

```bash
docker compose up -d --build receiver
curl -s localhost:8080/healthz
```

Expected: `{"status":"ok"}`. Now a helper that sends an event (paste it in your terminal):

```bash
event() {  # event <id> <problem|recovery> <severity> <subject> <title>
  curl -s -w ' (%{http_code})\n' localhost:8080/events \
    -H "X-Sentinel-Token: $(grep '^SENTINEL_WEBHOOK_TOKEN=' .env | cut -d= -f2)" \
    -H 'Content-Type: application/json' \
    -d "{\"source\":\"shop\",\"source_event_id\":\"$1\",\"status\":\"$2\",\"severity\":\"$3\",\"subject\":\"$4\",\"title\":\"$5\"}"
}
event 1 problem high payment-server "Disk almost full"
event 1 problem high payment-server "Disk almost full"
db "SELECT id, job_type, dedup_key, status FROM jobs"
```

The first call answers 202, the second 200 with the same job id, and the table has **one** row. It is `pending`
because nobody works on it yet. That is the next chapter.

FastAPI also made a manual for you: open <http://localhost:8080/docs>.

Commit: `git add -A && git commit -m "feat: receiver"`.

## Lessons from the real build
- **Check limits against the database.** The real review found that long names could produce a key longer than its
  255-character column, which caused an error 500. Now every limit is chosen so that the key always fits.
- **Refusing can also lose data.** A 422 for a value that is slightly too long would throw away a real alert. The
  sender therefore shortens long text first (you will see it in chapter 9).

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/receiver/schemas.py`, `app.py` | Same folder, split into `app`, `auth`, `body` (size limit), `schemas` and `routes` |
| `POST /events` | `POST /events`, plus `POST /webhooks/zabbix` for Zabbix |
| The message format | [design.md, Interfaces](../architecture/design.md#interfaces) (the real one also has `occurred_at`) |

Next: [chapter 6, the worker and incidents](06-worker-and-incidents.md).
