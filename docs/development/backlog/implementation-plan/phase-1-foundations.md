---
components: []
---
# Phase 1: Foundations

All tasks `[testbed]` on branch `phase-1-foundations` (`git switch -c phase-1-foundations`), except Task 1.6
`[KB]` steps. Rules for every task: [index.md](index.md#rules-for-every-task).

All tasks are done: merged into `main` and tagged `v0.1.0`; the built result is in `CLAUDE.md` sections 5-6, the
[schema doc](../../../reference/database-schema.md) and [D10](../../../decisions/d10-mariadb-queue.md).
Queue interfaces as built: `claim` counts the try;
`complete(conn, job_id, attempt)`, `fail(conn, job_id, error, attempt, max_attempts, base_s, cap_s)` and
`reap_expired(conn, max_attempts)`; `JobNotHeld` when the attempt no longer holds the job.
