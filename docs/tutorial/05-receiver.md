---
components: [src/sentinel/receiver/__init__.py, src/sentinel/receiver/schemas.py, src/sentinel/receiver/auth.py, src/sentinel/receiver/body.py, src/sentinel/receiver/routes_events.py, src/sentinel/receiver/routes_health.py, src/sentinel/receiver/app.py, src/sentinel/cli.py, compose.yaml, tests/fixtures/zabbix_problem.json, tests/fixtures/zabbix_recovery.json, tests/unit/test_schemas.py, tests/integration/test_receiver.py]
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
| Route | One address the server answers, such as `POST /events` |
| Webhook | "When something happens, call this address." The other side calls us |
| Status code | The short answer: 200 fine, 202 accepted for later, 401 who are you?, 413 too large, 422 I don't understand, 503 not available right now |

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

## What we build
The real receiver has two doors and two health checks:

| Route | Who calls it | Token |
|---|---|---|
| `POST /webhooks/zabbix` | Zabbix (chapter 9) | `SENTINEL_ZABBIX_TOKEN` |
| `POST /events` | Any other program | `SENTINEL_EVENTS_TOKEN` |
| `GET /healthz` | Zabbix, to watch us | none |
| `GET /healthz/queue` | Zabbix, to watch the queue | none |

It is split into small files, one job each: `schemas.py` (what a valid message looks like), `auth.py` (the token),
`body.py` (the size limit), `routes_events.py` and `routes_health.py` (the routes), and `app.py` (puts them
together).

## Build it
```bash
uv add fastapi uvicorn httpx
```

`uvicorn` is the program that runs a FastAPI app. `httpx` makes HTTP requests: FastAPI's test client needs it now,
and the worker uses it from chapter 6 on.

### Step 1: one new setting
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    body_limit_bytes: int = 65536
```

The largest message we accept, 64 KiB. Regenerate the example file:
`uv run sentinel settings --example > .env.example`.

### Step 2: describe a valid event
```python
# file: src/sentinel/receiver/__init__.py
"""HTTP receiver: checks a token and a payload, adds one job, returns (D8)."""
```

```python
# file: src/sentinel/receiver/schemas.py
"""Event contracts for the receiver: the Zabbix webhook body and the generic /events body.

Every field is checked here, before anything reaches the queue: an unresolved Zabbix
macro such as "{EVENT.ID}" fails the digits check, and a timestamp without a time zone
is rejected so times are never misread. Times are normalised to UTC.
"""

from datetime import UTC, datetime
from enum import IntEnum
from typing import Annotated, Any, Literal, Self

from pydantic import (
    AwareDatetime,
    BaseModel,
    BeforeValidator,
    ConfigDict,
    Field,
    HttpUrl,
    model_validator,
)
from pydantic.functional_validators import AfterValidator


class Severity(IntEnum):
    NOT_CLASSIFIED = 0
    INFORMATION = 1
    WARNING = 2
    AVERAGE = 3
    HIGH = 4
    DISASTER = 5

    @classmethod
    def parse(cls, value: str | int) -> Severity:
        """Zabbix names, any case ("Not classified", "high"), or 0-5 as int or digit string."""
        if isinstance(value, Severity):
            return value
        # bool is an int subclass; True is not a severity. ValueError (not TypeError)
        # so pydantic reports it as a field error.
        if isinstance(value, int) and not isinstance(value, bool):
            try:
                return cls(value)
            except ValueError:
                raise ValueError(f"unknown severity {value!r}") from None
        if isinstance(value, str):
            text = value.strip()
            if text.isdigit():
                return cls.parse(int(text))
            name = text.upper().replace(" ", "_")
            if name in cls.__members__:
                return cls[name]
        raise ValueError(f"unknown severity {value!r}")

    @property
    def label(self) -> str:
        return self.name.replace("_", " ").title()


def _severity(value: Any) -> Severity:
    return Severity.parse(value)


