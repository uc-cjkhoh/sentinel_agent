# Sentinel Agent knowledge base

Sentinel Agent is a monitoring agent that warns users about critical application, module or OS status, and
a self-hosted AI chatbot that explains the warnings it raised.

**Status: proposal stage. No code exists yet.** Everything here describes the *planned* system from the
[project proposal](docs/reference/proposal.md). Nothing is built, installed or verified.

## Start here
| Read | For |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Working rules, commands, directory map, where things live |
| [docs/architecture/overview.md](docs/architecture/overview.md) | Planned components and data flow |
| [docs/concepts/index.md](docs/concepts/index.md) | The two features: metrics monitoring and the AI chatbot |
| [docs/decisions/README.md](docs/decisions/README.md) | Stack decisions D1..D10 and open questions |
| [docs/development/backlog/index.md](docs/development/backlog/index.md) | What to do next |
| [docs/README.md](docs/README.md) | Full docs index |

## What it is not
- Not built: no code repository content, no deployment, no running service.
- Not a replacement for Zabbix: Zabbix collects OS and application metrics; Sentinel Agent consumes them.
- Not a cloud LLM client: the proposal specifies a self-hosted model (llama.cpp on CPU, vLLM on GPU).
- No user interface is specified yet (see the open questions in [docs/decisions/README.md](docs/decisions/README.md)).
