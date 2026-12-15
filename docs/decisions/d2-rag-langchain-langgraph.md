---
components: []
---
# D2: LangChain and LangGraph for RAG, with LangGraph checkpoints

- **Decision:** The chatbot's look-up-then-answer flow (RAG) is built with LangChain and LangGraph; conversation
  state is saved with LangGraph checkpoints (https://reference.langchain.com/python/langgraph/checkpoints).
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Why:** Not stated in the proposal.
- **What follows:** We must choose where checkpoints are stored. Checkpoints give short-term memory only: they
  belong to one conversation thread (`thread_id`). Memory across threads lives in Qdrant ([D9](d9-qdrant-long-term-memory.md)), not in
  the checkpointer. Sources: https://docs.langchain.com/oss/python/langgraph/memory and
  https://docs.langchain.com/oss/python/langgraph/persistence.
