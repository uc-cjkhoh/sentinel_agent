---
components: []
---
# D5: FastAPI for the web endpoints

- **Decision:** FastAPI serves the receiver's webhooks and web requests.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal.
- **What follows:** Endpoints that change data use POST with a body and require a token (general KB safety
  rule 7).
