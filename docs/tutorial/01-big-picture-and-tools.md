---
components: [pyproject.toml, .python-version, Dockerfile, compose.yaml]
---
# Chapter 1: The big picture and your tools

**You will:** understand what we are building, and install the tools everything else needs.
**Before this:** nothing.

## The problem
A shop's payment server runs out of disk space at night. Nobody notices until customers complain in the
morning. Monitoring software may have seen it, but it sent 400 messages, so the one that mattered was buried.

Sentinel Agent has two jobs:
1. **Warn.** Turn many raw signals into one clear email per problem, and one when it is over.
2. **Explain.** Let people ask "what happened to the payment server?" and answer from stored history. Since
   the last phase the AI can also look at live business data, by writing database queries that a guard checks
   and that can only read.

The finished real system has these parts. Each gets its own chapter, and you build a small version of it:
- A **receiver**, the front door that accepts alerts, and a **queue** (a table in MariaDB) that holds them.
- **Workers** that take jobs from the queue, keep a record of each incident and send **emails**.
- **Zabbix**, which watches servers, and **ClickHouse**, a large analytics database whose daily data batches
  are checked for sudden changes.
- **Qdrant**, a store that finds past incidents by meaning, and a **language model** running on your own machine.
- A **chatbot** on one web page, and a **data agent**: the chatbot's way to query ClickHouse itself.

There is a second, quieter problem: **building** such a thing. It needs a database, a web server, an email
server and an AI model. Installed by hand, each computer ends up slightly different, and code that works on
yours fails on mine.

## Words you need first
| Word | Plain meaning |
|---|---|
| Terminal | A window where you type commands instead of clicking |
| Server | A computer, or a program, that waits for requests and answers them |
| Port | A numbered door on a computer. A web page may be behind door 8080, a database behind 3306 |
| `localhost` / `127.0.0.1` | "This same computer" |
| Container | A sealed box holding a program plus everything it needs. It runs the same on every computer |
| Image | The recipe result a container is started from. One image can start many containers |
| Repository (repo) | A project folder whose full history is recorded by Git |
| Dependency | Someone else's code that your code uses |

## The options: how do we make every computer the same?
| Option | Good | Bad |
|---|---|---|
| Install everything by hand | Nothing new to learn | Every computer drifts; hard to undo; hard to repeat |
| A virtual machine | Fully separate | Heavy: a whole operating system per machine |
| **Docker containers** | Light, repeatable, described in a text file you can share | You must learn a few Docker words |

## Why this one
- **The project recorded** ([D12](../decisions/d12-docker-compose-single-package.md)): the same setup works
  everywhere, and the databases and AI servers already come as ready-made images. One code repository per
  service was rejected as too heavy for a single host.
- **In general:** deleting a container leaves your computer clean. For a beginner, that makes it safe to
  experiment.

For Python the project uses **uv** ([D13](../decisions/d13-uv-generated-config.md)). It installs the right
Python version and the dependencies, and writes down the exact versions so everyone gets the same ones. You do
not install Python yourself: uv downloads its own copy of Python 3.14 and never touches the one your
computer may already have. The real project insists on this; the testbed's own Python is 3.9 and is never used.

## Build it: install the tools
You need a computer with about 8 GB of free memory and 15 GB of free disk for the whole tutorial (chapters 1-8
need far less), and an internet connection.

**Windows:** first install WSL2, which gives you a Linux terminal, by running `wsl --install` in PowerShell as
administrator and restarting. Do everything below in the Ubuntu window. **macOS and Linux:** use the normal
terminal.

1. **Docker** runs the containers. Install Docker Desktop from <https://docs.docker.com/get-docker/> (on Linux,
   Docker Engine with the Compose plugin). Start it.
2. **Git** records every change you make, so you can always go back. Get it from <https://git-scm.com/downloads>.
3. **uv** manages Python. The real project uses uv 0.13.15, and its Dockerfile copies exactly that version
   into the image. To get the same one on your computer:

   ```bash
   curl -LsSf https://astral.sh/uv/0.13.15/install.sh | sh
   ```

   Close the terminal and open it again afterwards. The version in the address is uv's documented way to ask
   for one version; this exact address answered on 2026-12-17, but the install was not run for the tutorial. Without `0.13.15/` you
   get the newest uv, which should also work, but one line in your `pyproject.toml` (chapter 2) will then name
   a different version range than the one shown.
4. **A text editor.** Any will do; <https://code.visualstudio.com> is free and common.

