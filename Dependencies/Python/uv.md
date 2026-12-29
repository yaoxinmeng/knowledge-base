uv manages a project's packages, virtual environment and Python version. It replaces `pip`, `venv`, `pip-tools` and `pyenv`.

Checked with uv 0.11.

## The files

| File             | Holds                                              | Who edits it          | Commit it |
| ---------------- | -------------------------------------------------- | --------------------- | --------- |
| `pyproject.toml` | The packages you ask for, and tool settings        | You, or `uv add`      | Yes       |
| `uv.lock`        | The exact version of every package, including indirect ones | uv only      | Yes       |
| `.venv/`         | The installed packages                             | uv only               | No        |

`uv add httpx` writes `httpx>=0.29.0`, which sets no upper limit. The lockfile is what gives everyone the same version.

## Commands

| Task                               | Command                                    |
| ---------------------------------- | ------------------------------------------ |
| Start a project                    | `uv init --bare`                           |
| Add a package                      | `uv add httpx`                             |
| Add a development tool             | `uv add --dev pytest`                      |
| Install everything after a `git pull` | `uv sync`                               |
| Run something in the environment   | `uv run pytest`                            |
| Upgrade one package                | `uv lock --upgrade-package httpx`, then `uv sync` |
| Upgrade everything                 | `uv lock --upgrade`, then `uv sync`        |
| See what is out of date            | `uv tree --outdated --depth 1`             |

`uv run` updates the environment first, so there is no need to activate `.venv`.

Development tools go in a separate group, so that production images can leave them out. `uv sync` installs the `dev` group, and `uv sync --no-dev` skips it.

## In CI
Run these in order, or the last four in parallel:

```sh
uv sync --locked
uv run ruff check
uv run ruff format --check
uv run mypy
uv run pytest
```

`--locked` fails if `uv.lock` does not match `pyproject.toml`. Without it, uv updates the lockfile and CI tests versions that nobody committed. See [[Ruff]], [[mypy]] and [[pytest]] for their settings.

## In Docker

```dockerfile
FROM python:3.14-slim
COPY --from=ghcr.io/astral-sh/uv:0.11.28 /uv /usr/local/bin/uv
WORKDIR /srv

COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project

COPY app ./app
ENV PATH="/srv/.venv/bin:$PATH"
CMD ["fastapi", "run"]
```

- **Packages are installed before the code is copied.** Docker reuses that layer until `uv.lock` changes, so a code change does not reinstall anything.
- **`PATH` points at `.venv`**, so the container starts the app directly and does not need `uv run`.
- **Add `.venv` and `.env` to `.dockerignore`.** They hold files for your machine and your secrets.

## Sharp edges
- **`uv sync` removes packages it does not know about.** Anything added with `uv pip install` disappears on the next sync. Use `uv add`.
- **`--frozen` is not `--locked`.** `--frozen` installs from the lockfile without checking it, so it hides a lockfile that is out of date.
- **`uvx` runs a tool in its own environment**, which cannot see your packages. That suits Ruff, but mypy and pytest need `uv run`.
- **`requires-python` is a real limit.** uv only picks package versions that support the whole range, and refuses to pin a Python version outside it.
