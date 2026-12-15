---
components: []
---
# Backlog: KB tooling

- **kb-lint** (none; medium; small) - open: no hook checks the KB. Needs: a PostToolUse `Write|Edit` check for
  line limits, front-matter, kebab-case names, folder indexes and broken links (pattern in the general KB's
  `tooling/hooks.md`). It must skip `docs/reference/proposal.md`, which is kept as written with no
  `components` key.
- **changelog-generator** (none; low; small) - open: [CHANGELOG.md](../../../CHANGELOG.md) is written by hand
  for now. Needs: the hook that builds the change log, plus matching local git hooks; it must also read the
  code repo's history on the testbed, and convert the testbed's EST times.
