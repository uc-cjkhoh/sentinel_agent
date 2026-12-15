---
components: []
status: proposed, not built
---
# Code layout

**Proposed, not built.** Folders and files to create in the code repository
`sentinel_agent_codebase/` on the testbed 10.168.50.40 ([D14](../decisions/d14-testbed-development.md)), with the phase that creates each. Once a phase is
built, the real tree moves to `CLAUDE.md` section 6 and this file is trimmed. Design rules:
[design.md](design.md).

## Repository root
| Path | Phase | Purpose |
|---|---|---|
| `pyproject.toml` | 1 | **Generated** by `uv init --package --python 3.14`; dependencies only ever changed with `uv add` / `uv remove` ([D13](../decisions/d13-uv-generated-config.md)) |
| `.venv/` | 1 | **Created** by `uv venv --python 3.14` with uv-managed CPython 3.14.11 (done); git-ignored |
| `.python-version` | 1 | **Generated** by `uv init` / `uv python pin 3.14` |
| `uv.lock` | 1 | **Generated** by `uv add` / `uv lock`; never edited |
| `README.md` | 1 | **Generated** by `uv init`, then filled with a pointer to the KB and quickstart commands |
| `.gitignore` | 1 | From `uv init` if it creates one (*unverified*), else written; adds `.env` |
| `.env.example` | 1 | **Generated** by `uv run sentinel settings --example`, from the settings model |
| `Dockerfile` | 1 | One app image following uv's Docker guide: uv binary copied from `ghcr.io/astral-sh/uv:<pinned>`, `uv sync --frozen --no-install-project` then `uv sync --locked` |
| `compose.yaml` | 1 | Services and profiles `core`, `checks`, `chat`; profile `zabbix-test` added in phase 2 |
| `compose.dev.yaml` | 1 | Dev overrides: ports on localhost, source mount |
| `.dockerignore` | 1 | Keeps `.venv`, `.env` and caches out of the image |
| `alembic.ini`, `migrations/env.py`, `migrations/script.py.mako` | 1 | **Generated** by `uv run alembic init migrations`; `env.py` then edited to read the URL from settings and use `sentinel.db.tables` |
| `migrations/versions/0001_queue_incidents.py` | 1 | `jobs`, `incidents`, `notifications` tables |
| `zabbix/sentinel_webhook.js` | 2 | Zabbix webhook media type script |
| `zabbix/media_type_sentinel.yaml` | 2 | Media type export to import into Zabbix |
| `zabbix/setup_test_zabbix.py` | 2 | Imports the media type, creates the test user, action and a trigger-on-demand item through the Zabbix API (D15) |
| `config/rules/example.yaml` | 3 | Example threshold rule for ClickHouse |
| `clickhouse/setup_test_clickhouse.sh` | 3 | Starts a `clickhouse-testenv` container, installs ClickHouse from the official RPM repo, creates the read-only user and test table (D16) |

## Package `src/sentinel/`
| Path | Phase | Purpose |
|---|---|---|
| `__init__.py` | 1 | Version |
| `cli.py` | 1 | Subcommands: `receiver`, `worker`, `scheduler`, `migrate`, `bot`, `settings --example` |
| `settings.py` | 1 | `pydantic-settings` model for all `SENTINEL_*` variables |
| `log.py` | 1 | JSON logging with secret redaction |
| `db/engine.py` | 1 | SQLAlchemy engine and session helpers |
| `db/tables.py` | 1 | Table definitions (SQLAlchemy Core) |
| `queue/repository.py` | 1 | `enqueue`, `claim`, `complete`, `fail`, `reap_expired`, `stats` |
| `queue/backoff.py` | 1 | Pure retry-delay function |
| `receiver/app.py` | 2 | FastAPI app factory, body size limit |
| `receiver/auth.py` | 2 | Token check (constant-time compare) per source |
| `receiver/schemas.py` | 2 | Pydantic models for the Zabbix and generic event contracts |
| `receiver/routes_events.py` | 2 | `POST /webhooks/zabbix`, `POST /events` |
| `receiver/routes_health.py` | 2 | `GET /healthz`, `GET /healthz/queue` |
| `worker/main.py` | 2 | Claim loop, graceful shutdown, periodic `reap_expired` |
| `worker/registry.py` | 2 | Job type to handler and lane mapping |
| `handlers/zabbix_event.py` | 2 | Incident upsert, severity filter, enqueue notification |
| `handlers/generic_event.py` | 2 | Same for `/events` |
| `handlers/notify_teams.py` | 2 | Send card, record notification |
| `incidents/repository.py` | 2 | Incident upsert and lookup |
| `incidents/storm_guard.py` | 2 | Pure storm and flapping decisions |
| `notify/cards.py` | 2 | Pure Adaptive Card rendering |
| `notify/teams_workflow.py` | 2 | HTTP client for the Workflows webhook |
| `scheduler/main.py` | 3 | Due-rule loop that enqueues `clickhouse_check` |
| `rules/loader.py` | 3 | Load and validate rule files |
| `rules/evaluate.py` | 3 | Pure threshold comparison |
| `sources/clickhouse.py` | 3 | Read-only client with row limit and timeout |
| `sources/zabbix_api.py` | 3 | Read-only Zabbix API client for incident context (recent item history) |
| `handlers/clickhouse_check.py` | 3 | Run rule, open or resolve incident |
| `handlers/index_incident.py` | 3 | Build text, embed, upsert to Qdrant |
| `embeddings/client.py` | 3 | HTTP client for the embedding service |
| `vectorstore/qdrant.py` | 3 | Collection setup and upsert or search |
| `llm/client.py` | 4 | OpenAI-compatible client for the llama.cpp server |
| `chatbot/graph.py` | 4 | LangGraph graph: retrieve, answer, remember |
| `chatbot/retrieval.py` | 4 | Search `incident_context` |
| `chatbot/memory.py` | 4 | Read and write `chat_memory` in Qdrant |
| `chatbot/checkpointer.py` | 4 | Checkpointer setup (backend per open question 6) |
| `bot/app.py` | 4 | Teams messaging endpoint |
| `bot/auth.py` | 4 | Verify Microsoft's token on each request |

## Tests `tests/`
| Path | Phase | Covers |
|---|---|---|
| `conftest.py` | 1 | Settings override, MariaDB container fixture |
| `unit/test_backoff.py` | 1 | Retry delays and cap |
| `integration/test_queue.py` | 1 | Enqueue, two-worker claim, lock timeout, retry, dead |
| `fixtures/zabbix_problem.json`, `zabbix_recovery.json` | 2 | Sample payloads |
| `unit/test_schemas.py` | 2 | Payload validation and dedup keys |
| `unit/test_storm_guard.py` | 2 | Storm and flapping rules |
| `unit/test_cards.py` | 2 | Card content, no secrets |
| `integration/test_receiver.py` | 2 | Auth, 202/200/401/422/413, one row per event |
| `integration/test_alert_flow.py` | 2 | Event to job to incident to mocked Teams call |
| `unit/test_rules.py` | 3 | Rule loading and evaluation |
| `integration/test_checks_flow.py` | 3 | Mocked ClickHouse breach to incident and card |
| `integration/test_indexing.py` | 3 | Mocked embedding to Qdrant upsert |
| `integration/test_chatbot.py` | 4 | Mocked LLM, retrieval, memory write |
