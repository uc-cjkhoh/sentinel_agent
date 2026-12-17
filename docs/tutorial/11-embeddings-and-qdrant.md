---
components: [src/sentinel/embeddings/, src/sentinel/vectorstore/, src/sentinel/handlers/]
---
# Chapter 11: Embeddings and Qdrant, a memory you can ask

**You will:** search past incidents by what they *mean*, not by their exact words.
**Before this:** [chapter 8](08-storm-guard.md).

## The problem
Someone asks, "Did the checkout have trouble last week?" The incident says "payment-server: Disk almost full". The
two share no word, so an ordinary text search finds nothing. Yet a person sees the connection at once.

## The idea: text as a place on a map
An **embedding model** reads a text and returns a long list of numbers, its **vector**. Think of it as
coordinates on a map of meaning: "dog" and "puppy" land close together, "dog" and "invoice" far apart. To search:
1. turn every incident into coordinates and store them,
2. turn the question into coordinates,
3. take the nearest neighbours.

How near two texts are is the **score**: 1 means the same direction, 0 means unrelated.

A normal database looks up exact values. A **vector database** is built to find the nearest points quickly.

## The options
**Which store?** These are the project's own notes ([D4](../decisions/d4-qdrant.md)):

| Option | Why not chosen |
|---|---|
| MariaDB's own vector type | The strongest alternative: one container fewer. Not tried yet; filtering and scores would need work |
| pgvector | Would add PostgreSQL next to MariaDB, so nothing saved |
| Chroma, FAISS | Live inside one program; we need two programs to share the store |
| Milvus, Weaviate | Do the same job, but are heavier |
| **Qdrant** | Chosen: one small container, shared over HTTP, gives a score with every hit |

**Which model?** The real project measured three on its own hardware
([D18](../decisions/d18-embedding-model-size.md)):

| Model | Memory | Time per incident | Right incident first? |
|---|---|---|---|
| Qwen3-Embedding-0.6B Q8_0 | 1.15 GiB | 1.7 s | yes |
| **Qwen3-Embedding-4B Q4_K_M** (real project) | 4.65 GiB | 7.1 s | yes |
| Qwen3-Embedding-4B Q8_0 | 4.70 GiB | 11.6 s | yes |

"0.6B" means 0.6 billion numbers inside the model. "Q4" and "Q8" say how strongly those are rounded to save memory
(**quantisation**).

## Why this one
- **The project recorded:** Qdrant and the 4B model come from the proposal. The reasons for Qdrant were written down
  later, from how it is used.
- **For this tutorial** we take the **0.6B** model, so it runs on a laptop.

The models run in **llama.cpp**, a program that runs AI models on an ordinary processor, without a graphics card.

## Build it
### Step 1: get the model and start the services
```bash
uv add httpx qdrant-client
mkdir -p models
curl -L -o models/Qwen3-Embedding-0.6B-Q8_0.gguf \
  https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/resolve/main/Qwen3-Embedding-0.6B-Q8_0.gguf
```

About 640 MB. `models/` is already in `.gitignore`: large files do not belong in Git.

```yaml
# add to: compose.yaml (under services)
  embeddings:
    image: ghcr.io/ggml-org/llama.cpp:server
    profiles: [ai]
    command: >-
      --model /models/Qwen3-Embedding-0.6B-Q8_0.gguf --embedding --pooling last
      --ctx-size 2048 --batch-size 2048 --ubatch-size 2048 --threads 2
      --host 0.0.0.0 --port 8080
    cpus: 2
    volumes:
      - ./models:/models:ro

  qdrant:
    image: qdrant/qdrant:v1.20.1
    profiles: [ai]
    ports:
      - "127.0.0.1:6333:6333"
    volumes:
      - qdrant:/qdrant/storage

  worker-slow:
    <<: *app
    command: worker slow
    profiles: [ai]
```

Add `qdrant:` under `volumes:` at the bottom, and the addresses to the settings:

```python
# add to: src/sentinel/settings.py (inside the class, above @lru_cache)
    # Incident memory (chapter 11)
    embeddings_url: str = "http://embeddings:8080"
    qdrant_url: str = "http://qdrant:6333"
    min_score: float = 0.5
```

### Step 2: text in, numbers out
```python
# file: src/sentinel/embeddings/client.py
import httpx

from sentinel.settings import get_settings

TASK = "Given a question about a system problem, find the matching incident"


def embed(text: str) -> list[float]:
    response = httpx.post(
        f"{get_settings().embeddings_url}/v1/embeddings",
        json={"input": text},
        timeout=120,
    )
    response.raise_for_status()
    return response.json()["data"][0]["embedding"]


def as_query(question: str) -> str:
    """Qwen3 finds more when a question carries its purpose. Stored texts do not."""
    return f"Instruct: {TASK}\nQuery:{question}"
```

