---
components: []
---
# Backlog: code repository bootstrap

- **code-repo** (none; high; small) - open: `sentinel_agent_codebase/` does not exist yet on the testbed
  10.168.50.40 ([D14](../../decisions/d14-testbed-development.md)). Host facts: [testbed host](../../operations/testbed-host.md). Needs: git init, Python project layout, build/run/test
  commands recorded in [CLAUDE.md](../../../CLAUDE.md#5-build-run-test-deploy), source tree in its section 6.
  Depends on: the jobs table schema ([D10](../../decisions/d10-mariadb-queue.md)).
- **harness-hooks** (none; medium; small) - open: no `.claude/settings.json`. Needs: the general KB's reaper
  hooks wired with `${CLAUDE_PROJECT_DIR}` paths and pipe-tested; the user opens `/hooks` once.
