# Sentinel Agent: agent index

## 1. Read first
1. [README.md](README.md), then [docs/architecture/overview.md](docs/architecture/overview.md), then the doc
   for the area you work on. Update that doc in the same change ([conventions][kbconv]).
2. General agent rules: always load `core/` from the general KB at
   `/unified/user/cj/general_kb/agent-behavior/` (start at its `README.md`). If they disagree, this project's docs
   win for this project ([precedence][prec]).
3. Project type: none of the general KB's types fits (almost no UI, not a pipeline known only from a deployed
   file, and there is no AI type). Use `core/` only, and drop the UI parts as `procedures/adapt-to-project-type.md`
   says for "No UI". The one exception is the phase 4 chat page ([D17](docs/decisions/d17-email-warnings-web-chat.md)):
   when building it, also load `project-types/web-development/` files `server-and-data.md`,
   `auth-and-sessions.md` and `frontend-rules.md`.

[kbconv]: /unified/user/cj/general_kb/agent-behavior/kb/conventions.md
[prec]: /unified/user/cj/general_kb/agent-behavior/core/precedence.md

## 2. Where the code is
- Code root: `sentinel_agent_codebase/` on the testbed 10.168.50.40, where all development and testing
  happen ([D14](docs/decisions/d14-testbed-development.md)). Phases 0-6 are built and merged into `main`, tag `v0.7.0` (local git, no remote;
  phase 5 is [D24](docs/decisions/d24-data-em-anomalies.md), phase 6 [D26](docs/decisions/d26-llm-data-agent.md)); new files are planned in
  [docs/architecture/code-layout.md](docs/architecture/code-layout.md).
- This machine holds only the KB: never create code, environments or containers here.
- This KB (`/unified/user/cj/ai_agent/sentinel_agent_kb/`) holds docs only. Never put code in it.
- The proposal lives only in the KB: [docs/reference/proposal.md](docs/reference/proposal.md).

## 3. Golden rules
Full text: [docs/development/coding-standards.md](docs/development/coding-standards.md).
- Every server change: only read from data sources (Zabbix, ClickHouse, monitored databases) unless a
  write is approved. MariaDB is Sentinel Agent's own database (it holds the queue, D10).
- Every server change: check anything that comes from outside, and pass it as a parameter, before it
  reaches a query, command or prompt. One exception ([D26](docs/decisions/d26-llm-data-agent.md)): SQL the chat
  model writes for the data agent is not passed as parameters; it runs only after `agent/guard.py` accepts it
  (one SELECT with allowed functions on the 12 production databases; in `data_em` and the six lookup tables only
  listed columns, elsewhere any column except identifiers, numbers, addresses, message content, secrets and nested
  types, blocked by name; `par_date` required on `data_em`; row limit enforced) and always read only (`readonly=1` plus time, row and memory limits).
- Every server change: secrets only in `docs/operations/credentials.local.md` or a secret store, never in
  code, logs, prompts sent to the LLM, or docs.
- Every server change: the receiver never does the work; it adds a job to the queue and returns. Running a
  worker job twice must be safe.
- The host (10.168.50.40) is shared: ask before anything that is hard to undo.
- Mark anything not seen on the real system as *unverified*.

## 4. What this is, in one screen
```
Zabbix / other sources --webhook or request--> Receiver (FastAPI)
      --> Message queue --> Worker --> reads sources, spots a problem, sends a warning
                                   --> stores incident context in Qdrant (embeddings)
ClickHouse data_em batch day --scheduler--> em_day job --> threshold rules --> anomalies, daily email
User question --> AI chatbot (LangGraph + self-hosted LLM) --> retrieves from Qdrant, or queries ClickHouse
                  read only (agent, D26) --> explanation
```
All built: queue, receiver, worker and warning emails (phases 1-2), incident memory in Qdrant (phase 3), the
chatbot on a web page (phase 4), anomalies in ClickHouse `data_em` explained on the chat page (phase 5), the data agent that queries ClickHouse
itself (phase 6). Qdrant holds incidents and table cards only. More detail:
[docs/architecture/overview.md](docs/architecture/overview.md).

## 5. Build, run, test, deploy
- Python and dependencies through uv only ([D13](docs/decisions/d13-uv-generated-config.md)): `uv run ...`,
  `uv add ...`; never edit `pyproject.toml` dependencies or `uv.lock` by hand.
- Reach the testbed: `ssh unified@10.168.50.40` (key login with the default `~/.ssh/id_ed25519`), then
  `cd /unified/user/cj/ai_agent/sentinel_agent_codebase`.
