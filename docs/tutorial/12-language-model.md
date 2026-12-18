---
components: [src/sentinel/llm/, src/sentinel/settings.py, compose.yaml]
---
# Chapter 12: The language model, on your own machine

**You will:** run an AI that writes sentences, without any data leaving your computer.
**Before this:** [chapter 11](11-embeddings-and-qdrant.md).

> **Which code this follows.** The code in chapters 12-14 is read from the testbed's code repository at tag `v0.7.4`
> (commit `eeb2587`, 2026-12-18), all of it committed. In this chapter that is `llm/client.py` (the plain client:
> `Reply`, `request_body`, `chat_reply`), its unit test, the `llm` service in `compose.yaml` and the three `llm_*`
> settings.

## The problem
Chapter 11 finds the right incident, but the result is a list of facts. People ask, "What happened with the payment
server, and is it over?" and want an answer in sentences.

A **large language model (LLM)** does that. It has read a great deal of text and has learned to continue text
sensibly, one small piece (a **token**, roughly three quarters of a word) at a time. The famous ones run in the
cloud, but our incidents describe a company's weak spots: server names, failures, times. The project's rules say that
this must not go to an outside AI service.

## The options
**Where does it run?**

| Option | Good | Bad for us |
|---|---|---|
| A cloud service | Very capable, nothing to install | Incident data leaves the company. Ruled out |
| vLLM | Very fast for many users | Wants a graphics card |
| Ollama | Very easy to start | A layer on top; fewer settings in our hands |
| **llama.cpp** | Made for ordinary processors; standard interface | Slow compared with a graphics card |

**Which model?** Measured in the real project on the testbed, 4 processor cores for the model unless noted
([D19](../decisions/d19-chat-model.md)):

