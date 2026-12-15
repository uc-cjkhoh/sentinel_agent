---
components: []
---
# Phase 4: Chatbot on a web page

Users ask the chatbot on one small web page served by `sentinel web`
([D17](../../../decisions/d17-email-warnings-web-chat.md)). Not blocked on other teams. Task level; fill in
the steps when the phase starts. Branch `phase-4-chatbot`, `[testbed]` except `[KB]`.

### Task 4.0: Decisions before code
Each becomes a decision file in the KB before the matching task starts:
- **Chat model** (open question 2): a GGUF model that fits the RAM left after Task 3.4; measure tokens per
  second on the 8 vCPUs. Try first: a 7-8B instruct model at Q4_K_M.
- **Checkpoint storage** (open question 6): suggestion: `SqliteSaver` on a compose volume (official LangGraph
  package); MariaDB would rely on an unverified community package.
- **Long-term memory hookup** (open question 7): suggestion: memory read and write tools in the graph over a
  `chat_memory` Qdrant collection, scoped per user id as open question 8 defines it.
- **Chat page access and user identity** (open question 8): who may open the page, whether it needs a login,
  where the user id comes from, and the limits on questions per user and answered at once (the LLM is
  CPU-only on the shared host). Needed before Task 4.3.

### Task 4.1: LLM runtime and client
- Compose **(H)** service `llm` (`ghcr.io/ggml-org/llama.cpp:server`, chosen model, `127.0.0.1:8091`, profile `chat`).
- `llm/client.py`: `chat(messages: list[dict], max_tokens: int = 512, timeout_s: float = 120) -> str` against
  `/v1/chat/completions`.
- Tests (mocked HTTP): `test_chat_returns_text`, `test_timeout_raises`.

### Task 4.2: Chatbot graph
- `chatbot/retrieval.py`: `retrieve(question: str, limit: int = 5) -> list[dict]` over `incident_context`.
- `chatbot/memory.py`: `remember(user_id: str, text: str)`, `recall(user_id: str, query: str, limit: int = 3)`
  over `chat_memory`; refuses text that looks like a credential.
- `chatbot/checkpointer.py`: builds the chosen checkpointer.
- `chatbot/graph.py`: `build_graph(...)` with nodes retrieve, recall, answer, remember; thread id = a
  conversation id the page creates and sends with each question; the answer cites incident ids it used and says when nothing relevant was found.
- Tests (mocked LLM and embeddings, real Qdrant): `test_answer_uses_retrieved_incident`,
  `test_no_context_says_so`, `test_memory_persists_across_threads`, `test_state_resumes_same_thread`,
  `test_credential_like_text_not_remembered`.

### Task 4.3: Web chat page
- `web/app.py`: FastAPI app with `GET /` (serves `web/static/chat.html`) and `POST /api/chat`
  (`{"conversation_id": str, "question": str}` in, `{"answer": str, "incident_ids": [...]}` out). The question is
  checked (plain text, at most 2000 characters, 422 otherwise) before it reaches the prompt. Access control as
  decided in Task 4.0.
- `web/static/chat.html` **(H)**: one page, plain HTML and a little JavaScript, no framework or build step;
  answers are inserted with `textContent`, never as HTML.
- `cli.py` command `web`; compose **(H)** service `web` (profile `chat`), port on the testbed's own network.
- Tests (`integration/test_web.py`): `test_page_served`, `test_question_routes_to_graph`,
  `test_long_question_422`, `test_concurrent_questions_limited`, `test_graph_error_returns_friendly_reply`, plus the access tests from Task 4.0.

### Task 4.4: Phase 4 sign-off and docs
- On the chat page, ask about a phase 2 or 3 incident: the answer names the incident and its
  values. Ask a follow-up in a new conversation: the remembered preference is used.
- `[KB]`: chatbot behaviour as current state, decisions, trim this file; commit. Ask to merge; tag `v0.4.0`.
