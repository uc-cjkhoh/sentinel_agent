---
components: [scheduler, worker, clickhouse, qdrant, chatbot]
status: built (phase 5, merged, tag v0.5.0)
---
# D24: Anomalies in `roam353_report_celcom.data_em`, explained on the chat page

> **Approved and built 2026-12-17** ([phase 5 plan](../development/backlog/implementation-plan/phase-5-data-em-anomalies.md)). It replaces the phase 3 ClickHouse threshold checks
> and supersedes [D16](d16-clickhouse-testenv.md). Items marked *(builder's call)* can change without asking;
> *unverified* means inferred from the data, not confirmed by the roam353 team.

## Intent
Transaction data lands in ClickHouse in batches. Sentinel Agent should find anomalies in each new batch and
let a user ask about them on the chat page ("what went wrong on 5 August?", "why was Indonesia flagged?") and
get the anomaly's details: subject, time, actual and comparison values, and the failure codes behind it.

## Scope (user's decisions)
- **Remove** every current ClickHouse feature first: YAML threshold rules, `clickhouse_check`, the test
  ClickHouse, their tests and docs.
- **Source:** the ClickHouse cluster `ch_cluster` (10.168.49.13 and .14, one shard, two replicas, v26.8),
  database `roam353_report_celcom`, table **`data_em` only**. All `test_*` databases are out of scope.
- **Batches:** data is not live; it arrives in batches. The present 8 days (2026-08-01 to 08-08, about
  20M rows a day, loaded 2026-12-07) are test data, and must go through the same path as a production batch.
- **Detection, step 1:** the roam353 product's own rules in `roam353_report_celcom.thresholds`.
  **Step 2 (later, not in this build):** statistical baselines.
- **Success:** a `data_em` row with `status_type = 12` is a successful login; `status_type` 7 or 8 is a
  failure. **Every `op_code` counts** (LU, LC, GPRS LU, ULR, CLR, and the rare 7).

## Goals
1. Each new or changed `data_em` day is processed once, automatically, and re-processing it is harmless.
2. Every active rule that can be evaluated against `data_em` is evaluated for every hour of the day.
3. Each breach is stored as an anomaly with the numbers and top failure codes, and is searchable in Qdrant.
4. The chatbot answers questions about anomalies and days with numbers taken from stored records.

## Non-goals
- Other tables or databases; a catalog of the whole cluster (both later).
- Statistical baselines (step 2).
- The LLM writing SQL. Every query is fixed in code, with values passed as parameters. *Superseded for the chat
  page by [D26](d26-llm-data-agent.md) (on since 2026-12-18); the batch job still uses fixed queries.*
- `report_kpi` reproduction: its totals differ from `data_em` (30.6M LU attempts versus ~16M LU-type
  events on 5 Aug), so this design computes the rules' metrics from `data_em` itself.

## Must not happen
- Any write to ClickHouse. The given account `cj_khoh` has INSERT/ALTER/CREATE/DROP on `*.*`; see Access.
- IMSI, MSISDN or IMEI in MariaDB, Qdrant, prompts, emails or logs. Only aggregates leave ClickHouse.
- A single bad batch flooding the inbox.
- An unparseable rule being guessed at; it is skipped and counted.

## What the data looks like (seen 2026-12-17)
- `data_em_local` (ReplicatedMergeTree), Distributed `data_em`; partitions `(par_date, par_bound_type)`,
  `par_date` YYYYMMDD; every row has `par_bound_type = 2` (meaning *unverified*). Time columns `tx_date`
  (String `YYYY-MM-DD`), `tx_hour` (UInt32).
- `op_code`: 316 ULR 54%, 2 LU 19%, 317 CLR 12%, 3 LC 11%, 23 GPRS LU 5% (names from `repdata_op_code`).
- `rat_type`: 1004 LTE, 3000 5G NSA, 1001 GSM, 1000 UMTS, 0 Unknown (`repdata_rat`).
- Results: `status_type` 12 = RoamRMI result, codes 1-5 all "Success…", about 78% of rows; `status_type` 8
  = MAP/Diameter errors (5420 UNKNOWN_EPS_SUBSCRIPTION, 8 Roaming Not Allowed, 5012 UNABLE_TO_COMPLY,
  5004 ROAMING_NOT_ALLOWED, TIMEOUT, ABORT, …); `status_type` 7 rare. Names in `repdata_status_type_status`.
- Partner network: `mcc_ref_primary` / `mnc_ref_primary`. Home network: `local_mcc_ref` 502 with
  `local_mnc_ref` 19 (Celcom), 16 (Digi), or a Celcom MVNO (1952 Valyou, 1955 Tunetalk, 1956 XOX, 1958
  REDone, 1964 Yoodo); `sys_operator_profile` maps each MVNO to parent 502-19.
- About 22% of events fail every day, so failures are normal; an anomaly is a sudden change.

## The rules (`thresholds`, seen 2026-12-17)
- 2,096 active rows (`status = 1`), 2,086 distinct after removing exact duplicates.
- All are `compare_to_trend`, window 1 hour, compared with 1 hour earlier, operator `<`, value `-70%`,
  severity 1. Metrics: `LoginSuccessRate` (1,901) and `LoginSuccessCount` (195). Subject: partner country
  (`comparison_subject_mcc_ref`, `comparison_subject_mnc_ref` empty), one RAT (`metric_rat`), home network
  502-19 or 502-16.
- `metric_rat = 1006` (380 rules) is not in `repdata_rat` and never occurs in `data_em`: those rules never fire.
- On 5 Aug, **1,062 of 2,096 active rules** had matching `data_em` rows (same country, RAT and home MNC,
  before rolling MVNOs into 502-19). The rest have no traffic for their subject.
- Reading of the fields (*unverified*): a rule breaches for hour H when
  `(metric[H] - metric[H-1]) / metric[H-1] * 100 < -70` (relative change, against the hour just before).
  Until the roam353 team confirms, the reading is a setting, `SENTINEL_EM_TREND_MODE`:
  `relative_prev_hour` (default) or `points_prev_hour` (percentage-point drop, rates only) *(builder's
  call; a same-hour-previous-day mode is added only if the roam353 team says the rules mean that)*. The normal hour-to-hour swing in `data_em` is small
  (lowest hour 0.69M versus peak 0.91M events on 5 Aug), so the default should not fire on the daily cycle.

## Approaches
| Approach | Trade-offs | Result |
|---|---|---|
| A. The product's own rules from `thresholds` | Flags what operations already call a problem, explains clearly; covers only login metrics; field meaning *unverified* | **Step 1** (user's choice) |
| B. Statistical baseline per metric × country | No rules needed, covers volumes; thin baseline on 8 days, more false alarms, weaker explanations | **Step 2**, later |
| C. Both, labelled by method | Both strengths; most work | Chosen, built as A then B |

