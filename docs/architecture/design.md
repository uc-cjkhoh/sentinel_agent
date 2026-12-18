---
components: []
status: built (phases 1-4)
---
# Design

**All phases built (receiver, worker, emails, incident memory, chatbot page, data_em anomalies).** The reference for whoever builds Sentinel Agent. Big picture:
[overview.md](overview.md). Files to create: [code-layout.md](code-layout.md). Tables:
[../reference/database-schema.md](../reference/database-schema.md). Items marked *(builder's call)* were
chosen while designing and can be changed without asking. Everything else was decided by the user or comes
from the proposal.

## Purpose
Operations staff should find out quickly, by email, when an application, module or server is in a
critical state, and can ask a chatbot running on our own server why it happened. Zabbix
already finds most problems. Sentinel Agent turns them into clear warnings with no repeats, adds checks on
database data that Zabbix does not cover, and keeps a history of incidents for the chatbot.

## Goals
1. Every Zabbix problem and recovery at or above the set severity reaches the recipients by email once (in a rare
   crash, twice; see the at-least-once note under Behaviour rules).
2. No alert is lost when a Sentinel Agent service restarts or crashes.
3. Each new batch day of `roam353_report_celcom.data_em` in ClickHouse is checked against the product's own
   threshold rules; anomalies are stored, sent as one summary email per day, and answerable on the chat page
   ([D24](../decisions/d24-data-em-anomalies.md)).
4. Incident history is stored in Qdrant from phase 3, so the chatbot has context on day one.
5. The chatbot (phase 4) explains a warning from that history, using a model on our own server.

## Non-goals
- Collecting metrics: Zabbix does that ([D1](../decisions/d1-zabbix-monitoring.md)).
- A dashboard. The only web page is the phase 4 chat page ([D17](../decisions/d17-email-warnings-web-chat.md)).
- Running on several hosts for failover; one host is enough.
- Fixing problems automatically: Sentinel Agent warns and explains, and never changes monitored systems.

## Must not happen (a failure even if everything else works)
- Alert floods, such as one trigger that keeps firing and clearing filling the inbox. Repeats and bursts
  are held back.
- Writing to Zabbix, ClickHouse or any monitored database.
- Incident data or prompts sent to an outside AI service.
- Secrets in an email, chat answer, log line, prompt or Qdrant payload.

## Constraints
- One host, 10.168.50.40: development, testing and production ([D14](../decisions/d14-testbed-development.md)).
  No GPU, 8 vCPU, 15 GiB RAM, Docker 29.9, Compose v5.6, uv 0.13.15 and Python 3.14.11 installed
  ([testbed host](../operations/testbed-host.md)).
- Python 3.14 ([D8](../decisions/d8-receiver-queue-worker.md)); one package, Docker Compose
  ([D12](../decisions/d12-docker-compose-single-package.md)).
- No inbound route from the internet in any phase ([D17](../decisions/d17-email-warnings-web-chat.md)).
  Phases 2-3 need outbound SMTP to the company relay (*unverified*); the phase 4 chat page is served on the
  testbed's own network.
- MariaDB holds the queue ([D10](../decisions/d10-mariadb-queue.md)); Qdrant holds incident context and
  long-term chat memory ([D4](../decisions/d4-qdrant.md), [D9](../decisions/d9-qdrant-long-term-memory.md)).

## Options considered
| Option | Pros and cons | Result |
|---|---|---|
| One package, several entry points, Docker Compose | Same setup in dev and on the host; needs Docker on the host | **Chosen** by the user ([D12](../decisions/d12-docker-compose-single-package.md)) |
| One package under systemd, installed directly | No Docker needed; upgrades by hand, dev and prod drift apart | Backup plan if Docker is not allowed; code stays the same |
| One repo or image per service | Parts kept apart and released separately; repeated config, too heavy for one host | Rejected |

Warnings by email and a small web chat page (user decision, D17). Microsoft Teams (D11, superseded) was
dropped because its chatbot needed a route in from the internet, Azure registrations and a Teams admin.

## Phases
| Phase | Builds | Done when |
|---|---|---|
| 1. Foundations | Code repo, tools, settings, MariaDB tables, queue code, basic compose file | The check commands pass; migrations apply to a fresh MariaDB container |
| 2. Zabbix to email | Receiver, worker, Zabbix webhook media type, email notifier, storm guard, Dockerised test Zabbix ([D15](../decisions/d15-dockerised-test-zabbix.md)), Mailpit test mailbox | A problem raised in the test Zabbix and its recovery each arrive once as an email in the test mailbox |
| 3. Incident memory | Embedding service, Qdrant indexer (incident records). Its ClickHouse threshold checks were replaced by phase 5 | Every incident is searchable in Qdrant |
| 4. Chatbot | LLM runtime, LangGraph chatbot, web chat page, checkpointer, long-term memory | A user asks about a warning on the chat page and gets an answer based on the stored history |
| 5. data_em anomalies ([D24](../decisions/d24-data-em-anomalies.md)) | Batch discovery, ClickHouse cluster source, threshold rules from `thresholds`, hourly aggregates and anomalies in MariaDB, `data_insights` in Qdrant, summary email, chatbot DATA records | The 8 test days are processed, their anomalies emailed and answered about on the chat page |

Phase 4 was built with a provisional answer to open question 8 ([D22](../decisions/d22-chat-access.md)):
the page is reachable on the testbed only, behind a shared token.

## Parts
| Part | Command | Phase | Job |
|---|---|---|---|
| Receiver | `sentinel receiver` | 2 | FastAPI. Checks the token and the input, adds one job, returns 202. Nothing else. |
| Worker | `sentinel worker --lanes ...` | 2 | Takes jobs, runs the handler for the job type, marks them done or retries. |
| Scheduler | `sentinel scheduler` | 5 | Polls ClickHouse `system.parts` and adds an `em_day` job for each new or changed batch day once it has settled. Never runs checks itself. |
| Migrations | `sentinel migrate` | 1 | Applies Alembic database migrations to MariaDB. |
| Web | `sentinel web` | 4 | Serves the chat page and its chat endpoint, and passes each question to the chatbot. Separate from the receiver. |
| MariaDB | compose service | 1 | Queue, incidents, notifications. |
| Qdrant | compose service | 3 | `incident_context` and `chat_memory` collections. |
| Embeddings | compose service | 3 | Serves Qwen3-Embedding-4B (Q4_K_M, [D18](../decisions/d18-embedding-model-size.md)) over HTTP *(builder's call: its own container, so the Python 3.14 app never loads model libraries; llama.cpp server in embedding mode, since the testbed has no GPU)*. |
| LLM runtime | compose service | 4 | llama.cpp server with an OpenAI-compatible API ([D6](../decisions/d6-llm-runtime.md)). |

## Job types and lanes
| Job type | Created by | Handler does | Lane |
|---|---|---|---|
| `zabbix_event` | Receiver | Create or update the incident (problem or recovery), queue `notify_email` | `alerts` |
| `generic_event` | Receiver | Same as above for other components using the `/events` contract | `alerts` |
| `notify_email` | Worker | Apply the storm guard, build the email, send it through SMTP, record it | `alerts` |
| `notify_digest` | Worker, when the storm guard holds an email | At the end of the window, send one summary email of the held ones | `alerts` |
| `em_day` | Scheduler | Aggregate one `data_em` day per hour (read-only), store it, evaluate the threshold rules, record anomalies, queue the two jobs below | `checks` |
| `index_em_day` | Worker, after `em_day` | Embed the table cards into `data_insights` once and delete any day or anomaly point left for the day (D26, since 2026-12-18; before, it embedded the day summary and anomalies too) | `slow` |
| `em_day_mail` | Worker, after `em_day` | One summary email for the day, if it has anomalies | `alerts` |
| `index_incident` | Worker, after an incident changes | Build the incident text, turn it into a vector, save it in Qdrant | `slow` |

Each lane has its own worker process in compose (`worker-alerts`, `worker-slow`, ...), so embedding or LLM work
never holds up a warning.

## Interfaces
**Zabbix to receiver** *(builder's call; the default answer to open question 5: a webhook media type)*. A Zabbix
webhook media type (script in `zabbix/`) POSTs JSON to `POST /webhooks/zabbix` with header
`X-Sentinel-Token`. Fields: `event_id`, `problem_event_id` (for a recovery, the problem it closes), `event_value`
(1 problem, 0 recovery), `trigger_id`, `severity`, `host`, `trigger_name`, `item_value`, `event_time`,
`event_url`. The receiver drops repeats using the key
`zabbix:<event_id>:<event_value>`. In a recovery message Zabbix puts the problem's ID in `{EVENT.ID}` and the
recovery's in `{EVENT.RECOVERY.ID}` (seen on Zabbix 7.0.32); the script treats an unresolved `{...}` macro as
absent, so a resolved recovery ID marks a recovery. It shortens `host`, `trigger_name` and `item_value` to the
receiver's limits (255, 512, 1024), since a 422 would lose the event. Setup: `uv run python
zabbix/setup_test_zabbix.py` (idempotent); the exported media type `zabbix/media_type_sentinel.yaml` holds
`<SENTINEL_ZABBIX_TOKEN>` in place of the token. The media type needs a message template per event kind, or
Zabbix refuses to send ("No message defined for media type").

Field limits: Zabbix IDs are 1-20 digits; `/events` `source` matches `^[a-z0-9_-]{1,32}$`, `source_event_id`
and `subject` are at most 200 characters, so every key fits its 255-character column.

**Other components to receiver.** `POST /events` with `X-Sentinel-Token`, body `source`, `source_event_id`,
`status` (problem/recovery), `severity`, `subject`, `detail`, `occurred_at`. Same checks and the same repeat rule.

**Responses.** 202 with the job id for a new event; 200 with the existing job id for a duplicate; 401 for a
bad token; 422 for invalid input; 413 above the body size limit.

**Worker to email** *(builder's call on format)*. Send through the SMTP relay (`smtplib` from the standard
library, STARTTLS when the relay offers it) to `SENTINEL_MAIL_TO`. Subject `[Sentinel] <SEVERITY> <host or
subject>: <trigger>`; plain-text body only (no HTML) showing severity, host or subject, trigger, value,
time in UTC and a link back to Zabbix. The `Message-ID` is fixed per incident and kind, and a "Resolved"
email is a reply to the problem email (`In-Reply-To`, `References`), so mail clients group them.

**User to chat page** (phase 4). `sentinel web` serves `GET /` (one HTML page with a little plain
JavaScript, external `chat.js` and `chat.css` under a strict CSP; laid out like a ChatGPT page: a left
sidebar with New chat and this chat's questions, the chat model's name at the top of the chat, a right
"Process route" sidebar) and `POST /api/chat/stream` (`{conversation_id, user, question}` in; out, one JSON
event per line: each route step as it finishes, a `running` event before the chat model is called, then
`{answer, incident_ids, anomaly_ids, route}`; `route` lists the steps the question went through with the
relationship each crosses (R19-R23 in topology.md), input, output and timing, shown live in the sidebar).
With `SENTINEL_CHAT_SHOW_PROMPT` (default on, [D25](../decisions/d25-chat-route-full-texts.md)) the live
step events also carry the full texts each step read or sent, every message of the prompt included.
`POST /api/chat` gives the same reply as one JSON object at the end, and `GET /api/info` names the chat model
(from `llm`'s `/v1/models`). The token header, body size, question
(plain text, 1-2000 characters), busy lock and per-user rate limit are checked before the question reaches the
prompt; the page shows the answer with `textContent`, never as HTML. Access and user identity:
[D22](../decisions/d22-chat-access.md) (provisional).

**App to model services.** Plain HTTP calls to OpenAI-compatible endpoints for embeddings and the LLM, so
swapping llama.cpp for vLLM later is only a settings change.

## Behaviour rules
- **Severity filter:** only events at or above `SENTINEL_MIN_SEVERITY` (default: High) send an email; all events
  are still stored.
- **Storm guard** *(builder's call)*: at most `SENTINEL_STORM_LIMIT` emails (default 10) go out within any
  `SENTINEL_STORM_WINDOW_S` (default 300 s); the rest are held and sent as one summary email. Windows are fixed
  time slots (epoch seconds divided by the window); every hold in a slot shares one `notify_digest` job (dedup
  key `digest:<slot end>`, due at the slot end). Rows sent inside a digest are marked with `digest_job_id` and
  are not counted again; the digest itself counts as one email. A hold whose slot digest already ran or died
  queues a fresh digest due at once, so no held email is left behind.
- **One email of each kind per incident:** `notify_email` jobs carry the dedup key
  `notify:<incident id>:<problem|resolved>`, so however often an incident flaps it sends at most one problem and
  one resolved email. A resolved email is queued only when a problem email was queued for that incident.
- **Flapping** (a trigger that keeps firing and clearing) *(builder's call)*: Zabbix gives each new firing a
  new event ID, so incidents also carry a `trigger_key` (`zabbix:<trigger_id>`). A problem whose trigger resolved within the storm window reopens
  that incident (`flap_count` + 1) and sends no new email; after the window it opens a new incident. The
  reopened incident adds the new event ID to `detail.event_ids`, so that event's recovery finds it.
- **Recovery with no incident** (Sentinel was down, the problem was filtered out, or the problem job is still
  waiting for a retry): a resolved placeholder incident is recorded (`detail.recovery_only = true`) and no email
  is sent. If the problem job runs later, it is a repeat and does nothing.
- **data_em batches:** a day is queued once its row count has not changed for `SENTINEL_BATCH_SETTLE_S`
  (1800 s); a reload queues it again and re-checks the next day; days present on the first poll send no email
  unless `SENTINEL_BATCH_EMAIL_BACKFILL`. Every query passes parameters and, unless the account is itself
  read-only, `readonly=1` with limits. Details: [metrics-monitoring.md](../concepts/metrics-monitoring.md#data_em-anomalies)
  and [D24](../decisions/d24-data-em-anomalies.md).
- **Incident memory:** every incident change queues `index_incident` on lane `slow`. Details:
  [ai-chatbot.md](../concepts/ai-chatbot.md#incident-memory-built).
- **Chatbot:** questions, notes, prompts and limits as in [ai-chatbot.md](../concepts/ai-chatbot.md#how-a-question-is-answered-built);
  access as in [D22](../decisions/d22-chat-access.md). Exactly one `web` process.
- **Known limit from the phase 3 review** *(not fixed)*: with more than one `slow` worker, two index jobs for
  one incident can land out of order (run exactly one `worker-slow`).
- **One `alerts` worker** *(builder's call)*: the storm count and a flap reopen are read-then-write without a
  lock, so compose runs exactly one `worker-alerts`. Scaling it out needs a lock first.
- **Retries:** wait 10 s, then double the wait each time up to 10 minutes; `dead` after 8 tries. A try is
  counted when a worker takes the job, so a job whose worker keeps dying also ends `dead`. Dead jobs are
  counted on `/healthz/queue`.
- **At-least-once delivery:** SMTP has no way to drop repeats. If the worker crashes after sending an email
  but before recording it, that one email can be sent again. A lost warning is worse than a repeat, so this
  is accepted.

## Configuration and secrets
- All settings come from environment variables through `pydantic-settings`, prefix `SENTINEL_`.
  `.env.example` (generated from the settings code) lists each one with a placeholder. Git ignores the real
  `.env`.
- Secrets: receiver tokens, the SMTP password (if the relay needs a login), MariaDB and ClickHouse passwords,
  the Zabbix API token (phase 3, read-only user). Never logged; the logger hides known secret fields.
- ClickHouse should use a read-only account (until one exists, the app sends `readonly=1` with every query);
  MariaDB uses an app account that can only reach the Sentinel database.

## Watching Sentinel Agent itself *(builder's call)*
`GET /healthz` (process running, database reachable) and `GET /healthz/queue` (pending, processing, dead counts,
oldest pending age). Zabbix polls both with HTTP agent items, so a stuck Sentinel Agent shows up as a
Zabbix problem like any other system.

## Testing
- Unit tests for code with no outside calls: reading payloads, repeat keys, retry waits, storm guard, email
  building, threshold rules, data_em roll-up and rule evaluation, texts, dates in questions.
- Integration tests against the compose MariaDB container: adding jobs, two workers taking jobs with
  `SKIP LOCKED`, recovery after a lock times out, retries, the dead state.
- Tests use fakes for SMTP, Zabbix, ClickHouse, embeddings and the LLM. No test touches a real system.
- Check commands, run through uv: `uv run ruff format --check`, `uv run ruff check`, `uv run mypy src`,
  `uv run pytest`. Tools run on their default settings: no hand-written `[tool.*]` sections
  ([D13](../decisions/d13-uv-generated-config.md)). All must pass before any merge.

## Python and dependencies
uv manages the Python interpreter and the project ([D13](../decisions/d13-uv-generated-config.md)): uv installs
Python 3.14 itself (`uv python install 3.14`) and the project runs in a virtual environment `.venv` built on
that interpreter (`uv venv --python 3.14`). The system Python 3.9 is never used: uv commands run with
`UV_PYTHON_PREFERENCE=only-managed`, and `.python-version` pins 3.14. Config files
are made by the tool that owns them, never written by hand.

## Where the work runs
All development and testing happen on the testbed 10.168.50.40 ([D14](../decisions/d14-testbed-development.md));
the KB machine holds only the KB. The host check is done ([testbed host](../operations/testbed-host.md)); uv, Python
3.14 and `.venv` are in place; MariaDB `SKIP LOCKED` is confirmed (phase 1). Unit and integration tests
use fakes for outside systems; acceptance runs against the test Zabbix (D15) and the Mailpit test mailbox. The
embedding model size is picked in phase 3 by measuring RAM use (open question 1); the indexing code is built
against a fake first.

## Deployment
- `compose.yaml` with profiles per phase (`core`, `checks`, `chat`) plus `zabbix-test` and `mail-test`; named volumes for MariaDB and Qdrant
  data. The app image is built from the repo's `Dockerfile` on `python:3.14-slim`.
- Images are built on the testbed from the git checkout; no registry. A release is a tagged commit, rebuilt
  and restarted with Compose.
- MariaDB runs as the `mariadb:12.3` compose service; the host has no MariaDB of its own.
- Profile `zabbix-test` runs the test Zabbix (D15); profile `mail-test` runs Mailpit, which catches mail
  and shows it on `0.0.0.0:8025` (`axllent/mailpit:v1.35.1`; API `GET /api/v1/messages`). Stop both when not testing, because the same host runs
  production.

## Left to the builder
Library versions, how modules split below the layout in [code-layout.md](code-layout.md), log format, email
style and chat page look, as long as the rules above hold.
