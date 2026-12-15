---
components: []
---
# Decisions

Each decision has its own file. D1 to D8 come from the [proposal](../reference/proposal.md); D9 to D16 are later user decisions. The proposal
gives almost no rationale, so files say "not stated" instead of guessing one.

| ID | Decision | File |
|---|---|---|
| D1 | Zabbix for OS and application metrics | [d1-zabbix-monitoring.md](d1-zabbix-monitoring.md) |
| D2 | LangChain and LangGraph for RAG, LangGraph checkpoints | [d2-rag-langchain-langgraph.md](d2-rag-langchain-langgraph.md) |
| D3 | Qwen3-Embedding-4B embeddings | [d3-embedding-model.md](d3-embedding-model.md) |
| D4 | Qdrant vector store | [d4-qdrant.md](d4-qdrant.md) |
| D5 | FastAPI HTTP layer | [d5-fastapi.md](d5-fastapi.md) |
| D6 | llama.cpp (testbed is CPU-only) | [d6-llm-runtime.md](d6-llm-runtime.md) |
| D7 | MariaDB 12.3 LTS | [d7-mariadb.md](d7-mariadb.md) |
| D8 | Python 3.14 receiver, queue, worker | [d8-receiver-queue-worker.md](d8-receiver-queue-worker.md) |
| D9 | Qdrant for the chatbot's long-term memory | [d9-qdrant-long-term-memory.md](d9-qdrant-long-term-memory.md) |
| D10 | Message queue as a MariaDB jobs table | [d10-mariadb-queue.md](d10-mariadb-queue.md) |
| D11 | Teams: one-way warnings first, chatbot later | [d11-teams-phased-delivery.md](d11-teams-phased-delivery.md) |
| D12 | One Python package, Docker Compose | [d12-docker-compose-single-package.md](d12-docker-compose-single-package.md) |
| D13 | uv manages Python and project; generated configuration | [d13-uv-generated-config.md](d13-uv-generated-config.md) |
| D14 | Development and testing on the testbed 10.168.50.40; KB only on this machine | [d14-testbed-development.md](d14-testbed-development.md) |
| D15 | Dockerised Zabbix on the testbed for phase 2 | [d15-dockerised-test-zabbix.md](d15-dockerised-test-zabbix.md) |
| D16 | Test ClickHouse in the `clickhouse-testenv` image for phase 3 | [d16-clickhouse-testenv.md](d16-clickhouse-testenv.md) |

## Open questions
Gaps in the proposal. Each becomes a decision file once answered.

1. **Model sizing:** the testbed is CPU-only with 15 GiB RAM ([testbed host](../operations/testbed-host.md)).
    Does Qwen3-Embedding-4B (quantised) plus a chat model fit next to the other services, or is a smaller
    embedding model needed? Decided in phase 3 by measurement.
2. **Chat model:** which LLM explains warnings? Only the embedding model is named.
3. **MariaDB's other uses:** it holds the queue ([D10](d10-mariadb-queue.md)); does it also hold alert
    history, warning records, or the LangGraph checkpoints?
4. **ClickHouse access:** it is a data source but not in the tech stack; which client and which account?
5. **Zabbix delivery:** design defaults to a webhook media type ([design](../architecture/design.md#interfaces)); confirm.
6. **Checkpoint storage:** which backend persists LangGraph checkpoints (short-term memory).
7. **Long-term memory integration:** how the chatbot reaches its long-term memory in Qdrant
    ([D9](d9-qdrant-long-term-memory.md)): a custom LangGraph store over Qdrant, or memory tools in the graph.
    What gets remembered, and how it is scoped (per user, per system), is also open.
