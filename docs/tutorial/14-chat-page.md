---
components: [src/sentinel/web/, src/sentinel/cli.py, src/sentinel/settings.py, compose.yaml, Dockerfile, tests/integration/test_web.py]
---
# Chapter 14: The chat page

**You will:** put the chatbot on a web page, behind a lock.
**Before this:** [chapter 13](13-chatbot.md).

> **Which code this follows.** The testbed's *working tree* as read on 2026-12-17. `web/app.py`, the three page files
> and `tests/integration/test_web.py` had changes that were not committed yet: the route trace under every answer
> (left out here, see Step 2) and the removal of the "Incidents: #N" line under answers. The ports on `0.0.0.0` are
> also uncommitted.

## The problem
Nobody wants to type Python into a terminal to ask a question. A web page is easy for everyone, which is also the
danger:
- Strangers on the network could read about your incidents.
- One answer keeps 4 processor cores busy for half a minute or more. Ten people at once, and everyone waits.
- The answer contains text from outside. Shown carelessly, it could run as a program in the reader's browser. This
  attack is called **cross-site scripting (XSS)**.

## The options
| Option | Good | Bad for us |
|---|---|---|
| A bot in Teams or Slack | People are already there | Needs a public address and approvals ([D11](../decisions/d11-teams-phased-delivery.md)) |
| React, Vue or similar | Great for large apps | A build step and hundreds of dependencies, for one input box |
| **One plain HTML page** | Three small files, nothing to build | You write the few lines yourself |

| Who may enter? | Good | Bad |
|---|---|---|
| Everyone | Simple | No |
| **One shared token** | Simple, enough for a first version | You cannot tell people apart |
| Personal login | Right for many users | Much more to build and run |

## Why this one
- **The project recorded:** a small web page "to keep things simple", served by its own `sentinel web` process, with no
  front-end framework and no build step ([D17](../decisions/d17-email-warnings-web-chat.md)). Access is a shared token,
  a user name that people type in themselves, one answer at a time, and 10 questions per user in 10 minutes
  ([D22](../decisions/d22-chat-access.md)). D22 is marked *provisional*: who may use the page is still an open
  question.
- **In general:** it is fine to ship a simple lock, as long as you write down that it is one. The typed-in user name is
  **declared, not verified**: anyone with the token can type any name. It only keeps one person's notes and
  conversations apart from another's.

## Build it
### Step 1: settings
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    web_token: SecretStr | None = None
    chat_rate_limit: int = 10
    chat_rate_window_s: int = 600
```

The token is optional in the settings, because only the chat page needs it. The page refuses to start without it
(Step 2). It must be long enough, like the other two tokens, so add it to the validator from chapter 2:

```python
# add to: src/sentinel/settings.py (replace the decorator line of _token_long_enough)
    @field_validator("zabbix_token", "events_token", "web_token")
```

Now create a token and regenerate the example file:

```bash
echo "SENTINEL_WEB_TOKEN=$(openssl rand -hex 16)" >> .env
uv run sentinel settings --example > .env.example
```

### Step 2: the server
The real `web/app.py` also adds a **route** to every reply: the list of steps the question went through, which the page
shows under each answer. Chapter 13 left the route out of the chatbot, so it is left out here too. Taken out: the
`before` and `route` lists in `chat_endpoint`, the `received` and `total` timings, the import of `chars` and `step`,
and `route` in the reply. Everything else is the real file.

```python
# file: src/sentinel/web/__init__.py
"""The chat page (D17, D22): one HTML page and POST /api/chat."""
```

```python
# file: src/sentinel/web/app.py
"""FastAPI app for the chat page.

Access (D22): the X-Sentinel-Token header must match SENTINEL_WEB_TOKEN; the user id
is declared by the page and not verified; one answer at a time (429 when busy) and a
per-user limit on questions. The page shows answers with textContent, never as HTML.
"""

import logging
import re
import threading
import time
from collections import defaultdict, deque
from collections.abc import Callable
from pathlib import Path
from typing import Annotated

