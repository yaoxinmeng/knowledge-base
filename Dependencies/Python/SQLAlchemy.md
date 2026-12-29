SQLAlchemy maps Python classes to database tables and builds SQL from Python expressions. [[Alembic]] is its companion for changing the tables over time.

Checked with SQLAlchemy 2.1. Install with `uv add "sqlalchemy[asyncio]" asyncpg`. The `asyncio` extra is required for async use. `asyncpg` is the PostgreSQL driver, and the URL starts with `postgresql+asyncpg://`.

## The pieces

| Piece     | What it is                                          | How many                  |
| --------- | --------------------------------------------------- | ------------------------- |
| Engine    | The pool of database connections                    | One per process           |
| Session   | One unit of work: tracks objects and holds a transaction | One per request or job |
| Model     | A class that maps to a table                        | One per table             |

The `lifespan` function in [[FastAPI]] creates the engine, and `get_session` there opens one session per request.

## Models

`app/db/models.py`:
```python
from datetime import datetime
from decimal import Decimal

from sqlalchemy import DateTime, ForeignKey, MetaData, Numeric, String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    metadata = MetaData(
        naming_convention={
            "ix": "ix_%(column_0_label)s",
            "uq": "uq_%(table_name)s_%(column_0_name)s",
            "ck": "ck_%(table_name)s_%(constraint_name)s",
            "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
            "pk": "pk_%(table_name)s",
        }
    )


class Order(Base):
    __tablename__ = "orders"

    id: Mapped[int] = mapped_column(primary_key=True)
    customer_email: Mapped[str] = mapped_column(String(320), index=True)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    items: Mapped[list[OrderItem]] = relationship(
        back_populates="order", cascade="all, delete-orphan"
    )


class OrderItem(Base):
    __tablename__ = "order_items"

    id: Mapped[int] = mapped_column(primary_key=True)
    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"), index=True)
    sku: Mapped[str] = mapped_column(String(50))
    quantity: Mapped[int]
    unit_price: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    order: Mapped[Order] = relationship(back_populates="items")
```

- **`Mapped[str]` is `NOT NULL`, and `Mapped[str | None]` allows null.** The type hint decides.
- **`Mapped[list[OrderItem]]` names a class defined further down**, which works from Python 3.14. On older versions, put it in quotes: `Mapped[list["OrderItem"]]`.
- **The naming convention gives every constraint a predictable name.** Without it, some are unnamed in the models, and a later migration has no name to drop them by.
- **Index foreign keys yourself.** PostgreSQL does not do it for you.

Keep these separate from the API models in [[Pydantic]], even when the fields match. The table and the API change for different reasons.

## Queries

`app/db/orders.py`:
```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload

from app.contracts.orders import OrderCreate
from app.db.models import Order, OrderItem


async def add_order(session: AsyncSession, new_order: OrderCreate) -> Order:
    order = Order(
        customer_email=new_order.customer_email,
        items=[OrderItem(**item.model_dump()) for item in new_order.items],
    )
    session.add(order)
    await session.flush()
    return order


async def get_order(session: AsyncSession, order_id: int) -> Order | None:
    return await session.get(Order, order_id)


async def list_orders(session: AsyncSession, customer_email: str) -> list[Order]:
    query = (
        select(Order)
        .where(Order.customer_email == customer_email)
        .options(selectinload(Order.items))
        .order_by(Order.created_at.desc())
        .limit(50)
    )
    return list(await session.scalars(query))
```

| Call                              | Returns                                    |
| --------------------------------- | ------------------------------------------ |
| `await session.get(Order, 1)`     | One object by primary key, or `None`       |
| `await session.scalar(query)`     | The first result, or `None`                |
| `await session.scalars(query)`    | Objects, for a query that selects one thing |
| `await session.execute(query)`    | Rows, for a query that selects several columns |

## Flush or commit
- **`flush()`** sends the SQL but keeps the transaction open. Use it to get a generated `id`.
- **`commit()`** makes the changes permanent.

Functions in `db/` flush and never commit. The caller owns the transaction, so two writes in one request succeed or fail together.

## Loading related objects
By default, `order.items` runs a query the first time you read it. In a loop that is one query per order, known as the N+1 problem. With an async session it fails instead, with the message `greenlet_spawn has not been called`.

Say what to load in the query:

| Option         | How it loads                          | Use for                          |
| -------------- | ------------------------------------- | -------------------------------- |
| `selectinload` | A second query for all the children   | Lists, such as `Order.items`     |
| `joinedload`   | A `JOIN` in the same query            | A single object, such as `OrderItem.order` |

## Sharp edges
- **Set `expire_on_commit=False` for async sessions.** Otherwise every object is cleared on commit, and reading `order.id` afterwards fails with the same `greenlet_spawn` message.
- **Do not share a session between concurrent tasks**, for example through `asyncio.gather`. Give each task its own.
- **After a failed flush the session is unusable** until you roll back. It raises `PendingRollbackError`.
- **`async with sessions() as session:` does not commit.** Changes are discarded silently. Use `sessions.begin()`.
- **`delete(Order).where(...)` skips the ORM `cascade` setting.** That applies only to `session.delete(order)`. For bulk deletes, set `ondelete="CASCADE"` on the foreign key.
- **The pool allows 15 connections per process** (5, plus 10 overflow). Multiply by the number of processes and keep the total under the database's limit.
