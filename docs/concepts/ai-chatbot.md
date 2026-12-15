---
components: []
status: incident memory built (phase 3); chatbot planned (phase 4)
---
# AI chatbot

**Incident memory built (phase 3); the chatbot itself is phase 4.** Source: [proposal](../reference/proposal.md), feature 2.

## What it does
An LLM running on our own server explains a warning that happened, using "harness information" stored in a
vector database. This is retrieval-augmented generation: the matching stored text is looked up first, then
given to the model with the question.

## Pieces
| Piece | Planned | Decision |
|---|---|---|
| Chatbot logic | LangChain and LangGraph | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Conversation state (short-term memory) | LangGraph checkpoints | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Embeddings | Qwen3-Embedding-4B Q4_K_M in llama.cpp, compose service `embeddings` (built) | [D3](../decisions/d3-embedding-model.md), [D18](../decisions/d18-embedding-model-size.md) |
| Vector store | Qdrant, compose service `qdrant`, collection `incident_context` (built) | [D4](../decisions/d4-qdrant.md) |
| Long-term memory (across conversations) | Qdrant | [D9](../decisions/d9-qdrant-long-term-memory.md) |
| Model runtime | llama.cpp (the testbed has no GPU) | [D6](../decisions/d6-llm-runtime.md) |

## Open points
- Which chat model; only the embedding model is named.
- Runbooks and system docs as extra "harness information" are a later backlog item.

## Incident memory (built)
- Every incident open, reopen and resolve queues an `index_incident` job on lane `slow` (`worker-slow`), so
  embedding never delays an email.
- The job builds a plain-text summary (source, severity, subject, problem, times, flapping, values, and for
  Zabbix incidents the trigger item's values from 30 minutes before to 5 minutes after the incident, read with a
  read-only Zabbix API token), capped at 2000 characters (long fields cut to 400, each value to 24, at most 20
  values) because CPU embedding time grows with length; embeds it (own timeout `SENTINEL_EMBEDDINGS_TIMEOUT_S`,
  120 s); and upserts Qdrant point id = incident id
  with a payload of incident fields and the text. No settings or secrets go into the payload.
- Embedding service down: the job retries. Zabbix API down: indexed without values.
- Queueing an index job clears `indexed_at`; `sentinel index-missing [--all]` queues indexing for incidents
  not indexed since their last change (or all of them).
- The Zabbix API user has its own role: only `trigger.get`, `history.get` and `hostgroup.get`, no UI and no
  actions (acknowledging and scripts are refused, seen on the test Zabbix).
- Seen on the testbed: all 17 incidents indexed; the search "api tps low" returns the ClickHouse TPS incident
  first (score 0.745, the next 0.379).
- Where the LangGraph checkpoints are stored. They hold short-term memory only (one conversation).
- How the chatbot reads and writes long-term memory in Qdrant, what it remembers, and for whom.
- Users will reach the chatbot on a small web page served by `sentinel web`
  ([D17](../decisions/d17-email-warnings-web-chat.md)), phase 4. Who may open it, and how a user is identified
  (which decides how memory is scoped per user), is open question 8.

Tracked in [../decisions/README.md](../decisions/README.md#open-questions).
