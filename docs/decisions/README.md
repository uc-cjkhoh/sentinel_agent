---
components: []
---
# Decisions

Each decision has its own file. D1 to D8 come from the [proposal](../reference/proposal.md); D9 to D17 were
decided by the user later; D18 onwards were builder's calls in the unattended run and wait for the user's
confirmation. A superseded decision keeps its file, marked at the top. The proposal rarely
gives reasons, so those files say "not stated" instead of guessing.

| ID | Decision | File |
|---|---|---|
| D1 | Zabbix for server and application metrics | [d1-zabbix-monitoring.md](d1-zabbix-monitoring.md) |
| D2 | LangChain and LangGraph for RAG, LangGraph checkpoints | [d2-rag-langchain-langgraph.md](d2-rag-langchain-langgraph.md) |
| D3 | Qwen3-Embedding-4B as the embedding model | [d3-embedding-model.md](d3-embedding-model.md) |
| D4 | Qdrant vector store; MariaDB Vector the primary alternative | [d4-qdrant.md](d4-qdrant.md) |
| D5 | FastAPI for the web endpoints | [d5-fastapi.md](d5-fastapi.md) |
| D6 | llama.cpp (the testbed has no GPU) | [d6-llm-runtime.md](d6-llm-runtime.md) |
| D7 | MariaDB 12.3 LTS | [d7-mariadb.md](d7-mariadb.md) |
| D8 | Python 3.14 receiver, queue, worker | [d8-receiver-queue-worker.md](d8-receiver-queue-worker.md) |
| D9 | Qdrant for the chatbot's long-term memory | [d9-qdrant-long-term-memory.md](d9-qdrant-long-term-memory.md) |
| D10 | Message queue as a MariaDB jobs table | [d10-mariadb-queue.md](d10-mariadb-queue.md) |
| D11 | ~~Teams: one-way warnings first, chatbot later~~ (superseded by D17) | [d11-teams-phased-delivery.md](d11-teams-phased-delivery.md) |
| D12 | One Python package, Docker Compose | [d12-docker-compose-single-package.md](d12-docker-compose-single-package.md) |
| D13 | uv manages Python and the project; config files are generated | [d13-uv-generated-config.md](d13-uv-generated-config.md) |
| D14 | Development and testing on the testbed 10.168.50.40; KB only on this machine | [d14-testbed-development.md](d14-testbed-development.md) |
| D15 | Dockerised Zabbix on the testbed for phase 2 | [d15-dockerised-test-zabbix.md](d15-dockerised-test-zabbix.md) |
| D16 | Test ClickHouse in the `clickhouse-testenv` image for phase 3 (superseded by D24) | [d16-clickhouse-testenv.md](d16-clickhouse-testenv.md) |
| D17 | Warnings by email; chatbot on a small web page | [d17-email-warnings-web-chat.md](d17-email-warnings-web-chat.md) |
| D18 | Qwen3-Embedding-4B at Q4_K_M in llama.cpp (provisional, builder's call) | [d18-embedding-model-size.md](d18-embedding-model-size.md) |
| D19 | Qwen3.5-9B Q4_K_M as the chat model since 2026-12-18 (Qwen3-8B from 2026-12-16, 4B before), 4 CPUs, thinking off | [d19-chat-model.md](d19-chat-model.md) |
| D20 | LangGraph checkpoints in SQLite on a volume (provisional) | [d20-checkpoint-storage.md](d20-checkpoint-storage.md) |
| D21 | Long-term memory as explicit "remember" notes per user (provisional) | [d21-long-term-memory.md](d21-long-term-memory.md) |
| D22 | Chat page behind a shared token, one answer at a time (provisional; LAN-wide since the user's 2026-12-16 override) | [d22-chat-access.md](d22-chat-access.md) |
| D23 | ~~Prefect UI shows every worker job~~ (removed for good 2026-12-16, user's request) | [d23-prefect-job-monitoring.md](d23-prefect-job-monitoring.md) |
| D24 | Anomalies in `roam353_report_celcom.data_em` from the product's threshold rules, explained on the chat page (built, phase 5) | [d24-data-em-anomalies.md](d24-data-em-anomalies.md) |
| D25 | The chat page shows the full texts of each route step, the whole prompt included (user's request; `SENTINEL_CHAT_SHOW_PROMPT`) | [d25-chat-route-full-texts.md](d25-chat-route-full-texts.md) |
| D26 | The chat model investigates `data_em` itself through one guarded `run_sql` tool (on since 2026-12-18 with Qwen3.5-9B, thinking off; earlier: guard approved for tests only) | [d26-llm-data-agent.md](d26-llm-data-agent.md) |

## Open questions
Things the proposal leaves open. Each becomes a decision file once answered.

1. ~~**Model size**~~: measured in phase 3; answered by [D18](d18-embedding-model-size.md) (provisional).
2. ~~**Chat model:**~~ provisionally answered by [D19](d19-chat-model.md); which LLM explains warnings? Only the embedding model is named.
3. **MariaDB's other uses:** it holds the queue ([D10](d10-mariadb-queue.md)); does it also hold alert
    history, warning records, or the LangGraph checkpoints?
4. **ClickHouse access:** it is a data source but not in the tech stack. The design uses `clickhouse-connect`
    with a read-only account; confirm for the production ClickHouse.
5. **How Zabbix sends events:** the design uses a webhook media type by default
    ([design](../architecture/design.md#interfaces)); confirm.
6. ~~**Checkpoint storage:**~~ provisionally answered by [D20](d20-checkpoint-storage.md); where LangGraph checkpoints (short-term memory) are stored.
7. ~~**Long-term memory hookup:**~~ provisionally answered by [D21](d21-long-term-memory.md); how the chatbot reads and writes its long-term memory in Qdrant
    ([D9](d9-qdrant-long-term-memory.md)): a custom LangGraph store on top of Qdrant, or memory tools in the
    chatbot. What it remembers, and for whom (per user or per system), is also open.
8. ~~**Chat page access and user identity:**~~ provisionally answered by [D22](d22-chat-access.md); who may open the chat page ([D17](d17-email-warnings-web-chat.md)),
    whether it needs a login, and how a user is identified. This decides how long-term memory is scoped per
    user (question 7). It also needs a limit on questions per user and on questions answered at once, since
    the LLM runs on the CPU of the shared production host. Needed before phase 4 Task 4.3.
9. **SMTP relay:** host, port, login, sender address and recipients for warning emails
    ([D17](d17-email-warnings-web-chat.md)). Needed for the real-relay check in phase 2 sign-off.
