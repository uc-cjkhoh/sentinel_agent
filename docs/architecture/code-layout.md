---
components: []
status: proposed, not built
---
# Code layout

**Planned, not built.** Folders and files to create in the code repository
`sentinel_agent_codebase/` on the testbed 10.168.50.40 ([D14](../decisions/d14-testbed-development.md)), with the phase that creates each. Once a phase is
built, the real tree moves to `CLAUDE.md` section 6 and this file gets shorter. Design rules:
[design.md](design.md).

## Repository root
| Path | Phase | Purpose |
|---|---|---|
| `pyproject.toml` | 1 | **Generated** by `uv init --package --python 3.14`; dependencies only ever changed with `uv add` / `uv remove` ([D13](../decisions/d13-uv-generated-config.md)) |
| `.venv/` | 1 | **Created** by `uv venv --python 3.14` with uv-managed CPython 3.14.11 (done); git-ignored |
| `.python-version` | 1 | **Generated** by `uv init` / `uv python pin 3.14` |
| `uv.lock` | 1 | **Generated** by `uv add` / `uv lock`; never edited |
| `README.md` | 1 | **Generated** by `uv init`, then filled with a link to the KB and quick-start commands |
| `.gitignore` | 1 | From `uv init` if it makes one (*unverified*), otherwise written; must list `.env` |
| `.env.example` | 1 | **Generated** by `uv run sentinel settings --example`, from the settings code |
| `Dockerfile` | 1 | One app image following uv's Docker guide: uv binary copied from `ghcr.io/astral-sh/uv:<pinned>`, `uv sync --frozen --no-install-project` then `uv sync --locked` |
| `compose.yaml` | 1 | Services and profiles `core`, `checks`, `chat`; profiles `zabbix-test` and `mail-test` (Mailpit) added in phase 2 |
| `compose.dev.yaml` | 1 | Dev-only changes: ports on localhost only, source folder mounted |
| `.dockerignore` | 1 | Keeps `.venv`, `.env` and caches out of the image |
| `alembic.ini`, `migrations/env.py`, `migrations/script.py.mako` | 1 | **Generated** by `uv run alembic init migrations`; `env.py` then edited to read the database URL from settings and use `sentinel.db.tables` |
| `migrations/versions/0001_queue_incidents.py` | 1 | `jobs`, `incidents`, `notifications` tables |
| `zabbix/sentinel_webhook.js` | 2 | Zabbix webhook media type script |
| `zabbix/media_type_sentinel.yaml` | 2 | Exported media type, for importing into another Zabbix |
| `zabbix/setup_test_zabbix.py` | 2 | Through the Zabbix API: imports the media type, creates the test user, the action, an item you can trigger by hand, and the health checks on Sentinel Agent (D15) |
| `config/rules/example.yaml` | 3 | Example threshold rule for ClickHouse |
| `clickhouse/setup_test_clickhouse.sh` | 3 | Starts a `clickhouse-testenv` container, installs ClickHouse from the official RPM repo, creates the read-only user and test table (D16) |

## Package `src/sentinel/`
| Path | Phase | Purpose |
|---|---|---|
| `__init__.py` | 1 | Version |
| `cli.py` | 1 | Subcommands: `receiver`, `worker`, `scheduler`, `migrate`, `web`, `settings --example` |
| `settings.py` | 1 | `pydantic-settings` model for all `SENTINEL_*` variables |
| `log.py` | 1 | JSON logging that hides secrets |
| `db/engine.py` | 1 | SQLAlchemy engine and session helpers |
| `db/tables.py` | 1 | Table definitions (SQLAlchemy Core) |
| `queue/repository.py` | 1 | `enqueue`, `claim`, `complete`, `fail`, `reap_expired`, `stats` |
| `queue/backoff.py` | 1 | Retry-wait function (no outside calls) |
| `receiver/app.py` | 2 | Builds the FastAPI app; body size limit |
| `receiver/auth.py` | 2 | Token check per source (timing-safe compare) |
| `receiver/schemas.py` | 2 | Pydantic models for the Zabbix and generic event formats |
| `receiver/routes_events.py` | 2 | `POST /webhooks/zabbix`, `POST /events` |
| `receiver/routes_health.py` | 2 | `GET /healthz`, `GET /healthz/queue` |
| `worker/main.py` | 2 | Job loop, clean shutdown, regular `reap_expired` and `purge` |
| `worker/registry.py` | 2 | Job type to handler and lane mapping |
| `handlers/zabbix_event.py` | 2 | Create or update the incident, severity filter, queue the email |
| `handlers/generic_event.py` | 2 | Same for `/events` |
| `handlers/notify_email.py` | 2 | Storm guard, send the email, record it; also the `notify_digest` handler |
| `incidents/repository.py` | 2 | Save and look up incidents |
| `incidents/storm_guard.py` | 2 | Storm and flapping decisions (no outside calls) |
| `notify/messages.py` | 2 | Builds warning and digest emails: subject, plain-text body, `Message-ID`, reply headers (no outside calls) |
| `notify/smtp_mail.py` | 2 | Sends an email through the SMTP relay (standard-library `smtplib`) |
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
| `conftest.py` | 1 | Test settings, test database fixture |
| `unit/test_backoff.py` | 1 | Retry delays and cap |
| `integration/test_queue.py` | 1 | Add job, two workers taking jobs, lock timeout, retry, dead |
| `fixtures/zabbix_problem.json`, `zabbix_recovery.json` | 2 | Sample payloads |
| `unit/test_schemas.py` | 2 | Payload checks and repeat keys |
| `unit/test_storm_guard.py` | 2 | Storm and flapping rules |
| `unit/test_messages.py` | 2 | Email content, reply headers, no secrets |
| `integration/test_receiver.py` | 2 | Auth, 202/200/401/422/413, one row per event |
| `integration/test_alert_flow.py` | 2 | Event to job to incident to a fake SMTP send |
| `unit/test_rules.py` | 3 | Rule loading and evaluation |
| `integration/test_checks_flow.py` | 3 | Fake ClickHouse breach to incident and email |
| `integration/test_indexing.py` | 3 | Fake embedding to saved Qdrant point |
| `integration/test_chatbot.py` | 4 | Fake LLM, look-up, memory write |
| `integration/test_web.py` | 4 | Chat endpoint input checks, answer returned as text |