def _to_utc(value: datetime) -> datetime:
    return value.astimezone(UTC)


def _blank_to_none(value: Any) -> Any:
    return None if value == "" else value


SeverityField = Annotated[Severity, BeforeValidator(_severity)]
UtcDatetime = Annotated[AwareDatetime, AfterValidator(_to_utc)]
Digits = Annotated[str, Field(pattern=r"^[0-9]{1,20}$")]


class ZabbixEvent(BaseModel):
    """Body of POST /webhooks/zabbix, built by zabbix/sentinel_webhook.js."""

    model_config = ConfigDict(extra="ignore")

    event_id: Digits
    problem_event_id: Digits | None = None
    event_value: Literal[0, 1]
    trigger_id: Digits
    severity: SeverityField
    host: str = Field(min_length=1, max_length=255)
    trigger_name: str = Field(min_length=1, max_length=512)
    item_value: str = Field(default="", max_length=1024)
    event_time: UtcDatetime
    event_url: Annotated[HttpUrl | None, BeforeValidator(_blank_to_none)] = None

    @model_validator(mode="after")
    def _recovery_names_its_problem(self) -> Self:
        if self.event_value == 0 and self.problem_event_id is None:
            raise ValueError(
                "problem_event_id is required for a recovery (event_value 0)"
            )
        return self


class GenericEvent(BaseModel):
    """Body of POST /events, for components other than Zabbix."""

    model_config = ConfigDict(extra="ignore")

    source: str = Field(pattern=r"^[a-z0-9_-]{1,32}$")
    # 200, not 255: "<source>:<id>:<status>" and "<source>:<subject>" must fit the
    # 255-character key columns.
    source_event_id: str = Field(min_length=1, max_length=200)
    status: Literal["problem", "recovery"]
    severity: SeverityField
    subject: str = Field(min_length=1, max_length=200)
    detail: str = Field(default="", max_length=4000)
    occurred_at: UtcDatetime


def dedup_key(event: ZabbixEvent | GenericEvent) -> str:
    """The receiver's repeat key: one job per distinct event."""
    if isinstance(event, ZabbixEvent):
        return f"zabbix:{event.event_id}:{event.event_value}"
    return f"{event.source}:{event.source_event_id}:{event.status}"
```

That is a lot at once, so piece by piece:

- **`Severity`** uses Zabbix's six levels, 0 (not classified) to 5 (disaster). An `IntEnum` is a list of named
  numbers, so `Severity.HIGH > Severity.WARNING` works. `parse` accepts a name in any case or the number, and
  refuses everything else, even `True`. Chapter 7 uses the comparison to decide which incidents send email.
- **`Annotated[..., BeforeValidator(...)]`** attaches a small function that runs on a field before pydantic checks
  it. `SeverityField` turns `"High"` or `4` into `Severity.HIGH`. `UtcDatetime` accepts only a time with a time
  zone (`AwareDatetime`) and converts it to UTC; a time without a zone is refused, because nobody could say what
  it meant.
- **`Digits`** means 1 to 20 digits. When Zabbix fails to fill in a value it sends the placeholder text itself,
  such as `{EVENT.ID}`. That is not digits, so it is refused instead of saved.
- **`ZabbixEvent`** is what Zabbix sends. `event_value` is 1 for a problem and 0 for a recovery. A recovery must
  say which problem it ends (`problem_event_id`); the `model_validator` checks that, after the single fields pass.
- **`GenericEvent`** is for every other program. A problem and its recovery use the **same**
  `source_event_id`; only `status` differs.
- **`extra="ignore"`** drops fields we do not know. A sender that adds a field later does not break us.
- **`dedup_key`** is the repeat key from chapter 4. Zabbix events are keyed by id and value
  (`zabbix:28:1`), other events by source, id and status (`billing:inv-42:problem`). The same event sent twice
  gets the same key, so it becomes one job.

The two test events below are real: they were captured from the test Zabbix in chapter 9. Save the first as
`tests/fixtures/zabbix_problem.json`:

```json
{
  "event_id": "28",
  "problem_event_id": null,
  "event_value": 1,
  "trigger_id": "25227",
  "severity": 4,
  "host": "sentinel-testbed",
  "trigger_name": "Trigger file /tmp/sentinel_trigger exists",
  "item_value": "1",
  "event_time": "2026-12-15T08:50:10Z",
  "event_url": "http://127.0.0.1:8081/tr_events.php?triggerid=25227&eventid=28"
}
```

and the second as `tests/fixtures/zabbix_recovery.json`:

```json
{
  "event_id": "29",
  "problem_event_id": "28",
  "event_value": 0,
  "trigger_id": "25227",
  "severity": 4,
  "host": "sentinel-testbed",
  "trigger_name": "Trigger file /tmp/sentinel_trigger exists",
  "item_value": "0",
  "event_time": "2026-12-15T08:50:40Z",
  "event_url": "http://127.0.0.1:8081/tr_events.php?triggerid=25227&eventid=28"
}
```

The schema tests need no database. The real file has 16 test functions; here are eight that show each rule once:

```python
# file: tests/unit/test_schemas.py
"""Event contracts: Zabbix and generic payloads, severities, dedup keys."""