## Design
### Access to ClickHouse
- `clickhouse-connect` (already a dependency) over HTTPS port 8443 (8123 and 9000 are closed; 9440 open).
  Settings: `SENTINEL_CLICKHOUSE_URL=https://10.168.49.13:8443`, user, password (secret, `.env` only),
  timeout, and `SENTINEL_CLICKHOUSE_VERIFY_TLS`. The server's certificate is not trusted by default (curl
  needed `-k`) *(builder's call: verify against a CA file if one is supplied; otherwise off, logged once as a
  warning)*.
- Every query sends `readonly=1`, `max_execution_time=120` and `max_rows_to_read=60000000` as settings, so
  the app cannot write even with a read-write account. A read-only account is still requested before
  anything runs on a schedule.
- Failover to 10.168.49.14 *(builder's call: a second URL tried when the first does not connect)*.

### Batch discovery (scheduler)
- `sentinel scheduler` keeps running; its rule-file loop is replaced. Every
  `SENTINEL_BATCH_POLL_S` (default 900 s) it reads
  `system.parts` for `roam353_report_celcom.data_em_local` (active parts): per `par_date`, `sum(rows)` and
  `max(modification_time)`. Cheap, no table scan.
- A day is queued when it is new or its row count changed (late batch), and only once its row count has
  stayed the same for `SENTINEL_BATCH_SETTLE_S` (default 1800 s) *(builder's call: there is no known
  "load complete" marker; a half-loaded day would look like a drop in its last hours)*. Modification time
  alone does not count, since background merges change it. Job `em_day`, lane `checks`, dedup key
  `em_day:<par_date>:<rows>`. When day D is queued, day D+1 is queued again too if it was already processed,
  because its 00:00 hour is compared with D's 23:00.
- **First run:** days already present the first time discovery runs are processed as backfill: stored,
  indexed and searchable, but no email. `SENTINEL_BATCH_EMAIL_BACKFILL=true` turns email on for them (used
  for the 8 test days, with Mailpit catching the mail) *(builder's call)*.
- MariaDB table `source_batches` (`source`, `par_date`, `rows`, `max_modified`, `status`, `processed_at`)
  records what was seen and processed.

### `em_day` job (worker, lane `checks`)
1. **Aggregate** one day plus hour 23 of the day before (so 00:00 has a comparison; the first day ever seen
   has none). One query, grouped by `tx_hour`, `mcc_ref_primary`, `rat_type`, `local_mnc_ref`,
   with `count()` and `countIf(status_type = 12)`. A second query takes failure counts by the same keys plus
   `status_type`, `status`, top 5 per group (`LIMIT 5 BY`).
2. **Roll up** MVNO home networks into their parent (from `sys_operator_profile`), and add "all home
   networks" and "all RATs" totals, so every rule subject has a series. *(Rolling MVNOs into 502-19 is the
   builder's call, unverified.)*
3. **Store** hourly aggregates in MariaDB `em_hourly` (`par_date`, `hour`, `mcc_ref`, `rat_type`,
   `local_mnc`, `total`, `success`) and `em_hourly_failures` (same keys plus `status_type`, `status`,
   `count`). Upsert on the key, so a rerun replaces. About 50k rows a day.
4. **Evaluate** the active rules (read from `thresholds` at each run, de-duplicated). Supported:
   `compare_to_trend` with window 1 hour and comparison 1 hour; metrics `LoginSuccessRate`,
   `LoginSuccessCount`, `LoginTotalCount`, `LoginFailureCount`; `threshold_value` parsed strictly as
   `[+-]<number>[%]`. Anything else is skipped and counted per reason in the job log and the day summary.
   An hour is only compared when the earlier hour had at least `SENTINEL_EM_MIN_EVENTS` events (default
   100) *(builder's call)*, so 3→1 is not a −67% drop.
5. **Record** each breach in MariaDB `anomalies`: unique key `(source, rule_id, subject, window_start)`;
   columns rule id and name, metric, subject (mcc, country name, rat name, home network), window start/end
   (UTC; `tx_hour` is assumed UTC, *unverified*), value, comparison value, change %, threshold, severity,
   top failure codes with names, method `rule`. A rerun updates in place.
6. **Queue** `index_em_day` (lane `slow`) for the day, and the summary email (below).

### What goes into Qdrant
New collection `data_insights` *(builder's call: separate from `incident_context` so incidents and data
anomalies can be filtered apart)*; point id = UUID5 of the key, so reruns overwrite.
- **Table card** for `data_em` (purpose, columns that matter, code meanings, partitions), and one card per
  lookup table it uses. Written once, refreshed when the column list changes.
- **Day summary**, one per `par_date`: totals, success rate, split by RAT and op code, top 10 countries by
  volume and their success rates, top failure codes, number of anomalies, rules skipped and why. Exact
  numbers also in the payload.
- **Anomaly**, one per row of `anomalies`: a sentence such as "2026-08-05 14:00-15:00 UTC, Indonesia, LTE,
  Celcom: login success rate 19% vs 81% the hour before (−77%, rule 812 'LTE Success Ratio drop 70% by
  country'); top failures 5420 UNKNOWN_EPS_SUBSCRIPTION 31,204 (was 2,113)". Payload carries every field.

### Chat page
- Retrieval searches `data_insights` as well as `incident_context`, with the date and country in the question
  used as payload filters when they parse *(builder's call)*.
- The prompt tells the model to quote numbers only from retrieved payloads; the answer lists the anomaly ids
  used, as it does for incident ids now; the route trace gains the new retrieval step.
- One parameterised lookup in MariaDB for "list anomalies on <date> [for <country>]", so lists are complete
  and not limited to the top search hits *(builder's call)*.

### Warning email
One summary email per processed day that has at least one anomaly *(builder's call, as the user did not
choose)*: count by severity, top 10 by drop size, rules skipped, and the chat page address. Sent to
`SENTINEL_MAIL_TO`, like every warning. Dedup key `em_day_mail:<par_date>`: one email per day, the first
time it is processed; a reload updates the stored anomalies and the chat answers without another email.
No email per anomaly; the storm guard is not involved.

### Removal (before the new build)
- Code: `handlers/clickhouse_check.py`, `rules/`, `config/rules/`, `clickhouse/`, the scheduler's rule loop,
  the `clickhouse_check` registry entry, ClickHouse mentions in `incident_flow.py`, tests
  `tests/integration/test_checks_flow.py` and the ClickHouse parts of other tests. `sources/clickhouse.py`
  is rewritten, not removed.
- Open incidents with a `clickhouse` source are closed by a migration (they can never recover otherwise).
- Docs: phase 3 ClickHouse parts of design, topology, metrics-monitoring, code-layout, README, tutorial
  chapter 10; D16 marked superseded.
- The test ClickHouse container is not running on the testbed; its image and volumes, if any, are removed
  only after asking (shared host).

## Testing
- Unit: threshold parsing, rule de-duplication, rule evaluation (including the minimum-volume floor and the
  00:00 comparison), MVNO roll-up, summary text, point ids.
- Integration (MariaDB, Qdrant): `em_day` with a fake ClickHouse source returning fixed aggregates; reruns
  change nothing; changed row count queues a rerun.
- Real cluster, read-only, by hand: run discovery and `em_day` for the 8 days; check `em_hourly` totals
  against `SELECT count() … WHERE par_date = …`; ask the chat page about the anomalies found.

## Open before building
1. A read-only ClickHouse account (SELECT on `roam353_report_celcom` only, a server profile with limits).
2. The 14 files with uncommitted edits in the code repo on the testbed (chatbot route trace, web page, LLM
   client, compose): commit, keep aside, or discard. Nothing is built until this is answered.
3. Confirm with the roam353 team: rule semantics, `tx_hour` time zone, MVNO roll-up, `par_bound_type = 2`.
