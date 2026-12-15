---
components: []
status: phases 0-2 built; phases 3-4 planned
---
# Code layout

**Phases 0-2 are built**; their files are in the code repo's `README.md` (summary in `CLAUDE.md` section 6). This file lists only the files still to
create in the code repository `sentinel_agent_codebase/` on the testbed 10.168.50.40
([D14](../decisions/d14-testbed-development.md)), with the phase that creates each. When a phase is built, its
rows move to `CLAUDE.md` section 6. Design rules: [design.md](design.md).

## Repository root
| Path | Phase | Purpose |
|---|---|---|
| `config/rules/example.yaml` | 3 | Example threshold rule for ClickHouse |
| `clickhouse/setup_test_clickhouse.sh` | 3 | Starts a `clickhouse-testenv` container, installs ClickHouse from the official RPM repo, creates the read-only user and test table (D16) |

## Package `src/sentinel/`
| Path | Phase | Purpose |
|---|---|---|
| `cli.py` | 3-4 | Has `settings --example`, `migrate`, `receiver`, `worker`; adds `scheduler` (3), `web` (4) |
| `scheduler/main.py` | 3 | Loop that queues `clickhouse_check` when a rule is due |
| `rules/loader.py` | 3 | Load and check rule files |
| `rules/evaluate.py` | 3 | Threshold comparison (no outside calls) |
| `sources/clickhouse.py` | 3 | Read-only client with row limit and timeout |
| `sources/zabbix_api.py` | 3 | Read-only Zabbix API client for incident context (recent item history) |
| `handlers/clickhouse_check.py` | 3 | Run the rule, open or close the incident |
| `handlers/index_incident.py` | 3 | Build text, turn it into a vector, save it in Qdrant |
| `embeddings/client.py` | 3 | HTTP client for the embedding service |
| `vectorstore/qdrant.py` | 3 | Set up collections, save and search |
| `llm/client.py` | 4 | OpenAI-compatible client for the llama.cpp server |
| `chatbot/graph.py` | 4 | LangGraph graph: retrieve, answer, remember |
| `chatbot/retrieval.py` | 4 | Search `incident_context` |
| `chatbot/memory.py` | 4 | Read and write `chat_memory` in Qdrant |
| `chatbot/checkpointer.py` | 4 | Checkpointer setup (storage per open question 6) |
| `web/app.py` | 4 | FastAPI app: `GET /` chat page, `POST /api/chat` |
| `web/static/chat.html` | 4 | The chat page: plain HTML and a little JavaScript, answers shown as text |

## Tests `tests/`
| Path | Phase | Covers |
|---|---|---|
| `unit/test_rules.py` | 3 | Rule loading and evaluation |
| `integration/test_checks_flow.py` | 3 | Fake ClickHouse breach to incident and email |
| `integration/test_indexing.py` | 3 | Fake embedding to saved Qdrant point |
| `integration/test_chatbot.py` | 4 | Fake LLM, look-up, memory write |
| `integration/test_web.py` | 4 | Chat endpoint input checks, answer returned as text |
