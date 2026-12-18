---
components: [pyproject.toml, src/sentinel/__init__.py, src/sentinel/cli.py, src/sentinel/settings.py, src/sentinel/log.py, tests/helpers.py, tests/unit/test_settings.py, tests/unit/test_log.py, .env.example]
---
# Chapter 2: The project skeleton

**You will:** create the project, give it a command line, store passwords safely, and write logs that never
show a password.
**Before this:** [chapter 1](01-big-picture-and-tools.md).

## The problem
Beginners often start with one file, `main.py`, and type the database password into it. Three things go wrong:
1. The file grows until nobody can find anything.
2. The password gets saved in Git. Git remembers everything, so deleting the line later does **not** remove it.
3. A colleague installs a newer version of a dependency and the program breaks only for them.

A fourth one comes later, at 3 a.m.: the program writes a log line while it works, and the log line contains
the password, because someone printed "all the settings" to debug a problem.

We fix all four now, while the project is still empty and it is cheap.

## The options
| Question | Options | We use |
|---|---|---|
| How many programs? | One repo per service / **one package with several commands** | One package. Receiver, worker and the rest share code |
| Who manages Python? | System Python with `pip` / Poetry / **uv** | uv |
| Where do settings live? | In the code / a config file in Git / **environment variables** | Environment variables, kept in a file named `.env` that Git ignores |
| What do logs look like? | Free text / **one JSON object per line** | JSON lines, with secret fields replaced by `***` |

An **environment variable** is a named value handed to a program when it starts. The code says "I need a
database address"; the computer it runs on supplies it.

## Why this one
- **The project recorded:** one package was the user's decision, because one setup works everywhere
  ([D12](../decisions/d12-docker-compose-single-package.md)). Config files are only made and changed by the
  tool that owns them ([D13](../decisions/d13-uv-generated-config.md)). You never edit `uv.lock` or the
  dependency lists in `pyproject.toml` by hand, and the project has no hand-written `[tool.*]` sections:
  ruff, mypy and pytest run on their default settings.
- **In general:** the same image can run on your laptop and in production; only `.env` differs. JSON log lines
  are easy for a program to search, and a log line built from named fields can be checked field by field for
  secrets.

## Build it
### Step 1: create the project
```bash
mkdir mini-sentinel && cd mini-sentinel
git init -b main
uv init --package --name sentinel --python 3.14 .
uv python pin 3.14
```

`git init -b main` starts a Git repository whose first branch is called `main`. `uv init` then creates:

