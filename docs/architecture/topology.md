---
components: [compose.yaml, compose.dev.yaml, zabbix/setup_test_zabbix.py, src/sentinel/settings.py, src/sentinel/worker/registry.py]
status: as built, v0.4.0 (code commit 0965c69), checked on the testbed 2026-12-16; phase 5 (ClickHouse cluster, scheduler, worker-checks) 2026-12-17
---
# Topology as built

The [overview](overview.md) shows the parts as ideas. This page shows what actually runs on the testbed
10.168.50.40: every container, what talks to what, over which port, and the URLs to reach each one.
Everything below was read from `compose.yaml`, `compose.dev.yaml` and
the code, then checked on the host on 2026-12-16 (phase 5 parts on 2026-12-17) (`docker ps`, `ss -ltn`, a `curl` to each health URL).

All containers belong to compose project `sentinel` and share the Docker network `sentinel_default`, so
inside it they reach each other by service name (`http://qdrant:6333`). "Host port" is what the host
publishes. Since 2026-12-16 every published port is bound to `0.0.0.0` (all interfaces), so any machine on
the LAN reaches it directly, at the user's request; see [Reaching it from a remote machine](#reaching-it-from-a-remote-machine).

## Diagram
The diagram starts with the two machines, client and server. The browser reaches the chat page directly
over plain HTTP; an SSH tunnel (dotted, optional) is the one encrypted way in. Inside the server are the containers and the one host program (sshd), grouped by
role. Every box has three lines: what kind of item it is (the software, such as `FastAPI` or `Qdrant`), its
name (the compose service or program), and its ports. Each container shows its ports as `host:container` (for example `8090:8080`: host port 8090 goes to
port 8080 in the container); every published host port is open to the LAN. A
container with no published port shows the port it listens on inside the Docker network, and one that
listens on none shows `no port`.

