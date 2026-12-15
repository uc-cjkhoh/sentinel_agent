---
components: []
---
# D12: One Python package, run with Docker Compose

- **Decision:** All application code is one Python package (`sentinel`) with entry points for each service
  (receiver, worker, scheduler, migrate, bot). Services and their dependencies (MariaDB, Qdrant, embedding
  and LLM runtimes) run under Docker Compose.
- **Source:** user decision.
- **Rationale:** Same setup on a developer machine and on the host; Qdrant, vLLM and llama.cpp ship container
  images; the LLM runtime swap ([D6](d6-llm-runtime.md)) becomes a configuration change. Separate repositories
  per service were rejected as too heavy for one host.
- **Consequences:**
  - Docker 29.9 and Compose v5.6 already run on 10.168.50.40 ([testbed host](../operations/testbed-host.md)).
  - If Docker is not allowed, the same package runs under systemd units without code changes.
  - Images are built on the testbed from the git checkout; no registry ([D14](d14-testbed-development.md)).
