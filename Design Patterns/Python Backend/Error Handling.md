Raise exceptions that say what went wrong, and convert them to HTTP responses in one place. Callers get a stable error code they can act on, and a request ID that leads to the matching log entry.

## Who does what

```mermaid
flowchart TD
    up([Upstream API fails]) --> clients["clients: turn the library error into an AppError"]
    clients --> services["services: raise AppErrors for broken business rules, let the rest pass"]
    services --> routers["routers: no try/except"]
    routers --> handlers["error handlers: log it, pick the status, build the response"]
    handlers --> caller([Caller])
```

| Folder      | Rule                                                                                                      |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| `core/`     | `exceptions.py` defines the exceptions. They know nothing about HTTP                                      |
| `clients/`  | Catch library errors such as `httpx.TimeoutException` and raise your own. `db/` does the same for its driver |
| `services/` | Raise when a business rule fails. Catch only when there is something useful to do, such as a fallback     |
| `api/`      | `error_handlers.py` is the only place that maps exceptions to status codes                                |

## The response
The format follows RFC 9457 (Problem Details, a standard JSON shape for HTTP errors), with `code` and `request_id` added:

```json
{
  "title": "Gateway Timeout",
  "status": 504,
  "detail": "Payments service timed out",
  "code": "upstream_timeout",
  "request_id": "166460af-585d-47fe-a597-35c79d40634b"
}
```

- **`code`** is what calling programs check. Treat it as part of the API: changing one breaks callers.
- **`detail`** is for people, and its wording can change. Never put secrets, SQL or raw upstream responses in it.
- **`request_id`** is also in the log line, so a caller can report it and you can find the full traceback.

| Exception                | Status | What it tells the caller                                 |
| ------------------------ | ------ | -------------------------------------------------------- |
| `RequestValidationError` | 422    | Fix the request. `errors` lists the fields               |
| `NotFoundError`          | 404    | The item does not exist                                  |
| `ConflictError`          | 409    | The request clashes with the current state               |
| `UpstreamError`          | 502    | A service behind this one failed                         |
| `UpstreamTimeoutError`   | 504    | A service behind this one was too slow. The work may still have happened |
| Anything else            | 500    | A bug on our side. The detail stays in the logs          |

## Code

`app/core/exceptions.py`:
```python
class AppError(Exception):
    """Base for errors this app raises on purpose. Callers see the message."""

    code = "internal_error"


class NotFoundError(AppError):
    code = "not_found"


class ConflictError(AppError):
    code = "conflict"


class UpstreamError(AppError):
    code = "upstream_error"


class UpstreamTimeoutError(UpstreamError):
    code = "upstream_timeout"
```

`app/clients/payments.py`:
```python
from typing import Any

import httpx

from app.core.exceptions import NotFoundError, UpstreamError, UpstreamTimeoutError


class PaymentsClient:
    def __init__(self, http: httpx.AsyncClient) -> None:
        self._http = http

    async def get_payment(self, payment_id: str) -> dict[str, Any]:
        try:
            response = await self._http.get(f"/payments/{payment_id}")
            response.raise_for_status()
        except httpx.TimeoutException as error:
            raise UpstreamTimeoutError("Payments service timed out") from error
        except httpx.HTTPStatusError as error:
            if error.response.status_code == 404:
                raise NotFoundError(f"Payment {payment_id} does not exist") from error
            raise UpstreamError("Payments service returned an error") from error
        except httpx.RequestError as error:
            raise UpstreamError("Payments service is unreachable") from error
        payment: dict[str, Any] = response.json()
        return payment
```

