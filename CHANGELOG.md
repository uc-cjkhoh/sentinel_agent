# Change log

Written by hand until the generator hook exists
([docs/development/backlog/kb-tooling.md](docs/development/backlog/kb-tooling.md)); the hook then rebuilds
this file from git history. Code commits are in the code repo on the testbed (`sentinel_agent_codebase/`);
KB commits are in this repo. Times are UTC+8; the testbed's clock is on America/New_York. Newest first.

## 2026-12-16
| Time | Change | Commits |
|---|---|---|
| 08:39 | KB: topology diagram redrawn client machine to server machine first, containers grouped by role, ports as `host:container`, the SSH link drawn as the only encrypted connection; mounts written in their containers and queue users share one line to cut crossings; new Encryption section (not rendered, checked by reading) | KB this commit |
| 08:32 | KB: topology diagram regrouped top down as machine, container, application; ports and relationship labels unchanged (not rendered, checked by reading) | KB this commit |
| 07:40-07:42 | KB: new [topology.md](docs/architecture/topology.md), the as-built topology: diagram of every container and connection with ports, entity and relationship tables, hosting URLs checked on the host; Mermaid source checked by reading, not rendered | KB `36728cf` and next |

## 2026-12-15
| Time | Change | Commits |
|---|---|---|
| 18:36-18:50 | Final end-to-end run on `v0.4.0` (Zabbix and ClickHouse alerts, emails, indexing, chat; no errors); example trend rule `api_tps_drop`, live-tested; proposal checked line by line in the morning report; stale KB lines fixed | code `d80eb66`; KB this commit |
| 18:35 | KB: all four phases described as current state (concepts, design, overview, CLAUDE.md, README, host, plan); D18-D22 recorded as provisional; blocked items and morning report | KB this commit |
| 18:29-18:30 | **Phase 4 merged into `main`, tag `v0.4.0`** (237 tests); code README for phases 3-4 | code `91aa73a`, `f2990a0` |
| 18:08-18:25 | Phase 4 review and live fixes: a refused credential is never checkpointed or sent to the model; wider credential pattern (pw, passcode, login, AWS keys, P@ssw0rd-style), URLs allowed; questions starting with "Remember ...?" are answered; prompt length bounded; busy checked before the rate limit; `sentinel web` binds 127.0.0.1 by default; the page's conversation id works on plain HTTP (it failed in headless Chromium); answers cite incident ids; incident text says how long it lasted; follow-ups keep their incidents | code `4856644`, `89797ab`, `f161caa`, `d98e84e` |
| 18:00-18:07 | **Phase 4 built** (branch `phase-4-chatbot`): chat model measured and chosen (D19, Qwen3-4B Q4_K_M, 4 vCPU, thinking off); LangGraph chatbot with SQLite checkpoints (D20), per-user notes in Qdrant (D21), chat page with token, limits and strict CSP (D22); compose `llm` and `web`. Live: answers about incident #18 in 20-30 s, remembered preference used in a new conversation, page driven in headless Chromium | code `202a88b` |
| 17:57-18:00 | **Phase 3 merged into `main`, tag `v0.3.0`** (189 tests). Review fixes first: embedding calls get a 120 s timeout and indexed text a 2000-character cap (an 8000-character text took 67 s and could never be indexed); queueing an index job clears `indexed_at` so `index-missing` finds failed ones; ClickHouse keys prefixed `clickhouse:`; malformed Zabbix API replies no longer fail indexing; setup script password handling; Zabbix API user restricted to three read methods | code `6368a65`, `e0078cb` |
| 17:21-17:49 | **Phase 3 built and signed off** (branch `phase-3-checks-and-memory`): test ClickHouse in `clickhouse-testenv` with a read-only user (D16 as built); YAML threshold rules, ClickHouse source, `clickhouse_check` handler and `sentinel scheduler`; embedding model measured and chosen (D18, Qwen3-Embedding-4B Q4_K_M, provisional); every incident indexed in Qdrant with Zabbix values around it (read-only Zabbix API user); `sentinel index-missing`. Live: breach email in 27 s, resolved email threaded, 17 incidents indexed, "api tps low" finds the TPS incident first | code `96f5a0f`..`03dce34` |
| 17:20 | **Phase 2 merged into `main`, tag `v0.2.0`.** KB: phase 2 described as current state (design, concepts, schema, overview, host), plan trimmed to the real-relay step, which is blocked on open question 9 | code `4f855c6`; KB this commit |
| 17:12-17:18 | Phase 2 review fixes: keys always fit their columns; a recovery seen before its problem leaves a resolved placeholder (no incident left open forever); nested JSON gives 422; tokens under 16 characters and unknown `min_severity` refused at startup; held emails never stranded; webhook shortens long values; test Zabbix DB back on MariaDB 12.3 as D15 says | code `844ea55`, `2531cd9`, `b92581f` |
| 16:54-17:10 | **Phase 2 signed off** on the testbed with the test Zabbix and Mailpit: threaded problem/resolved emails, flapping (one email pair, `flap_count` 2), worker stopped during a problem (one email after restart), storm of 12 (10 emails + 1 digest), self-monitoring problem when the receiver stops, recovery for an unseen problem sends nothing; dead jobs 0 | - |
| 16:35-16:53 | **Phase 2 built** (branch `phase-2-zabbix-to-email`): event contracts, receiver (`/webhooks/zabbix`, `/events`, `/healthz`, `/healthz/queue`), storm guard, incidents and handlers, plain-text emails and SMTP client with digest (migration 0002 `notifications.digest_job_id`), worker, Dockerised Zabbix 7.0.32 with webhook media type and setup script, Mailpit | code `528b5e2`..`2c80ec6` |
| 16:20 | Code repo README: "where to find things" table, layout, quick start, easy-to-miss rules; one-line descriptions on every test file and package | code `c6b45fc` |
| 16:08 | Dedup and incident keys compare byte for byte (`utf8mb4_bin`): event ids differing only in case were treated as one event and the second was dropped | code `f516c11` |
| 16:04 | Phase 1 review fixes: a try is counted when a job is taken, so a job whose worker keeps dying ends `dead`; a worker whose lock expired cannot finish a job another worker took; READ COMMITTED sessions so a duplicate event racing another commit returns the existing job | code `13674b6` |
| 15:49-15:55 | **Phase 1 built** (branch `phase-1-foundations`): settings and `.env.example`, JSON logger that hides secrets, CLI (`settings --example`, `migrate`), Dockerfile and compose with MariaDB 12.3, tables `jobs`, `incidents`, `notifications` (migration 0001), retry backoff, MariaDB job queue; `SKIP LOCKED` verified; 41 tests pass | code `f61fb5e`..`939710c` |
| 15:41 | Recorded the code repository in the KB: ssh and shell setup, check commands, source tree | KB `950beb1` |
| 15:40 | **Phase 0 built:** uv package `sentinel` on Python 3.14.11, git branch `main`, runtime dependencies (SQLAlchemy, PyMySQL, Alembic, pydantic-settings, Typer) and dev tools (pytest, ruff, mypy); ruff and mypy pass, no tests yet | code `563d28b` |
| 15:39 | Teams replaced by email warnings and a small web chat page (D17, D11 superseded); plain-language rewrite of the docs; step-by-step implementation plan for phases 0-4 | KB `132ab02` |
| 13:44 | Approved design, testbed facts, decisions D11-D16 | KB `0a213cb` |
| 11:45-11:48 | Decisions D9 (chatbot memory) and D10 (MariaDB jobs-table queue) | KB `a8bdb8d`, `22c19a3` |
| 11:29 | Knowledge base created from the proposal | KB `145a678` |
