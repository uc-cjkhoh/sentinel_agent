---
components: []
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

Your project has unit tests and sign-off by hand ("Check it works"). Integration tests are exercise 2 below.

## The loop for every change
1. **Make a branch**, a side copy for your change: `git switch -c feature/mute-button`.
2. **Write down what "done" means** in one sentence.
3. **Write a test that fails**, because the feature does not exist yet.
4. **Write the code** until it passes.
5. **Run all four checks:**

   ```bash
   set -o pipefail
   uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
   ```

6. **Try it for real** with Docker Compose.
7. **Have it reviewed.** Somebody else, or you tomorrow with fresh eyes, reads the changes: `git diff main`.
8. **Update the documents in the same change.** Later never comes.
9. **Merge and tag:** `git switch main && git merge feature/mute-button && git tag v0.3.0`.

### What to look for in a review
- Can input from outside reach a query, a command or a page without a check?
- What happens if this runs **twice**? What if it stops **in the middle**?
- Does every call to another program have a time limit?
- Could a secret end up in a log, an error text, an email or a prompt?
- What happens when there is *no* data?

In the real project, reviews like this found 8 to 10 problems in each of phases 2, 3 and 4.

## Prove that it can be rebuilt
"Works from a clean copy" is the promise Docker makes. Check it now and then, in a separate project name, so that your
running system is not touched:

```bash
git clone . ../clean-check && cp .env ../clean-check/ && cd ../clean-check
docker compose -p clean-check build migrate
docker compose -p clean-check run --rm migrate
docker compose -p clean-check down -v
cd ../mini-sentinel && rm -rf ../clean-check
```

Look closely before you press Enter on the `down -v` line: without `-p clean-check` it would delete your real data.

## Run it day to day
| Task | Command |
|---|---|
| Start the alerting part | `docker compose up -d` |
| Start the AI part as well | `docker compose --profile ai up -d` |
| What is running? | `docker compose ps -a` |
| What did it say? | `docker compose logs --tail 50 worker-alerts` |
| Is the queue healthy? | `curl -s localhost:8080/healthz/queue` (`dead` should be 0) |
| How much memory is used? | `docker stats --no-stream` |
| Update after a code change | `docker compose up -d --build` |
| Go back to a version | `git switch --detach v0.1.0`, then the line above |

**Backup.** A backup you have never restored is only a hope. Make one, and practise restoring it into a separate
project:

```bash
docker compose exec -T mariadb sh -c 'exec mariadb-dump -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"' > backup.sql
```

Keep `backup.sql` out of Git. Qdrant needs no backup of its own: clear `indexed_at` in `incidents` and run
`index-missing`, and the memory is rebuilt.

**Before real users come:**
- Put your real mail server's address in `.env` (`SENTINEL_SMTP_HOST`, `_PORT`, `_USER`, `_PASSWORD`,
  `SENTINEL_SMTP_STARTTLS=true`, `SENTINEL_MAIL_FROM`, `SENTINEL_MAIL_TO`).
- Let Zabbix watch `/healthz` and `/healthz/queue`, and send *that* alarm by another route. A broken Sentinel cannot
  report itself.
- Leave the published ports on `127.0.0.1` unless somebody needs them, and then put encryption (`https`) in front.

## Troubleshooting
| What you see | Likely reason | Try |
|---|---|---|
| `required variable ... is missing` | A line is missing in `.env` | Compare with `.env.example` |
| `Field required` when a container starts | Same, for a `SENTINEL_` setting | `docker compose run --rm migrate settings` |
| `Access denied for user 'sentinel'` | The password was changed after the database was created; it is set only once | Put the old one back, or start again with `down -v` (**deletes all data**) |
| `port is already allocated` | Another program uses the port | Change the left number in `ports`, e.g. `127.0.0.1:8090:8080` |
| `Table ... doesn't exist` | Tables not created | `docker compose run --rm migrate` |
| Jobs stay `pending` | No worker for that lane, or they wait for a retry | `docker compose ps -a`, then look at `last_error` |
| `KeyError` in a worker's log | The handler is not in `registry.py` | Add it and rebuild |
| A code change has no effect | The image was not rebuilt | `docker compose up -d --build` |
| The chatbot finds nothing | Not indexed, or score under 0.5 | `index-missing`, then the `search` command |
| A model container stops | Not enough memory, or the file is not in `models/` | `docker compose logs llm`, `ls -lh models` |

## Exercises
From easy to hard. Each one exists in the real project, so you can compare afterwards.

1. Add a rate limit: 10 questions per user in 10 minutes.
2. Write an integration test in which two connections claim different jobs.
3. Add a command that requeues `dead` jobs (not built in the real project yet).
4. Handle a recovery that arrives before its problem (chapter 6).
5. Replace `CREATE TABLE IF NOT EXISTS` with Alembic migrations.
6. Make "How long did it last?" work as a follow-up question (chapter 13).

## Clean up
`docker compose --profile "*" down` stops and removes the containers and keeps your data. Adding `-v` deletes the data
too. Remove the model files with `rm -r models`.

## What you have learned
You built a system that does not lose messages, does not flood people, does not send data away, and can explain
itself. The tools will change over the years. These ideas will not:

- **Accept quickly, work later.**
- **Doing something twice must be safe.**
- **Check everything that comes from outside.**
- **Give each part only the rights it needs.**
- **Measure before you decide, and write down why.**

## Where this is in the real project
| Topic | Look at |
|---|---|
| Rules every change must follow | [coding-standards.md](../development/coding-standards.md), [review-guidelines.md](../development/review-guidelines.md) |
| How it was really built, hour by hour | [phase 2-4 ledger](../development/run-logs/phase-2-4-ledger.md), [CHANGELOG.md](../../CHANGELOG.md) |
| What comes next | [backlog](../development/backlog/index.md) |
| Why each tool was chosen | [decisions](../decisions/README.md) |

Back to the [cover page](index.md).
