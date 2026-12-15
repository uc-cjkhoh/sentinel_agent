---
components: []
---
# Phase 4: Chatbot on a web page

**Done 2026-12-15**, merged into `main`, tag `v0.4.0`. What was built is described as current state in
[ai-chatbot.md](../../../concepts/ai-chatbot.md) and decisions [D19](../../../decisions/d19-chat-model.md)-[D22](../../../decisions/d22-chat-access.md)
(all provisional). Build record: [phase-2-4-ledger.md](../../run-logs/phase-2-4-ledger.md).

## Sign-off (seen on the testbed)
- Asked about the ClickHouse incident: "Incident #18: ... below 20 for 1 minute ... value 4.83 ... recovered
  to 100.15"; follow-up in the same conversation answered from the same incident.
- "Remember that I want all times in Malaysia time (UTC+8)", then a new conversation: the answer gave the
  start time in UTC and UTC+8. Another user's answer did not.
- Headless Chromium drove the page end to end with no console errors; HTML in a question shown as text.

## Left
- Who may open the page and how users are identified (open question 8). Until then: testbed only, shared
  token, declared user names.
- Answer quality is that of a 4B model on the CPU (see the known limits in ai-chatbot.md).
