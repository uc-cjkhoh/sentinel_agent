# Change log

Written by hand until the generator hook exists
([docs/development/backlog/kb-tooling.md](docs/development/backlog/kb-tooling.md)); the hook then rebuilds
this file from git history. Code commits are in the code repo on the testbed (`sentinel_agent_codebase/`);
KB commits are in this repo. Times are UTC+8; the testbed's clock is on America/New_York. Newest first.

## 2026-12-15
| Time | Change | Commits |
|---|---|---|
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
