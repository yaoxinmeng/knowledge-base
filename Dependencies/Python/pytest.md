pytest finds and runs tests. A test is a function whose name starts with `test_`, and a plain `assert` checks the result.

Checked with pytest 9.2 and pytest-asyncio 1.5. Install with `uv add --dev pytest pytest-asyncio pytest-cov`.

## Settings
In `pyproject.toml`:

```toml
[tool.pytest]
strict = true
testpaths = ["tests"]
pythonpath = ["."]
addopts = ["--import-mode=importlib"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```

| Setting                   | Why                                                                      |
| ------------------------- | ------------------------------------------------------------------------ |
| `strict`                  | A misspelled marker or setting is an error, not ignored                  |
| `pythonpath`              | Without it, `import app` fails                                           |
| `--import-mode=importlib` | Lets two test files share a name, such as `services/test_orders.py` and `contracts/test_orders.py` |
| `asyncio_mode`            | Runs `async def` tests with no marker on each one                        |

## Commands

| Command                       | Runs                                              |
| ----------------------------- | ------------------------------------------------- |
| `pytest`                      | Everything                                        |
| `pytest -k invalid_price`     | Tests whose name contains the text                |
| `pytest --lf`                 | Only the tests that failed last time              |
| `pytest -x`                   | Stops at the first failure                        |
| `pytest --cov=app --cov-report=term-missing` | Everything, and lists the lines no test ran |

## Fixtures
A fixture prepares something a test needs. A test asks for it by using its name as an argument. Code after `yield` cleans up, even if the test fails.

Fixtures in `conftest.py` are available to every test in that folder and below, with no import.

`tests/conftest.py`:
```python
from collections.abc import AsyncIterator

import pytest
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine

from app.db.models import Base


@pytest.fixture
async def session() -> AsyncIterator[AsyncSession]:
    engine = create_async_engine("sqlite+aiosqlite://")
    async with engine.begin() as connection:
        await connection.run_sync(Base.metadata.create_all)
    async with AsyncSession(engine, expire_on_commit=False) as session:
        yield session
    await engine.dispose()
```

`tests/services/test_orders.py`:
```python
import pytest
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import NotFoundError
from app.services import orders


async def test_get_order_unknown_id_raises_not_found(session: AsyncSession) -> None:
    with pytest.raises(NotFoundError, match="Order 42 does not exist"):
        await orders.get_order(session, 42)
```

Each test gets a new, empty database, so tests pass alone and in any order. `scope="session"` shares one fixture between all tests. Use it only for things that are slow to start and that tests do not change.

## One test, several inputs

`tests/contracts/test_orders.py`:
```python
import pytest
from pydantic import ValidationError

from app.contracts.orders import OrderItemCreate


@pytest.mark.parametrize(
    "unit_price",
    [
        pytest.param("0", id="zero"),
        pytest.param("-1.00", id="negative"),
        pytest.param("9.999", id="three decimals"),
    ],
)
def test_order_item_invalid_price_is_rejected(unit_price: str) -> None:
    with pytest.raises(ValidationError, match="unit_price"):
        OrderItemCreate.model_validate(
            {"sku": "MUG-01", "quantity": 1, "unit_price": unit_price}
        )
```

Each case is reported separately, under its `id`.

## Replacing things

| To replace                    | Use                                                              |
| ----------------------------- | ---------------------------------------------------------------- |
| An environment variable       | `monkeypatch.setenv("APP_DATABASE_URL", "...")`. It is undone after the test |
| A function or attribute       | `monkeypatch.setattr(orders, "get_order", fake_get_order)`       |
| An upstream API               | `MockTransport`, in [[HTTPX]]                                    |
| A FastAPI dependency          | `app.dependency_overrides`, in [[FastAPI]]                       |
| A folder for files            | The built-in `tmp_path` fixture                                  |

Replace only what is outside the app: network, clock, files. A test that replaces your own functions still passes when they break.

## Sharp edges
- **SQLite accepts data that PostgreSQL rejects.** By default it ignores foreign keys and the length in `String(50)`. If production uses PostgreSQL, run the database tests against it too.
- **Replace a function where it is used, not where it is defined.** After `from app.db.orders import get_order`, the importing file has its own reference, and patching `app.db.orders` does not change it.
- **Pass `match=` to `pytest.raises`.** Without it, the same error type from an unrelated line also passes. Keep only the failing call inside the `with` block.
- **Coverage shows which lines ran, not which were checked.** A test with no `assert` raises it too.
