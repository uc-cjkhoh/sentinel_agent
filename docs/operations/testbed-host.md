---
components: []
---
# Testbed host 10.168.50.40

The host for development, testing and the running services ([D14](../decisions/d14-testbed-development.md)).
Checked with read-only commands over SSH on 2026-12-15, then uv, Python 3.14 and the venv were installed.
Login details are kept outside the KB; never write them here.

## Hardware and OS
| Item | Found |
|---|---|
| OS | AlmaLinux 9.8, kernel 5.14 (VMware virtual machine) |
| CPU | 8 vCPU, Intel Xeon Gold 6148 @ 2.40 GHz |
| RAM | 15 GiB, 14 GiB free; swap 0.8 GiB |
| GPU | None (VMware SVGA only) |
| Disk | `/` 49 GB; 28 GB free on 2026-12-17 before the model tests, 11 GB free after the three new model files, 17 GB on 2026-12-18 after Gemma was deleted (42 GB free at first) |

## Software
| Item | Found |
|---|---|
| Docker | 29.9.2, running; user `unified` is in the `docker` group |
| Docker Compose | v5.6.0 |
| uv | 0.13.15 in `~/.local/bin` (standalone installer) |
| Python | System 3.9.25, never used by the project. CPython 3.14.11 managed by uv, in `~/.local/share/uv/python/` |
| Project venv | `/unified/user/cj/ai_agent/sentinel_agent_codebase/.venv`, Python 3.14.11, created with `uv venv --python 3.14` |
| git | Installed |
| MariaDB | Compose service `sentinel-mariadb-1` (`mariadb:12.3`, 12.3.4), on `0.0.0.0:3306` (LAN, since 2026-12-16), volume `sentinel_sentinel-mariadb`; REPEATABLE-READ by default, the app sets READ COMMITTED; schema at migration 0002 |
| Sentinel services | Image `sentinel-app:latest`, `restart: unless-stopped`. Profile `core`: `sentinel-receiver-1` on `0.0.0.0:8080`, `sentinel-worker-alerts-1`. Profile `checks`: `sentinel-worker-slow-1`, `sentinel-embeddings-1` (llama.cpp, `0.0.0.0:8090`, `cpus: 3`), `sentinel-qdrant-1` (`0.0.0.0:6333`, volume `sentinel_sentinel-qdrant`); `scheduler` and `worker-checks` not created (removed 2026-12-16) until a production ClickHouse is configured. Profile `chat`: `sentinel-llm-1` (llama.cpp, `0.0.0.0:8091`, `cpus: 4`), `sentinel-web-1` (`0.0.0.0:8092`, volume `sentinel_sentinel-chat`). Models from `/unified/user/cj/ai_agent/sentinel_models/` read-only. Every published port is on all interfaces since 2026-12-16 (user's request) |
| Test stacks | Profile `zabbix-test`: Zabbix 7.0.32 server, web (`0.0.0.0:8081`), agent2, own MariaDB 12.3 (volume `sentinel_sentinel-zabbix-db`). Profile `mail-test`: Mailpit v1.35.1 (`0.0.0.0:8025`, SMTP 1025 inside compose only). Containers removed 2026-12-16 (volumes kept); created again on start |
| Memory in use (2026-12-15, `docker stats`) | Sentinel MariaDB 230 MiB, receiver 62 MiB, worker 64 MiB; test Zabbix together about 300 MiB (DB 173, server 58, web 55, agent 15); Mailpit 15 MiB. Host: 1.8 GiB used, 13.6 GiB available |
| Model files | `/unified/user/cj/ai_agent/sentinel_models/` (outside the repo): Qwen3-Embedding-4B-Q4_K_M (2.50 GB, in use), Qwen3.5-9B-Q4_K_M (5.68 GB, unsloth, chat model in use since 2026-12-18), Qwen3-8B-Q4_K_M (5.03 GB, chat model 2026-12-16 to 2026-12-18, kept as the compose default). The unused Qwen3-Embedding-0.6B-Q8_0, Qwen3-Embedding-4B-Q8_0, Qwen3-4B-Q4_K_M and Qwen3-1.7B-Q8_0 were deleted on 2026-12-17 at the user's request (about 9.2 GB), and Qwen3-14B-Q4_K_M after it was measured and not adopted ([D19](../decisions/d19-chat-model.md)); re-download them from the official Qwen GGUF repos if needed. gemma-4-12B-it-qat-UD-Q4_K_XL (6.72 GB, D19 comparison) was deleted on 2026-12-18 at the user's request. Not in use: K2-Horizon-7B-Q4_K_M, from the D26 agent tests (5.59 GB, official `IFM/K2-Horizon-7B-GGUF`, sha256 checked; loads in llama.cpp build 13258) |
| Embedding measurements (2026-12-15) | Server RSS with context 4096: 0.6B 1.15 GiB, 4B Q4_K_M 4.65 GiB, 4B Q8_0 4.70 GiB; seconds per ~300-token text on 4 threads: 1.7, 7.1, 11.6. With context 8192 the 4B used about 5.2 GiB. Details: [D18](../decisions/d18-embedding-model-size.md) |
| Memory with everything running (2026-12-15 18:30 UTC+8) | Process RSS: llm 5.91 GiB, embeddings 4.64 GiB; `docker stats`: MariaDB 195 MiB, Qdrant 192 MiB, web 138 MiB, workers about 110 MiB each, receiver 62 MiB. Host: 8.5 GiB used, 6.9 GiB available |
| CPU | Intel Xeon Gold 6148 (AVX-512), 8 vCPU, 1 thread per core. Chat model speed: [D19](../decisions/d19-chat-model.md) |
| ClickHouse | Test only: container `sentinel-clickhouse-test` from `clickhouse-testenv`, ClickHouse 26.11.20.21, `0.0.0.0:8123` once recreated ([D16](../decisions/d16-clickhouse-testenv.md)); container removed 2026-12-16 (data volume kept), the setup script creates it again |
| Existing images | `clickhouse-testenv:almalinux9-systemd` (AlmaLinux 9 + systemd + SSH, no ClickHouse inside; used by [D16](../decisions/d16-clickhouse-testenv.md); systemd boots with `--cgroupns=host -v /sys/fs/cgroup:/sys/fs/cgroup:rw`, no `--privileged`, cgroup v2), `mariadb:12.3`, `mariadb:11.4` (pulled, unused), `sentinel-app` (built from the repo), `zabbix/zabbix-{server-mysql,web-nginx-mysql,agent2}:7.0-alpine-latest`, `axllent/mailpit:v1.35.1`, `qdrant/qdrant:latest`, `ghcr.io/ggml-org/llama.cpp:server` |
| Account | `unified` has sudo (group `wheel`) |
| Clock | Time zone America/New_York (EST, UTC-5), synchronised; git and log times there are EST |
| Code folder | `/unified/user/cj/ai_agent/sentinel_agent_codebase/`, uv package `sentinel`, local git repo on `main`, tags `v0.1.0`-`v0.4.0` |

## Outbound HTTPS
Reachable: astral.sh, ghcr.io, pypi.org, download.docker.com, huggingface.co, login.microsoftonline.com,
Docker Hub, packages.clickhouse.com.

## Outbound SMTP
Not checked yet (*unverified*). Warning emails need the company SMTP relay
([D17](../decisions/d17-email-warnings-web-chat.md)); check the route from 10.168.50.40 once the relay host
and port are known (open question 9).

## Image tags available (Docker Hub, same day)
- `mariadb:12.3` (12.3.4), matching [D7](../decisions/d7-mariadb.md).
- `zabbix/zabbix-server-mysql`: 6.0, 7.0 (7.0.32), 7.4, 8.0 (8.0.0).

## What this means
- No GPU: the LLM runtime is llama.cpp ([D6](../decisions/d6-llm-runtime.md)).
- 15 GiB RAM is shared by MariaDB, Qdrant, the test Zabbix stack, the embedding model and, in phase 4, the
  chat model. The models must fit in what is left (open question 1).
- `SKIP LOCKED` works on MariaDB 12.3.4 (phase 1 test `test_two_connections_claim_different_jobs`).
