FastAPI turns typed Python functions into HTTP endpoints. The type hints drive request validation, the response shape and the OpenAPI docs at `/docs`, so there is one definition to keep correct.

Checked with FastAPI 0.170 on Python 3.14. Install with `uv add "fastapi[standard]"`, which includes the Uvicorn server and the `fastapi` command.

Tell the command where the app is, in `pyproject.toml`:

```toml
[tool.fastapi]
entrypoint = "app.main:app"
```

| Command       | Use for                                                  |
| ------------- | -------------------------------------------------------- |
| `fastapi dev` | Local work. Reloads when a file changes                  |
| `fastapi run` | Production. No reload, listens on all network interfaces |

Without the entrypoint, `fastapi run app/main.py` fails with `No module named 'app'` unless `app/` has an `__init__.py`.

## Endpoints
Keep the endpoint thin: take validated input, call a service, return the result. [[Project Layout]] explains the folders, and [[Pydantic]] has the `OrderCreate` and `OrderRead` models.

`app/api/orders.py`:
```python
from fastapi import APIRouter, status

from app.api.dependencies import SessionDep
from app.contracts.orders import OrderCreate, OrderRead
from app.services import orders

router = APIRouter(prefix="/orders", tags=["orders"])


@router.post("", status_code=status.HTTP_201_CREATED)
async def create_order(new_order: OrderCreate, session: SessionDep) -> OrderRead:
    return await orders.create_order(session, new_order)


@router.get("/{order_id}")
async def read_order(order_id: int, session: SessionDep) -> OrderRead:
    return await orders.get_order(session, order_id)
```

`app/services/orders.py`:
```python
from sqlalchemy.ext.asyncio import AsyncSession

from app.contracts.orders import OrderCreate, OrderRead
from app.core.exceptions import NotFoundError
from app.db import orders


async def create_order(session: AsyncSession, new_order: OrderCreate) -> OrderRead:
    order = await orders.add_order(session, new_order)
    return OrderRead.model_validate(order)


async def get_order(session: AsyncSession, order_id: int) -> OrderRead:
    order = await orders.get_order(session, order_id)
    if order is None:
        raise NotFoundError(f"Order {order_id} does not exist")
    return OrderRead.model_validate(order)
```

The service converts the database object into `OrderRead`, so only the fields it declares reach the caller. The endpoint does not handle the missing order, because [[Error Handling]] turns `NotFoundError` into a 404.

## Dependencies
A dependency is a function that FastAPI calls before the endpoint, passing in the result. With `yield`, the code after it runs as cleanup.

`app/api/dependencies.py`:
```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, Request
from sqlalchemy.ext.asyncio import AsyncSession


async def get_session(request: Request) -> AsyncIterator[AsyncSession]:
    async with request.app.state.sessions.begin() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session, scope="function")]
```

`sessions.begin()` commits if the endpoint succeeds and rolls back if it raises. `scope="function"` makes that happen before the response is sent. With the default scope the cleanup runs after the response, so a failed commit still returns a success status.

## Startup and shutdown
Create expensive shared objects once, in the lifespan function. Code before `yield` runs at startup, and code after it runs at shutdown.

`app/main.py`:
```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

import httpx
from fastapi import FastAPI
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine

from app.api import orders
from app.api.error_handlers import register_error_handlers
from app.api.middleware import add_request_id
from app.core.config import Settings


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = Settings()
    engine = create_async_engine(settings.database_url, pool_pre_ping=True)
    app.state.sessions = async_sessionmaker(engine, expire_on_commit=False)
    async with httpx.AsyncClient(
        base_url=settings.payments_url,
        headers={
            "Authorization": f"Bearer {settings.payments_token.get_secret_value()}"
        },
        timeout=httpx.Timeout(10, connect=3),
    ) as payments_http:
        app.state.payments_http = payments_http
        yield
    await engine.dispose()


app = FastAPI(lifespan=lifespan)
app.include_router(orders.router)
app.middleware("http")(add_request_id)
register_error_handlers(app)
```

`Settings` is in [[Pydantic]], the HTTP client in [[HTTPX]] and the engine in [[SQLAlchemy]].

## `async def` or `def`

| The endpoint calls                                 | Use         | Why                                                     |
| -------------------------------------------------- | ----------- | ------------------------------------------------------- |
| Libraries you `await`, e.g. `httpx.AsyncClient`    | `async def` | One thread serves other requests during the wait        |
| Blocking libraries, e.g. `requests`, `time.sleep`  | `def`       | FastAPI runs it in a thread pool (40 threads by default) |

A blocking call inside `async def` stops every other request in that process. Five concurrent requests that each call `time.sleep(0.3)` take 1.5s with `async def` and 0.3s with `def`.

## Testing

`tests/test_orders.py`:
```python
from fastapi.testclient import TestClient

from app.main import app


def test_order_without_items_is_rejected() -> None:
    with TestClient(app) as client:
        response = client.post(
            "/orders", json={"customer_email": "ana@example.com", "items": []}
        )

    assert response.status_code == 422
```

To swap a dependency for a fake, set `app.dependency_overrides[get_session] = fake_get_session`, and clear it after the test. [[pytest]] covers settings and fixtures.

## Sharp edges
- **`TestClient(app)` without `with` skips the lifespan function**, so `app.state` is empty.
- **Routes match in the order they are declared.** Put `/users/me` before `/users/{user_id}`, or `me` is parsed as an ID and returns 422.
- **A return value that does not match the return type is a 500**, not a 422, because it is a bug on the server side.
- **Each worker process runs the lifespan function.** Four workers means four database connection pools.
