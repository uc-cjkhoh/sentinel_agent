---
components: []
---
# D8: Python 3.14 agent split into receiver, queue and worker

- **Decision:** The agent is written in Python 3.14 in three parts: a receiver that is always running for
  webhooks and web requests, a message queue that holds what it receives, and workers that handle it.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal. Our guess: the split keeps taking in messages fast while slow
  work runs on its own.
- **What follows:** The queue is a MariaDB jobs table ([D10](d10-mariadb-queue.md)). Running a job twice
  must be safe, since a message can arrive twice. Python 3.14 runs on the testbed (3.14.11,
  [testbed host](../operations/testbed-host.md)).
