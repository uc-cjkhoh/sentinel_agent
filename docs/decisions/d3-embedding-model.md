---
components: []
---
# D3: Qwen3-Embedding-4B as the embedding model

- **Decision:** Embeddings come from https://huggingface.co/Qwen/Qwen3-Embedding-4B, run on our own server.
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal.
- **What follows:** The model must fit on the testbed (no GPU, 15 GiB RAM) next to the chat LLM and the other
  services. Size and quantisation: [D18](d18-embedding-model-size.md) (4B at Q4_K_M, measured). Changing the model later means
  re-creating every vector in Qdrant.