from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import FileResponse, JSONResponse
from pydantic import BaseModel, StringConstraints, ValidationError
from starlette.concurrency import run_in_threadpool
from starlette.middleware.base import BaseHTTPMiddleware, RequestResponseEndpoint
from starlette.responses import Response

from sentinel.chatbot.graph import Answer
from sentinel.receiver.auth import check_token
from sentinel.receiver.body import parse_object, read_limited
from sentinel.settings import Settings

log = logging.getLogger(__name__)
STATIC = Path(__file__).parent / "static"
BODY_LIMIT = 16384
MAX_TRACKED_USERS = 1000
_CONTROL = re.compile(r"[\x00-\x08\x0b\x0c\x0e-\x1f\x7f]")
CSP = (
    "default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; "
    "img-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
)
BUSY = "Another question is being answered. Try again in a moment."
UNAVAILABLE = "The assistant is not available right now. Please try again in a minute."

Ask = Callable[[str, str, str], Answer]


class ChatRequest(BaseModel):
    conversation_id: Annotated[str, StringConstraints(pattern=r"^[A-Za-z0-9-]{8,64}$")]
    user: Annotated[str, StringConstraints(pattern=r"^[A-Za-z0-9._-]{1,64}$")]
    question: Annotated[
        str, StringConstraints(strip_whitespace=True, min_length=1, max_length=2000)
    ]


class RateLimiter:
    """At most `limit` questions per user in `window_s` seconds."""

    def __init__(
        self, limit: int, window_s: float, clock: Callable[[], float] = time.monotonic
    ):
        self.limit, self.window_s, self.clock = limit, window_s, clock
        self.asked: dict[str, deque[float]] = defaultdict(deque)
        self.lock = threading.Lock()

    def allow(self, user: str) -> bool:
        now = self.clock()
        with self.lock:
            times = self.asked[user]
            while times and now - times[0] >= self.window_s:
                times.popleft()
            if len(times) >= self.limit:
                return False
            times.append(now)
            if len(self.asked) > MAX_TRACKED_USERS:  # user ids are declared, so prune
                for user_id in [
                    u for u, t in self.asked.items() if now - t[-1] >= self.window_s
                ]:
                    del self.asked[user_id]
            return True


class SecurityHeaders(BaseHTTPMiddleware):
    async def dispatch(
        self, request: Request, call_next: RequestResponseEndpoint
    ) -> Response:
        response = await call_next(request)
        response.headers["Content-Security-Policy"] = CSP
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["Referrer-Policy"] = "no-referrer"
        response.headers["Cache-Control"] = "no-store"
        return response


def create_app(
    settings: Settings, ask: Ask, clock: Callable[[], float] = time.monotonic
) -> FastAPI:
    if settings.web_token is None:
        raise ValueError("SENTINEL_WEB_TOKEN must be set to run the chat page")
    token = settings.web_token
    busy = threading.Lock()
    limiter = RateLimiter(settings.chat_rate_limit, settings.chat_rate_window_s, clock)
    app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)
    app.add_middleware(SecurityHeaders)

    @app.get("/")
    def page() -> FileResponse:
        return FileResponse(STATIC / "chat.html", media_type="text/html; charset=utf-8")

    @app.get("/static/{name}")
    def static(name: str) -> FileResponse:
        files = {"chat.js": "text/javascript", "chat.css": "text/css"}
        if name not in files:
            raise HTTPException(status_code=404)
        return FileResponse(STATIC / name, media_type=f"{files[name]}; charset=utf-8")

    @app.get("/healthz")
    def healthz() -> dict[str, str]:
        return {"status": "ok"}

    @app.post("/api/chat")
    async def chat_endpoint(request: Request) -> JSONResponse:
        check_token(request, token)
        body = parse_object(await read_limited(request, BODY_LIMIT))
        try:
            req = ChatRequest.model_validate(body)
        except ValidationError as exc:
            detail = exc.errors(
                include_url=False, include_input=False, include_context=False
            )
            return JSONResponse({"detail": detail}, status_code=422)
        if _CONTROL.search(req.question):
            return JSONResponse(
                {"detail": "question must be plain text"}, status_code=422
            )
        # Busy is checked first, so being told to wait does not use up the user's limit.
        if not busy.acquire(blocking=False):
            return JSONResponse({"detail": BUSY}, status_code=429)
        if not limiter.allow(req.user):
            busy.release()
            return JSONResponse(
                {"detail": "Too many questions; wait a few minutes."}, status_code=429
            )
        started = time.monotonic()
        try:
            answer = await run_in_threadpool(
                ask, req.conversation_id, req.user, req.question
            )
        except Exception as exc:  # noqa: BLE001 - any failure becomes one friendly reply
            log.warning("chat answer failed", extra={"error": type(exc).__name__})
            return JSONResponse({"detail": UNAVAILABLE}, status_code=503)
        finally:
            busy.release()
        log.info(
            "chat answered",
            extra={
                "seconds": round(time.monotonic() - started, 1),
                "incidents": answer.incident_ids,
            },
        )
        return JSONResponse(
            {
                "answer": answer.text,
                "incident_ids": answer.incident_ids,
            }
        )

    return app
