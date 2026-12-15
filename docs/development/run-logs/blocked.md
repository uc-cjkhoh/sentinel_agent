---
components: []
---
# Blocked work

Format: `- YYYY-MM-DD **item**: what blocked it. Unblocks when: ...`

- 2026-12-15 **Phase 2 real SMTP relay check** (Task 2.8 Step 6): needs the relay host, port, login, sender and
  recipients (open question 9). All other phase 2 checks passed against Mailpit. Unblocks when: the user puts
  the relay settings in `.env` and the step in
  [phase-2-zabbix-to-email.md](../backlog/implementation-plan/phase-2-zabbix-to-email.md) is run.
- 2026-12-15 **Checks against the production ClickHouse**: needs host, port and a read-only user (open
  question 4). Checks pass against the test ClickHouse. Unblocks when: the user gives the connection and a
  read-only account; then set `SENTINEL_CLICKHOUSE_*`, write the rules in `config/rules/`, start `scheduler`
  and `worker-checks`.
- 2026-12-15 **Zabbix values for production incidents**: needs a read-only API user and token on the production
  Zabbix (same role as `setup_test_zabbix.py` creates: `trigger.get`, `history.get`, `hostgroup.get` only).
  Unblocks when: the user creates it or allows it to be created; then set `SENTINEL_ZABBIX_API_URL` and
  `SENTINEL_ZABBIX_API_TOKEN`.
- 2026-12-15 **Chat page for people other than the testbed user** (open question 8): today it is reachable
  only through an SSH tunnel, behind one shared token. Unblocks when: the user says who may open it and how
  they sign in.