`app/api/error_handlers.py`:
```python
import logging
from http import HTTPStatus

from fastapi import FastAPI, Request
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

from app.core.exceptions import (
    AppError,
    ConflictError,
    NotFoundError,
    UpstreamError,
    UpstreamTimeoutError,
)

logger = logging.getLogger(__name__)

STATUS_BY_ERROR: dict[type[AppError], HTTPStatus] = {
    AppError: HTTPStatus.INTERNAL_SERVER_ERROR,
    NotFoundError: HTTPStatus.NOT_FOUND,
    ConflictError: HTTPStatus.CONFLICT,
    UpstreamError: HTTPStatus.BAD_GATEWAY,
    UpstreamTimeoutError: HTTPStatus.GATEWAY_TIMEOUT,
}


def status_for(error: AppError) -> HTTPStatus:
    """Use the closest parent class in the table, so a new subclass needs no entry."""
    return next(
        STATUS_BY_ERROR[cls] for cls in type(error).__mro__ if cls in STATUS_BY_ERROR
    )


def problem(
    request: Request, status: HTTPStatus, code: str, detail: str, **extra: object
) -> JSONResponse:
    body = {
        "title": status.phrase,
        "status": status,
        "detail": detail,
        "code": code,
        "request_id": request.state.request_id,
        **extra,
    }
    return JSONResponse(body, status, media_type="application/problem+json")


async def handle_app_error(request: Request, error: AppError) -> JSONResponse:
    status = status_for(error)
    level = logging.ERROR if status >= 500 else logging.INFO
    logger.log(
        level, "%s request_id=%s", error.code, request.state.request_id, exc_info=error
    )
    return problem(request, status, error.code, str(error))


async def handle_invalid_request(
    request: Request, error: RequestValidationError
) -> JSONResponse:
    fields = [{"loc": e["loc"], "msg": e["msg"]} for e in error.errors()]
    return problem(
        request,
        HTTPStatus.UNPROCESSABLE_ENTITY,
        "invalid_request",
        "The request is not valid",
        errors=jsonable_encoder(fields),
    )


async def handle_unexpected_error(request: Request, error: Exception) -> JSONResponse:
    logger.error("unexpected request_id=%s", request.state.request_id, exc_info=error)
    return problem(
        request,
        HTTPStatus.INTERNAL_SERVER_ERROR,
        "internal_error",
        "Something went wrong on our side",
    )


def register_error_handlers(app: FastAPI) -> None:
    app.exception_handler(AppError)(handle_app_error)
    app.exception_handler(RequestValidationError)(handle_invalid_request)
    app.exception_handler(Exception)(handle_unexpected_error)
```

`app/api/middleware.py`:
```python
from uuid import uuid4

from fastapi import Request, Response
from starlette.middleware.base import RequestResponseEndpoint


async def add_request_id(
    request: Request, call_next: RequestResponseEndpoint
) -> Response:
    request.state.request_id = str(uuid4())
    response = await call_next(request)
    response.headers["X-Request-ID"] = request.state.request_id
    return response
```

`app/main.py`:
```python
from fastapi import FastAPI

from app.api.error_handlers import register_error_handlers
from app.api.middleware import add_request_id

app = FastAPI()
app.middleware("http")(add_request_id)
register_error_handlers(app)
```

## Adding an exception
Start with the general exceptions above. Add a specific one when a caller needs to tell it apart. It takes the status of its parent, so the handler does not change:

```python
class OrderAlreadyPaidError(ConflictError):
    code = "order_already_paid"
```

## Why exception handlers, not middleware
FastAPI's exception handlers are matched by exception class, including subclasses. They run before the exception reaches your middleware, so middleware would need its own `try/except` and class matching to do the same job. Middleware is still the right place for the request ID, since every request needs one.

## Sharp edges
- **Keep `from error` when converting an exception.** It puts the original error in the traceback under "direct cause".
- **Do not catch bare `Exception` in services or clients.** It turns bugs into fake business errors. The last handler already covers them.
- **An unknown URL still returns FastAPI's own `{"detail": "Not Found"}`.** It is a Starlette `HTTPException`, which these handlers do not cover.
- **The `X-Request-ID` header is missing on unexpected 500s**, because that response is built outside the middleware. The ID is still in the body.