```

Piece by piece:
- **`create_app(settings, ask)`** is the same pattern as the receiver in chapter 5: the app gets what it needs as
  arguments. `ask` is any function with the shape of `Chatbot.ask` from chapter 13, so the tests can pass a fake one.
- **The token** is checked with `check_token` from the receiver (chapter 5): the same `X-Sentinel-Token` header and a
  comparison that takes the same time whether the first or the last letter is wrong.
- **The body** is read with the receiver's `read_limited` and `parse_object`: at most 16 KB, and it must be one JSON
  object. `ChatRequest` then checks each field: the conversation id and user name may only hold safe letters, and the
  question is 1-2,000 characters. `_CONTROL` refuses invisible control characters.
- **One answer at a time.** `busy` is a lock. `acquire(blocking=False)` takes it if it is free and otherwise returns
  `False` at once, so the second person gets 429 "busy" instead of waiting. The lock is checked *before* the rate limit.
- **`RateLimiter`** remembers when each user asked, and allows `chat_rate_limit` (10) questions in
  `chat_rate_window_s` (600) seconds. The user name is typed in, so someone could invent thousands of names; above 1,000
  names, idle ones are forgotten.
- **`run_in_threadpool`** runs the slow, ordinary (not `async`) chatbot in a separate thread, so the server can still
  answer "busy" to others meanwhile.
- **Errors.** Any failure in the chatbot (model down, Qdrant down) becomes one friendly 503. The log names only the kind
  of error, never the question or the answer.
- **Static files.** Only `chat.js` and `chat.css` can be fetched, by name. `/static/../app.py` gets 404.
- **Headers.** The **Content-Security-Policy** (CSP) header tells the browser: "run only scripts and styles that come as
  files from this server, connect only to this server, and allow nothing else." Even if harmful code slipped into the
  page, the browser would refuse to run it. That is why the page has no inline `<script>` or `style=`: a strict CSP
  blocks those too. The other headers stop the browser from guessing file types, sending the page address to other
  sites, and keeping answers in its cache.

### Step 3: the page
Three files, no framework, nothing to build. The HTML is the real file.

```html
<!-- file: src/sentinel/web/static/chat.html -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sentinel Agent chat</title>
<link rel="stylesheet" href="/static/chat.css">
<script src="/static/chat.js" defer></script>
</head>
<body>
<main>
  <header>
    <h1>Sentinel Agent</h1>
    <p class="who" id="who" hidden></p>
  </header>

  <form id="signin" autocomplete="off">
    <label for="user">Your name</label>
    <input id="user" name="user" required maxlength="64" pattern="[A-Za-z0-9._\-]{1,64}"
           title="Letters, digits, dot, dash or underscore">
    <label for="token">Access token</label>
    <input id="token" name="token" type="password" required minlength="16">
    <button type="submit">Start</button>
  </form>

  <section id="chat" hidden>
    <ol id="log" aria-live="polite"></ol>
    <p id="status" role="status" hidden></p>
    <form id="ask" autocomplete="off">
      <label for="question">Message</label>
      <textarea id="question" name="question" rows="3" maxlength="2000" required
                placeholder="Ask anything, for example: what happened with the api TPS this morning?"></textarea>
      <div class="actions">
        <button type="submit" id="send">Send</button>
        <button type="button" id="new">New conversation</button>
      </div>
    </form>
  </section>
