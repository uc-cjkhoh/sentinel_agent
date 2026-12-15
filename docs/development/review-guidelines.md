---
components: []
---
# Review guidelines: definition of done

A change is done only when every box holds. Scale to the change class (general KB
`workflow/change-classes.md`): a trivial change needs only the first box, the check that covers it, and the
doc line it affects. No UI is specified, so the general template's UI box is dropped.

- [ ] The [coding standards](coding-standards.md) and the general KB safety rules hold for the code touched.
- [ ] Every new input is validated with one limit and one error message, shared by every caller.
- [ ] Build clean; unit suite green; new logic in a pure module with a test; changed scripts pass a syntax
      check; a changed endpoint answers correctly from a local run.
- [ ] No real data source or live service was written to by tests; external systems are mocked.
- [ ] Docs updated in the same change; the [decision log](../decisions/README.md) updated if a decision
      changed; a built backlog item moved into its feature doc and deleted from the backlog.
- [ ] Integrated into the main branch as the user authorised; work branch and worktree removed if merged.