| Model | Seconds per answer | Remarks |
|---|---|---|
| Qwen3-1.7B Q8_0 | about 11 (with 6 cores) | Least memory (2.71 GiB), vaguer answers |
| Qwen3-4B Q4_K_M | 5-31 | Short, simple answers |
| Qwen3-8B Q4_K_M (compose default) | 25-63 in the 4B comparison, 4-85 in later runs | Reasons more completely, **not** more accurate than 4B; invented an answer in 7 of 14 answers over two runs |
| **Qwen3.5-9B Q4_K_M** (the real project's model) | 7-62 | Invented nothing in the same 14 answers; may leave out incident ids; reads "today" literally. Server memory 9.50 GiB (8B: 9.12) |
| Qwen3-14B Q4_K_M | 16-159 | Not adopted: 2-4 times slower, still invented records on one question |
| Gemma 4 12B QAT | 12-144 | Not suitable: one answer past the 180 s timeout, and host available memory fell to 1.2 GiB during its run |

`Q4_K_M` and `Q8_0` name how much the model's numbers were rounded to save memory (**quantization**): about 4 or 8
bits per number instead of 16. A `.gguf` file is the format llama.cpp reads.

## Why this one
- **The project recorded:** the proposal says llama.cpp without a graphics card, vLLM with one
  ([D6](../decisions/d6-llm-runtime.md)), and the host has none. The real project runs **Qwen3.5-9B Q4_K_M**, set at
  the user's request when the phase 6 data agent was turned on, and it was the only model with no invented answer in
  the measurements ([D19](../decisions/d19-chat-model.md)). The compose file still defaults to Qwen3-8B, so the 9B model
  comes from one line in `.env`. The earlier models (4B, then 8B) are in the lessons below.
- **In general:** both programs speak the same **OpenAI-compatible** interface, a de-facto standard for asking an LLM.
  Our code talks to the interface, not to llama.cpp, so changing the engine later is only a settings change.
- **For this tutorial** use the compose default (8B), or the 1.7B model on a laptop. The compose file below takes the
  file name from a setting, so nothing else changes. The 9B model needs about the same memory as the 8B one.

## Build it
### Step 1: the model file
Chapter 11 put the embedding model in `$HOME/sentinel_models` and set `SENTINEL_MODELS_DIR` to that folder in `.env`.
The chat model goes in the same folder. The compose default is the official `Qwen/Qwen3-8B-GGUF` file, about 5 GB:

```bash
curl -L -o "$HOME/sentinel_models/Qwen3-8B-Q4_K_M.gguf" \
  https://huggingface.co/Qwen/Qwen3-8B-GGUF/resolve/main/Qwen3-8B-Q4_K_M.gguf
```

On a laptop with little memory, take `Qwen3-1.7B-Q8_0.gguf` from `Qwen/Qwen3-1.7B-GGUF` instead (about 1.8 GB), and
tell compose:

```bash
echo "SENTINEL_LLM_MODEL=Qwen3-1.7B-Q8_0.gguf" >> .env
```

To run what the real project runs now, download the 9B file (5.68 GB, from unsloth; D19 names the publisher and the
file, and the repository name below is the address that answered) and name it in `.env`:

```bash
curl -L -o "$HOME/sentinel_models/Qwen3.5-9B-Q4_K_M.gguf" \
  https://huggingface.co/unsloth/Qwen3.5-9B-GGUF/resolve/main/Qwen3.5-9B-Q4_K_M.gguf
echo "SENTINEL_LLM_MODEL=Qwen3.5-9B-Q4_K_M.gguf" >> .env
```

All three addresses answered HTTP 200 on 2026-12-18 (checked with a `HEAD` request, nothing downloaded). To go back to
the default, remove the line from `.env` and recreate the `llm` service.

### Step 2: the container
This is the real service.

```yaml
# add to: compose.yaml (under services, after embeddings)
  # Chat model (D19): Qwen3-8B Q4_K_M by default, Qwen3.5-9B via SENTINEL_LLM_MODEL since 2026-12-18;
  # llama.cpp, thinking off, 4 vCPUs; context 8192 since 2026-12-18 (agent describe results, D26).
  llm:
    image: ghcr.io/ggml-org/llama.cpp:server
    profiles: [chat]
    restart: unless-stopped
    command:
      - "-m"
      - "/models/${SENTINEL_LLM_MODEL:-Qwen3-8B-Q4_K_M.gguf}"
      - "--host"
      - "0.0.0.0"
      - "--port"
      - "8080"
      - "--threads"
      - "4"
      - "--ctx-size"
      - "8192"
      - "--parallel"
      - "1"
      - "--jinja"
      - "--reasoning"
      - "off"
      - "--reasoning-budget"
      - "0"
    volumes:
      - ${SENTINEL_MODELS_DIR:-/unified/user/cj/ai_agent/sentinel_models}:/models:ro
    ports:
      - "0.0.0.0:8091:8080"
    cpus: 4
```

| Option | Meaning |
|---|---|
| `${SENTINEL_LLM_MODEL:-...}` | The file name from `.env`; without it, the 8B model |
| `--threads 4`, `cpus: 4` | Use at most 4 cores. Lower both if your computer has fewer |
| `--ctx-size 8192` | The model's short-term memory in tokens: instructions, records, question and answer must fit |
| `--parallel 1` | Work on one request at a time; others wait their turn |
| `--jinja` | Build the prompt with the chat template that comes inside the model file |
| `--reasoning off`, `--reasoning-budget 0` | No long "thinking out loud" before the answer, which takes minutes on a processor |
| `ports: "0.0.0.0:8091:8080"` | Reachable on port 8091 from the whole network |

**The context size.** The project recorded that the context went from 4096 to 8192 in phase 6, to make room for the
data agent's `describe` results ([D19](../decisions/d19-chat-model.md)). In general, a bigger context needs more
memory. The chat prompt in chapter 13 is sized to fit 4096 tokens, so chapters 12-14 also work with `4096` if your
computer is short of memory. Chapter 16 needs 8192.

**The profile.** `chat` is a new profile. The embedding service and Qdrant from chapter 11 are in profiles
`[checks, chat]`, so `--profile chat` starts them too. The chat page joins this profile in chapter 14.

**The port.** The real project publishes every port on all interfaces (`0.0.0.0`), because on 2026-12-16 the user
asked to reach the testbed from other machines on the network. Nothing protects this port: anyone who can reach it can
use the model. The risks and an encrypted alternative (an SSH tunnel) are written down in
[topology.md](../architecture/topology.md#reaching-it-from-a-remote-machine). On your own computer write
`"127.0.0.1:8091:8080"`, which only your computer can reach. That differs from the real file on purpose.

### Step 3: settings
```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    # Phase 4: chatbot and chat page
    llm_url: str = "http://llm:8080"
    llm_max_tokens: int = 384
    llm_timeout_s: float = 180
```

Inside compose the model is `http://llm:8080` (the service name and its inside port). An answer may be at most 384
tokens long, and the client waits at most 180 seconds for it. Regenerate the example file:

```bash
uv run sentinel settings --example > .env.example
```

### Step 4: the client
```python
# file: src/sentinel/llm/__init__.py
"""Client for the chat model (llama.cpp server, OpenAI-compatible)."""
```

```python
# file: src/sentinel/llm/client.py
"""Ask the chat model through /v1/chat/completions.

Thinking is turned off in the server (D19); the request also asks for it off, so a
server started without that flag still answers directly.
"""

from dataclasses import dataclass
from typing import Any

import httpx


class LlmError(Exception):
    """The chat model did not give an answer. The text never holds a prompt or a secret."""


@dataclass(frozen=True)
class Reply:
    text: str
    finish_reason: str  # "stop" when finished, "length" when cut off at max_tokens
    completion_tokens: int | None


def chat(
    client: httpx.Client,
    base_url: str,
    messages: list[dict[str, str]],
    max_tokens: int = 384,
    timeout_s: float = 180,
) -> str:
    return chat_reply(client, base_url, messages, max_tokens, timeout_s).text


def request_body(messages: list[dict[str, str]], max_tokens: int) -> dict[str, Any]:
    """The exact JSON body chat_reply sends (the chat page shows it, D25)."""
    return {
        "messages": messages,
        "max_tokens": max_tokens,
        "temperature": 0.3,
        "chat_template_kwargs": {"enable_thinking": False},
    }


def chat_reply(
    client: httpx.Client,
    base_url: str,
    messages: list[dict[str, str]],
    max_tokens: int = 384,
    timeout_s: float = 180,
) -> Reply:
    body = request_body(messages, max_tokens)
    try:
        response = client.post(
            f"{base_url.rstrip('/')}/v1/chat/completions", json=body, timeout=timeout_s
        )
        response.raise_for_status()
        data = response.json()
        choice = data["choices"][0]
        message = choice["message"]
        finish_reason = str(choice.get("finish_reason") or "unknown")
        tokens = (data.get("usage") or {}).get("completion_tokens")
    except httpx.TimeoutException:
        raise LlmError("the chat model took too long") from None
    except (httpx.HTTPError, ValueError, KeyError, IndexError, TypeError) as exc:
        raise LlmError(f"chat model failed: {type(exc).__name__}") from None
    content = (message.get("content") or "").strip()
    if not content:
        raise LlmError("the chat model returned no answer")
    return Reply(content, finish_reason, tokens if isinstance(tokens, int) else None)
```

This is the real file, trimmed. Taken out: `import json`, the class `EmptyReply`, the function `model_name` (it asks
`/v1/models` which file the server loaded; the chat page in chapter 14 shows that name), and everything from the
comment "Phase 6 (D26)" to the end: `ToolCall`, `Turn`, `turn_body`, `_tool_calls` and `chat_turn`. `chat_turn` is
the call that offers the model a tool; chapter 16 builds the data agent that uses it. What the rest does:
- A conversation is a list of messages, each with a **role**: `system` (your instructions), `user` (the person) and
  `assistant` (the model's earlier answers).
- `temperature` is how adventurous the choice of words is; low suits facts.
- `request_body` builds the JSON that is sent, in one place. The real chat page can show that exact body next to the
  prompt (D25, chapter 14), so it must be the same function that sends it.
- `chat_template_kwargs` asks Qwen3 not to think first. The server already has thinking off; asking twice means a
  server started without that flag still answers quickly.
- Like the embedding client in chapter 11, it takes the `httpx.Client` and the address as arguments instead of reading
  the settings itself. Tests can then pass a fake client.
- Every failure becomes one `LlmError`. `from None` and the short messages make sure the error never carries the server's
  reply text, which could contain the prompt.
- A model that spends all its tokens "thinking" returns an empty `content`. That is an error too, not an empty answer.
- `Reply.finish_reason` says whether the model finished (`stop`) or was cut off at `max_tokens` (`length`). Most code
  only wants the text and calls `chat`; the chatbot in chapter 13 calls `chat_reply`.

### Step 5: a test without a model
```python
# file: tests/unit/test_llm_client.py
"""LLM client: answer text, thinking off, timeouts and empty answers become LlmError."""

import json

import httpx
import pytest

from sentinel.llm.client import LlmError, chat, chat_reply


def client(handler):
    return httpx.Client(transport=httpx.MockTransport(handler))


def test_chat_returns_text():
    seen = {}

    def handler(request):
        seen.update(json.loads(request.content))
        return httpx.Response(
            200, json={"choices": [{"message": {"content": " Incident #18. "}}]}
        )

    text = chat(
        client(handler), "http://llm:8080/", [{"role": "user", "content": "q"}], 100
    )
    assert text == "Incident #18."
    assert seen["max_tokens"] == 100
    assert seen["chat_template_kwargs"] == {"enable_thinking": False}


def test_reply_says_why_the_model_stopped():
    def handler(request):
        return httpx.Response(
            200,
            json={
                "choices": [
                    {"message": {"content": "A long"}, "finish_reason": "length"}
                ],
                "usage": {"completion_tokens": 384},
            },
        )

    reply = chat_reply(
        client(handler), "http://llm:8080", [{"role": "user", "content": "q"}]
    )
    assert (reply.text, reply.finish_reason, reply.completion_tokens) == (
        "A long",
        "length",
        384,
    )


def test_timeout_raises():
    def handler(request):
        raise httpx.ReadTimeout("slow", request=request)

    with pytest.raises(LlmError, match="too long"):
        chat(client(handler), "http://llm:8080", [{"role": "user", "content": "q"}])


def test_empty_answer_with_reasoning_raises():
    def handler(request):
        message = {"content": "", "reasoning_content": "long thoughts"}
        return httpx.Response(200, json={"choices": [{"message": message}]})

    with pytest.raises(LlmError, match="no answer"):
        chat(client(handler), "http://llm:8080", [{"role": "user", "content": "q"}])


def test_server_error_hides_body():
    def handler(request):
        return httpx.Response(500, text="secret prompt text")

    with pytest.raises(LlmError) as info:
        chat(client(handler), "http://llm:8080", [{"role": "user", "content": "q"}])
    assert "secret" not in str(info.value)
```

`httpx.MockTransport` answers in place of the network, so the test needs no model. This is the real test file minus
its last two tests, which check `model_name` (and the matching import).

## Check it works
Run the four checks from chapter 2 (format, lint, types, tests). Then start the model:

```bash
docker compose --profile chat up -d llm
docker compose logs -f llm      # wait until it says the server is listening, then Ctrl+C
```

The real project has no command for asking the bare model, so ask it from Python on your computer. It reaches the
model on the published port 8091:

```bash
uv run python -c '
import httpx
from sentinel.llm.client import chat
print(chat(httpx.Client(), "http://127.0.0.1:8091",
           [{"role": "user", "content": "Explain in two sentences what a full disk does to a server."}]))
'
```

A reasonable answer after some seconds (with 8B on 4 cores, up to about a minute). Now ask about *your* incident: put
`What happened to the payment-server?` in place of the question.

It cannot know. It may say so, or it may **invent** a believable story. This is called **hallucination**, and it is
the reason for the next chapter. A wrong answer in confident words is worse than none. (These commands were not run
for this tutorial: *unverified*.)

Commit: `git add -A && git commit -m "feat: local language model"`.

## Lessons from the real build
- **Measure fairly.** The 8B model was first rejected at 1 token per second. But an embedding job had been using the
  processor at the same time. A fair test gave about 6 ([D19](../decisions/d19-chat-model.md)).
- **The 4B model was too simple for the user.** On 2026-12-16 the user switched the real project from 4B to 8B for that
  reason ([D19](../decisions/d19-chat-model.md)).
- **Bigger was not more correct.** In the 4B-8B comparison on six questions, the 8B model gave no flap counts and
  listed an incident that had never flapped, where the 4B model had the counts right. The biggest limit was *what the
  model was given to read*: at most five incidents of 800 characters each.
- **Memory decides.** Both models together (chat and embedding) take about 12 GiB of the host's 15.4 GiB, which is
  shared with other work.
- **Turn "thinking" off in the server, not in the prompt.** Otherwise a user typing `/think` could keep the processor
  busy for minutes. The client asks for it off as well, in case a server is started without the flag.
- **An error message must not repeat the reply.** A server error can echo the prompt, and the prompt holds incident
  text. The client's errors name only the kind of failure, and a test checks it.
- **Know why it stopped.** On 2026-12-16 the client gained `finish_reason`, so the chat page can show whether an
  answer finished or was cut off at 384 tokens (commit `e354f91`).
- **One run is not proof.** The 8B model's invented answer to "Why did the payroll service crash?" took 5 runs to
  establish, and the 9B model was compared with it over two runs, one question set each
  ([D19](../decisions/d19-chat-model.md)). Both models invent answers on some questions; size alone does not fix it.
- **A bigger model can crowd the host.** During the Gemma 4 12B QAT test the host's available memory fell to 1.2 GiB
  (D19 does not fully explain why), and one answer passed the 180 s timeout. It was not adopted.
- **Room for a bigger prompt.** In phase 6 the context grew from 4096 to 8192 tokens for the agent's `describe` results
  (CHANGELOG, 2026-12-18).
- **A model change is one line.** The user switched the real project to Qwen3.5-9B on 2026-12-18 by setting
  `SENTINEL_LLM_MODEL` in `.env` and recreating `llm` (D19); the compose default did not change.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/llm/client.py` | Same path; the real file also has `model_name` and the tool-calling `chat_turn` with `Turn`, `ToolCall` and `EmptyReply` (chapter 16) |
| `tests/unit/test_llm_client.py` | Same path; the real file also tests `model_name` (7 tests, this chapter shows 5) |
| Settings `llm_url`, `llm_max_tokens`, `llm_timeout_s` | Same, in `src/sentinel/settings.py` |
| Service `llm` | `compose.yaml`, profile `chat`, model set by `SENTINEL_LLM_MODEL` (default Qwen3-8B; the real `.env` sets Qwen3.5-9B) |
| The model folder | `/unified/user/cj/ai_agent/sentinel_models/` on the testbed, outside the repository |

Next: [chapter 13, the chatbot](13-chatbot.md).
