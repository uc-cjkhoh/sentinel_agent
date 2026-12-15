---
components: []
---
# D15: A Dockerised Zabbix on the testbed for development and acceptance

- **Decision:** Phase 2 is built and signed off against a Zabbix running in Docker on the testbed, instead of
  a production Zabbix.
- **Source:** user decision.
- **How** *(builder's calls)*:
  - Compose profile `zabbix-test`: `zabbix-server-mysql`, `zabbix-web-nginx-mysql` and its own MariaDB
    container, kept apart from Sentinel Agent's database so test data never mixes with the queue.
  - Version: Zabbix 7.0 LTS (`7.0` tags, 7.0.32 today) by default, set by one variable. Its database is
    `mariadb:12.3` (12.3.4 runs with 7.0.32), inside the MariaDB versions Zabbix 7.0 supports (10.5-13.0 (13.0 only from 7.0.33), per
    https://www.zabbix.com/documentation/7.0/en/manual/installation/requirements. Keep
    `AllowUnsupportedDBVersions` at its default 0. 8.0 exists (8.0.0) but is a first
    release; switch once we know the production Zabbix version.
  - The test Zabbix watches the testbed itself through a Zabbix agent container, so we can make real triggers
    fire and clear when we want (a trigger on whether a file exists).
  - A script in `zabbix/` imports the Sentinel media type through the Zabbix API, so setup can be repeated.
- **What follows:** the test stack uses about 300 MiB of RAM (measured with `docker stats`); stop it when not
  testing. Connecting a production Zabbix is a separate, later step.
