---
components: []
---
# D7: MariaDB 12.3 LTS

- **Decision:** MariaDB 12.3 LTS is part of the stack.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** It holds the message queue ([D10](d10-mariadb-queue.md)). Other uses (alert history,
  warning records, checkpoint storage) are open question 3. The `mariadb:12.3` image exists (12.3.4, [testbed host](../operations/testbed-host.md)).