</main>
</body>
</html>
```

`defer` runs the script after the page is read. `aria-live` makes screen readers announce new answers.

This is the page as first built, with the route left out. Since 2026-12-17 the real page is laid out like
ChatGPT (two sidebars, the model's name at the top) and reads its answer from `POST /api/chat/stream`, which
sends each route step as it happens, so the real `chat.js` (about 400 lines) is mostly that sidebar
([concepts/ai-chatbot.md](../concepts/ai-chatbot.md), points 7 and 8). The small version below is still the
right first step: one request, one answer, `textContent` only.

```javascript
// file: src/sentinel/web/static/chat.js
// Sentinel Agent chat page. Every answer is inserted with textContent, never as HTML.
"use strict";

(function () {
  const $ = (id) => document.getElementById(id);
  const store = window.sessionStorage;

  function newConversation() {
    // The UUID helper of window.crypto exists only on HTTPS or localhost pages; getRandomValues works on plain HTTP too.
    const bytes = window.crypto.getRandomValues(new Uint8Array(16));
    const id = Array.from(bytes, (b) => b.toString(16).padStart(2, "0")).join("");
    store.setItem("sentinel.conversation", id);
    $("log").replaceChildren();
    return id;
  }

  function add(kind, from, text) {
    const item = document.createElement("li");
    item.className = kind;
    const label = document.createElement("span");
    label.className = "from";
    label.textContent = from;
    const body = document.createElement("span");
    body.textContent = text;
    item.append(label, body);
    $("log").append(item);
    item.scrollIntoView({ block: "end" });
    return item;
  }

  function showChat() {
    $("signin").hidden = true;
    $("chat").hidden = false;
    $("who").hidden = false;
    $("who").textContent = "Signed in as " + store.getItem("sentinel.user");
    if (!store.getItem("sentinel.conversation")) newConversation();
    $("question").focus();
  }

  function detailText(data, status) {
    if (data && typeof data.detail === "string") return data.detail;
    if (status === 422) return "The question was not accepted: plain text, at most 2000 characters.";
    if (status === 401) return "The access token was not accepted. Reload the page and sign in again.";
    return "Something went wrong (" + status + "). Please try again.";
  }

  async function ask(event) {
    event.preventDefault();
    const question = $("question").value.trim();
    if (!question) return;
    add("user", "You", question);
    $("question").value = "";
    $("send").disabled = true;
    $("status").hidden = false;
    $("status").textContent = "Thinking. Answers take about half a minute.";
    try {
      const response = await fetch("/api/chat", {
        method: "POST",
        headers: { "Content-Type": "application/json", "X-Sentinel-Token": store.getItem("sentinel.token") },
        body: JSON.stringify({
          conversation_id: store.getItem("sentinel.conversation"),
          user: store.getItem("sentinel.user"),
          question: question,
        }),
      });
      let data = null;
      try { data = await response.json(); } catch (e) { data = null; }
      if (response.ok && data && typeof data.answer === "string") {
        add("bot", "Sentinel", data.answer);
      } else {
        add("error", "Error", detailText(data, response.status));
        if (response.status === 401) { store.removeItem("sentinel.token"); }
      }
    } catch (e) {
      add("error", "Error", "The server could not be reached.");
    } finally {
      $("send").disabled = false;
      $("status").hidden = true;
      $("question").focus();
    }
  }

  document.addEventListener("DOMContentLoaded", function () {
    $("signin").addEventListener("submit", function (event) {
      event.preventDefault();
      store.setItem("sentinel.user", $("user").value.trim());
      store.setItem("sentinel.token", $("token").value);
      $("token").value = "";
      showChat();
    });
    $("ask").addEventListener("submit", ask);
    $("question").addEventListener("keydown", function (event) {
      if (event.key === "Enter" && !event.shiftKey) { event.preventDefault(); $("ask").requestSubmit(); }
    });
    $("new").addEventListener("click", function () { newConversation(); $("question").focus(); });
    if (store.getItem("sentinel.user") && store.getItem("sentinel.token")) showChat();
  });
})();
```

The rules that keep it safe:
- **`textContent`, never `innerHTML`.** `textContent` puts text in as text: `<b>` stays the three characters `<b>`.
  `innerHTML` would make it bold, and `<img src=x onerror=...>` would run a program. Every answer, name and error goes
  in through `textContent`.
- **`sessionStorage`** keeps the token and name for this browser tab only, and forgets them when the tab closes. A 401
  removes the stored token.
- **The conversation id** is 16 random bytes written as 32 letters and digits, made with `crypto.getRandomValues`.
  "New conversation" makes a new id, so the server starts a new thread.
- The page sends the answer only to the screen. The server never sees HTML from the page.

The CSS is the real file minus its last twelve lines, which style the route. It uses **CSS variables** (`--accent`
and so on), named values set once at the top and reused below.

```css
/* file: src/sentinel/web/static/chat.css */
:root {
  --bg: #f6f7f9;
  --panel: #ffffff;
  --text: #1d2330;
  --muted: #5b6475;
  --border: #d5dae3;
  --accent: #2357c6;
  --accent-text: #ffffff;
  --user-bg: #e8eefb;
  --error-bg: #fdecec;
  --error-text: #8a1c1c;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 16px;
  --space-4: 24px;
  --radius: 6px;
  --font: system-ui, -apple-system, "Segoe UI", sans-serif;
  --size: 15px;
  --size-small: 13px;
  --control-height: 36px;
}
[hidden] { display: none !important; }
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: var(--size)/1.5 var(--font); }
main { max-width: 760px; margin: 0 auto; padding: var(--space-4) var(--space-3); }
header { display: flex; align-items: baseline; justify-content: space-between; gap: var(--space-3); }
h1 { font-size: 20px; margin: 0 0 var(--space-3); }
.who { color: var(--muted); font-size: var(--size-small); margin: 0; }
form { display: flex; flex-direction: column; gap: var(--space-2); }
label { font-weight: 600; font-size: var(--size-small); }
input, textarea { font: inherit; padding: var(--space-2); border: 1px solid var(--border);
  border-radius: var(--radius); background: var(--panel); color: var(--text); }
