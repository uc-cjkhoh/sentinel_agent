---
components: []
---
# D12: One Python package, run with Docker Compose

- **Decision:** All app code is one Python package (`sentinel`) with a command for each service (receiver,
  worker, scheduler, migrate, bot). The services and what they need (MariaDB, Qdrant, the embedding and LLM
  runtimes) run under Docker Compose.
- **Source:** user decision.
- **Why:** The same setup works everywhere; Qdrant, vLLM and llama.cpp come as container images; swapping
  the LLM runtime ([D6](d6-llm-runtime.md)) is only a settings change. A separate repo per service was
  rejected as too heavy for one host.
- **What follows:**
  - Docker 29.9 and Compose v5.6 already run on 10.168.50.40 ([testbed host](../operations/testbed-host.md)).
  - If Docker were ever not allowed, the same package could run as systemd services with no code changes.
  - Images are built on the testbed from the git checkout; no registry ([D14](d14-testbed-development.md)).
