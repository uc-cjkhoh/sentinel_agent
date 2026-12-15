---
components: []
---
# D1: Zabbix for server and application metrics

- **Decision:** Zabbix watches server performance, application performance and resource use, and TPS.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal.
- **What follows:** Sentinel Agent does not collect host metrics itself; it reads them from Zabbix. How Zabbix
  sends events is open question 5 (the design uses a webhook by default).
