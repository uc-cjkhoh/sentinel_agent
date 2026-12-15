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
- **2.8 sign-off (done)**. Step 0: Mailpit up, SMTP -> `mailpit:1025`, baseline `dead` = 0; Mailpit API
  `/api/v1/messages` works. Backlogged emails (incident 2, attempts 5-6 with SMTP unset) delivered once made due.
  Step 1: incident 3 problem email 09:00:11 and resolved email 09:00:40 UTC, resolved has
  `In-Reply-To: <sentinel-incident-3-problem@sentinel.test>`. Step 2: two more fire/clear cycles within the
  window -> incident 3 `flap_count` 2, event_ids `["32","34","36"]`, Mailpit total still 4. Step 4:
  `/healthz/queue` dead 0 = baseline; receiver stopped 09:03:06, Zabbix problem "Sentinel receiver not healthy
  for 3 minutes" open after 160 s; receiver started again.

- **2.8 finished.** Step 3: worker stopped, problem fired, event job queued after 20 s; worker started, incident
  5 problem email once (09:08:14), resolved once (09:08:41). Live storm via `/events`: 12 High events -> 6 sent
  (10 in the window with the 4 before), 6 held, one digest job at the slot end 09:10:00, digest email "6
  warnings held during an alert storm" once; dead 0. Step 5: test stacks stopped. Step 6 blocked (question 9).
- **Phase 2 cold review** (subagent): 10 findings. Fixed: key overflow (500 / dead job), recovery before problem
  (incident open forever), long Zabbix values lost, nested JSON 500, empty token, stranded held emails, bad
  `min_severity`. Recorded as constraint: races with more than one alerts worker. Checked: no Unix-time macro
  in Zabbix 7.0, so `tz_offset` stays (morning question).
- **Test Zabbix DB corrected to MariaDB 12.3** (`844ea55`), upgraded in place so event ids continue.
- **Phase 2 merged** `4f855c6`, tag `v0.2.0`, 140 tests on the merged result; containers rebuilt from `main`.
  KB `2f9ea1e`.
- **3.1 Test ClickHouse** `96f5a0f`. ClickHouse 26.11.20.21; second run "no changes"; `sentinel_ro` select ok,
  insert/DDL refused (ACCESS_DENIED), `readonly` = 1, `default` refused from outside.
- **3.2 Rules** `bef309f`.
- **3.3 Checks** `a41b5fd`. Deviation: query limits moved into the server profile (`readonly` 1 users cannot set
  `max_execution_time`/`max_result_rows` per query; clickhouse-connect reads ~2000 settings rows on connect, so
  the profile allows 10000 rows and the app accepts exactly one). NaN counts as no value. Live: breach email in
  27 s (incident 18), resolved after seeding normal, threaded.
- **3.5 Indexing code** `392f6a5`; read-only Zabbix API user and token (read ok, `host.update` refused).
- **Compose fix:** `mariadb` now in every app profile (`checks` alone failed validation).

- **3.4 Embedding model** measured (second run, ctx 4096, process RSS): 0.6B 1.15 GiB 1.7 s, 4B Q4_K_M 4.65 GiB
  7.1 s, 4B Q8_0 4.70 GiB 11.6 s; all rank TPS first. Chosen 4B Q4_K_M (D18, provisional).
- **3.5 live:** 17 incidents indexed in 49 s; "api tps low" -> incident 18 (0.745, next 0.379). History window fixed
  to the incident (`f7b87eb`, `03dce34`: first `--all` edit had silently not applied).
- **Phase 3 cold review:** 8 findings. Fixed (`6368a65`): embedding timeout and text cap (8000 chars = 67 s vs
  10 s timeout), stale `indexed_at`, `clickhouse:` key prefix, malformed Zabbix reply, script set -e and quotes,
  Zabbix API role (3 read methods only; acknowledge and script.execute refused, seen). Recorded: renamed rule
  leaves incident open; one slow worker.
- **Phase 3 merged** `e0078cb`, tag `v0.3.0`, 189 tests on the merge. Test ClickHouse, test Zabbix, Mailpit stopped.
- **4.0 chat model, first look:** Qwen3-8B 1 tok/s (contended run: embedding request and 10 threads on 8 vCPU,
  not a fair number); Qwen3-4B Q4_K_M 10.2 tok/s, 558-token prompt 64 tok/s, 16.9 s, RSS 5.24 GiB; Qwen3-1.7B Q8_0
  14.9 tok/s, 11.1 s, 2.71 GiB. Next: fair 8B rerun and the deployed CPU split.

- **4.0 decisions:** fair reruns (quiet host, ctx 4096, `--reasoning off`): 8B 6.1 tok/s, 26.6 s, 8.45 GiB (ruled
  out on memory); 4B at 4 threads 22.4 s, 24.1 s with an embedding running alongside. D19-D22 written (provisional).
- **4.1-4.3** `202a88b`: llm client, chatbot graph, memory, checkpointer, web app and page, compose `llm`/`web`.
  Committed with one racy test failing (tail hid the exit code); fixed in `d98e84e`; `pipefail` from then on.
- **Live tuning:** answers did not cite ids and read a 10-minute rule window as the duration -> prompt asks
  for "Incident #N:" first, index text says how long it lasted (`4856644`); follow-ups lost context ->
  cited incidents carried over (`89797ab`, amended from `e9150fe`, whose edit had silently not applied).
- **Phase 4 cold review:** 8 findings. Fixed (`f161caa`): refused credential checkpointed and sent to the model
  in later turns; credential pattern gaps and URL false positive; context overflow; busy used up the rate
  limit; limiter growth; "Remember ...?" questions; web default host. Recorded: checkpoints never pruned, web
  gets the whole `.env`, lock released on cancellation at shutdown.
- **Headless Chromium** (temporary Playwright image, removed after): found `crypto.randomUUID` missing on plain
  HTTP -> every question 422; fixed (`f161caa`); then sign-in, answer, XSS text, new conversation, no console errors.
- **Phase 4 sign-off** live: #18 answered with values and duration, follow-up, no-match, per-user note used in a
  new conversation and not for another user, credential refused, injection attempt harmless, 429 busy, 401.
- **Phase 4 merged** `91aa73a`, tag `v0.4.0`, 237 tests; code README `f2990a0`.

- **Final end-to-end run on `v0.4.0`** (advisor: the alert path had changed since the phase 2 sign-off): Zabbix
  problem 30 s, resolved 17 s (incident 19); ClickHouse breach 23 s, resolved 53 s (incident 20, key
  `clickhouse:api_tps_low:api`); both indexed in seconds; the chatbot answered about #19 and #20; 0 dead; 0
  error lines in every container's log since the run started.
- **Trend rule** `d80eb66` (committed on `main` directly, small change): `api_tps_drop`, breach email 16 s,
  resolved email (incident 21). Second breach reopened incident 20 inside the 5-minute flap window (no email),
  as designed. Test stacks stopped.
- **Proposal checked line by line** (table in the morning report); stale KB lines fixed.

## In flight
- Nothing.
