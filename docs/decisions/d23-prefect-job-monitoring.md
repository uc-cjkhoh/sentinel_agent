---
components: [worker, prefect]
---
# D23: ~~Prefect shows every worker job; it observes and never runs them~~ (withdrawn)

> **Removed for good on 2026-12-16, at the user's request**, the same day it was built. Prefect is not part
> of the architecture: the `prefect` and `prefect-db` containers and the volume `sentinel-prefect-db` are
> deleted, `prefect-client` is removed with `uv remove`, `worker/observe.py` and its tests are gone,
> `worker/main.py` and `settings.py` are back to their committed state, and `.env` no longer has
> `SENTINEL_PREFECT_API_URL` or `PREFECT_DB_PASSWORD`. Do not add Prefect back without a new decision.
> The rest of this file records what was built and measured, for reference only.

- **Decision** (user's request, 2026-12-16: "use Prefect for process monitoring, reachable from the client
  machine on 0.0.0.0"; the user chose "observe worker jobs" over a health-check flow or replacing the
  scheduler):
  - A Prefect 3.8.8 server (`prefecthq/prefect:3.8.8-python3.12`) runs as compose service `prefect`, profile
    `monitor`, `prefect server start --host 0.0.0.0 --port 4200`, published on `0.0.0.0:4200`. Its UI at
    `http://10.168.50.40:4200` lists every worker job as a flow run.
  - Prefect keeps its runs in its own Postgres 17 (`prefect-db`, not published, volume `sentinel-prefect-db`,
    password `PREFECT_DB_PASSWORD` in `.env`). Prefect supports SQLite or Postgres, not MariaDB.
  - Each worker reports through `prefect-client` (`src/sentinel/worker/observe.py`), only when `.env` sets
    `SENTINEL_PREFECT_API_URL=http://prefect:4200/api`. One flow per job type (`zabbix_event`,
    `generic_event`, `notify_email`, `notify_digest`, `clickhouse_check`, `index_incident`), one flow run
    per attempt, named `job-<id>-attempt-<n>`, tags `lane:<lane>` and `job_type:<type>`. Parameters are
    job id, type, lane and attempt. A run goes Running, then Completed, or Failed with "will retry: <error>"
    or "dead, no more retries: <error>".
  - The MariaDB queue ([D10](d10-mariadb-queue.md)) still claims, runs, retries and completes every job;
    [D8](d8-receiver-queue-worker.md) is unchanged. Prefect's retries, schedules, deployments and work pools
    are not used.
- **Source:** the user's request and choice (2026-12-16); how it is wired is the builder's call.
- **Why observe only, through the client:**
  - Running the handler inside a Prefect flow was rejected. In prefect 3.8.8 the flow engine installs its
    own SIGTERM handler for the length of every run (`capture_sigterm` in `flow_engine.py`). A `docker stop`
    in the middle of a job would then raise inside the handler and the worker's stop event would never be set.
  - The client calls are best effort. Any error logs one warning and pauses reporting for 60 s. Prefect's
    own retries are off, because they also retry timeouts: a hung server would otherwise cost six timeouts
    with backoff per call. A 503 (busy database) is retried twice, after 0.2 s and 0.5 s. Timeout is 3 s
    (`SENTINEL_PREFECT_TIMEOUT_S`).
  - Measured on 2026-12-16: about 30 ms per job when the server is up. With `prefect` stopped, each worker
    logged one warning and every job completed. A closed port and a server that accepts but never answers
    each cost one timeout at most (unit tests).
  - Job payloads never go to Prefect, so the secrets rule holds. Only the error text that the queue already
    stores is sent.
- **Why Postgres and not SQLite:** with SQLite, four writers at once got `database is locked` (503) on
  5 of 40 runs, and a job's report took up to 7 s. Two workers writing at the same moment hit it in the
  first live test too. With Postgres there were no errors.
- **Trade-offs:**
  - The UI has no login and is plain HTTP on the LAN. Anyone there can read job ids and error texts, and
    cancel or delete runs. Deleting runs does not affect the queue. Prefect 3.8.8 can require a password
    (`PREFECT_SERVER_API_AUTH_STRING` on the server, `PREFECT_API_AUTH_STRING` on the workers); it is not
    turned on.
  - The UI's own JavaScript calls `PREFECT_UI_API_URL`, set to `http://${SENTINEL_PUBLIC_HOST:-10.168.50.40}:4200/api`.
    Through an SSH tunnel to `localhost:4200`, the page still calls `10.168.50.40:4200` directly.
  - Extra cost: about 185 MiB (prefect, limit 1 GiB, 1 CPU) plus 64 MiB (prefect-db, limit 512 MiB, 1 CPU).
  - A worker killed in the middle of a job leaves its run in Running. Prefect has no heartbeat from these
    runs, so it never marks them crashed. The queue's next attempt is a new run.
  - Adding `prefect-client` moved `websockets` from 17.4 to 16.1.1, a transitive dependency of
    `langgraph-sdk` and `langsmith` that the app never imports. All tests pass, chatbot ones included.
