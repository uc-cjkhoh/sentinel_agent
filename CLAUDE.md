# Sentinel Agent: agent index

## 1. Read first
1. [README.md](README.md), then [docs/architecture/overview.md](docs/architecture/overview.md), then the doc
   for the area you touch. Update that doc in the same change ([conventions][kbconv]).
2. General agent rules: always load `core/` from the general KB at
   `/unified/user/cj/general_kb/agent-behavior/` (start at its `README.md`). This project's docs win over
   it for this project ([precedence][prec]).
3. Project type: none of the general KB's types fits (no UI, not an artifact-only pipeline, and there is no
   AI type). Apply `core/` only, with the "No UI" drops from `procedures/adapt-to-project-type.md`.

[kbconv]: /unified/user/cj/general_kb/agent-behavior/kb/conventions.md
[prec]: /unified/user/cj/general_kb/agent-behavior/core/precedence.md

## 2. Where the code is
- Code root: `/unified/user/cj/ai_agent/sentinel_agent/`. It holds only `proposal.md` today; no code yet.
- This KB (`/unified/user/cj/ai_agent/sentinel_agent_kb/`) is docs only. Never scaffold code into it.
- The KB copy of the proposal is [docs/reference/proposal.md](docs/reference/proposal.md); the original
  stays in the code root.

## 3. Golden rules
Full text: [docs/development/coding-standards.md](docs/development/coding-standards.md).
- Every server change: read-only access to data sources by default (Zabbix, ClickHouse, monitored
  databases). MariaDB is Sentinel Agent's own store (queue, D10).
- Every server change: validate and bind anything external before it reaches a query, command or prompt.
- Every server change: secrets only in `docs/operations/credentials.local.md` or a secret store, never in
  code, logs, prompts sent to the LLM, or docs.
- Every server change: receiver never does the work; it enqueues and returns. Workers are idempotent.
- The target host (10.168.50.40) is a shared machine: confirm before anything hard to reverse.
- Mark anything not observed on the real system as *unverified*.

## 4. What this is, in one screen
```
Zabbix / ClickHouse / other sources --webhook or request--> Receiver (FastAPI)
      --> Message queue --> Worker --> reads sources, detects anomaly, raises warning
                                   --> stores incident context in Qdrant (embeddings)
User question --> AI chatbot (LangGraph + self-hosted LLM) --> retrieves from Qdrant --> explanation
```
Planned, not built. Detail: [docs/architecture/overview.md](docs/architecture/overview.md).

## 5. Build, run, test, deploy
- None yet: no code. Record the commands here when the code repo is bootstrapped
  ([backlog](docs/development/backlog/index.md)).
- Live service and host: not set up. Host investigation is the first backlog item.
- Credentials: described (not stored) in `docs/operations/credentials.local.md`, git-ignored.

## 6. Source layout
Not yet defined. Add a short tree here when the code repo has one.

## 7. Design rules
No UI is specified; section omitted until one is.

## 8. KB directory map
```
sentinel_agent_kb/
├── README.md                 entry point
├── CLAUDE.md                 this index (the only copy of this tree)
├── CHANGELOG.md              pointer to the generated change log
└── docs/
    ├── README.md             docs index
    ├── architecture/
    │   └── overview.md       planned components and flow
    ├── concepts/
    │   ├── index.md
    │   ├── metrics-monitoring.md
    │   └── ai-chatbot.md
    ├── decisions/
    │   ├── README.md         D1..D10 lookup and open questions
    │   └── d1-..d10-*.md     one decision per file
    ├── reference/
    │   ├── index.md
    │   ├── proposal.md       verbatim copy of the proposal
    │   └── glossary.md
    ├── operations/
    │   └── credentials.local.md   git-ignored
    └── development/
        ├── index.md
        ├── coding-standards.md
        ├── review-guidelines.md
        ├── backlog/          index.md + one file per topic
        └── run-logs/blocked.md
```

## 9. Where things live
| Task | Code path | Doc |
|---|---|---|
| Overall flow, component boundaries | not yet | [architecture/overview.md](docs/architecture/overview.md) |
| Anomaly detection, Zabbix and ClickHouse sources | not yet | [concepts/metrics-monitoring.md](docs/concepts/metrics-monitoring.md) |
| Chatbot, RAG, embeddings, Qdrant | not yet | [concepts/ai-chatbot.md](docs/concepts/ai-chatbot.md) |
| Why a technology was chosen | n/a | [decisions/README.md](docs/decisions/README.md) |
| Coding rules, definition of done | n/a | [development/index.md](docs/development/index.md) |
| Next work, blocked work | n/a | [development/backlog/index.md](docs/development/backlog/index.md) |
| Domain terms | n/a | [reference/glossary.md](docs/reference/glossary.md) |
