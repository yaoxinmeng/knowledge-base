Alembic changes the database tables to match your [[SQLAlchemy]] models. Each change is a Python file in the repo, so every environment gets the same changes in the same order.

Checked with Alembic 1.20. Install with `uv add alembic`.

## Set up
1. Create the files:

   ```sh
   uv run alembic init -t pyproject_async migrations
   ```

2. In `migrations/env.py`, import your settings and models:

   ```python
   from sqlalchemy.ext.asyncio import create_async_engine

   from app.core.config import Settings
   from app.db.models import Base

   target_metadata = Base.metadata
   ```

3. In `run_async_migrations`, replace the `async_engine_from_config(...)` call, so the URL comes from the environment and not from `alembic.ini`:

   ```python
   connectable = create_async_engine(Settings().database_url, poolclass=pool.NullPool)
   ```

4. In `run_migrations_offline`, pass `url=Settings().database_url` for the same reason.
5. Delete the `sqlalchemy.url` line from `alembic.ini`.

`Base.metadata` contains only the models that have been imported. If they are spread over several files, import every file in `env.py`, or Alembic generates a migration that drops the missing tables.

## Change a table
1. Edit the model.
2. Generate the migration:

   ```sh
   uv run alembic revision --autogenerate -m "add order currency"
   ```

3. Read the generated file and correct it. The next section lists what to look for.
4. Apply it:

   ```sh
   uv run alembic upgrade head
   ```

5. Commit the model and the migration together. [[Ruff]] shows how to format new migrations automatically.

| Command                      | Does                                                    |
| ---------------------------- | ------------------------------------------------------- |
| `alembic check`              | Fails if the models have changes with no migration. Run it in CI after `upgrade head` |
| `alembic current`            | Shows the version the database is on                    |
| `alembic history`            | Lists the migrations                                    |
| `alembic upgrade head --sql` | Prints the SQL without running it                       |
| `alembic downgrade -1`       | Undoes the last migration                               |

## What autogenerate gets wrong

| Change                              | What it generates                     | Fix                                        |
| ----------------------------------- | ------------------------------------- | ------------------------------------------ |
| Renamed column                      | Drops the old one and adds a new one, losing the data | `op.alter_column("order_items", "sku", new_column_name="product_code")` |
| New `NOT NULL` column               | Fails if the table has rows           | Add `server_default`, or add it as nullable, fill it, then set `NOT NULL` |
| `CHECK` constraint on an existing table | Nothing                           | Write `op.create_check_constraint(...)`    |

## Deploying without downtime
During a deploy, old and new code run against the same database. Split a breaking change over several deploys. To rename a column:

1. Add the new column, and write to both.
2. Copy the old values across.
3. Read from the new column only.
4. Drop the old column once no running code uses it.

Run migrations as one step before the new version starts. If each app instance runs them at startup, several can run the same migration at once.

## Sharp edges
- **Two branches that each add a migration leave two heads** (latest versions), and `upgrade head` fails with `Multiple head revisions are present`. Run `alembic merge heads -m "merge"`.
- **Never edit a migration that has run in a shared environment.** Alembic records only its ID, so the edit is never applied there. Add a new migration.
- **Do not import models inside a migration.** Models change later and the old migration breaks. Write the table definition or SQL in the file.
- **On PostgreSQL, creating an index blocks writes to the table.** For a large table use `op.create_index(..., postgresql_concurrently=True)` inside `with op.get_context().autocommit_block():`.
