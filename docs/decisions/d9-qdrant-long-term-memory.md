---
components: []
---
# D9: Qdrant for the chatbot's long-term memory

- **Decision:** The chatbot's long-term memory (what it remembers across conversations) is stored in Qdrant.
  Short-term memory stays in LangGraph checkpoints ([D2](d2-rag-langchain-langgraph.md)).
- **Source:** user decision, not in the [proposal](../reference/proposal.md).
- **Rationale:** Not stated. Qdrant is already in the stack ([D4](d4-qdrant.md)), so no new store is added.
- **Consequences:**
  - LangGraph checkpoints are per-thread only; cross-thread memory is a LangGraph store (`BaseStore`,
    attached with `compile(checkpointer=..., store=...)`). The LangChain docs read for this decision name
    only `InMemoryStore`; no official Qdrant-backed store was found, so the integration is open: a custom
    `BaseStore` over Qdrant, or memory read and write tools in the graph (open question 11).
  - Memories are embedded with the same model as the incident context ([D3](d3-embedding-model.md)).
  - Keep memory in its own collection, apart from incident context, so retrieval for an explanation does
    not pull in chat memories and each can be cleared on its own.
  - Memory written from user chat is untrusted input: it must not carry credentials, and it is not
    treated as verified fact about the monitored systems.
- **Sources:** https://docs.langchain.com/oss/python/langgraph/memory,
  https://docs.langchain.com/oss/python/langgraph/persistence.
