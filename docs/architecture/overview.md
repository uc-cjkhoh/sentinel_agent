---
components: []
status: proposed, not built
---
# Architecture overview

**Proposed, not built.** Derived from [the proposal](../reference/proposal.md). No component exists or has
been verified. Choices are recorded in [../decisions/README.md](../decisions/README.md).

## Components
| Component | Role | Technology (proposed) |
|---|---|---|
| Zabbix | Collects OS performance, application resource usage, and TPS metrics | Zabbix ([D1](../decisions/d1-zabbix-monitoring.md)) |
| Database sources | Business data watched for trends and anomalies, e.g. ClickHouse | ClickHouse (access method open) |
| Receiver | Stays up to accept messages from other components by webhook or web request | Python 3.14, FastAPI ([D5](../decisions/d5-fastapi.md), [D8](../decisions/d8-receiver-queue-worker.md)) |
| Message queue | Holds received messages until a worker takes them | Technology open ([D8](../decisions/d8-receiver-queue-worker.md)) |
| Worker | Processes messages, reads databases, talks to other components, raises warnings | Python 3.14 ([D8](../decisions/d8-receiver-queue-worker.md)) |
| Vector store | Holds the context ("harness information") the chatbot retrieves from, and the chatbot's long-term memory | Qdrant ([D4](../decisions/d4-qdrant.md), [D9](../decisions/d9-qdrant-long-term-memory.md)) |
| Embedding model | Turns that context into vectors | Qwen3-Embedding-4B ([D3](../decisions/d3-embedding-model.md)) |
| Chatbot orchestration | RAG pipeline and conversation state | LangChain, LangGraph with checkpoints ([D2](../decisions/d2-rag-langchain-langgraph.md)) |
| LLM runtime | Serves the self-hosted chat model | llama.cpp on CPU-only hosts, vLLM with a GPU ([D6](../decisions/d6-llm-runtime.md)) |
| Relational store | Purpose not stated in the proposal | MariaDB 12.3 LTS ([D7](../decisions/d7-mariadb.md)) |

## Relationships
```
 +------------------+   sends alerts (method open)   +-----------+       requests        +------------------+
 |      Zabbix      |------------------------------->| Receiver  |<----------------------| Other components |
 +------------------+                                | (FastAPI) |                       +------------------+
          ^                                          +-----------+
          |                                                |
          |                                             enqueues
          |                                                v
          |                                        +---------------+
          |                                        | Message queue |
          |                                        +---------------+
          |                                                |
          |                                           consumed by
          |                                                v
          |          reads metrics                   +-----------+         warns          +------+
          +------------------------------------------|  Worker   |----------------------->| User |
                                                     +-----------+                        +------+
 +------------------+        reads data               |   |   |                              |
 |    ClickHouse    |<--------------------------------+   |   |                            asks
 +------------------+                                     |   |                              v
 +------------------+   reads / writes (role open)        |   |   +--------------------------------+
 |     MariaDB      |<------------------------------------+   |   | Chatbot (LangChain, LangGraph) |
 +------------------+                                         |   +--------------------------------+
                                               writes context |      | retrieves  |               |
                                                              v      | context,   | prompts       | saves state
                                                    +-------------+  | reads and  |               |
                                                    |   Qdrant    |<-+ writes     |               |
                                                    +-------------+    memory     v               v
                                                                            +-------------+ +--------------+
                                                                            | LLM runtime | | Checkpointer |
                                                                            | llama.cpp / | | short-term   |
                                                                            |    vLLM     | | memory only  |
                                                                            +-------------+ +--------------+
```

| From | Relationship | To | Status |
|---|---|---|---|
| Zabbix | sends alerts to | Receiver | Delivery method open (webhook or polling) |
| Other components | send requests to | Receiver | |
| Receiver | enqueues messages on | Message queue | Queue technology open |
| Worker | consumes messages from | Message queue | |
| Worker | reads metrics from | Zabbix | |
| Worker | reads data from | ClickHouse | Access method open |
| Worker | reads / writes | MariaDB | MariaDB's role open |
| Worker | writes incident context (embedded) to | Qdrant | Contents of "harness information" open |
| Worker | warns | User | Channel open |
| User | asks | Chatbot | Access (UI, chat tool, API) open |
| Chatbot | retrieves context from | Qdrant | |
| Chatbot | reads and writes long-term memory in | Qdrant | [D9](../decisions/d9-qdrant-long-term-memory.md); integration method open |
| Chatbot | prompts | LLM runtime | Chat model open |
| Chatbot | saves conversation state to | Checkpointer | Short-term (per-thread) memory only; backend open. Long-term memory is in Qdrant ([D9](../decisions/d9-qdrant-long-term-memory.md)) |
| Worker, Chatbot | embed text with | Embedding model | |

## Boundaries worth keeping
- The receiver only accepts and enqueues; all slow work (queries, embedding, LLM calls) is in the worker, so
  a burst of alerts cannot block intake.
- Data sources are read; Sentinel Agent writes only to its own stores (queue, Qdrant, and MariaDB if that is
  its role).
- The LLM runs on the project's own host; incident data is not sent to an outside service.

## Deployment target
Host 10.168.50.40. Its spec (CPU-only or GPU) is not known yet and decides the LLM runtime
([backlog](../development/backlog/environment.md)).
