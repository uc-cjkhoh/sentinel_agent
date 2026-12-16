---
components: []
---
# D4: Qdrant as the vector store

- **Decision:** Qdrant stores the vectors of the text the chatbot looks up.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** the proposal gives no reason. The reasons below were recorded on 2026-12-16 at the user's request,
  from how Qdrant is used in the built system (phases 3 and 4):
  - **Safe to run a job twice.** The point id is the incident id, so indexing an incident again overwrites
    its point instead of adding a copy. `index-missing --all` can be run again without harm.
  - **Notes are kept per user** ([D21](d21-long-term-memory.md)). Each note carries the user id, and the
    search filters on it in the same query, so the top 3 notes are always that user's.
  - **Weak matches are dropped.** Every hit comes with a similarity score, and the chatbot keeps only those
    of at least 0.5, so small talk does not pull in incidents. The 0.5 cutoff was measured on the testbed
    against this score ([ai-chatbot.md](../concepts/ai-chatbot.md)).
  - **Collections are separate** ([D9](d9-qdrant-long-term-memory.md)). `incident_context` and `chat_memory`
    can be searched and cleared one at a time, without touching each other or MariaDB, as the clean-ups on
    2026-12-16 did.
  - **Small and self-hosted.** One container with one volume and no internet access. A dashboard on `:6333`
    shows the points by hand, and `qdrant-client` is a plain Python client.
  - **Shared by two containers.** `worker-slow` writes and `web` reads (and writes notes) over HTTP. A store
    embedded in the application process (Chroma, FAISS) would not be shared that way.
  - **Room to grow.** If production brings many more incidents, Qdrant is built for that size. At today's 8
    points this is a convenience, not a requirement.
- **Alternatives considered (2026-12-16):**

  | Option | Why not chosen |
  |---|---|
  | **MariaDB Vector (primary alternative)** | See below. |
  | pgvector (PostgreSQL) | Would add Postgres next to MariaDB, so no saving over Qdrant |
  | Chroma, FAISS | Run inside one application process; `worker-slow` and `web` both need the store |
  | Milvus, Weaviate | Do the same job, but are heavier to run on a shared, CPU-only testbed |

- **Primary alternative: MariaDB Vector.** MariaDB (VECTOR type, vector index, distance functions, since 11.7)
  is the choice to come back to first, because Sentinel already runs MariaDB 12.3
  ([D7](d7-mariadb.md)).
  - **What it would give:** one container and one volume fewer, one backup instead of two, and the vector on
    the incident's own row. The gap where an incident is in MariaDB but missing from Qdrant (why
    `index-missing` exists) would go away.
  - **Why not now:** Qdrant is built, tested and working. Switching means rewriting `vectorstore/`,
    `chatbot/retrieval.py`, `chatbot/memory.py`, the indexing handler, an Alembic migration with a custom
    VECTOR type for SQLAlchemy, the integration tests, compose and this KB. It would also replace a tool the
    proposal names. Two things would get harder:
    - **Filtering by user:** as understood, not checked, the vector index finds the nearest rows first and
      applies `WHERE user_id = ?` afterwards, so a filtered search can return fewer than 3 notes.
    - **The score cutoff:** MariaDB returns a distance, not Qdrant's score, so the 0.5 cutoff would need
      converting and measuring again.
  - **Unverified:** none of this has been tried on the testbed's MariaDB 12.3: the type, an index on
    2560-dimension vectors, filtering, and the scores.
  - **When to reconsider:** before the production rollout, if fewer containers or a single backup is wanted,
    or if the gap between MariaDB and Qdrant causes real trouble. First run a short trial on the testbed:
    copy the incidents into a scratch table, ask the same questions, and compare the results and scores
    with Qdrant. The owner of the proposal decides the switch.
- **What follows:** Each collection's vector size must match the size the embedding model outputs. Qdrant also
  holds the chatbot's long-term memory ([D9](d9-qdrant-long-term-memory.md)).
