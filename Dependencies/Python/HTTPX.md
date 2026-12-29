HTTPX is an HTTP client with a sync and an async version of the same API. Use it in place of `requests` when the app is async, since `requests` blocks the event loop (the single thread that runs all async code).

Checked with HTTPX 0.29. Install with `uv add httpx`.

## Create one client and share it
A client keeps connections open and reuses them. `httpx.get()` and a new client per request both open a new connection each time, which adds a TCP and TLS handshake to every call.

Create one client per upstream service at startup and close it at shutdown. The `lifespan` function in [[FastAPI]] does this, and sets the base URL, credentials and timeouts in one place.

## Calling an API
The `PaymentsClient` in [[Error Handling]] is a full example. Each call has three steps:

1. Send the request with a path relative to `base_url`.
2. Call `raise_for_status()`. HTTPX does not raise on a 4xx or 5xx by itself.
3. Convert HTTPX errors into your own, so the rest of the app does not depend on HTTPX.

| Exception          | Meaning                                                      |
| ------------------ | ------------------------------------------------------------ |
| `TimeoutException` | Too slow. The upstream may still have done the work          |
| `RequestError`     | No usable response. Includes timeouts, so catch them first   |
| `HTTPStatusError`  | `raise_for_status()` saw a status that is not 2xx            |

## Timeouts
The default is 5 seconds for each phase, not for the whole request.

| Phase     | Limits the wait for                          |
| --------- | -------------------------------------------- |
| `connect` | Opening the connection                       |
| `read`    | The next chunk of the response               |
| `write`   | Sending the next chunk of the request        |
| `pool`    | A free connection in the client's pool       |

`httpx.Timeout(10, connect=3)` sets `connect` to 3 seconds and the rest to 10. A server that sends a byte every few seconds never hits the `read` limit. To cap the total time, wrap the call in `async with asyncio.timeout(15):`. That raises the built-in `TimeoutError`, not an HTTPX exception.

## Retries
`httpx.AsyncHTTPTransport(retries=2)` retries failed connections only, never a timeout while reading or a 503. For those, write a retry loop or use a library such as `tenacity`.

Retry only requests that are safe to repeat. A `POST` that timed out may have succeeded, so retrying it can charge a customer twice unless the API accepts an idempotency key (an ID that lets the server ignore duplicates).

## Testing
`MockTransport` replaces the network with a function, so the test covers the real client code.

`tests/test_payments_client.py`:
```python
import asyncio

import httpx
import pytest

from app.clients.payments import PaymentsClient
from app.core.exceptions import UpstreamTimeoutError


def test_timeout_becomes_upstream_timeout_error() -> None:
    def time_out(request: httpx.Request) -> httpx.Response:
        raise httpx.ReadTimeout("too slow", request=request)

    async def get_payment() -> None:
        async with httpx.AsyncClient(
            transport=httpx.MockTransport(time_out), base_url="https://payments.test"
        ) as http:
            await PaymentsClient(http).get_payment("pay_1")

    with pytest.raises(UpstreamTimeoutError):
        asyncio.run(get_payment())
```

[[pytest]] can also run `async def` tests directly, without `asyncio.run`.

## Sharp edges
- **Redirects are not followed**, unlike `requests`. `raise_for_status()` raises on a 302. Set `follow_redirects=True` if you need them.
- **`Limits(max_keepalive_connections=5)` removes the default cap of 100 connections**, because unset values mean no limit. Pass `max_connections` too.
- **`params=` replaces the query string in the URL.** `get("/search?x=1", params={"y": 2})` sends only `y=2`.
