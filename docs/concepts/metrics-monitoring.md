---
components: []
status: proposed, not built
---
# Critical metrics monitoring

**Proposed, not built.** Source: [proposal](../reference/proposal.md), feature 1.

## What it does
Captures anomalous metric values from several data sources and warns users about critical application,
module or OS status.

## Data sources
| Source | What is watched | Notes |
|---|---|---|
| Database data (e.g. ClickHouse) | Trends and anomalies in data a user chooses to monitor | Which tables, which rules, and how ClickHouse is reached are open |
| Zabbix | Application-level resource usage | Collected by Zabbix ([D1](../decisions/d1-zabbix-monitoring.md)) |
| Zabbix | OS-level resource usage | |
| Zabbix | TPS (transactions per second) | |

## Open points
- What counts as an anomaly: fixed thresholds, Zabbix triggers, or statistical detection on trends.
- How Zabbix delivers to the receiver (webhook media type, API polling, or both).
- How the user is warned (channel and format).

These are tracked in [../decisions/README.md](../decisions/README.md#open-questions).
