---
components: []
status: all phases built
---
# Code layout

**Phases 1-5 are built**: every planned file exists. The code repo's `README.md` on the testbed is the
map ("Where to find things" table and full tree; summary in `CLAUDE.md` section 6). New work adds rows here
first: path, phase or backlog item, purpose. Design rules: [design.md](design.md).

## Phase 5 (built, [D24](../decisions/d24-data-em-anomalies.md))
| Path | Phase | Purpose |
|---|---|---|
| `src/sentinel/sources/clickhouse.py` | 5 (rewritten) | HTTPS client with fallback host, `readonly=1` and limits, `query_rows` with parameters |
| `src/sentinel/anomaly/rules.py` | 5 | Reads and checks the product's `thresholds` rules |
| `src/sentinel/anomaly/em_source.py` | 5 | One `data_em` day per hour, MVNO roll-up, failures, lookup names |
| `src/sentinel/anomaly/evaluate.py` | 5 | Compares each hour with the hour before; breaches |
| `src/sentinel/anomaly/repository.py` | 5 | `em_hourly`, `anomalies`, `source_batches` writes and reads |
| `src/sentinel/anomaly/texts.py` | 5 | Table cards, day summary and anomaly texts for `data_insights` |
| `src/sentinel/scheduler/batches.py` | 5 | Finds settled batch days in `system.parts` |
| `src/sentinel/handlers/em_day.py`, `index_em_day.py`, `em_day_mail.py` | 5 | The three phase 5 jobs |
| `migrations/versions/0003_close_clickhouse_incidents.py`, `0004_data_em_anomalies.py` | 5 | Close phase 3 incidents; phase 5 tables |

Removed in phase 5: `src/sentinel/rules/`, `handlers/clickhouse_check.py`, `config/rules/`, `clickhouse/`.

## Phase 6 (built, merged in `v0.7.0`, on since 2026-12-18; [D26](../decisions/d26-llm-data-agent.md))
| Path | Phase | Purpose |
|---|---|---|
| `src/sentinel/agent/catalog.py` | 6 | Allowed tables, columns and functions (deny by default); `schema_text()` for the prompt |
| `src/sentinel/agent/guard.py` | 6 | `check_sql`: one SELECT, allowlists, `par_date` on `data_em`, forced `LIMIT`, SQL regenerated without comments |
| `src/sentinel/agent/runner.py` | 6 | `run_query` with `readonly=1` and limits; rows as text cut to `AGENT_RESULT_CHARS` |
| `src/sentinel/agent/prompt.py`, `loop.py` | 6 | The `run_sql` tool, the system prompt, the append-only loop with step, time and context caps |
| `src/sentinel/agent/evaluate.py`, `tests/agent_eval/questions.json` | 6 | The 15-case evaluation set and its scoring; CLI `sentinel agent-eval` |
| `src/sentinel/chatbot/data_agent.py` | 6 | The graph node `agent` and its routing rule (`wants_agent`) |
| `src/sentinel/llm/client.py` (added) | 6 | `chat_turn`, `ToolCall`, `Turn`: one tool-calling turn |
