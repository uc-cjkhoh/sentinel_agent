---
components: []
---
# Phase 1: Foundations

All tasks `[testbed]` on branch `phase-1-foundations` (`git switch -c phase-1-foundations`), except Task 1.6
`[KB]` steps. Rules for every task: [index.md](index.md#rules-for-every-task).

### Task 1.1: Settings, logging and CLI

**Files:** Create `src/sentinel/settings.py`, `src/sentinel/log.py`, `src/sentinel/cli.py`; modify
`src/sentinel/__init__.py` (`main()` calls `cli.app()`); test `tests/unit/test_settings.py`,
`tests/unit/test_log.py`. Generated: `.env.example`.

**Interfaces (provides):**
- `class Settings(BaseSettings)`, env prefix `SENTINEL_`, fields: `db_url: SecretStr`, `zabbix_token: SecretStr`,
  `events_token: SecretStr`, `smtp_host: str | None = None`, `smtp_port: int = 587`,
  `smtp_user: str | None = None`, `smtp_password: SecretStr | None = None`, `smtp_starttls: bool = True`,
  `smtp_timeout_s: float = 10`, `mail_from: str | None = None`, `mail_to: str | None = None` (comma-separated
  addresses), `min_severity: str = "high"`,
  `storm_limit: int = 10`, `storm_window_s: int = 300`, `lock_timeout_s: int = 300`, `max_attempts: int = 8`,
  `backoff_base_s: float = 10`, `backoff_cap_s: float = 600`, `body_limit_bytes: int = 65536`,
  `http_timeout_s: float = 10`.
- `def get_settings() -> Settings` (cached).
- `def example_env() -> str`: one `SENTINEL_<NAME>=<placeholder>` line per field; secrets as `<secret>`.
- `def configure_logging(level: str = "INFO") -> None`: JSON lines on stdout; a filter replaces the value of
  any `SecretStr` and any key containing `token`, `password` or `secret` with `***`.
- Typer `app` with commands `settings --example` (prints `example_env()`); later tasks add `migrate`,
  `receiver`, `worker`.

- [ ] **Step 1: failing tests.**
```python
def test_defaults_match_spec(monkeypatch):
    for k in ("DB_URL", "ZABBIX_TOKEN", "EVENTS_TOKEN"):
        monkeypatch.setenv(f"SENTINEL_{k}", "x")
    s = Settings()
    assert (s.min_severity, s.storm_limit, s.storm_window_s) == ("high", 10, 300)
    assert (s.max_attempts, s.backoff_base_s, s.backoff_cap_s, s.lock_timeout_s) == (8, 10, 600, 300)

def test_example_env_lists_every_field_without_values():
    text = example_env()
    for name in Settings.model_fields:
        assert f"SENTINEL_{name.upper()}=" in text
    assert "SENTINEL_ZABBIX_TOKEN=<secret>" in text

def test_log_redacts_secrets(capsys):
    configure_logging()
    logging.getLogger("t").info("x", extra={"zabbix_token": "abc123", "smtp_password": "pw456"})
    out = capsys.readouterr().out
    assert "abc123" not in out and "pw456" not in out and "***" in out
```
- [ ] **Step 2:** run `uv run pytest tests/unit -v`. Expected: FAIL (import errors).
- [ ] **Step 3:** implement the interfaces above.
- [ ] **Step 4:** run `uv run pytest tests/unit -v`. Expected: PASS.
- [ ] **Step 5: generate `.env.example`.** Run `uv run sentinel settings --example > .env.example`. Expected:
  file lists all fields, no real values.
- [ ] **Step 6:** check commands pass; commit `feat: settings, secret-hiding logger and CLI`.

### Task 1.2: Container image and compose skeleton

**Files (H):** `Dockerfile`, `compose.yaml`, `compose.dev.yaml`, `.dockerignore`.

- `Dockerfile`: follows uv's Docker guide. `FROM python:3.14-slim`; `COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /uvx /bin/`;
  `ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_NO_DEV=1 UV_PYTHON_DOWNLOADS=0`; dependency layer
  `uv sync --frozen --no-install-project` with cache mount; then copy source and `uv sync --locked`;
  `ENV PATH="/app/.venv/bin:$PATH"`; `ENTRYPOINT ["sentinel"]`.
- `compose.yaml`: service `mariadb` (`mariadb:12.3`, profile `core`, volume `sentinel-mariadb`, healthcheck
  `healthcheck.sh --connect --innodb_initialized`, env from `.env`: `MARIADB_ROOT_PASSWORD`,
  `MARIADB_DATABASE=sentinel`, `MARIADB_USER`, `MARIADB_PASSWORD`); service `app` (build `.`, profile `tools`,
  `env_file: .env`, depends on healthy `mariadb`). Later tasks add receiver and workers.
- `compose.dev.yaml`: publishes MariaDB on `127.0.0.1:3306` only, for integration tests from the host venv.
- `.dockerignore`: `.venv`, `.env`, `.git`, caches.

- [ ] **Step 1:** write the four files. Create `.env` on the testbed from `.env.example` plus the
  `MARIADB_*` variables; values chosen by the user or generated with `openssl rand -hex 24`, never committed.
- [ ] **Step 2:** run `docker compose -f compose.yaml -f compose.dev.yaml --profile core up -d mariadb`, then
  `docker compose ps`. Expected: `mariadb` healthy within 60 s.
- [ ] **Step 3:** run `docker compose --profile tools build app && docker compose --profile tools run --rm app settings --example`.
  Expected: the image builds on Python 3.14 and prints the example env.
- [ ] **Step 4:** commit `build: Dockerfile and compose skeleton` (`.env` must not be staged; check `git status`).

### Task 1.3: Tables and first migration

**Files:** Create `src/sentinel/db/__init__.py`, `src/sentinel/db/engine.py`, `src/sentinel/db/tables.py`;
generated `alembic.ini`, `migrations/env.py`, `migrations/script.py.mako`, `migrations/versions/<rev>_queue_incidents.py`;
modify `migrations/env.py`; test `tests/conftest.py`, `tests/integration/test_migration.py`.

**Interfaces (provides):** `metadata: MetaData` with tables `jobs`, `incidents`, `notifications` exactly as in
[database-schema.md](../../../reference/database-schema.md), plus `notifications.job_id` UNIQUE (makes a
re-run job unable to post twice; update the schema doc in Task 1.6). `def make_engine(url: str) -> Engine`.
CLI `sentinel migrate` runs `alembic upgrade head`. Fixture `engine` in `tests/conftest.py`: using
`SENTINEL_TEST_ADMIN_URL` (a MariaDB admin URL in `.env`), drops and creates database `sentinel_test`, runs
migrations against it, yields an engine; tests skip with a clear message if the variable is unset.

- [ ] **Step 1: failing test.**
```python
def test_migration_creates_tables(engine):
    names = set(sqlalchemy.inspect(engine).get_table_names())
    assert {"jobs", "incidents", "notifications"} <= names

def test_jobs_claim_index_exists(engine):
    idx = {tuple(i["column_names"]) for i in sqlalchemy.inspect(engine).get_indexes("jobs")}
    assert ("lane", "status", "available_at") in idx
```
- [ ] **Step 2:** run `uv run pytest tests/integration/test_migration.py -v`. Expected: FAIL.
- [ ] **Step 3:** write `db/engine.py` and `db/tables.py`; run `uv run alembic init migrations`; edit
  `migrations/env.py` to take the URL from `get_settings().db_url` and `target_metadata = metadata`; run
  `uv run alembic revision --autogenerate -m queue_incidents` and review the generated file against the schema.
- [ ] **Step 4:** add the `migrate` command; rerun the tests. Expected: PASS.
- [ ] **Step 5:** check commands pass; commit `feat: database tables and first migration`.

### Task 1.4: Retry backoff

**Files:** Create `src/sentinel/queue/__init__.py`, `src/sentinel/queue/backoff.py`; test `tests/unit/test_backoff.py`.

**Interfaces (provides):** `def retry_delay(attempts: int, base_s: float = 10, cap_s: float = 600) -> float`.

- [ ] **Step 1: failing test.**
```python
@pytest.mark.parametrize("attempts,expected", [(1, 10), (2, 20), (3, 40), (6, 320), (7, 600), (8, 600)])
def test_retry_delay_doubles_and_caps(attempts, expected):
    assert retry_delay(attempts) == expected

def test_retry_delay_rejects_zero():
    with pytest.raises(ValueError):
        retry_delay(0)
```
- [ ] **Step 2:** run it. Expected: FAIL. **Step 3:** implement `min(cap_s, base_s * 2 ** (attempts - 1))`.
- [ ] **Step 4:** run it. Expected: PASS. **Step 5:** commit `feat: retry backoff`.

### Task 1.5: Queue repository

**Files:** Create `src/sentinel/queue/repository.py`; test `tests/integration/test_queue.py`.

**Interfaces (provides):**
- `@dataclass Job(id: int, job_type: str, lane: str, payload: dict, attempts: int)`
- `@dataclass EnqueueResult(job_id: int, created: bool)`
- `@dataclass QueueStats(pending: int, processing: int, dead: int, oldest_pending_age_s: float | None)`
- `enqueue(conn, job_type: str, lane: str, payload: dict, dedup_key: str | None = None, available_at: datetime | None = None) -> EnqueueResult`
  (duplicate `dedup_key` returns the existing id with `created=False`)
- `claim(conn, lane: str, lock_timeout_s: int) -> Job | None` (one transaction: `SELECT ... WHERE lane=:lane AND status='pending' AND available_at<=NOW(6) ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED`, then set `processing` and `locked_until`, commit)
- `complete(conn, job_id: int) -> None`
- `fail(conn, job_id: int, error: str, max_attempts: int, base_s: float, cap_s: float) -> str` (returns new status `pending` or `dead`; uses `retry_delay`; stores `last_error` truncated to 1000 chars)
- `reap_expired(conn) -> int` (processing rows past `locked_until` back to pending; returns count)
- `stats(conn) -> QueueStats`; `purge(conn, done_days: int = 14, dead_days: int = 90) -> int`

- [ ] **Step 1: failing tests** (names and assertions):
  `test_enqueue_duplicate_returns_existing` (second call: same `job_id`, `created is False`, one row);
  `test_two_connections_claim_different_jobs` (two jobs, two open transactions: different ids; proves
  `SKIP LOCKED` works on MariaDB 12.3); `test_claim_ignores_future_jobs`; `test_claim_empty_returns_none`;
  `test_expired_lock_returns_to_pending` (set `locked_until` in the past, `reap_expired() == 1`);
  `test_fail_backs_off_then_dead` (8 calls: statuses `pending` x7 then `dead`; `available_at` advanced by
  10 s after the first); `test_stats_counts`; `test_purge_respects_ages`.
- [ ] **Step 2:** run them. Expected: FAIL. **Step 3:** implement. **Step 4:** run them. Expected: PASS.
- [ ] **Step 5:** commit `feat: MariaDB job queue`.

### Task 1.6: Phase 1 sign-off and docs

- [ ] **Step 1 `[testbed]`:** fresh-database run: `docker compose --profile core down` (keep the volume),
  drop and create database `sentinel`, run `docker compose --profile tools run --rm app migrate`. Expected:
  three tables created.
- [ ] **Step 2 `[testbed]`:** check commands pass on the branch.
- [ ] **Step 3 `[KB]`:** update `CLAUDE.md` sections 5 and 6 with the real commands and tree; in
  [testbed-host.md](../../../operations/testbed-host.md) and [D10](../../../decisions/d10-mariadb-queue.md)
  replace the `SKIP LOCKED` *unverified* note with the result of `test_two_connections_claim_different_jobs`;
  add `notifications.job_id` UNIQUE to the schema doc; mark built rows in code-layout; delete this file's
  finished tasks. KB check, commit `docs: phase 1 built`.
- [ ] **Step 4:** ask the user to merge `phase-1-foundations` into `main`; after the go-ahead, merge, tag
  `v0.1.0`, delete the branch.
