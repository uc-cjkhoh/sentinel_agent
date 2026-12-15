---
components: []
---
# Morning report, 2026-12-16 08:00

Written during the unattended phase 2-4 build ([ledger](phase-2-4-ledger.md)). Updated as the work goes.

## Status
Work in progress. Phases 2 and 3 are merged (`v0.2.0`, `v0.3.0`); phase 4 (chatbot) is being built.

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

## Errors not solved

## Containers left running / stopped
