---
components: []
status: built (phases 1-4)
---
# Architecture overview

Based on [the proposal](../reference/proposal.md). Built so far: the receiver, the message queue (MariaDB jobs
table), the worker, warning emails for Zabbix and generic events, ClickHouse threshold checks, the embedding
service and incident memory in Qdrant, and the chatbot on a small web page (Qwen3-8B in llama.cpp, LangGraph).
The reasons for each choice are in [../decisions/README.md](../decisions/README.md).

## Components
| Part | What it does | Technology |
|---|---|---|
| Zabbix | Collects server performance, application resource use, and TPS metrics | Zabbix ([D1](../decisions/d1-zabbix-monitoring.md)) |
| Database sources | Business data watched for trends and unusual values, e.g. ClickHouse | ClickHouse (how we connect is open) |
| Receiver | Always running; accepts messages from other parts by webhook or web request | Python 3.14, FastAPI ([D5](../decisions/d5-fastapi.md), [D8](../decisions/d8-receiver-queue-worker.md)) |
| Message queue | Holds received messages until a worker takes them | Jobs table in MariaDB, claimed with `SKIP LOCKED` ([D8](../decisions/d8-receiver-queue-worker.md), [D10](../decisions/d10-mariadb-queue.md)) |
| Worker | Handles messages, reads databases, talks to other parts, sends warnings | Python 3.14 ([D8](../decisions/d8-receiver-queue-worker.md)) |
| Vector store | Holds the background ("harness information") the chatbot looks up, and the chatbot's long-term memory | Qdrant ([D4](../decisions/d4-qdrant.md), [D9](../decisions/d9-qdrant-long-term-memory.md)) |
| Embedding model | Turns that text into vectors for search | Qwen3-Embedding-4B ([D3](../decisions/d3-embedding-model.md)) |
| Chat page | One small web page where users ask the chatbot | FastAPI, `sentinel web` ([D17](../decisions/d17-email-warnings-web-chat.md)) |
| Chatbot logic | Look-up-then-answer (RAG) flow and conversation state | LangChain, LangGraph with checkpoints ([D2](../decisions/d2-rag-langchain-langgraph.md)) |
| LLM runtime | Runs the chat model on our own server | llama.cpp, since the testbed has no GPU ([D6](../decisions/d6-llm-runtime.md)) |
| Relational store | Holds the message queue; other uses still open | MariaDB 12.3 LTS ([D7](../decisions/d7-mariadb.md), [D10](../decisions/d10-mariadb-queue.md)) |

## Relationships
```
 +------------------+   sends alerts (webhook)       +-----------+       requests        +------------------+
 |      Zabbix      |------------------------------->| Receiver  |<----------------------| Other components |
 +------------------+                                | (FastAPI) |                       +------------------+
          ^                                          +-----------+
          |                                                |
          |                                             enqueues
          |                                                v
          |                                        +-----------------+
          |                                        | Message queue   |
          |                                        | (MariaDB table) |
          |                                        +-----------------+
          |                                                |
          |                                           claimed by 
          |                                                v
          |          reads metrics                   +-----------+     warns by email     +------+
          +------------------------------------------|  Worker   |----------------------->| User |
                                                     +-----------+                        +------+
 +------------------+        reads data               |   |   |                              |
 |    ClickHouse    |<--------------------------------+   |   |                            asks (chat page)
 +------------------+                                     |   |                              v
 +------------------+   reads / writes (other uses open)  |   |   +--------------------------------+
 |     MariaDB      |<------------------------------------+   |   | Chatbot (LangChain, LangGraph) |
 +------------------+                                         |   +--------------------------------+
                                               writes context |      | retrieves  |               |
                                                              v      | context,   | prompts       | saves state
                                                    +-------------+  | reads and  |               |
                                                    |   Qdrant    |<-+ writes     |               |
                                                    +-------------+    memory     v               v
                                                                            +-------------+ +--------------+
                                                                            | LLM runtime | | Checkpointer |
                                                                            | llama.cpp   | | short-term   |
                                                                            | server      | | memory only  |
                                                                            +-------------+ +--------------+
```

| From | Relationship | To | Status |
|---|---|---|---|
| Zabbix | sends alerts to | Receiver | Webhook media type, built and tested on the test Zabbix (open question 5 asks to confirm it for production) |
| Other components | send requests to | Receiver | |
| Receiver | enqueues messages on | Message queue | One row per message in a MariaDB jobs table, duplicates dropped by source key ([D10](../decisions/d10-mariadb-queue.md)) |
| Worker | claims and completes jobs in | Message queue | `SELECT ... FOR UPDATE SKIP LOCKED`; retries with growing waits, `dead` after 8 tries ([D10](../decisions/d10-mariadb-queue.md)) |
| Worker | reads metrics from | Zabbix | Read-only API token, item values around each incident (built against the test Zabbix; production token: open question 4) |
| Worker | reads data from | ClickHouse | `clickhouse-connect` as a read-only user, limits in its server profile; tested on the test ClickHouse (production: open question 4) |
| Worker | reads / writes | MariaDB | Uses beyond the queue still open (open question 3) |
| Worker | writes incident context (embedded) to | Qdrant | Built: collection `incident_context`, one point per incident; runbooks later |
| Worker | warns | User | Email through SMTP ([D17](../decisions/d17-email-warnings-web-chat.md)); built, tested with Mailpit; company relay open (question 9) |
| User | asks | Chatbot | Chat page on `10.168.50.40:8092` (LAN) behind a shared token ([D17](../decisions/d17-email-warnings-web-chat.md), [D22](../decisions/d22-chat-access.md), provisional) |
| Chatbot | retrieves context from | Qdrant | |
| Chatbot | reads and writes long-term memory in | Qdrant | `chat_memory`, notes per user ([D9](../decisions/d9-qdrant-long-term-memory.md), [D21](../decisions/d21-long-term-memory.md)) |
| Chatbot | prompts | LLM runtime | Qwen3-8B Q4_K_M in llama.cpp (4B until 2026-12-16), thinking off ([D19](../decisions/d19-chat-model.md)) |
| Chatbot | saves conversation state to | Checkpointer | Short-term memory only (one conversation); `SqliteSaver` on volume `sentinel-chat` ([D20](../decisions/d20-checkpoint-storage.md)). Long-term memory is in Qdrant |
| Worker, Chatbot | embed text with | Embedding model | |

## Rules to keep
- The receiver only accepts messages and queues them. All slow work (queries, embedding, LLM calls) happens
  in the worker, so a burst of alerts cannot block new ones coming in.
- Sentinel Agent only reads data sources. It writes only to its own databases: MariaDB (which holds the
  queue) and Qdrant.
- The LLM runs on our own host, so incident data never goes to an outside service.

## Where it runs
Every container, port and URL as built: [topology.md](topology.md).

Host 10.168.50.40, which is also the development and test machine ([D14](../decisions/d14-testbed-development.md)):
No GPU, 8 vCPU, 15 GiB RAM, Docker and Compose installed ([testbed host](../operations/testbed-host.md)).
