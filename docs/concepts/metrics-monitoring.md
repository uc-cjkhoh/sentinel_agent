---
components: []
status: proposed, not built
---
# Critical metrics monitoring

**Planned, not built.** Source: [proposal](../reference/proposal.md), feature 1.

## What it does
Spots unusual metric values from several data sources and warns users when an application, module or server
is in a critical state.

## Data sources
| Source | What is watched | Notes |
|---|---|---|
| Database data (e.g. ClickHouse) | Trends and unusual values in data a user chooses to watch | Which tables, which rules, and how we connect to ClickHouse are open |
| Zabbix | Resource use per application | Collected by Zabbix ([D1](../decisions/d1-zabbix-monitoring.md)) |
| Zabbix | Resource use per server | |
| Zabbix | TPS (transactions per second) | |

## Detection
Zabbix problems come from Zabbix's own triggers. ClickHouse checks in phase 3 compare a value with a fixed
threshold per rule (user decision). Spotting trends and unusual patterns is a later backlog item.

## Warnings
Users are warned by email through the company SMTP relay
([D17](../decisions/d17-email-warnings-web-chat.md)); the rules for what gets sent (severity filter, storm guard) are in
[../architecture/design.md](../architecture/design.md#behaviour-rules).

## Open points
- How Zabbix sends events to the receiver: the design uses a webhook media type by default.

Tracked in [../decisions/README.md](../decisions/README.md#open-questions).
