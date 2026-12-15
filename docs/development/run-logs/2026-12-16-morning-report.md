---
components: []
---
# Morning report, 2026-12-16 08:00

Written during the unattended phase 2-4 build ([ledger](phase-2-4-ledger.md)). Updated as the work goes.

## Status
**All four phases are built, merged and tagged** on the testbed (`v0.2.0`, `v0.3.0`, `v0.4.0`), finished
2026-12-15 18:30 (UTC+8), with a trend-rule example added at 18:41. 238 tests pass. A final end-to-end run on
the finished code (Zabbix and ClickHouse alerts, emails, indexing, chat) passed with no errors in any log. Each phase was signed off on the running stack and had a code
review whose findings were fixed or recorded.

What works on the testbed today:
- **Warning emails** for Zabbix problems and other components' events: threaded problem and resolved emails,
  flapping, storm digest. Delivered to the Mailpit test mailbox.
- **ClickHouse threshold checks**: a breach email arrives about 30 s after the test data breaches; the
  resolved email follows when it clears.
- **Incident memory**: every incident is embedded into Qdrant with the Zabbix values around it.
- **Chat page**: `ssh -L 8092:127.0.0.1:8092 unified@10.168.50.40`, open `http://localhost:8092`, sign in with
  any name and `SENTINEL_WEB_TOKEN` from `.env`. Try "What happened with the api TPS today?". Answers take
  10-50 s.

What does not work yet: email through the company SMTP relay, checks against the production ClickHouse, and
Zabbix values for production incidents (answers 1, 4 and 5 below).

## The proposal, line by line
| Proposal item | State | Evidence |
|---|---|---|
| Monitoring: ClickHouse data, anomaly | Built, tested on the test ClickHouse | Rule `api_tps_low` (fixed threshold): breach email 23-27 s after the data, resolved email threaded |
| Monitoring: ClickHouse data, trending | Built, tested | Rule `api_tps_drop` (last 10 min below half of the 20 min before): breach email 16 s, resolved email |
| Monitoring: Zabbix application and OS resource use, TPS | Built, tested on the test Zabbix 7.0 | Any Zabbix trigger reaches Sentinel through the webhook media type: problem email in 30 s, resolved email threaded, flapping, storm digest. Which production triggers to send is set in the Zabbix action |
| Warning users | Built; Mailpit only | Company SMTP relay unknown (answer 1) |
| AI chatbot explaining warnings from Qdrant | Built, tested | Answers about incidents #18-#20 with values, durations and Zabbix history, 10-50 s |
| Embedding model Qwen3-Embedding-4B | Built | Q4_K_M in llama.cpp (D18) |
| Qdrant vector store | Built | `incident_context`, `chat_memory` |
| LangGraph checkpoints | Built | `SqliteSaver` (D20); follow-up questions use the conversation |
| RAG with LangChain and LangGraph | Built | LangGraph graph, `langchain-core` |
| FastAPI | Built | Receiver (`:8080`) and chat page (`127.0.0.1:8092`) |
| llama.cpp on CPU | Built | Embeddings and chat model (D19); vLLM only if a GPU appears |
| MariaDB 12.3 LTS | Built | Queue, incidents, notifications (12.3.4) |
| Python 3.14 | Built | CPython 3.14.11 via uv |
| Receiver, message queue, worker | Built | Webhooks and `/events` queued in MariaDB; workers on lanes alerts, checks and slow; dead jobs 0 |
| Microsoft Teams (later replaced) | Replaced | Email and a web page instead (your decision D17) |
| To-do: investigate the host's spec | Done | `docs/operations/testbed-host.md` |

