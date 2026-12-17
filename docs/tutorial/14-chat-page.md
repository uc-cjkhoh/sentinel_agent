---
components: [src/sentinel/web/]
---
# Chapter 14: The chat page

**You will:** put the chatbot on a web page, behind a lock.
**Before this:** [chapter 13](13-chatbot.md).

## The problem
Nobody wants to type `docker compose run`. A web page is easy for everyone, which is also the danger:
- Strangers on the network could read about your incidents.
- One answer keeps 4 processor cores busy for half a minute. Ten people at once, and the *alerts* suffer too.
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
- **The project recorded:** a small web page "to keep things simple" ([D17](../decisions/d17-email-warnings-web-chat.md)),
  and a shared token with one answer at a time ([D22](../decisions/d22-chat-access.md)). That second decision is marked
  *provisional*: who may use the page is still an open question.
- **In general:** it is fine to ship a simple lock, as long as you write down that it is one.

## Build it
### Step 1: settings
```bash
echo "SENTINEL_WEB_TOKEN=$(openssl rand -hex 16)" >> .env
echo 'SENTINEL_WEB_TOKEN=<random, at least 16 characters>' >> .env.example
```

```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # Chat page (chapter 14)
    web_token: SecretStr = Field(min_length=16)
```

The tests need a harmless value too:

```python
# add to: tests/conftest.py (at the end)
os.environ.setdefault("SENTINEL_WEB_TOKEN", "test-only-token-456")
```

### Step 2: the server
```python
# file: src/sentinel/web/app.py
import logging
import secrets
import threading
from collections.abc import Awaitable, Callable
from pathlib import Path
from typing import Annotated, Any

import httpx
from fastapi import Depends, FastAPI, Header, HTTPException, Request, Response
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field

from sentinel.chatbot.graph import ask
from sentinel.settings import get_settings

log = logging.getLogger(__name__)
STATIC = Path(__file__).parent / "static"
POLICY = (
    "default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self';"
    " base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
)

app = FastAPI(title="Mini Sentinel chat", docs_url=None, redoc_url=None)
app.mount("/static", StaticFiles(directory=STATIC), name="static")
one_at_a_time = threading.Lock()


class Question(BaseModel):
    conversation_id: str = Field(pattern=r"^[a-f0-9]{32}$")
    user: str = Field(pattern=r"^[A-Za-z0-9._-]{1,64}$")
    question: str = Field(min_length=1, max_length=2000)


def require_token(x_sentinel_token: Annotated[str, Header()] = "") -> None:
    expected = get_settings().web_token.get_secret_value()
    if not secrets.compare_digest(x_sentinel_token.encode(), expected.encode()):
        raise HTTPException(status_code=401, detail="Wrong token.")


@app.middleware("http")
async def add_policy(
    request: Request, call_next: Callable[[Request], Awaitable[Response]]
) -> Response:
    response = await call_next(request)
    response.headers["Content-Security-Policy"] = POLICY
    return response


@app.get("/")
def page() -> FileResponse:
    return FileResponse(STATIC / "chat.html")


@app.post("/api/chat", dependencies=[Depends(require_token)])
def post_question(body: Question) -> dict[str, Any]:
    if not one_at_a_time.acquire(blocking=False):
        raise HTTPException(status_code=429, detail="Busy. Please try again soon.")
    try:
        return ask(body.user, body.conversation_id, body.question)
    except httpx.HTTPError as error:
        log.exception("a model service did not answer")
        raise HTTPException(
            status_code=503, detail="The model is not available right now."
        ) from error
    finally:
        one_at_a_time.release()
```

The **Content-Security-Policy** header tells the browser: "run only scripts that come as files from this server." Even
if harmful code slipped into the page, the browser would refuse to run it.

### Step 3: the page
```html
<!-- file: src/sentinel/web/static/chat.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Sentinel chat</title>
    <link rel="stylesheet" href="/static/chat.css">
  </head>
  <body>
    <h1>Ask Sentinel</h1>
    <form id="sign-in">
      <label>Your name <input id="user" required pattern="[A-Za-z0-9._\-]{1,64}"></label>
      <label>Token <input id="token" type="password" required></label>
      <button>Start</button>
    </form>
    <main id="chat" hidden>
      <div id="log" aria-live="polite"></div>
      <form id="ask">
        <label>Question <input id="question" required maxlength="2000"></label>
        <button id="send">Send</button>
      </form>
    </main>
    <script src="/static/chat.js"></script>
  </body>
</html>
```

