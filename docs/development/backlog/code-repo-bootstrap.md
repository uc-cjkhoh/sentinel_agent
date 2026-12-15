---
components: []
---
# Backlog: code repository bootstrap

- **code-repo** (none; high; small) - open: `/unified/user/cj/ai_agent/sentinel_agent/` holds only
  `proposal.md` and is not a git repository. Needs: git init, Python project layout, build/run/test
  commands recorded in [CLAUDE.md](../../../CLAUDE.md#5-build-run-test-deploy), source tree in its section 6.
  Depends on: the jobs table schema ([D10](../../decisions/d10-mariadb-queue.md)).
- **harness-hooks** (none; medium; small) - open: no `.claude/settings.json`. Needs: the general KB's reaper
  hooks wired with `${CLAUDE_PROJECT_DIR}` paths and pipe-tested; the user opens `/hooks` once.
