---
components: []
---
# Chapter 1: The big picture and your tools

**You will:** understand what we are building, and install the three tools everything else needs.
**Before this:** nothing.

## The problem
A shop's payment server runs out of disk space at night. Nobody notices until customers complain in the
morning. Monitoring software may have seen it, but it sent 400 messages, so the one that mattered was buried.

Sentinel Agent has two jobs:
1. **Warn.** Turn many raw signals into one clear email per problem, and one when it is over.
2. **Explain.** Let people ask "what happened to the payment server?" and answer from stored history.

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
Python version and the dependencies, and writes down the exact versions so everyone gets the same ones.

## Build it: install the tools
You need a computer with about 8 GB of free memory and 15 GB of free disk for the whole tutorial (chapters 1-8
need far less), and an internet connection.

**Windows:** first install WSL2, which gives you a Linux terminal, by running `wsl --install` in PowerShell as
administrator and restarting. Do everything below in the Ubuntu window. **macOS and Linux:** use the normal
terminal.

1. **Docker** runs the containers. Install Docker Desktop from <https://docs.docker.com/get-docker/> (on Linux,
   Docker Engine with the Compose plugin). Start it.
2. **Git** records every change you make, so you can always go back. Get it from <https://git-scm.com/downloads>.
3. **uv** manages Python:

   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   Close the terminal and open it again afterwards.
4. **A text editor.** Any will do; <https://code.visualstudio.com> is free and common.

Git wants to know who is making changes. Use your own details:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Check it works
```bash
docker run --rm hello-world
docker compose version
git --version
uv --version
```

The first command should print "Hello from Docker!". The others print a version number.

- `docker: command not found`: Docker is not installed, or the terminal was open before you installed it.
- `Cannot connect to the Docker daemon`: Docker Desktop is not running. Start it and wait a moment.

## How the real project was built
Nobody built it in one go. It went in phases, and **each phase ended with something that worked**:

| Phase | What was added | Your chapters |
|---|---|---|
| 0-1. Foundations | Repository, settings, database, queue | 2-4 |
| 2. Zabbix to email | Receiver, worker, incidents, email, test Zabbix | 5-9 |
| 3. Checks and memory | ClickHouse checks, embeddings, Qdrant | 10-11 |
| 4. Chatbot | Language model, chatbot, web page | 12-14 |

In every phase the loop was the same: write down what is wanted, write a test, write the code, run all checks,
try it on real containers, review it, save it. You will follow that loop too.

## Lessons from the real build
- **Look at the machine first.** The proposal's only to-do was to check the host's hardware. It turned out to
  have no graphics card and 15 GB of memory, and that decided which AI models could be used at all
  ([testbed host](../operations/testbed-host.md)).
- **Write decisions down with the rejected options.** Teams messages were planned first and later replaced by
  email. The [old decision](../decisions/d11-teams-phased-delivery.md) is kept, so nobody repeats the debate.

## Where this is in the real project
| Topic | Look at |
|---|---|
| All parts and how they connect | [architecture/overview.md](../architecture/overview.md) |
| Every container, port and address | [architecture/topology.md](../architecture/topology.md) |
| Goals and things that must never happen | [architecture/design.md](../architecture/design.md) |

Next: [chapter 2, the project skeleton](02-project-skeleton.md).
