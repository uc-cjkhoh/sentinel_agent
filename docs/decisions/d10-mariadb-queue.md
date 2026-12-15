---
components: []
---
# D10: Message queue as a MariaDB jobs table

- **Decision:** The message queue between receiver and workers ([D8](d8-receiver-queue-worker.md)) is a jobs
  table in MariaDB ([D7](d7-mariadb.md)). No separate message broker.
- **Source:** user decision, not in the [proposal](../reference/proposal.md).
- **Why:**
  - No extra service to install, secure and watch on a single shared host.
  - The expected load (Zabbix alerts and data checks) is far below what a table queue can handle. The real
    rate is *unverified*: the production Zabbix is not connected yet.
  - A queued message is a saved row, so a restart or crash does not lose alerts.
  - The same database can link each warning to the message that caused it.

## How it works
1. **Add:** the receiver checks the request, inserts one row (`source`, `dedup_key`, `payload`,
   `status = pending`, `attempts`, `available_at`) and returns 202. It does no other work while handling the request.
2. **Drop repeats:** a unique key on `dedup_key` (for Zabbix, the event ID) means a webhook sent twice does
   nothing the second time.
3. **Take:** a worker locks the next due `pending` row with `SELECT ... FOR UPDATE SKIP LOCKED`, sets
   `status = processing`, adds one to `attempts` (the try is counted here) and sets
   `locked_until = now + timeout`, then commits before doing the work, so a slow LLM call does not hold a lock.
   The attempt number is the worker's token: marking the job done or failed only works while the job is
   still `processing` with that attempt, so a worker whose lock ran out cannot finish a job someone else took.
4. **Recover:** rows still in `processing` after `locked_until` go back to `pending`, or to `dead` if they
   have used all their tries. A job whose worker keeps dying therefore stops after 8 tries too.
5. **Retry:** a failure moves `available_at` later (the wait doubles each time). After 8 tries the row
   becomes `dead` and is kept so someone can look at it.
6. **Isolation:** every session runs at READ COMMITTED and in UTC, so a repeated `dedup_key` racing another
   commit finds the existing row instead of failing.
7. **Separate lanes:** alert work and embedding or LLM work use different lanes and workers, so a slow model
   cannot hold up new warnings.

## What follows
- Running a job twice must be safe: a crash between doing the work and marking it done makes it run again.
- Finished and dead rows are deleted after a while (14 and 90 days) so the table does not keep growing.
- `SKIP LOCKED` works on the `mariadb:12.3` container (12.3.4): proved by the phase 1 test
  `test_two_connections_claim_different_jobs`.
- Look again if the load stays at hundreds of messages per second, or several readers need the same events.
  The backup choice is Redis Streams with consumer groups. Kafka is too big for one host.
