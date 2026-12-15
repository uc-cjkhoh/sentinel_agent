---
components: []
---
# D4: Qdrant as the vector store

- **Decision:** Qdrant stores the embedded context the chatbot retrieves.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** Collection vector size must match the embedding model's output dimension. Qdrant also
  holds the chatbot's long-term memory ([D9](d9-qdrant-long-term-memory.md)).
