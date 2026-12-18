---
components: [src/sentinel/embeddings/, src/sentinel/vectorstore/, src/sentinel/sources/zabbix_api.py, src/sentinel/handlers/index_incident.py, src/sentinel/handlers/incident_flow.py, src/sentinel/worker/registry.py]
---
# Chapter 11: Embeddings and Qdrant, a memory you can ask

**You will:** search past incidents by what they *mean*, not by their exact words.
**Before this:** [chapter 10](10-clickhouse-checks.md) (its handler is in the registry; chapter 9 is optional).

## The problem
Someone asks, "Did the checkout have trouble last week?" The incident says "payment-server: Disk almost full". The
two share no word, so an ordinary text search finds nothing. Yet a person sees the connection at once.

## The idea: text as a place on a map
An **embedding model** reads a text and returns a long list of numbers, its **vector**. Think of it as
coordinates on a map of meaning: "dog" and "puppy" land close together, "dog" and "invoice" far apart. To search:
1. turn every incident into coordinates and store them,
2. turn the question into coordinates,
3. take the nearest neighbours.

How near two texts are is the **score**: 1 means the same direction, 0 means unrelated. Measuring by direction is
called **cosine** distance.

A normal database looks up exact values. A **vector database** is built to find the nearest points quickly.

## The options
**Which store?** These are the project's own notes ([D4](../decisions/d4-qdrant.md)):

| Option | Why not chosen |
|---|---|
| MariaDB's own vector type | The strongest alternative: one container fewer. Not tried yet; filtering and scores would need work |
| pgvector | Would add PostgreSQL next to MariaDB, so nothing saved |
| Chroma, FAISS | Live inside one program; `worker-slow` writes and the chat page reads, so two programs share the store |
| Milvus, Weaviate | Do the same job, but are heavier |
| **Qdrant** | Chosen: one small container, shared over HTTP, gives a score with every hit |

**Which model?** The real project measured three on its own hardware, with one incident text of about 300 tokens
([D18](../decisions/d18-embedding-model-size.md)):

| Model | Vector size | Memory | Time per incident | Right incident first? |
|---|---|---|---|---|
| Qwen3-Embedding-0.6B Q8_0 | 1024 | 1.15 GiB | 1.7 s | yes |
| **Qwen3-Embedding-4B Q4_K_M** (real project) | 2560 | 4.65 GiB | 7.1 s | yes |
| Qwen3-Embedding-4B Q8_0 | 2560 | 4.70 GiB | 11.6 s | yes |

"0.6B" means 0.6 billion numbers inside the model. "Q4" and "Q8" say how strongly those are rounded to save memory
(**quantisation**). A **token** is a word or a piece of a word, the unit a model reads.

## Why this one
- **The project recorded:** Qdrant and the 4B model come from the proposal ([D3](../decisions/d3-embedding-model.md),
  [D4](../decisions/d4-qdrant.md)). The reasons for Qdrant were written down later, from how it is used. Q4_K_M was
  measured: as good as Q8_0 here, 40% faster, same memory ([D18](../decisions/d18-embedding-model-size.md)).
- **For this tutorial** we keep the real default, 4B Q4_K_M. If your computer has less than about 8 GB of memory,
  take the 0.6B model instead: one line in `.env` switches it (Step 1).

The models run in **llama.cpp**, a program that runs AI models on an ordinary processor, without a graphics card.
A **GGUF** file is the model in the format llama.cpp reads.

## Build it
### Step 1: get the model and start the services
```bash
uv add qdrant-client
mkdir -p "$HOME/sentinel_models"
curl -L -o "$HOME/sentinel_models/Qwen3-Embedding-4B-Q4_K_M.gguf" \
  https://huggingface.co/Qwen/Qwen3-Embedding-4B-GGUF/resolve/main/Qwen3-Embedding-4B-Q4_K_M.gguf
echo "SENTINEL_MODELS_DIR=$HOME/sentinel_models" >> .env
```

About 2.5 GB. The model files live **outside the project folder**, as in the real project
(`/unified/user/cj/ai_agent/sentinel_models/` on the testbed): large files do not belong in Git, and the image
build never copies them. `httpx` is already there from chapter 5.

For a smaller machine, also download `Qwen3-Embedding-0.6B-Q8_0.gguf` (about 640 MB) from
`https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/main/Qwen3-Embedding-0.6B-Q8_0.gguf` into the same
folder, and add `SENTINEL_EMBEDDINGS_MODEL=Qwen3-Embedding-0.6B-Q8_0.gguf` to `.env`. Both download
addresses answered on 2026-12-17 (checked with a `HEAD` request, not downloaded).

```yaml
# add to: compose.yaml (under services, after worker-checks)
  worker-slow:
    <<: *app
    profiles: [checks]
    command: ["worker", "--lanes", "slow"]
    restart: unless-stopped
    stop_grace_period: 60s

  # Embedding model behind an OpenAI-compatible /v1/embeddings (llama.cpp, CPU only).
  # Qwen3-Embedding uses last-token pooling. 3 of the 8 vCPUs: the llm takes 4 (D19).
  embeddings:
    image: ghcr.io/ggml-org/llama.cpp:server
    profiles: [checks, chat]
    restart: unless-stopped
    command:
      - "-m"
      - "/models/${SENTINEL_EMBEDDINGS_MODEL:-Qwen3-Embedding-4B-Q4_K_M.gguf}"
      - "--embedding"
      - "--pooling"
      - "last"
      - "--host"
      - "0.0.0.0"
      - "--port"
      - "8080"
      - "--threads"
      - "3"
      - "--ctx-size"
      - "4096"
      - "--batch-size"
      - "4096"
      - "--ubatch-size"
      - "4096"
    volumes:
      - ${SENTINEL_MODELS_DIR:-/unified/user/cj/ai_agent/sentinel_models}:/models:ro
    ports:
      - "127.0.0.1:8090:8080"
    cpus: 3

  qdrant:
    image: qdrant/qdrant:latest
    profiles: [checks, chat]
    restart: unless-stopped
    volumes:
      - sentinel-qdrant:/qdrant/storage
    ports:
      - "127.0.0.1:6333:6333"
```

