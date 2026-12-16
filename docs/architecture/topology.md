---
components: [compose.yaml, compose.dev.yaml, clickhouse/setup_test_clickhouse.sh, zabbix/setup_test_zabbix.py, src/sentinel/settings.py, src/sentinel/worker/registry.py]
status: as built, v0.4.0 (code commit 0965c69), checked on the testbed 2026-12-16
---
# Topology as built

The [overview](overview.md) shows the parts as ideas. This page shows what actually runs on the testbed
10.168.50.40: every container, what talks to what, over which port, and the URLs to reach each one.
Everything below was read from `compose.yaml`, `compose.dev.yaml`, `clickhouse/setup_test_clickhouse.sh` and
the code, then checked on the host on 2026-12-16 (`docker ps`, `ss -ltn`, a `curl` to each health URL).

All containers belong to compose project `sentinel` and share the Docker network `sentinel_default`, so
inside it they reach each other by service name (`http://qdrant:6333`). "Host port" is what the host
publishes; `127.0.0.1` means only the host itself (or an SSH tunnel) can reach it.

## Diagram
Read it top down as three layers: the machine (outer box), the container on it (middle box, with its
container name, host port to container port, and state on 2026-12-16), and the application running inside
(inner node, with the port it listens on). Things that run outside any container (the browser, sshd, model
and rule folders, volumes) sit in a "No container" box. Arrows go between applications and point from the
side that opens the connection; dotted arrows are optional or storage only. The `Rn` labels match the
relationship table below. The diagram is Mermaid: it draws in GitHub and IDE previews, and reads as text
elsewhere.