input { height: var(--control-height); }
button { height: var(--control-height); padding: 0 var(--space-3); border-radius: var(--radius);
  border: 1px solid var(--accent); background: var(--accent); color: var(--accent-text);
  font: inherit; cursor: pointer; }
button[type="button"] { background: var(--panel); color: var(--accent); }
button:disabled { opacity: 0.6; cursor: default; }
.actions { display: flex; gap: var(--space-2); }
#log { list-style: none; margin: 0 0 var(--space-3); padding: 0; display: flex; flex-direction: column;
  gap: var(--space-2); }
#log li { padding: var(--space-2) var(--space-3); border-radius: var(--radius); border: 1px solid var(--border);
  background: var(--panel); white-space: pre-wrap; overflow-wrap: anywhere; }
#log li.user { background: var(--user-bg); }
#log li.error { background: var(--error-bg); color: var(--error-text); }
#log .from { display: block; font-size: var(--size-small); font-weight: 600; color: var(--muted); }
#log li.error .from { color: var(--error-text); }
#status { color: var(--muted); font-size: var(--size-small); }
```

`white-space: pre-wrap` keeps the line breaks of an answer, which matters because answers are plain text.

### Step 4: the command
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def web(
    host: str = typer.Option("127.0.0.1", "--host"),
    port: int = typer.Option(8092, "--port"),
) -> None:
    """Run the chat page (needs SENTINEL_WEB_TOKEN, the llm, embeddings and qdrant)."""
    import httpx
    import uvicorn

    from sentinel.chatbot.checkpointer import make_checkpointer
    from sentinel.chatbot.graph import Chatbot, build_graph
    from sentinel.log import configure_logging
    from sentinel.settings import get_settings
    from sentinel.vectorstore.qdrant import make_client
    from sentinel.web.app import create_app

    configure_logging()
    settings = get_settings()
    http = httpx.Client(timeout=settings.http_timeout_s)
    graph = build_graph(
        settings,
        http,
        make_client(settings),
        make_checkpointer(settings.checkpoint_path),
    )
    app = create_app(settings, Chatbot(graph).ask)
    uvicorn.run(app, host=host, port=port, log_config=None)
```