And `sentinel-qdrant:` under `volumes:` at the bottom of the file. What the parts mean:
- **`worker-slow`** works the `slow` lane. Embedding takes seconds per incident, so it gets its own worker and never
  delays an email. Run exactly one: with two, two index jobs for the same incident could finish in the wrong order.
- **`${SENTINEL_EMBEDDINGS_MODEL:-...}`** is compose's "this variable from `.env`, or else this default". The same
  goes for `SENTINEL_MODELS_DIR`; its default is the testbed's folder, so on your computer `.env` must set it.
- **`--embedding`** turns on llama.cpp's `/v1/embeddings` address. It answers in the same format as OpenAI's, which
  is what **OpenAI-compatible** means.
- **`--pooling last`**: the model reads the text token by token, and the vector is taken from the last token, which
  has "seen" the whole text. Qwen3-Embedding is made to be used this way. Other models average all tokens instead.
- **`--ctx-size` and `--batch-size` 4096**: a text to embed must fit in one batch, so the batch is as large as the
  context. That buffer is about 2 GiB of the 4.65 GiB above.
- **`--threads 3` and `cpus: 3`**: the testbed has 8 processor cores; the language model in chapter 12 takes 4.
- **`profiles: [checks, chat]`**: the chatbot needs these two as well. The `chat` profile arrives in chapter 12.
- **Ports.** Neither service has a login, so both are published on `127.0.0.1` only. The real file says `0.0.0.0`
  (see [chapter 3](03-docker-and-database.md)). Inside compose the containers reach each other as
  `http://embeddings:8080` and `http://qdrant:6333` either way.

The settings, with the addresses as seen from inside compose:

```python
# add to: src/sentinel/settings.py (inside the class, after the last field)
    zabbix_api_url: str | None = None
    zabbix_api_token: SecretStr | None = None
    embeddings_url: str = "http://embeddings:8080"
    qdrant_url: str = "http://qdrant:6333"
    qdrant_collection: str = "incident_context"
    embeddings_timeout_s: float = 120
```

The two Zabbix settings are for Step 4, and both are optional. Regenerate the template:
`uv run sentinel settings --example > .env.example`. In the real file, the phase 5 settings sit right before the Zabbix
ones: the ClickHouse cluster, batch (`batch_*`) and anomaly (`em_*`) settings, `chat_url` (the chat page address
shown in the daily email) and `insights_collection: str = "data_insights"` (see the table in Step 3). The
[table at the end of chapter 10](10-clickhouse-checks.md#where-this-is-in-the-real-project) lists what changed for
ClickHouse. The values of the lines above are the same in the real file.

### Step 2: text in, numbers out
```python
# file: src/sentinel/embeddings/__init__.py
"""Client for the embedding service (OpenAI-compatible /v1/embeddings)."""
```

```python
# file: src/sentinel/embeddings/client.py
"""Turns text into vectors through the embedding service (llama.cpp server).

Qwen3-Embedding wants an instruction in front of a search query and none in front of
the stored documents; `as_query` adds it.
"""

import httpx

QUERY_INSTRUCTION = (
    "Instruct: Given a question about an incident, retrieve the incident record that "
    "answers it\nQuery: "
)


class EmbeddingError(Exception):
    """The embedding service did not answer; the job is retried."""


def as_query(text: str) -> str:
    return QUERY_INSTRUCTION + text


def embed(
    client: httpx.Client, base_url: str, texts: list[str], timeout_s: float = 120
) -> list[list[float]]:
    """Embedding on the CPU is slow (seconds per text), so it has its own timeout."""
    try:
        response = client.post(
            f"{base_url.rstrip('/')}/v1/embeddings",
            json={"input": texts, "model": "embeddings"},
            timeout=timeout_s,
        )
        response.raise_for_status()
        data = response.json()["data"]
    except (httpx.HTTPError, ValueError, KeyError) as exc:
        raise EmbeddingError(
            f"embedding service failed: {type(exc).__name__}: {exc}"
        ) from None
    vectors = [
        item["embedding"] for item in sorted(data, key=lambda item: item["index"])
    ]
    if len(vectors) != len(texts):
        raise EmbeddingError(f"asked for {len(texts)} vectors, got {len(vectors)}")
    return vectors
```

- **`embed` takes a list of texts** and returns one vector per text, in the same order (the answer carries an
  `index` for each, and the code sorts by it).
- **The `httpx.Client` is passed in**, the same one the worker gives every handler (`ctx.http`, chapter 6). Tests
  pass a client with a fake transport, and no model is needed.
- **The timeout is its own setting** (120 s), because a CPU needs seconds per text while other calls should give up
  after 10.
- **`as_query`**: Qwen3-Embedding finds more when a *question* carries an instruction saying what it is for. The
  stored incident texts get none.

### Step 3: store and search
```python
# file: src/sentinel/vectorstore/__init__.py
"""Qdrant: incident context (phase 3) and chat memory (phase 4)."""
```

```python
# file: src/sentinel/vectorstore/qdrant.py
"""Set up Qdrant collections, save points and search them.

A collection's vector size is fixed by the embedding model. A different size means
the model changed, and every point must be embedded again; that is refused here
instead of mixing vectors from two models.
"""

from typing import Any

from qdrant_client import QdrantClient
from qdrant_client.models import Distance, PointStruct, ScoredPoint, VectorParams

from sentinel.settings import Settings


class VectorStoreError(Exception):
    pass


def make_client(settings: Settings) -> QdrantClient:
    return QdrantClient(url=settings.qdrant_url, timeout=int(settings.http_timeout_s))


def ensure_collection(qc: QdrantClient, name: str, dim: int) -> None:
    if qc.collection_exists(name):
        vectors = qc.get_collection(name).config.params.vectors
        size = getattr(vectors, "size", None)
        if size != dim:
            raise VectorStoreError(
                f"collection {name} holds {size}-dimension vectors, the model gives {dim}: "
                "re-embed everything into a new collection before switching models"
            )
        return
    qc.create_collection(
        name, vectors_config=VectorParams(size=dim, distance=Distance.COSINE)
    )


def upsert_point(
    qc: QdrantClient,
    name: str,
    point_id: int | str,
    vector: list[float],
    payload: dict[str, Any],
) -> None:
    qc.upsert(
        name,
        points=[PointStruct(id=point_id, vector=vector, payload=payload)],
        wait=True,
    )


def upsert_incident(
    qc: QdrantClient,
    name: str,
    incident_id: int,
    vector: list[float],
    payload: dict[str, Any],
) -> None:
    """Point id = incident id, so indexing again overwrites."""
    upsert_point(qc, name, incident_id, vector, payload)


def search(
    qc: QdrantClient,
    name: str,
    vector: list[float],
    limit: int = 5,
    query_filter: Any = None,
) -> list[ScoredPoint]:
    if not qc.collection_exists(name):
        return []
    return qc.query_points(
        name, query=vector, limit=limit, with_payload=True, query_filter=query_filter
    ).points
```

Words and ideas:
- A **collection** is Qdrant's table. A **point** is one row: an id, a vector, and a **payload** (any extra data
  you want back with a hit).
