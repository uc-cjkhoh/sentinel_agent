---
components: []
status: proposed, not built
---
# AI chatbot

**Proposed, not built.** Source: [proposal](../reference/proposal.md), feature 2.

## What it does
A self-hosted LLM explains a warning or alert that happened, using "harness information" stored in a vector
database. Retrieval-augmented generation: the relevant context is fetched first, then given to the model.

## Pieces
| Piece | Proposed | Decision |
|---|---|---|
| Orchestration | LangChain and LangGraph | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Conversation state (short-term memory) | LangGraph checkpoints | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Embeddings | Qwen/Qwen3-Embedding-4B | [D3](../decisions/d3-embedding-model.md) |
| Vector store | Qdrant | [D4](../decisions/d4-qdrant.md) |
| Long-term memory (across conversations) | Qdrant | [D9](../decisions/d9-qdrant-long-term-memory.md) |
| Model runtime | llama.cpp (testbed is CPU-only) | [D6](../decisions/d6-llm-runtime.md) |

## Open points
- Which chat model; only the embedding model is named.
- "Harness information" is incident records in phase 3 (what fired, values, resolution), written by the
  worker; runbooks and system docs are a later backlog item.
- Where the LangGraph checkpoints are persisted. They hold short-term (per-conversation) memory only.
- How long-term memory in Qdrant is wired into the graph, what is remembered, and its scope.
- Users will reach the chatbot through a Teams bot ([D11](../decisions/d11-teams-phased-delivery.md)), phase 4;
  blocked on an inbound route and Azure bot registration.

Tracked in [../decisions/README.md](../decisions/README.md#open-questions).
