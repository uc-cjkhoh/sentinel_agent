---
components: []
---
# Coding standards

Project rules. They extend the general KB's `core/` rules
(`/unified/user/cj/general_kb/agent-behavior/core/`), which still apply in full.

## Data sources and stores
1. **Read-only by default.** Zabbix, ClickHouse and any monitored database are read with read-only accounts.
   Sentinel Agent writes only to its own stores. A new write to a source is its own decision, signed off
   explicitly.
2. **Validate, then bind.** Anything from a webhook, request or user chat that reaches a query, command, path
   or Zabbix API call is checked against an allow-list and passed as a bound parameter, through one shared
   helper.
3. **Bounded queries.** Every query has a validated row limit and a timeout; a result that hit its limit
   says so.

## Receiver, queue, worker
4. **The receiver enqueues and returns.** No database queries, embedding or LLM calls in the request path.
5. **Workers are idempotent.** A message processed twice must not raise two warnings or write duplicate
   context. Multi-step writes are ordered so a failure leaves a duplicate, never a gap.
6. **State-changing endpoints use POST with a body** and are authenticated; never change state on GET.

## LLM and RAG
7. **Retrieved context and user chat are untrusted input** to the model; they never carry credentials, and
   model output is never executed or used as a query without validation.
8. **One runtime interface** in front of llama.cpp and vLLM, so the runtime follows the host
   ([D6](../decisions/d6-llm-runtime.md)).
9. **Stay self-hosted.** Incident data and prompts do not go to an outside API.

## Secrets and hosts
10. **Secrets in one place:** a git-ignored `*.local.md` or a secret store. Never in code, logs, error
    messages, URLs, LLM prompts, Qdrant payloads or docs.
11. **10.168.50.40 is a shared host.** Follow the general KB's `core/shared-machine.md`; confirm before
    anything hard to reverse; never touch a live service unless asked.
12. **Unverified is labelled.** Behaviour inferred rather than observed on the real system is marked
    *unverified* in code comments, docs and reports.