- **`ensure_collection`** creates the collection on first use, with the vector size the model gives (2560 for the 4B
  model, 1024 for 0.6B). If the sizes differ later, the model was changed, and the old points are coordinates on a
  different map. Mixing them would give nonsense, so it refuses.
- **Upsert** means "update, or insert if new". The point's id *is* the incident's id, so saving the same incident
  twice replaces it. Running the job twice is safe, again. `wait=True` returns only once Qdrant has stored it.
- **`search`** returns the nearest points, each with its `score`. It keeps no score cutoff: chapter 13 decides which
  scores are good enough. `query_filter` is unused for incidents; chapter 13 uses it to keep each user's notes apart.

**Three collections in the real project.** This chapter builds the first one.

| Collection (setting) | Holds | Written by |
|---|---|---|
| `incident_context` (`SENTINEL_QDRANT_COLLECTION`) | One point per incident, point id = incident id. This is what `index-missing` and `index_incident` look after | `index_incident` jobs (this chapter) |
| `chat_memory` (`SENTINEL_MEMORY_COLLECTION`) | A user's saved notes, kept apart per user | The chatbot (chapter 13) |
| `data_insights` (`SENTINEL_INSIGHTS_COLLECTION`) | Only the **six table cards**: short texts saying what the `data_em` table and its lookup tables hold. Nothing about incidents | `index_em_day` jobs (phase 5) |

Phase 5 first also stored a summary of each `data_em` batch day and every anomaly in `data_insights`. Since
2026-12-18 ([D26](../decisions/d26-llm-data-agent.md)) it does not: the project recorded that such copies are hard
to keep current, so Qdrant keeps what rarely changes (the cards) and the chat model reads live data instead
([chapter 16](16-data-agent.md)). `index_em_day` now writes the cards only, and the command
`sentinel prune-insights --kinds day,anomaly [--dry-run]` deleted the old day and anomaly points (it counts them
first with `--dry-run`; the cards stay).

