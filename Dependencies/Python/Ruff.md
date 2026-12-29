Ruff finds mistakes in Python code (linting) and formats it. It replaces Flake8, isort, Black and pyupgrade.

Checked with Ruff 0.17. Install with `uv add --dev ruff`.

| Command               | Does                                                 |
| --------------------- | ---------------------------------------------------- |
| `ruff check`          | Reports problems                                     |
| `ruff check --fix`    | Also fixes those that are safe to fix, and sorts imports |
| `ruff format`         | Formats the code                                     |
| `ruff format --check` | Fails if a file is not formatted. Use it in CI       |

Run `ruff check --fix` before `ruff format`, because a fix can leave code that needs formatting.

## Settings
In `pyproject.toml`:

```toml
[tool.ruff.lint]
extend-select = ["S", "T20"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]
```

The default rules are a good base. They cover unused imports, import order, likely bugs, outdated syntax and blocking calls in async code. The settings above add two groups:

| Rules | Catches                                                              |
| ----- | -------------------------------------------------------------------- |
| `S`   | Security problems. `S101` bans `assert`, which tests need, so it is off there |
| `T20` | Leftover `print` calls                                               |

- **Use `extend-select`, not `select`.** `select` replaces the defaults, so you lose every rule you did not list.
- **Ruff reads the Python version from `requires-python`** and suggests only syntax that works there.

## Ignoring a rule
Name the rule, and say why:

```python
subprocess.run(command, check=True)  # noqa: S603 - the command is a constant
```

A bare `# noqa` hides every problem on the line, including future ones. Ruff reports a `noqa` that is no longer needed.

## Formatting migrations
[[Alembic]] generates files that fail both checks. Have it run Ruff on each new file, in `pyproject.toml`:

```toml
[[tool.alembic.post_write_hooks]]
name = "ruff check"
type = "module"
module = "ruff"
options = "check --fix REVISION_SCRIPT_FILENAME"

[[tool.alembic.post_write_hooks]]
name = "ruff format"
type = "module"
module = "ruff"
options = "format REVISION_SCRIPT_FILENAME"
```

## Sharp edges
- **`--fix` deletes imports that look unused but are not.** `import app.db.models` in Alembic's `env.py` registers the tables, and removing it makes the next migration drop them. Mark it `# noqa: F401 - registers the tables`.
- **The formatter does not split long strings or comments**, and the default rules do not report long lines. Add `E501` if you want them reported.
- **Ruff does not check types.** It reads one file at a time, so a wrong argument type passes. That is the job of [[mypy]].
- **A new Ruff version can add rules and fail CI.** The version in `uv.lock` ([[uv]]) keeps this under your control.
