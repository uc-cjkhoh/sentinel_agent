---
components: []
---
# Phase 3: ClickHouse checks and incident memory

**Done 2026-12-15**, merged into `main`, tag `v0.3.0`. What was built is described as current state in
[metrics-monitoring.md](../../../concepts/metrics-monitoring.md#clickhouse-rules),
[ai-chatbot.md](../../../concepts/ai-chatbot.md#incident-memory-built), [D16](../../../decisions/d16-clickhouse-testenv.md)
and [D18](../../../decisions/d18-embedding-model-size.md). Build record:
[phase-2-4-ledger.md](../../run-logs/phase-2-4-ledger.md).

## Sign-off (seen on the testbed)
- Breach seeded in the test ClickHouse: High email in Mailpit 27 s later (incident 18); normal seeded: resolved
  email, threaded.
- All 17 incidents from phases 2-3 have a Qdrant point (2560 dimensions); the search "api tps low" returns the
  ClickHouse TPS incident first (0.745, next 0.379).
- Test ClickHouse, test Zabbix and Mailpit stopped afterwards.

## Left
- Checks against the production ClickHouse: connection details and a read-only user there (open question 4).
  Until then `scheduler` and `worker-checks` stay stopped.
- The Zabbix API URL and read-only token for the production Zabbix (only the test Zabbix has them).
