mypy reads the type hints and reports code that breaks them, without running it. It finds missing `None` checks, wrong arguments and misspelled attributes.

Checked with mypy 2.5. Install with `uv add --dev mypy`, and run `uv run mypy`.

## Settings
In `pyproject.toml`:

```toml
[tool.mypy]
strict = true
explicit_package_bases = true
files = ["app", "tests"]
plugins = ["pydantic.mypy"]

[tool.pydantic-mypy]
init_forbid_extra = true
init_typed = true

[[tool.mypy.overrides]]
module = ["asyncpg.*"]
ignore_missing_imports = true
```

| Setting                  | Why                                                                      |
| ------------------------ | ------------------------------------------------------------------------ |
| `strict`                 | Without it, mypy skips the body of any function that has no type hints   |
| `explicit_package_bases` | [[Project Layout]] has files with the same name, such as `api/orders.py` and `services/orders.py`. Without this, mypy stops with `Duplicate module named "orders"` unless the folders have `__init__.py` |
| `plugins`                | Lets `Settings()` be called with no arguments, since its values come from the environment ([[Pydantic]]) |
| `init_forbid_extra`, `init_typed` | The plugin accepts unknown and wrongly typed arguments to a model by default. These report them |
| `overrides`              | `asyncpg` has no type hints. This silences that one package              |

SQLAlchemy 2 and later needs no plugin. The `Mapped[...]` hints are enough.

## Common errors

| Error              | Usual cause                                      | Fix                                             |
| ------------------ | ------------------------------------------------ | ----------------------------------------------- |
| `union-attr`       | The value can be `None`                          | Check for `None` first                          |
| `no-any-return`    | Returning untyped data, such as `response.json()` | Give it a type first: `payment: dict[str, Any] = response.json()` |
| `return-value`     | The function returns something else than it says | Convert the value, or correct the hint          |
| `import-untyped`   | The package has no type hints                    | Install its `types-` package if there is one, else add an override |

`return-value` finds a mistake that FastAPI hides. An endpoint marked `-> OrderRead` that returns a database object works, because FastAPI converts it, but the hint is false. The service in [[FastAPI]] converts it first.

## Ignoring an error
Name the error code:

```python
total = legacy_sum(items)  # type: ignore[no-untyped-call]
```

In strict mode, mypy reports an ignore that is no longer needed.

## Adding it to an existing project
Strict mode on old code can report hundreds of errors. Turn it on for everything, then relax the folders that are not ready:

```toml
[[tool.mypy.overrides]]
module = ["app.clients.*"]
ignore_errors = true
```

Remove the overrides one at a time. New folders are strict from the start.

## Sharp edges
- **`Any` turns checking off** for everything it touches. Convert untyped data into a model where it enters the app.
- **Hints are not checked when the code runs.** `cast(int, value)` converts nothing. Use Pydantic for data from outside.
- **Run it on the whole project, not only on changed files.** Changing a function breaks its callers, which are in other files.
- **`uvx mypy` cannot see your packages.** Use `uv run mypy` ([[uv]]).
