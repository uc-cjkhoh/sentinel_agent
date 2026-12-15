---
components: []
---
# Phase 3: ClickHouse checks and incident memory

Task level. When phase 2 is merged, fill in each task with steps in the phase 1-2 style (failing test, run,
implement, run, commit) before starting. Branch `phase-3-checks-and-memory`, all `[testbed]` except `[KB]`.
Dependencies: `uv add clickhouse-connect qdrant-client pyyaml` and
`uv add --dev types-pyyaml`. Rules for every task: [index.md](index.md#rules-for-every-task).

### Task 3.1: Test ClickHouse in `clickhouse-testenv` (D16)

**Files (H):** `clickhouse/setup_test_clickhouse.sh`.
- Starts container `sentinel-clickhouse-test` from `clickhouse-testenv:almalinux9-systemd` with what systemd
  needs (cgroup mount per the image's `VOLUME /sys/fs/cgroup`; avoid `--privileged` unless systemd will not
  boot without it, and record which was needed), publishes ClickHouse HTTP on `127.0.0.1:8123`.
- Inside: installs `clickhouse-server` and `clickhouse-client` from the official ClickHouse RPM repository,
  enables and starts the service, creates database `test`, table
  `test.tps (ts DateTime, service LowCardinality(String), tps Float64) ENGINE = MergeTree ORDER BY (service, ts)`,
  and user `sentinel_ro` with `readonly = 1` and `SELECT` on `test.*` (password from `.env`, variable
  `SENTINEL_CLICKHOUSE_PASSWORD`).
- `--seed normal|breach` inserts the last 30 minutes of rows at ~100 TPS, or with the last 10 minutes at 5 TPS.
- Done when: running the script again changes nothing, and `clickhouse-client` as `sentinel_ro` can select but an
  `INSERT` fails with a readonly error.

### Task 3.2: Rule files and evaluation (pure)

**Files:** `rules/loader.py`, `rules/evaluate.py`, `config/rules/example.yaml` **(H)**; test `tests/unit/test_rules.py`.
- `@dataclass Rule(id: str, description: str, query: str, interval_s: int, comparison: Literal["lt","le","gt","ge"], threshold: float, severity: Severity, subject: str)`
- `load_rules(path: Path) -> list[Rule]`: rejects a query that is not a single `SELECT` returning one numeric
  column, duplicate ids, `interval_s < 60`.
- `breached(value: float | None, rule: Rule) -> bool`: `None` (no rows) is not a breach and is logged.
- Example rule: average TPS of service `api` over the last 10 minutes `lt 20`, severity High, interval 60 s.
- Tests: `test_example_rule_loads`, `test_non_select_rejected`, `test_multi_statement_rejected`,
  `test_duplicate_ids_rejected`, `test_comparisons`, `test_no_rows_is_not_breach`.

### Task 3.3: ClickHouse source, check handler and scheduler

**Files:** `sources/clickhouse.py`, `handlers/clickhouse_check.py`, `scheduler/main.py`; `cli.py` command
`scheduler`; compose **(H)** services `scheduler` and `worker-checks` (profile `checks`); tests
`tests/integration/test_checks_flow.py`.
- `query_value(client, sql: str, timeout_s: int = 10) -> float | None`: settings `readonly=1`,
  `max_execution_time=timeout_s`, `max_result_rows=1`; errors raise `SourceError`.
- Settings added: `clickhouse_url: str`, `clickhouse_user: str = "sentinel_ro"`, `clickhouse_password: SecretStr`,
  `zabbix_api_url: str | None`, `zabbix_api_token: SecretStr | None`, `embeddings_url: str`, `qdrant_url: str`;
  regenerate `.env.example`.
- `handle_clickhouse_check(ctx: HandlerContext, payload: {"rule_id": str})` (ClickHouse client built from settings): breach opens an incident
  (`source="clickhouse"`, `source_key="<rule_id>:<subject>:<opened_at>"`, `trigger_key="<rule_id>:<subject>"`)
  unless one is open; no breach resolves an open one; notifications as in phase 2.
- The scheduler queues `clickhouse_check` on lane `checks` with `dedup_key="check:<rule_id>:<epoch // interval_s>"`.
- Tests (mocked ClickHouse client): `test_breach_opens_incident_and_email`, `test_recovery_resolves`,
  `test_open_incident_not_duplicated`, `test_source_error_retries`, `test_scheduler_dedups_slot`.

### Task 3.4: Embedding service and model sizing (open question 1)

**Files (H):** compose service `embeddings` (`ghcr.io/ggml-org/llama.cpp:server`, `--embedding`, model
volume, `127.0.0.1:8090`, profile `checks`).
- Measure resident memory and seconds per incident text for Qwen3-Embedding-4B GGUF at Q8_0 and Q4_K_M,
  and Qwen3-Embedding-0.6B as a fallback, with MariaDB, Qdrant and the test Zabbix running.
- Budget: leave at least 6 GiB free for the phase 4 chat model.
- Done when: the result table is in the KB and the user picks the model; record it as decision D17 and close
  open question 1. Changing the model later means re-embedding.

### Task 3.5: Qdrant and incident indexing

**Files:** `embeddings/client.py`, `vectorstore/qdrant.py`, `handlers/index_incident.py`; compose **(H)**
service `qdrant` (`qdrant/qdrant`, volume, `127.0.0.1:6333`, profile `checks`) and `worker-slow`; tests
`tests/integration/test_indexing.py`.
- `embed(client, texts: list[str]) -> list[list[float]]` (OpenAI-compatible `/v1/embeddings`).
- `ensure_collection(qc, name: str, dim: int)`, `upsert_incident(qc, incident_id: int, vector, payload: dict)`,
  `search(qc, name, vector, limit: int = 5)`. Collection `incident_context`; point id = incident id; payload
  holds incident fields only (no secrets, no raw tokens).
- After every incident open, reopen or resolve, queue `index_incident` on lane `slow`; the handler sets
  `incidents.indexed_at`.
- `sources/zabbix_api.py`: `recent_history(itemid_or_trigger_id: str, minutes: int = 60) -> list[tuple[datetime, str]]`
  with the read-only API token; Zabbix incidents get the last hour of values in their indexed text. API
  errors index the incident without history and log a warning.
- Tests: `test_zabbix_history_added_to_text`, `test_zabbix_api_down_still_indexes`, `test_index_builds_text_and_upserts` (mocked embedding, Qdrant container), `test_reindex_overwrites_point`,
  `test_payload_has_no_secrets`, `test_embedding_down_retries`.

### Task 3.6: Phase 3 sign-off and docs

- Seed `breach` in the test ClickHouse: a High warning email arrives in Mailpit within 2 minutes; seed
  `normal`: a resolved email.
- Every incident from phases 2-3 has a Qdrant point; a search for "api tps low" returns the breach incident first.
- Stop the test ClickHouse and `zabbix-test`.
- `[KB]`: phase 3 behaviour as current state, D17, trim this file; commit. Ask to merge; tag `v0.3.0`.
