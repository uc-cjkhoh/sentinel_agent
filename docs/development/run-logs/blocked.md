---
components: []
---
# Blocked work

Format: `- YYYY-MM-DD **item**: what blocked it. Unblocks when: ...`

- 2026-12-15 **Phase 2 real SMTP relay check** (Task 2.8 Step 6): needs the relay host, port, login, sender and
  recipients (open question 9). All other phase 2 checks passed against Mailpit. Unblocks when: the user puts
  the relay settings in `.env` and the step in
  [phase-2-zabbix-to-email.md](../backlog/implementation-plan/phase-2-zabbix-to-email.md) is run.
