---
components: []
---
# Blocked work

Format: `- YYYY-MM-DD **item**: what blocked it. Unblocks when: ...`

- 2026-12-15 **Phase 2 real SMTP relay check** (Task 2.8 Step 6): needs the relay host, port, login, sender and
  recipients (open question 9). All other phase 2 checks passed against Mailpit. Unblocks when: the user puts
  the relay settings in `.env` and the step in
  [phase-2-zabbix-to-email.md](../backlog/implementation-plan/phase-2-zabbix-to-email.md) is run.
- 2026-12-17 **data_em anomalies on a schedule** (phase 5, [D24](../../decisions/d24-data-em-anomalies.md)):
  run once end to end on the real cluster with the account `cj_khoh`, which can write (role_rw); every query
  sends `readonly=1`, but D24 asks for a read-only account before anything runs on a schedule, so `scheduler`
  and `worker-checks` are stopped. Unblocks when: a read-only account exists; then put it in
  `SENTINEL_CLICKHOUSE_USER`/`_PASSWORD` (and `SENTINEL_CLICKHOUSE_SEND_LIMITS=false` if it is itself
  `readonly=1`) and start both services.
- 2026-12-15 **Zabbix values for production incidents**: needs a read-only API user and token on the production
  Zabbix (same role as `setup_test_zabbix.py` creates: `trigger.get`, `history.get`, `hostgroup.get` only).
  Unblocks when: the user creates it or allows it to be created; then set `SENTINEL_ZABBIX_API_URL` and
  `SENTINEL_ZABBIX_API_TOKEN`.
- 2026-12-15 **Chat page for people other than the testbed user** (open question 8): today it is reachable
  only through an SSH tunnel, behind one shared token. Unblocks when: the user says who may open it and how
  they sign in.
