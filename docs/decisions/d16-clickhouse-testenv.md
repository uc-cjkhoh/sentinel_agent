---
components: []
---
# D16: Phase 3 tests run against ClickHouse in the `clickhouse-testenv` image

- **Decision:** The test ClickHouse for phase 3 runs in a container from the existing testbed image
  `clickhouse-testenv:almalinux9-systemd`.
- **Source:** user decision.
- **What the image is** (looked at read-only, 2026-12-15): AlmaLinux 9 with systemd as PID 1
  (`/usr/sbin/init`), OpenSSH server with key-only login, about 409 MB, label
  `com.unifiedcomms.clickhouse-testenv`. **ClickHouse itself is not installed.**
- **What follows** *(builder's calls)*:
  - Phase 3 setup starts a container from the image (systemd needs the cgroup volume the image lists) and
    installs ClickHouse server inside it from the official ClickHouse RPM repository. A script in the code
    repo does this, so it can be repeated.
  - Test data: a small table of made-up TPS rows, so we can make a threshold rule fire when we want.
  - Sentinel Agent connects with a read-only ClickHouse user created by that script.
  - The image is used as it is; Sentinel Agent never rebuilds or changes it.
