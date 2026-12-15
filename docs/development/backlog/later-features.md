---
components: []
---
# Backlog: later features

- **trend-anomaly-detection** (none; medium; large) - open: phase 3 checks are fixed thresholds. Needs:
  normal-value baselines, and state kept between runs, to spot trends and unusual patterns in ClickHouse data.
- **runbooks-in-qdrant** (none; medium; medium) - open: phase 3 stores incident records only. Needs: a source
  and an owner for runbooks and system docs, and a second kind of content in the indexer.
- **production-zabbix** (none; high; small) - open: phase 2 is signed off against a test Zabbix
  ([D15](../../decisions/d15-dockerised-test-zabbix.md)). Needs: the production Zabbix version, an admin to
  import the media type, and a network path to the receiver.
- **queue-hardening** (none; medium; small) - open: points from the phase 1 review, left for later. Needs:
  hide secrets in `jobs.last_error`; mask nested log fields and keys like `authorization`, `url`, `dsn`;
  range checks on settings (`max_attempts >= 1`, waits above 0, `min_severity` from the severity names); a
  command to requeue `dead` jobs (an SMTP outage over about 21 minutes moves warning emails to `dead`), and a
  "dead in the last N hours" count so a Zabbix trigger does not fire for 90 days.