| File | What it is |
|---|---|
| `pyproject.toml` | The project's name, Python version, dependencies and the `sentinel` command |
| `.python-version` | One line, `3.14`: the Python version uv uses here |
| `README.md` | Empty for now |
| `src/sentinel/__init__.py` | The package, with a `main()` that prints a greeting |
| `.gitignore` | Files Git should not record (Python's temporary files, `.venv`). uv writes it when it creates the Git repository itself; it may skip it when, as here, the repository already exists (*unverified*). Step 7 adds what the project needs either way |

`--package` makes it an installable package with a **build backend**: the tool that turns your folder into
something Python can install. uv picks its own, `uv_build`. `uv python pin 3.14` writes `.python-version`
again; it is harmless if `uv init` already did.

### Step 2: add dependencies
```bash
uv add pydantic-settings typer
uv add --dev pytest ruff mypy
```

`pydantic-settings` reads and checks settings; `typer` makes command-line programs. The `--dev` ones are only
for you while building: `pytest` runs tests, `ruff` tidies code and finds mistakes, `mypy` checks that the
types fit together. The real project added the database libraries at the same time; we add them in chapter 3,
where they are used.

Look at `pyproject.toml` now. Do not edit it: `uv add` and `uv remove` do that. Yours will look like this,
with newer version numbers:

```toml
[project]
name = "sentinel"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.14"
dependencies = [
    "pydantic-settings>=2.16.4",
    "typer>=0.29.3",
]

[project.scripts]
sentinel = "sentinel:main"

[build-system]
requires = ["uv_build>=0.13.15,<0.14.0"]
build-backend = "uv_build"

[dependency-groups]
dev = [
    "mypy>=2.4.1",
    "pytest>=9.2.0",
    "ruff>=0.17.7",
]
```

- `[project.scripts]` says: the command `sentinel` runs the function `main` in the package `sentinel`.
- `uv_build>=0.13.15,<0.14.0` follows the uv you installed. With a newer uv it names a newer range.
- `uv.lock` (also new) records the exact version of every dependency and of their dependencies, so your
  colleague gets the same ones.

### Step 3: make the folders
Each folder is one area of responsibility. The empty `__init__.py` files tell Python "this is part of the
package". In the real project each one holds a one-line description instead of nothing.

```bash
mkdir -p src/sentinel/{db,queue,receiver,incidents,handlers,notify,worker,rules,scheduler,sources}
mkdir -p src/sentinel/{embeddings,vectorstore,llm,chatbot,web/static} config/rules
mkdir -p tests/unit tests/integration tests/fixtures
for d in src/sentinel/*/; do touch "$d/__init__.py"; done
touch tests/__init__.py
```

`rules` and `config/rules` are for chapter 10's small checks. The real project has since replaced them with an
`anomaly/` folder (phase 5, which chapter 10 explains but does not build) and added `agent/` (phase 6, chapter 16).

The tests are split the way the real project splits them. `tests/unit/` holds tests that need nothing running;
`tests/integration/` holds tests that need the database (from chapter 3). Only `tests/` itself gets an
`__init__.py`, as in the real repository.

### Step 4: settings
```python
# file: src/sentinel/settings.py
"""All configuration, read from SENTINEL_* environment variables (and .env)."""

from functools import lru_cache

from pydantic import SecretStr, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict

ENV_PREFIX = "SENTINEL_"
MIN_TOKEN_CHARS = 16


class Settings(BaseSettings):
    # .env also holds MARIADB_* and test-only variables, so unknown keys are ignored.
    model_config = SettingsConfigDict(
        env_prefix=ENV_PREFIX, env_file=".env", extra="ignore"
    )

    db_url: SecretStr
    zabbix_token: SecretStr
    events_token: SecretStr

    @field_validator("zabbix_token", "events_token")
    @classmethod
    def _token_long_enough(cls, value: SecretStr | None) -> SecretStr | None:
        # An empty token would let a request with no header in.
        if value is not None and len(value.get_secret_value()) < MIN_TOKEN_CHARS:
            raise ValueError(f"must be at least {MIN_TOKEN_CHARS} characters")
        return value


@lru_cache
def get_settings() -> Settings:
    # Required fields come from the environment; mypy cannot see that without the
    # pydantic plugin, which would need a hand-written [tool.mypy] section (D13).
    return Settings()  # type: ignore[call-arg]


def _is_secret(annotation: object) -> bool:
    return "SecretStr" in str(annotation)


def example_env() -> str:
    """One line per setting. Secrets are placeholders; unset optionals are commented."""
    lines = []
    for name, field in Settings.model_fields.items():
        key = f"{ENV_PREFIX}{name.upper()}"
        if field.is_required():
            lines.append(f"{key}=<secret>")
        elif field.default is None:
            value = "<secret>" if _is_secret(field.annotation) else ""
            lines.append(f"# {key}={value}")
        elif isinstance(field.default, bool):
            lines.append(f"{key}={str(field.default).lower()}")
        else:
            lines.append(f"{key}={field.default}")
    return "\n".join(lines) + "\n"
```

Reading it piece by piece:
- **Three settings, all required.** `db_url` is the database address (chapter 3). `zabbix_token` and
  `events_token` are the passwords other programs must send to our receiver (chapter 5): one for Zabbix, one
  for everything else. None has a default, so if one is missing the program refuses to start and names it.
  That beats failing an hour later.
- **`SecretStr`** prints as `**********`, so a password cannot slip into a log or an error message by accident.
  To get the real value you must ask for it on purpose with `.get_secret_value()`.
- **`model_config`**: every setting is read from a variable named `SENTINEL_` plus the name in capitals, so
  `db_url` comes from `SENTINEL_DB_URL`. `env_file=".env"` also reads the file `.env` in the current folder.
  `extra="ignore"` matters because `.env` will also hold variables for other programs (the database's own
  passwords in chapter 3); without it, those would be refused as unknown settings.
- **`_token_long_enough`** is a **validator**: a check that runs when the settings are read. A token shorter
  than 16 characters is refused at startup, and so is an empty one, which matters more: an empty token would
  match a request that sends no token at all.
- **`@lru_cache`** reads the settings once and reuses them.
- **`# type: ignore[call-arg]`**: mypy sees `Settings()` called without the three required values and would
  complain. They come from the environment, which mypy cannot know. The comment says why the project chose to
  silence it instead of configuring a mypy plugin.
- **`example_env()`** writes one line per setting for the example file: `<secret>` for required ones,
  commented-out lines for optional ones, and the default for the rest. You will use it in step 7.

Every later chapter that needs a new setting adds it inside the class, after the last field. By chapter 14 the
class has 40 settings. The real file's validator also checks `web_token` (chapter 14 adds it to the
list); it is left out here because a validator for a field that does not exist yet is an error.