Every relationship in the table below is drawn. Folder mounts and Sentinel's volumes (R23, R24, R27)
sit in a dashed grey "Files and volumes" group; each test volume sits next to its test container. The five
containers that use the queue share one line to MariaDB (R9, R10, R12, R14, R25). R26 (the other published
ports, reached straight from the LAN) is drawn once, to the receiver's `:8080`, and stands for all of them. Sentinel's
own containers form the main stream through the middle; the containers that exist only for testing (the
Zabbix test stack and Mailpit) sit together to the right in one "Test only" group with
a yellow border, and each table below lists them in its own "Test only" subsection. Arrows point from the
side that opens the connection, except R5/R6 (zabbix-server calls the receiver), drawn as a plain line so
the test group stays on the right; dotted lines are optional. The `Rn` labels match the relationship table
below. The diagram is Mermaid: it draws in GitHub and IDE previews, and reads as text elsewhere.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "transparent", "lineColor": "#94a3b8", "mainBkg": "#1f2937", "nodeBorder": "#9ca3af", "nodeTextColor": "#f9fafb", "edgeLabelBackground": "#1f2937", "clusterBkg": "transparent", "clusterBorder": "#9ca3af", "titleColor": "#64748b"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 50, "rankSpacing": 110, "padding": 20, "wrappingWidth": 220, "curve": "basis"}}}%%
flowchart LR
  %% Layout (checked with mermaid-cli): the main stream runs through the middle and the test-only
  %% group sits on the right, declared last.
  %% Group titles are kept shorter than their contents and node lines short, so no text runs past a
  %% border. Containers are dark with light text; group backgrounds are transparent; link labels are
  %% short (R number and port) on a dark chip with light text. The relationship table holds the rest.
  subgraph CLIENT["Client machine"]
    BROWSER["Web browser<br/>Browser<br/>no port"]
  end

  subgraph CHC["ClickHouse cluster"]
    CHCLUSTER[("ClickHouse 26.8<br/>ch_cluster, .49.13 and .14<br/>:8443 HTTPS")]
  end

  subgraph SERVER["Server 10.168.50.40"]
    SSHD["OpenSSH, host OS<br/>sshd<br/>:22"]

    subgraph MAIN["Sentinel main stream"]
      subgraph ENTRY["Entry"]
        WEB["FastAPI, LangGraph<br/>web, chat page<br/>8092:8092"]
        RECEIVER["FastAPI<br/>receiver<br/>8080:8080"]
      end

      subgraph AI["AI"]
        LLM["llama.cpp server<br/>llm, Qwen3.5-9B<br/>8091:8080"]
        EMB["llama.cpp server<br/>embeddings, Qwen3-Embedding-4B<br/>8090:8080"]
        QDRANT[("Qdrant<br/>qdrant<br/>6333:6333")]
      end

      MARIADB[("MariaDB 12.3<br/>mariadb, queue, incidents<br/>3306:3306")]

      subgraph JOBS["Queue users"]
        WSLOW["Python worker<br/>worker-slow, lane slow<br/>no port"]
        APP["Python CLI, one-off<br/>app, migrate<br/>no port"]
        SCHED["Python scheduler<br/>scheduler, data_em batches<br/>no port"]
        WALERTS["Python worker<br/>worker-alerts, lane alerts<br/>no port"]
        WCHECKS["Python worker<br/>worker-checks, lane checks<br/>no port"]
      end

      subgraph FILES["Files and volumes"]
        MODELS["Host folder, read-only<br/>sentinel_models<br/>no port"]
        VCHAT[("Docker volume<br/>sentinel-chat<br/>no port")]
        VQDRANT[("Docker volume<br/>sentinel-qdrant<br/>no port")]
        VMARIA[("Docker volume<br/>sentinel-mariadb<br/>no port")]
      end
    end

    subgraph TEST["Test only"]
      subgraph ZBX["Test Zabbix"]
        ZSERVER["Zabbix server 7.0<br/>zabbix-server<br/>:10051"]
        ZWEB["Zabbix web, nginx<br/>zabbix-web<br/>8081:8080"]
        ZAGENT["Zabbix agent 2<br/>zabbix-agent<br/>:10050"]
        ZDB[("MariaDB 12.3<br/>zabbix-db<br/>:3306")]
        VZDB[("Docker volume<br/>sentinel-zabbix-db<br/>no port")]
      end

      subgraph TESTOUT["Test targets"]
        MAILPIT["Mailpit<br/>mailpit<br/>8025:8025, SMTP :1025"]
      end
    end
  end

  %% Chat path, along the top
  BROWSER -->|"R19 :8092"| WEB
  BROWSER -.->|"R18 SSH :22"| SSHD
  WEB -->|"R22"| LLM
  WEB -->|"R20"| EMB
  WEB -->|"R21"| QDRANT

  %% Alert path, below it
  BROWSER -.->|"R26 other ports"| RECEIVER
  RECEIVER -->|"R7"| MARIADB
  JOBS -->|"R9 R10 R12 R14 R25"| MARIADB
  WSLOW -->|"R16"| EMB
  WSLOW -->|"R17"| QDRANT

  %% Mounts and volumes
  WEB -->|"R23"| VCHAT
  LLM -->|"R24"| MODELS
  EMB -->|"R24"| MODELS
  SCHED -->|"R8 :8443"| CHCLUSTER
  WCHECKS -->|"R13 :8443"| CHCLUSTER
  WEB -->|"R28"| MARIADB
  QDRANT -->|"R27"| VQDRANT
  MARIADB -->|"R27"| VMARIA

  %% Between the main stream and the test-only group. R5/R6 is written from the receiver's side as a
  %% plain line: an arrow from zabbix-server would pull the test group to the left of the main stream.
  RECEIVER ---|"R5 R6 from Zabbix"| ZSERVER
  WSLOW -->|"R15"| ZWEB
  WALERTS -->|"R11"| MAILPIT

  %% Inside the test-only group
  ZSERVER -->|"R1"| ZAGENT
  ZSERVER -->|"R2"| ZDB
  ZWEB -->|"R3"| ZDB
  ZWEB -->|"R4"| ZSERVER
  ZDB -->|"R27"| VZDB

  %% One border colour per group: dark fills, light text, transparent group backgrounds; borders and
  %% group titles are mid-tone so they read on a light or a dark page
  classDef client stroke:#9ca3af,stroke-width:2px,fill:#1f2937,color:#f9fafb
  classDef host stroke:#a78bfa,stroke-width:2px,fill:#2e1065,color:#f9fafb
  classDef entry stroke:#3b82f6,stroke-width:2px,fill:#172554,color:#f9fafb
  classDef store stroke:#14b8a6,stroke-width:2px,fill:#042f2e,color:#f9fafb
  classDef queue stroke:#f97316,stroke-width:2px,fill:#431407,color:#f9fafb
  classDef ai stroke:#22c55e,stroke-width:2px,fill:#052e16,color:#f9fafb
  classDef testonly stroke:#facc15,stroke-width:3px,fill:#422006,color:#f9fafb
  classDef files stroke:#9ca3af,stroke-width:2px,stroke-dasharray:4 3,fill:#1f2937,color:#f9fafb
  class BROWSER client
  class SSHD host
  class WEB,RECEIVER entry
  class MARIADB store
  class WSLOW,APP,SCHED,WALERTS,WCHECKS queue
  class LLM,EMB,QDRANT ai
  class ZAGENT,ZSERVER,ZDB,ZWEB,MAILPIT testonly
  class CHCLUSTER store
  class MODELS,VCHAT,VQDRANT,VMARIA,VZDB files
  style CLIENT stroke:#9ca3af,stroke-width:2px,fill:transparent,color:#64748b
  style CHC stroke:#14b8a6,stroke-width:2px,fill:transparent,color:#0d9488
  style SERVER stroke:#6b7280,stroke-width:2px,fill:transparent,color:#64748b
  style MAIN stroke:#60a5fa,stroke-width:2px,stroke-dasharray:6 4,fill:transparent,color:#3b82f6
  style ENTRY stroke:#3b82f6,stroke-width:2px,fill:transparent,color:#3b82f6
  style JOBS stroke:#f97316,stroke-width:2px,fill:transparent,color:#ea580c
  style AI stroke:#22c55e,stroke-width:2px,fill:transparent,color:#16a34a
  style FILES stroke:#9ca3af,stroke-width:2px,stroke-dasharray:4 3,fill:transparent,color:#64748b
  style TEST stroke:#facc15,stroke-width:3px,fill:transparent,color:#ca8a04
  style ZBX stroke:#facc15,stroke-width:3px,fill:transparent,color:#ca8a04
  style TESTOUT stroke:#facc15,stroke-width:3px,fill:transparent,color:#ca8a04
  %% Light label text on the dark label chips (textColor alone does not reach link labels)
  linkStyle default stroke:#94a3b8,color:#f9fafb
