---
components: []
---
# D3: Qwen3-Embedding-4B as the embedding model

- **Decision:** Embeddings come from https://huggingface.co/Qwen/Qwen3-Embedding-4B, self-hosted.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** The model must fit the CPU-only testbed (15 GiB RAM) alongside the chat LLM and other services; sizing is open
  question 1, settled by measurement in phase 3. Changing the model later means re-embedding everything in Qdrant.
