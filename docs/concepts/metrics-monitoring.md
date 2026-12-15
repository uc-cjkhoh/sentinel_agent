---
components: [receiver, worker, handlers, incidents, notify]
status: Zabbix and generic events to email built (phase 2); ClickHouse checks planned (phase 3)
---
# Critical metrics monitoring

**Built for Zabbix and other components (phase 2); ClickHouse checks are phase 3.** Source:
[proposal](../reference/proposal.md), feature 1. Rules in detail: [design](../architecture/design.md#behaviour-rules).

## What it does
Spots unusual metric values from several data sources and warns users by email when an application, module
or server is in a critical state.

## Data sources
| Source | What is watched | How it reaches Sentinel | Status |
|---|---|---|---|
| Zabbix | Resource use per application and server, TPS | Zabbix webhook media type `zabbix/sentinel_webhook.js` POSTs to `/webhooks/zabbix` ([D1](../decisions/d1-zabbix-monitoring.md)) | Built; tested against the Dockerised Zabbix 7.0.32 ([D15](../decisions/d15-dockerised-test-zabbix.md)) |
| Other components | Anything they detect themselves | `POST /events` (generic contract) | Built |
| Database data (ClickHouse) | A value per rule compared with a fixed threshold | Scheduler queues `clickhouse_check` jobs | Phase 3 |

## How an event becomes an email
1. The receiver checks the token and the body, adds one job (`zabbix_event` or `generic_event`), returns 202
   (200 for a repeat).
2. A worker on lane `alerts` opens, reopens or resolves an incident. Problems at or above
   `SENTINEL_MIN_SEVERITY` (default High) queue one `notify_email` job; lower ones are only stored.
3. The `notify_email` job applies the storm guard and sends a plain-text email through SMTP; a resolved email
   replies to the problem email so mail clients thread them.

## Seen working on the testbed
Against the test Zabbix and the Mailpit test mailbox: problem and resolved emails, threaded; a trigger
firing and clearing three times inside 5 minutes sends one pair of emails (`flap_count` 2); a problem raised
while the worker was stopped is emailed once after restart; 12 events in a burst send 10 emails and one
digest of the rest; stopping the receiver raises the Zabbix self-monitoring problem within 3 minutes; a
recovery for a problem Sentinel never saw sends nothing.

## Not yet seen
Delivery through the company SMTP relay (open question 9): only Mailpit has received mail so far.
