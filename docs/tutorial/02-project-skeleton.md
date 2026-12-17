---
components: [src/sentinel/cli.py, src/sentinel/settings.py]
---
# Chapter 2: The project skeleton

**You will:** create the project, give it a command line, and store passwords safely.
**Before this:** [chapter 1](01-big-picture-and-tools.md).

## The problem
Beginners often start with one file, `main.py`, and type the database password into it. Three things go wrong:
1. The file grows until nobody can find anything.
2. The password gets saved in Git. Git remembers everything, so deleting the line later does **not** remove it.
3. A colleague installs a newer version of a dependency and the program breaks only for them.

We fix all three now, while the project is still empty and it is cheap.

## The options
| Question | Options | We use |
|---|---|---|
| How many programs? | One repo per service / **one package with several commands** | One package. Receiver, worker and the rest share code |
| Who manages Python? | System Python with `pip` / Poetry / **uv** | uv |
| Where do settings live? | In the code / a config file in Git / **environment variables** | Environment variables, kept in a file named `.env` that Git ignores |

An **environment variable** is a named value handed to a program when it starts. The code says "I need a
database password"; the computer it runs on supplies it.

## Why this one
- **The project recorded:** one package was the user's decision, because one setup works everywhere
  ([D12](../decisions/d12-docker-compose-single-package.md)). Config files are only changed by the tool that
  owns them ([D13](../decisions/d13-uv-generated-config.md)). You never edit `uv.lock` by hand.
- **In general:** the same image can run on your laptop and in production; only `.env` differs.

## Build it
### Step 1: create the project
```bash
mkdir mini-sentinel && cd mini-sentinel
uv init --package --name sentinel --python 3.14 .
git init -b main
```

`uv init` creates `pyproject.toml` (the project's name and dependencies), a pinned Python version, and
`src/sentinel/`. If Git says the repository already exists, that is fine: uv may have made it.

### Step 2: add dependencies
```bash
uv add pydantic-settings typer
uv add --dev pytest ruff mypy
```

`pydantic-settings` reads and checks settings; `typer` makes command-line programs. The `--dev` ones are only
for you while building: `pytest` runs tests, `ruff` tidies code and finds mistakes, `mypy` checks that the
types fit together.

### Step 3: make the folders
Each folder is one area of responsibility. The empty `__init__.py` files tell Python "this is part of the package".

```bash
mkdir -p src/sentinel/{db,queue,receiver,incidents,handlers,notify,worker,rules,scheduler,sources}
mkdir -p src/sentinel/{embeddings,vectorstore,llm,chatbot,web/static} tests config/rules
for d in src/sentinel/*/; do touch "$d/__init__.py"; done
```

### Step 4: settings
```python
# file: src/sentinel/settings.py
from functools import lru_cache

from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Every setting comes from an environment variable named SENTINEL_<NAME>."""

    model_config = SettingsConfigDict(env_prefix="SENTINEL_")

    # Database (chapter 3)
    db_host: str = "mariadb"
    db_port: int = 3306
    db_name: str = "sentinel"
    db_user: str = "sentinel"
    db_password: SecretStr

    # Receiver (chapter 5)
    webhook_token: SecretStr = Field(min_length=16)


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

Reading it line by line:
- `db_port: int = 3306` means "a whole number; use 3306 if nobody says otherwise".
- `db_password` has no default. If it is missing, the program refuses to start and says so, which beats failing
  an hour later.
- `SecretStr` prints as `**********`, so a password cannot slip into a log by accident.
- `@lru_cache` reads the settings once and reuses them.

### Step 5: the command line
```python
# file: src/sentinel/cli.py
import typer

from sentinel.settings import get_settings

app = typer.Typer()


@app.callback()
def root() -> None:
    """Mini Sentinel: warns about problems and explains them."""


@app.command()
def settings() -> None:
    """Show the current settings, with secrets hidden."""
    typer.echo(get_settings().model_dump_json(indent=2))
```

```python
# file: src/sentinel/__init__.py
def main() -> None:
    from sentinel.cli import app

    app()
```

`uv init` already connected the command `sentinel` to that `main()` function. Each later chapter adds one
command to `cli.py`.

### Step 6: the secrets file
```bash
cat > .env <<EOF_ENV
MARIADB_ROOT_PASSWORD=$(openssl rand -hex 16)
SENTINEL_DB_PASSWORD=$(openssl rand -hex 16)
SENTINEL_WEBHOOK_TOKEN=$(openssl rand -hex 16)
EOF_ENV
chmod 600 .env
printf '%s\n' .venv/ .env __pycache__/ .pytest_cache/ .mypy_cache/ .ruff_cache/ models/ >> .gitignore
```

`openssl rand -hex 16` makes a random 32-character password. `chmod 600` means only you can read the file.

Others still need to know *which* settings exist, so keep an example with placeholders. This one **is** saved
in Git:

```bash
cat > .env.example <<'EOF_ENV'
MARIADB_ROOT_PASSWORD=<random>
SENTINEL_DB_PASSWORD=<random>
SENTINEL_WEBHOOK_TOKEN=<random, at least 16 characters>
EOF_ENV
```

### Step 7: your first test
A **test** is a small program that checks your program. You run all of them after every change, so you find out
in seconds when something old breaks.

```python
# file: tests/test_settings.py
import pytest
from pydantic import ValidationError

from sentinel.settings import Settings


def test_short_token_is_refused():
    with pytest.raises(ValidationError):
        Settings(db_password="x", webhook_token="short")


def test_secrets_are_hidden():
    settings = Settings(db_password="hunter2", webhook_token="a" * 16)
    assert "hunter2" not in settings.model_dump_json()
```

## Check it works
```bash
uv run --env-file .env sentinel settings
```

You should see the settings with `**********` for both secrets. Now the four checks, which you will run at the
end of every chapter:

```bash
uv run ruff format . && uv run ruff check . && uv run mypy src && uv run pytest
```

All good? Save your work. A **commit** is a named snapshot:

```bash
git status            # .env must NOT be in this list
git add -A
git commit -m "chore: project skeleton with settings"
```

## Lessons from the real build
- **A hidden failure.** One commit went in with a failing test, because the test output was piped through
  `tail`, which hid the failure from the shell. Since then `set -o pipefail` comes first whenever output is piped.
- **Weak tokens are refused at startup.** The real receiver also insists on at least 16 characters.
- **Generate the example file.** The real `.env.example` is written by `sentinel settings --example`, so it
  cannot fall behind the code.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/settings.py`, `cli.py` | Same paths. `src/sentinel/log.py` adds a logger that hides secret fields |
| `pyproject.toml`, `uv.lock` | Same paths |
| The four checks | [CLAUDE.md](../../CLAUDE.md) section 5, [coding standards](../development/coding-standards.md) |

Next: [chapter 3, Docker and the database](03-docker-and-database.md).
