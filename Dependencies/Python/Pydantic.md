Pydantic checks data against type hints and converts it into typed objects. Use it where data enters or leaves the app: HTTP requests, upstream responses and environment variables. Inside the app, trust the types.

Checked with Pydantic 2.14 and pydantic-settings 2.16. Install with `uv add pydantic pydantic-settings`.

## Models

`app/contracts/orders.py`:
```python
from datetime import datetime
from decimal import Decimal
from typing import Annotated, Self

from pydantic import BaseModel, ConfigDict, Field, model_validator

Price = Annotated[Decimal, Field(gt=0, max_digits=10, decimal_places=2)]


class OrderItemCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    sku: str = Field(min_length=1, max_length=50)
    quantity: int = Field(gt=0)
    unit_price: Price


class OrderCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    customer_email: str
    items: list[OrderItemCreate] = Field(min_length=1)

    @model_validator(mode="after")
    def skus_are_unique(self) -> Self:
        skus = [item.sku for item in self.items]
        if len(skus) != len(set(skus)):
            raise ValueError("each sku can appear only once")
        return self


class OrderRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    customer_email: str
    created_at: datetime
```

- **Separate models for input and output.** Clients cannot send `id`, and a new database column is not exposed by accident.
- **`from_attributes=True`** lets `OrderRead` read from an object such as a [[SQLAlchemy]] row, not only a dict.
- **`Annotated`** gives a constrained type a name, so the rules for `Price` exist once.

## Reading and writing data

| Task                              | Call                                     |
| --------------------------------- | ---------------------------------------- |
| Dict to model                     | `OrderCreate.model_validate(data)`       |
| JSON text to model                | `OrderCreate.model_validate_json(text)`  |
| Object to model                   | `OrderRead.model_validate(order)`        |
| List of models, with no wrapper   | `TypeAdapter(list[OrderRead]).validate_python(orders)` |
| Model to dict                     | `order.model_dump()`                     |
| Model to JSON-safe dict           | `order.model_dump(mode="json")`          |
| Only the fields the caller sent   | `order.model_dump(exclude_unset=True)`   |

`exclude_unset` is what a `PATCH` endpoint needs: it separates "not sent" from "sent as null".

## Settings
`pydantic-settings` reads environment variables into a model. A missing or invalid variable stops the app at startup instead of failing on first use.

`app/core/config.py`:
```python
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="APP_")

    database_url: str
    payments_url: str
    payments_token: SecretStr
```

`database_url` is read from `APP_DATABASE_URL`. A real environment variable wins over the same name in `.env`. `SecretStr` prints as `**********`, so the token does not leak into logs. Call `get_secret_value()` to read it.

## Defaults that surprise

| Default behaviour                                        | To change it                                    |
| -------------------------------------------------------- | ----------------------------------------------- |
| Unknown fields are dropped silently                      | `extra="forbid"`                                |
| `"5"` and `True` are accepted for an `int`. `5` is rejected for a `str` | `strict=True`                    |
| Assigning to a field is not checked: `item.quantity = "bad"` works | `validate_assignment=True`           |

Set these in `model_config = ConfigDict(...)`. Use `extra="forbid"` on your own API's input, where it catches typos. Leave it off for upstream responses, or a new upstream field breaks you.

## Sharp edges
- **`name: str | None` is still required.** It allows null, but the field must be present. Add `= None` to make it optional.
- **`model_copy(update=...)` does not validate** the new values.
- **`Decimal` becomes a string in JSON** (`"9.50"`), which keeps it exact. Callers must expect a string.
- **Raise `ValueError` in validators**, not `ValidationError`. Pydantic collects it with the other errors.
