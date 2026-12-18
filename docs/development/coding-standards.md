---
components: []
---
# Coding standards

Project rules. They add to the general KB's `core/` rules
(`/unified/user/cj/general_kb/agent-behavior/core/`), which still apply in full.

## Data sources and databases
1. **Read only, unless approved.** Zabbix, ClickHouse and any monitored database are read with read-only
   accounts. Sentinel Agent writes only to its own databases. Writing to a source is a separate decision that
   needs a clear yes.
2. **Check, then pass as a parameter.** Anything from a webhook, request or user chat that reaches a query,
   command, path or Zabbix API call is checked against a list of allowed values and passed as a query
   parameter, through one shared helper.
   **Exception: SQL written by the chat model ([D26](../decisions/d26-llm-data-agent.md)).** Code never builds SQL
   from user text. The model's SQL passes `agent/guard.py`: one SELECT with allowed
   functions, on the 12 production databases (no test or system databases, no per-shard tables); in `data_em` and
   the six lookup tables only listed columns, elsewhere any column except identifiers, numbers, addresses, message
   content, secrets and nested types (blocked by name); no SETTINGS or FORMAT; `par_date` required on `data_em`;
   row limit capped. It runs with `readonly=1`, `max_execution_time`,
   `max_rows_to_read` and `max_result_rows`. Changing the allowed lists needs a decision record.
3. **Limited queries.** Every query has a checked row limit and a timeout; a result that hit its limit says
   so.

## Receiver, queue, worker
4. **The receiver queues and returns.** No database queries, embedding or LLM calls while it handles a
   request.
5. **Running a job twice is safe.** A message handled twice must not send two warnings or save the same
   data twice. The one accepted exception: a crash right after sending a warning email can repeat that email
   ([design](../architecture/design.md#behaviour-rules)). Steps that write in several places are ordered so
   a failure leaves a repeat, never a gap.
6. **Endpoints that change data use POST with a body** and require a token; GET never changes data.

## LLM and RAG
7. **Looked-up text and user chat are untrusted input** to the model. They never hold credentials, and model
   output is never run or used as a query without checking it.
8. **One runtime interface** in front of llama.cpp and vLLM, so the runtime can follow the hardware
   ([D6](../decisions/d6-llm-runtime.md)).
9. **Stay on our own servers.** Incident data and prompts never go to an outside API.

## Secrets and hosts
10. **Secrets in one place:** the testbed's git-ignored `.env`, or a secret store. Never in code, logs, error
    messages, URLs, LLM prompts, Qdrant payloads or docs.
11. **10.168.50.40 is a shared host.** Follow the general KB's `core/shared-machine.md`; ask before anything
    that is hard to undo; never touch a live service unless asked.
12. **Label what is unchecked.** Behaviour guessed rather than seen on the real system is marked *unverified*
    in code comments, docs and reports.