import json
from datetime import UTC, datetime
from pathlib import Path

import pytest
from pydantic import ValidationError

from sentinel.receiver.schemas import GenericEvent, Severity, ZabbixEvent, dedup_key

FIXTURES = Path(__file__).resolve().parent.parent / "fixtures"


def load(name: str) -> dict:
    return json.loads((FIXTURES / name).read_text())


def test_problem_fixture_parses_and_keys():
    ev = ZabbixEvent.model_validate(load("zabbix_problem.json"))
    assert ev.severity is Severity.HIGH and dedup_key(ev) == f"zabbix:{ev.event_id}:1"


def test_unresolved_macro_is_rejected():
    with pytest.raises(ValidationError, match="event_id"):
        ZabbixEvent.model_validate(
            {**load("zabbix_problem.json"), "event_id": "{EVENT.ID}"}
        )


def test_naive_timestamp_is_rejected():
    with pytest.raises(ValidationError, match="event_time"):
        ZabbixEvent.model_validate(
            {**load("zabbix_problem.json"), "event_time": "2026-12-15T10:00:00"}
        )


def test_time_is_stored_in_utc():
    ev = ZabbixEvent.model_validate(
        {**load("zabbix_problem.json"), "event_time": "2026-12-15T18:00:00+08:00"}
    )
    assert ev.event_time == datetime(2026, 12, 15, 10, 0, tzinfo=UTC)
    assert ev.event_time.tzinfo is UTC


def test_recovery_needs_problem_event_id():
    with pytest.raises(ValidationError):
        ZabbixEvent.model_validate(
            {**load("zabbix_recovery.json"), "problem_event_id": None}
        )


@pytest.mark.parametrize("raw", ["critical", 6, -1, "", "{EVENT.SEVERITY}", True])
def test_unknown_severity_rejected(raw):
    with pytest.raises(ValueError):
        Severity.parse(raw)
    with pytest.raises(ValidationError, match="severity"):
        ZabbixEvent.model_validate({**load("zabbix_problem.json"), "severity": raw})


def _generic(**over):
    base = {
        "source": "billing",
        "source_event_id": "inv-42",
        "status": "problem",
        "severity": "average",
        "subject": "invoice-runner",
        "detail": "queue depth 900",
        "occurred_at": "2026-12-15T10:00:00Z",
    }
    return {**base, **over}


def test_generic_event_key():
    ev = GenericEvent.model_validate(_generic())
    assert dedup_key(ev) == "billing:inv-42:problem"


