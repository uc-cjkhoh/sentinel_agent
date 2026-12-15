---
components: []
---
# Glossary

| Term | Meaning here |
|---|---|
| Anomaly | A metric value or data trend outside what is expected; the reason for a warning. ClickHouse rules compare one number with a threshold; the number can itself be a trend (example rule `api_tps_drop`: the last 10 minutes against the 20 before). |
| Warning / alert | The message Sentinel Agent sends a user about a critical application, module or server state. |
| Chat page | The one web page, served by `sentinel web` in phase 4, where users ask the chatbot (D17). |
| Mailpit | A test mail server in the compose profile `mail-test`; it catches every email so tests never reach real mailboxes. |
| Harness information | The background stored in Qdrant that the chatbot looks up to explain a warning. In phase 3: incident records only. |
| RAG | Retrieval-augmented generation: look up the stored text that matches the question, then give it to the LLM with the question. |
| Embedding | A list of numbers that stands for a piece of text, made by the embedding model and stored in Qdrant. |
| Checkpoint | Saved LangGraph conversation state, so a chat can resume. |
| Receiver | The always-running part that accepts webhooks and web requests and puts them in the queue. |
| Worker | The part that takes queued messages and does the work. |
| TPS | Transactions per second, a measure of how much work a system handles, collected through Zabbix. |