```mermaid
flowchart TB
  subgraph M_USER["Machine: user's computer"]
    subgraph C_USER["No container"]
      BROWSER["Browser"]
    end
  end

  subgraph M_HOST["Machine: testbed host 10.168.50.40"]
    subgraph C_HOSTOS["No container: host OS"]
      SSHD["sshd<br/>listens 0.0.0.0:22"]
    end

    subgraph C_RECEIVER["Container sentinel-receiver-1<br/>0.0.0.0:8080 to :8080, running"]
      RECEIVER["Receiver, FastAPI<br/>sentinel receiver, :8080"]
    end
    subgraph C_WALERTS["Container sentinel-worker-alerts-1<br/>no port, running"]
      WALERTS["Worker, lane alerts<br/>events, incidents, emails"]
    end
    subgraph C_MARIADB["Container sentinel-mariadb-1<br/>127.0.0.1:3306 to :3306, running"]
      MARIADB[("MariaDB 12.3, database sentinel<br/>jobs, incidents, notifications")]
    end
    subgraph C_SCHED["Container sentinel-scheduler-1<br/>no port, stopped"]
      SCHED["Scheduler<br/>sentinel scheduler"]
    end
    subgraph C_WCHECKS["Container sentinel-worker-checks-1<br/>no port, stopped"]
      WCHECKS["Worker, lane checks<br/>ClickHouse rules"]
    end
    subgraph C_WSLOW["Container sentinel-worker-slow-1<br/>no port, running"]
      WSLOW["Worker, lane slow<br/>incident indexing"]
    end
    subgraph C_EMB["Container sentinel-embeddings-1<br/>127.0.0.1:8090 to :8080, running"]
      EMB["llama.cpp server :8080<br/>Qwen3-Embedding-4B Q4_K_M"]
    end
    subgraph C_QDRANT["Container sentinel-qdrant-1<br/>127.0.0.1:6333 to :6333, running"]
      QDRANT[("Qdrant :6333<br/>incident_context, chat_memory")]
    end
    subgraph C_LLM["Container sentinel-llm-1<br/>127.0.0.1:8091 to :8080, running"]
      LLM["llama.cpp server :8080<br/>Qwen3-4B Q4_K_M"]
    end
    subgraph C_WEB["Container sentinel-web-1<br/>127.0.0.1:8092 to :8092, running"]
      WEB["Chat page and LangGraph chatbot<br/>sentinel web, :8092"]
    end
    subgraph C_APP["Container app, one-off<br/>no port, runs only when called"]
      APP["Sentinel CLI<br/>migrate, index-missing"]
    end
    subgraph C_ZSERVER["Container sentinel-zabbix-server-1<br/>no host port, stopped"]
      ZSERVER["Zabbix server 7.0.32<br/>:10051"]
    end
    subgraph C_ZWEB["Container sentinel-zabbix-web-1<br/>127.0.0.1:8081 to :8080, stopped"]
      ZWEB["Zabbix UI and JSON-RPC API<br/>nginx and PHP, :8080"]
    end
    subgraph C_ZDB["Container sentinel-zabbix-db-1<br/>no host port, stopped"]
      ZDB[("MariaDB 12.3, database zabbix<br/>:3306")]
    end
    subgraph C_ZAGENT["Container sentinel-zabbix-agent-1<br/>no host port, stopped"]
      ZAGENT["Zabbix agent 2, 7.0<br/>:10050"]
    end
    subgraph C_CH["Container sentinel-clickhouse-test, alias clickhouse<br/>127.0.0.1:8123 to :8123, stopped"]
      CH[("ClickHouse 26.11<br/>HTTP :8123, read-only user")]
    end
    subgraph C_MAILPIT["Container sentinel-mailpit-1<br/>127.0.0.1:8025 to :8025, stopped"]
      MAILPIT["Mailpit test mailbox<br/>web and API :8025, SMTP :1025"]
    end

    subgraph C_STORAGE["No container: host storage"]
      MODELS[("Model files, read-only<br/>/unified/user/cj/ai_agent/sentinel_models")]
      RULES[("Rule files, read-only<br/>config/rules/*.yaml")]
      CKPT[("volume sentinel-chat<br/>/data/checkpoints.sqlite")]
      VMDB[("volume sentinel-mariadb")]
      VQD[("volume sentinel-qdrant")]
      VZDB[("volume sentinel-zabbix-db")]
      VCH[("volume sentinel-clickhouse-data")]
    end
  end

  ZSERVER -->|"R1 polls items :10050"| ZAGENT
  ZSERVER -->|"R2 stores config and history :3306"| ZDB
  ZWEB -->|"R3 reads and writes :3306"| ZDB
  ZWEB -->|"R4 server status :10051"| ZSERVER
  ZSERVER -->|"R5 POST /webhooks/zabbix :8080"| RECEIVER
  ZSERVER -->|"R6 GET /healthz, /healthz/queue :8080"| RECEIVER
  RECEIVER -->|"R7 inserts job, lane alerts :3306"| MARIADB
  SCHED -->|"R8 reads rules"| RULES
  WCHECKS -->|"R8 reads rules"| RULES
  SCHED -->|"R9 inserts check job, lane checks :3306"| MARIADB
  WALERTS -->|"R10 claims jobs, writes incidents :3306"| MARIADB
  WALERTS -->|"R11 sends email, SMTP :1025"| MAILPIT
  WCHECKS -->|"R12 claims jobs, writes incidents :3306"| MARIADB
  WCHECKS -->|"R13 read-only rule query, HTTP :8123"| CH
  WSLOW -->|"R14 claims index jobs :3306"| MARIADB
  WSLOW -->|"R15 trigger.get, history.get :8080"| ZWEB
  WSLOW -->|"R16 POST /v1/embeddings :8080"| EMB
  WSLOW -->|"R17 upserts incident :6333"| QDRANT
  BROWSER -->|"R18 SSH tunnel :22"| SSHD
  SSHD -->|"R19 forwards to 127.0.0.1:8092"| WEB
  WEB -->|"R20 POST /v1/embeddings :8080"| EMB
  WEB -->|"R21 searches incidents, reads and writes notes :6333"| QDRANT
  WEB -->|"R22 POST /v1/chat/completions :8080"| LLM
  WEB -->|"R23 saves conversation state, file"| CKPT
  EMB -->|"R24 loads model, file"| MODELS
  LLM -->|"R24 loads model, file"| MODELS
  APP -->|"R25 migrations, enqueues index jobs :3306"| MARIADB
  SSHD -.->|"R26 optional tunnels: Mailpit :8025, Zabbix UI :8081, Qdrant dashboard :6333"| MAILPIT
  MARIADB -.->|"R27 data, file"| VMDB
  QDRANT -.->|"R27 data, file"| VQD
  ZDB -.->|"R27 data, file"| VZDB
  CH -.->|"R27 data, file"| VCH
```

