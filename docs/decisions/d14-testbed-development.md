---
components: []
---
# D14: Development and testing happen on the testbed 10.168.50.40

- **Decision:** All development and testing happen on the testbed machine 10.168.50.40, which is also the
  production host for the services: there is no separate deploy target. The machine that holds this KB holds only the KB: no code, no environments, no containers.
- **Source:** user decision.
- **Consequences:**
  - The code repository is `/unified/user/cj/ai_agent/sentinel_agent_codebase/` on 10.168.50.40, a local git
    repository with no remote.
  - Host facts: [testbed host](../operations/testbed-host.md). uv, Python 3.14 and the project `.venv` are in
    place; Docker and
    Compose already run.
  - Development and production share one machine, so test stacks (the test Zabbix) are stopped when not in
    use, and a release is a tagged commit rebuilt with Compose.
  - Every build, test and run step is a command on the testbed reached over remote access, which needs the
    user's go-ahead and credentials (kept in `docs/operations/credentials.local.md`, never in chat or docs).
  - The testbed is a shared machine: the general KB's shared-machine rules apply to every step there.
  - KB updates are still made and committed on this machine.
