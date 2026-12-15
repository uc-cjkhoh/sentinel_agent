---
components: []
---
# Review guidelines: definition of done

A change is done only when every box is ticked. Match the effort to the size of the change (general KB
`workflow/change-classes.md`): a tiny change needs only the first box, the check that covers it, and the doc
line it affects. There is no UI, so the general template's UI box is left out.

- [ ] The [coding standards](coding-standards.md) and the general KB safety rules hold for the code you changed.
- [ ] Every new input is checked with one limit and one error message, shared by every caller.
- [ ] The build is clean and all unit tests pass; new logic sits in a module with no outside calls and has a
      test; changed scripts pass a syntax check; a changed endpoint answers correctly in a local run.
- [ ] Tests wrote to no real data source or live service; outside systems are faked.
- [ ] Docs are updated in the same change; the [decision log](../decisions/README.md) is updated if a decision
      changed; a finished backlog item is moved into its feature doc and removed from the backlog.
- [ ] Merged into the main branch only as the user allowed; after a merge, the work branch is deleted.
