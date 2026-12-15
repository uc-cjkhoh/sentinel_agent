---
components: [chatbot]
---
# D21: Long-term memory as explicit "remember" notes in Qdrant, per user

- **Decision:** Long-term memory is a Qdrant collection `chat_memory`. A message that asks the chatbot to
  remember something ("remember ...", "please remember that ...") is saved as a note with the user id; before
  every answer the three notes of that user closest to the question are given to the model. Notes are never
  shared between users. Text that looks like a credential (password, token, key or a long random string) is
  refused and not saved. Answers open question 7.
- **Source:** builder's call (2026-12-15); **provisional until the user confirms**.
- **Why:** a 4B model on the CPU is slow and unreliable at deciding by itself when to call memory tools; an
  explicit request is predictable, testable and cannot save things the user did not mean to keep.
- **What follows:** the chatbot only remembers what it is asked to. The user id comes from [D22](d22-chat-access.md).
