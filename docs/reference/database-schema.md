---
components: []
status: proposed, not built
---
# Database schema (MariaDB)

**Proposed, not built.** Created by migration `0001_queue_incidents` ([../architecture/code-layout.md](../architecture/code-layout.md)).
Queue behaviour: [../decisions/d10-mariadb-queue.md](../decisions/d10-mariadb-queue.md).

## `jobs`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `job_type` | VARCHAR(64) | `zabbix_event`, `generic_event`, `notify_teams`, `clickhouse_check`, `index_incident` |
| `lane` | VARCHAR(32) | `alerts`, `checks`, `slow` |
| `dedup_key` | VARCHAR(255) UNIQUE NULL | e.g. `zabbix:<event_id>:<event_value>`; NULL for internal jobs |
| `payload` | JSON | Validated input; never secrets |
| `status` | ENUM(`pending`,`processing`,`done`,`dead`) | |
| `attempts` | INT | Incremented on each failure |
| `available_at` | DATETIME(6) | Not claimable before this time (backoff) |
| `locked_until` | DATETIME(6) NULL | Set when claimed; expired rows return to `pending` |
| `last_error` | TEXT NULL | Short error text, secrets redacted |
| `created_at`, `updated_at` | DATETIME(6) | |

Index: (`lane`, `status`, `available_at`) for the claim query.

## `incidents`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `source` | VARCHAR(32) | `zabbix`, `clickhouse`, or another component's name |
| `source_key` | VARCHAR(255) UNIQUE | Zabbix event ID of the problem, or rule ID plus subject |
| `trigger_key` | VARCHAR(255) indexed | `zabbix:<trigger_id>` or rule ID plus subject; finds a recent incident to reopen when flapping |
| `severity` | VARCHAR(16) | |
| `subject` | VARCHAR(255) | Host or monitored object |
| `title` | VARCHAR(512) | Trigger or rule name |
| `status` | ENUM(`problem`,`resolved`) | |
| `opened_at`, `resolved_at` | DATETIME(6) | `resolved_at` NULL while open |
| `flap_count` | INT | Re-fires within the storm window |
| `detail` | JSON | Values, links, context for indexing |
| `indexed_at` | DATETIME(6) NULL | Last upsert to Qdrant (phase 3) |

## `notifications`
| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK auto | |
| `incident_id` | BIGINT FK NULL | NULL for a digest card |
| `kind` | ENUM(`problem`,`resolved`,`digest`) | |
| `status` | ENUM(`sent`,`held`,`failed`) | `held` while the storm guard is active |
| `sent_at` | DATETIME(6) NULL | |
| `job_id` | BIGINT | The `notify_teams` job that sent it |

Retention *(builder's call)*: `done` jobs deleted after 14 days, `dead` jobs after 90 days; incidents and
notifications kept.
