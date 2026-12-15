---
components: []
---
# D13: uv manages Python and the project; configuration is generated, not hand-written

- **Decision:** uv installs and pins Python 3.14 and manages the project, which runs in a `.venv` on that
  interpreter. The system Python 3.9 is never used (`UV_PYTHON_PREFERENCE=only-managed`). Configuration files are created
  and changed only by the tool that owns them.
- **Source:** user decision.
- **How:**
  | File | Created by | Changed by |
  |---|---|---|
  | `pyproject.toml`, `.python-version`, `README.md`, `src/sentinel/__init__.py` | `uv init --package --python 3.14` | `uv add`, `uv add --dev`, `uv remove`, `uv python pin` |
  | `uv.lock` | `uv add` / `uv lock` | the same commands; never edited |
  | `alembic.ini`, `migrations/` scaffold | `uv run alembic init migrations` | Alembic commands; `env.py` is code and is edited |
  | `.env.example` | `uv run sentinel settings --example` | regenerated when settings change |
  | `[tool.ruff]`, `[tool.mypy]`, `[tool.pytest]` | not created: tools run on defaults | a hand-written section needs the user's approval |
- **Verified (uv docs, docs.astral.sh/uv):** `uv python install` and `uv python pin` exist; `uv init` creates
  `pyproject.toml`, `.python-version`, `README.md` and `src/<name>/__init__.py` with a build system and a
  script entry; `uv add --dev` writes a `dev` dependency group; uv's Docker guide copies the uv binary from
  `ghcr.io/astral-sh/uv` and runs `uv sync --frozen --no-install-project` then `uv sync --locked`. No uv
  command writes `[tool.*]` sections.
- **Verified on the testbed:** uv 0.13.15 installs CPython 3.14.11; `.venv` is created on it.
- ***Unverified:*** the exact files `--package` adds, and whether `uv init` writes `.gitignore` (check on first run).
- **Consequences:** files no tool generates are written by hand, which the user approved: `Dockerfile`,
  `compose.yaml`, `compose.dev.yaml`, `.dockerignore`, the Zabbix scripts and rule files. Tools run on
  their defaults (no hand-written `[tool.*]` sections). uv is installed on the
  testbed 10.168.50.40 ([D14](d14-testbed-development.md)); installed (0.13.15).
