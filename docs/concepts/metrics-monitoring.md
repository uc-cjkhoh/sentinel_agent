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

## Detection
Zabbix problems come from Zabbix's own triggers. ClickHouse checks in phase 3 are fixed thresholds per rule
(user decision); trend and anomaly detection is a later backlog item.

## Warnings
Users are warned in a Microsoft Teams channel through a one-way Workflows webhook
([D11](../decisions/d11-teams-phased-delivery.md)); behaviour rules (severity filter, storm guard) are in
[../architecture/design.md](../architecture/design.md#behaviour-rules).

## Open points
- How Zabbix delivers to the receiver: the design defaults to a webhook media type.

These are tracked in [../decisions/README.md](../decisions/README.md#open-questions).
