---
components: []
---
# Backlog: later features

- **trend-anomaly-detection** (none; medium; large) - open: phase 3 checks are fixed thresholds. Needs:
  baselines and state between runs for trend and statistical anomaly detection on ClickHouse data.
- **runbooks-in-qdrant** (none; medium; medium) - open: phase 3 indexes incident records only. Needs: a source
  and owner for runbooks and system docs, and a second content type in the indexer.
- **production-zabbix** (none; high; small) - open: phase 2 is accepted against a test Zabbix
  ([D15](../../decisions/d15-dockerised-test-zabbix.md)). Needs: the production Zabbix version, an admin to
  import the media type, and a network path to the receiver.
