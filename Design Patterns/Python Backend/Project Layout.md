A Python backend splits into folders by responsibility, so a change in one place (a new endpoint, a changed upstream API, a new table) stays in one folder.

```
app/
	core/         config.py, logging.py, auth.py, ssl.py, exceptions.py
	api/          middleware, routers, dependencies.py, error_handlers.py
	contracts/    ABCs, Protocols, models
	services/     application logic
	clients/      calls to external APIs
	db/           raw SQL and table operations
	utils/        helpers that work in any application
```

These are the common folders. Specific applications may add others.

## What goes where

| Folder       | Contains                                                                          | Needed when             |
| ------------ | --------------------------------------------------------------------------------- | ----------------------- |
| `core/`      | Setup specific to this application: environment variables, logging, auth, SSL, exceptions | Always                  |
| `api/`       | Middleware, routers, `dependencies.py` and `error_handlers.py` ([[Error Handling]]) | The app is a REST server |
| `contracts/` | ABCs, Protocols, and models (Pydantic `BaseModel`, dataclass or `TypedDict`)      | Always                  |
| `services/`  | The core application logic                                                        | Always                  |
| `clients/`   | Calls to external APIs                                                            | The app calls other services |
| `db/`        | All raw SQL and table operations                                                  | The app has a database  |
| `utils/`     | Helpers that know nothing about this application, e.g. math, string formatting    | Helpers are shared      |

## Import rules
These rules prevent circular imports between folders: every import points one way.

| Folder            | Can import from                                             |
| ----------------- | ----------------------------------------------------------- |
| `core/`           | Itself, `utils/`                                            |
| `contracts/`      | Itself only                                                 |
| `utils/`          | Nothing in the app, including other files in `utils/`       |
| `clients/`, `db/` | `core/`, `contracts/`, `utils/`                             |
| `services/`       | Every folder except `api/`                                  |
| `api/`            | `services/`, `contracts/`, `core/`, `utils/`                |

`api/` has one exception: `api/dependencies.py` can import `clients/` and `db/` to set up dependency injection. Routers and middleware cannot.

```mermaid
flowchart TD
    api --> services
    api -.->|dependencies.py only| clients
    api -.->|dependencies.py only| db
    services --> clients
    services --> db
    clients --> contracts
    db --> contracts
```

The diagram leaves out `core/` and `utils/`, and the direct imports of `contracts/` by `api/` and `services/`.

- **Services do not import from `api/`**, so the same logic can run from a REST endpoint, a scheduled job or a command line.
- **`clients/` and `db/` do not import each other.** Work that needs both belongs in a service.
- **`utils/` files do not import each other**, so you can copy any one of them into another application and it still works.
- **In the other folders, the rules do not cover files inside one folder.** Two services that import each other still make a circular import. Move the shared part into a third file.

## How a service gets its client
The service calls the client in both cases, including when the call needs the output of earlier logic. The difference is who creates the client.

| Approach             | Who creates the client                                                  | Use when                                                        |
| -------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------- |
| Dependency injection | `api/dependencies.py` creates it and passes it to the service           | Tests need a fake client, or the client can be swapped          |
| Direct import        | The service imports it from `clients/`                                  | There is one implementation, and patching it in tests is enough |

`clients/` is the folder most likely to break, because upstream services change outside your control. Convert upstream responses into your own models there, so a changed field is fixed in one file.

`clients/` and `db/` play the same role as a DAO (Data Access Object) in Java: they hide where data comes from. `db/` is the closer match, since a DAO usually wraps a database. A wrapper around an external API is often called a *gateway*.

## Easy to mix up
- **`core/` or `utils/`:** ask whether you could copy the file into another application unchanged. If you could, it goes in `utils/`. If not, it is specific to this application. App-wide setup goes in `core/`, and its behaviour usually depends on environment variables. Business logic goes in `services/`. A helper that needs a setting can still go in `utils/` if it takes the value as an argument instead of importing `core/config.py`.
- **`core/auth.py`:** it can check a token, but it cannot look up a user, since that needs `db/` or `clients/`. Put the lookup in a service.
- **`logging.py` and `ssl.py` share names with standard library modules.** This is safe when you import them as `app.core.logging`. Running a file inside `core/` directly, e.g. `python app/core/config.py`, makes `import logging` pick up your file instead. Use `python -m app.core.config`.