def test_generic_keys_fit_their_columns():
    longest = GenericEvent.model_validate(
        _generic(
            source="s" * 32,
            source_event_id="e" * 200,
            subject="x" * 200,
            status="recovery",
        )
    )
    assert len(dedup_key(longest)) <= 255
    assert len(f"{longest.source}:{longest.subject}") <= 255
    with pytest.raises(ValidationError, match="subject"):
        GenericEvent.model_validate(_generic(subject="x" * 201))
    with pytest.raises(ValidationError, match="source_event_id"):
        GenericEvent.model_validate(_generic(source_event_id="e" * 201))
```

Left out here: the recovery fixture's key, every severity name one by one, a too-long host, bad `event_url`
values, extra fields, bad `source` names and a generic event without a time zone.

### Step 3: the token check
A **token** is a shared password for programs, sent in a header next to the message.

```python
# file: src/sentinel/receiver/auth.py
"""Per-route token check on the X-Sentinel-Token header (timing-safe compare)."""

import hmac

from fastapi import HTTPException, Request
from pydantic import SecretStr

TOKEN_HEADER = "X-Sentinel-Token"


def check_token(request: Request, expected: SecretStr) -> None:
    """Raise 401 unless the header matches `expected`. Missing and wrong look the same."""
    given = request.headers.get(TOKEN_HEADER, "")
    if not hmac.compare_digest(
        given.encode("utf-8"), expected.get_secret_value().encode("utf-8")
    ):
        raise HTTPException(status_code=401, detail="invalid or missing token")
```

- `hmac.compare_digest` always takes the same time. An ordinary `==` stops at the first wrong letter, and a
  patient attacker could measure that.
- Each door gets its own token (`zabbix_token` and `events_token` from chapter 2). In general, that means a
  token that leaks from one sender does not open the other door, and you can change one without touching the
  other.
- Chapter 2's settings refuse a token shorter than 16 characters. An empty token would match an empty header, and
  let in a request that sent none.

### Step 4: the size limit
```python
# file: src/sentinel/receiver/body.py
"""Read a request body with a size limit, then parse it as one JSON object."""

import json
from typing import Any

from fastapi import HTTPException, Request


async def read_limited(request: Request, limit: int) -> bytes:
    """413 as soon as the body is known to exceed `limit` bytes, before any parsing."""
    declared = request.headers.get("content-length")
    if declared is not None and declared.isdigit() and int(declared) > limit:
        raise HTTPException(status_code=413, detail=f"body over {limit} bytes")
    body = bytearray()
    async for chunk in request.stream():
        body.extend(chunk)
        if len(body) > limit:
            raise HTTPException(status_code=413, detail=f"body over {limit} bytes")
    return bytes(body)


def parse_object(body: bytes) -> dict[str, Any]:
    try:
        data = json.loads(body)
    except ValueError, RecursionError:  # RecursionError: deeply nested arrays
        raise HTTPException(status_code=422, detail="body is not valid JSON") from None
    if not isinstance(data, dict):
        raise HTTPException(status_code=422, detail="body must be a JSON object")
    return data
