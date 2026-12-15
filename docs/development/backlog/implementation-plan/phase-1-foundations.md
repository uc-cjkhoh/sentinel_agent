---
components: []
---
# Phase 1: Foundations

All tasks `[testbed]` on branch `phase-1-foundations` (`git switch -c phase-1-foundations`), except Task 1.6
`[KB]` steps. Rules for every task: [index.md](index.md#rules-for-every-task).

Tasks 1.1-1.6 Step 3 are done (2026-12-15); the built result is in `CLAUDE.md` sections 5-6, the
[schema doc](../../../reference/database-schema.md) and [D10](../../../decisions/d10-mariadb-queue.md).
Interfaces that changed from the original plan after the review: `claim` counts the try;
`complete(conn, job_id, attempt)`, `fail(conn, job_id, error, attempt, max_attempts, base_s, cap_s)` and
`reap_expired(conn, max_attempts)`; `JobNotHeld` when the attempt no longer holds the job.

### Task 1.6: Phase 1 sign-off (remaining)

- [ ] **Step 4:** ask the user to merge `phase-1-foundations` into `main`; after the go-ahead, merge, tag
  `v0.1.0`, delete the branch.
