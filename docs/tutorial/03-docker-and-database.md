---
components: [compose.yaml, Dockerfile, src/sentinel/db/]
---
# Chapter 3: Docker and the database

**You will:** put your program in a container, start a database next to it, and create three tables.
**Before this:** [chapter 2](02-project-skeleton.md).

## The problem
A running program keeps its data in memory. Stop it, and everything is gone. An alerting system must not forget
an alert because someone restarted a server.

We need a **database**: a program whose whole job is to keep data safe on disk and find it again quickly. Data
lives in **tables**, like sheets in a spreadsheet, with named columns and one record per row. You talk to it in
a language called **SQL**.

## The options
| Option | Good | Bad for us |
|---|---|---|
| Files (JSON, CSV) | Simple | Two programs writing at once can ruin the file |
| SQLite | A real database in one file, no server | Made for one computer and light writing; several containers would have to share a file |
| PostgreSQL | Excellent all-rounder | Nothing wrong with it. It was simply not the one named in the proposal |
| **MariaDB** | Reliable, common, can lock single rows (chapter 4 needs that) | One more container to run |

## Why this one
- **The project recorded:** MariaDB 12.3 LTS is in the proposal, with no reason given
  ([D7](../decisions/d7-mariadb.md)). "LTS" means long-term support: fixes keep coming for years.
- **In general:** PostgreSQL would also have worked. Choosing a tool your team already runs is a good enough
  reason when the candidates are equal.

## Build it
### Step 1: describe your program's image
A **Dockerfile** is the recipe for your image. Each line is one step.

```dockerfile
# file: Dockerfile
FROM python:3.14-slim
COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /uvx /bin/
WORKDIR /app
ENV UV_PYTHON_DOWNLOADS=never UV_LINK_MODE=copy

# Dependencies first: Docker reuses this slow step until uv.lock changes.
COPY pyproject.toml uv.lock README.md ./
RUN uv sync --frozen --no-install-project --no-dev

COPY src ./src
RUN uv sync --locked --no-dev

# Run as an ordinary user, not as the all-powerful root.
RUN useradd --create-home sentinel && mkdir /data && chown sentinel /data
USER sentinel
ENV PATH="/app/.venv/bin:$PATH"
ENTRYPOINT ["sentinel"]
```

Keep secrets and clutter out of the image:

```bash
printf '%s\n' .venv .git .env models tests '**/__pycache__' > .dockerignore
```

### Step 2: describe all containers
**Docker Compose** starts several containers together from one file. They share a private network where each is
reachable by its name: your program will find the database at the address `mariadb`.

```yaml
# file: compose.yaml
name: mini-sentinel

# Shared by every container that runs our own program.
x-app: &app
  build: .
  image: mini-sentinel:latest
  env_file: .env
  restart: unless-stopped
  depends_on:
    mariadb:
      condition: service_healthy

services:
  mariadb:
    image: mariadb:12.3
    environment:
      MARIADB_DATABASE: sentinel
      MARIADB_USER: sentinel
      MARIADB_PASSWORD: ${SENTINEL_DB_PASSWORD:?}
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD:?}
    volumes:
      - mariadb:/var/lib/mysql
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 20

  migrate:
    <<: *app
    command: migrate
    restart: "no"
    profiles: [tools]

volumes:
  mariadb:
```

- `${SENTINEL_DB_PASSWORD:?}` is filled in from `.env`; the `:?` stops with an error if it is missing.
- A **volume** is storage that outlives the container. Delete the container, and the data stays.
- The **healthcheck** tells Docker when the database is really ready, so our program does not start too early.
- A **profile** marks containers that start only when asked for.
- `&app` and `<<: *app` mean "remember this block" and "paste it here".

### Step 3: connect to the database
```bash
uv add pymysql
uv add --dev types-pymysql
```

```python
# file: src/sentinel/db/connection.py
from collections.abc import Iterator
from contextlib import contextmanager

import pymysql
from pymysql.cursors import DictCursor

from sentinel.settings import get_settings


@contextmanager
def transaction() -> Iterator[DictCursor]:
    """All changes inside the `with` block are saved together, or not at all."""
    settings = get_settings()
    connection = pymysql.connect(
        host=settings.db_host,
        port=settings.db_port,
        user=settings.db_user,
        password=settings.db_password.get_secret_value(),
        database=settings.db_name,
        charset="utf8mb4",
        cursorclass=DictCursor,
        init_command=(
            "SET time_zone = '+00:00', transaction_isolation = 'READ-COMMITTED'"
        ),
    )
    try:
        with connection.cursor() as cursor:
            yield cursor
        connection.commit()
    except BaseException:
        connection.rollback()
        raise
    finally:
        connection.close()
```