## Entities
| Entity | Kind | Image or command | Host port to container port | State on 2026-12-16 | What it does |
|---|---|---|---|---|---|
| Browser | user's machine | any browser | none | n/a | Opens the chat page and Mailpit through an SSH tunnel |
| sshd | host service | OpenSSH | `0.0.0.0:22` | running | Key login and tunnels to the `127.0.0.1` ports |
| receiver | container, profile `core` | `sentinel receiver` | `0.0.0.0:8080` to `8080` (all interfaces, reachable from the LAN) | running | Accepts webhooks and events, adds a job to the queue, returns |
| worker-alerts | container, profile `core` | `sentinel worker --lanes alerts` | none | running | Zabbix and generic events, incidents, emails and digests; exactly one (the storm guard has no lock) |
| mariadb | container, profiles `core`, `tools`, `checks`, `chat` | `mariadb:12.3` | `127.0.0.1:3306` to `3306` (from `compose.dev.yaml`) | running | Sentinel's own database: tables `jobs`, `incidents`, `notifications`; volume `sentinel-mariadb` |
| scheduler | container, profile `checks` | `sentinel scheduler` | none | stopped (needs a ClickHouse) | Queues one `clickhouse_check` job per rule per slot (key `check:<id>:<slot>`) |
| worker-checks | container, profile `checks` | `sentinel worker --lanes checks` | none | stopped (needs a ClickHouse) | Runs each rule's query, opens or resolves its incident |
| worker-slow | container, profile `checks` | `sentinel worker --lanes slow` | none | running | `index_incident` jobs: Zabbix values, embedding, Qdrant upsert |
| embeddings | container, profiles `checks`, `chat` | `ghcr.io/ggml-org/llama.cpp:server`, Qwen3-Embedding-4B Q4_K_M, 3 vCPU | `127.0.0.1:8090` to `8080` | running | Turns text into vectors (`/v1/embeddings`) |
| qdrant | container, profiles `checks`, `chat` | `qdrant/qdrant:latest` | `127.0.0.1:6333` to `6333` (gRPC `6334` not published, not used) | running | Collections `incident_context` (one point per incident) and `chat_memory` (notes per user); volume `sentinel-qdrant` |
| llm | container, profile `chat` | `ghcr.io/ggml-org/llama.cpp:server`, Qwen3-4B Q4_K_M, 4 vCPU, thinking off | `127.0.0.1:8091` to `8080` | running | Chat model (`/v1/chat/completions`), one request at a time |
| web | container, profile `chat` | `sentinel web --host 0.0.0.0` | `127.0.0.1:8092` to `8092` | running | Chat page, `/api/chat` behind `SENTINEL_WEB_TOKEN`, the LangGraph chatbot; volume `sentinel-chat` |
| app | container, profile `tools` | `sentinel ...` one-off (`migrate`, `index-missing`) | none | runs only when called | Schema migrations and re-queuing missed index jobs |
| zabbix-server | container, profile `zabbix-test` | `zabbix/zabbix-server-mysql:7.0-alpine-latest` | none (`10051` inside) | stopped | Test Zabbix; fires the webhook media type |
| zabbix-web | container, profile `zabbix-test` | `zabbix/zabbix-web-nginx-mysql:7.0-alpine-latest` | `127.0.0.1:8081` to `8080` | stopped | Test Zabbix UI and JSON-RPC API |
| zabbix-db | container, profile `zabbix-test` | `mariadb:12.3` | none (`3306` inside) | stopped | Test Zabbix's own database, apart from Sentinel's (D15); volume `sentinel-zabbix-db` |
| zabbix-agent | container, profile `zabbix-test` | `zabbix/zabbix-agent2:7.0-alpine-latest` | none (`10050` inside) | stopped | Monitored test host `sentinel-testbed`; `touch /tmp/sentinel_trigger` fires a problem |
| sentinel-clickhouse-test | container from `docker run` in `clickhouse/setup_test_clickhouse.sh`, alias `clickhouse` | ClickHouse 26.11 | `127.0.0.1:8123` to `8123` | stopped | Test ClickHouse with a read-only user; volume `sentinel-clickhouse-data` |
| mailpit | container, profile `mail-test` | `axllent/mailpit:v1.35.1` | `127.0.0.1:8025` to `8025` (SMTP `1025` inside only) | stopped | Catches every email so nothing leaves the testbed |
| Model files | host folder, mounted read-only | `/unified/user/cj/ai_agent/sentinel_models` | none | n/a | GGUF files for `embeddings` and `llm` |
| Rule files | repo folder, mounted read-only into `scheduler` and `worker-checks` | `config/rules/*.yaml` | none | n/a | ClickHouse rules (`api_tps_low`, `api_tps_drop`) |
| Volumes | Docker named volumes | `sentinel-mariadb`, `sentinel-qdrant`, `sentinel-chat`, `sentinel-zabbix-db`, `sentinel-clickhouse-data` | none | exist | Keep each database's data across restarts |