This is where everything meets: the chatbot from chapter 13 is built once, and its `ask` is handed to the page. By
default it listens on `127.0.0.1`, so a `sentinel web` started by hand is not open to the network by accident.

### Step 5: the container
```yaml
# add to: compose.yaml (under services, after llm)
  # Chat page (D22): published on all interfaces at the user's request (2026-12-16); token required.
  web:
    build: .
    image: sentinel-app:latest
    profiles: [chat]
    env_file: .env
    command: ["web", "--host", "0.0.0.0"]  # published on all interfaces (0.0.0.0)
    restart: unless-stopped
    volumes:
      - sentinel-chat:/data
    ports:
      - "0.0.0.0:8092:8092"
    depends_on:
      - llm
      - embeddings
      - qdrant
```

```yaml
# add to: compose.yaml (under volumes at the bottom)
  sentinel-chat:
```

Notes:
- Inside a container, `127.0.0.1` means "this container only", so compose passes `--host 0.0.0.0`; the `ports` line
  decides who outside can reach it.
- `web` does not use the `x-app` anchor from chapter 3, so it has no `depends_on: mariadb` and no compose-made
  `SENTINEL_DB_URL`. The chatbot does not use MariaDB. The settings still require `SENTINEL_DB_URL`, which comes from
  `.env`.
- The volume `sentinel-chat` is mounted on `/data`, where chapter 13 put `checkpoints.sqlite`. Conversations survive a
  rebuild of the container.
- **The port.** The real project publishes `0.0.0.0:8092`, at the user's request on 2026-12-16, so any machine on the
  network opens the page in plain HTTP, token included. On your own computer write `"127.0.0.1:8092:8092"`.
- Run exactly one `web`: the SQLite file, the "busy" lock and the rate limit all live in that one process.

**The `/data` folder.** The Dockerfile from chapter 3 already creates `/data` and gives it to the `sentinel` user. In
the real file those lines are:

```dockerfile
RUN useradd --system --no-create-home sentinel \
    && mkdir /data && chown sentinel /data  # chat checkpoints volume (D20)
```

In general, when Docker mounts a new, empty named volume on a folder, it first copies that folder's contents and owner
from the image. That is why the folder must exist and belong to `sentinel` in the image: otherwise the program,
which does not run as root, could not write its SQLite file.

### Step 6: tests
The real test file as first built, minus two things that belong to the route: the test
`test_route_wraps_the_chatbot_steps`, and the lines in two other tests that check the route. (The real file now
also tests the live stream and `/api/info`: 19 tests.) It lives in `tests/integration/` but needs neither MariaDB
nor Qdrant: the chatbot is a fake.

