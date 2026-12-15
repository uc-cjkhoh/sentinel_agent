---
components: []
---
# D2: LangChain and LangGraph for RAG, with LangGraph checkpoints

- **Decision:** The chatbot's retrieval-augmented generation is built with LangChain and LangGraph; conversation state uses LangGraph checkpoints (https://reference.langchain.com/python/langgraph/checkpoints).
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** A checkpoint backend must be chosen. Checkpoints give short-term memory only: state is
  scoped to one conversation thread (`thread_id`). Memory across threads lives in Qdrant ([D9](d9-qdrant-long-term-memory.md)), not in
  the checkpointer. Sources: https://docs.langchain.com/oss/python/langgraph/memory and
  https://docs.langchain.com/oss/python/langgraph/persistence.
