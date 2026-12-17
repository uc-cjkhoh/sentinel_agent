---
components: []
status: superseded by D24
---
# D16: Phase 3 tests run against ClickHouse in the `clickhouse-testenv` image

> **Superseded 2026-12-17 by [D24](d24-data-em-anomalies.md).** The phase 3 checks and the test ClickHouse
> script were removed; tests use a fake ClickHouse and live runs read the real cluster. Kept as history.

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
- **As built** (`clickhouse/setup_test_clickhouse.sh`): container `sentinel-clickhouse-test` with
  `--cgroupns=host -v /sys/fs/cgroup:/sys/fs/cgroup:rw` (no `--privileged`), ClickHouse 26.11.20.21, HTTP on
  `0.0.0.0:8123` (LAN since 2026-12-16; was `127.0.0.1:8123`) and as `clickhouse:8123` on the compose network, data volume `sentinel-clickhouse-data`.
  User `sentinel_ro`: SELECT on `test.*` only, profile `sentinel_readonly` (`readonly` 1, `max_execution_time`
  10, `max_result_rows` 10000 with `throw`); `default` only from inside the container. A readonly = 1 user
  cannot change settings per query, so the limits live in the profile. `--seed normal|breach` refills
  `test.tps`; `--stop` stops the container.