```python
# file: tests/integration/test_web.py
"""Chat page: token, input checks, one answer at a time, rate limit, answers as JSON text."""

import threading

import pytest
from fastapi.testclient import TestClient

from sentinel.chatbot.graph import Answer
from sentinel.web.app import BUSY, UNAVAILABLE, create_app
from tests.helpers import make_settings

TOKEN = "web-test-token-0123456789"
HEADERS = {"X-Sentinel-Token": TOKEN}


def body(
    question="Why was the api TPS low?", user="alice", conversation_id="conv-0001"
):
    return {"conversation_id": conversation_id, "user": user, "question": question}


class FakeBot:
    def __init__(self, fail=False):
        self.calls = []
        self.fail = fail
        self.release = None
        self.entered = threading.Event()

    def ask(self, conversation_id, user, question):
        self.entered.set()
        if self.release is not None:
            self.release.wait(5)
        if self.fail:
            raise RuntimeError("model down")
        self.calls.append((conversation_id, user, question))
        return Answer("<b>Incident #18</b> explains it.", [18])


def client(bot, **over):
    settings = make_settings(web_token=TOKEN, **over)
    return TestClient(create_app(settings, bot.ask))


def test_page_served():
    c = client(FakeBot())
    page = c.get("/")
    assert page.status_code == 200 and "text/html" in page.headers["content-type"]
    assert "script-src 'self'" in page.headers["content-security-policy"]
    assert "textContent" in c.get("/static/chat.js").text
    assert "innerHTML" not in c.get("/static/chat.js").text
    # randomUUID is missing on plain-HTTP pages that are not localhost (seen in Chromium).
    assert "randomUUID" not in c.get("/static/chat.js").text
    assert c.get("/static/../app.py").status_code == 404
    assert c.get("/static/app.py").status_code == 404


def test_question_routes_to_graph():
    bot = FakeBot()
    r = client(bot).post("/api/chat", json=body(), headers=HEADERS)
    assert r.status_code == 200
    # The answer is returned as text; the page shows it with textContent.
    data = r.json()
    assert data["answer"] == "<b>Incident #18</b> explains it."
    assert data["incident_ids"] == [18]
    assert bot.calls == [("conv-0001", "alice", "Why was the api TPS low?")]


@pytest.mark.parametrize(
    "headers", [{}, {"X-Sentinel-Token": "wrong-token-0123456789"}]
)
def test_token_required(headers):
    bot = FakeBot()
    r = client(bot).post("/api/chat", json=body(), headers=headers)
    assert r.status_code == 401 and bot.calls == []


def test_no_web_token_refuses_to_start():
    with pytest.raises(ValueError, match="SENTINEL_WEB_TOKEN"):
        create_app(make_settings(), FakeBot().ask)


@pytest.mark.parametrize(
    "bad",
    [
        body(question="x" * 2001),
        body(question="   "),
        body(question="hello\x00world"),
        body(user="alice smith"),
        body(user="<script>"),
        body(conversation_id="../../etc"),
        {"question": "no ids"},
    ],
)
def test_bad_input_422(bad):
    bot = FakeBot()
    r = client(bot).post("/api/chat", json=bad, headers=HEADERS)
    assert r.status_code == 422 and bot.calls == []


def test_long_question_422():
    r = client(FakeBot()).post(
        "/api/chat", json=body(question="a" * 2001), headers=HEADERS
    )
    assert r.status_code == 422


def test_oversized_body_413():
    r = client(FakeBot()).post(
        "/api/chat", content=b'{"q": "' + b"a" * 20000 + b'"}', headers=HEADERS
    )
    assert r.status_code == 413


def test_concurrent_questions_limited():
    bot = FakeBot()
    bot.release = threading.Event()
    c = client(bot)
    results = {}

    def first():
        results["first"] = c.post("/api/chat", json=body(), headers=HEADERS)

    t = threading.Thread(target=first)
    t.start()
    assert bot.entered.wait(5)  # the first question is being answered now
    second = c.post("/api/chat", json=body(user="bob"), headers=HEADERS)
    bot.release.set()
    t.join()
    assert second.status_code == 429 and second.json()["detail"] == BUSY
    assert results["first"].status_code == 200
    assert (
        c.post("/api/chat", json=body(user="bob"), headers=HEADERS).status_code == 200
    )


def test_rate_limit_per_user():
    now = [0.0]
    settings = make_settings(web_token=TOKEN, chat_rate_limit=2, chat_rate_window_s=600)
    c = TestClient(create_app(settings, FakeBot().ask, clock=lambda: now[0]))
    codes = [
        c.post("/api/chat", json=body(), headers=HEADERS).status_code for _ in range(3)
    ]
    assert codes == [200, 200, 429]
    assert (
        c.post("/api/chat", json=body(user="bob"), headers=HEADERS).status_code == 200
    )
    now[0] = 601
    assert c.post("/api/chat", json=body(), headers=HEADERS).status_code == 200


def test_graph_error_returns_friendly_reply():
    r = client(FakeBot(fail=True)).post("/api/chat", json=body(), headers=HEADERS)
    assert r.status_code == 503 and r.json() == {"detail": UNAVAILABLE}
    assert "model down" not in r.text


def test_busy_does_not_use_up_rate_limit():
    bot = FakeBot()
    bot.release = threading.Event()
    settings = make_settings(web_token=TOKEN, chat_rate_limit=1, chat_rate_window_s=600)
    c = TestClient(create_app(settings, bot.ask))
    t = threading.Thread(
        target=lambda: c.post("/api/chat", json=body(), headers=HEADERS)
    )
    t.start()
    assert bot.entered.wait(5)
    assert (
        c.post("/api/chat", json=body(user="bob"), headers=HEADERS).status_code == 429
    )
    bot.release.set()
    t.join()
    assert (
        c.post("/api/chat", json=body(user="bob"), headers=HEADERS).status_code == 200
    )
```

