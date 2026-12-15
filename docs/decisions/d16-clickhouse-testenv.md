---
components: []
---
# D16: Phase 3 tests run against ClickHouse in the `clickhouse-testenv` image

- **Decision:** The test ClickHouse for phase 3 runs in a container from the existing testbed image
  `clickhouse-testenv:almalinux9-systemd`.
- **Source:** user decision.
- **What the image is** (inspected read-only, 2026-12-15): AlmaLinux 9 with systemd as PID 1
  (`/usr/sbin/init`), OpenSSH server with key-only login, about 409 MB, label
  `com.unifiedcomms.clickhouse-testenv`. **ClickHouse itself is not installed.**
- **Consequences** *(builder's calls)*:
  - Phase 3 setup starts a container from the image (systemd needs the cgroup volume it declares) and
    installs ClickHouse server inside it from the official ClickHouse RPM repository, through a script in the
    code repo so it is repeatable.
  - Test data: a small table with generated TPS-like rows, so a threshold rule can be made to breach on
    demand.
  - Sentinel Agent connects with a read-only ClickHouse user created by that script.
  - The image is reused as is and never rebuilt or modified by Sentinel Agent.