The real file has grown past that: it now has 64 settings, because phase 5 added ClickHouse, batch and anomaly
settings and phase 6 added the data agent's. Chapters 10, 11 and 16 say which of them they use.

### Step 5: the command line
```python
# file: src/sentinel/cli.py
"""Command-line entry point: `sentinel <command>`."""

import typer

from sentinel.settings import example_env

app = typer.Typer(no_args_is_help=True, add_completion=False)


@app.callback()
def _root() -> None:
    """Sentinel Agent."""


@app.command()
def settings(example: bool = typer.Option(False, "--example")) -> None:
    """Show settings. --example prints a .env template with no real values."""
    if example:
        typer.echo(example_env(), nl=False)
```

```python
# file: src/sentinel/__init__.py
"""Sentinel Agent."""


def main() -> None:
    from sentinel.cli import app

    app()
```

- `no_args_is_help=True`: typing just `sentinel` shows the list of commands instead of doing nothing.
- `add_completion=False` leaves out Typer's shell-completion commands, which we do not need.
- `@app.callback()` with `_root` makes Typer treat `sentinel` as a program with sub-commands, even while there
  is only one.
- `sentinel settings` only does something with `--example`. Despite its description, it never prints the
  real settings: that would put secrets on the screen.
- `main()` replaces the greeting `uv init` wrote. It imports the CLI only when called, so importing the package
  stays cheap.

Each later chapter adds one command to `cli.py`: `migrate` (chapter 3), `receiver` (5), `worker` (6),
`scheduler` (10), `index-missing` (11) and `web` (14). The real file also has `prune-insights` (chapter 11
mentions it) and `agent-eval`, which runs the data agent's test questions; this tutorial does not build
`agent-eval`.

### Step 6: logs that hide secrets
Every command from chapter 3 on writes a log: a running diary of what the program did. We set up the format
once, now.

```python
# file: src/sentinel/log.py
"""JSON-lines logging that never prints secrets."""

import json
import logging
import sys
from typing import Any

from pydantic import SecretStr

SECRET_WORDS = ("token", "password", "secret")
MASK = "***"

# Attributes every LogRecord has; anything else came from `extra=`.
_STANDARD = set(vars(logging.makeLogRecord({}))) | {"message", "asctime", "taskName"}


def _clean(key: str, value: Any) -> Any:
    if isinstance(value, SecretStr):
        return MASK
    if any(word in key.lower() for word in SECRET_WORDS):
        return MASK
    return value


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        out: dict[str, Any] = {
            "time": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        for key, value in vars(record).items():
            if key not in _STANDARD:
                out[key] = _clean(key, value)
        if record.exc_info:
            out["exc"] = self.formatException(record.exc_info)
        return json.dumps(out, default=str)


def configure_logging(level: str = "INFO") -> None:
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(JsonFormatter())
    root = logging.getLogger()
    root.handlers[:] = [handler]
    root.setLevel(level)
```

- Python's `logging` module lets code attach named fields to a log line:
  `log.info("job done", extra={"job_id": 7})`. `JsonFormatter` turns each line into one JSON object:
  `{"time": ..., "level": "INFO", "logger": ..., "message": "job done", "job_id": 7}`.
- `_STANDARD` is the list of fields every log line has anyway. Anything else came from `extra=`, and only
  those fields are checked.
- `_clean` hides a field in two cases: its value is a `SecretStr`, or its name contains `token`, `password`
  or `secret`. Two rules, because either one alone can miss.
- `configure_logging()` sends all logs to the screen (standard output) in this format. Containers collect
  standard output, so `docker compose logs` will show these lines.

### Step 7: the secrets file
```bash
cat > .env <<EOF_ENV
SENTINEL_ZABBIX_TOKEN=$(openssl rand -hex 16)
SENTINEL_EVENTS_TOKEN=$(openssl rand -hex 16)
EOF_ENV
chmod 600 .env
printf '%s\n' __pycache__/ .venv/ .env .pytest_cache/ .mypy_cache/ .ruff_cache/ >> .gitignore
```

`openssl rand -hex 16` makes a random 32-character password. `chmod 600` means only you can read the file. The
`printf` line adds `.env`, Python's `__pycache__` folders and the tools' scratch folders to the list Git
ignores, the same lines the real project's `.gitignore` has. `SENTINEL_DB_URL` is still missing on purpose: chapter 3 adds it, together with the database.

