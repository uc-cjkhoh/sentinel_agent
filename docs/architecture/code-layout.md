---
components: []
status: phases 0-3 built; phase 4 planned
---
# Code layout

**Phases 0-3 are built**; their files are in the code repo's `README.md` (summary in `CLAUDE.md` section 6). This file lists only the files still to
create in the code repository `sentinel_agent_codebase/` on the testbed 10.168.50.40
([D14](../decisions/d14-testbed-development.md)), with the phase that creates each. When a phase is built, its
rows move to `CLAUDE.md` section 6. Design rules: [design.md](design.md).

## Package `src/sentinel/`
| Path | Phase | Purpose |
|---|---|---|
| `cli.py` | 4 | Has `settings --example`, `migrate`, `receiver`, `worker`, `scheduler`, `index-missing`; adds `web` |
| `llm/client.py` | 4 | OpenAI-compatible client for the llama.cpp server |
| `chatbot/graph.py` | 4 | LangGraph graph: retrieve, answer, remember |
| `chatbot/retrieval.py` | 4 | Search `incident_context` |
| `chatbot/memory.py` | 4 | Read and write `chat_memory` in Qdrant |
| `chatbot/checkpointer.py` | 4 | Checkpointer setup (storage per open question 6) |
| `web/app.py` | 4 | FastAPI app: `GET /` chat page, `POST /api/chat` |
| `web/static/chat.html` | 4 | The chat page: plain HTML and a little JavaScript, answers shown as text |

## Tests `tests/`
| Path | Phase | Covers |
|---|---|---|
| `integration/test_chatbot.py` | 4 | Fake LLM, look-up, memory write |
| `integration/test_web.py` | 4 | Chat endpoint input checks, answer returned as text |