- Every testbed shell first: `export UV_PYTHON_PREFERENCE=only-managed PATH="$HOME/.local/bin:$PATH"`.
- Check commands (all must pass before every commit; add `set -o pipefail` if you pipe pytest through `tail`):
  `uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest`. Integration tests
  for indexing and the chatbot also need Qdrant on `127.0.0.1:6333`.
- Database: `docker compose --profile core up -d mariadb` (MariaDB 12.3 on `0.0.0.0:3306`; `.env` sets
  `COMPOSE_FILE=compose.yaml:compose.dev.yaml`). Integration tests need it up and `SENTINEL_TEST_ADMIN_URL`
  in `.env`; they use a throwaway database `sentinel_test`.
- CLI: `uv run sentinel settings --example` (regenerates `.env.example`), `uv run sentinel migrate`,
  `sentinel receiver` (port 8080), `sentinel worker --lanes alerts|checks|slow`, `sentinel scheduler`,
  `sentinel index-missing [--all]`, `sentinel web` (port 8092).
- Running stack: `docker compose --profile core up -d --build` (mariadb, receiver on `:8080`, worker-alerts);
  after a schema change first `docker compose --profile tools run --rm app migrate`. Exactly one
  `worker-alerts` (the storm guard has no lock), one `worker-slow`, one `web`.
