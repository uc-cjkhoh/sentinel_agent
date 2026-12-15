---
components: []
---
# D15: A Dockerised Zabbix on the testbed for development and acceptance

- **Decision:** Phase 2 is built and accepted against a Zabbix stack running in Docker on the testbed, not a
  production Zabbix.
- **Source:** user decision.
- **How** *(builder's calls)*:
  - Compose profile `zabbix-test`: `zabbix-server-mysql`, `zabbix-web-nginx-mysql` and its own MariaDB
    container, kept apart from Sentinel Agent's database so test data never mixes with the queue.
  - Version: Zabbix 7.0 LTS (`7.0` tags, 7.0.32 today) by default, set by one variable. Its database is
    `mariadb:12.3`, inside Zabbix 7.0's supported MariaDB range 10.5-13.0 (13.0 only from 7.0.33), per
    https://www.zabbix.com/documentation/7.0/en/manual/installation/requirements. Keep
    `AllowUnsupportedDBVersions` at its default 0. 8.0 exists (8.0.0) but is a first
    release; switch when the production Zabbix version is known.
  - The test Zabbix monitors the testbed itself through a Zabbix agent container, so real triggers fire and
    recover on demand (for example a CPU load or a file-based trigger).
  - The Sentinel media type is imported through the Zabbix API by a script in `zabbix/`, so setup is
    repeatable.
- **Consequences:** the test stack costs about 1-2 GB of RAM (estimate, *unverified*); it can be stopped
  when not testing. Connecting a production Zabbix stays a separate later step.
