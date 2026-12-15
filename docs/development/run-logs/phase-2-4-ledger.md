---
components: []
---
# Phase 2-4 unattended build: ledger

Grant: on 2026-12-15 the user asked for phases 2, 3 and 4 to be built without questions, until every proposed
feature works with no errors. Blockers and answers needed go to [blocked.md](blocked.md) and the
[morning report](2026-12-16-morning-report.md) (2026-12-16 08:00). The grant was read as covering per-task
commits, merging each phase into `main` after its sign-off, and tagging `v0.N.0` (local repo, no remote);
each merge is listed below as a judgment made under the grant.

Times are the KB machine's clock. Evidence is pasted under each step.

## Procedure
1. Feasibility sweep (ports, images, package resolution, ClickHouse repo, systemd in `clickhouse-testenv`).
2. Per phase: branch, tasks test-first, one commit each, sign-off on real containers, KB docs, merge, tag.
3. After every task: update this ledger and `CHANGELOG.md`.

## Done
- **Feasibility sweep (2026-12-15).** Ports 8080, 8081, 8025, 1025, 6333, 8090, 8091, 8123 free (only 22 and
  127.0.0.1:3306 listening). Pulled: `zabbix/zabbix-server-mysql`, `zabbix-web-nginx-mysql`, `zabbix-agent2`
  (all `7.0-alpine-latest`), `axllent/mailpit:latest`, `qdrant/qdrant:latest`, `ghcr.io/ggml-org/llama.cpp:server`,
  `mariadb:11.4` (fallback for the test Zabbix DB). `packages.clickhouse.com` answers 200. Python 3.14 resolves
  fastapi 0.168.1, uvicorn 0.57.0, httpx 0.29.0, clickhouse-connect 1.14.0, qdrant-client 1.20.1 (grpcio 1.86.1),
  langgraph 1.3.3, langgraph-checkpoint-sqlite 3.2.0, langchain-core 1.9.5, pyyaml 6.0.5. systemd boots in
  `clickhouse-testenv` with `--cgroupns=host -v /sys/fs/cgroup:/sys/fs/cgroup:rw` (cgroup v2), no `--privileged`.
- **2.1 Event contracts** `528b5e2`. 31 schema tests.
- **2.2 Receiver** `28958bf`. Container up; `curl localhost:8080/healthz` -> `{"status":"ok"}`.
- **2.3 Storm guard** `5d8544e`.
- **2.4 Incidents and handlers** `a6a6059`. Shared rules in `handlers/incident_flow.py`; incidents keep every
  problem event id in `detail.event_ids` so the recovery of a flapped event finds the reopened incident;
  notification jobs deduped by `notify:<incident>:<kind>` (one problem and one resolved email per incident).
- **2.5 Emails and SMTP** `81c8f33`. Deviation from the plan: migration `0002` adds
  `notifications.digest_job_id`; rows sent inside a digest no longer count toward the next window. Digest
  windows are fixed slots (`digest:<slot end>`).
- **2.6 Worker** `69ea6d4`. Live check: fixture posted with SMTP unset -> 202; `zabbix_event` done,
  `notify_email` pending, attempts 1, waiting, `last_error = MailError: SMTP not configured`. Smoke rows then
  deleted from the live `sentinel` DB (fixture id 1201 could collide with a test Zabbix event id).
- **2.7 Test Zabbix and media type** `2c80ec6`. Deviation: test Zabbix DB is `mariadb:11.4` (Zabbix 7.0 supports
  MariaDB up to 11.x). Mailpit pinned to `v1.35.1`. Two fixes found on the real system: the media type needs
  message templates ("No message defined for media type" otherwise); the 7.0 API returns
  `recovery_operations`. Setup script: second run prints "no changes". Real payloads: in a recovery
  `{EVENT.ID}` = problem id (17), `{EVENT.RECOVERY.ID}` = recovery id (27), as assumed. Fixtures replaced by the
  captured payloads (events 28/29). Live Review Focus 1: a recovery for problem 17 that Sentinel never saw ->
  job `done`, no incident, no email.
- **2.8 sign-off (in progress)**. Step 0: Mailpit up, SMTP -> `mailpit:1025`, baseline `dead` = 0; Mailpit API
  `/api/v1/messages` works. Backlogged emails (incident 2, attempts 5-6 with SMTP unset) delivered once made due.
  Step 1: incident 3 problem email 09:00:11 and resolved email 09:00:40 UTC, resolved has
  `In-Reply-To: <sentinel-incident-3-problem@sentinel.test>`. Step 2: two more fire/clear cycles within the
  window -> incident 3 `flap_count` 2, event_ids `["32","34","36"]`, Mailpit total still 4. Step 4:
  `/healthz/queue` dead 0 = baseline; receiver stopped 09:03:06, Zabbix problem "Sentinel receiver not healthy
  for 3 minutes" open after 160 s; receiver started again.

## In flight

## Queue
- Phase 2: tasks 2.1-2.8
- Phase 3: tasks 3.1-3.6
- Phase 4: tasks 4.0-4.4
