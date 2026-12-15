---
components: []
---
# D14: Development and testing happen on the testbed 10.168.50.40

- **Decision:** All development and testing happen on the testbed machine 10.168.50.40, which also runs the
  services in production: there is no separate deploy target. The machine with this KB holds only the KB:
  no code, no virtual environments, no containers.
- **Source:** user decision.
- **What follows:**
  - The code repository is `/unified/user/cj/ai_agent/sentinel_agent_codebase/` on 10.168.50.40, a local git
    repository with no remote.
  - Host facts: [testbed host](../operations/testbed-host.md). uv, Python 3.14, the project `.venv`, Docker and
    Compose are all in place.
  - Development and production share one machine, so test stacks (the test Zabbix and ClickHouse) are stopped
    when not in use, and a release is a tagged commit rebuilt with Compose.
  - Every build, test and run step is a command run on the testbed over SSH, with the user's go-ahead.
    Credentials never go in docs or commits.
  - The testbed is shared: the general KB's shared-machine rules apply to every step there.
  - KB updates are still made and committed on this machine.