Others still need to know *which* settings exist, so the project keeps an example file with placeholders.
This one **is** saved in Git. Do not write it by hand; let the code write it, so it can never fall behind:

```bash
uv run sentinel settings --example > .env.example
cat .env.example
```

```text
SENTINEL_DB_URL=<secret>
SENTINEL_ZABBIX_TOKEN=<secret>
SENTINEL_EVENTS_TOKEN=<secret>
```

Run the first line again whenever a chapter adds a setting.

### Step 8: your first tests
A **test** is a small program that checks your program. You run all of them after every change, so you find out
in seconds when something old breaks.

First, a helper that builds settings for tests without reading your `.env`, so a test never depends on what
happens to be on your computer:

```python
# file: tests/helpers.py
"""Shared test helpers: settings without .env, a handler context, payload builders."""

from typing import Any

from sentinel.settings import Settings


def make_settings(**over: Any) -> Settings:
    base: dict[str, Any] = {
        "db_url": "mysql+pymysql://unused@127.0.0.1:1/unused",
        "zabbix_token": "zabbix-test-token",
        "events_token": "events-test-token",
        "mail_from": "sentinel@example.test",
        "mail_to": "ops@example.test,oncall@example.test",
        "smtp_host": "smtp.example.test",
    }
    return Settings(_env_file=None, **{**base, **over})  # type: ignore[call-arg]
```

- `_env_file=None` tells pydantic-settings not to read `.env`.
- `**over` lets a test change one value: `make_settings(zabbix_token="short")`.
- The three mail values are for chapter 7. Until then `Settings` has no such fields, and `extra="ignore"` drops
  them quietly. They are here so that this function never has to change.
- The real file also has a fake mailer, a handler context and builders for test events. Chapters 6 and 7 add
  them, which is why the description at the top already mentions them. It has two more classes, `FakeClickHouse`
  and `FakeClickHouseResult`, from phase 5, when the test ClickHouse was removed (chapter 7 names them).

Now the tests themselves. This is the real settings test file, minus what needs later chapters:

```python
# file: tests/unit/test_settings.py
"""Settings defaults and the generated .env.example (no services needed)."""

from sentinel.settings import Settings, example_env


def test_example_env_lists_every_field_without_values():
    text = example_env()
    for name in Settings.model_fields:
        assert f"SENTINEL_{name.upper()}=" in text
    assert "SENTINEL_ZABBIX_TOKEN=<secret>" in text


def test_example_env_parses_back_into_settings(tmp_path, monkeypatch):
    """A .env copied from .env.example, with secrets filled in, must load."""
    env = tmp_path / ".env"
    env.write_text(example_env().replace("<secret>", "s" * 16))
    s = Settings(_env_file=env)
    assert s.zabbix_token.get_secret_value() == "s" * 16


def test_short_token_rejected():
    import pytest
    from pydantic import ValidationError

    from tests.helpers import make_settings

    with pytest.raises(ValidationError, match="zabbix_token"):
        make_settings(zabbix_token="")
    with pytest.raises(ValidationError, match="events_token"):
        make_settings(events_token="short")
```

What was cut, and why:
- The real file starts with `test_defaults_match_spec`, which checks the defaults of retry and storm settings
  (chapters 4 and 8). It also ends with `test_bad_min_severity_rejected` (chapter 7).
- In `test_example_env_parses_back_into_settings` the real last line is
  `assert s.storm_limit == 10 and s.smtp_host is None and s.smtp_starttls is True`. Those settings arrive in
  chapters 7 and 8, so for now the test checks a token instead.

`tmp_path` and `monkeypatch` are **fixtures**: helpers pytest hands to a test because it names them as
arguments. `tmp_path` is a fresh empty folder. `monkeypatch` is not used in this version; the real test keeps
it too.

The log test file is the real one, unchanged:

