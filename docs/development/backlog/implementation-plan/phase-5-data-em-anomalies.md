---
components: [scheduler, worker, clickhouse, qdrant, chatbot]
---
# Phase 5: anomalies in `data_em` Implementation Plan

> **Built 2026-12-17** on branch `feat/data-em-anomalies` (code commits `9d21ab8`..`6e4ec10`, 319 tests), not
> merged yet: merge into `main` and tag `v0.5.0` wait on the user.
>
> **Sign-off (Task 13, real cluster, read only):** 8 days queued on the first poll; `em_day` 4-6 s per day
> (ClickHouse about 2 s per 20M rows); stored hourly totals equal ClickHouse `count()` for every day
> (158,268,134 rows); 162 anomalies (18, 22, 22, 23, 19, 28, 14, 16), rules 2,096 read, 2,086 used, 10
> duplicates; 8 emails in Mailpit; `data_insights` 176 points (6 cards + 8 days + 162 anomalies), about 90 s
> per day to index. Chat: all 8 countries of 6 August listed, 5 August explained with stored numbers, "What is
> in data_em?" answered from its card, 1 September "no data". Three defects found and fixed in the run:
> `web` had no compose database URL (`83efb5c`); dated answers named one country and table questions got no
> card, and a MariaDB error failed the whole answer (`a96fab6`). Afterwards: test settings reverted, Mailpit,
> `scheduler` and `worker-checks` stopped (a read-only account is still needed, D24). The final review
> (fresh reviewer) found three more, fixed in `042e9f2` and `6e4ec10`: day totals missing from dated answers, a day stuck
> after its job died, and the next-day re-check not re-indexed.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** Replace the phase 3 ClickHouse threshold checks with batch-driven anomaly detection on
`roam353_report_celcom.data_em`, using the product's own `thresholds` rules, and make the anomalies
answerable on the chat page.

**Architecture:** The scheduler polls `system.parts` for new or changed `data_em` days and queues one
`em_day` job per settled day. The job aggregates the day per hour in ClickHouse (read-only), stores hourly
totals and failures in MariaDB, evaluates the rules, and records anomalies. Follow-up jobs embed table cards,
the day summary and each anomaly into the Qdrant collection `data_insights`, and send one summary email.
The chatbot retrieves from `data_insights` next to `incident_context`.

**Tech Stack:** Python 3.14, uv, SQLAlchemy Core, Alembic, clickhouse-connect, qdrant-client, httpx,
LangGraph, pytest, ruff, mypy (all already in the project).