### Step 4: describe an incident in words, and save it
Numbers alone tell a model little. The incident is first written out as a few plain sentences, and that text is
what gets embedded. For a Zabbix incident, the real project also adds the values Zabbix measured around it, read
through the **Zabbix API** (Zabbix's own interface for programs).

```python
# file: src/sentinel/sources/zabbix_api.py
"""Read-only Zabbix API client: recent values of a trigger's items, for incident context.

Uses an API token of a Zabbix user that can only read (SENTINEL_ZABBIX_API_TOKEN).
Only the read methods trigger.get and history.get are called.
"""

from datetime import UTC, datetime
from typing import Any

import httpx

from sentinel.settings import Settings

MAX_VALUES = 60


class ZabbixApiError(Exception):
    pass


def _call(
    client: httpx.Client, settings: Settings, method: str, params: dict[str, Any]
) -> Any:
    assert settings.zabbix_api_url is not None and settings.zabbix_api_token is not None
    try:
        response = client.post(
            settings.zabbix_api_url,
            json={"jsonrpc": "2.0", "method": method, "params": params, "id": 1},
            headers={
                "Content-Type": "application/json-rpc",
                "Authorization": f"Bearer {settings.zabbix_api_token.get_secret_value()}",
            },
        )
        response.raise_for_status()
        reply = response.json()
    except (httpx.HTTPError, ValueError) as exc:
        raise ZabbixApiError(f"{method}: {type(exc).__name__}") from None
    if "error" in reply:
        raise ZabbixApiError(f"{method}: {reply['error'].get('message')}")
    return reply["result"]


def configured(settings: Settings) -> bool:
    return bool(settings.zabbix_api_url and settings.zabbix_api_token)


def recent_history(
    client: httpx.Client,
    settings: Settings,
    trigger_id: str,
    since: datetime,
    until: datetime,
) -> list[tuple[datetime, str]]:
    """Values of the trigger's first item between since and until: newest first, at most
    MAX_VALUES."""
    triggers = _call(
        client,
        settings,
        "trigger.get",
        {
            "triggerids": [trigger_id],
            "output": ["triggerid"],
            "selectItems": ["itemid", "value_type"],
        },
    )
    if not triggers or not triggers[0].get("items"):
        return []
    item = triggers[0]["items"][0]
    rows = _call(
        client,
        settings,
        "history.get",
        {
            "itemids": [item["itemid"]],
            "history": int(item["value_type"]),
            "time_from": int(since.timestamp()),
            "time_till": int(until.timestamp()),
            "sortfield": "clock",
            "sortorder": "DESC",
            "limit": MAX_VALUES,
            "output": ["clock", "value"],
        },
    )
    return [
        (datetime.fromtimestamp(int(r["clock"]), UTC), str(r["value"])) for r in rows
    ]
```

The Zabbix API speaks **JSON-RPC**: every call is a POST with a method name and its parameters. Two calls: which
item (measurement) the trigger watches, then that item's values in a time window. `value_type` says whether the
values are numbers or text, and `history.get` needs it.

This part is optional. With `SENTINEL_ZABBIX_API_URL` unset, indexing simply leaves the values out. To use it after
chapter 9, Sentinel needs a Zabbix user that can only read. The real `zabbix/setup_test_zabbix.py` creates one
(its function `ensure_api_reader`): a role allowed only `trigger.get`, `history.get` and `hostgroup.get`, with no
web pages and no actions, a user `sentinel-api-ro` with read access to the test host group, and an API token. It
writes `SENTINEL_ZABBIX_API_URL=http://zabbix-web:8080/api_jsonrpc.php` and the token into `.env` without printing
it. If your chapter 9 setup did not include that, make the same role, user and token by hand in the Zabbix web page
(*Users*, then *User roles*, *Users* and *API tokens*), and put the two lines in `.env` yourself. *Unverified:* the
menu names are from Zabbix 7.0's documentation.

The handler also uses two functions chapter 6 already put in `src/sentinel/incidents/repository.py`:
`mark_indexed` writes the time into the incident's `indexed_at` column (there since chapter 3), and
`clear_indexed` empties it again. `indexed_at` says when the incident was last saved in Qdrant, or `NULL`.

Now the handler. It is the real file with one small cut in `build_text`, named after the code:

```python
# file: src/sentinel/handlers/index_incident.py
"""index_incident jobs: build the incident text, embed it, save it in Qdrant.

The payload saved with the point holds incident fields only: never a token, password
or setting. Re-indexing overwrites (point id = incident id), so running a job twice,
or queueing one per change, is safe.
"""

import logging
from datetime import UTC, datetime, timedelta
from typing import Any

from sentinel.embeddings.client import embed
from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.incidents.repository import Incident
from sentinel.notify.messages import utc_text
from sentinel.sources import zabbix_api
from sentinel.vectorstore import qdrant as vs

log = logging.getLogger(__name__)
# Embedding time grows with length (about 2 s for 500 characters, 67 s for 8000 on the
# testbed), so the text is kept short: long free text and history values are cut first.
MAX_TEXT_CHARS = 2000
MAX_FIELD_CHARS = 400
MAX_VALUE_CHARS = 24
MAX_HISTORY_VALUES = 20


def _cut(value: object, limit: int) -> str:
    text = " ".join(str(value).split())
    return text if len(text) <= limit else text[: limit - 1] + "…"


# Zabbix values around the incident: from 30 minutes before it to 5 minutes after it ended.
HISTORY_BEFORE = timedelta(minutes=30)
HISTORY_AFTER = timedelta(minutes=5)
DETAIL_FIELDS = (
    "item_value",
    "recovery_item_value",
    "value",
    "recovery_value",
    "comparison",
    "threshold",
    "rule_id",
    "trigger_id",
    "event_url",
    "detail",
    "recovery_detail",
    "recovery_only",
)


def duration_text(span: timedelta) -> str:
    seconds = max(0, int(span.total_seconds()))
    if seconds < 60:
        return f"{seconds} seconds"
    minutes = round(seconds / 60)
    if minutes < 120:
        return f"{minutes} minute{'s' if minutes != 1 else ''}"
    return f"{minutes // 60} hours {minutes % 60} minutes"


def build_text(inc: Incident, history: list[tuple[datetime, str]]) -> str:
    d = inc.detail
    parts = [
        f"Incident #{inc.id} from {inc.source}, severity {inc.severity_level.label}.",
        f"Subject: {_cut(inc.subject, MAX_FIELD_CHARS)}. Problem: {_cut(inc.title, MAX_FIELD_CHARS)}.",
        f"Started {utc_text(inc.opened_at)}.",
    ]
    if inc.status == "resolved" and inc.resolved_at is not None:
        parts.append(f"Resolved {utc_text(inc.resolved_at)}.")
        parts.append(
            f"The incident lasted {duration_text(inc.resolved_at - inc.opened_at)}."
        )
    else:
        parts.append("Still open.")
    if d.get("recovery_only"):
        parts.append("Only the recovery was received; the problem itself was not seen.")
    if inc.flap_count:
        parts.append(
            f"It fired again {inc.flap_count} time(s) shortly after clearing (flapping)."
        )
    if d.get("item_value") not in (None, ""):
        parts.append(
            f"Item value at the problem: {_cut(d['item_value'], MAX_FIELD_CHARS)}."
        )
    if d.get("value") is not None:
        parts.append(
            f"Value {d['value']} (alert when {d.get('comparison')} {d.get('threshold')})."
        )
    if d.get("recovery_value") is not None:
        parts.append(f"Value at recovery {d['recovery_value']}.")
    if d.get("detail"):
        parts.append(f"Detail: {_cut(d['detail'], MAX_FIELD_CHARS)}.")
    if history:
        values = ", ".join(
            f"{t.strftime('%H:%M')} UTC {_cut(v, MAX_VALUE_CHARS)}"
            for t, v in history[:MAX_HISTORY_VALUES]
        )
        parts.append(f"Values around the incident (newest first): {values}.")
    return " ".join(parts)[:MAX_TEXT_CHARS]


def build_payload(inc: Incident, text: str) -> dict[str, Any]:
    return {
        "incident_id": inc.id,
        "source": inc.source,
        "subject": inc.subject,
        "title": inc.title,
        "severity": inc.severity,
        "status": inc.status,
        "opened_at": inc.opened_at.isoformat(),
        "resolved_at": None if inc.resolved_at is None else inc.resolved_at.isoformat(),
        "flap_count": inc.flap_count,
        "detail": {k: inc.detail[k] for k in DETAIL_FIELDS if k in inc.detail},
        "text": text,
    }


def handle_index_incident(ctx: HandlerContext, payload: dict[str, Any]) -> None:
    settings = ctx.settings
    incident_id = int(payload["incident_id"])
    inc = incidents.get(ctx.conn, incident_id)
    if inc is None:
        raise LookupError(f"incident {incident_id} not found")
    history: list[tuple[datetime, str]] = []
    trigger_id = inc.detail.get("trigger_id")
    if inc.source == "zabbix" and trigger_id and zabbix_api.configured(settings):
        try:
            history = zabbix_api.recent_history(
                ctx.http,
                settings,
                str(trigger_id),
                since=inc.opened_at - HISTORY_BEFORE,
                until=(inc.resolved_at or datetime.now(UTC)) + HISTORY_AFTER,
            )
        except (
            zabbix_api.ZabbixApiError,
            KeyError,
            TypeError,
            ValueError,
            AttributeError,
        ) as exc:
            log.warning(
                "Zabbix API unavailable; indexing without history",
                extra={"incident_id": inc.id, "error": str(exc)},
            )
    text = build_text(inc, history)
    (vector,) = embed(
        ctx.http, settings.embeddings_url, [text], settings.embeddings_timeout_s
    )
    qc = vs.make_client(settings)
    vs.ensure_collection(qc, settings.qdrant_collection, len(vector))
    vs.upsert_incident(
        qc, settings.qdrant_collection, inc.id, vector, build_payload(inc, text)
    )
    incidents.mark_indexed(ctx.conn, inc.id, datetime.now(UTC))
    log.info("incident indexed", extra={"incident_id": inc.id, "history": len(history)})
```

What it does, step by step:
- **Builds the text.** For a ClickHouse incident it reads like: "Incident #18 from clickhouse, severity High.
  Subject: api. Problem: Average TPS of service api over the last 10 minutes is below 20. Started 2026-12-15
  09:28:01 UTC. Resolved ... The incident lasted 1 minute. Value 4.83 (alert when lt 20.0). Value at recovery
  100.15." (Built from incident #18 as the project recorded it; the exact wording is from the code.) `utc_text` is the time format the emails use (chapter 7), and `severity_level.label` turns `high` into
  `High` (chapters 5 and 6).
- **Keeps it short.** Every free-text field is cut to 400 characters, each Zabbix value to 24, at most 20 values,
  and the whole text to 2,000. `_cut` also folds line breaks and runs of spaces into one space.
- **Adds Zabbix values** only for Zabbix incidents, only when the API is configured, and from 30 minutes before the
  incident to 5 minutes after it ended. If the API is down or answers nonsense, the incident is indexed without
  values: a warning in the log, not a failed job.
- **Embeds, stores, marks.** `(vector,) = embed(...)` asks for one vector and unpacks it. The payload holds incident
  fields only, from a fixed list (`DETAIL_FIELDS`), so no token or setting can end up in Qdrant. The embedding
  service down raises `EmbeddingError`, and the queue retries the job.
- **A missing incident raises `LookupError`**, so the job fails and is retried instead of silently disappearing.

**The cut:** the real `build_text` also writes "Item value at recovery: ..." when a Zabbix recovery carried an
item value. It follows the same pattern as the "Item value at the problem" line above it. The `recovery_only` line
is for an incident recorded from a recovery alone: `apply_recovery` (Step 5) sets that flag.

### Step 5: queue it whenever an incident changes
This is the final `incident_flow.py`, the same as the real file today. New since chapter 8: the constant `SLOW`, the
function `queue_index`, and one call to it wherever an incident is opened, reopened or resolved.

```python
# file: src/sentinel/handlers/incident_flow.py
"""Shared problem/recovery rules for every event source (Zabbix and generic events).

- A problem whose incident is already open does nothing.
- A problem whose trigger resolved within the storm window reopens that incident
  (flap_count + 1) and sends nothing.
- Otherwise a new incident opens; at or above min_severity a notification is queued.
- A recovery resolves the incident and queues a "resolved" email only when a
  "problem" email was queued for it. A recovery for an incident Sentinel never
  recorded does nothing (the job still finishes).

`event_ref` is the source's own id for the problem event. One incident can cover
several (each flap brings a new Zabbix event id), so they are kept in
detail["event_ids"] and a recovery for any of them finds the incident.
"""

import logging
from datetime import datetime
from typing import Any

from sqlalchemy import select
from sqlalchemy.engine import Connection

from sentinel.db.tables import jobs
from sentinel.handlers import HandlerContext
from sentinel.incidents import repository as incidents
from sentinel.incidents.repository import Incident
from sentinel.incidents.storm_guard import should_reopen
from sentinel.queue.repository import enqueue
from sentinel.receiver.schemas import Severity

log = logging.getLogger(__name__)
ALERTS = "alerts"
SLOW = "slow"


def notify_key(incident_id: int, kind: str) -> str:
    return f"notify:{incident_id}:{kind}"


def _queue_notification(conn: Connection, incident_id: int, kind: str) -> None:
    enqueue(
        conn,
        "notify_email",
        ALERTS,
        {"incident_id": incident_id, "kind": kind},
        dedup_key=notify_key(incident_id, kind),
    )


def _problem_was_queued(conn: Connection, incident_id: int) -> bool:
    found = conn.execute(
        select(jobs.c.id).where(jobs.c.dedup_key == notify_key(incident_id, "problem"))
    ).first()
    return found is not None


def queue_index(conn: Connection, incident_id: int) -> None:
    """Save the incident's new state in Qdrant (lane slow, so it never delays an email).

    indexed_at is cleared until the job runs, so `sentinel index-missing` finds the
    incident again if the job dies."""
    incidents.clear_indexed(conn, incident_id)
    enqueue(conn, "index_incident", SLOW, {"incident_id": incident_id})


def find_for_event(
    conn: Connection, source_key: str, trigger_key: str, event_ref: str
) -> Incident | None:
    found = incidents.get_by_source_key(conn, source_key)
    if found is not None:
        return found
    latest = incidents.latest_by_trigger_key(conn, trigger_key)
    if latest is not None and event_ref in latest.detail.get("event_ids", []):
        return latest
    return None


def apply_problem(
    ctx: HandlerContext,
    *,
    source: str,
    source_key: str,
    trigger_key: str,
    event_ref: str,
    severity: Severity,
    subject: str,
    title: str,
    at: datetime,
    detail: dict[str, Any],
) -> Incident | None:
    """Returns the incident opened or reopened, or None when nothing changed."""
    conn = ctx.conn
    if find_for_event(conn, source_key, trigger_key, event_ref) is not None:
        log.info("repeat problem ignored", extra={"source_key": source_key})
        return None
    latest = incidents.latest_by_trigger_key(conn, trigger_key)
    if (
        latest is not None
        and latest.status == "resolved"
        and should_reopen(latest.resolved_at, at, ctx.settings.storm_window_s)
    ):
        new_detail = {
            **latest.detail,
            "event_ids": [*latest.detail.get("event_ids", []), event_ref],
        }
        incidents.reopen(conn, latest.id, new_detail)
        log.info("flapping incident reopened", extra={"incident_id": latest.id})
        queue_index(conn, latest.id)
        return incidents.get(conn, latest.id)
    inc = incidents.open_incident(
        conn,
        source=source,
        source_key=source_key,
        trigger_key=trigger_key,
        severity=severity,
        subject=subject,
        title=title,
        opened_at=at,
        detail={**detail, "event_ids": [event_ref]},
    )
    floor = Severity.parse(ctx.settings.min_severity)
    if severity >= floor:
        _queue_notification(conn, inc.id, "problem")
    queue_index(conn, inc.id)
    log.info(
        "incident opened",
        extra={
            "incident_id": inc.id,
            "severity": inc.severity,
            "notify": severity >= floor,
        },
    )
    return inc


def apply_recovery(
    ctx: HandlerContext,
    *,
    source: str,
    severity: Severity,
    subject: str,
    title: str,
    source_key: str,
    trigger_key: str,
    event_ref: str,
    at: datetime,
    detail_update: dict[str, Any] | None = None,
) -> Incident | None:
    """Returns the incident resolved, or None when there was nothing to resolve."""
    conn = ctx.conn
    inc = find_for_event(conn, source_key, trigger_key, event_ref)
    if inc is None:
        # Sentinel never recorded this problem (it was down, or the problem job is
        # still waiting for a retry). Record it as already resolved, with no email:
        # if the problem job runs later it is then a repeat, not a forever-open incident.
        placeholder = incidents.open_incident(
            conn,
            source=source,
            source_key=source_key,
            trigger_key=trigger_key,
            severity=severity,
            subject=subject,
            title=title,
            opened_at=at,
            detail={
                **(detail_update or {}),
                "event_ids": [event_ref],
                "recovery_only": True,
            },
        )
        incidents.resolve(conn, placeholder.id, at)
        queue_index(conn, placeholder.id)
        log.info(
            "recovery for an unknown problem: recorded as resolved, no email",
            extra={"source_key": source_key},
        )
        return None
    if inc.status == "resolved":
        log.info("repeat recovery ignored", extra={"incident_id": inc.id})
        return None
    if detail_update:
        incidents.set_detail(conn, inc.id, {**inc.detail, **detail_update})
    incidents.resolve(conn, inc.id, at)
    if _problem_was_queued(conn, inc.id):
        _queue_notification(conn, inc.id, "resolved")
    queue_index(conn, inc.id)
    log.info("incident resolved", extra={"incident_id": inc.id})
    return incidents.get(conn, inc.id)
```

`queue_index` runs in the same transaction as the incident change, so the two are saved together or not at all.
It clears `indexed_at` first: if the job dies for good, `indexed_at` stays empty and `index-missing` (below) finds
the incident again. The index job has no `dedup_key`, so every change queues a fresh job; re-indexing overwrites,
so extra jobs cost time but never harm.

Register the handler. This is the final `registry.py` of the Mini Sentinel. It is not the real file of today:
the real `main` has no `clickhouse_check` line (phase 5 removed it, see the note in
[chapter 10](10-clickhouse-checks.md)) and lists `em_day`, `index_em_day` and `em_day_mail` instead. Keep the
`clickhouse_check` line, because your chapter 10 handler needs it:

```python
# file: src/sentinel/worker/registry.py
"""Job type to handler. Each lane has its own worker process (see compose.yaml)."""

from collections.abc import Callable
from typing import Any

from sentinel.handlers import HandlerContext
from sentinel.handlers.clickhouse_check import handle_clickhouse_check
from sentinel.handlers.generic_event import handle_generic_event
from sentinel.handlers.index_incident import handle_index_incident
from sentinel.handlers.notify_email import handle_notify_digest, handle_notify_email
from sentinel.handlers.zabbix_event import handle_zabbix_event

Handler = Callable[[HandlerContext, dict[str, Any]], None]

HANDLERS: dict[str, Handler] = {
    "zabbix_event": handle_zabbix_event,
    "generic_event": handle_generic_event,
    "notify_email": handle_notify_email,
    "notify_digest": handle_notify_digest,
    "clickhouse_check": handle_clickhouse_check,
    "index_incident": handle_index_incident,
}
```

### Step 6: catch up on old incidents
Incidents from earlier chapters were never indexed. One command queues them:

```python
# add to: src/sentinel/cli.py (after the scheduler command)
@app.command("index-missing")
def index_missing(
    all_: bool = typer.Option(False, "--all", help="Every incident, indexed or not"),
) -> None:
    """Queue Qdrant indexing for every incident not yet indexed (e.g. after setup)."""
    from sqlalchemy import select

    from sentinel.db.engine import make_engine
    from sentinel.db.tables import incidents
    from sentinel.handlers.incident_flow import queue_index
    from sentinel.settings import get_settings

    engine = make_engine(get_settings().db_url.get_secret_value())
    with engine.begin() as conn:
        query = select(incidents.c.id)
        if not all_:
            query = query.where(incidents.c.indexed_at.is_(None))
        ids = conn.execute(query).scalars().all()
        for incident_id in ids:
            queue_index(conn, incident_id)
    typer.echo(f"queued {len(ids)} incident(s) for indexing")
```

- **Without `--all`** it queues the incidents whose `indexed_at` is empty: never indexed, or changed since.
- **With `--all`** it queues every incident. Use it after you change how the text is built, or after a model change
  (into a new, empty collection).
- `@app.command("index-missing")` names the command with a dash. The parameter is `all_` because `all` is a Python
  built-in.
- It touches only `incident_context`. It never writes the `data_insights` collection, which has its own command,
  `sentinel prune-insights`, in the real `cli.py`. This tutorial does not build that command.

## Check it works
Start the new containers. The first start of `embeddings` loads the model, which takes a while:

```bash
docker compose --profile core --profile checks up -d --build worker-alerts worker-slow embeddings qdrant
docker compose logs -f embeddings
```

`worker-alerts` is in the list so that it restarts on the new image: the old container still runs the chapter 8
`incident_flow.py`, which queues no index jobs. (`worker-checks` was stopped at the end of chapter 10; it gets the
new image whenever it starts next.)

Wait until the log says the server is listening, then `Ctrl+C`. Queue the old incidents, and watch them being
indexed (several seconds each with the 4B model):

```bash
docker compose --profile tools run --rm app index-missing
docker compose logs -f worker-slow
```

Each one logs `incident indexed`. The `app` container from chapter 3 runs any `sentinel` command in the image.

Now check the automatic path: a new incident should be indexed with no command at all. With chapter 5's `event`
helper:

```bash
event 101 problem high payment-server "Disk almost full"
docker compose logs -f worker-slow
```

A few seconds after the email job, `worker-slow` logs `incident indexed` for the new incident.

Now ask a question by meaning. There is no search command yet (the chatbot in chapter 13 is the real one), so use
a few lines of Python from your project folder. From the host, the services are on `127.0.0.1`, not on the compose
names, so the two addresses are overridden for this one command:

```bash
SENTINEL_QDRANT_URL=http://127.0.0.1:6333 SENTINEL_EMBEDDINGS_URL=http://127.0.0.1:8090 \
uv run python - <<'EOF'
import httpx

from sentinel.embeddings.client import as_query, embed
from sentinel.settings import get_settings
from sentinel.vectorstore import qdrant as vs

s = get_settings()
question = "were there fewer transactions than usual on the api?"
(vector,) = embed(httpx.Client(), s.embeddings_url, [as_query(question)], s.embeddings_timeout_s)
for hit in vs.search(vs.make_client(s), s.qdrant_collection, vector):
    print(f"{hit.score:.2f}  {hit.payload['text'][:90]}")
EOF
```

The ClickHouse incidents from chapter 10 should come first, although the question says neither "TPS" nor "below 20".
In the real project's measurement, the TPS incident scored about 0.7 and unrelated ones about 0.4
([D18](../decisions/d18-embedding-model-size.md)). *Unverified* for your data and model; look at the numbers, they
matter in chapter 13. If the burst of test incidents from chapter 8 crowds the top of the list, you have met the
real project's storm-test lesson below. You can also look inside the store at <http://localhost:6333/dashboard>.

Add the test. This is the real `tests/integration/test_indexing.py`, trimmed. It needs MariaDB and a real Qdrant
on `127.0.0.1:6333` (each test uses its own collection and deletes it after). The embedding service is faked with
`httpx.MockTransport`, which answers requests inside the test instead of over the network. The real file's fake also
plays the Zabbix API, and it has more tests: Zabbix values in the text, the API down or malformed, no API
configured, no secrets in the payload, the text cap, and `queue_index` clearing `indexed_at`. Here the Zabbix API
is left unconfigured, so the fake answers only `/v1/embeddings`.

```python
# file: tests/integration/test_indexing.py
"""Incident indexing: text built, embedded (fake), saved in Qdrant (real container)."""

import json
import uuid
from datetime import UTC, datetime

import httpx
import pytest
from qdrant_client import QdrantClient

from sentinel.embeddings.client import EmbeddingError
from sentinel.handlers.incident_flow import apply_problem
from sentinel.handlers.index_incident import build_text, handle_index_incident
from sentinel.incidents import repository as incidents
from sentinel.receiver.schemas import Severity
from sentinel.vectorstore import qdrant as vs
from tests.helpers import make_ctx, make_settings, queued

QDRANT = "http://127.0.0.1:6333"
DIM = 8


class FakeServices:
    """Embedding server behind a MockTransport (the real one also fakes Zabbix)."""

    def __init__(self, embed_status=200):
        self.embed_status = embed_status
        self.embedded: list[str] = []

    def __call__(self, request: httpx.Request) -> httpx.Response:
        body = json.loads(request.content)
        if request.url.path == "/v1/embeddings":
            if self.embed_status != 200:
                return httpx.Response(self.embed_status, text="down")
            self.embedded += body["input"]
            data = [
                {"index": i, "embedding": [float(len(t) % 7 + 1)] + [0.5] * (DIM - 1)}
                for i, t in enumerate(body["input"])
            ]
            return httpx.Response(200, json={"data": data})
        return httpx.Response(404)


@pytest.fixture
def collection():
    name = f"test_incidents_{uuid.uuid4().hex[:8]}"
    yield name
    QdrantClient(url=QDRANT).delete_collection(name)


def settings(collection, **over):
    base = {
        "qdrant_url": QDRANT,
        "qdrant_collection": collection,
        "embeddings_url": "http://embeddings.test",
    }
    return make_settings(**{**base, **over})


def zabbix_incident(conn, n=1):
    return incidents.open_incident(
        conn,
        source="zabbix",
        source_key=f"zabbix:{n}",
        trigger_key="zabbix:25227",
        severity=Severity.HIGH,
        subject="sentinel-testbed",
        title="Trigger file /tmp/sentinel_trigger exists",
        opened_at=datetime(2026, 12, 15, 9, 0, tzinfo=UTC),
        detail={
            "trigger_id": "25227",
            "item_value": "1",
            "event_url": None,
            "event_ids": [str(n)],
        },
    )


def ctx_for(conn, fake, collection, job_id=1, **over):
    return make_ctx(
        conn,
        job_id,
        settings=settings(collection, **over),
        http=httpx.Client(transport=httpx.MockTransport(fake)),
    )


def test_index_builds_text_and_upserts(engine, collection):
    fake = FakeServices()
    with engine.begin() as conn:
        inc = zabbix_incident(conn)
        handle_index_incident(ctx_for(conn, fake, collection), {"incident_id": inc.id})
        again = incidents.get(conn, inc.id)
    assert again is not None and again.indexed_at is not None
    (text,) = fake.embedded
    assert (
        f"Incident #{inc.id}" in text and "sentinel-testbed" in text and "High" in text
    )
    point = QdrantClient(url=QDRANT).retrieve(collection, [inc.id], with_payload=True)[
        0
    ]
    assert point.payload["title"] == "Trigger file /tmp/sentinel_trigger exists"
    assert (
        point.payload["status"] == "problem" and point.payload["incident_id"] == inc.id
    )


def test_reindex_overwrites_point(engine, collection):
    fake = FakeServices()
    with engine.begin() as conn:
        inc = zabbix_incident(conn)
        handle_index_incident(ctx_for(conn, fake, collection), {"incident_id": inc.id})
        incidents.resolve(conn, inc.id, datetime(2026, 12, 15, 9, 5, tzinfo=UTC))
        handle_index_incident(
            ctx_for(conn, fake, collection, 2), {"incident_id": inc.id}
        )
    qc = QdrantClient(url=QDRANT)
    assert qc.count(collection).count == 1
    point = qc.retrieve(collection, [inc.id], with_payload=True)[0]
    assert point.payload["status"] == "resolved" and point.payload["resolved_at"]


def test_embedding_down_retries(engine, collection):
    fake = FakeServices(embed_status=503)
    with engine.begin() as conn:
        inc = zabbix_incident(conn)
        with pytest.raises(EmbeddingError):
            handle_index_incident(
                ctx_for(conn, fake, collection), {"incident_id": inc.id}
            )


def test_search_ranks_nearest_first(collection):
    qc = QdrantClient(url=QDRANT)
    vs.ensure_collection(qc, collection, 3)
    vs.upsert_incident(qc, collection, 1, [1.0, 0.0, 0.0], {"incident_id": 1})
    vs.upsert_incident(qc, collection, 2, [0.0, 1.0, 0.0], {"incident_id": 2})
    hits = vs.search(qc, collection, [0.9, 0.1, 0.0], limit=2)
    assert [h.id for h in hits] == [1, 2] and hits[0].payload == {"incident_id": 1}


def test_dimension_change_is_refused(collection):
    qc = QdrantClient(url=QDRANT)
    vs.ensure_collection(qc, collection, 3)
    vs.ensure_collection(qc, collection, 3)  # same size: fine
    with pytest.raises(vs.VectorStoreError, match="re-embed"):
        vs.ensure_collection(qc, collection, 4)


def test_incident_changes_queue_index_jobs(engine):
    with engine.begin() as conn:
        apply_problem(
            make_ctx(conn),
            source="zabbix",
            source_key="zabbix:9",
            trigger_key="zabbix:1",
            event_ref="9",
            severity=Severity.HIGH,
            subject="h",
            title="t",
            at=datetime(2026, 12, 15, tzinfo=UTC),
            detail={},
        )
        jobs = queued(conn, "index_incident")
    assert len(jobs) == 1 and jobs[0].lane == "slow"


def test_build_text_clickhouse_values():
    with_value = incidents.Incident(
        id=5,
        source="clickhouse",
        source_key="k",
        trigger_key="api_tps_low:api",
        severity="high",
        subject="api",
        title="TPS low",
        status="resolved",
        opened_at=datetime(2026, 12, 15, 9, 0, tzinfo=UTC),
        resolved_at=datetime(2026, 12, 15, 9, 5, tzinfo=UTC),
        flap_count=0,
        detail={
            "value": 5.0,
            "comparison": "lt",
            "threshold": 20,
            "recovery_value": 100.0,
        },
        indexed_at=None,
    )
    text = build_text(with_value, [])
    assert "Value 5.0 (alert when lt 20)" in text and "resolved" in text.lower()
    assert "Value at recovery 100.0" in text
    assert "The incident lasted 5 minutes." in text
```

Every incident change now also queues an `index_incident` job on the `slow` lane. A test that expects *every* job
in the queue to be done, or counts all jobs, now sees these too. The real project changed two such checks in
`tests/integration/test_alert_flow.py` to look at the `alerts` lane only (commit `392f6a5`); do the same in any
earlier test of yours that fails here.

Run the four checks, then commit: `git add -A && git commit -m "feat: incident memory"`.

## Lessons from the real build
- **Long texts are slow.** At first the text was capped at 8,000 characters. That took 67 seconds to embed while
  the program waited only 10, so a long incident failed on every try. Now the text is cut at 2,000 characters (about
  2 s for 500), and embedding has its own 120-second timeout (commit `6368a65`,
  [D18](../decisions/d18-embedding-model-size.md)).
- **A job can die for good.** Queueing an index job now clears `indexed_at`, so `index-missing` finds incidents
  whose job never finished (`6368a65`).
- **Anchor context on the event, not on "now".** The Zabbix values were first "the hour before indexing", which is
  wrong for an incident indexed later or re-indexed. They now come from 30 minutes before the incident to 5 minutes
  after it ended (`f7b87eb`).
- **Test the flag, not just the command.** `index-missing --all` first still selected only unindexed incidents, so
  it did the same as without the flag (`03dce34`).
- **Write what you mean.** A live test showed the chat model reading the rule's words "over the last 10 minutes" as
  the incident's duration. The text now says "The incident lasted ..." in so many words (`4856644`).
- **What you store decides what you find.** Twelve incidents from the storm-guard test (chapter 8) became the
  nearest match for most unrelated questions. They were deleted from Qdrant at the user's request, 20 points down to
  8, while their MariaDB rows were kept ([ai-chatbot.md](../concepts/ai-chatbot.md#seen-working-on-the-testbed-2026-12-15)).
- **Changing the model means starting again.** Coordinates from two models are two different maps, so the code
  refuses a different vector size, and a model change means a new collection and `index-missing --all` (D18).
- **The slow lane earns its place.** Seven seconds of embedding per incident never delays an email.
- **Copies go stale.** Phase 5 copied each `data_em` day summary and anomaly into Qdrant (`data_insights`), and
  the chatbot answered from those copies. The user judged them hard to keep current, so on 2026-12-18 the day and
  anomaly points were deleted (8 day and 162 anomaly points, with `sentinel prune-insights`) and only the 6 table
  cards stayed ([D26](../decisions/d26-llm-data-agent.md)).

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/embeddings/client.py`, `vectorstore/qdrant.py`, `sources/zabbix_api.py` | Same paths, same content |
| `src/sentinel/handlers/index_incident.py` | Same path; `build_text` also writes the item value at recovery |
| `src/sentinel/handlers/incident_flow.py` | Same path, same content (final version) |
| `src/sentinel/worker/registry.py` | Same path. The real file has no `clickhouse_check` and has `em_day`, `index_em_day` and `em_day_mail` |
| `index-missing [--all]` in `cli.py` | Same command. The real `cli.py` also has `prune-insights` for the `data_insights` collection |
| `worker-slow`, `embeddings`, `qdrant` in `compose.yaml` | Same services, same content, except that the real ports say `0.0.0.0` |
| `qdrant_collection` and the other settings above | Same names and values in `settings.py`, which also has `insights_collection`, `memory_collection` (chapter 13) and the phase 5 and 6 settings |
| The collection `data_insights` | Written by `src/sentinel/handlers/index_em_day.py` (table cards only); cards built in `src/sentinel/anomaly/texts.py` |
| A read-only Zabbix API user | `zabbix/setup_test_zabbix.py`, function `ensure_api_reader` |
| `tests/integration/test_indexing.py` | Same path, with the Zabbix API fake and more cases |
| How it behaves | [ai-chatbot.md, incident memory](../concepts/ai-chatbot.md#incident-memory-built) |

Next: [chapter 12, the language model](12-language-model.md).
