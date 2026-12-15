---
components: [receiver, worker, handlers, incidents, notify, rules, scheduler, sources]
status: built (phases 2-3)
---
# Critical metrics monitoring

**Built: Zabbix and other components (phase 2), ClickHouse threshold checks (phase 3).** Source:
[proposal](../reference/proposal.md), feature 1. Rules in detail: [design](../architecture/design.md#behaviour-rules).

## What it does
Spots unusual metric values from several data sources and warns users by email when an application, module
or server is in a critical state.

## Data sources
| Source | What is watched | How it reaches Sentinel | Status |
|---|---|---|---|
| Zabbix | Resource use per application and server, TPS | Zabbix webhook media type `zabbix/sentinel_webhook.js` POSTs to `/webhooks/zabbix` ([D1](../decisions/d1-zabbix-monitoring.md)) | Built; tested against the Dockerised Zabbix 7.0.32 ([D15](../decisions/d15-dockerised-test-zabbix.md)) |
| Other components | Anything they detect themselves | `POST /events` (generic contract) | Built |
| Database data (ClickHouse) | A value per rule compared with a fixed threshold | `sentinel scheduler` queues a `clickhouse_check` job per rule and slot; `worker-checks` runs it as the read-only user | Built; tested against the test ClickHouse ([D16](../decisions/d16-clickhouse-testenv.md)) |

## How an event becomes an email
1. The receiver checks the token and the body, adds one job (`zabbix_event` or `generic_event`), returns 202
   (200 for a repeat).
2. A worker on lane `alerts` opens, reopens or resolves an incident. Problems at or above
   `SENTINEL_MIN_SEVERITY` (default High) queue one `notify_email` job; lower ones are only stored.
3. The `notify_email` job applies the storm guard and sends a plain-text email through SMTP; a resolved email
   replies to the problem email so mail clients thread them.

## ClickHouse rules
A rule file (`config/rules/example.yaml`, setting `SENTINEL_RULES_FILE`, mounted read-only into the containers)
lists rules (`api_tps_low`, a fixed threshold, and `api_tps_drop`, a trend: last 10 minutes against the 20 before): `id`, `description`, `query` (one `SELECT` returning one number; no `;` or comments), `interval_s`
(at least 60), `comparison` (`lt`, `le`, `gt`, `ge`), `threshold`, `severity`, `subject`. A breach opens an
incident (`source` `clickhouse`, `trigger_key` `clickhouse:<rule id>:<subject>`) unless one is open; the next value that is
not a breach resolves it; no value (no rows, NULL, NaN) changes nothing. Flapping and emails follow the same
rules as Zabbix events. The scheduler reloads the file when it changes and keeps the last good rules if the new
file is broken. Renaming or deleting a rule leaves an incident it opened open: resolve it by hand (no tool yet).

## Seen working on the testbed
Against the test Zabbix and the Mailpit test mailbox: problem and resolved emails, threaded; a trigger
firing and clearing three times inside 5 minutes sends one pair of emails (`flap_count` 2); a problem raised
while the worker was stopped is emailed once after restart; 12 events in a burst send 10 emails and one
digest of the rest; stopping the receiver raises the Zabbix self-monitoring problem within 3 minutes; a
recovery for a problem Sentinel never saw sends nothing. ClickHouse: seeding a breach sent the High
email 27 s later; seeding normal values sent the resolved email. The trend rule `api_tps_drop` (TPS below half
its level in the 20 minutes before) sent its breach email 16 s after the data dropped and its resolved email
after recovery. Final end-to-end run on `v0.4.0`: Zabbix problem and resolved emails (incident 19), ClickHouse
breach and resolved emails (incident 20), all indexed, the chatbot answered about #19 and #20, no errors in
any container log.

## Not yet seen
- Delivery through the company SMTP relay (open question 9): only Mailpit has received mail so far.
- Checks against the production ClickHouse (open question 4): `scheduler` and `worker-checks` are stopped
  until it is configured.
