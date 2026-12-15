---
components: []
---
# Backlog: environment and open decisions

- **host-spec** (OQ1; high; small) - open: nothing known about 10.168.50.40. Needs: CPU model and cores,
  RAM, GPU (model and VRAM, if any), disk, OS, installed services, Zabbix event rate, and a check that the
  installed MariaDB supports `SKIP LOCKED` ([D10](../../decisions/d10-mariadb-queue.md)). Read-only investigation. Decides
  [D6](../../decisions/d6-llm-runtime.md) and whether [D3](../../decisions/d3-embedding-model.md) plus a chat
  model fit. Blocked: see [../run-logs/blocked.md](../run-logs/blocked.md).
- **open-questions** (OQ2-OQ11; high; medium) - open: listed in
  [../../decisions/README.md](../../decisions/README.md#open-questions). Needs: answers from the user; each
  answer becomes a decision file.
