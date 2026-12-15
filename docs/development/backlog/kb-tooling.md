---
components: []
---
# Backlog: KB tooling

- **kb-lint** (none; medium; small) - open: no KB lint hook. Needs: a PostToolUse `Write|Edit` check for line
  limits, front-matter, kebab-case names, folder indexes and broken links (pattern in the general KB's
  `tooling/hooks.md`). Must exempt `docs/reference/proposal.md`, kept verbatim without a `components` key.
- **changelog-generator** (none; low; small) - open: [CHANGELOG.md](../../../CHANGELOG.md) is a pointer only.
  Needs: the update-log generator hook and matching local git hooks, once the KB has commits.
