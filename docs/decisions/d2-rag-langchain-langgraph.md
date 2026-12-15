---
components: []
---
# D2: LangChain and LangGraph for RAG, with LangGraph checkpoints

- **Decision:** The chatbot's retrieval-augmented generation is built with LangChain and LangGraph; conversation state uses LangGraph checkpoints (https://reference.langchain.com/python/langgraph/checkpoints).
- **Source:** [proposal](../reference/proposal.md), Tech Stack.
- **Rationale:** Not stated in the proposal.
- **Consequences:** A checkpoint backend must be chosen (where state is persisted).
