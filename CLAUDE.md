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
  happen ([D14](docs/decisions/d14-testbed-development.md)). Phases 0-2 are built and merged into `main`,
  tag `v0.2.0` (local git, no remote); files still to create are in
  [docs/architecture/code-layout.md](docs/architecture/code-layout.md).
- This machine holds only the KB: never create code, environments or containers here.
- This KB (`/unified/user/cj/ai_agent/sentinel_agent_kb/`) holds docs only. Never put code in it.
- The proposal lives only in the KB: [docs/reference/proposal.md](docs/reference/proposal.md).

## 3. Golden rules
Full text: [docs/development/coding-standards.md](docs/development/coding-standards.md).
- Every server change: only read from data sources (Zabbix, ClickHouse, monitored databases) unless a
  write is approved. MariaDB is Sentinel Agent's own database (it holds the queue, D10).
- Every server change: check anything that comes from outside, and pass it as a parameter, before it
  reaches a query, command or prompt.
- Every server change: secrets only in `docs/operations/credentials.local.md` or a secret store, never in
  code, logs, prompts sent to the LLM, or docs.
- Every server change: the receiver never does the work; it adds a job to the queue and returns. Running a
  worker job twice must be safe.
- The host (10.168.50.40) is shared: ask before anything that is hard to undo.
- Mark anything not seen on the real system as *unverified*.

## 4. What this is, in one screen
```
Zabbix / ClickHouse / other sources --webhook or request--> Receiver (FastAPI)
      --> Message queue --> Worker --> reads sources, spots a problem, sends a warning
                                   --> stores incident context in Qdrant (embeddings)
User question --> AI chatbot (LangGraph + self-hosted LLM) --> retrieves from Qdrant --> explanation
```
Phases 1-2 built the queue, the receiver, the worker and the warning emails; ClickHouse checks, Qdrant and
the chatbot are planned (phases 3-4). More detail:
[docs/architecture/overview.md](docs/architecture/overview.md).

## 5. Build, run, test, deploy
- Python and dependencies through uv only ([D13](docs/decisions/d13-uv-generated-config.md)): `uv run ...`,
  `uv add ...`; never edit `pyproject.toml` dependencies or `uv.lock` by hand.
- Reach the testbed: `ssh unified@10.168.50.40` (key login with the default `~/.ssh/id_ed25519`), then
  `cd /unified/user/cj/ai_agent/sentinel_agent_codebase`.
- Every testbed shell first: `export UV_PYTHON_PREFERENCE=only-managed PATH="$HOME/.local/bin:$PATH"`.
- Check commands (all must pass before every commit):
  `uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest`.
- Database: `docker compose --profile core up -d mariadb` (MariaDB 12.3 on `127.0.0.1:3306`; `.env` sets
  `COMPOSE_FILE=compose.yaml:compose.dev.yaml`). Integration tests need it up and `SENTINEL_TEST_ADMIN_URL`
  in `.env`; they use a throwaway database `sentinel_test`.
- CLI: `uv run sentinel settings --example` (regenerates `.env.example`), `uv run sentinel migrate`,
  `sentinel receiver` (port 8080), `sentinel worker --lanes alerts`.
- Running stack: `docker compose --profile core up -d --build` (mariadb, receiver on `:8080`, worker-alerts);
  after a schema change first `docker compose --profile tools run --rm app migrate`. Exactly one
  `worker-alerts` (the storm guard has no lock).
- Test stacks (stop them when not testing; the host is shared): `docker compose --profile zabbix-test up -d`
  (Zabbix 7.0 web on `127.0.0.1:8081`), then `uv run python zabbix/setup_test_zabbix.py` (idempotent); fire a
  problem with `docker compose exec zabbix-agent touch /tmp/sentinel_trigger`, clear with `rm -f`.
  `docker compose --profile mail-test up -d mailpit` catches all email (`127.0.0.1:8025`, API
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
│                   (repository, storm_guard), notify/ (messages, smtp_mail), worker/ (main, registry)
├── tests/          unit/, integration/ (needs MariaDB), fixtures/ (real Zabbix payloads), helpers.py
├── migrations/     Alembic; versions/0001_queue_incidents.py, 0002_notification_digest_job.py
├── zabbix/         sentinel_webhook.js, setup_test_zabbix.py, media_type_sentinel.yaml (token placeholder)
└── Dockerfile, compose.yaml, compose.dev.yaml, pyproject.toml, uv.lock, .env.example
```
Files still to create: [docs/architecture/code-layout.md](docs/architecture/code-layout.md).

## 7. Design rules
The only UI is the phase 4 chat page ([D17](docs/decisions/d17-email-warnings-web-chat.md)): one plain HTML
page, no front-end framework, no build step, answers shown as text and never as HTML. Its access rules wait
on open question 8.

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
    │   ├── design.md         full design, phases
    │   └── code-layout.md    files to create in the code repo
    ├── concepts/
    │   ├── index.md
    │   ├── metrics-monitoring.md
    │   └── ai-chatbot.md
    ├── decisions/
    │   ├── README.md         D1..D17 lookup and open questions
    │   └── d1-..d17-*.md     one decision per file
    ├── reference/
    │   ├── index.md
    │   ├── proposal.md       the project proposal (only copy)
    │   ├── database-schema.md
    │   └── glossary.md
    ├── operations/
    │   ├── testbed-host.md   observed testbed facts
    │   └── credentials.local.md   git-ignored
    └── development/
        ├── index.md
        ├── coding-standards.md
        ├── review-guidelines.md
        ├── backlog/          index.md + one file per topic
        │   └── implementation-plan/   index.md + phase-0..phase-4 plan files
        └── run-logs/blocked.md
```

## 9. Where things live
| Task | Code path | Doc |
|---|---|---|
| Overall flow, what each part does | `src/sentinel/worker/registry.py` | [architecture/overview.md](docs/architecture/overview.md) |
| Goals, phases, interfaces, behaviour rules | `handlers/incident_flow.py`, `handlers/notify_email.py` | [architecture/design.md](docs/architecture/design.md) |
| Which file to create where | n/a | [architecture/code-layout.md](docs/architecture/code-layout.md) |
| MariaDB tables | `src/sentinel/db/tables.py` | [reference/database-schema.md](docs/reference/database-schema.md) |
| Problem detection, Zabbix and ClickHouse sources | `receiver/schemas.py`, `zabbix/` | [concepts/metrics-monitoring.md](docs/concepts/metrics-monitoring.md) |
| Chatbot, RAG, embeddings, Qdrant | not yet | [concepts/ai-chatbot.md](docs/concepts/ai-chatbot.md) |
| Why a technology was chosen | n/a | [decisions/README.md](docs/decisions/README.md) |
| Coding rules, definition of done | n/a | [development/index.md](docs/development/index.md) |
| Next work, blocked work | n/a | [development/backlog/index.md](docs/development/backlog/index.md) |
| Step-by-step build plan | n/a | [implementation-plan/index.md](docs/development/backlog/implementation-plan/index.md) |
| Terms used in this project | n/a | [reference/glossary.md](docs/reference/glossary.md) |
