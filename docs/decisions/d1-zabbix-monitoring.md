---
components: []
---
# D1: Zabbix for OS and application metrics

- **Decision:** Zabbix monitors OS performance, application performance and resource usage, and TPS.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** Sentinel Agent does not collect host metrics itself; it consumes them from Zabbix. The delivery method is an open question.
