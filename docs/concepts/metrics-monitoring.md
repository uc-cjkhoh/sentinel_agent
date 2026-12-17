---
components: [receiver, worker, handlers, incidents, notify, anomaly, scheduler, sources]
status: built (phases 2 and 5)
---
# Critical metrics monitoring

**Built: Zabbix and other components (phase 2), anomalies in ClickHouse batch data (phase 5,
[D24](../decisions/d24-data-em-anomalies.md)).** Source:
[proposal](../reference/proposal.md), feature 1. Rules in detail: [design](../architecture/design.md#behaviour-rules).

## What it does
Spots unusual metric values from several data sources and warns users by email when an application, module
or server is in a critical state.

## Data sources
| Source | What is watched | How it reaches Sentinel | Status |
|---|---|---|---|
| Zabbix | Resource use per application and server, TPS | Zabbix webhook media type `zabbix/sentinel_webhook.js` POSTs to `/webhooks/zabbix` ([D1](../decisions/d1-zabbix-monitoring.md)) | Built; tested against the Dockerised Zabbix 7.0.32 ([D15](../decisions/d15-dockerised-test-zabbix.md)) |
| Other components | Anything they detect themselves | `POST /events` (generic contract) | Built |
| Batch data (ClickHouse `roam353_report_celcom.data_em`) | Login success rate and counts per hour, partner country, RAT and home network, against the product's `thresholds` rules | `sentinel scheduler` finds settled batch days in `system.parts` and queues `em_day`; `worker-checks` runs it read-only | Built; run against the real cluster on the 8 test days (2026-08-01 to 08-08) |

## How an event becomes an email
1. The receiver checks the token and the body, adds one job (`zabbix_event` or `generic_event`), returns 202
   (200 for a repeat).
2. A worker on lane `alerts` opens, reopens or resolves an incident. Problems at or above
   `SENTINEL_MIN_SEVERITY` (default High) queue one `notify_email` job; lower ones are only stored.
3. The `notify_email` job applies the storm guard and sends a plain-text email through SMTP; a resolved email
   replies to the problem email so mail clients thread them.

## data_em anomalies
- **Source:** cluster `ch_cluster` (10.168.49.13, fallback .14), HTTPS 8443, database `roam353_report_celcom`,
  table `data_em` (one row per roaming signalling event, about 20M a day). Every query passes values as
  parameters and, unless `SENTINEL_CLICKHOUSE_SEND_LIMITS=false`, sends `readonly=1`,
  `max_execution_time=120`, `max_rows_to_read=60000000`. A write attempt is refused (code 164).
- **Batches:** every `SENTINEL_BATCH_POLL_S` (900 s) the scheduler reads `system.parts` (rows and modification
  time per `par_date`). A day is queued (`em_day`, key `em_day:<date>:<rows>`) once its row count has not
  changed for `SENTINEL_BATCH_SETTLE_S` (1800 s); a newer modification time with the same rows is a merge and
  is ignored. A reloaded day is queued again, and so is the next day if done (its 00:00 is compared with 23:00).
  A day that changed while its job ran stays open. A day whose `em_day` job died (`dead` after 8 tries) is
  queued once more with a new key, and an error is logged; if that retry dies too, the day is left `queued`
  with another error logged. To run it again by hand: delete its dead `em_day` jobs and set its
  `source_batches.status` to `seen` (no command for this yet). Each `em_day` job queues its own `index_em_day`. Days present on the very first poll are backfill: stored,
  indexed and searchable, no email unless `SENTINEL_BATCH_EMAIL_BACKFILL=true`. Table `source_batches`.
- **Metrics** per hour from `tx_hour` (taken as UTC, *unverified*): success = `status_type = 12`, every
  `op_code` counts. `LoginSuccessRate` = success / all, `LoginSuccessCount`, `LoginTotalCount`,
  `LoginFailureCount`. Grouped by partner country (`mcc_ref_primary`), operator, RAT and home network; Celcom
  MVNOs (502-1952 to 1964) roll into Celcom 502-19 (*unverified*); "all" variants are summed. Hour 23 of the
  day before is read too. Stored in `em_hourly` (country-level keys and operator keys a rule names) and the top
  5 failure codes per country, RAT, home network and hour in `em_hourly_failures`.
- **Rules:** the active rows of `thresholds` (2,096; 2,086 after exact duplicates). Kept: `compare_to_trend`,
  1-hour window, compared with 1 hour earlier, the four metrics above, operator `<` or `>`, threshold such as
  `-70%` or `+1400`; anything else is skipped and counted by reason. A breach is
  `(value - previous) / previous * 100 < -70` (`SENTINEL_EM_TREND_MODE=relative_prev_hour`, *unverified*;
  `points_prev_hour` is the other choice). Not compared: an hour with no rows, an earlier hour with fewer than
  `SENTINEL_EM_MIN_EVENTS` (100) events, a zero earlier value. Rules with RAT 1006 (5G SA) never fire:
  `data_em` has no such events.
- **Anomalies** (`anomalies`, unique per rule, subject and hour): values, change, threshold, severity, country,
  RAT and home network names, top failure codes with the earlier hour's counts. A rerun updates them and
  removes the day's ones no longer breached. Each anomaly, a day summary and table cards go into Qdrant
  `data_insights` ([ai-chatbot.md](ai-chatbot.md#data_em-records)).
- **Email:** one plain-text summary per day with anomalies (`em_day_mail:<date>`): count by severity, the 10
  largest changes, rules skipped, the chat page address (`SENTINEL_CHAT_URL`). A reload sends no new email.
- **Expect noise from near-zero rates:** many breaches are countries whose success rate is already near zero
  (for example 0.13% to 0%, counted as -100%). That is what the product's rules say; the minimum-volume
  floor counts events, not successes.

## Seen working on the testbed
Against the test Zabbix and the Mailpit test mailbox: problem and resolved emails, threaded; a trigger
firing and clearing three times inside 5 minutes sends one pair of emails (`flap_count` 2); a problem raised
while the worker was stopped is emailed once after restart; 12 events in a burst send 10 emails and one
digest of the rest; stopping the receiver raises the Zabbix self-monitoring problem within 3 minutes; a
recovery for a problem Sentinel never saw sends nothing. Phase 3 ClickHouse checks (removed in phase 5): seeding a breach sent the High
email 27 s later; seeding normal values sent the resolved email. The trend rule `api_tps_drop` (TPS below half
its level in the 20 minutes before) sent its breach email 16 s after the data dropped and its resolved email
after recovery. Final end-to-end run on `v0.4.0`: Zabbix problem and resolved emails (incident 19), ClickHouse
breach and resolved emails (incident 20), all indexed, the chatbot answered about #19 and #20, no errors in
any container log.

Phase 5, 2026-12-17, against the real cluster (8 test days, 2026-08-01 to 08-08, read only): the scheduler
queued all 8 days on its first poll (backfill, email forced on for the test, settle time 60 s); each `em_day`
took 4-6 s (ClickHouse about 2 s for about 20M rows). For every day the stored hourly totals equal the
ClickHouse row count (158,268,134 rows in all). 162 anomalies (18, 22, 22, 23, 19, 28, 14, 16 per day), all
severity 1; 2,086 rules checked, 10 duplicates skipped; 8 summary emails in Mailpit; `data_insights` holds
176 points (6 table cards, 8 day summaries, 162 anomalies), indexed at about 90 s per day. Most anomalies are
near-zero success rates falling to 0, as expected from the rules (for example Russian Federation GSM, home
Celcom, 0.13% to 0% with "Roaming Not Allowed" failures). The run found that `web` had no compose database
URL (every chat question failed with 503); fixed before sign-off.

## Not yet seen
- Delivery through the company SMTP relay (open question 9): only Mailpit has received mail so far.
- data_em on a schedule: `scheduler` and `worker-checks` are stopped until a read-only ClickHouse account
  exists ([blocked.md](../development/run-logs/blocked.md)). A new batch arriving, and a reloaded day, have
  only been seen in tests, not on the cluster.
- The meaning of the rules (`-70%` read as relative to the hour before), the `tx_hour` time zone, the MVNO
  roll-up and `par_bound_type` are *unverified* with the roam353 team.