## Relationships
| # | From | To | Port and protocol | What happens |
|---|---|---|---|---|
| R1 | zabbix-server | zabbix-agent | `10050`, Zabbix agent protocol | The server polls the test host's items (passive checks) |
| R2 | zabbix-server | zabbix-db | `3306`, MySQL | Stores Zabbix configuration, history and events |
| R3 | zabbix-web | zabbix-db | `3306`, MySQL | The UI and API read and write the same database |
| R4 | zabbix-web | zabbix-server | `10051`, Zabbix protocol | The UI asks the server for its status |
| R5 | zabbix-server | receiver | `8080`, HTTP `POST /webhooks/zabbix` | Webhook media type sends problems and recoveries, with a bearer token |
| R6 | zabbix-server | receiver | `8080`, HTTP `GET /healthz`, `/healthz/queue` | Zabbix watches Sentinel itself and raises a problem if it stays unhealthy 3 minutes |
| R7 | receiver | mariadb | `3306`, MySQL | Adds one `zabbix_event` or `generic_event` job on lane `alerts`; a repeated event is dropped by its key. Other sources may `POST /events` on the same port (none connected yet) |
| R8 | scheduler, worker-checks | Rule files | file, read-only mount | The scheduler reads which rules to queue; the worker reads the rule's query and limits. Mounted, so editing a rule needs no rebuild |
| R9 | scheduler | mariadb | `3306`, MySQL | Adds one `clickhouse_check` job per rule per slot on lane `checks` |
| R10 | worker-alerts | mariadb | `3306`, MySQL | Claims `alerts` jobs with `SKIP LOCKED`, opens or resolves incidents, queues `notify_email`, `notify_digest` and (lane `slow`) `index_incident` |
| R11 | worker-alerts | mailpit | `1025`, SMTP, STARTTLS off | Sends problem, resolved and digest emails. Production relay not connected yet (morning report question 1) |
| R12 | worker-checks | mariadb | `3306`, MySQL | Claims `checks` jobs, opens or resolves incidents, queues emails (lane `alerts`) and indexing (lane `slow`) |
| R13 | worker-checks | sentinel-clickhouse-test | `8123`, HTTP (`clickhouse-connect`) | Runs the rule's query as a read-only user; limits come from the server profile |
| R14 | worker-slow | mariadb | `3306`, MySQL | Claims `index_incident` jobs, reads the incident, marks it indexed |
| R15 | worker-slow | zabbix-web | `8080`, HTTP `POST /api_jsonrpc.php` | `trigger.get` and `history.get` with the read-only API token (`sentinel-api-ro`), values from 30 minutes before to 5 after |
| R16 | worker-slow | embeddings | `8080`, HTTP `POST /v1/embeddings` | Turns the incident text into a vector |
| R17 | worker-slow | qdrant | `6333`, HTTP | Upserts the incident into `incident_context` (point id = incident id) |
| R18 | Browser | sshd | `22`, SSH | `ssh -L 8092:127.0.0.1:8092 unified@10.168.50.40` |
| R19 | sshd | web | `8092`, HTTP `GET /`, `/static/*`, `POST /api/chat` | The tunnel delivers the browser's requests to the chat page |
| R20 | web | embeddings | `8080`, HTTP `POST /v1/embeddings` | Embeds the question (and a note to remember) once per turn |
| R21 | web | qdrant | `6333`, HTTP | Searches `incident_context`; reads and writes the user's notes in `chat_memory` |
| R22 | web | llm | `8080`, HTTP `POST /v1/chat/completions` | Sends the prompt with the found incidents and notes, gets the answer |
| R23 | web | sentinel-chat volume | file (SQLite) | LangGraph `SqliteSaver` keeps each conversation (`user:conversation` thread) |
| R24 | embeddings, llm | Model files | file, read-only mount | Load the GGUF model at start |
| R25 | app | mariadb | `3306`, MySQL | `migrate` applies Alembic migrations; `index-missing` queues index jobs for unindexed incidents |
| R26 | sshd | mailpit (and other `127.0.0.1` ports) | `8025`, HTTP | Optional tunnels the same way as R18: `-L 8025:127.0.0.1:8025` for test emails, `8081` for the test Zabbix UI, `6333` for the Qdrant dashboard |
| R27 | mariadb, qdrant, zabbix-db, sentinel-clickhouse-test | their volumes | file | Data kept across restarts (`web` uses `sentinel-chat`, R23) |