```python
# file: tests/unit/test_log.py
"""JSON log format and secret hiding (no services needed)."""

import logging

from pydantic import SecretStr

from sentinel.log import configure_logging


def test_log_redacts_secrets(capsys):
    configure_logging()
    logging.getLogger("t").info(
        "x", extra={"zabbix_token": "abc123", "smtp_password": "pw456"}
    )
    out = capsys.readouterr().out
    assert "abc123" not in out and "pw456" not in out and "***" in out


def test_log_redacts_secretstr_under_any_key(capsys):
    configure_logging()
    logging.getLogger("t").info("x", extra={"db": SecretStr("hunter2")})
    out = capsys.readouterr().out
    assert "hunter2" not in out and "***" in out


def test_log_is_json_lines(capsys):
    import json

    configure_logging()
    logging.getLogger("t").info("hello", extra={"job_id": 7})
    line = capsys.readouterr().out.strip().splitlines()[-1]
    rec = json.loads(line)
    assert rec["message"] == "hello" and rec["job_id"] == 7 and rec["level"] == "INFO"
```

`capsys` is another fixture: it catches what the code prints, so the test can read it.

Last, one more file whose job is mostly to exist:

```python
# file: tests/conftest.py
"""Shared fixtures. Integration tests need the compose mariadb service and
SENTINEL_TEST_ADMIN_URL (a MariaDB admin URL, kept in .env)."""
```

pytest reads `conftest.py` before any test. Chapter 3 fills it with the database fixture. Why create it now?
`test_short_token_rejected` imports `tests.helpers`, which only works if the project folder is on Python's
search path. In the real repository nothing configures that; as far as we can tell it works because pytest
adds the folder above `tests/` when it loads `tests/conftest.py` from inside the `tests` package. This
explanation was not tested on its own (*unverified*). If the import fails for you, this file or
`tests/__init__.py` is the first thing to check.

## Check it works
```bash
uv run sentinel --help
```

You should see the command list with `settings` in it. Now ask for the settings without a database address:

```bash
uv run python -c "from sentinel.settings import get_settings; get_settings()"
```

This should fail with a `ValidationError` that names `db_url` as a missing field. Good: the program refuses
to start with a setting missing, and says which. Chapter 3 adds it.

Now the four checks, which you will run at the end of every chapter:

```bash
uv run ruff format --check . && uv run ruff check . && uv run mypy src && uv run pytest
```

If the first one complains, run `uv run ruff format .` to tidy the files and try again. pytest should report
6 passed (*unverified*: the tutorial code was not run).

All good? Save your work. A **commit** is a named snapshot:

```bash
git status            # .env must NOT be in this list
git add -A
git commit -m "feat: settings, secret-hiding logger and CLI"
```

## Lessons from the real build
- **An empty token is worse than a short one.** The token check was added in the phase 2 review (code commit
  `2531cd9`), because an empty token "let requests in without a header". Settings that are wrong in a
  dangerous way should stop the program at startup.
- **A hidden failure.** One commit went in with a failing test, because the test output was piped through
  `tail`, which hid the failure from the shell (fixed in `d98e84e`). Since then `set -o pipefail` comes first
  whenever output is piped ([CLAUDE.md](../../CLAUDE.md) section 5).
- **Generate the example file.** The real `.env.example` is written by `sentinel settings --example`, so it
  cannot fall behind the code ([D13](../decisions/d13-uv-generated-config.md)).
- **Tools do not always do what you expect.** In the real build `uv init` made the Git repository on a branch
  called `master`; it was renamed to `main` before the first commit
  ([phase 0 plan](../development/backlog/implementation-plan/phase-0-access-and-repo.md)). Running
  `git init -b main` first, as above, avoids that.
- **Explain every silenced warning.** The `# type: ignore` in `get_settings` carries a comment saying why: the
  clean fix needs a hand-written config section, which D13 does not allow without the user's approval.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `src/sentinel/settings.py` | Same path. Your file ends chapter 14 with 40 settings. The real file has 64 (no `rules_file` any more; new ClickHouse, batch, anomaly and agent settings) and more validators: `_known_severity` (chapter 7), `_json_object` and `_known_trend_mode`, plus the method `agent_ready()` |
| `src/sentinel/cli.py` | Same path, plus the commands added in chapters 3, 5, 6, 10, 11 and 14, and `prune-insights` and `agent-eval` |
| `src/sentinel/log.py`, `src/sentinel/__init__.py` | Same paths, same code |
| `tests/unit/test_settings.py`, `tests/unit/test_log.py` | Same paths; the settings tests cut above are in the real file |
| `tests/helpers.py` | Same path, plus `FakeMailer`, `make_ctx`, event builders and (phase 5) `FakeClickHouse` |
| `pyproject.toml`, `uv.lock`, `.python-version`, `.env.example` | Same paths |
| The four checks | [CLAUDE.md](../../CLAUDE.md) section 5, [coding standards](../development/coding-standards.md) |

Next: [chapter 3, Docker and the database](03-docker-and-database.md).