- Profile `checks`: `worker-slow`, `embeddings` (`:8090`, 3 vCPU), `qdrant` (`:6333`),
  `scheduler` and `worker-checks` (data_em batches; need `SENTINEL_CLICKHOUSE_*`). Profile `chat`: `llm` (`:8091`,
  4 vCPU), `web` (`:8092`, token `SENTINEL_WEB_TOKEN`), plus embeddings and qdrant. Model files:
  `/unified/user/cj/ai_agent/sentinel_models/` (outside the repo). Every published port is
  on all interfaces since 2026-12-16 (user's request): from the LAN, chat page `http://10.168.50.40:8092`, and so
  on; several have no login and all are plain HTTP or MySQL. Encrypted alternative (SSH tunnel) and the risks:
  [topology.md](docs/architecture/topology.md#reaching-it-from-a-remote-machine).
- ClickHouse: the real cluster `ch_cluster` (10.168.49.13, fallback .14, HTTPS 8443), read only; there is no
  test ClickHouse (tests use `FakeClickHouse` in `tests/helpers.py`). Settings `SENTINEL_CLICKHOUSE_*`,
  `SENTINEL_BATCH_*`, `SENTINEL_EM_*` in `.env`.
- Test stacks (stop them when not testing; the host is shared): `docker compose --profile zabbix-test up -d`
  (Zabbix 7.0 web on `:8081`), then `uv run python zabbix/setup_test_zabbix.py` (idempotent); fire a
  problem with `docker compose exec zabbix-agent touch /tmp/sentinel_trigger`, clear with `rm -f`.
  `docker compose --profile mail-test up -d mailpit` catches all email (`:8025`, API
  `/api/v1/messages`; mail is lost when it restarts). With Mailpit, `.env` has `SENTINEL_SMTP_HOST=mailpit`,
  port 1025, STARTTLS off.
- In the image: `docker compose --profile tools build app`, then
  `docker compose --profile tools run --rm app migrate`.
- New migration: `uv run alembic revision --autogenerate --rev-id <NNNN> -m <name>`, review it against the
  schema doc, then `uv run ruff check --fix . && uv run ruff format .` (generated code fails ruff's defaults).
- `.env` (git-ignored, mode 600, testbed only) holds every secret; never print it, never run
  `docker compose config` (it prints the values).
- Host: [docs/operations/testbed-host.md](docs/operations/testbed-host.md).
- Credentials: listed (without values) in `docs/operations/credentials.local.md`, which git ignores.

## 6. Source layout
The code repo's `README.md` (on the testbed) is the detailed map: a "Where to find things" table, the full
tree, quick start and easy-to-miss rules. Top level:
```
sentinel_agent_codebase/
├── src/sentinel/   cli, settings, log, db/, queue/, receiver/ (app, auth, body, schemas, routes),
│                   handlers/ (incident_flow, zabbix_event, generic_event, notify_email), incidents/
│                   (repository, storm_guard), notify/ (messages, smtp_mail), worker/ (main, registry),
│                   handlers/ also index_incident, em_day, index_em_day, em_day_mail; anomaly/ (rules,
│                   em_source, evaluate, repository, texts), scheduler/ (main, batches), sources/
│                   (clickhouse, zabbix_api), embeddings/, vectorstore/, llm/, chatbot/ (graph,
│                   retrieval, memory, checkpointer), web/ (app, static/chat.html|js|css)
├── tests/          unit/, integration/ (needs MariaDB; indexing and chatbot also Qdrant), fixtures/, helpers.py
├── migrations/     Alembic; versions/0001_queue_incidents.py .. 0004_data_em_anomalies.py
├── zabbix/         sentinel_webhook.js, setup_test_zabbix.py, media_type_sentinel.yaml (token placeholder)
└── Dockerfile, compose.yaml, compose.dev.yaml, pyproject.toml, uv.lock, .env.example
```
New files are planned in [docs/architecture/code-layout.md](docs/architecture/code-layout.md).

## 7. Design rules
The only UI is the phase 4 chat page ([D17](docs/decisions/d17-email-warnings-web-chat.md)): one plain HTML
page with external JS and CSS under a strict CSP, no front-end framework, no build step, answers shown with
`textContent` and never as HTML. Access: [D22](docs/decisions/d22-chat-access.md), provisional until open
question 8 is answered.

## 8. KB directory map
```
sentinel_agent_kb/
├── README.md                 entry point
├── CLAUDE.md                 this index (the only copy of this tree)
├── CHANGELOG.md              change log (hand-written until the generator hook exists)
└── docs/
    ├── README.md             docs index
    ├── architecture/
    │   ├── index.md
    │   ├── overview.md       components and relationship diagram
    │   ├── topology.md       as built: containers, connections, ports, URLs
    │   ├── design.md         full design, phases
    │   └── code-layout.md    files to create in the code repo
    ├── concepts/
    │   ├── index.md
    │   ├── metrics-monitoring.md
    │   └── ai-chatbot.md
    ├── decisions/
    │   ├── README.md         D1..D25 lookup and open questions
    │   └── d1-..d25-*.md     one decision per file
    ├── reference/
    │   ├── index.md
    │   ├── proposal.md       the project proposal (only copy)
    │   ├── database-schema.md
    │   └── glossary.md
    ├── operations/
    │   ├── testbed-host.md   observed testbed facts
    │   └── credentials.local.md   git-ignored
    ├── development/
    │   ├── index.md
    │   ├── coding-standards.md
    │   ├── review-guidelines.md
    │   ├── backlog/          index.md + one file per topic
    │   │   └── implementation-plan/   index.md + phase-0..phase-5 plan files
    │   └── run-logs/blocked.md
    └── tutorial/             beginner's tutorial: index.md + 01-..16-*.md, one chapter per part
```

## 9. Where things live
| Task | Code path | Doc |
|---|---|---|
| Overall flow, what each part does | `src/sentinel/worker/registry.py` | [architecture/overview.md](docs/architecture/overview.md) |
| Containers, ports, URLs, who connects to whom | `compose.yaml`, `compose.dev.yaml` | [architecture/topology.md](docs/architecture/topology.md) |
| Goals, phases, interfaces, behaviour rules | `handlers/incident_flow.py`, `handlers/notify_email.py` | [architecture/design.md](docs/architecture/design.md) |
| Which file to create where | n/a | [architecture/code-layout.md](docs/architecture/code-layout.md) |
| MariaDB tables | `src/sentinel/db/tables.py` | [reference/database-schema.md](docs/reference/database-schema.md) |
| Problem detection, Zabbix and ClickHouse sources | `receiver/schemas.py`, `zabbix/`, `scheduler/batches.py`, `handlers/em_day.py`, `anomaly/` | [concepts/metrics-monitoring.md](docs/concepts/metrics-monitoring.md) |
| Chatbot, RAG, embeddings, Qdrant | `chatbot/graph.py`, `chatbot/retrieval.py`, `handlers/index_incident.py`, `handlers/index_em_day.py`, `web/app.py` | [concepts/ai-chatbot.md](docs/concepts/ai-chatbot.md) |
| Why a technology was chosen | n/a | [decisions/README.md](docs/decisions/README.md) |
| Coding rules, definition of done | n/a | [development/index.md](docs/development/index.md) |
| Next work, blocked work | n/a | [development/backlog/index.md](docs/development/backlog/index.md) |
| Step-by-step build plan | n/a | [implementation-plan/index.md](docs/development/backlog/implementation-plan/index.md) |
| Terms used in this project | n/a | [reference/glossary.md](docs/reference/glossary.md) |
| Learn the system by building a small version | n/a | [tutorial/index.md](docs/tutorial/index.md) |
