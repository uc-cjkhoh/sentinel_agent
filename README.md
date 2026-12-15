# Sentinel Agent knowledge base

Sentinel Agent watches applications, modules and servers and warns users when something is in a critical
state. A chatbot running on our own server will later explain each warning.

**Status: phase 2 of 4 built.** On the testbed (`main`, tag `v0.2.0`): a receiver for Zabbix webhooks and
other components' events, a worker that tracks incidents and sends warning emails (severity filter, storm
guard, flapping), and a Dockerised test Zabbix and test mailbox. Emails have only reached the Mailpit test
mailbox, not the company relay (open question 9). Everything after phase 2 describes the *planned*
system, based on the [project proposal](docs/reference/proposal.md).

## Start here
| Read | For |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Working rules, commands, folder map, where things live |
| [docs/architecture/overview.md](docs/architecture/overview.md) | Planned parts and how data moves between them |
| [docs/architecture/design.md](docs/architecture/design.md) | Full design and the build phases |
| [docs/concepts/index.md](docs/concepts/index.md) | The two features: metrics monitoring and the AI chatbot |
| [docs/decisions/README.md](docs/decisions/README.md) | Technology decisions D1..D17 and open questions |
| [docs/development/backlog/index.md](docs/development/backlog/index.md) | What to do next |
| [docs/README.md](docs/README.md) | Full docs index |

## What it is not
- Not working yet: ClickHouse checks and incident memory (phase 3), the chatbot (phase 4).
- Not a replacement for Zabbix: Zabbix collects server and application metrics, and Sentinel Agent reads them.
- Not a cloud AI service: the language model runs on our own server, with llama.cpp
  ([D6](docs/decisions/d6-llm-runtime.md)).
- Not a dashboard: users get warnings by email, and later ask the chatbot on one small web page
  ([D17](docs/decisions/d17-email-warnings-web-chat.md)).