```

Group backgrounds are transparent and containers dark with light text, so the diagram reads on a light or a
dark page. Border colours: grey the client and server machines, dashed light blue Sentinel's main stream,
blue entry containers, teal Sentinel's database, orange queue users, green AI containers, purple the host's
sshd, dashed grey files and volumes, yellow test only. Boxes (type, name, ports) and link labels (R number, port) are kept short so no
text runs past a border; the [entity](#entities) and [relationship](#relationships) tables give images, volumes, mounts and
what each link does.

## Encryption
Two connections are encrypted: an optional SSH tunnel (port 22) from the client machine to the server, and
HTTPS to the ClickHouse cluster (R8, R13; the cluster's certificate is not trusted yet, so it is not verified
unless `SENTINEL_CLICKHOUSE_CA_FILE` is set, and the app logs a warning). No TLS is used anywhere else: every published port is plain HTTP or MySQL on the LAN, and inside the server
every connection is plain HTTP, MySQL or SMTP (STARTTLS is off for Mailpit). So on the LAN the chat token
(`X-Sentinel-Token`), the webhook bearer token, the MariaDB password and every answer cross the network
unencrypted unless the client uses the tunnel.
A production SMTP relay would use STARTTLS (setting `SENTINEL_SMTP_STARTTLS`); none is connected yet.

## Entities
### Sentinel and the host
| Entity | Kind | Image or command | Host port to container port | State on 2026-12-16 | What it does |
|---|---|---|---|---|---|
| Browser | user's machine | any browser | none | n/a | Opens the chat page and test pages directly over the LAN, or through an optional SSH tunnel |
| sshd | host service | OpenSSH | `0.0.0.0:22` | running | Key login and optional encrypted tunnels |
| receiver | container, profile `core` | `sentinel receiver` | `0.0.0.0:8080` to `8080` (also IPv6) | running | Accepts webhooks and events, adds a job to the queue, returns |
| worker-alerts | container, profile `core` | `sentinel worker --lanes alerts` | none | running | Zabbix and generic events, incidents, emails and digests; exactly one (the storm guard has no lock) |
| mariadb | container, profiles `core`, `tools`, `checks`, `chat` | `mariadb:12.3` | `0.0.0.0:3306` to `3306` (from `compose.dev.yaml`) | running | Sentinel's own database: tables `jobs`, `incidents`, `notifications`, and (phase 5) `source_batches`, `em_hourly`, `em_hourly_failures`, `anomalies`; volume `sentinel-mariadb` |
| scheduler | container, profile `checks` | `sentinel scheduler` | none | stopped after the phase 5 run on 2026-12-17, until a read-only ClickHouse account exists | Polls `system.parts` for settled `data_em` batch days and queues `em_day` (key `em_day:<date>:<rows>`) |
| worker-checks | container, profile `checks` | `sentinel worker --lanes checks` | none | stopped after the phase 5 run on 2026-12-17 (as scheduler) | `em_day`: aggregates a day, evaluates the threshold rules, stores anomalies, queues `index_em_day` and `em_day_mail` |
| worker-slow | container, profile `checks` | `sentinel worker --lanes slow` | none | running | `index_incident` jobs (Zabbix values, embedding, Qdrant upsert) and `index_em_day` jobs (`data_insights`) |
| embeddings | container, profiles `checks`, `chat` | `ghcr.io/ggml-org/llama.cpp:server`, Qwen3-Embedding-4B Q4_K_M, 3 vCPU | `0.0.0.0:8090` to `8080` | running | Turns text into vectors (`/v1/embeddings`) |
| qdrant | container, profiles `checks`, `chat` | `qdrant/qdrant:latest` | `0.0.0.0:6333` to `6333` (gRPC `6334` not published, not used) | running | Collections `incident_context` (one point per incident), `chat_memory` (notes per user) and `data_insights` (data_em days, anomalies, table cards); volume `sentinel-qdrant` |
| llm | container, profile `chat` | `ghcr.io/ggml-org/llama.cpp:server`, Qwen3.5-9B Q4_K_M (since 2026-12-18; `SENTINEL_LLM_MODEL` in `.env`), 4 vCPU, context 8192 (since 2026-12-18), thinking off | `0.0.0.0:8091` to `8080` | running | Chat model (`/v1/chat/completions`), one request at a time; `/v1/models` names the loaded file |
| web | container, profile `chat` | `sentinel web --host 0.0.0.0` | `0.0.0.0:8092` to `8092` | running | Chat page; `/api/chat`, `/api/chat/stream` (live route) and `/api/info` (model name) behind `SENTINEL_WEB_TOKEN`; the LangGraph chatbot; volume `sentinel-chat` |
| app | container, profile `tools` | `sentinel ...` one-off (`migrate`, `index-missing`) | none | runs only when called | Schema migrations and re-queuing missed index jobs |
| Model files | host folder, mounted read-only | `/unified/user/cj/ai_agent/sentinel_models` | none | n/a | GGUF files for `embeddings` and `llm` |
| ClickHouse cluster | outside the testbed, `ch_cluster`: 10.168.49.13 and .14, one shard, two replicas | ClickHouse 26.8 | `8443` HTTPS (8123 and 9000 closed) | running (not ours), queried 2026-12-17 | Holds `roam353_report_celcom.data_em` and its `thresholds` rules; read only. The account in use can write, so every query sends `readonly=1` |
| Volumes | Docker named volumes | `sentinel-mariadb`, `sentinel-qdrant`, `sentinel-chat` | none | exist | Keep each database's data across restarts |

### Test only
Stand-ins for production systems that are not connected yet. Start them only for a test and stop them
after (the host is shared).

| Entity | Kind | Image or command | Host port to container port | State on 2026-12-16 | What it does |
|---|---|---|---|---|---|
| zabbix-server | container, profile `zabbix-test` | `zabbix/zabbix-server-mysql:7.0-alpine-latest` | none (`10051` inside) | not running, removed 2026-12-16 | Test Zabbix; fires the webhook media type |
| zabbix-web | container, profile `zabbix-test` | `zabbix/zabbix-web-nginx-mysql:7.0-alpine-latest` | `0.0.0.0:8081` to `8080` | not running, removed 2026-12-16 | Test Zabbix UI and JSON-RPC API |
| zabbix-db | container, profile `zabbix-test` | `mariadb:12.3` | none (`3306` inside) | not running, removed 2026-12-16 | Test Zabbix's own database, apart from Sentinel's (D15); volume `sentinel-zabbix-db` |
| zabbix-agent | container, profile `zabbix-test` | `zabbix/zabbix-agent2:7.0-alpine-latest` | none (`10050` inside) | not running, removed 2026-12-16 | Monitored test host `sentinel-testbed`; `touch /tmp/sentinel_trigger` fires a problem |
| mailpit | container, profile `mail-test` | `axllent/mailpit:v1.35.1` | `0.0.0.0:8025` to `8025` (SMTP `1025` inside only) | not running, removed 2026-12-16 | Catches every email so nothing leaves the testbed |
| Test volumes | Docker named volumes | `sentinel-zabbix-db` | none | exists | Keeps the test Zabbix database across restarts |

## Relationships
### Sentinel and the host
R5, R6, R11 and R15 reach a test container today (Zabbix, Mailpit); once production systems are connected
they keep their numbers and reach the real ones. R8 and R13 reach the real ClickHouse cluster.

| # | From | To | Port and protocol | What happens |
|---|---|---|---|---|
| R5 | zabbix-server | receiver | `8080`, HTTP `POST /webhooks/zabbix` | Webhook media type sends problems and recoveries, with a bearer token |
| R6 | zabbix-server | receiver | `8080`, HTTP `GET /healthz`, `/healthz/queue` | Zabbix watches Sentinel itself and raises a problem if it stays unhealthy 3 minutes |
| R7 | receiver | mariadb | `3306`, MySQL | Adds one `zabbix_event` or `generic_event` job on lane `alerts`; a repeated event is dropped by its key. Other sources may `POST /events` on the same port (none connected yet) |
| R8 | scheduler | ClickHouse cluster | `8443`, HTTPS (`clickhouse-connect`), fallback to .14 | Reads `system.parts` (rows, last change per `par_date` of `data_em`) every `SENTINEL_BATCH_POLL_S` |
| R9 | scheduler | mariadb | `3306`, MySQL | Records batch days in `source_batches`; adds one `em_day` job per settled new or changed day on lane `checks` |
| R10 | worker-alerts | mariadb | `3306`, MySQL | Claims `alerts` jobs with `SKIP LOCKED`, opens or resolves incidents, queues `notify_email`, `notify_digest` and (lane `slow`) `index_incident` |
| R11 | worker-alerts | mailpit | `1025`, SMTP, STARTTLS off | Sends problem, resolved, digest and data_em day summary emails. Production relay not connected yet (morning report question 1) |
| R12 | worker-checks | mariadb | `3306`, MySQL | Claims `em_day` jobs, writes the day's hourly rows and anomalies, queues `em_day_mail` (lane `alerts`) and `index_em_day` (lane `slow`) |
| R13 | worker-checks | ClickHouse cluster | `8443`, HTTPS (`clickhouse-connect`) | Reads the `thresholds` rules, the lookup tables and one day of `data_em` per hour (about 2 s for 20M rows); parameters only, `readonly=1`, 120 s and 60M-row limits |
| R14 | worker-slow | mariadb | `3306`, MySQL | Claims `index_incident` and `index_em_day` jobs, reads the incident or the day's anomalies, marks them indexed |
| R15 | worker-slow | zabbix-web | `8080`, HTTP `POST /api_jsonrpc.php` | `trigger.get` and `history.get` with the read-only API token (`sentinel-api-ro`), values from 30 minutes before to 5 after |
| R16 | worker-slow | embeddings | `8080`, HTTP `POST /v1/embeddings` | Turns the incident text, or a day's summary, anomalies and table cards, into vectors |
| R17 | worker-slow | qdrant | `6333`, HTTP | Upserts the incident into `incident_context` (point id = incident id); since 2026-12-18 (D26) only the table cards into `data_insights`, and deletes any day or anomaly point left |
| R18 | Browser | sshd | `22`, SSH | Optional: `ssh -L 8092:127.0.0.1:8092 unified@10.168.50.40` encrypts the same requests |
| R19 | Browser | web | `8092`, HTTP `GET /`, `/static/*`, `GET /api/info`, `POST /api/chat/stream` (the page), `POST /api/chat` | The browser opens `http://10.168.50.40:8092` directly over the LAN (or through R18) |
| R20 | web | embeddings | `8080`, HTTP `POST /v1/embeddings` | Embeds the question (and a note to remember) once per turn |
| R21 | web | qdrant | `6333`, HTTP | Searches `incident_context` and `data_insights` (limited to a date the question names); reads and writes the user's notes in `chat_memory` |
| R22 | web | llm | `8080`, HTTP `POST /v1/chat/completions`, `GET /v1/models` | Sends the prompt with the found incidents and notes, gets the answer; asks the loaded model's name for `/api/info` (at most every 30 s) |
| R23 | web | sentinel-chat volume | file (SQLite) | LangGraph `SqliteSaver` keeps each conversation (`user:conversation` thread) |
| R24 | embeddings, llm | Model files | file, read-only mount | Load the GGUF model at start |
| R25 | app | mariadb | `3306`, MySQL | `migrate` applies Alembic migrations; `index-missing` queues index jobs for unindexed incidents |
| R26 | Browser or other client | every other published port | HTTP or MySQL, per port | Direct from the LAN (Qdrant dashboard, Mailpit, Zabbix UI, MariaDB, ...), or tunnelled like R18; drawn once, to the receiver. See [Reaching it from a remote machine](#reaching-it-from-a-remote-machine) |
| R27 | mariadb, qdrant, zabbix-db | their volumes | file | Data kept across restarts (`web` uses `sentinel-chat`, R23) |
| R28 | web | mariadb | `3306`, MySQL | When a question names a date: reads the batch days' years and that day's anomalies (read only) |
| R29 | web | ClickHouse `ch_cluster` (10.168.49.13, fallback .14) | `8443`, HTTPS, read only | Phase 6 data agent ([D26](../decisions/d26-llm-data-agent.md)): runs the guarded SQL the chat model writes, with `readonly=1` and limits, on the 12 production databases (since 2026-12-18), and the `describe` lookups on `system.tables` / `system.columns`. Only when `SENTINEL_AGENT_ENABLED=true`: **on since 2026-12-18** |

### Test only
Inside the test Zabbix stack.

| # | From | To | Port and protocol | What happens |
|---|---|---|---|---|
| R1 | zabbix-server | zabbix-agent | `10050`, Zabbix agent protocol | The server polls the test host's items (passive checks) |
| R2 | zabbix-server | zabbix-db | `3306`, MySQL | Stores Zabbix configuration, history and events |
| R3 | zabbix-web | zabbix-db | `3306`, MySQL | The UI and API read and write the same database |
| R4 | zabbix-web | zabbix-server | `10051`, Zabbix protocol | The UI asks the server for its status |

Not drawn: integration tests run from the host's uv environment reach `127.0.0.1:3306` and `127.0.0.1:6333`
directly. No production Zabbix or SMTP relay is connected yet (the ClickHouse cluster is); see
[blocked.md](../development/run-logs/blocked.md).

## Client route: one chat question
The path a question takes from the user's browser to the answer and back, in the order it happens. The
`Rn` labels are the rows above; how the prompt is built is in [ai-chatbot.md](../concepts/ai-chatbot.md).
Time runs top to bottom; solid arrows are requests, dashed arrows are replies.

```mermaid
sequenceDiagram
  box Client machine
    participant B as Browser
  end
  box Testbed 10.168.50.40
    participant W as web :8092
    participant E as embeddings :8090
    participant Q as qdrant :6333
    participant L as llm :8091
    participant V as sentinel-chat volume
  end

  Note over B,W: optional R18: the same requests through an SSH tunnel, encrypted
  B->>W: R19 GET http://10.168.50.40:8092/ and /static/*, plain HTTP over the LAN
  W-->>B: chat page, asks once for token and user name
  B->>W: R19 GET /api/info with X-Sentinel-Token
  W->>L: R22 GET /v1/models (at most every 30 s)
  W-->>B: model name, shown at the top of the chat
  B->>W: R19 POST /api/chat/stream with X-Sentinel-Token
  Note over W: 401 wrong token<br/>429 another answer in progress<br/>429 over 10 questions per user in 10 min
  alt message is "remember ..."
    Note over W: credential-looking note refused here
    W->>E: R20 POST /v1/embeddings (note)
    E-->>W: vector
    W->>Q: R21 save note in chat_memory
    W-->>B: "noted", the model is not called
  else question
    W->>E: R20 POST /v1/embeddings (question, once)
    E-->>W: vector
    W->>Q: R21 search incident_context (up to 5, score at least 0.5)<br/>and chat_memory (3 closest notes)
    Q-->>W: incidents and notes (the last topic's incidents instead,<br/>when nothing matched and the message refers back)
    W->>L: R22 POST /v1/chat/completions<br/>system prompt, recent turns, notes and incidents as data, question
    L-->>W: answer (about 20-30 s)
    W->>V: R23 SqliteSaver writes the turn, thread user:conversation_id
  end
  Note over W,B: every step above is streamed to the page as it finishes (one JSON line each),<br/>then the answer, incident_ids, anomaly_ids and the whole route; all shown with textContent
```

The diagram is Mermaid like the one above; the numbered steps below say the same in words.

1. **Connect (R19, optional R18).** The browser opens `http://10.168.50.40:8092` directly over the LAN, in
   plain HTTP. To encrypt the leg, run `ssh -L 8092:127.0.0.1:8092 unified@10.168.50.40` and open
   `http://localhost:8092` instead.
2. **Page (R19).** `web` serves `chat.html` and `/static/*`. The page
   asks once for the shared token and a user name ([D22](../decisions/d22-chat-access.md)).
   It then asks `GET /api/info` for the chat model's name, which `web` reads from `llm`'s `GET /v1/models`
   (R22, cached 30 s; `null` when `llm` is down) and the page shows at the top of the chat.
3. **Question (R19).** The page sends `POST /api/chat/stream` with `{conversation_id, user, question}` and
   the `X-Sentinel-Token` header. `web` answers 401 for a wrong token, 429 if another answer is in progress,
   and 429 after 10 questions per user in 10 minutes, all as plain JSON before any streaming starts.
   `POST /api/chat` takes the same body and checks and answers with one JSON reply at the end; the page no
   longer uses it.
4. **Note instead of question.** A "remember ..." message is checked for credentials (refused if it looks
   like one), embedded (R20) and saved to the user's `chat_memory` (R21). The model is not called; the route
   ends here.
5. **Embed (R20).** The question is embedded once: `POST /v1/embeddings` to `embeddings`.
6. **Retrieve (R21).** The vector searches `incident_context` (up to 5 incidents scoring at least 0.5) and
   the user's `chat_memory` (3 closest notes). When nothing scores 0.5 and the message refers back ("it",
   "that", "they", "one" ...), the incidents of the conversation's last topic are sent instead (5 at most), so
   follow-ups keep their subject.
7. **Answer (R22).** System prompt, recent turns, notes and incidents (marked as data), then the question go
   to `llm` (`POST /v1/chat/completions`); about 20-30 s on the testbed.
8. **Save (R23).** `SqliteSaver` writes the turn under thread `<user>:<conversation_id>`.
9. **Back (R19, R18).** The reply is NDJSON (`application/x-ndjson`, one JSON event per line) and returns
   the same way it came, while the question is answered: a `step` event as each step above finishes (what it
   took in, gave out and how long it took), a `running` event just before the chat model is called, then
   one `answer` event (`answer`, `incident_ids`, `anomaly_ids`, the whole `route`) or one `error` event. The
   page shows the steps live in its "Process route" sidebar, with its own "Sent" and "Shown" steps added,
   and the answer in the chat, all with `textContent`, never as HTML. The answer is made in its own thread:
   if the browser goes away, it still finishes and the answer slot is freed only then.

The route on the chat page labels each step with the R number above, so the page and this document can be
read side by side. Renumbering an R here means changing it in the code as well (`chatbot/graph.py`,
`web/app.py`, `web/static/chat.js`). Inputs and outputs give sizes and counts, never text; since
[D25](../decisions/d25-chat-route-full-texts.md) the live step events also carry each step's full texts, the
whole prompt under "Prompt built", which the route itself still does not hold. Checked live
2026-12-16 (and streamed live 2026-12-17):

| Step | R | Input | Output |
|---|---|---|---|
| Sent (browser) | R19 | question typed (characters) | `POST /api/chat/stream`: token, conversation id, user, question |
| Received | R19 | that request | question (characters), checked plain text |
| Admitted | - | the user's recent question count, the one answer slot | slot taken |
| Routed | - | message (characters) | branch retrieve, or remember for a note |
| Question embedded | R20 | question with the search instruction | vector, 2560 dimensions |
| Incidents searched | R21 | vector, the 5 closest | incidents scoring at least 0.5, with ids and scores (those left out in the detail) |
| Notes recalled | R21 | vector, this user's notes | number of notes |
| Carried over | - | incidents found now, incidents of the last topic (conversation state) | incidents to send, with the reason in the detail |
| Prompt built | - | instructions, earlier messages, incidents, notes, the question | messages, characters |
| Model answered | R22 | messages, characters, the 384-token limit | answer: tokens, characters, finished or cut off |
| Conversation saved | R23 | this question and answer | checkpoint read and written, last 12 messages kept |
| Reply sent | R19 | answer (characters), incident ids, anomaly ids, the route | the `answer` event after the streamed steps (`/api/chat`: HTTP 200 JSON `{answer, incident_ids, anomaly_ids, route}`) |
| Shown (browser) | R19 | the answer event | answer and route on screen; network time in the detail |

A note shows Routed, Note embedded (R20: note, then a vector), Note saved (R21: note and vector, then one
point in `chat_memory`), Conversation saved (R23). A refused note shows Routed and Note refused, both `-`.
"Sent" is labelled R19 because the page cannot tell whether it goes through an R18 tunnel.

The chatbot only reads Qdrant. Incidents get there on a separate route that starts at the monitored systems:
zabbix-server to receiver (R5), job in MariaDB (R7), worker-alerts opens the incident and emails (R10, R11)
and queues indexing, worker-slow reads Zabbix values, embeds and upserts into Qdrant (R14-R17). data_em records
start at the ClickHouse cluster: the scheduler finds a settled batch day (R8) and queues `em_day` (R9),
worker-checks reads the day and stores anomalies (R13, R12), and worker-slow indexes them into
`data_insights` (R14, R16, R17). The chatbot also lists a named day's anomalies from MariaDB (R28).

The other client path, plain HTTP to the receiver on `10.168.50.40:8080` from the LAN (dotted in the
diagram), is not used by any client today.

## Hosting URLs
Inside the Docker network the services use the second URL in each row; those are the settings defaults
(`src/sentinel/settings.py`) or the values in `.env`.

### Sentinel and the host
| Service | From the LAN (on the host, `127.0.0.1` works too) | Inside `sentinel_default` | Checked 2026-12-16 |
|---|---|---|---|
| Receiver | `http://10.168.50.40:8080`. Paths: `/webhooks/zabbix`, `/events`, `/healthz`, `/healthz/queue` | `http://receiver:8080` | `/healthz` 200 from another LAN machine |
| Chat page | `http://10.168.50.40:8092`. Paths: `/`, `/api/chat/stream`, `/api/chat`, `/api/info`, `/healthz` | `http://web:8092` | `/healthz` 200 from another LAN machine |
| Embeddings | `http://10.168.50.40:8090` (`/health`, `/v1/embeddings`) | `http://embeddings:8080` | `/health` 200 from another LAN machine |
| LLM | `http://10.168.50.40:8091` (`/health`, `/v1/chat/completions`) | `http://llm:8080` | `/health` 200 from another LAN machine |
| Qdrant | `http://10.168.50.40:6333` (`/healthz`), dashboard `http://10.168.50.40:6333/dashboard` | `http://qdrant:6333` | `/healthz` and `/dashboard/` 200 from another LAN machine |
| MariaDB | `10.168.50.40:3306` (MySQL protocol, not HTTP) | `mariadb:3306`, database `sentinel` | greeting received from another LAN machine |
| SSH | `ssh unified@10.168.50.40` (port 22, key login) | n/a | listening on all interfaces |
| ClickHouse cluster (not on this host) | `https://10.168.49.13:8443`, fallback `https://10.168.49.14:8443` | same | queried by `em_day` on 2026-12-17 |

### Test only
| Service | From the LAN (on the host, `127.0.0.1` works too) | Inside `sentinel_default` | Checked 2026-12-16 |
|---|---|---|---|
| Test Zabbix UI and API | `http://10.168.50.40:8081`, API `http://10.168.50.40:8081/api_jsonrpc.php` | `http://zabbix-web:8080/api_jsonrpc.php` | not running |
| Mailpit | `http://10.168.50.40:8025`, API `http://10.168.50.40:8025/api/v1/messages` | web `http://mailpit:8025`, SMTP `mailpit:1025` | not running |

Every Sentinel port is published on all interfaces. The receiver always was, because Zabbix on another machine
will need to reach it; the others were bound to `127.0.0.1` until 2026-12-16.

## Reaching it from a remote machine
Since 2026-12-16 every published port is bound to `0.0.0.0`, at the user's request (this overrides the
`127.0.0.1` binding in [D22](../decisions/d22-chat-access.md)). Any machine on the LAN opens the URLs in the table
above directly, for example `http://10.168.50.40:8092` for the chat page. Checked from another LAN machine on
2026-12-16: 8080, 8092, 8090, 8091, 6333 answered 200 and MariaDB 3306 sent its greeting. 8081 and 8025
are *unverified*: those test containers were not running; they bind to all interfaces when next started.

What that exposes on the shared LAN (accepted by the user, not fixed):
- No login at all: Qdrant (read or delete every incident and note), embeddings and the LLM (free use of the
  CPU), Mailpit (every test email).
- The chat token, the webhook token, the MariaDB password and every answer travel in plain HTTP or MySQL.
- MariaDB accounts `root` and `sentinel` accept connections from any host (`%`), with their passwords.

To encrypt a client's traffic anyway, tunnel the ports over SSH and use `localhost` instead:

```
ssh -N -L 8092:127.0.0.1:8092 -L 8081:127.0.0.1:8081 -L 8025:127.0.0.1:8025 \
    -L 6333:127.0.0.1:6333 -L 8090:127.0.0.1:8090 -L 8091:127.0.0.1:8091 \
    -L 3306:127.0.0.1:3306 unified@10.168.50.40
```

A local port already in use fails the whole command; pick another local port on the left side, for example
`-L 13306:127.0.0.1:3306`. The tunnel was checked on 2026-12-16 for 8092, 8090, 8091, 6333 and 3306.

To go back to local-only, put `127.0.0.1:` in front of the host port in `compose.yaml` and `compose.dev.yaml`,
then recreate the services (`docker compose up -d --no-deps <services>`).

To start the stopped test services see [CLAUDE.md](../../CLAUDE.md) section 5; stop them again when done,
because the host is shared.
