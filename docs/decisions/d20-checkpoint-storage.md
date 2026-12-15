---
components: [chatbot]
---
# D20: LangGraph checkpoints in SQLite on a volume

- **Decision:** Conversation state (short-term memory) is saved with LangGraph's official `SqliteSaver` in
  `/data/checkpoints.sqlite` on the compose volume `sentinel-chat`, used only by the `web` service. The thread
  id is the conversation id the chat page creates. Answers open question 6.
- **Source:** builder's call (2026-12-15), the plan's suggestion; **provisional until the user confirms**.
- **Why:** official package, no server to run; a MariaDB checkpointer would rely on an unverified community
  package. One `web` process writes the file.
- **What follows:** checkpoints are not shared between hosts; running more than one `web` process needs a
  different store.
