---
components: []
---
# D5: FastAPI for the HTTP layer

- **Decision:** FastAPI serves the receiver's webhooks and web requests.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** Endpoints that change state use POST with a body and are authenticated (general KB safety rule 7).
