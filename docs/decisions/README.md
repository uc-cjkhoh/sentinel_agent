---
components: []
---
# Decisions

Each decision has its own file. D1 to D8 come from the [proposal](../reference/proposal.md); D9 and D10 are later user decisions. The proposal
gives almost no rationale, so files say "not stated" instead of guessing one.

| ID | Decision | File |
|---|---|---|
| D1 | Zabbix for OS and application metrics | [d1-zabbix-monitoring.md](d1-zabbix-monitoring.md) |
| D2 | LangChain and LangGraph for RAG, LangGraph checkpoints | [d2-rag-langchain-langgraph.md](d2-rag-langchain-langgraph.md) |
| D3 | Qwen3-Embedding-4B embeddings | [d3-embedding-model.md](d3-embedding-model.md) |
| D4 | Qdrant vector store | [d4-qdrant.md](d4-qdrant.md) |
| D5 | FastAPI HTTP layer | [d5-fastapi.md](d5-fastapi.md) |
| D6 | llama.cpp on CPU, vLLM on GPU | [d6-llm-runtime.md](d6-llm-runtime.md) |
| D7 | MariaDB 12.3 LTS | [d7-mariadb.md](d7-mariadb.md) |
| D8 | Python 3.14 receiver, queue, worker | [d8-receiver-queue-worker.md](d8-receiver-queue-worker.md) |
| D9 | Qdrant for the chatbot's long-term memory | [d9-qdrant-long-term-memory.md](d9-qdrant-long-term-memory.md) |
| D10 | Message queue as a MariaDB jobs table | [d10-mariadb-queue.md](d10-mariadb-queue.md) |

## Open questions
Gaps in the proposal. Each becomes a decision file once answered.

1. **Host spec:** CPU-only or GPU on 10.168.50.40? Decides D6 and whether D3 plus the chat model fit.
2. **Chat model:** which LLM explains warnings? Only the embedding model is named.
3. **MariaDB's other uses:** it holds the queue ([D10](d10-mariadb-queue.md)); does it also hold alert
    history, warning records, or the LangGraph checkpoints?
4. **ClickHouse access:** it is a data source but not in the tech stack; which client and which account?
5. **Zabbix delivery:** webhook media type, API polling, or both?
6. **Anomaly rules:** thresholds, Zabbix triggers, or statistical detection?
7. **Warning channel:** how is a user warned?
8. **Chatbot access:** UI, chat tool, or API only? A UI would bring in the web-development rules.
9. **Harness information:** what goes into Qdrant, and who writes it?
10. **Checkpoint storage:** which backend persists LangGraph checkpoints (short-term memory).
11. **Long-term memory integration:** how the chatbot reaches its long-term memory in Qdrant
    ([D9](d9-qdrant-long-term-memory.md)): a custom LangGraph store over Qdrant, or memory tools in the graph.
    What gets remembered, and how it is scoped (per user, per system), is also open.
