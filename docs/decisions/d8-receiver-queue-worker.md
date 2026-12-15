---
components: []
---
# D8: Python 3.14 agent split into receiver, queue and worker

- **Decision:** The agent is written in Python 3.14 as three parts: a receiver that stays active for webhooks and web requests, a message queue that holds received messages, and workers that process them.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal. Inference only: the split keeps intake fast while slow work runs separately.
- **Consequences:** The queue is a MariaDB jobs table ([D10](d10-mariadb-queue.md)). Workers must be idempotent, since a message can be delivered twice. The Python version is taken from the proposal and not checked.
