# Change log

Written by hand until the generator hook exists
([docs/development/backlog/kb-tooling.md](docs/development/backlog/kb-tooling.md)); the hook then rebuilds
this file from git history. Code commits are in the code repo on the testbed (`sentinel_agent_codebase/`);
KB commits are in this repo. Times are UTC+8; the testbed's clock is on America/New_York. Newest first.

## 2026-12-15
| Time | Change | Commits |
|---|---|---|
| 16:24 | **v0.1.0:** phase 1 merged into `main` and tagged; branch deleted; 43 tests pass on `main` | code `3347ca7` |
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
