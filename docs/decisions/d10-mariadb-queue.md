---
components: []
---
# D10: Message queue as a MariaDB jobs table

- **Decision:** The message queue between receiver and workers ([D8](d8-receiver-queue-worker.md)) is a jobs
  table in MariaDB ([D7](d7-mariadb.md)). No separate broker.
- **Source:** user decision, not in the [proposal](../reference/proposal.md).
- **Rationale:**
  - No new service to install, secure and monitor on a host whose spec is still unknown.
  - Expected volume (Zabbix alerts and data checks) is far below what a table queue handles. The real
    rate is *unverified*: the production Zabbix is not connected yet.
  - A queued message is a committed row, so a restart or crash does not lose alerts.
  - The same database can link each warning to the message that caused it.

## How it works
1. **Enqueue:** the receiver validates the request, inserts one row (`source`, `dedup_key`, `payload`,
   `status = pending`, `attempts`, `available_at`) and returns 202. No other work in the request path.
2. **Deduplicate:** a unique key on `dedup_key` (for Zabbix, the event ID) makes a redelivered webhook a
   no-op.
3. **Claim:** a worker locks the next due `pending` row with `SELECT ... FOR UPDATE SKIP LOCKED`, sets
   `status = processing` and `locked_until = now + timeout`, and commits before doing the work, so a slow
   LLM call holds no lock.
4. **Recover:** rows left in `processing` past `locked_until` return to `pending`.
5. **Retry:** a failure increments `attempts` and moves `available_at` later (backoff). After N attempts the
   row becomes `dead` and stays for inspection.
6. **Separate lanes:** alert evaluation and embedding or LLM work use different job types or worker pools,
   so a slow model cannot delay new warnings.

## Consequences
- Workers stay idempotent: a job can run twice after a crash between work and completion.
- Completed and dead rows need a retention rule so the table does not grow without bound.
- *Unverified:* `SKIP LOCKED` support on the installed MariaDB version (believed available since 10.6);
  checked on the first `mariadb:12.3` container run in phase 1.
- Revisit if sustained volume reaches hundreds of messages per second or several consumers need the same
  events; Redis Streams with consumer groups is the fallback. Kafka is out of scale for one host.