Worth a look:
- The fake answer contains `<b>`. The test checks it comes back as those exact characters, not as bold.
- `clock=lambda: now[0]` replaces the real clock, so the test can jump 601 seconds ahead without waiting.
- In the "busy" tests the fake chatbot waits on an `Event` until the test releases it, and the test first waits on
  `bot.entered` until the first question is really being answered.

## Check it works
Run the four checks, then start everything the page needs:

```bash
docker compose --profile chat up -d --build
docker compose ps        # web, llm, embeddings, qdrant: running
curl -s http://127.0.0.1:8092/healthz
curl -sI http://127.0.0.1:8092/ | grep -i content-security-policy
grep SENTINEL_WEB_TOKEN .env
```

Open <http://localhost:8092>, enter a name and the token, and ask about your incidents. Then attack your own page:
- Send `<img src=x onerror=alert(1)>` as a question. It must appear as plain text, with no pop-up.
- Ask a question in a second tab while the first is still thinking: the second gets "Another question is being
  answered."
- Sign in with a wrong token: the first question gets "The access token was not accepted."

(Not run for this tutorial: *unverified*. The real page was seen on the testbed on 2026-12-15 doing the same: in
headless Chromium, `<img onerror>` shown as text; a second question while one was answered got 429; no token got 401.)

Commit and tag: `git add -A && git commit -m "feat: chat page" && git tag v0.2.0`.

## Lessons from the real build
- **It worked here but not there.** The page first used the UUID helper of `window.crypto`, which browsers offer only
  on `https` or `localhost`. Opened over plain `http` from elsewhere, *every* question got 422. Only a real browser
  test found it (commit `f161caa`). That is why the code uses `getRandomValues`, and a test checks that the helper's
  name is gone from `chat.js`.
- **Check "busy" before counting the question.** At first the rate limit was counted first, so people used up their
  allowance while being told to wait (commit `f161caa`). A test now guards it.
- **A test that fails only sometimes is still a failing test.** The "second question while busy" test could send the
  second question before the first had taken the lock. The first phase 4 commit was made with that test failing; the fix
  waits on `bot.entered` (commit `d98e84e`).
- **Plain `http` on a network is readable by others**, token included. The real page is open to its local network at
  the user's request, and the [risks are written down](../architecture/topology.md#encryption), with an SSH tunnel as
  the [encrypted alternative](../architecture/topology.md#reaching-it-from-a-remote-machine). Keep yours on
  `127.0.0.1`.
- **`textContent` shows markdown as it is.** The model sometimes writes `**bold**` despite the prompt, and the page then
  shows the stars. That is the safe failure: the alternative would be turning model output into HTML.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/web/app.py`, `static/chat.js`, `static/chat.css` | Same paths; the real files also stream the route of every question (`/api/chat/stream`), name the model (`/api/info`) and draw a ChatGPT-like page with a live "Process route" sidebar |
| `src/sentinel/web/static/chat.html` | Same path; the real page has the two sidebars and the model name |
| `tests/integration/test_web.py` | Same path; also tests the route, the stream and `/api/info` |
| `sentinel web`, service `web`, volume `sentinel-chat` | Same, in `cli.py` and `compose.yaml` |
| The route of each answer, step by step, live | [topology.md, client route](../architecture/topology.md#client-route-one-chat-question), [concepts/ai-chatbot.md](../concepts/ai-chatbot.md) |
| Who may use the page | Open question 8; [D22](../decisions/d22-chat-access.md) until then |

Next: [chapter 15, test, ship and operate](15-test-ship-operate.md).
