---
components: []
---
# Glossary

| Term | Meaning here |
|---|---|
| Anomaly | A metric value or data trend outside what is expected. Phase 5: a row of `anomalies`, one hour of `data_em` where a threshold rule of the product breached (for example login success rate down more than 70% on the hour before) ([D24](../decisions/d24-data-em-anomalies.md)). |
| Batch day | One `par_date` of a ClickHouse table loaded in a batch; queued for `em_day` once its row count stops changing (settle time). |
| data_em | `roam353_report_celcom.data_em`: one row per roaming signalling event (location update, GPRS LU, ULR and others) with result, partner network, RAT and home network. |
| data_insights | The Qdrant collection of day summaries, anomaly records and table cards the chatbot searches for data_em questions. |
| Threshold rule | A row of `roam353_report_celcom.thresholds`, the product's own alert rules; Sentinel uses the active `compare_to_trend` rows. |
| RAT | Radio access technology: GSM, UMTS, LTE, 5G NSA (`rat_type` 1001, 1000, 1004, 3000). |
| MVNO | A virtual operator on a host network; Celcom MVNOs (502-1952 to 1964) are counted as Celcom 502-19. |
| Warning / alert | The message Sentinel Agent sends a user about a critical application, module or server state. |
| Chat page | The one web page, served by `sentinel web` in phase 4, where users ask the chatbot (D17). |
| Mailpit | A test mail server in the compose profile `mail-test`; it catches every email so tests never reach real mailboxes. |
| Harness information | The background stored in Qdrant that the chatbot looks up to explain a warning. Incident records (phase 3) and data_em records in `data_insights` (phase 5). |
| RAG | Retrieval-augmented generation: look up the stored text that matches the question, then give it to the LLM with the question. |
| Embedding | A list of numbers that stands for a piece of text, made by the embedding model and stored in Qdrant. |
| Checkpoint | Saved LangGraph conversation state, so a chat can resume. |
| Receiver | The always-running part that accepts webhooks and web requests and puts them in the queue. |
| Worker | The part that takes queued messages and does the work. |
| TPS | Transactions per second, a measure of how much work a system handles, collected through Zabbix. |
