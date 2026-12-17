---
components: [src/sentinel/llm/, compose.yaml]
---
# Chapter 12: The language model, on your own machine

**You will:** run an AI that writes sentences, without any data leaving your computer.
**Before this:** [chapter 11](11-embeddings-and-qdrant.md).

## The problem
Chapter 11 finds the right incident, but the result is a list of facts. People ask, "What happened with the payment
server, and is it over?" and want an answer in sentences.

A **large language model (LLM)** does that. It has read a great deal of text and has learned to continue text
sensibly, one small piece (a **token**, roughly three quarters of a word) at a time. The famous ones run in the
cloud, but our incidents describe a company's weak spots: server names, failures, times. The project's rules say that this
must not go to an outside AI service.

## The options
**Where does it run?**

| Option | Good | Bad for us |
|---|---|---|
| A cloud service | Very capable, nothing to install | Incident data leaves the company. Ruled out |
| vLLM | Very fast for many users | Wants a graphics card |
| Ollama | Very easy to start | A layer on top; fewer settings in our hands |
| **llama.cpp** | Made for ordinary processors; standard interface | Slow compared with a graphics card |

**Which model?** Measured in the real project on 8 processor cores, 4 of them used
([D19](../decisions/d19-chat-model.md)):

| Model | Seconds per answer | Remarks |
|---|---|---|
| Qwen3-1.7B Q8_0 | about 11 (with 6 cores) | Least memory (2.71 GiB), vaguer answers |
| Qwen3-4B Q4_K_M | 5-31 | Short, simple answers |
| **Qwen3-8B Q4_K_M** (real project) | 25-63 | Reasons more completely, **not** more accurate |

## Why this one
- **The project recorded:** the proposal says llama.cpp without a graphics card, vLLM with one
  ([D6](../decisions/d6-llm-runtime.md)), and the host has none. The user then chose the 8B model, because the 4B
  answers were too simple.
- **In general:** both programs speak the same **OpenAI-compatible** interface, a de-facto standard for asking an LLM.
  Our code talks to the interface, not to llama.cpp, so changing the engine later is only a settings change.
- **For this tutorial** we use 1.7B, so it fits on a laptop.

## Build it
### Step 1: model and container
```bash
curl -L -o models/Qwen3-1.7B-Q8_0.gguf \
  https://huggingface.co/Qwen/Qwen3-1.7B-GGUF/resolve/main/Qwen3-1.7B-Q8_0.gguf
```

About 1.8 GB.

```yaml
# add to: compose.yaml (under services)
  llm:
    image: ghcr.io/ggml-org/llama.cpp:server
    profiles: [ai]
    command: >-
      --model /models/Qwen3-1.7B-Q8_0.gguf --ctx-size 4096 --threads 4
      --reasoning off --cache-ram 512 --sleep-idle-seconds 900
      --host 0.0.0.0 --port 8080
    cpus: 4
    volumes:
      - ./models:/models:ro
```

| Option | Meaning |
|---|---|
| `--ctx-size 4096` | The model's short-term memory in tokens: question, records and answer must fit |
| `--threads 4`, `cpus: 4` | Use at most 4 cores. Lower both if your computer has fewer |
| `--reasoning off` | No long "thinking out loud" first, which takes minutes on a processor |
| `--cache-ram 512` | At most 512 MB for remembering earlier prompts. The default allows 8 GB |
| `--sleep-idle-seconds 900` | Free the memory after 15 quiet minutes; the next question loads the model again |

### Step 2: a small client
```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # Chat model (chapter 12)
    llm_url: str = "http://llm:8080"
```

```python
# file: src/sentinel/llm/client.py
from typing import Any

import httpx

from sentinel.settings import get_settings

MAX_ANSWER_TOKENS = 384


def chat(messages: list[dict[str, Any]]) -> str:
    response = httpx.post(
        f"{get_settings().llm_url}/v1/chat/completions",
        json={
            "messages": messages,
            "max_tokens": MAX_ANSWER_TOKENS,
            "temperature": 0.3,
        },
        timeout=180,
    )
    response.raise_for_status()
    return response.json()["choices"][0]["message"]["content"].strip()
```

A conversation is a list of messages, each with a **role**: `system` (your instructions), `user` (the person) and
`assistant` (the model's earlier answers). `temperature` is how adventurous the choice of words is; low suits facts.

### Step 3: talk to it
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def ask_model(question: str) -> None:
    """Ask the bare model, without any memory."""
    from sentinel.llm.client import chat

    typer.echo(chat([{"role": "user", "content": question}]))
```

## Check it works
```bash
docker compose --profile ai up -d --build
docker compose logs -f llm      # wait until it says the server is listening, then Ctrl+C
docker compose run --rm migrate ask-model "Explain in two sentences what a full disk does to a server."
```

A reasonable answer after some seconds. Now ask about *your* incident:

```bash
docker compose run --rm migrate ask-model "What happened to the payment-server?"
```

It cannot know. It may say so, or it may **invent** a believable story. This is called **hallucination**, and it is
the reason for the next chapter. A wrong answer in confident words is worse than none.

Commit: `git add -A && git commit -m "feat: local language model"`.

## Lessons from the real build
- **Measure fairly.** The 8B model was first rejected at 1 token per second. But another job had been using the
  processor at the same time. A fair test gave 6.
- **Bigger was not more correct.** In the comparison, the 8B model got the count of flapping incidents wrong where the
  4B model had it right. The biggest limit was *what the model was given to read*.
- **Memory decides.** The two models together take about 12 of the host's 15 GB.
- **Turn "thinking" off in the server, not in the prompt.** Otherwise a user typing `/think` could keep the processor
  busy for minutes.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/llm/` | Same folder |
| Service `llm` | `compose.yaml`, profile `chat`, model set by `SENTINEL_LLM_MODEL` |
| `--cache-ram`, `--sleep-idle-seconds` | Not recorded for the real service |

Next: [chapter 13, the chatbot](13-chatbot.md).