A **transaction** is the most important idea in this chapter. Picture a bank transfer: take 10 from Ann, give 10
to Ben. If the power fails in between, neither must happen. `commit` makes all changes real at once; `rollback`
undoes them all.

The session also uses UTC, the world's reference time. Mixing local times is a classic source of bugs.

### Step 4: create the tables
A **migration** is a script that changes the shape of the database, so that every copy ends up the same.

```python
# file: src/sentinel/db/schema.py
from sentinel.db.connection import transaction

JOBS = """
CREATE TABLE IF NOT EXISTS jobs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    job_type VARCHAR(64) NOT NULL,
    lane VARCHAR(32) NOT NULL,
    dedup_key VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NULL UNIQUE,
    payload JSON NOT NULL,
    status ENUM('pending', 'processing', 'done', 'dead') NOT NULL DEFAULT 'pending',
    attempts INT NOT NULL DEFAULT 0,
    available_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    locked_until DATETIME(6) NULL,
    last_error TEXT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    INDEX take_next (lane, status, available_at)
)
"""

INCIDENTS = """
CREATE TABLE IF NOT EXISTS incidents (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    source VARCHAR(32) NOT NULL,
    trigger_key VARCHAR(512) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
    severity VARCHAR(16) NOT NULL,
    subject VARCHAR(200) NOT NULL,
    title VARCHAR(200) NOT NULL,
    detail TEXT NOT NULL,
    status ENUM('problem', 'resolved') NOT NULL DEFAULT 'problem',
    opened_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    resolved_at DATETIME(6) NULL,
    flap_count INT NOT NULL DEFAULT 0,
    indexed_at DATETIME(6) NULL,
    INDEX by_trigger (trigger_key)
)
"""

NOTIFICATIONS = """
CREATE TABLE IF NOT EXISTS notifications (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    job_id BIGINT NOT NULL UNIQUE,
    incident_id BIGINT NOT NULL,
    kind ENUM('problem', 'resolved') NOT NULL,
    status ENUM('sent', 'held', 'digested') NOT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    INDEX by_time (status, created_at),
    FOREIGN KEY (incident_id) REFERENCES incidents (id)
)
"""


def migrate() -> None:
    with transaction() as cursor:
        for statement in (JOBS, INCIDENTS, NOTIFICATIONS):
            cursor.execute(statement)
```

| Table | One row is | Used from |
|---|---|---|
| `jobs` | One piece of work to do | Chapter 4 |
| `incidents` | One problem, from start to end | Chapter 6 |
| `notifications` | One email sent or held back | Chapter 7 |

Add the command:

```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def migrate() -> None:
    """Create the database tables. Safe to run again."""
    from sentinel.db.schema import migrate as run_migrate

    run_migrate()
    typer.echo("database is up to date")
```

## Check it works
```bash
docker compose build migrate
docker compose up -d mariadb
docker compose run --rm migrate
```

Expected: `database is up to date`. Run the last line again: the same answer, and nothing breaks. "Safe to run
twice" is a habit you will see in every chapter.

Now a small helper to look inside the database. Paste it into your terminal (again whenever you open a new one):

```bash
db() { docker compose exec mariadb sh -c 'exec mariadb -t -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE" -e "$1"' sh "$1"; }
db "SHOW TABLES"
```

You should see the three tables. Prove that the data survives:

```bash
docker compose down && docker compose up -d mariadb
sleep 15; db "SHOW TABLES"
```

Careful: `docker compose down -v` also deletes the volumes, **and with them all data**.

Run the four checks, then `git add -A && git commit -m "feat: containers, database and tables"`.

## Lessons from the real build
- **Case matters in keys.** MariaDB normally treats `ABC` and `abc` as equal. Two different events differed only
  in upper and lower case, and the second was thrown away as a repeat. The fix is `utf8mb4_bin` (compare byte
  for byte) on key columns, which is why you see it above.
- **`CREATE TABLE IF NOT EXISTS` is not enough for long.** It cannot *change* a table that exists. The real
  project uses Alembic, which keeps numbered migration files and knows which have run.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/db/schema.py` | `src/sentinel/db/tables.py` (SQLAlchemy) and `migrations/versions/0001_queue_incidents.py`, `0002_notification_digest_job.py` |
| `compose.yaml`, `Dockerfile` | Same paths, plus `compose.dev.yaml` |
| The tables | [reference/database-schema.md](../reference/database-schema.md) has every real column |

Next: [chapter 4, the job queue](04-job-queue.md).
