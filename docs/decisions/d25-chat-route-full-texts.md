---
components: [web, chatbot]
---
# D25: The chat page shows the full texts of each route step, the whole prompt included

- **Decision** (user's request, 2026-12-17: "I want to see the full prompt, to know what has been passed to
  the LLM"): the live route in the chat page's "Process route" sidebar carries, under each step, the full
  texts that step read or sent, folded until opened:
  - Routed: the question (or the message with the note); Note embedded: the note.
  - Question embedded: the exact text sent to `embeddings` (the search instruction plus the question).
  - Incidents searched: every incident record found, kept or left out, with its score; Carried over: the
    records that will be sent.
  - Anomalies listed and Data searched: the data_em records (day totals, digest, anomalies, table cards).
  - Notes recalled: the user's notes, with scores.
  - **Prompt built: every message passed to the model**, in order (system, the earlier turns kept, the user
    message with the records and the question), each with its role and size, plus the request settings
    (`POST .../v1/chat/completions`, `max_tokens`, `temperature`, thinking off). The texts come from
    `llm/client.py` `request_body`, the same function that builds the request, so what is shown is what was
    sent.
  - Model answered: the model's raw reply, before the page formats it. Answered from the digest: the reply.
- **How:** `step(..., payload=...)` publishes the texts only in the live step event of `/api/chat/stream`.
  The step kept in the route (saved in the LangGraph checkpoint, returned by `/api/chat` and in the `answer`
  event) stays sizes, counts, ids, scores and timings, as before. Texts are not logged. (The checkpoint's
  state has held the retrieved records themselves, `incidents`, `carried` and `data`, since phases 4-5, and
  the conversation's questions and answers; D25 changes neither. The system prompt is never saved.) A refused note (it looks like a
  credential) never has texts: it is answered before the graph, as before.
- **Switch:** `SENTINEL_CHAT_SHOW_PROMPT` (default `true`). With `false` the events carry no texts.
- **Replaces** the rule that the route never holds question, note, record or prompt text
  ([concepts/ai-chatbot.md](../concepts/ai-chatbot.md) point 6), for the live events only.
- **Consequences:**
  - The texts cross the LAN in plain HTTP, like the questions and answers already do (D22 override of
    2026-12-16). They include incident records from Zabbix and data_em figures.
  - User ids are declared, not verified (D22): anyone with the token who types another user's name now sees
    that user's notes word for word under "Notes recalled", not only as the model's paraphrase.
  - Up to about 10 000 characters more per question go to the browser; the page keeps them only in memory.
- **Checked** 2026-12-17: tests prove the shown messages equal those the (fake) model received, their total
  equals the size the route reports, the saved route has no texts, the saved state has no system prompt,
  and the logs have no record text. Live: "What happened with the api TPS?" showed 2 messages of 926 and 1090 characters, 2016 in all,
  equal to the route's "2 messages, 2016 characters". See [concepts/ai-chatbot.md](../concepts/ai-chatbot.md).
