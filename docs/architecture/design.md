---
components: []
status: proposed, not built
---
# Design

**Proposed, not built.** The builder's reference for Sentinel Agent. High-level shape:
[overview.md](overview.md). Files to create: [code-layout.md](code-layout.md). Tables:
[../reference/database-schema.md](../reference/database-schema.md). Items marked *(builder's call)* were
chosen during design and can be changed without asking; everything else was decided by the user or the
proposal.

## Intent
Operations staff should learn quickly, in Microsoft Teams, when an application, module or OS on a monitored
system is in a critical state, and later be able to ask a self-hosted chatbot why it happened. Zabbix already
detects most problems; Sentinel Agent turns them into readable, deduplicated warnings, adds checks on
database data that Zabbix does not cover, and keeps incident history for the chatbot.

## Goals
1. Every Zabbix problem and recovery at or above the configured severity reaches the Teams channel once.
2. No alert is lost when a Sentinel Agent service restarts or crashes.
3. Rule checks on ClickHouse data raise the same kind of warning as Zabbix problems.
4. Incident history is stored in Qdrant from phase 3, so the chatbot has context on day one.
5. The chatbot (phase 4) explains a warning from that history, using a self-hosted model.

## Non-goals
- Collecting metrics: Zabbix does that ([D1](../decisions/d1-zabbix-monitoring.md)).
- A web UI or dashboard.
- High availability across hosts; one host is enough.
- Automatic remediation: Sentinel Agent warns and explains, it never acts on monitored systems.

## Anti-goals (failure even if it works)
- Alert floods: one flapping trigger filling the channel. Duplicates and storms are suppressed.
- Writing to Zabbix, ClickHouse or any monitored database.
- Incident data or prompts sent to an outside LLM service.
- Secrets in a Teams message, log line, prompt or Qdrant payload.

## Constraints
- One host, 10.168.50.40: development, testing and production ([D14](../decisions/d14-testbed-development.md)).
  CPU-only, 8 vCPU, 15 GiB RAM, Docker 29.9, Compose v5.6, uv 0.13.15 and Python 3.14.11 installed
  ([testbed host](../operations/testbed-host.md)).
- Python 3.14 ([D8](../decisions/d8-receiver-queue-worker.md)); one package, Docker Compose
  ([D12](../decisions/d12-docker-compose-single-package.md)).
- Phases 1-3 need only outbound HTTPS (to the Teams Workflows webhook); no inbound route from the internet
  ([D11](../decisions/d11-teams-phased-delivery.md)). Phase 4 needs an inbound route for the Teams bot.
- MariaDB holds the queue ([D10](../decisions/d10-mariadb-queue.md)); Qdrant holds incident context and
  long-term chat memory ([D4](../decisions/d4-qdrant.md), [D9](../decisions/d9-qdrant-long-term-memory.md)).

## Approaches considered
| Approach | Trade-off | Outcome |
|---|---|---|
| One package, several entry points, Docker Compose | Same setup in dev and on the host; needs Docker on the host | **Chosen** by the user ([D12](../decisions/d12-docker-compose-single-package.md)) |
| One package under systemd, native installs | No Docker needed; manual upgrades, dev and prod drift | Fallback if Docker is not allowed; code unchanged |
| One repo or image per service | Isolation and separate releases; duplicated config, too heavy for one host | Rejected |

Warnings: one-way Teams Workflows webhook first, interactive Teams bot later (user decision, D11). A
two-way bot from the start was set aside because it needs an inbound public route.

## Phases
| Phase | Delivers | Done when |
|---|---|---|
| 1. Foundations | Code repo, tooling, settings, MariaDB schema, queue library, compose skeleton | The check commands pass; migrations apply to a fresh MariaDB container |
| 2. Zabbix to Teams | Receiver, worker, Zabbix webhook media type, Teams notifier, storm guard, Dockerised test Zabbix ([D15](../decisions/d15-dockerised-test-zabbix.md)) | A problem raised in the test Zabbix and its recovery each appear once in a test Teams channel |
| 3. ClickHouse checks and incident memory | Scheduler, threshold rule files, ClickHouse source, embedding service, Qdrant indexer (incident records only), test ClickHouse in `clickhouse-testenv` ([D16](../decisions/d16-clickhouse-testenv.md)) | A rule breach warns in Teams; every incident is searchable in Qdrant |
| 4. Chatbot | LLM runtime, LangGraph chatbot, Teams bot, checkpointer, long-term memory | A user asks the bot about a warning in Teams and gets an answer grounded in stored context |

Phase 4 is blocked until the network team provides an inbound route and Azure bot registration.

## Components
| Component | Entry point | Phase | Responsibility |
|---|---|---|---|
| Receiver | `sentinel receiver` | 2 | FastAPI. Authenticates, validates, inserts one job, returns 202. No other work. |
| Worker | `sentinel worker --lanes ...` | 2 | Claims jobs, runs the handler for the job type, completes or retries. |
| Scheduler | `sentinel scheduler` | 3 | Enqueues a `clickhouse_check` job for each rule when it is due. Never runs checks itself. |
| Migrations | `sentinel migrate` | 1 | Applies Alembic migrations to MariaDB. |
| Bot | `sentinel bot` | 4 | Teams messaging endpoint; passes messages to the chatbot graph. |
| MariaDB | compose service | 1 | Queue, incidents, notifications. |
| Qdrant | compose service | 3 | `incident_context` and `chat_memory` collections. |
| Embeddings | compose service | 3 | Serves Qwen3-Embedding-4B over HTTP *(builder's call: a separate container, so the Python 3.14 app never loads model libraries; llama.cpp server in embedding mode, since the testbed is CPU-only)*. |
| LLM runtime | compose service | 4 | llama.cpp server with an OpenAI-compatible API ([D6](../decisions/d6-llm-runtime.md)). |

## Job types and lanes
| Job type | Created by | Handler does | Lane |
|---|---|---|---|
| `zabbix_event` | Receiver | Upsert the incident (problem or recovery), apply storm guard, enqueue `notify_teams` | `alerts` |
| `generic_event` | Receiver | Same as above for other components using the `/events` contract | `alerts` |
| `notify_teams` | Worker | Render an Adaptive Card, POST to the Workflows webhook, record the notification | `alerts` |
| `clickhouse_check` | Scheduler | Run the rule's bounded read-only query, compare, open or resolve an incident | `checks` |
| `index_incident` | Worker, after an incident changes | Build the incident text, embed it, upsert into Qdrant | `slow` |

Lanes map to worker processes in compose (`worker-alerts`, `worker-slow`, ...), so embedding or LLM work never
delays a warning.

## Interfaces
**Zabbix to receiver** *(builder's call, closes open question 5 by default: webhook media type)*. A Zabbix
webhook media type (script in `zabbix/`) POSTs JSON to `POST /webhooks/zabbix` with header
`X-Sentinel-Token`. Fields: `event_id`, `problem_event_id` (for a recovery, the problem it closes), `event_value`
(1 problem, 0 recovery), `trigger_id`, `severity`, `host`, `trigger_name`, `item_value`, `event_time`,
`event_url`. The receiver deduplicates on
`zabbix:<event_id>:<event_value>`.

**Other components to receiver.** `POST /events` with `X-Sentinel-Token`, body `source`, `source_event_id`,
`status` (problem/recovery), `severity`, `subject`, `detail`, `occurred_at`. Same validation and dedup rules.

**Responses.** 202 with the job id for a new event; 200 with the existing job id for a duplicate; 401 for a
bad token; 422 for invalid input; 413 above the body size limit.

**Worker to Teams.** POST an Adaptive Card to the Workflows webhook URL (a secret). The card shows severity,
host or subject, trigger, value, time and a link back to Zabbix. A recovery posts a new "Resolved" card;
one-way delivery cannot edit the earlier message.

**App to model services.** Plain HTTP clients: embeddings and LLM through OpenAI-compatible endpoints, so the
llama.cpp and vLLM choice is configuration only.

## Behaviour rules
- **Severity filter:** only events at or above `SENTINEL_MIN_SEVERITY` (default: High) create notifications;
  all events are still stored.
- **Storm guard** *(builder's call)*: if more than `SENTINEL_STORM_LIMIT` notifications (default 10) would go
  out within `SENTINEL_STORM_WINDOW` (default 5 minutes), the rest are held and sent as one digest card at the
  end of the window.
- **Flapping** *(builder's call)*: Zabbix gives a re-fire a new event ID, so incidents also carry a
  `trigger_key` (`zabbix:<trigger_id>`). A problem whose trigger resolved within the storm window reopens
  that incident (`flap_count` + 1) and posts no new card; after the window it opens a new incident.
- **Retries:** exponential backoff from 10 s, doubling to a 10 min cap, `dead` after 8 attempts. Dead jobs
  are counted on `/healthz/queue`.

## Configuration and secrets
- All settings from environment variables via `pydantic-settings`, prefix `SENTINEL_`; `.env.example` (generated from the settings model) lists
  every one with a placeholder. The real `.env` is git-ignored.
- Secrets: receiver tokens, Teams webhook URL, MariaDB and ClickHouse passwords, the Zabbix API token
  (phase 3, read-only user), later the bot's client secret. Never logged; the logger redacts known secret fields.
- ClickHouse uses a read-only account; MariaDB uses an app account limited to the Sentinel schema.

## Self-monitoring *(builder's call)*
`GET /healthz` (process up, database reachable) and `GET /healthz/queue` (pending, processing, dead counts,
oldest pending age). Zabbix polls both with HTTP agent items, so a stuck Sentinel Agent raises a Zabbix
problem like any other system.

## Testing
- Unit tests for pure modules: payload parsing, dedup keys, backoff, storm guard, card rendering, rule
  evaluation.
- Integration tests against a MariaDB container started by the test run: enqueue, claim with
  `SKIP LOCKED` across two workers, lock-timeout recovery, retries, dead state.
- External services are mocked in tests: Teams, Zabbix, ClickHouse, embeddings, LLM. No test touches a real
  system.
- Check commands, run through uv: `uv run ruff format --check`, `uv run ruff check`, `uv run mypy src`,
  `uv run pytest`. Tools run on their defaults: no hand-written `[tool.*]` sections
  ([D13](../decisions/d13-uv-generated-config.md)). All must pass before any merge.

## Python and dependencies
uv manages the Python interpreter and the project ([D13](../decisions/d13-uv-generated-config.md)): uv installs
Python 3.14 itself (`uv python install 3.14`) and the project runs in a virtual environment `.venv` built on
that interpreter (`uv venv --python 3.14`). The system Python 3.9 is never used: uv commands run with
`UV_PYTHON_PREFERENCE=only-managed`, and `.python-version` pins 3.14. Configuration files
are produced by the tool that owns them, never written by hand.

## Where the work runs
All development and testing happen on the testbed 10.168.50.40 ([D14](../decisions/d14-testbed-development.md));
the KB machine holds only the KB. The host check is done ([testbed host](../operations/testbed-host.md)); uv, Python
3.14 and `.venv` are in place; phase 1 confirms MariaDB `SKIP LOCKED` in the first container run. External systems are mocked in
unit and integration tests; acceptance runs against the test Zabbix (D15) and a test Teams channel. The
embedding model is sized in phase 3 by measuring RAM use (open question 1); indexing code is built against a
mock first.

## Deployment
- `compose.yaml` with profiles per phase (`core`, `checks`, `chat`) plus `zabbix-test`; named volumes for MariaDB and Qdrant
  data. The app image is built from the repo's `Dockerfile` on `python:3.14-slim`.
- Images are built on the testbed from the git checkout; no registry. A release is a tagged commit, rebuilt
  and restarted with Compose.
- MariaDB runs as the `mariadb:12.3` compose service; the host has no MariaDB of its own.
- Profile `zabbix-test` runs the test Zabbix (D15); it is stopped when not testing, since the same host runs
  production.

## Left to the builder
Library versions, internal module boundaries below the layout in [code-layout.md](code-layout.md), log
format details, card styling, and exact rule-file syntax, within the rules above.
