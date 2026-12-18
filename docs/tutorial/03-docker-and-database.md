---
components: [Dockerfile, .dockerignore, compose.yaml, compose.dev.yaml, alembic.ini, migrations/env.py, migrations/versions/0001_queue_incidents.py, src/sentinel/db/, src/sentinel/cli.py, tests/conftest.py, tests/integration/test_migration.py]
---
# Chapter 3: Docker and the database

**You will:** put your program in a container, start a database next to it, and create three tables with a
migration tool.
**Before this:** [chapter 2](02-project-skeleton.md).

## The problem
A running program keeps its data in memory. Stop it, and everything is gone. An alerting system must not forget
an alert because someone restarted a server.

We need a **database**: a program whose whole job is to keep data safe on disk and find it again quickly. Data
lives in **tables**, like sheets in a spreadsheet, with named columns and one record per row. You talk to it in
a language called **SQL**.

A second problem hides behind the first. The tables will change: chapter 8 adds a column, and a real project
adds many more over the years. Every copy of the database (yours, a colleague's, the server's) must end up with
exactly the same tables, without anyone deleting data to get there.

## The options
**Where to keep the data:**

| Option | Good | Bad for us |
|---|---|---|
| Files (JSON, CSV) | Simple | Two programs writing at once can ruin the file |
| SQLite | A real database in one file, no server | Made for one computer and light writing; several containers would have to share a file |
| PostgreSQL | Excellent all-rounder | Nothing wrong with it. It was simply not the one named in the proposal |
| **MariaDB** | Reliable, common, can lock single rows (chapter 4 needs that) | One more container to run |

**How to create and change the tables:**

| Option | Good | Bad |
|---|---|---|
| A script of `CREATE TABLE IF NOT EXISTS` | Short, easy to read | Can create a table but never *change* one that exists |
| Change each database by hand | No tool to learn | Copies drift apart; nobody knows which change ran where |
| **A migration tool (Alembic)** | Numbered change files; the database records which ones have run | A few new files and words to learn |

## Why this one
- **The project recorded:** MariaDB 12.3 LTS is in the proposal, with no reason given
  ([D7](../decisions/d7-mariadb.md)). "LTS" means long-term support: fixes keep coming for years. Alembic's
  starter files are made by `alembic init`, and `env.py` is the one generated file the project edits
  ([D13](../decisions/d13-uv-generated-config.md)).
- **In general:** PostgreSQL would also have worked. Choosing a tool your team already runs is a good enough
  reason when the candidates are equal. Alembic is the migration tool made by the authors of SQLAlchemy, the
  database library we use, so the two fit together: Alembic can compare your table definitions with the real
  database and write the change file for you.

## Build it
### Step 1: add the database libraries
```bash
uv add alembic pymysql sqlalchemy
uv add --dev types-pymysql
```

| Package | What it does |
|---|---|
| `sqlalchemy` | Talks to the database from Python. We use its "Core" part: tables and queries as Python objects, no classes per row |
| `pymysql` | The **driver**: the piece that actually speaks MariaDB's network language. SQLAlchemy uses it underneath |
| `alembic` | Migrations: numbered files that change the tables, and a record of which have run |
| `types-pymysql` | Type information for `pymysql`, so mypy can check code that uses it |

### Step 2: describe your program's image
A **Dockerfile** is the recipe for your image. Each line is one step. This is the real one, unchanged:

```dockerfile
# file: Dockerfile
# Follows uv's Docker guide: dependencies in their own layer, then the project.
FROM python:3.14-slim
COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /uvx /bin/
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_NO_DEV=1 UV_PYTHON_DOWNLOADS=0
WORKDIR /app
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project
COPY . /app
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked
RUN useradd --system --no-create-home sentinel \
    && mkdir /data && chown sentinel /data  # chat checkpoints volume (D20)
USER sentinel
ENV PATH="/app/.venv/bin:$PATH"
ENTRYPOINT ["sentinel"]
```

Line by line:
- `FROM python:3.14-slim`: start from a small Linux image that already has Python 3.14.
- `COPY --from=ghcr.io/astral-sh/uv:0.13.15 ...`: copy the uv program out of uv's own image. The version is
  fixed, so the build does not change when uv releases a new one.
- `ENV ...`: settings for uv inside the image. `UV_COMPILE_BYTECODE=1` prepares Python files ahead of time so
  containers start faster; `UV_LINK_MODE=copy` copies files instead of linking them (links do not work between
  the cache and the image); `UV_NO_DEV=1` leaves out pytest, ruff and mypy; `UV_PYTHON_DOWNLOADS=0` forbids uv
  to download another Python, since the image has one.
- The first `RUN` installs only the dependencies, reading `uv.lock` and `pyproject.toml` through a temporary
  `--mount` instead of copying them in. Docker keeps the result of each step as a **layer** and reuses it if
  nothing it depends on changed. So this slow step runs again only when the dependencies change, not on every
  code edit. `--mount=type=cache` keeps uv's download cache between builds.