```

A sender may announce the size (`content-length`) or not. If it announces too much, we refuse at once. Either way
we count the bytes as they arrive and stop at the limit, so nobody can make us hold a huge message in memory.

`async def` and `await` let one program wait for many slow network messages at once without a thread for each.
You only need to know that an `async` function is called with `await`.

`except ValueError, RecursionError:` without brackets is new in Python 3.14 and catches either error. It is not a
typo; older Python needs `except (ValueError, RecursionError):`. `RecursionError` is there because a body like
`[[[[[[...` thousands deep makes the JSON reader give up in that way.

### Step 5: the event routes
```python
# file: src/sentinel/receiver/routes_events.py
"""POST /webhooks/zabbix and POST /events: check, add one job, return. Nothing else."""

import logging
from typing import Any

from fastapi import APIRouter, HTTPException, Request
from fastapi.concurrency import run_in_threadpool
from fastapi.responses import JSONResponse
from pydantic import BaseModel, SecretStr, ValidationError
from sqlalchemy.engine import Engine

from sentinel.queue.repository import enqueue
from sentinel.receiver.auth import check_token
from sentinel.receiver.body import parse_object, read_limited
from sentinel.receiver.schemas import GenericEvent, ZabbixEvent, dedup_key
from sentinel.settings import Settings

log = logging.getLogger(__name__)
LANE = "alerts"


def _validate[M: BaseModel](model: type[M], data: dict[str, Any]) -> M:
    try:
        return model.model_validate(data)
    except ValidationError as exc:
        # Field names and reasons only: the input is not echoed back.
        errors = exc.errors(
            include_url=False, include_input=False, include_context=False
        )
        raise HTTPException(status_code=422, detail=errors) from None


def router(settings: Settings, engine: Engine) -> APIRouter:
    r = APIRouter()

    def _store(job_type: str, event: ZabbixEvent | GenericEvent) -> JSONResponse:
        key = dedup_key(event)
        with engine.begin() as conn:
            result = enqueue(
                conn, job_type, LANE, event.model_dump(mode="json"), dedup_key=key
            )
        log.info(
            "event received",
            extra={
                "job_type": job_type,
                "job_id": result.job_id,
                "new": result.created,
            },
        )
        return JSONResponse(
            status_code=202 if result.created else 200,
            content={"job_id": result.job_id, "duplicate": not result.created},
        )

    async def _accept(
        request: Request,
        token: SecretStr,
        model: type[ZabbixEvent | GenericEvent],
        job_type: str,
    ) -> JSONResponse:
        check_token(request, token)
        body = await read_limited(request, settings.body_limit_bytes)
        event = _validate(model, parse_object(body))
        return await run_in_threadpool(_store, job_type, event)

    @r.post("/webhooks/zabbix")
    async def zabbix_webhook(request: Request) -> JSONResponse:
        return await _accept(
            request, settings.zabbix_token, ZabbixEvent, "zabbix_event"
        )

    @r.post("/events")
    async def generic_events(request: Request) -> JSONResponse:
        return await _accept(
            request, settings.events_token, GenericEvent, "generic_event"
        )

    return r
```

Follow one request through `_accept`, in order: token, size, JSON, shape. Only a message that passes all four
reaches `_store`, which adds **one job** and answers. That is all the receiver does.

- The order matters. A stranger is turned away before we read their body, and a huge body before we parse it.
- `202` means "new, accepted for later". `200` with `"duplicate": true` means "we already have this one". Both
  tell the sender to stop retrying.
- A 422 answer names the fields that failed and why, but never repeats what was sent. In general, echoing input
  back can leak it into logs or other people's screens.
- `def _validate[M: BaseModel](...)` is Python's newer way to write a **generic** function: whatever model class
  you pass in, you get an object of that class back. It does not change what the code does.
- The database call is ordinary blocking code, so `run_in_threadpool` runs it on a helper thread and the server
  can keep answering others meanwhile.
- `router(settings, engine)` builds the routes around the settings and database it is given, instead of
  reaching for global ones. That is what lets the tests hand it a test database.

### Step 6: the health routes
```python
# file: src/sentinel/receiver/routes_health.py
"""GET /healthz and GET /healthz/queue, polled by Zabbix to watch Sentinel itself."""

import logging
from dataclasses import asdict

from fastapi import APIRouter
from fastapi.responses import JSONResponse
from sqlalchemy import text
from sqlalchemy.engine import Engine
from sqlalchemy.exc import SQLAlchemyError

from sentinel.queue.repository import stats

log = logging.getLogger(__name__)
UNAVAILABLE = JSONResponse(status_code=503, content={"status": "unavailable"})


def router(engine: Engine) -> APIRouter:
    r = APIRouter()

    @r.get("/healthz")
    def healthz() -> JSONResponse:
        try:
            with engine.connect() as conn:
                conn.execute(text("SELECT 1"))
        except SQLAlchemyError:
            log.warning("health check: database unreachable")
            return UNAVAILABLE
        return JSONResponse({"status": "ok"})

    @r.get("/healthz/queue")
    def healthz_queue() -> JSONResponse:
        try:
            with engine.connect() as conn:
                return JSONResponse(asdict(stats(conn)))
        except SQLAlchemyError:
            log.warning("queue stats: database unreachable")
            return UNAVAILABLE

    return r
```

`/healthz` lets others check on *us*. Who watches the watchman? Zabbix will, in chapter 9. `/healthz/queue` shows
chapter 4's `stats`: a growing `pending` count or any `dead` jobs mean something is stuck. When the database is
down both answer 503 instead of crashing.

### Step 7: put the app together
```python
# file: src/sentinel/receiver/app.py
"""Builds the receiver's FastAPI app."""

from fastapi import FastAPI
from sqlalchemy.engine import Engine

from sentinel.receiver import routes_events, routes_health
from sentinel.settings import Settings


def create_app(settings: Settings, engine: Engine) -> FastAPI:
    app = FastAPI(
        title="Sentinel receiver", docs_url=None, redoc_url=None, openapi_url=None
    )
    app.include_router(routes_events.router(settings, engine))
    app.include_router(routes_health.router(engine))
    return app
```

FastAPI can publish a manual of your routes at `/docs`. The real receiver turns that off
(`docs_url=None, redoc_url=None, openapi_url=None`), so it answers only the four routes above.

### Step 8: the command and the container
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def receiver(
    host: str = typer.Option("0.0.0.0", "--host"),
    port: int = typer.Option(8080, "--port"),
) -> None:
    """Run the HTTP receiver (webhooks and health checks)."""
    import uvicorn

    from sentinel.db.engine import make_engine
    from sentinel.log import configure_logging
    from sentinel.receiver.app import create_app
    from sentinel.settings import get_settings

    configure_logging()
    settings = get_settings()
    engine = make_engine(settings.db_url.get_secret_value())
    # log_config=None: uvicorn logs through the JSON handler set up above.
    uvicorn.run(create_app(settings, engine), host=host, port=port, log_config=None)
```

The imports sit inside the function so that `sentinel settings --example` does not have to load the web server.
`configure_logging` is chapter 2's JSON logger, which hides secrets.

```yaml
# add to: compose.yaml (under services)
  receiver:
    <<: *app
    profiles: [core]
    command: ["receiver", "--host", "0.0.0.0", "--port", "8080"]
    restart: unless-stopped
    ports:
      - "8080:8080"
```

- `<<: *app` copies the shared block from chapter 3: the image, `.env`, the database address and "wait for
  MariaDB to be healthy".
- `profiles: [core]` puts it in the group of services that make up the running system.
- `restart: unless-stopped` brings it back after a crash or a reboot.
- `--host 0.0.0.0` inside the container means "answer on every network card of the container", which is how
  Docker's port mapping reaches it.
- `"8080:8080"` publishes port 8080 on **every** network card of your computer. The real testbed publishes every
  port to the LAN at the user's request ([topology](../architecture/topology.md)); here the token guards the
  door. On your own laptop, write `"127.0.0.1:8080:8080"` instead,
  so only your own computer can knock.

### Step 9: tests against the real database
The real receiver tests send requests to the app with FastAPI's `TestClient` and look at the `sentinel_test`
database, using chapter 3's `engine` fixture. They make their own settings, with short test tokens and a 4 KiB
body limit so the size test stays small. The real file has 15 tests; here are ten.

```python
# file: tests/integration/test_receiver.py
"""Receiver: auth, 202/200/401/422/413, one job per event, health routes (needs MariaDB)."""

import json
from pathlib import Path

import pytest
from fastapi.testclient import TestClient
from sqlalchemy import func, select

from sentinel.db.engine import make_engine
from sentinel.db.tables import jobs
from sentinel.receiver.app import create_app
from sentinel.settings import Settings

FIXTURES = Path(__file__).resolve().parent.parent / "fixtures"
ZT = "zabbix-test-token"
ET = "events-test-token"


def make_settings(**over) -> Settings:
    base = {
        "db_url": "mysql+pymysql://unused@127.0.0.1:1/unused",
        "zabbix_token": ZT,
        "events_token": ET,
        "body_limit_bytes": 4096,
    }
    return Settings(_env_file=None, **{**base, **over})  # type: ignore[call-arg]


@pytest.fixture
def client(engine):
    with TestClient(create_app(make_settings(), engine)) as c:
        yield c


def problem() -> dict:
    return json.loads((FIXTURES / "zabbix_problem.json").read_text())


def generic() -> dict:
    return {
        "source": "billing",
        "source_event_id": "inv-42",
        "status": "problem",
        "severity": "high",
        "subject": "invoice-runner",
        "detail": "queue depth 900",
        "occurred_at": "2026-12-15T10:00:00Z",
    }


def job_count(engine) -> int:
    with engine.connect() as conn:
        return conn.execute(select(func.count()).select_from(jobs)).scalar_one()


def test_new_event_returns_202_and_one_job(client, engine):
    r = client.post(
        "/webhooks/zabbix", json=problem(), headers={"X-Sentinel-Token": ZT}
    )
    assert r.status_code == 202 and r.json()["duplicate"] is False
    with engine.connect() as conn:
        row = conn.execute(select(jobs)).one()
    assert row.id == r.json()["job_id"]
    assert (row.job_type, row.lane, row.dedup_key) == (
        "zabbix_event",
        "alerts",
        "zabbix:28:1",
    )
    assert row.payload["event_time"].startswith("2026-12-15T08:50:10")  # UTC


def test_duplicate_returns_200_same_job_id(client, engine):
    first = client.post(
        "/webhooks/zabbix", json=problem(), headers={"X-Sentinel-Token": ZT}
    )
    again = client.post(
        "/webhooks/zabbix", json=problem(), headers={"X-Sentinel-Token": ZT}
    )
    assert again.status_code == 200 and again.json()["duplicate"] is True
    assert again.json()["job_id"] == first.json()["job_id"]
    assert job_count(engine) == 1


def test_generic_event_202(client, engine):
    r = client.post("/events", json=generic(), headers={"X-Sentinel-Token": ET})
    assert r.status_code == 202
    with engine.connect() as conn:
        row = conn.execute(select(jobs)).one()
    assert (row.job_type, row.dedup_key) == ("generic_event", "billing:inv-42:problem")


def test_missing_token_401(client, engine):
    r = client.post("/webhooks/zabbix", json=problem())
    assert r.status_code == 401 and job_count(engine) == 0


def test_events_token_not_accepted_on_zabbix_route(client, engine):
    r = client.post(
        "/webhooks/zabbix", json=problem(), headers={"X-Sentinel-Token": ET}
    )
    assert r.status_code == 401
    r = client.post("/events", json=generic(), headers={"X-Sentinel-Token": ZT})
    assert r.status_code == 401
    assert job_count(engine) == 0


def test_invalid_body_422_names_field(client, engine):
    r = client.post(
        "/webhooks/zabbix",
        json={**problem(), "event_id": "{EVENT.ID}"},
        headers={"X-Sentinel-Token": ZT},
    )
    assert r.status_code == 422
    assert ["event_id"] in [e["loc"] for e in r.json()["detail"]]
    assert "{EVENT.ID}" not in r.text  # input is not echoed back
    assert job_count(engine) == 0


def test_oversized_body_413(client, engine):
    big = {**problem(), "item_value": "x" * 5000}
    r = client.post("/webhooks/zabbix", json=big, headers={"X-Sentinel-Token": ZT})
    assert r.status_code == 413 and job_count(engine) == 0


def test_healthz_503_when_db_down():
    dead = make_engine("mysql+pymysql://u:p@127.0.0.1:1/x")
    with TestClient(create_app(make_settings(), dead)) as c:
        r = c.get("/healthz")
        assert r.status_code == 503 and r.json()["status"] == "unavailable"
        assert c.get("/healthz/queue").status_code == 503


def test_queue_stats_shape(client):
    client.post("/webhooks/zabbix", json=problem(), headers={"X-Sentinel-Token": ZT})
    r = client.get("/healthz/queue")
    assert r.status_code == 200
    body = r.json()
    assert set(body) == {"pending", "processing", "dead", "oldest_pending_age_s"}
    assert body["pending"] == 1 and body["dead"] == 0


def test_deeply_nested_json_422(client):
    r = client.post(
        "/webhooks/zabbix",
        content=b"[" * 4000,
        headers={"X-Sentinel-Token": ZT, "Content-Type": "application/json"},
    )
    assert r.status_code == 422
```

Left out here: a wrong token (same answer as a missing one), a body that is not JSON, a JSON list instead of an
object, an oversized body sent without `content-length`, and a plain `/healthz` that answers ok.

## Check it works
Run the four checks (MariaDB must be up for the integration tests):

```bash
uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
```

Then start the receiver for real:

```bash
docker compose --profile core up -d --build receiver
curl -s localhost:8080/healthz
```

Expected: `{"status":"ok"}`. Now a helper that sends a generic event (paste it in your terminal). It reads the
events token from `.env` and stamps the current time in UTC:

```bash
event() {  # event <id> <problem|recovery> <severity> <subject> <detail>
  curl -s -w ' (%{http_code})\n' localhost:8080/events \
    -H "X-Sentinel-Token: $(grep '^SENTINEL_EVENTS_TOKEN=' .env | cut -d= -f2-)" \
    -H 'Content-Type: application/json' \
    -d "{\"source\":\"shop\",\"source_event_id\":\"$1\",\"status\":\"$2\",\"severity\":\"$3\",\"subject\":\"$4\",\"detail\":\"$5\",\"occurred_at\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}"
}
event 1 problem high payment-server "Disk almost full"
event 1 problem high payment-server "Disk almost full"
db "SELECT id, job_type, dedup_key, status FROM jobs"
curl -s localhost:8080/healthz/queue
```

The first call answers `{"job_id":7,"duplicate":false} (202)` (your id will differ), the second the same id
with `"duplicate":true` `(200)`. The table has **one** row, with the key `shop:1:problem`. It is `pending` because nobody works on it yet,
and `/healthz/queue` counts it. Working on it is the next chapter.

Try the doorman too: `event 2 problem critical x y` gets 422 (no such severity), and the same `curl` without the
token header gets 401. *(These outputs are from reading the code and its tests; the commands were not run for
this tutorial.)*

Commit: `git add -A && git commit -m "feat: receiver"`.

## Lessons from the real build
- **Check limits against the database.** The phase 2 review found that long names could produce a key longer than
  its 255-character column: an error 500, or a job that died on every try. `source_event_id` and `subject` are now
  limited to 200, so every key fits, and `test_generic_keys_fit_their_columns` checks it (code commit `2531cd9`).
- **Refusing can also lose data.** A 422 for a value that is slightly too long throws away a real alert, because
  Zabbix gives up after its retries. A long text item value was lost exactly that way. The sender now shortens
  long text to the receiver's limits first (`b92581f`; you will see it in chapter 9).
- **Odd input must not crash the door.** Deeply nested JSON gave a 500 until `RecursionError` was caught; now it
  is a 422 (`2531cd9`).
- **An empty secret is no secret.** An empty token let requests in without a header. Settings now refuse tokens
  under 16 characters at startup (`2531cd9`).

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/receiver/` | Same files, same code |
| `receiver` command and service | Same in `src/sentinel/cli.py` and `compose.yaml` |
| Tests | `tests/unit/test_schemas.py`, `tests/integration/test_receiver.py` (more cases) |
| The message format | [design.md, Interfaces](../architecture/design.md#interfaces) |

Next: [chapter 6, the worker and incidents](06-worker-and-incidents.md).