### Step 3: store and search
```python
# file: src/sentinel/vectorstore/incidents.py
from dataclasses import dataclass

from qdrant_client import QdrantClient
from qdrant_client.models import Distance, PointStruct, VectorParams

from sentinel.settings import get_settings

COLLECTION = "incident_context"


@dataclass(frozen=True)
class Hit:
    incident_id: int
    score: float
    text: str


def client() -> QdrantClient:
    return QdrantClient(url=get_settings().qdrant_url, timeout=10)


def save(incident_id: int, vector: list[float], text: str) -> None:
    store = client()
    if not store.collection_exists(COLLECTION):
        store.create_collection(
            COLLECTION,
            vectors_config=VectorParams(size=len(vector), distance=Distance.COSINE),
        )
    store.upsert(
        COLLECTION,
        points=[PointStruct(id=incident_id, vector=vector, payload={"text": text})],
    )


def search(vector: list[float], limit: int = 5) -> list[Hit]:
    store = client()
    if not store.collection_exists(COLLECTION):
        return []
    found = store.query_points(
        COLLECTION,
        query=vector,
        limit=limit,
        score_threshold=get_settings().min_score,
        with_payload=True,
    )
    return [
        Hit(int(point.id), point.score, (point.payload or {})["text"])
        for point in found.points
    ]
```

**Upsert** means "update, or insert if new". The point's id *is* the incident's id, so saving the same incident twice
replaces it. Running the job twice is safe, again.

### Step 4: describe an incident in words, and save it
```python
# file: src/sentinel/handlers/index_incident.py
from typing import Any

from pymysql.cursors import DictCursor

from sentinel.embeddings.client import embed
from sentinel.incidents import repository
from sentinel.queue.jobs import Job
from sentinel.vectorstore import incidents

MAX_TEXT = 2000


def index_incident(cursor: DictCursor, job: Job) -> None:
    incident = repository.get(cursor, job.payload["incident_id"])
    text = describe(incident)[:MAX_TEXT]
    incidents.save(incident["id"], embed(text), text)
    cursor.execute(
        "UPDATE incidents SET indexed_at = NOW(6) WHERE id = %s", (incident["id"],)
    )


def describe(incident: dict[str, Any]) -> str:
    lines = [
        f"Incident #{incident['id']}: {incident['title']}",
        f"Affected: {incident['subject']} (reported by {incident['source']})",
        f"Severity: {incident['severity']}",
        f"Detail: {incident['detail'] or 'none'}",
        f"Started: {incident['opened_at']:%Y-%m-%d %H:%M:%S} UTC",
    ]
    if incident["resolved_at"]:
        seconds = int((incident["resolved_at"] - incident["opened_at"]).total_seconds())
        lines.append(f"Ended: {incident['resolved_at']:%Y-%m-%d %H:%M:%S} UTC")
        lines.append(f"It lasted {seconds // 60} min {seconds % 60} s")
    else:
        lines.append("Still open")
    if incident["flap_count"]:
        lines.append(f"It came back {incident['flap_count']} times")
    return "\n".join(lines)
```

Queue this job whenever an incident changes. In `src/sentinel/handlers/incident_flow.py`, put this directly **after**
the line `return  # nothing changed`, at the indentation of the `if` above it:

```python
# add to: src/sentinel/handlers/incident_flow.py (inside apply_event)
    jobs.add(cursor, "index_incident", "slow", {"incident_id": incident_id})
```

Register it in `src/sentinel/worker/registry.py`, as you did in chapter 10:
`from sentinel.handlers.index_incident import index_incident`, and the entry
`"index_incident": index_incident,`.

### Step 5: two commands
```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def index_missing() -> None:
    """Queue every incident that is not in the memory yet."""
    from sentinel.db.connection import transaction
    from sentinel.queue import jobs

    with transaction() as cursor:
        cursor.execute("SELECT id FROM incidents WHERE indexed_at IS NULL")
        rows = cursor.fetchall()
        for row in rows:
            jobs.add(cursor, "index_incident", "slow", {"incident_id": row["id"]})
    typer.echo(f"queued {len(rows)} incidents")


@app.command()
def search(question: str) -> None:
    """Find incidents by meaning."""
    from sentinel.embeddings.client import as_query, embed
    from sentinel.vectorstore import incidents

    for hit in incidents.search(embed(as_query(question))):
        typer.echo(f"{hit.score:.2f}  {hit.text.splitlines()[0]}")
```

## Check it works
Run the four checks, then index the incidents you collected in earlier chapters:

```bash
docker compose --profile ai up -d --build
docker compose run --rm migrate index-missing
sleep 60
docker compose run --rm migrate search "is there a machine running out of storage space?"
```

(`run migrate ...` borrows the `migrate` container to run another command.) The disk incident should come first,
although your question contains neither "disk" nor "full". If nothing is found, the score was below 0.5: try
`-e SENTINEL_MIN_SCORE=0.3` after `--rm` and look at the numbers.

You can look inside the store at <http://localhost:6333/dashboard>. Commit:
`git add -A && git commit -m "feat: incident memory"`.

## Lessons from the real build
- **Long texts are slow.** An 8,000-character text took 67 seconds to embed while the program waited only 10, so it
  could never be saved. Now text is cut at 2,000 characters and the time limit is 120 seconds.
- **Measure the cutoff, do not guess it.** It was first 0.3. But a bare "hi" scored about 0.40 against *every*
  incident, so greetings brought up five unrelated ones. Real matches scored 0.67-0.69, hence 0.5. It was measured
  for the 4B model, so check it for yours.
- **Changing the model means starting again.** Coordinates from two models are two different maps.
- **The slow lane earns its place.** Seven seconds of embedding per incident never delays an email.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/embeddings/client.py` | Same path |
| `src/sentinel/vectorstore/` | Same folder |
| `src/sentinel/handlers/index_incident.py` | Same path; adds the Zabbix values around each incident |
| `index-missing` | Same command, also with `--all` |

Next: [chapter 12, the language model](12-language-model.md).