**Spec:** [D24](../../../decisions/d24-data-em-anomalies.md). Rules for every task (where things run, uv,
check commands, commits): [index.md](index.md#rules-for-every-task).

## Global Constraints
- Branch `feat/data-em-anomalies` from `feat/chat-route-trace` (commit `e354f91`) on the testbed.
- Never write to ClickHouse. Every query passes values as parameters (`{name:Type}` placeholders), never by
  string formatting.
- IMSI, MSISDN, IMEI never leave ClickHouse: queries select only aggregates and codes.
- Success: `status_type = 12`. Failure: any other `status_type`. All `op_code` values count.
- Rules: `thresholds` rows with `status = 1`; de-duplicate on every field except `threshold_id`,
  `kpi_threshold_name`, `username`, `created_date`, `updated_date` (keep the lowest `threshold_id`).
- Settings defaults: `SENTINEL_BATCH_POLL_S=900`, `SENTINEL_BATCH_SETTLE_S=1800`,
  `SENTINEL_EM_MIN_EVENTS=100`, `SENTINEL_EM_TREND_MODE=relative_prev_hour`,
  `SENTINEL_BATCH_EMAIL_BACKFILL=false`, `SENTINEL_INSIGHTS_COLLECTION=data_insights`.
- ClickHouse query settings sent unless `SENTINEL_CLICKHOUSE_SEND_LIMITS=false` (a `readonly=1` account
  cannot change settings): `readonly=1`, `max_execution_time=120`, `max_rows_to_read=60000000`.
- Dedup keys: `em_day:<par_date>:<rows>`, `index_em_day:<par_date>:<rows>`, `em_day_mail:<par_date>`.
- Point ids in `data_insights`: `uuid5(NAMESPACE_URL, "sentinel:" + key)` with keys `table:<db>.<table>`,
  `day:data_em:<par_date>`, `anomaly:<anomalies.id>`.
- Database and table names: `roam353_report_celcom`, `data_em`, `data_em_local`, `thresholds`,
  `sys_operator_profile`, `sys_country_profile`, `repdata_status_type_status`, `repdata_op_code`, `repdata_rat`.

## Review Focus
1. A day caught while still loading: discovery must not queue it until its row count is unchanged for
   the settle time (Task 8 `test_unsettled_day_waits`).
2. Zero or tiny traffic in the earlier hour (division by zero, 3→1 "drops"): skipped below the minimum
   (Task 6 `test_below_min_events_skipped`, `test_zero_previous_rate_skipped`).
3. Codes missing from the lookup tables (a new country, a status with no description): text falls back to
   `MCC <n>` / the raw code, never fails (Task 5 `test_unknown_codes_fall_back`).
4. ClickHouse down or timing out mid-job: `SourceError`, the job retries, nothing half-written
   (Task 7 `test_source_error_writes_nothing`).
5. A chat question about a date with no data: the answer says there is no data for it instead of borrowing
   another day's numbers (Task 11 `test_unknown_date_says_no_data`).

---

### Task 1: Remove the phase 3 ClickHouse checks

**Files:**
- Delete: `src/sentinel/handlers/clickhouse_check.py`, `src/sentinel/rules/` (all), `config/rules/`,
  `clickhouse/`, `tests/integration/test_checks_flow.py`, `tests/unit/test_rules.py`
- Modify: `src/sentinel/worker/registry.py` (drop `clickhouse_check`), `src/sentinel/scheduler/main.py`
  (rule loop removed; `run` keeps its signature and only waits on `stop` until Task 8),
  `src/sentinel/settings.py` (drop `rules_file`), `src/sentinel/handlers/incident_flow.py` (docstring),
  `tests/integration/test_indexing.py`, `tests/integration/test_chatbot.py` (ClickHouse fixtures only),
  `compose.yaml` (drop the rules volume/env of `scheduler` and `worker-checks` if present), `README.md`
- Create: `migrations/versions/0003_close_clickhouse_incidents.py`

- [ ] **Step 1:** `git switch -c feat/data-em-anomalies feat/chat-route-trace`.
- [ ] **Step 2:** Delete and edit the files above; `grep -rni "clickhouse_check\|rules_file\|config/rules" src tests compose*.yaml` returns nothing.
- [ ] **Step 3:** Migration 0003, `upgrade()`: `UPDATE incidents SET status='resolved', resolved_at=UTC_TIMESTAMP(6), detail=JSON_SET(detail,'$.closed_by','migration 0003: ClickHouse checks removed') WHERE source='clickhouse' AND status='problem'`; `downgrade()` does nothing.
- [ ] **Step 4:** `uv run sentinel settings --example`; run the check commands. Expected: all pass (fewer tests).
- [ ] **Step 5:** Commit `refactor: remove the phase 3 ClickHouse threshold checks`.

### Task 2: ClickHouse source for the cluster

**Files:**
- Modify: `src/sentinel/sources/clickhouse.py` (rewrite), `src/sentinel/settings.py`
- Test: `tests/unit/test_clickhouse_source.py`

**Interfaces:**
- Produces: `SourceError`; `class QueryClient(Protocol): def query(self, query: str, parameters: dict[str, Any] | None = None, settings: dict[str, Any] | None = None) -> Any`;
  `make_client(settings: Settings) -> QueryClient`;
  `query_rows(client: QueryClient, settings: Settings, sql: str, params: dict[str, Any]) -> list[tuple[Any, ...]]`.
- Settings added: `clickhouse_url: str = "https://10.168.49.13:8443"`, `clickhouse_fallback_url: str | None = "https://10.168.49.14:8443"`, `clickhouse_user: str = "sentinel_ro"`, `clickhouse_verify_tls: bool = False`, `clickhouse_ca_file: str | None = None`, `clickhouse_send_limits: bool = True`, `clickhouse_timeout_s: float = 150`, plus the batch/EM settings in Global Constraints.

- [ ] **Step 1: Write the failing tests**
```python
def test_query_rows_sends_params_and_limits():
    fake = FakeClient(rows=[(1, 2)])
    assert query_rows(fake, make_settings(), "SELECT {d:Int32}", {"d": 20260805}) == [(1, 2)]
    assert fake.calls[0]["parameters"] == {"d": 20260805}
    assert fake.calls[0]["settings"] == {"readonly": 1, "max_execution_time": 120, "max_rows_to_read": 60000000}

def test_no_limits_for_readonly_account():
    fake = FakeClient(rows=[])
    query_rows(fake, make_settings(clickhouse_send_limits=False), "SELECT 1", {})
    assert fake.calls[0]["settings"] is None

def test_client_error_is_source_error_without_password():
    fake = FakeClient(error=RuntimeError("auth failed for secret-pw"))
    with pytest.raises(SourceError) as err:
        query_rows(fake, make_settings(clickhouse_password="secret-pw"), "SELECT 1", {})
    assert "secret-pw" not in str(err.value)

def test_make_client_tries_fallback(monkeypatch): ...  # first get_client raises, second host is used
```
- [ ] **Step 2:** `uv run pytest tests/unit/test_clickhouse_source.py -v` → FAIL (import error).
- [ ] **Step 3:** Implement. `make_client` passes `verify=settings.clickhouse_verify_tls`, `ca_cert=settings.clickhouse_ca_file`; if `verify_tls` is false it logs one warning. On connect failure it tries `clickhouse_fallback_url` once. `SourceError` text is `f"{type(exc).__name__}"` plus the ClickHouse error code if present, never the message of an auth error (strip the password if it appears).
- [ ] **Step 4:** Tests pass; check commands pass.
- [ ] **Step 5:** Commit `feat: ClickHouse source with parameters and read-only limits`.

### Task 3: Tables and migration

**Files:**
- Modify: `src/sentinel/db/tables.py`
- Create: `migrations/versions/0004_data_em_anomalies.py` (autogenerate, then review)
- Test: `tests/integration/test_migration.py` (extend)

**Interfaces — Produces (SQLAlchemy Core tables):**
- `source_batches`: `source String(64)`, `par_date Integer`, `rows BigInteger`, `max_modified DATETIME(6)`, `first_seen_at DATETIME(6)`, `changed_at DATETIME(6)`, `status String(16)` (`seen|queued|done`), `processed_rows BigInteger NULL`, `processed_at DATETIME(6) NULL`, `backfill Boolean`; PK `(source, par_date)`.
- `em_hourly`: `par_date Integer`, `hour SmallInteger`, `mcc_ref Integer`, `mnc_ref String(16)` (`""` = all operators), `rat_type Integer` (`-1` = all), `local_mnc String(16)` (`""` = all home networks), `total BigInteger`, `success BigInteger`; PK on the six key columns.
- `em_hourly_failures`: same six keys + `status_type SmallInteger`, `status String(32)`, `count BigInteger`; PK on the eight.
- `anomalies`: `id BigInteger PK auto`, `source String(64)`, `rule_id Integer`, `subject_key String(128)`, `window_start DATETIME(6)`, `window_end DATETIME(6)`, `par_date Integer`, `method String(16)` (`rule`), `metric String(32)`, `value Float`, `comparison_value Float`, `change_pct Float`, `threshold String(16)`, `severity SmallInteger`, `detail JSON` (names, rule name, top failures), `indexed_at DATETIME(6) NULL`; UNIQUE `(source, rule_id, subject_key, window_start)`; INDEX `(par_date)`.

- [ ] **Step 1:** Extend `test_migration.py`: after upgrade, the four tables exist with the unique key on `anomalies`; downgrade to 0003 drops them.
- [ ] **Step 2:** Run → FAIL.
- [ ] **Step 3:** Add tables; `uv run alembic revision --autogenerate --rev-id 0004 -m data_em_anomalies`; review; `uv run ruff check --fix . && uv run ruff format .`.
- [ ] **Step 4:** Test passes; check commands pass.
- [ ] **Step 5:** Commit `feat: tables for batches, hourly aggregates and anomalies`.

### Task 4: Threshold rules

**Files:**
- Create: `src/sentinel/anomaly/__init__.py`, `src/sentinel/anomaly/rules.py`
- Test: `tests/unit/test_threshold_rules.py`

**Interfaces — Produces:**
- `@dataclass(frozen=True) class Threshold: value: float; percent: bool` and `parse_threshold(text: str) -> Threshold | None` (accepts `^[+-]?\d+(\.\d+)?%?$` after strip; else None).
- `@dataclass(frozen=True) class Rule: id: int; name: str; metric: str; rat: int; mcc_ref: int; mnc_ref: str; local_mnc: str; operator: str; threshold: Threshold; severity: int`; `subject_key` property `f"{mcc_ref}:{mnc_ref}:{rat}:{local_mnc}"`.
- `RULES_SQL: str` (selects the `thresholds` columns with `status = 1`).
- `load_rules(rows: list[tuple[Any, ...]]) -> tuple[list[Rule], dict[str, int]]`: rules plus skipped counts by reason: `duplicate`, `unsupported_comparison` (not `compare_to_trend`, or window/comparison not `1 hour`), `unsupported_metric` (not one of `LoginSuccessRate`, `LoginSuccessCount`, `LoginTotalCount`, `LoginFailureCount`), `bad_threshold`, `bad_operator` (not `<` or `>`).

- [ ] **Step 1: Write the failing tests**
```python
@pytest.mark.parametrize("text,expected", [("-70%", Threshold(-70, True)), ("+1400", Threshold(1400, False)),
    (" -5 % ", None), ("", None), ("70%%", None), ("abc", None)])
def test_parse_threshold(text, expected): assert parse_threshold(text) == expected

def test_load_rules_dedups_and_counts_skips():
    rules, skipped = load_rules([row(id=34), row(id=99), row(id=35, comparison_type="compare_to_threshold"),
                                 row(id=36, threshold_value="x"), row(id=37, metric="LogoutTotalCount")])
    assert [r.id for r in rules] == [34]
    assert skipped == {"duplicate": 1, "unsupported_comparison": 1, "bad_threshold": 1, "unsupported_metric": 1}
```
(`row(**over)` builds a tuple in `RULES_SQL` column order from rule 34 seen on the cluster: LoginSuccessRate, rat 3000, mcc 420, mnc "", local 502/19, 1 hour, compare_to_trend, 1 hour, `<`, `-70%`, severity 1.)
- [ ] **Step 2:** Run → FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: read the product's threshold rules`.

### Task 5: Day aggregation and roll-up

**Files:**
- Create: `src/sentinel/anomaly/em_source.py`
- Test: `tests/unit/test_em_source.py`

**Interfaces:**
- Consumes: `query_rows` (Task 2).
- Produces:
  - `Key = tuple[int, str, int, str]` = `(mcc_ref, mnc_ref, rat_type, local_mnc)`; `""`/`-1` mean "all".
  - `@dataclass class Counts: total: int; success: int`.
  - `@dataclass class DayData: par_date: int; hourly: dict[Key, dict[int, Counts]]; prev_hour23: dict[Key, Counts]; failures: dict[tuple[Key, int], list[tuple[int, str, int]]]` (top 5 `(status_type, status, count)` per key and hour).
  - `@dataclass class Names: countries: dict[int, str]; operators: dict[tuple[int, str], str]; mvno_parent: dict[str, str]; statuses: dict[tuple[int, str], str]; op_codes: dict[int, str]; rats: dict[int, str]` and `load_names(client, settings) -> Names` (`mvno_parent` from `sys_operator_profile` where `mcc_ref = 502`: `mnc_ref -> mnc`).
  - `fetch_day(client, settings, par_date: int, names: Names) -> DayData`.
  - Helpers `country(names, mcc) -> str` (`"MCC <n>"` fallback), `status_text(names, st, s) -> str` (`"<st>/<s>"` fallback).
- Queries (both on the Distributed table, `WHERE par_date = {d:Int32}`, the hourly one also `OR (par_date = {p:Int32} AND tx_hour = 23)`): group by `par_date, tx_hour, mcc_ref_primary, mnc_ref_primary, rat_type, local_mnc_ref` with `count()`, `countIf(status_type = 12)`; failures group by the same plus `status_type, status` `WHERE status_type != 12`, `ORDER BY count() DESC LIMIT 5 BY par_date, tx_hour, mcc_ref_primary, rat_type, local_mnc_ref` (country level).
- Roll-up in Python: map `local_mnc` through `mvno_parent`, then add the "all" variants (`mnc_ref=""`, `rat=-1`, `local_mnc=""`) by summing.

- [ ] **Step 1: Write the failing tests** (fake client returns fixed rows per SQL):
  `test_rollup_mvno_into_parent` (rows for local 1956 and 19 → one key with local "19", summed),
  `test_all_variants_summed` (key `(510, "", -1, "")` = sum of every row for MCC 510),
  `test_prev_hour23_separate` (rows of the previous date land in `prev_hour23`, not `hourly`),
  `test_unknown_codes_fall_back` (`country(names, 999) == "MCC 999"`, `status_text(names, 8, "777") == "8/777"`),
  `test_queries_use_parameters` (no date digits inside any SQL string sent).
- [ ] **Step 2:** Run → FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: aggregate a data_em day per hour, roll MVNOs into Celcom`.

### Task 6: Rule evaluation

**Files:**
- Create: `src/sentinel/anomaly/evaluate.py`
- Test: `tests/unit/test_evaluate.py`

**Interfaces:**
- Consumes: `Rule` (Task 4), `DayData`, `Counts`, `Key` (Task 5).
- Produces: `@dataclass(frozen=True) class Breach: rule: Rule; hour: int; value: float; comparison_value: float; change_pct: float` and
  `evaluate(rules: list[Rule], day: DayData, min_events: int, mode: str) -> list[Breach]`.
- Metric per hour from `Counts`: `LoginSuccessRate = success/total*100`, `LoginSuccessCount = success`, `LoginTotalCount = total`, `LoginFailureCount = total - success`. Rule key → `Key`: `(mcc_ref, mnc_ref, rat, local_mnc)`.
- Comparison hour: `relative_prev_hour`/`points_prev_hour` → hour−1, hour 0 uses `prev_hour23` (absent → no comparison). `relative_same_hour_prev_day` raises `NotImplementedError` until step 2 needs it *(it requires the previous day's full hours; left out to keep YAGNI)* — settings validation rejects it for now.
- Change: relative `(v - c) / c * 100`; points `v - c` (rates only). Skip when the comparison hour's `total < min_events` or `c == 0`. Percent threshold compares the change; absolute threshold compares `v - c`. Breach when `change < threshold.value` for `<`, `>` for `>`.

- [ ] **Step 1: Write the failing tests**
```python
def test_rate_drop_breaches():           # 81% -> 19%, total 500 -> 500: one Breach, change_pct ≈ -76.5
def test_small_drop_does_not_breach():   # 81% -> 60%
def test_below_min_events_skipped():     # previous hour total 3, success 3 -> 1
def test_zero_previous_rate_skipped():   # previous rate 0
def test_hour_zero_uses_prev_day_23():   # prev_hour23 present -> compared; absent -> no breach
def test_count_metric_and_points_mode(): # LoginSuccessCount 1000 -> 200 breaches; points mode on rate 80 -> 5 = -75
def test_no_data_for_rule_subject():     # rule key absent from day -> []
```
- [ ] **Step 2:** FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: evaluate trend rules against hourly data_em metrics`.

### Task 7: `em_day` job

**Files:**
- Create: `src/sentinel/handlers/em_day.py`, `src/sentinel/anomaly/repository.py`
- Modify: `src/sentinel/worker/registry.py`
- Test: `tests/integration/test_em_day.py`

**Interfaces:**
- Consumes: Tasks 2-6; `enqueue` (`queue/repository.py`).
- Produces: `handle_em_day(ctx: HandlerContext, payload: dict[str, Any]) -> None`, payload `{"par_date": int, "rows": int, "backfill": bool}`; repository functions `replace_day(conn, day: DayData) -> None` (delete then insert `em_hourly` and `em_hourly_failures` for the date), `upsert_anomalies(conn, par_date: int, breaches: list[Breach], names: Names, day: DayData) -> list[int]` (insert … ON DUPLICATE KEY UPDATE; delete rows of that `par_date` whose key is no longer breached), `mark_done(conn, source: str, par_date: int, rows: int) -> None`, `anomalies_for(conn, par_date: int, mcc_ref: int | None = None) -> list[Row]`.
- Window times: `window_start = datetime(Y, M, D, hour, tzinfo=UTC)`, `window_end = +1 h` (UTC assumed, *unverified*).
- `detail` JSON: `country`, `operator`, `rat_name`, `home_network`, `rule_name`, `top_failures` `[{"code": "8/5420", "name": "UNKNOWN_EPS_SUBSCRIPTION", "count": n, "previous": m}]`.
- After writing, the handler queues `index_em_day` (lane `slow`, key `index_em_day:<par_date>:<rows>`) and, unless `backfill` and not `settings.batch_email_backfill`, `em_day_mail` (lane `alerts`, key `em_day_mail:<par_date>`). Source (ClickHouse) calls go through an injectable `ctx`-level factory so tests pass a fake: module attribute `SOURCE_FACTORY = make_client`.

- [ ] **Step 1: Write the failing tests** (fake source with one rule and one drop):
  `test_day_stored_and_anomaly_recorded` (em_hourly rows, 1 anomaly with detail.top_failures[0]["name"] == "UNKNOWN_EPS_SUBSCRIPTION"),
  `test_rerun_changes_nothing` (run twice: same row counts, same anomaly id),
  `test_cleared_breach_removed_on_rerun` (second run with no drop → 0 anomalies),
  `test_follow_up_jobs_queued` (`index_em_day` and `em_day_mail` once each; with `backfill=True` no mail job),
  `test_source_error_writes_nothing` (fake raises `SourceError` → exception propagates, tables empty).
- [ ] **Step 2:** FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: em_day job stores hourly data and anomalies`.

### Task 8: Batch discovery in the scheduler

**Files:**
- Create: `src/sentinel/scheduler/batches.py`
- Modify: `src/sentinel/scheduler/main.py`, `src/sentinel/cli.py` (scheduler docstring)
- Test: `tests/integration/test_batches.py`

**Interfaces:**
- Produces: `PARTS_SQL` (`SELECT partition_id-derived par_date, sum(rows), max(modification_time) FROM system.parts WHERE database = {db:String} AND table = {t:String} AND active GROUP BY par_date`; take `par_date` as `toInt32(splitByChar('-', partition_id)[1])` and check it on the cluster in Step 3 against `SELECT DISTINCT par_date FROM data_em`);
  `discover(conn: Connection, parts: list[tuple[int, int, datetime]], now: datetime, settle_s: int, first_run: bool) -> list[int]` returns the dates queued.
- Rules: unknown date → insert `seen` (`backfill = first_run`); row count differs from the stored one → update rows, `changed_at = now`, status `seen`; status `seen` and `now - changed_at >= settle_s` → enqueue `em_day` (lane `checks`, key `em_day:<d>:<rows>`), status `queued`, and if date `d+1` (calendar next day) is `done`, enqueue it again with its own rows. `first_run` = `source_batches` has no row for the source.
- `run()` polls every `batch_poll_s` (sleeping in `TICK_S` steps so SIGTERM is quick); a `SourceError` logs and waits for the next poll.

- [ ] **Step 1: Write the failing tests:**
  `test_new_day_waits_then_queues` (seen at t, not queued at t+1799 s, queued at t+1800 s),
  `test_unsettled_day_waits` (rows change at t+1000 → settle restarts),
  `test_changed_day_requeues_and_next_day` (done day 0805 changes → `em_day:20260805:<new>` and `em_day:20260806:<rows>` queued),
  `test_first_run_marks_backfill` (all dates of the first poll carry `backfill: true` in the payload; dates first seen later carry `false`),
  `test_merge_only_change_ignored` (same rows, newer modification time → nothing queued).
- [ ] **Step 2:** FAIL.  **Step 3:** Implement; verify `PARTS_SQL` against the real cluster once (read-only).  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: scheduler discovers settled data_em batches`.

### Task 9: `data_insights` in Qdrant

**Files:**
- Create: `src/sentinel/handlers/index_em_day.py`, `src/sentinel/anomaly/texts.py`
- Modify: `src/sentinel/worker/registry.py`
- Test: `tests/unit/test_insight_texts.py`, `tests/integration/test_index_em_day.py` (needs Qdrant)

**Interfaces:**
- Produces: `point_id(key: str) -> str` (uuid5 per Global Constraints); `table_card_text() -> str` (fixed text from D24 "What the data looks like", no numbers that change); `day_summary_text(par_date: int, conn: Connection, names: Names) -> tuple[str, dict[str, Any]]`; `anomaly_text(row) -> tuple[str, dict[str, Any]]`; `handle_index_em_day(ctx, payload)` with payload `{"par_date": int}`.
- Payload fields on every point: `kind` (`table|day|anomaly`), `text`, `par_date` (day/anomaly), `anomaly_id`, `mcc_ref`, `country`, `rat_name`, `metric`, `value`, `comparison_value`, `change_pct`, `window_start` (ISO) (anomaly only); day: `total`, `success_rate`, `by_rat`, `by_op_code`, `top_countries`, `top_failures`, `anomaly_count`, `rules_skipped`.
- Day summary reads only MariaDB (`em_hourly`, `em_hourly_failures`, `anomalies`), not ClickHouse. Embeds in batches of 16 texts. Sets `anomalies.indexed_at`. Points for anomalies of that date that were deleted in Task 7 are deleted from Qdrant (filter `kind = anomaly AND par_date = d`, ids not in the current set).
- Anomaly text format (exact):
  `"{date} {HH}:00-{HH+1}:00 UTC, {country}, {rat_name}, home network {home}: {metric_words} {value} vs {comparison_value} the hour before ({change_pct:+.0f}%, rule {rule_id} '{rule_name}'). Top failures: {code} {name} {count} (was {previous}); …"` where `metric_words` is `login success rate` (values with `%`, one decimal) or `login success count`.

- [ ] **Step 1:** Unit tests for the three texts (exact string for one anomaly; no 15-digit number in any text, i.e. no IMSI-like value); integration test: index a stored day → 1 table point, 1 day point, n anomaly points; rerun → same ids, same count; an anomaly removed → its point removed.
- [ ] **Step 2:** FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: embed data_em cards, day summaries and anomalies`.

### Task 10: Summary email

**Files:**
- Create: `src/sentinel/handlers/em_day_mail.py`
- Modify: `src/sentinel/notify/messages.py` (`render_em_day(par_date, anomalies, skipped, settings) -> EmailMessage`), `src/sentinel/worker/registry.py`, `src/sentinel/settings.py` (`chat_url: str | None = None`)
- Test: `tests/unit/test_messages.py` (extend), `tests/integration/test_em_day_mail.py`

- [ ] **Step 1: Failing tests:** subject `[Sentinel] data_em 2026-08-05: <n> anomalies`; body lists count by severity, top 10 sorted by `change_pct` ascending, rules skipped by reason, and `chat_url` when set; plain text only; no email when the day has 0 anomalies; second run of the same job sends nothing (dedup via `notifications` row with `job_id`, same as `notify_email`).
- [ ] **Step 2:** FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: one summary email per data_em day`.

### Task 11: Chatbot answers from `data_insights`

**Files:**
- Modify: `src/sentinel/chatbot/retrieval.py`, `src/sentinel/chatbot/graph.py`, `src/sentinel/web/app.py`, `src/sentinel/web/static/chat.js`
- Test: `tests/unit/test_retrieval.py`, `tests/unit/test_date_filter.py`, `tests/integration/test_chatbot.py`, `tests/integration/test_web.py`

**Interfaces:**
- Produces: `@dataclass(frozen=True) class Insight: key: str; kind: str; score: float; text: str; anomaly_id: int | None; par_date: int | None`;
  `search_insights(qc, collection, vector, limit=6, par_date: int | None = None, mcc_ref: int | None = None) -> tuple[list[Insight], list[Insight]]` (same `MIN_SCORE` split; Qdrant filter on `par_date`/`mcc_ref` when given);
  `question_date(question: str, known_years: set[int]) -> int | None` (recognises `2026-08-05`, `5 Aug`, `5 August`, `Aug 5`; a day-month without a year takes the year from `known_years` when it is unique);
  `Answer.anomaly_ids: list[int]`; `/api/chat` response gains `anomaly_ids`.
- `retrieve_node`: searches `incident_context` as now and `data_insights`; when the question names a date, also lists that date's anomalies from MariaDB (`anomalies_for`, Task 7) as context, at most 10, strongest drop first; a route step `data insights` records counts, scores and the date filter.
- Prompt addition (exact): `"Numbers about data_em come only from the DATA records below. If no DATA record covers the date asked about, say there is no data for that date."`
- Chat page shows `anomaly_ids` next to `incident_ids` with `textContent`.

- [ ] **Step 1: Failing tests:** `question_date` cases (incl. `"yesterday"` → None, `"5/8"` → None); `search_insights` filter is passed; integration with a fake LLM that echoes its context: a question about 2026-08-05 includes the anomaly text; `test_unknown_date_says_no_data` (question about 2026-09-01: context holds no DATA record and the prompt line above is present); web response has `anomaly_ids`.
- [ ] **Step 2:** FAIL.  **Step 3:** Implement.  **Step 4:** Pass + checks.
- [ ] **Step 5:** Commit `feat: chatbot answers about data_em anomalies`.

### Task 12: Compose, settings and docs

**Files:**
- Modify (code repo): `compose.yaml` (`scheduler` and `worker-checks` in profile `checks` no longer need a test ClickHouse; comment on the read-only account), `.env.example` (regenerate), `README.md` (where-to-find table, phase 5 line)
- Modify (KB): `docs/architecture/design.md`, `overview.md`, `topology.md`, `code-layout.md`, `docs/concepts/metrics-monitoring.md`, `docs/concepts/ai-chatbot.md`, `docs/reference/database-schema.md`, `docs/reference/glossary.md` (LU, ULR, CLR, RAT, MVNO, batch day), `docs/decisions/d16-clickhouse-testenv.md` (superseded by D24), `d24-data-em-anomalies.md` (status built), `decisions/README.md`, `docs/tutorial/10-clickhouse-checks.md` (one note at the top pointing to D24; the tutorial's own small version stays), `CLAUDE.md` sections 5, 6, 9 (remove `setup_test_clickhouse.sh`, `config/rules/`; add `anomaly/`), this plan's status in `index.md`
- [ ] **Step 1:** Edit; `.env` on the testbed gets `SENTINEL_CLICKHOUSE_URL`, user and password (by hand, never printed).
- [ ] **Step 2:** `grep -rn "setup_test_clickhouse\|config/rules\|clickhouse_check" ` over both repos' docs returns only D16 and history files.
- [ ] **Step 3:** Commit code repo `docs: phase 5 in README and compose`; KB `docs: phase 5 data_em anomalies as built`.

### Task 13: End to end on the real cluster (read-only)

- [ ] **Step 1:** `docker compose --profile core --profile checks --profile mail-test up -d --build` with `SENTINEL_BATCH_EMAIL_BACKFILL=true`, `SENTINEL_BATCH_SETTLE_S=60`, Mailpit as SMTP; `docker compose --profile tools run --rm app migrate`.
- [ ] **Step 2:** Within about 2 poll cycles: 8 `em_day` jobs done; `SELECT par_date, sum(total) FROM em_hourly WHERE mcc_ref… "all" rows GROUP BY par_date` equals ClickHouse `SELECT par_date, count() FROM data_em GROUP BY par_date` (20,191,839 for 20260801 … 20,270,242 for 20260808).
- [ ] **Step 3:** Record anomaly counts per day and the rules-skipped counts; Mailpit holds 8 emails at most (days with anomalies); Qdrant `data_insights` has 1 table point + 8 day points + one per anomaly.
- [ ] **Step 4:** On the chat page ask "what went wrong on 5 August?", "why was <top country> flagged?", "anything on 1 September?"; the answers quote stored numbers and the last says there is no data.
- [ ] **Step 5:** Stop Mailpit; set `SENTINEL_BATCH_SETTLE_S` back to 1800 and `BATCH_EMAIL_BACKFILL` to false; record the sign-off (numbers, timings, ClickHouse query durations) in this file; merge into `main`, tag `v0.5.0` after the user agrees.
