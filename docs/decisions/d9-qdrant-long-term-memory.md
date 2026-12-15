---
components: []
---
# D9: Qdrant for the chatbot's long-term memory

- **Decision:** The chatbot's long-term memory (what it remembers across conversations) is stored in Qdrant.
  Short-term memory stays in LangGraph checkpoints ([D2](d2-rag-langchain-langgraph.md)).
- **Source:** user decision, not in the [proposal](../reference/proposal.md).
- **Why:** Not stated. Qdrant is already in the stack ([D4](d4-qdrant.md)), so no new database is needed.
- **What follows:**
  - LangGraph checkpoints cover one thread only; memory across threads is a LangGraph store (`BaseStore`,
    added with `compile(checkpointer=..., store=...)`). The LangChain docs we read only name
    `InMemoryStore`, and we found no official Qdrant store. So how to connect it is open: a custom
    `BaseStore` on top of Qdrant, or memory read and write tools in the chatbot (open question 7).
  - Memories are turned into vectors with the same model as the incidents ([D3](d3-embedding-model.md)).
  - Keep memory in its own collection, apart from the incidents, so looking up an explanation does not pull
    in chat memories, and each can be cleared on its own.
  - Memory written from user chat is not trusted: it must not hold credentials, and it is never treated as a
    checked fact about the monitored systems.
- **Sources:** https://docs.langchain.com/oss/python/langgraph/memory,
  https://docs.langchain.com/oss/python/langgraph/persistence.
