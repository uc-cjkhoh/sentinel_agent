---
components: []
---
# Phase 2: Zabbix to email

Built and signed off against the test Zabbix and the Mailpit test mailbox; what it does is now in
[design.md](../../../architecture/design.md) and [metrics-monitoring.md](../../../concepts/metrics-monitoring.md).
One step is left. Rules for every task: [index.md](index.md#rules-for-every-task).

### Task 2.8 Step 6: real SMTP relay
Waits on open question 9 ([blocked log](../../run-logs/blocked.md)).
- [ ] The user puts the relay settings in `.env` on the testbed: `SENTINEL_SMTP_HOST`, `SENTINEL_SMTP_PORT`,
  `SENTINEL_SMTP_STARTTLS`, `SENTINEL_SMTP_USER` and `SENTINEL_SMTP_PASSWORD` (if it needs a login),
  `SENTINEL_MAIL_FROM`, `SENTINEL_MAIL_TO`. Then `docker compose --profile core up -d --force-recreate worker-alerts`.
- [ ] Check the route: `nc -vz <relay host> <port>` from 10.168.50.40.
- [ ] Fire one problem (`docker compose exec zabbix-agent touch /tmp/sentinel_trigger`, with profile
  `zabbix-test` up). Expected: the email reaches a real test mailbox. Record the result in the
  [testbed host doc](../../../operations/testbed-host.md).