Not drawn: integration tests run from the host's uv environment reach `127.0.0.1:3306` and `127.0.0.1:6333`
directly. No production system (Zabbix, ClickHouse, SMTP relay) is connected yet; see
[blocked.md](../development/run-logs/blocked.md).

## Hosting URLs
Inside the Docker network the services use the second URL in each row; those are the settings defaults
(`src/sentinel/settings.py`) or the values in `.env`.

| Service | From the host (or through a tunnel) | Inside `sentinel_default` | Checked 2026-12-16 |
|---|---|---|---|
| Receiver | `http://10.168.50.40:8080` from the LAN, `http://127.0.0.1:8080` on the host. Paths: `/webhooks/zabbix`, `/events`, `/healthz`, `/healthz/queue` | `http://receiver:8080` | `/healthz` 200 from the host and from another LAN machine |
| Chat page | `http://127.0.0.1:8092` on the host; from another machine `http://localhost:8092` after `ssh -L 8092:127.0.0.1:8092 unified@10.168.50.40`. Paths: `/`, `/api/chat`, `/healthz` | `http://web:8092` | `/healthz` 200 on the host; not reachable from the LAN, as intended |
| Embeddings | `http://127.0.0.1:8090` (`/health`, `/v1/embeddings`) | `http://embeddings:8080` | `/health` 200 |
| LLM | `http://127.0.0.1:8091` (`/health`, `/v1/chat/completions`) | `http://llm:8080` | `/health` 200 |
| Qdrant | `http://127.0.0.1:6333` (`/healthz`), dashboard `http://127.0.0.1:6333/dashboard` | `http://qdrant:6333` | `/healthz` and `/dashboard/` 200 |
| MariaDB | `127.0.0.1:3306` (MySQL protocol, not HTTP) | `mariadb:3306`, database `sentinel` | listening |
| Test Zabbix UI and API | `http://127.0.0.1:8081`, API `http://127.0.0.1:8081/api_jsonrpc.php` | `http://zabbix-web:8080/api_jsonrpc.php` | stopped |
| Test ClickHouse | `http://127.0.0.1:8123` | `http://clickhouse:8123` | stopped |
| Mailpit | `http://127.0.0.1:8025`, API `http://127.0.0.1:8025/api/v1/messages` | web `http://mailpit:8025`, SMTP `mailpit:1025` | stopped |
| SSH | `ssh unified@10.168.50.40` (port 22, key login) | n/a | listening on all interfaces |

The receiver is the only Sentinel port published on all interfaces, because Zabbix on another machine will
need to reach it. Every other port is bound to `127.0.0.1`.

To start the stopped test services see [CLAUDE.md](../../CLAUDE.md) section 5; stop them again when done,
because the host is shared.
