---
components: []
---
# Sentinel Agent Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (the main session builds, per
> the user's model roles) to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** Build Sentinel Agent in phases: foundations, Zabbix-to-email warnings, incident memory, the chatbot
on a web page, and (phase 5) anomalies in ClickHouse `data_em`. Phase 3's ClickHouse checks were replaced by phase 5.

**Architecture:** One Python 3.14 package `sentinel` with entry points (receiver, worker, scheduler, migrate,
web), run under Docker Compose on the testbed. A FastAPI receiver writes jobs to a MariaDB table; workers
claim them with `SKIP LOCKED`, track incidents, and send warning emails through SMTP.

**Tech Stack:** uv, Python 3.14, FastAPI, uvicorn, SQLAlchemy Core, PyMySQL, Alembic, pydantic-settings, Typer,
httpx, pytest, ruff, mypy, MariaDB 12.3, Zabbix 7.0 (test), ClickHouse (test), Qdrant, llama.cpp server.

**Spec:** [../../../architecture/design.md](../../../architecture/design.md), with
[code-layout.md](../../../architecture/code-layout.md), [database-schema.md](../../../reference/database-schema.md)
and decisions [D1-D22](../../../decisions/README.md).

## Phase files
| Phase | File | Status |
|---|---|---|
| 0. Access and repository | [phase-0-access-and-repo.md](phase-0-access-and-repo.md) | done 2026-12-15, except the user's password change (Task 0.1 Step 4) |
| 1. Foundations | [phase-1-foundations.md](phase-1-foundations.md) | done; merged into `main`, tag `v0.1.0` |
| 2. Zabbix to email | [phase-2-zabbix-to-email.md](phase-2-zabbix-to-email.md) | done; merged into `main`, tag `v0.2.0`; only the real-relay check is left (open question 9) |
| 3. ClickHouse checks and incident memory | [phase-3-checks-and-memory.md](phase-3-checks-and-memory.md) | done; merged into `main`, tag `v0.3.0`; production ClickHouse waits on open question 4 |
| 4. Chatbot | [phase-4-chatbot.md](phase-4-chatbot.md) | done; merged into `main`, tag `v0.4.0`; access rules provisional (D22, open question 8) |
| 5. Anomalies in `data_em` | [phase-5-data-em-anomalies.md](phase-5-data-em-anomalies.md) | done; merged into `main`, tag `v0.5.0`; run end to end on the real cluster 2026-12-17 ([D24](../../../decisions/d24-data-em-anomalies.md)); `scheduler` and `worker-checks` stay stopped until a read-only ClickHouse account exists |
| 6. The LLM investigates `data_em` itself | [phase-6-llm-data-agent.md](phase-6-llm-data-agent.md) | planned 2026-12-17, not built; the user chose a free agent loop (option A) and accepts answers of a few minutes; golden-rule change and question set await the user |

Phases 3 and 4 depended on open questions 1, 2, 6, 7 and 8; they were answered provisionally by measurement
and builder's calls (D18-D22) during the unattended run and wait for the user's confirmation.

## Rules for every task
- **Where things run.** `[testbed]` = shell on 10.168.50.40 over SSH, in
  `/unified/user/cj/ai_agent/sentinel_agent_codebase/` unless stated. `[KB]` = this machine, in
  `/unified/user/cj/ai_agent/sentinel_agent_kb/`. No code, venv or container is ever created on the KB machine.
- **Python.** Only uv-managed CPython 3.14 in `.venv`; every testbed shell sets
  `export UV_PYTHON_PREFERENCE=only-managed PATH="$HOME/.local/bin:$PATH"`. The system Python 3.9 is never used.
- **Generated files.** `pyproject.toml`, `.python-version`, `uv.lock` change only through `uv init`, `uv add`,
  `uv add --dev`, `uv remove`, `uv python pin`. Alembic starter files come from `alembic init`; migration files
  from `alembic revision --autogenerate`. `.env.example` comes from `uv run sentinel settings --example`.
  No hand-written `[tool.*]` sections: ruff, mypy, pytest run on defaults, so every dependency without inline
  types gets its stub package added with it (`uv add --dev types-...`, e.g. `types-pyyaml` with `pyyaml`).
- **Hand-written files** are marked **(H)** in each task: `Dockerfile`, `compose*.yaml`, `.dockerignore`,
  Zabbix setup script.
- **Check commands** (all must pass before every commit):
  `uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest`.
- **Tests.** Tests first for logic. Unit tests need nothing running. Integration tests need the compose
  `mariadb` service up and use a separate database `sentinel_test` (dropped and recreated by the fixture).
  SMTP, Zabbix, ClickHouse, embeddings and LLM are mocked in tests; real systems only in sign-off steps.
- **Secrets.** Only in `.env` on the testbed (git-ignored) and the platform's secret store. Never in the plan,
  the KB, a commit, a log line, an email, a prompt or a Qdrant payload. The plan names variables, never values.
- **Git.** Local repository on the testbed, no remote. One branch per phase (`phase-N-<name>`), one commit per
  task. Merging a phase into `main` needs the user's go-ahead. After merge, tag `v0.N.0`. Every commit
  message ends with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Values from the spec.** Severity floor `high`; storm guard 10 notifications per 300 s; retries start at
  10 s, double, cap 600 s, `dead` after 8 attempts; lock timeout 300 s; done jobs deleted after 14 days, dead
  after 90; Zabbix dedup key `zabbix:<event_id>:<event_value>`; responses 202 new, 200 duplicate, 401, 422, 413.
- **Shared host.** The testbed is also production: stop test stacks (`zabbix-test`, `mail-test`) when not
  testing; never `docker system prune` or remove volumes you did not create.
- **Docs.** Each phase ends with a `[KB]` task that moves built behaviour into the KB as current state,
  trims this plan, and commits.

## Review Focus
1. **A recovery for a problem Sentinel never recorded** (Sentinel was down, or the problem was filtered):
   expect no "Resolved" email and the job marked done, not retried. Test: Task 2.4.
2. **SMTP relay down for a long time:** jobs back off and end `dead` after 8 attempts; the receiver keeps
   accepting; `/healthz/queue` shows the dead count. Test: Task 2.5.
3. **Worker dies around sending an email:** delivery is at-least-once (SMTP has no way to drop repeats).
   A crash between sending and recording it can repeat that one email; a crash after recording must not
   send again. Never a lost email (coding standard 5). Test: Task 2.5 (`notifications.job_id` is unique).
4. **A Zabbix media type with unresolved macros** (literal `{EVENT.ID}`) or garbage fields: expect 422 with
   the field named, never 500. Test: Task 2.1.
5. **Timestamps without a timezone:** rejected with 422 so times are never misread; stored in UTC. Test:
   Task 2.1.
