# Sentinel Agent knowledge base

Sentinel Agent watches applications, modules and servers and warns users when something is in a critical
state, and a chatbot running on our own server explains each warning.

**Status: all four phases built** on the testbed (`main`, tag `v0.4.0`):
- warning emails for Zabbix and other components' events (severity filter, storm guard, flapping);
- ClickHouse threshold checks;
- incident memory in Qdrant;
- a chatbot on a small web page.

Not yet seen working:
- the company SMTP relay (open question 9); only the Mailpit test mailbox has received mail;
- a production ClickHouse (open question 4).

Decisions D18-D22 were made by the builder and wait for confirmation. The design follows the
[project proposal](docs/reference/proposal.md).

## Start here
| Read | For |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Working rules, commands, folder map, where things live |
| [docs/architecture/overview.md](docs/architecture/overview.md) | The parts and how data moves between them |
| [docs/architecture/topology.md](docs/architecture/topology.md) | What runs on the testbed: containers, connections, ports, URLs |
| [docs/architecture/design.md](docs/architecture/design.md) | Full design and the build phases |
| [docs/concepts/index.md](docs/concepts/index.md) | The two features: metrics monitoring and the AI chatbot |
| [docs/decisions/README.md](docs/decisions/README.md) | Technology decisions D1..D23 and open questions |
| [docs/development/backlog/index.md](docs/development/backlog/index.md) | What to do next |
| [docs/tutorial/index.md](docs/tutorial/index.md) | Beginner's tutorial: build a small version from scratch, chapter by chapter |
| [docs/README.md](docs/README.md) | Full docs index |

## What it is not
- Not a replacement for Zabbix: Zabbix collects server and application metrics, and Sentinel Agent reads them.
- Not a cloud AI service: the language model runs on our own server, with llama.cpp
  ([D6](docs/decisions/d6-llm-runtime.md)).
- Not a dashboard: users get warnings by email and ask the chatbot on one small web page
  ([D17](docs/decisions/d17-email-warnings-web-chat.md)).