- `COPY . /app` then copies the whole project, and the second `uv sync` installs it. It must be the whole
  project, not only `src/`: `sentinel migrate` (step 8) looks for `alembic.ini` and `migrations/` in the project
  folder.
- `useradd ... sentinel` and `USER sentinel`: run as an ordinary user, not as the all-powerful `root`. If
  someone ever broke into the program, they could do much less.
- `mkdir /data && chown sentinel /data`: an empty folder the `sentinel` user may write to. Nothing uses it
  until chapter 14, where the chat page keeps its conversation history there. The real project added this
  line in phase 4; we write it now, so the Dockerfile never has to change again.
- `ENTRYPOINT ["sentinel"]`: whatever you ask the container to run is handed to the `sentinel` command. Running
  the container with `migrate` runs `sentinel migrate`.

`--mount` needs **BuildKit**, Docker's build engine. It has been the default in Docker Desktop and Docker
Engine for some years, so you should not have to do anything (*unverified* on your version).

Keep secrets and clutter out of the image. This file lists what `COPY . /app` must skip:

```text
# file: .dockerignore
.venv
.env
.git
__pycache__
.pytest_cache
.mypy_cache
.ruff_cache
**/__pycache__
```

`.env` is the important line: without it, your passwords would be baked into the image.

### Step 3: describe all containers
**Docker Compose** starts several containers together from one file. They share a private network where each
is reachable by its name: inside that network your program finds the database at the address `mariadb`.

This is the start of the real `compose.yaml`. Later chapters add services to it.

```yaml
# file: compose.yaml
name: sentinel

# Shared by every service built from this repo.
x-app: &app
  build: .
  image: sentinel-app:latest
  env_file: .env
  environment:
    # Inside compose the database is the mariadb service, not 127.0.0.1.
    SENTINEL_DB_URL: mysql+pymysql://${MARIADB_USER}:${MARIADB_PASSWORD}@mariadb:3306/sentinel
  depends_on:
    mariadb:
      condition: service_healthy

services:
  mariadb:
    image: mariadb:12.3
    profiles: [core, tools, checks, chat]  # every app profile needs the database
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD:?set in .env}
      MARIADB_DATABASE: sentinel
      MARIADB_USER: ${MARIADB_USER:?set in .env}
      MARIADB_PASSWORD: ${MARIADB_PASSWORD:?set in .env}
    volumes:
      - sentinel-mariadb:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s

  app:
    <<: *app
    profiles: [tools]

volumes:
  sentinel-mariadb:
```

- `name: sentinel` names the project. Containers get names like `sentinel-mariadb-1`.
- `x-app: &app` is a block that is not a service. `&app` means "remember this block as `app`", and
  `<<: *app` means "paste it here". Every service that runs our own program will use it.
- In that block, `build: .` builds the image from the Dockerfile in this folder and calls it
  `sentinel-app:latest`. `env_file: .env` hands every line of `.env` to the program.
- `environment:` then overrides one of them. Your `.env` says the database is at `127.0.0.1`, which is right
  for commands you type on your computer. Inside a container, `127.0.0.1` is the container itself, so here the
  address is the service name `mariadb`.
- `${MARIADB_ROOT_PASSWORD:?set in .env}` is filled in from `.env`; the `:?` stops with that message if it
  is missing.
- A **volume** (`sentinel-mariadb`) is storage that outlives the container. Delete the container, and the
  data stays.
- The **healthcheck** tells Docker when the database is really ready. `depends_on` with `service_healthy`
  makes our program wait for it. `start_period: 10s` gives the first start some time before failures count.
- A **profile** marks services that start only when asked for. `app` is in the `tools` profile: it is not a
  long-running service, just a way to run one command in a container. The database is in every profile,
  because everything needs it: `core` (chapters 5-6), `checks` (chapters 10-11) and `chat` (chapters 12-14 and 16).
  Those profiles have no other services yet, which is fine.

Your own program on your computer (tests, `uv run sentinel migrate`) must also reach the database. A second
small file opens its port, for development only:

```yaml
# file: compose.dev.yaml
# Development only: MariaDB on localhost for integration tests from the host venv.
services:
  mariadb:
    ports:
      - "127.0.0.1:3306:3306"
```

