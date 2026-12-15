---
components: []
status: built (migrations 0001-0002)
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
| `job_type` | VARCHAR(64) | `zabbix_event`, `generic_event`, `notify_email`, `notify_digest`, `clickhouse_check`, `index_incident` |
| `lane` | VARCHAR(32) | `alerts`, `checks`, `slow` |
| `dedup_key` | VARCHAR(255) UNIQUE NULL, `utf8mb4_bin` | Receiver: `zabbix:<event_id>:<event_value>`, `<source>:<source_event_id>:<status>`. Worker: `notify:<incident id>:<kind>`, `digest:<slot end>` (or `digest:<slot end>:after:<job id>`). Scheduler: `check:<rule id>:<slot>`. NULL when repeats cannot happen |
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
| `detail` | JSON | Values and links (`item_value`, `event_url`, `trigger_id`, `recovery_item_value`); `event_ids`: every problem event the incident covers (a flap adds one); ClickHouse: `rule_id`, `value`, `comparison`, `threshold`, `recovery_value`; `recovery_only: true` for a placeholder recorded from a recovery whose problem was never seen |
| `indexed_at` | DATETIME(6) NULL | Last time it was saved to Qdrant |

## `notifications`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `incident_id` | BIGINT FK NULL | NULL for a summary (digest) email |
| `kind` | ENUM(`problem`,`resolved`,`digest`) | |
| `status` | ENUM(`sent`,`held`,`failed`) | `held` while the storm guard is active |
| `sent_at` | DATETIME(6) NULL | |
| `job_id` | BIGINT UNIQUE | The `notify_email` or `notify_digest` job that wrote it; unique, so a re-run job cannot send again |
| `digest_job_id` | BIGINT NULL | Set when a held row went out inside a digest; such rows are not counted again by the storm guard |

How long rows are kept *(builder's call)*: `done` jobs are deleted after 14 days, `dead` jobs after 90 days;
incidents and notifications are kept.
