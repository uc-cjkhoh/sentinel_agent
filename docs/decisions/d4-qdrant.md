---
components: []
---
# D4: Qdrant as the vector store

- **Decision:** Qdrant stores the vectors of the text the chatbot looks up.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal.
- **What follows:** Each collection's vector size must match the size the embedding model outputs. Qdrant also
  holds the chatbot's long-term memory ([D9](d9-qdrant-long-term-memory.md)).