```javascript
// file: src/sentinel/web/static/chat.js
const get = (id) => document.getElementById(id);

// 16 random bytes as 32 letters and digits: the name of this conversation.
const conversationId = Array.from(crypto.getRandomValues(new Uint8Array(16)))
  .map((byte) => byte.toString(16).padStart(2, "0"))
  .join("");

function show(who, text) {
  const line = document.createElement("p");
  line.className = who;
  line.textContent = text; // never innerHTML: text stays text
  get("log").append(line);
  line.scrollIntoView();
  return line;
}

get("sign-in").addEventListener("submit", (event) => {
  event.preventDefault();
  sessionStorage.setItem("token", get("token").value);
  get("sign-in").hidden = true;
  get("chat").hidden = false;
  get("question").focus();
});

get("ask").addEventListener("submit", async (event) => {
  event.preventDefault();
  const question = get("question").value.trim();
  if (!question) return;
  get("question").value = "";
  get("send").disabled = true;
  show("me", question);
  const reply = show("sentinel", "Thinking ... this can take a minute.");
  try {
    const response = await fetch("/api/chat", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-Sentinel-Token": sessionStorage.getItem("token"),
      },
      body: JSON.stringify({
        conversation_id: conversationId,
        user: get("user").value,
        question: question,
      }),
    });
    const data = await response.json();
    if (response.ok) {
      const used = data.incident_ids.map((id) => "#" + id).join(", ");
      reply.textContent = data.answer + (used ? "\n\nIncidents used: " + used : "");
    } else {
      reply.textContent =
        typeof data.detail === "string" ? data.detail : "That was not accepted.";
    }
  } catch {
    reply.textContent = "The server could not be reached.";
  }
  get("send").disabled = false;
});
```

```css
/* file: src/sentinel/web/static/chat.css */
body { font-family: system-ui, sans-serif; max-width: 44rem; margin: 2rem auto; padding: 0 1rem; }
label { display: block; margin: 0.5rem 0; }
input { width: 100%; padding: 0.5rem; font: inherit; box-sizing: border-box; }
button { padding: 0.5rem 1rem; font: inherit; }
p { white-space: pre-wrap; padding: 0.75rem; border-radius: 0.5rem; }
.me { background: #e0ecff; color: #111; }
.sentinel { background: #f0f0f0; color: #111; }
[hidden] { display: none; }
```

### Step 4: command and container
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def web() -> None:
    """Run the chat page."""
    import uvicorn

    uvicorn.run("sentinel.web.app:app", host="0.0.0.0", port=8092)
```

```yaml
# add to: compose.yaml (under services)
  web:
    <<: *app
    command: web
    profiles: [ai]
    ports:
      - "127.0.0.1:8092:8092"
    volumes:
      - chat:/data
```

### Step 5: tests
```python
# file: tests/test_web.py
import pytest
from fastapi.testclient import TestClient

from sentinel.settings import get_settings
from sentinel.web import app as web

BODY = {"conversation_id": "a" * 32, "user": "ann", "question": "What happened?"}


@pytest.fixture
def client(monkeypatch):
    reply = {"answer": "All is well.", "incident_ids": []}
    monkeypatch.setattr(web, "ask", lambda *_: reply)
    return TestClient(web.app)


def token():
    return {"X-Sentinel-Token": get_settings().web_token.get_secret_value()}


def test_token_is_needed(client):
    assert client.post("/api/chat", json=BODY).status_code == 401
    assert client.post("/api/chat", json=BODY, headers=token()).status_code == 200


def test_second_question_at_once_is_refused(client):
    with web.one_at_a_time:
        answer = client.post("/api/chat", json=BODY, headers=token())
    assert answer.status_code == 429


def test_page_carries_the_policy(client):
    assert "script-src 'self'" in client.get("/").headers["Content-Security-Policy"]
```

## Check it works
Run the four checks, then:

```bash
docker compose --profile ai up -d --build
grep SENTINEL_WEB_TOKEN .env
```

Open <http://localhost:8092>, enter a name and the token, and ask about your incidents. Then attack your own page: send
`<img src=x onerror=alert(1)>` as a question. It must appear as plain text, with no pop-up.

Commit and tag: `git add -A && git commit -m "feat: chat page" && git tag v0.2.0`.

## Lessons from the real build
- **It worked here but not there.** The page used `crypto.randomUUID()`, which browsers offer only on `https` or
  `localhost`. Opened over plain `http` from elsewhere, *every* question failed. Only a real browser test found it. That
  is why you see `getRandomValues` above.
- **Check "busy" before counting the question.** Otherwise people use up their allowance without getting answers.
- **Plain `http` on a network is readable by others**, token included. The real page is open to its local network at the
  user's request, and the [risks are written down](../architecture/topology.md#encryption). Keep yours on `127.0.0.1`.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/web/app.py`, `static/chat.html`, `chat.js`, `chat.css` | Same paths |
| Limits | Also 10 questions per user in 10 minutes |
| What happens to one question, step by step | [topology.md, client route](../architecture/topology.md#client-route-one-chat-question) |

Next: [chapter 15, test, ship and operate](15-test-ship-operate.md).