`127.0.0.1:3306:3306` means "door 3306 on this computer, reachable only from this computer, leads to door 3306
of the container". **The real file differs here:** it says `0.0.0.0:3306:3306`, which opens the door to the
whole network. That was the user's choice on 2026-12-16 for the shared testbed, so others on the office
network could reach it ([topology](../architecture/topology.md#reaching-it-from-a-remote-machine) lists the
risks). On your own computer, keep `127.0.0.1`. The same is true of every published port in the later chapters (receiver,
Mailpit, Zabbix, ClickHouse, embeddings, Qdrant): the real project publishes them all on `0.0.0.0` since
2026-12-16, at the user's request, and this tutorial's blocks use `127.0.0.1` instead.

### Step 4: the database passwords
Add the database settings to the `.env` from chapter 2. The passwords are random and written straight into
the file, so you never see them:

```bash
DB_PASSWORD=$(openssl rand -hex 16)
ROOT_PASSWORD=$(openssl rand -hex 16)
cat >> .env <<EOF_ENV
COMPOSE_FILE=compose.yaml:compose.dev.yaml
MARIADB_ROOT_PASSWORD=$ROOT_PASSWORD
MARIADB_USER=sentinel
MARIADB_PASSWORD=$DB_PASSWORD
SENTINEL_DB_URL=mysql+pymysql://sentinel:$DB_PASSWORD@127.0.0.1:3306/sentinel
SENTINEL_TEST_ADMIN_URL=mysql+pymysql://root:$ROOT_PASSWORD@127.0.0.1:3306
EOF_ENV
unset DB_PASSWORD ROOT_PASSWORD
```

| Name | Read by | Meaning |
|---|---|---|
| `COMPOSE_FILE` | Docker Compose | Use both files, so `docker compose ...` always includes the development port |
| `MARIADB_ROOT_PASSWORD` | The `mariadb` container, on its first start | Password of the database's all-powerful `root` account |
| `MARIADB_USER`, `MARIADB_PASSWORD` | The `mariadb` container, and `compose.yaml` to build the address | The account our program uses. Any name works; this tutorial uses `sentinel` |
| `SENTINEL_DB_URL` | Our program on your computer (`Settings.db_url`) | Where the database is: `driver://user:password@host:port/database` |
| `SENTINEL_TEST_ADMIN_URL` | The tests (step 9) | An account allowed to create and drop databases. On your own computer `root` is simplest |
| `SENTINEL_ZABBIX_TOKEN`, `SENTINEL_EVENTS_TOKEN` | Our program (chapter 2) | Already there |

The real project uses these same names, among others for later chapters: they appear in `compose.yaml` and in
[CLAUDE.md](../../CLAUDE.md) section 5. Its values are never written down anywhere, not even in the KB. Hex passwords contain only `0-9` and `a-f`, so they are safe inside an address; a password with `@` or
`/` would need escaping.

The `mariadb` container reads `MARIADB_*` only the very first time it starts, when its volume is empty. If you
change the passwords later, the database keeps the old ones until you delete the volume (and with it, all data).

### Step 5: connect to the database
```python
# file: src/sentinel/db/__init__.py
"""Database access.

- engine.py: make_engine() for MariaDB (UTC sessions, READ COMMITTED)
- tables.py: table definitions (jobs, incidents, notifications)
- migrate.py: upgrade() runs the Alembic migrations
"""
```

```python
# file: src/sentinel/db/engine.py
"""SQLAlchemy engine for MariaDB."""

from sqlalchemy import create_engine
from sqlalchemy.engine import Engine


def make_engine(url: str) -> Engine:
    # Every session works in UTC: Python and SQL (NOW(6)) then agree on queue times,
    # whatever the host or container time zone is.
    # READ COMMITTED: a read after another session's commit sees that commit, which the
    # queue needs (duplicate-key re-read in enqueue); REPEATABLE READ would not.
    return create_engine(
        url,
        pool_pre_ping=True,
        isolation_level="READ COMMITTED",
        connect_args={"init_command": "SET time_zone = '+00:00'"},
    )
```

An **engine** is SQLAlchemy's door to the database. It keeps a few connections open (a **pool**) and lends
one out whenever code asks. The rest of the program uses it like this:

```python
with engine.begin() as conn:
    conn.execute(...)  # several changes
```

That `with` block is a **transaction**, the most important idea in this chapter. Picture a bank transfer: take
10 from Ann, give 10 to Ben. If the power fails in between, neither must happen. At the end of the block all
changes become real at once (a **commit**); if anything inside fails, all are undone (a **rollback**).

The three settings in `make_engine`:
- `pool_pre_ping=True`: before lending out a connection, check it still works. A database restart then costs
  one quick retry instead of an error.
- `isolation_level="READ COMMITTED"`: when two programs work at the same time, each sees the other's changes as
  soon as they are committed. MariaDB's default is stricter (`REPEATABLE READ`: a transaction keeps seeing the
  world as it was when it started). Chapter 4's queue needs to see a job another program has just added.
- `SET time_zone = '+00:00'`: every connection works in UTC, the world's reference time. Mixing local times is
  a classic source of bugs, and the queue compares times written by Python with times written by the database.

### Step 6: describe the tables
A table can be written as SQL (`CREATE TABLE ...`) or described in Python. We describe it in Python, once, and
let Alembic write the SQL from it.

