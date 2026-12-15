---
components: []
---
# D3: Qwen3-Embedding-4B as the embedding model

- **Decision:** Embeddings come from https://huggingface.co/Qwen/Qwen3-Embedding-4B, self-hosted.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** The model must fit the host alongside the chat LLM; host spec is still unknown. Changing the model later means re-embedding everything in Qdrant.
