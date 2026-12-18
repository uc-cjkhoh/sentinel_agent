---
components: [tests/, compose.yaml, Dockerfile]
---
# Chapter 15: Test, ship and operate

**You will:** learn how to change a running system without breaking it, and what to do when it breaks anyway.
**Before this:** [chapter 8](08-storm-guard.md) at least.

## The problem
Writing code is the smaller half. From now on there are new questions: does the old part still work after my change?
Could a colleague build this from nothing? What if the disk dies? What was running yesterday, before it broke?

## The options: how careful should we be?
| Approach | Good | Bad |
|---|---|---|
| Try it by hand and hope | Fast today | You forget things, and old bugs come back |
| Test absolutely everything | Safe | You never finish |
| **Layers: many small tests, a few large ones, one real try** | Most mistakes found in seconds | Needs some discipline |

## Why this one
**The project recorded** exactly this mix ([design, Testing](../architecture/design.md#testing)):

| Layer | What it checks | What it needs | When |
|---|---|---|---|
| Unit tests | Rules and arithmetic, such as `slot_end` | Nothing | After every change |
| Integration tests | Our code with a real MariaDB and Qdrant | Containers, and a **throwaway** database | Before every commit |
| Sign-off | The whole chain, from a real trigger to an email | Everything | Before a release |

Your project has both test folders, like the real one: `tests/unit/` needs nothing, `tests/integration/` needs
the `mariadb` container and `SENTINEL_TEST_ADMIN_URL` in `.env` (chapter 3), and the indexing and chatbot tests
also need Qdrant on `127.0.0.1:6333`. Each integration test gets a fresh, empty `sentinel_test` database, so it
never touches your real data. A test that cannot find its database is skipped with a message, not failed.

## The loop for every change
1. **Make a branch**, a side copy for your change: `git switch -c feature/mute-button`.
2. **Write down what "done" means** in one sentence.
3. **Write a test that fails**, because the feature does not exist yet.
4. **Write the code** until it passes.
5. **Run all four checks.** These are the real project's checks, word for word:

   ```bash
   uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
   ```

   If you pipe the output, for example through `tail`, put `set -o pipefail` first. Without it a failing test
   still looks like success to the shell (chapter 2 tells how that happened in the real build).

6. **Try it for real** with Docker Compose.
7. **Have it reviewed.** Somebody else, or you tomorrow with fresh eyes, reads the changes: `git diff main`.
8. **Update the documents in the same change.** Later never comes.
9. **Merge and tag:** `git switch main && git merge feature/mute-button && git tag v0.3.0`. Your project tagged `v0.1.0` in chapter 8 and `v0.2.0` in chapter 14. The real project tags one
   version per merged piece of work: `v0.1.0` to `v0.4.0` for phases 1 to 4, `v0.5.0` for phase 5 (anomalies in
   `data_em`), `v0.6.0` for the ChatGPT-style chat page, and `v0.7.0` to `v0.7.4` for phase 6 (the data agent) and its fixes.

### What to look for in a review
- Can input from outside reach a query, a command or a page without a check?
- What happens if this runs **twice**? What if it stops **in the middle**?
- Does every call to another program have a time limit?
- Could a secret end up in a log, an error text, an email or a prompt?
- What happens when there is *no* data?

In the real project every phase ended with a review commit: "fix: review findings on phase 2", "fix: phase 3
review findings", "fix: phase 4 review findings and plain-HTTP conversation id" (code repo, 2026-12-15).

## Prove that it can be rebuilt
"Works from a clean copy" is the promise Docker makes. Check it now and then, in a separate project name, so that your
running system is not touched:

```bash
git clone . ../clean-check && cp .env ../clean-check/ && cd ../clean-check
docker compose -p clean-check -f compose.yaml --profile tools build app
docker compose -p clean-check -f compose.yaml --profile tools run --rm app migrate
docker compose -p clean-check -f compose.yaml --profile tools down -v
cd ../mini-sentinel && rm -rf ../clean-check
```

`-f compose.yaml` leaves out `compose.dev.yaml`, which `COMPOSE_FILE` in the copied `.env` would otherwise add.
That file publishes MariaDB on port 3306, which your running stack already holds. A `-f` given on the command line
is meant to win over `COMPOSE_FILE` (*unverified* here).

Look closely before you press Enter on the `down -v` line: without `-p clean-check` it would delete your real data.

## Run it day to day
| Task | Command |
|---|---|
| Start the alerting part | `docker compose --profile core up -d --build` (mariadb, receiver, worker-alerts) |
| After a schema change, first | `docker compose --profile tools run --rm app migrate` |
| Add the checks and incident memory | `docker compose --profile checks up -d` (scheduler and worker-checks need a ClickHouse). In the real project this profile also holds `worker-slow`, `embeddings` and `qdrant`, and the scheduler looks for new batch days of the table `data_em` ([chapter 10](10-clickhouse-checks.md) note) |
| Add the chatbot | `docker compose --profile chat up -d` (llm, web, embeddings, qdrant) |
| Switch the data agent on or off | `SENTINEL_AGENT_ENABLED=true` or `false` in `.env`, then recreate `web` ([chapter 16](16-data-agent.md)) |
| What is running? | `docker compose ps -a` |
| What did it say? | `docker compose logs --tail 50 worker-alerts` |
| Is the queue healthy? | `curl -s localhost:8080/healthz/queue` (`dead` should be 0) |
| How much memory is used? | `docker stats --no-stream` |
| Update after a code change | `docker compose --profile core up -d --build` (and any other profile you run) |
| Regenerate `.env.example` after a settings change | `uv run sentinel settings --example > .env.example` |
| Go back to a version | `git switch --detach v0.1.0`, then the line above |

**Backup.** A backup you have never restored is only a hope. Make one, and practise restoring it into a separate
project:

```bash
docker compose exec -T mariadb sh -c 'exec mariadb-dump -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"' > backup.sql
```

Keep `backup.sql` out of Git. The incident memory in Qdrant can be rebuilt from MariaDB:
`docker compose --profile tools run --rm app index-missing --all` queues every incident for indexing again. The
chatbot's per-user notes (`chat_memory`) and the conversation file in the `sentinel-chat` volume cannot be rebuilt
that way.

**Before real users come:**
- Put your real mail server's address in `.env` (`SENTINEL_SMTP_HOST`, `_PORT`, `_USER`, `_PASSWORD`,
  `SENTINEL_SMTP_STARTTLS=true`, `SENTINEL_MAIL_FROM`, `SENTINEL_MAIL_TO`).
- Let Zabbix watch `/healthz` and `/healthz/queue`, and send *that* alarm by another route. A broken Sentinel cannot
  report itself.
- On your own computer, keep published ports on `127.0.0.1` unless somebody needs them, and then put encryption
  (`https`) in front. The real testbed publishes every port on all interfaces, at the user's request on
  2026-12-16; several have no login and all are plain HTTP or MySQL. The risks and an SSH-tunnel alternative are
  in [topology.md](../architecture/topology.md#reaching-it-from-a-remote-machine).
- Never run `docker compose config` on a machine with a real `.env`: it prints every secret.
- Do not point the data agent ([chapter 16](16-data-agent.md)) at a database that holds personal data unless
  its owner has approved it. The real project did so only with the user's approval, with identifier-like
  columns blocked by name ([D26](../decisions/d26-llm-data-agent.md)).

## Troubleshooting
| What you see | Likely reason | Try |
|---|---|---|
| `required variable ... is missing` | A line is missing in `.env` | Compare with `.env.example` |
| `Field required` when a container starts | Same, for a `SENTINEL_` setting | Compare `.env` with `uv run sentinel settings --example` |
| `must be at least 16 characters` | A token in `.env` is too short | Make a longer one with `openssl rand -hex 16` |
| `Access denied for user ...` | The password was changed after the database was created; it is set only once | Put the old one back, or start again with `down -v` (**deletes all data**) |
| `port is already allocated` | Another program uses the port | Change the left number in `ports`, e.g. `127.0.0.1:8090:8080` |
| `Table ... doesn't exist` | Migrations not applied | `docker compose --profile tools run --rm app migrate` |
| Integration tests are all skipped | `SENTINEL_TEST_ADMIN_URL` missing, or `mariadb` not running | Chapter 3 |
| Jobs stay `pending` | No worker for that lane, or they wait for a retry | `docker compose ps -a`, then look at `last_error` |
| `no handler for job type` in `last_error` | The handler is not in `worker/registry.py` | Add it and rebuild |
| A code change has no effect | The image was not rebuilt | `docker compose --profile core up -d --build` |
| The chatbot finds nothing | Not indexed, or every score under 0.5 (`MIN_SCORE` in `chatbot/retrieval.py`) | `sentinel index-missing`, then look at the route shown under the answer |
| The chatbot never uses the data agent | `SENTINEL_AGENT_ENABLED` is false, the agent has no proof of read only access (`agent_ready()`), or an incident record matched the question (the agent runs only when none did) | [Chapter 16](16-data-agent.md); the route under the answer shows which way the question went |
| A model container stops | Not enough memory, or the model file is not in the model folder | `docker compose logs llm`; check `SENTINEL_MODELS_DIR` and the file name |

## Exercises
From easy to hard. Each one except number 3 exists in the real project, so you can compare afterwards.

1. Change the chat rate limit to 5 questions in 10 minutes, and write the test first (`chat_rate_limit` in
   chapter 14; real test: `tests/integration/test_web.py`).
2. Write an integration test in which two connections claim different jobs at the same time (real:
   `tests/integration/test_queue.py`).
3. Add a command that requeues `dead` jobs. Not built in the real project yet.
4. Add a second rule to `config/rules/example.yaml` and watch the scheduler pick it up without a restart
   (chapter 10).
5. Make the chatbot answer "How long did it last?" about the incident it just named (real:
   `chatbot/graph.py` and `tests/unit/test_refers_back.py`, chapter 13).
6. Add a prompt-injection sentence to the guard tests and check that the agent refuses it (real:
   `tests/unit/test_agent_guard.py`, chapter 16).

## Clean up
`docker compose --profile "*" down` stops and removes the containers and keeps your data. Adding `-v` deletes the data
too. The model files live outside the project folder (chapter 11); delete them by hand if you no longer need
them.

## What you have learned
You built a system that does not lose messages, does not flood people, does not send data away, and can explain
itself. The tools will change over the years. These ideas will not:

- **Accept quickly, work later.**
- **Doing something twice must be safe.**
- **Check everything that comes from outside.**
- **Give each part only the rights it needs.**
- **Measure before you decide, and write down why.**
- **A model that writes queries needs a guard that does not trust it.**

## Where this is in the real project
| Topic | Look at |
|---|---|
| Rules every change must follow | [coding-standards.md](../development/coding-standards.md), [review-guidelines.md](../development/review-guidelines.md) |
| The real check commands and how to run the stack | [CLAUDE.md](../../CLAUDE.md) section 5 |
| The real tests | `tests/unit/` (24 files), `tests/integration/` (14 files), `tests/agent_eval/`, `tests/conftest.py`, `tests/helpers.py` in the code repository (491 tests when `v0.7.1` was tagged; the later count was not checked) |
| How it was really built, hour by hour | [phase 2-4 ledger](../development/run-logs/phase-2-4-ledger.md) for phases 2 to 4, [CHANGELOG.md](../../CHANGELOG.md) for everything later |
| What comes next | [backlog](../development/backlog/index.md) |
| Why each tool was chosen | [decisions](../decisions/README.md) |

Back to the [cover page](index.md).