```python
# file: src/sentinel/db/tables.py
"""Table definitions (SQLAlchemy Core). Source of truth: docs/reference/database-schema.md."""

from sqlalchemy import (
    JSON,
    BigInteger,
    Column,
    Enum,
    ForeignKey,
    Index,
    Integer,
    MetaData,
    String,
    Table,
    Text,
    text,
)
from sqlalchemy.dialects.mysql import DATETIME

metadata = MetaData()

NOW6 = text("CURRENT_TIMESTAMP(6)")

# Keys compare byte for byte: the server default collation ignores case and accents,
# which would treat two different free-form event ids as one and drop the second.
KEY_COLLATION = "utf8mb4_bin"

jobs = Table(
    "jobs",
    metadata,
    Column("id", BigInteger, primary_key=True, autoincrement=True),
    Column("job_type", String(64), nullable=False),
    Column("lane", String(32), nullable=False),
    Column(
        "dedup_key", String(255, collation=KEY_COLLATION), nullable=True, unique=True
    ),
    Column("payload", JSON, nullable=False),
    Column(
        "status",
        Enum("pending", "processing", "done", "dead", name="job_status"),
        nullable=False,
        server_default="pending",
    ),
    Column("attempts", Integer, nullable=False, server_default="0"),
    Column("available_at", DATETIME(fsp=6), nullable=False, server_default=NOW6),
    Column("locked_until", DATETIME(fsp=6), nullable=True),
    Column("last_error", Text, nullable=True),
    Column("created_at", DATETIME(fsp=6), nullable=False, server_default=NOW6),
    Column(
        "updated_at",
        DATETIME(fsp=6),
        nullable=False,
        server_default=text("CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"),
    ),
    Index("ix_jobs_claim", "lane", "status", "available_at"),
)

incidents = Table(
    "incidents",
    metadata,
    Column("id", BigInteger, primary_key=True, autoincrement=True),
    Column("source", String(32), nullable=False),
    Column(
        "source_key", String(255, collation=KEY_COLLATION), nullable=False, unique=True
    ),
    Column(
        "trigger_key", String(255, collation=KEY_COLLATION), nullable=False, index=True
    ),
    Column("severity", String(16), nullable=False),
    Column("subject", String(255), nullable=False),
    Column("title", String(512), nullable=False),
    Column(
        "status",
        Enum("problem", "resolved", name="incident_status"),
        nullable=False,
    ),
    Column("opened_at", DATETIME(fsp=6), nullable=False),
    Column("resolved_at", DATETIME(fsp=6), nullable=True),
    Column("flap_count", Integer, nullable=False, server_default="0"),
    Column("detail", JSON, nullable=False),
    Column("indexed_at", DATETIME(fsp=6), nullable=True),
)

notifications = Table(
    "notifications",
    metadata,
    Column("id", BigInteger, primary_key=True, autoincrement=True),
    Column("incident_id", BigInteger, ForeignKey("incidents.id"), nullable=True),
    Column(
        "kind",
        Enum("problem", "resolved", "digest", name="notification_kind"),
        nullable=False,
    ),
    Column(
        "status",
        Enum("sent", "held", "failed", name="notification_status"),
        nullable=False,
    ),
    Column("sent_at", DATETIME(fsp=6), nullable=True),
    # Unique: a re-run job finds its own row and does not send again.
    Column("job_id", BigInteger, nullable=False, unique=True),
)
```

**What differs from the real file today:**
- The real `notifications` table ends with one more column, `digest_job_id`, and its two-line comment. Chapter 8
  adds it, together with the migration that creates it.
- The real `kind` column also allows `data_day`, the daily summary email of phase 5 (migration `0004`). The
  Mini Sentinel has no such email, so we keep three words here. That also keeps your generated migration equal
  to the real `0001` below.
- The real file has four more tables, from phase 5: `source_batches` (which `data_em` days were seen and
  processed), `em_hourly` and `em_hourly_failures` (hourly counts) and `anomalies`. It imports a few more
  column types for them. They are described in [database-schema.md](../reference/database-schema.md).

Everything else is the real file.

| Table | One row is | Used from |
|---|---|---|
| `jobs` | One piece of work to do | Chapter 4 |
| `incidents` | One problem, from start to end | Chapter 6 |
| `notifications` | One email sent, held back, or failed | Chapter 7 |

Words in the file:
- `metadata` collects every table. Alembic reads it to know what the tables should look like.
- `nullable=False` means the column must always have a value. `server_default` is the value the database fills
  in when the program gives none.
- `DATETIME(fsp=6)` keeps times to the microsecond. The queue sorts jobs by time, and two jobs in the same
  second must still have an order.
- `Enum(...)` allows only the listed words. `JSON` stores structured data (a job's input, an incident's
  details).
- `unique=True` refuses a second row with the same value. That is how chapter 4 refuses a repeated job
  (`dedup_key`) and chapter 7 refuses to send an email twice (`job_id`).
- `index=True` and `Index(...)` build a lookup table so searches on those columns are fast. `ix_jobs_claim`
  serves chapter 4's question "what is the next pending job in this lane?".
- `utf8mb4_bin` is a **collation**: the rule for comparing text. MariaDB normally treats `ABC` and `abc` as
  equal; `_bin` compares byte for byte. The comment says why (see the lessons below).
- `ForeignKey("incidents.id")`: a notification's `incident_id` must be a real incident. It may be empty,
  because chapter 8's digest email covers many incidents at once.

The full meaning of every column is in [reference/database-schema.md](../reference/database-schema.md).

### Step 7: migrations with Alembic
A **migration** is a small script that changes the tables from one version to the next. Each one has a number.
The database keeps a tiny table, `alembic_version`, holding the number of the last one that ran. Running
"upgrade" applies every migration after that number, in order, and nothing else. Run it twice, and the second
time there is nothing to do.