Git wants to know who is making changes. Use your own details:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### The versions the real project runs
You do not need these exact versions. They are what the testbed had on 2026-12-15 and 2026-12-17, so if
something behaves differently for you, this is the first thing to compare.

| Tool | On the testbed | Where it is written down |
|---|---|---|
| Docker | 29.9.2 | [testbed host](../operations/testbed-host.md) |
| Docker Compose | v5.6.0 | same |
| Git | 2.52.0 | `git --version` on the testbed |
| uv | 0.13.15 | `Dockerfile` (`ghcr.io/astral-sh/uv:0.13.15`) and `pyproject.toml` (`uv_build>=0.13.15,<0.14.0`) |
| Python | 3.14 (3.14.11 installed by uv) | `.python-version` reads `3.14`; `Dockerfile` starts `FROM python:3.14-slim` |
| MariaDB | image `mariadb:12.3` (12.3.4 running) | `compose.yaml` |

## Check it works
```bash
docker run --rm hello-world
docker compose version
git --version
uv --version
```

The first command should print "Hello from Docker!". The others print a version number; for uv,
`uv 0.13.15` if you used the address above.

- `docker: command not found`: Docker is not installed, or the terminal was open before you installed it.
- `Cannot connect to the Docker daemon`: Docker Desktop is not running. Start it and wait a moment.
- `uv: command not found`: open a new terminal. The installer puts uv in `~/.local/bin`, and only new
  terminals know that folder.

## How the real project was built
Nobody built it in one go. It went in phases, and **each phase ended with something that worked**, merged into
the `main` branch and given a version tag:

| Phase | What was added | Tag | Your chapters |
|---|---|---|---|
| 0. Repository | uv package `sentinel` on Python 3.14, dependencies, dev tools | - | 2 |
| 1. Foundations | Settings, logger, command line, Dockerfile, compose, tables, queue (41 tests) | `v0.1.0` | 2-4 |
| 2. Zabbix to email | Receiver, worker, incidents, email, storm guard, test Zabbix | `v0.2.0` | 5-9 |
| 3. Checks and memory | ClickHouse checks, embeddings, Qdrant (189 tests) | `v0.3.0` | 10-11 |
| 4. Chatbot | Language model, chatbot, web page (237 tests) | `v0.4.0` | 12-14 |
| 5. Anomalies in `data_em` | Batch days of one ClickHouse table, the product's own threshold rules, one summary email a day. It replaced the phase 3 checks | `v0.5.0` | 10 (a note) |
| Chat page redo | A page like a chat app, with the route of each answer shown live | `v0.6.0` | 14 |
| 6. Data agent | The chat model writes guarded, read-only SQL. Qdrant keeps only the table cards (461 tests) | `v0.7.0`, fixes in `v0.7.1` to `v0.7.4` | 16 |

The test counts come from the [change log](../../CHANGELOG.md); a row without one has none there. In every
phase the loop was the same: write down what is wanted, write a test, write the code, run all checks, try it on
real containers, review it, save it. You will follow that loop too.

## Lessons from the real build
- **Look at the machine first.** The proposal's only to-do was to check the host's hardware. It turned out to
  have no graphics card and 15 GiB of memory, and that decided which AI models could be used at all
  ([testbed host](../operations/testbed-host.md)).
- **Write decisions down with the rejected options.** Teams messages were planned first and later replaced by
  email. The [old decision](../decisions/d11-teams-phased-delivery.md) is kept, so nobody repeats the debate.
- **Check versions instead of assuming them.** The test Zabbix database first ran MariaDB 11.4, a choice that
  "rested on an unchecked assumption". Zabbix 7.0.32 supports 12.3, so it was moved back to 12.3 in the phase 2
  review (code commit `844ea55`).

## Where this is in the real project
| Topic | Look at |
|---|---|
| All parts and how they connect | [architecture/overview.md](../architecture/overview.md) |
| What each phase added, and when | [implementation plan](../development/backlog/implementation-plan/index.md) and the [change log](../../CHANGELOG.md) |
| Every container, port and address | [architecture/topology.md](../architecture/topology.md) |
| Goals and things that must never happen | [architecture/design.md](../architecture/design.md) |
| A map of the code: "where to find things" | `README.md` in the code repository |
| Tool versions | `.python-version`, `pyproject.toml`, `Dockerfile`, `compose.yaml` in the code repository |

Next: [chapter 2, the project skeleton](02-project-skeleton.md).
