---
components: []
status: proposed, not built
---
# AI chatbot

**Planned, not built.** Source: [proposal](../reference/proposal.md), feature 2.

## What it does
An LLM running on our own server explains a warning that happened, using "harness information" stored in a
vector database. This is retrieval-augmented generation: the matching stored text is looked up first, then
given to the model with the question.

## Pieces
| Piece | Planned | Decision |
|---|---|---|
| Chatbot logic | LangChain and LangGraph | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Conversation state (short-term memory) | LangGraph checkpoints | [D2](../decisions/d2-rag-langchain-langgraph.md) |
| Embeddings | Qwen/Qwen3-Embedding-4B | [D3](../decisions/d3-embedding-model.md) |
| Vector store | Qdrant | [D4](../decisions/d4-qdrant.md) |
| Long-term memory (across conversations) | Qdrant | [D9](../decisions/d9-qdrant-long-term-memory.md) |
| Model runtime | llama.cpp (the testbed has no GPU) | [D6](../decisions/d6-llm-runtime.md) |

## Open points
- Which chat model; only the embedding model is named.
- "Harness information" means incident records in phase 3 (what fired, values, how it ended), written by the
  worker. Runbooks and system docs are a later backlog item.
- Where the LangGraph checkpoints are stored. They hold short-term memory only (one conversation).
- How the chatbot reads and writes long-term memory in Qdrant, what it remembers, and for whom.
- Users will reach the chatbot on a small web page served by `sentinel web`
  ([D17](../decisions/d17-email-warnings-web-chat.md)), phase 4. Who may open it, and how a user is identified
  (which decides how memory is scoped per user), is open question 8.

Tracked in [../decisions/README.md](../decisions/README.md#open-questions).