**7a. Create the starter files:**

```bash
uv run alembic init migrations
```

This writes `alembic.ini` (Alembic's settings) and a folder `migrations/` with `env.py`, `script.py.mako`
(the template for new migration files), a `README` and an empty `versions/` folder. Leave `alembic.ini` as
it is. Three of its lines matter:

```ini
script_location = %(here)s/migrations
prepend_sys_path = .
sqlalchemy.url = driver://user:pass@localhost/dbname
```

The last one is a placeholder that is never used: the database address must not be written in a file that Git
saves, so `env.py` takes it from our settings instead.

**7b. Edit `env.py`.** It is the code Alembic runs for every command. Replace the generated file with the
real one:

```python
# file: migrations/env.py
from logging.config import fileConfig

from alembic import context

from sentinel.db.engine import make_engine
from sentinel.db.tables import metadata
from sentinel.settings import get_settings

# this is the Alembic Config object, which provides
# access to the values within the .ini file in use.
config = context.config

# Interpret the config file for Python logging.
# This line sets up loggers basically.
# Skipped when run from code (sentinel migrate, tests), so app logging stays as set.
if config.config_file_name is not None and config.attributes.get(
    "configure_logger", True
):
    fileConfig(config.config_file_name)

# add your model's MetaData object here
# for 'autogenerate' support
# from myapp import mymodel
# target_metadata = mymodel.Base.metadata
target_metadata = metadata


def database_url() -> str:
    """URL passed in by sentinel.db.migrate, else SENTINEL_DB_URL. The ini placeholder is never used."""
    url = config.attributes.get("url")
    return url or get_settings().db_url.get_secret_value()


# other values from the config, defined by the needs of env.py,
# can be acquired:
# my_important_option = config.get_main_option("my_important_option")
# ... etc.


def run_migrations_offline() -> None:
    """Run migrations in 'offline' mode.

    This configures the context with just a URL
    and not an Engine, though an Engine is acceptable
    here as well.  By skipping the Engine creation
    we don't even need a DBAPI to be available.

    Calls to context.execute() here emit the given string to the
    script output.

    """
    url = database_url()
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """Run migrations in 'online' mode.

    In this scenario we need to create an Engine
    and associate a connection with the context.

    """
    connectable = make_engine(database_url())

    with connectable.connect() as connection:
        context.configure(connection=connection, target_metadata=target_metadata)

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

Most of it is Alembic's own text, comments included. The changes from the generated file:
- The three `from sentinel...` imports, and `target_metadata = metadata` instead of `None`. This is how
  Alembic learns what the tables should look like.
- `database_url()`: the address comes from whoever runs the migration (step 8 passes one in), and otherwise
  from `SENTINEL_DB_URL`. Never from `alembic.ini`.
- `run_migrations_online` uses our `make_engine`, so migrations run in UTC like the rest of the program. The
  generated file built its own engine with `engine_from_config` and `pool`; those two imports are gone.
- `fileConfig` (Alembic's own log setup) is skipped when the migration is run from our code, so our JSON logs
  from chapter 2 stay in charge.

Replace the whole file rather than patching it: leftover unused imports would fail `ruff check`.

**7c. Start the database.** Alembic writes the migration by comparing `metadata` with the real database, so the
database must be running:

```bash
docker compose --profile core up -d mariadb
docker compose ps
```

Wait until `docker compose ps` shows the `mariadb` service as `healthy` (up to half a minute on the first
start, while it creates its files).

**7d. Write the first migration:**

```bash
uv run alembic revision --autogenerate --rev-id 0001 -m queue_incidents
uv run ruff check --fix . && uv run ruff format .
```

`--autogenerate` compares and writes the difference as code; on an empty database that is "create all three
tables". `--rev-id 0001` numbers it 0001 instead of a random id, and `-m` names it, so the file is
`migrations/versions/0001_queue_incidents.py`. The second line tidies it: the real project found that
generated files fail ruff's checks, so it runs both commands after every new migration.

**Always read a generated migration before you use it.** Yours should match the real one below, apart from
the `Create Date` and perhaps small differences in import style:

```python
# file: migrations/versions/0001_queue_incidents.py
"""queue_incidents

Revision ID: 0001
Revises:
Create Date: 2026-12-15 03:08:00.182055

"""

from collections.abc import Sequence

import sqlalchemy as sa
from alembic import op
from sqlalchemy.dialects import mysql

# revision identifiers, used by Alembic.
revision: str = "0001"
down_revision: str | Sequence[str] | None = None
branch_labels: str | Sequence[str] | None = None
depends_on: str | Sequence[str] | None = None


def upgrade() -> None:
    """Upgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.create_table(
        "incidents",
        sa.Column("id", sa.BigInteger(), autoincrement=True, nullable=False),
        sa.Column("source", sa.String(length=32), nullable=False),
        sa.Column(
            "source_key", sa.String(length=255, collation="utf8mb4_bin"), nullable=False
        ),
        sa.Column(
            "trigger_key",
            sa.String(length=255, collation="utf8mb4_bin"),
            nullable=False,
        ),
        sa.Column("severity", sa.String(length=16), nullable=False),
        sa.Column("subject", sa.String(length=255), nullable=False),
        sa.Column("title", sa.String(length=512), nullable=False),
        sa.Column(
            "status",
            sa.Enum("problem", "resolved", name="incident_status"),
            nullable=False,
        ),
        sa.Column("opened_at", mysql.DATETIME(fsp=6), nullable=False),
        sa.Column("resolved_at", mysql.DATETIME(fsp=6), nullable=True),
        sa.Column("flap_count", sa.Integer(), server_default="0", nullable=False),
        sa.Column("detail", sa.JSON(), nullable=False),
        sa.Column("indexed_at", mysql.DATETIME(fsp=6), nullable=True),
        sa.PrimaryKeyConstraint("id"),
        sa.UniqueConstraint("source_key"),
    )
    op.create_index(
        op.f("ix_incidents_trigger_key"), "incidents", ["trigger_key"], unique=False
    )
    op.create_table(
        "jobs",
        sa.Column("id", sa.BigInteger(), autoincrement=True, nullable=False),
        sa.Column("job_type", sa.String(length=64), nullable=False),
        sa.Column("lane", sa.String(length=32), nullable=False),
        sa.Column(
            "dedup_key", sa.String(length=255, collation="utf8mb4_bin"), nullable=True
        ),
        sa.Column("payload", sa.JSON(), nullable=False),
        sa.Column(
            "status",
            sa.Enum("pending", "processing", "done", "dead", name="job_status"),
            server_default="pending",
            nullable=False,
        ),
        sa.Column("attempts", sa.Integer(), server_default="0", nullable=False),
        sa.Column(
            "available_at",
            mysql.DATETIME(fsp=6),
            server_default=sa.text("CURRENT_TIMESTAMP(6)"),
            nullable=False,
        ),
        sa.Column("locked_until", mysql.DATETIME(fsp=6), nullable=True),
        sa.Column("last_error", sa.Text(), nullable=True),
        sa.Column(
            "created_at",
            mysql.DATETIME(fsp=6),
            server_default=sa.text("CURRENT_TIMESTAMP(6)"),
            nullable=False,
        ),
        sa.Column(
            "updated_at",
            mysql.DATETIME(fsp=6),
            server_default=sa.text(
                "CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)"
            ),
            nullable=False,
        ),
        sa.PrimaryKeyConstraint("id"),
        sa.UniqueConstraint("dedup_key"),
    )
    op.create_index(
        "ix_jobs_claim", "jobs", ["lane", "status", "available_at"], unique=False
    )
    op.create_table(
        "notifications",
        sa.Column("id", sa.BigInteger(), autoincrement=True, nullable=False),
        sa.Column("incident_id", sa.BigInteger(), nullable=True),
        sa.Column(
            "kind",
            sa.Enum("problem", "resolved", "digest", name="notification_kind"),
            nullable=False,
        ),
        sa.Column(
            "status",
            sa.Enum("sent", "held", "failed", name="notification_status"),
            nullable=False,
        ),
        sa.Column("sent_at", mysql.DATETIME(fsp=6), nullable=True),
        sa.Column("job_id", sa.BigInteger(), nullable=False),
        sa.ForeignKeyConstraint(
            ["incident_id"],
            ["incidents.id"],
        ),
        sa.PrimaryKeyConstraint("id"),
        sa.UniqueConstraint("job_id"),
    )
    # ### end Alembic commands ###


def downgrade() -> None:
    """Downgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_table("notifications")
    op.drop_index("ix_jobs_claim", table_name="jobs")
    op.drop_table("jobs")
    op.drop_index(op.f("ix_incidents_trigger_key"), table_name="incidents")
    op.drop_table("incidents")
    # ### end Alembic commands ###
```

How to read it:
- `revision = "0001"` is this migration's number; `down_revision = None` says it comes first. Chapter 8's
  migration says `down_revision = "0001"`, and that chain is how Alembic knows the order.
- `upgrade()` makes the change; `downgrade()` undoes it. Each `op.create_table` is one table, each
  `op.create_index` one lookup table.
- Compare it with `tables.py`: every column is there, in SQL terms. If something is missing or wrong, fix
  `tables.py`, delete the file and generate it again. Once a migration has run anywhere that matters, never
  edit it: write a new one instead.

### Step 8: run migrations from our own command
Typing `alembic upgrade head` works on your computer, but the container should not need to know about Alembic.
A small module runs it from code:

```python
# file: src/sentinel/db/migrate.py
"""Run Alembic migrations from code (used by `sentinel migrate` and the tests)."""

from pathlib import Path

from alembic import command
from alembic.config import Config

# src/sentinel/db/migrate.py -> project root (the package is installed editable).
ROOT = Path(__file__).resolve().parents[3]


def alembic_config(url: str | None = None) -> Config:
    cfg = Config(str(ROOT / "alembic.ini"))
    cfg.set_main_option("script_location", str(ROOT / "migrations"))
    # Passed as an attribute, not an ini option, so passwords need no escaping.
    cfg.attributes["url"] = url
    cfg.attributes["configure_logger"] = False
    return cfg


def upgrade(url: str | None = None) -> None:
    """Apply all migrations. Without a URL, the database comes from settings."""
    command.upgrade(alembic_config(url), "head")
```

- `ROOT` walks up three folders from this file (`db`, `sentinel`, `src`) to the project folder. That works
  because uv installs the package **editable**: Python runs the files where they are, not a copy. It is also
  why the Dockerfile copies the whole project.
- `cfg.attributes` passes values to `env.py` directly: the address (`url`, read by `database_url()`) and
  "leave logging alone" (`configure_logger`).
- `"head"` means "the newest migration".
- The tests (step 9) call `upgrade(url)` with a test database's address; `sentinel migrate` calls `upgrade()`
  with none, so the address comes from settings.

Add the command:

```python
# add to: src/sentinel/cli.py (at the end)
@app.command()
def migrate() -> None:
    """Apply database migrations (alembic upgrade head) to SENTINEL_DB_URL."""
    from sentinel.db.migrate import upgrade
    from sentinel.log import configure_logging

    configure_logging()
    upgrade()
```

The imports are inside the function, so `sentinel --help` stays fast and does not need a database library to
start. Every command from now on begins with `configure_logging()`.

### Step 9: tests against a real database
Unit tests (chapter 2) need nothing running. **Integration tests** check our code together with the real
database. They must never touch your real data, so they get their own database, `sentinel_test`, created fresh
for every test.

Replace the placeholder from chapter 2 with the real file:

```python
# file: tests/conftest.py
"""Shared fixtures. Integration tests need the compose mariadb service and
SENTINEL_TEST_ADMIN_URL (a MariaDB admin URL, kept in .env)."""

import os
from collections.abc import Iterator
from pathlib import Path

import pytest
import sqlalchemy
from dotenv import dotenv_values
from sqlalchemy import text
from sqlalchemy.engine import Engine

ROOT = Path(__file__).resolve().parent.parent
TEST_DB = "sentinel_test"


def _admin_url() -> str | None:
    return os.environ.get("SENTINEL_TEST_ADMIN_URL") or dotenv_values(
        ROOT / ".env"
    ).get("SENTINEL_TEST_ADMIN_URL")


@pytest.fixture
def engine() -> Iterator[Engine]:
    """A freshly migrated, empty sentinel_test database."""
    url = _admin_url()
    if not url:
        pytest.skip(
            "SENTINEL_TEST_ADMIN_URL is not set (MariaDB admin URL in .env); "
            "start compose mariadb and set it to run integration tests"
        )
    from sentinel.db.engine import make_engine
    from sentinel.db.migrate import upgrade

    admin = sqlalchemy.create_engine(url)
    with admin.begin() as conn:
        conn.execute(text(f"DROP DATABASE IF EXISTS {TEST_DB}"))
        conn.execute(text(f"CREATE DATABASE {TEST_DB}"))
    admin.dispose()

    test_url = sqlalchemy.make_url(url).set(database=TEST_DB)
    upgrade(test_url.render_as_string(hide_password=False))
    eng = make_engine(test_url.render_as_string(hide_password=False))
    yield eng
    eng.dispose()
```

- A test that names `engine` as an argument gets this fixture. Everything before `yield` runs before the test,
  everything after it runs afterwards.
- It reads the admin address from the environment or from `.env` (with `dotenv_values`, from the
  `python-dotenv` package that came with `pydantic-settings`).
- It drops and creates `sentinel_test`, runs **the real migrations** on it, and hands the test an engine made
  by our own `make_engine`. So every integration test also proves the migrations work.
- With no admin address, the test is **skipped**, not failed. A skipped test proves nothing: if pytest reports
  "skipped", check `SENTINEL_TEST_ADMIN_URL` before you believe the result.

The first integration test file checks what the migration built:

```python
# file: tests/integration/test_migration.py
"""Migration 0001 creates the tables, indexes and column types (needs MariaDB)."""

import sqlalchemy


def test_migration_creates_tables(engine):
    names = set(sqlalchemy.inspect(engine).get_table_names())
    assert {"jobs", "incidents", "notifications"} <= names


def test_jobs_claim_index_exists(engine):
    idx = {
        tuple(i["column_names"]) for i in sqlalchemy.inspect(engine).get_indexes("jobs")
    }
    assert ("lane", "status", "available_at") in idx


def test_times_keep_microseconds(engine):
    """DATETIME(6), not DATETIME: queue ordering and lock times need sub-second precision."""
    with engine.connect() as conn:
        rows = conn.execute(
            sqlalchemy.text(
                "SELECT table_name, column_name, datetime_precision FROM information_schema.columns "
                'WHERE table_schema = DATABASE() AND data_type = "datetime"'
            )
        ).all()
    assert rows and all(r[2] == 6 for r in rows), rows


def test_notification_job_id_is_unique(engine):
    uniques = {
        tuple(i["column_names"])
        for i in sqlalchemy.inspect(engine).get_indexes("notifications")
        if i["unique"]
    }
    assert ("job_id",) in uniques


def test_session_time_zone_is_utc(engine):
    with engine.connect() as conn:
        assert (
            conn.execute(sqlalchemy.text("SELECT @@session.time_zone")).scalar()
            == "+00:00"
        )
```

`sqlalchemy.inspect(engine)` asks the database what it really has, so these tests check the result, not our
intentions.

## Check it works
The database is already running from step 7c. Create the tables from your computer:

```bash
uv run sentinel migrate
```

You should see a few JSON log lines from Alembic, one of them with
`"message": "Running upgrade  -> 0001, queue_incidents"` (*unverified* wording). Run it again: no "Running
upgrade" line this time, and nothing breaks. "Safe to run twice" is a habit you will see in every chapter.

Now the same from inside a container, the way a server would do it:

```bash
docker compose --profile tools build app
docker compose --profile tools run --rm app migrate
```

`run --rm app migrate` starts a throwaway `app` container, runs `sentinel migrate` in it (remember the
`ENTRYPOINT`), and deletes the container afterwards. It connects to `mariadb` by name, using the address from
`compose.yaml`. The tables exist already, so again there is nothing to do.

A small helper to look inside the database. Paste it into your terminal (again whenever you open a new one):

```bash
db() { docker compose exec mariadb sh -c 'exec mariadb -t -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE" -e "$1"' sh "$1"; }
db "SHOW TABLES"
db "SELECT * FROM alembic_version"
```

You should see four tables (`alembic_version`, `incidents`, `jobs`, `notifications`), and the version
`0001`. The helper runs MariaDB's own client inside the container, which already knows the passwords from its
environment, so they never appear on your screen. Prove that the data survives a restart:

```bash
docker compose --profile core down && docker compose --profile core up -d mariadb
sleep 15; db "SHOW TABLES"
```

Careful: `docker compose down -v` also deletes the volumes, **and with them all data**.

Now the four checks:

```bash
uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
```

pytest should report 11 passed: 6 from chapter 2 and 5 integration tests (*unverified*). If it says
"5 skipped", the tests could not find `SENTINEL_TEST_ADMIN_URL`. When you are done for the day,
`docker compose --profile core stop` stops the database without deleting anything.

Save your work:

```bash
git status            # .env must NOT be in this list
git add -A
git commit -m "feat: database tables and first migration"
```

## Lessons from the real build
- **Case matters in keys.** In phase 1, two different events whose ids differed only in upper and lower case
  were treated as one, and the second was dropped as a repeat. The fix (code commit `f516c11`) was
  `utf8mb4_bin` on every key column, which is why you see it above.
- **Change a migration only before anyone has run it.** That fix changed migration 0001 itself, which is
  normally forbidden. It was allowed because 0001 was "not yet merged or deployed". Later changes went into
  new files: chapter 8's column became migration 0002. Phase 5 added two more: `0003` closes the open
  incidents of the removed ClickHouse checks (nothing could ever resolve them), and `0004` creates the
  phase 5 tables and adds `data_day` to `notification.kind`.
- **The default isolation level was wrong for the queue.** MariaDB starts sessions at `REPEATABLE READ`. The
  phase 1 review found that a repeated event racing another program's commit could not see that commit; the
  fix was `READ COMMITTED` in `make_engine` (code commit `13674b6`, and
  [D10](../decisions/d10-mariadb-queue.md)).
- **Generated code still gets checked.** Migrations written by Alembic fail ruff's default checks, so every new
  migration is followed by `ruff check --fix` and `ruff format` ([CLAUDE.md](../../CLAUDE.md) section 5).

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `Dockerfile`, `.dockerignore` | Same paths, same content |
| `compose.yaml` | Same path. Later chapters add the services; the real file ends up with all of them |
| `compose.dev.yaml` | Same path; publishes `0.0.0.0:3306` instead of `127.0.0.1:3306` |
| `src/sentinel/db/engine.py`, `migrate.py`, `__init__.py` | Same paths, same code |
| `src/sentinel/db/tables.py` | Same path, plus `notifications.digest_job_id` (chapter 8), the `data_day` word and the four phase 5 tables |
| `alembic.ini`, `migrations/env.py`, `migrations/versions/0001_queue_incidents.py` | Same paths; `0002_notification_digest_job.py` comes in chapter 8. The real folder also has `0003_close_clickhouse_incidents.py` and `0004_data_em_anomalies.py` (phase 5), so the list is `0001` to `0004` |
| `tests/conftest.py` | Same path, same code |
| `tests/integration/test_migration.py` | Same path. The five tests above are the real ones; the real file also has three for phase 5: `test_0003_closes_open_clickhouse_incidents`, `test_0004_creates_phase5_tables` and `test_0004_downgrade_drops_phase5_tables` |
| The tables | [reference/database-schema.md](../reference/database-schema.md) has every real column |
| Containers and ports | [architecture/topology.md](../architecture/topology.md) |

Next: [chapter 4, the job queue](04-job-queue.md).
