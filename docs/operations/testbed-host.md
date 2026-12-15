---
components: []
---
# Testbed host 10.168.50.40

The host for development, testing and the running services ([D14](../decisions/d14-testbed-development.md)).
Observed with read-only commands over SSH on 2026-12-15. Access details live outside the KB; never write them
here.

## Hardware and OS
| Item | Observed |
|---|---|
| OS | AlmaLinux 9.8, kernel 5.14 (VMware virtual machine) |
| CPU | 8 vCPU, Intel Xeon Gold 6148 @ 2.40 GHz |
| RAM | 15 GiB, 14 GiB free; swap 0.8 GiB |
| GPU | None (VMware SVGA only) |
| Disk | `/` 49 GB, 42 GB free |

## Software
| Item | Observed |
|---|---|
| Docker | 29.9.2, running; user `unified` is in the `docker` group |
| Docker Compose | v5.6.0 |
| uv | 0.13.15 in `~/.local/bin` (standalone installer) |
| Python | System 3.9.25, never used by the project. uv-managed CPython 3.14.11 in `~/.local/share/uv/python/` |
| Project venv | `/unified/user/cj/ai_agent/sentinel_agent_codebase/.venv`, Python 3.14.11, created with `uv venv --python 3.14` |
| git | Installed |
| MariaDB, Zabbix, ClickHouse services | None running; only SSH (22) is listening |
| Existing images | `clickhouse-testenv:almalinux9-systemd` (AlmaLinux 9 + systemd + SSH, no ClickHouse inside; used by [D16](../decisions/d16-clickhouse-testenv.md)), no containers |
| Account | `unified` has sudo (group `wheel`) |
| Code folder | `/unified/user/cj/ai_agent/sentinel_agent_codebase/`, holding only `.venv` so far |

## Outbound HTTPS
Reachable: astral.sh, ghcr.io, pypi.org, download.docker.com, huggingface.co, login.microsoftonline.com.
The Teams Workflows webhook host itself is not checked until a webhook URL exists.

## Image tags available (Docker Hub, same day)
- `mariadb:12.3` (12.3.4), matching [D7](../decisions/d7-mariadb.md).
- `zabbix/zabbix-server-mysql`: 6.0, 7.0 (7.0.32), 7.4, 8.0 (8.0.0).

## What it means
- CPU only: the LLM runtime is llama.cpp ([D6](../decisions/d6-llm-runtime.md)).
- 15 GiB RAM is shared by MariaDB, Qdrant, the test Zabbix stack, the embedding model and, in phase 4, the
  chat model. Model sizes must fit that budget (open question 1).
- *Unverified:* `SKIP LOCKED` on MariaDB 12.3, checked when the container first runs (phase 1).