## Test data in the live system (your call)
- Every incident in MariaDB and Qdrant (#2-#21) is test data from the sign-offs. The storm-test incidents
  #6-#17 never resolved, so the chatbot reports some of them as "Still open". A question like "what is open?"
  will list them.
- User name `cj` on the chat page has a note I saved while testing: "I want all times in Malaysia time
  (UTC+8)". If you sign in as `cj`, answers will follow it.
- The chat checkpoint file holds my test conversations, including a prompt-injection test.
- May I clear these, or will you? Clearing means: delete the incidents, notifications and jobs rows and the
  two Qdrant collections, and remove the chat volume. I have not deleted anything.

## Decisions made without you (please confirm or change)
1. **Merging and tagging without asking.** I read "no need to ask me any question" as permission to merge each
   phase into `main` after its sign-off and tag it (local repo, no remote). Phase 2: merge `4f855c6`, tag
   `v0.2.0`. Undo: `git reset --hard v0.1.0` on `main` (ask me first; it discards later phases too).
2. **Migration 0002** adds `notifications.digest_job_id`. Without it, emails sent inside a digest counted again
   toward the next window, so a storm that had ended kept holding emails.
3. **Placeholder incidents.** A recovery whose problem Sentinel never saw now records a resolved incident with
   `detail.recovery_only = true` (still no email). Reason: if a problem job is retried and runs after its
   recovery, the incident would otherwise stay open forever.
4. **Exactly one `worker-alerts`.** The storm count and flap reopen take no lock; more workers could exceed the
   limit by a few emails or lose a flap's event id. Scaling out needs a lock first.
5. **Receiver tokens must be at least 16 characters**, and an unknown `SENTINEL_MIN_SEVERITY` stops startup.
6. **Generic `/events` limits:** `subject` and `source_event_id` at most 200 characters (keys must fit 255).
7. **Test Zabbix:** its Admin password was changed from the image default to a generated one in `.env`
   (`SENTINEL_TEST_ZABBIX_ADMIN_PASSWORD`).
8. **Embedding model ([D18](../../decisions/d18-embedding-model-size.md)):** Qwen3-Embedding-4B at Q4_K_M (4.65 GiB,
   7 s per incident). 0.6B ranks just as well on our test (1.15 GiB, 1.7 s); switch if memory gets tight.
9. **Zabbix API read-only user** `sentinel-api-ro` on the test Zabbix with its own role: only `trigger.get`,
   `history.get`, `hostgroup.get`. Production Zabbix will need the same user and token (question 4 below).
10. **Known limits left in phase 3** (from the code review): a renamed or deleted ClickHouse rule leaves the
    incident it opened open forever; run exactly one `worker-slow`.
11. **Chat model ([D19](../../decisions/d19-chat-model.md)):** Qwen3-4B at Q4_K_M on 4 vCPUs, thinking off.
    Qwen3-8B was 6 tokens/s and 8.5 GiB, too much next to the embedding model on this host.
12. **Conversation state ([D20](../../decisions/d20-checkpoint-storage.md))** in SQLite on a volume, and
    **long-term memory ([D21](../../decisions/d21-long-term-memory.md))** only for what a user explicitly
    asks to be remembered, per user. Credential-like notes are refused.
13. **Chat page access ([D22](../../decisions/d22-chat-access.md)):** testbed only (`127.0.0.1:8092`), one
    shared token, user names typed on the page and not verified, one answer at a time, 10 questions per
    user per 10 minutes.
14. **CPU split:** embeddings went from 4 vCPUs to 3, so embeddings and the chat model together use 7 of the 8.

## Needs your answer
1. **SMTP relay (open question 9):** host, port, login (if any), sender and recipients. Only the Mailpit test
   mailbox has received mail. Steps: phase 2 plan file, Task 2.8 Step 6.
2. **Production Zabbix time zone.** Zabbix 7.0 has no Unix-timestamp event macro (it arrives in 7.2), so the
   webhook sends `{EVENT.DATE}`/`{EVENT.TIME}` with a fixed `tz_offset` parameter. Exact on a Zabbix server that
   runs on UTC (the test one does); on a server with daylight saving, times are an hour off for half the year.
   Which time zone does the production Zabbix server use?
3. **Flapping rule as specified:** the 300 s window counts from the last recovery, so a trigger that fires
   again every few minutes keeps reopening the same incident and never emails again (seen on the testbed:
   incident 5). Is that what you want, or should a reopened incident email again after some time?
4. **Production ClickHouse and Zabbix API (open question 4):** connection details and read-only users. Checks
   ran only against the test ClickHouse; `scheduler` and `worker-checks` are stopped until then.
5. **Production Zabbix API user:** may I create a read-only API user and token on the production Zabbix
   (role limited to `trigger.get`, `history.get`, `hostgroup.get`), or will you? Until then incidents are
   indexed without their Zabbix values.
6. **Chat page users (open question 8):** who should open the chat page, and how should they sign in? Today
   it is reachable only through an SSH tunnel.
7. **Unused model files** in `/unified/user/cj/ai_agent/sentinel_models/` (about 11 GB: Qwen3-8B,
   Qwen3-1.7B, Qwen3-Embedding-0.6B and 4B-Q8_0) were downloaded for measuring. May I delete them? I left
   them in case you want to compare.

## Errors not solved
None open. Two smaller limits are known and recorded in the docs:
- The 4B chat model sometimes states details wrongly. Once it said "All times are in Malaysia time" while
  showing UTC times.
- A renamed or deleted ClickHouse rule leaves its open incident open.

Two slips on my side, both caught and fixed the same evening:
- Commit `202a88b` went in with one test failing: piping pytest through `tail` hid the failure.
- Commit `e9150fe` claimed a fix whose edit had not applied. It was amended to `89797ab` before anything
  else was built on it.

Checks now run with `pipefail`.

## Containers left running / stopped
Running (needed by the system): `sentinel-mariadb-1`, `sentinel-receiver-1`, `sentinel-worker-alerts-1`,
`sentinel-worker-slow-1`, `sentinel-embeddings-1`, `sentinel-qdrant-1`, `sentinel-llm-1`, `sentinel-web-1`.
Together they use about 8.5 GiB of the 15.4 GiB and up to 7 vCPUs while answering. To free the host:
`docker compose --profile chat stop llm web`.

Stopped (test stacks): test Zabbix (`zabbix-*`), Mailpit, `sentinel-clickhouse-test`, `scheduler`,
`worker-checks`. The temporary Playwright image used for the browser test was removed. My helper scripts are
in `/tmp/sentinel-cj-tools/` on the testbed and can be deleted.
