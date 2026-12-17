---
components: []
status: built (migrations 0001-0004)
---
# Database schema (MariaDB)

**Built.** Migrations `0001_queue_incidents` (all three tables) and `0002_notification_digest_job` (`notifications.digest_job_id`).
Queue behaviour: [../decisions/d10-mariadb-queue.md](../decisions/d10-mariadb-queue.md). Key columns use
`utf8mb4_bin` so they compare byte for byte; the server default ignores case and accents and would treat two
different event ids as one.

## `jobs`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `job_type` | VARCHAR(64) | `zabbix_event`, `generic_event`, `notify_email`, `notify_digest`, `index_incident`, `em_day`, `index_em_day`, `em_day_mail` (`clickhouse_check` until phase 5) |
| `lane` | VARCHAR(32) | `alerts`, `checks`, `slow` |
| `dedup_key` | VARCHAR(255) UNIQUE NULL, `utf8mb4_bin` | Receiver: `zabbix:<event_id>:<event_value>`, `<source>:<source_event_id>:<status>`. Worker: `notify:<incident id>:<kind>`, `digest:<slot end>` (or `digest:<slot end>:after:<job id>`). Scheduler: `em_day:<date>:<rows>` (or `em_day:<date>:<rows>:after:<date before>:<its rows>` when a reload re-checks the next day). Worker after `em_day`: `index_em_day:<date>:<rows>`, `em_day_mail:<date>`. NULL when repeats cannot happen |
| `payload` | JSON | Checked input; never secrets |
| `status` | ENUM(`pending`,`processing`,`done`,`dead`) | |
| `attempts` | INT | Goes up by one each time a worker takes the job; also the worker's token for finishing it |
| `available_at` | DATETIME(6) | No worker takes it before this time (retry wait) |
| `locked_until` | DATETIME(6) NULL | Set when a worker takes it; past this time the row goes back to `pending` |
| `last_error` | TEXT NULL | Short error text, secrets hidden |
| `created_at`, `updated_at` | DATETIME(6) | |

Index: (`lane`, `status`, `available_at`) for the query that takes jobs.

## `incidents`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `source` | VARCHAR(32) | `zabbix`, `clickhouse`, or another component's name |
| `source_key` | VARCHAR(255) UNIQUE, `utf8mb4_bin` | `zabbix:<problem event id>`, `<source>:<source_event_id>`, or `clickhouse:<rule id>:<subject>:<opened at, ISO>` |
| `trigger_key` | VARCHAR(255) indexed, `utf8mb4_bin` | `zabbix:<trigger_id>`, `<source>:<subject>`, or `clickhouse:<rule id>:<subject>` (incident 18 on the testbed predates the prefix); finds a recent incident to reopen when flapping |
| `severity` | VARCHAR(16) | Lower-case Zabbix name: `not_classified`, `information`, `warning`, `average`, `high`, `disaster` |
| `subject` | VARCHAR(255) | Host or monitored object |
| `title` | VARCHAR(512) | Trigger or rule name |
| `status` | ENUM(`problem`,`resolved`) | |
| `opened_at`, `resolved_at` | DATETIME(6) | `resolved_at` NULL while open |
| `flap_count` | INT | Times it fired again within the storm window |
| `detail` | JSON | Values and links (`item_value`, `event_url`, `trigger_id`, `recovery_item_value`); `event_ids`: every problem event the incident covers (a flap adds one); `recovery_only: true` for a placeholder recorded from a recovery whose problem was never seen |
| `indexed_at` | DATETIME(6) NULL | Last time it was saved to Qdrant |

## `notifications`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `incident_id` | BIGINT FK NULL | NULL for a summary (digest) email |
| `kind` | ENUM(`problem`,`resolved`,`digest`,`data_day`) | `data_day`: the data_em summary email (no incident) |
| `status` | ENUM(`sent`,`held`,`failed`) | `held` while the storm guard is active |
| `sent_at` | DATETIME(6) NULL | |
| `job_id` | BIGINT UNIQUE | The `notify_email` or `notify_digest` job that wrote it; unique, so a re-run job cannot send again |
| `digest_job_id` | BIGINT NULL | Set when a held row went out inside a digest; such rows are not counted again by the storm guard |

## `source_batches` (phase 5)
One row per batch day of a ClickHouse table. Primary key (`source`, `par_date`).
| Column | Type | Notes |
|---|---|---|
| `source` | VARCHAR(64) | `roam353_report_celcom.data_em` |
| `par_date` | INT | `YYYYMMDD` |
| `rows`, `max_modified` | BIGINT, DATETIME(6) | Last seen in `system.parts` |
| `first_seen_at`, `changed_at` | DATETIME(6) | `changed_at` moves when `rows` changes; settle time counts from it |
| `status` | VARCHAR(16) | `seen`, `queued`, `done`; `done` only if the rows processed are the rows seen |
| `processed_rows`, `processed_at` | BIGINT NULL, DATETIME(6) NULL | Set by `em_day` |
| `backfill` | BOOL | Present on the very first poll: no email unless `SENTINEL_BATCH_EMAIL_BACKFILL` |
| `summary` | JSON NULL | `by_op_code`, `rules_total`, `rules_skipped` (by reason), `day` (totals and top countries) |

## `em_hourly`, `em_hourly_failures` (phase 5)
Hourly aggregates of `data_em`. Key (`par_date`, `hour`, `mcc_ref`, `mnc_ref`, `rat_type`, `local_mnc`); `""` in
`mnc_ref` or `local_mnc` and `-1` in `rat_type` mean "all"; hour `-1` is hour 23 of the day before. `em_hourly`
holds `total` and `success`; `em_hourly_failures` holds `status_type`, `status`, `count` (top 5 per country,
RAT, home network and hour). An `em_day` run replaces the day's rows.

## `anomalies` (phase 5)
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | Shown as `[A<id>]` to the chat model |
| `source`, `rule_id`, `subject_key`, `window_start` | | UNIQUE together; `subject_key` `mcc:mnc:rat:local` |
| `window_end`, `par_date` | DATETIME(6), INT (index) | |
| `method`, `metric`, `threshold` | VARCHAR | `compare_to_trend`, e.g. `LoginSuccessRate`, `-70%` |
| `value`, `comparison_value`, `change_pct` | FLOAT | This hour, the hour before, the change |
| `severity` | SMALLINT | From the rule |
| `detail` | JSON | Names (country, RAT, home network), events, top failure codes now and before |
| `indexed_at` | DATETIME(6) NULL | Last time it was saved to `data_insights` |

A rerun updates the day's anomalies and deletes those no longer breached.

Migration `0003` resolved every open `clickhouse` incident (`detail.closed_by` "migration 0003: ClickHouse checks removed") when the phase 3
checks were removed.

How long rows are kept *(builder's call)*: `done` jobs are deleted after 14 days, `dead` jobs after 90 days;
incidents and notifications are kept.
