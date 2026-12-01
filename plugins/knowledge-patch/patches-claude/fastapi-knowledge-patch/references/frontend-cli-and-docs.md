# Frontend, CLI, and documentation

## Frontend registration and fallback routing

### Frontend mounts on routers

FastAPI 0.138.0 allows an `APIRouter` to serve a built frontend through `router.frontend()`. Include the router in the application to expose the mount. [Release notes](https://fastapi.tiangolo.com/release-notes/#01380-2026-06-20)

```python
from fastapi import APIRouter, FastAPI

app = FastAPI()
router = APIRouter()
router.frontend("/", directory="dist")
app.include_router(router)
```

### Frontend route precedence

FastAPI tries regular path operations before looking for frontend files, even when the path operation is registered on another router. [Frontend routing](https://fastapi.tiangolo.com/tutorial/frontend/#serve-a-frontend)

### Frontend fallback files and eligible requests

The default `fallback="auto"` picks `404.html` with status `404` when that file exists, then uses `index.html` for browser navigation if only that file exists. The `index.html` fallback requires an explicit `Accept` of `text/html` or `application/xhtml+xml`, so a missing asset requested with `Accept: */*` still returns `404`. [Automatic fallback](https://fastapi.tiangolo.com/tutorial/frontend/#fallback-auto) · [Client-side routing](https://fastapi.tiangolo.com/tutorial/frontend/#client-side-routing)

```python
from fastapi import FastAPI

app = FastAPI()
app.frontend("/", directory="dist", fallback="index.html")
```

Set `fallback=None` to return the normal `404` for missing files. [Disable fallback](https://fastapi.tiangolo.com/tutorial/frontend/#disable-fallback)

Starting in FastAPI 0.138.2, only `GET` and `HEAD` requests are eligible for the frontend fallback. FastAPI 0.139.1 fixes fallback for paths containing dots, such as `/users/john.doe`. [Method handling](https://fastapi.tiangolo.com/release-notes/#01382-2026-06-29) · [Dotted paths](https://fastapi.tiangolo.com/release-notes/#01391-2026-07-16)

*Batch attribution: `fastapi-release-notes-part-001`, `frontend-cli-and-protocol`.*

## Frontend directory checks and dependencies

### Frontend directory check timing

FastAPI 0.141.0 adds `check_dir="auto"` to `app.frontend()`. Use it to defer the frontend directory check during local development with `fastapi dev`.

```python
from fastapi import FastAPI

app = FastAPI()
app.frontend("/", directory="frontend/dist", check_dir="auto")
```

For a missing build directory, the default check warns when `FASTAPI_ENV=development` (set by `fastapi dev` if unset) and raises during app creation otherwise. Set `check_dir=True` to always check at app creation or `check_dir=False` to defer the check until request handling. [Directory checks](https://fastapi.tiangolo.com/tutorial/frontend/#check-directory)

### Frontend dependencies and HTTP middleware

FastAPI 0.139.0 adds dependency support to `app.frontend()`. Attach a cookie authentication dependency to check the user's session before serving the frontend. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.139.0)

Frontend requests run through HTTP middleware and inherit dependencies declared on the application, on the router, and in `include_router(..., dependencies=[...])`. [Dependencies and middleware](https://fastapi.tiangolo.com/tutorial/frontend/#dependencies-and-middleware)

### Background tasks and headers from frontend dependencies

FastAPI 0.141.1 runs tasks that frontend dependencies register with `BackgroundTasks` and includes headers they set on the injected `Response` in the frontend response.

*Batch attribution: `2026-08`, `frontend-cli-and-protocol`, `2026-07`.*

## Router traversal and metadata

### Router inclusion, traversal, and metadata

Starting in FastAPI 0.137.0, routes added after `include_router()` are visible to the application, and `router.routes` can contain nested router entries. For tools that previously iterated over `router.routes` to find all endpoints, FastAPI 0.137.2 adds `iter_route_contexts()`. [Router inclusion](https://fastapi.tiangolo.com/release-notes/#01370-2026-06-14) · [Route traversal](https://fastapi.tiangolo.com/release-notes/#01372-2026-06-18)

```python
from fastapi import APIRouter, FastAPI

app = FastAPI()
router = APIRouter()
app.include_router(router)


@router.get("/health")
def health():
    return {"ok": True}
```

Use 0.143.1 or later if your tooling reads metadata for included routes through `iter_route_contexts()`. [Release change](https://github.com/fastapi/fastapi/pull/16484)

### Default response class during route inspection

FastAPI 0.62.0 can expose a `DefaultPlaceholder` as `route.response_class` in route inspection code. When the attribute holds a placeholder, read `route.response_class.value` to get the class it wraps. [Release notes](https://fastapi.tiangolo.com/release-notes/#0620-2020-11-29)

*Batch attribution: `fastapi-release-notes-part-001`, `2026-10-fastapi-fastapi-release-notes`, `fastapi-release-notes-part-004`.*

## CLI, API documentation, and development tools

### FastAPI CLI entrypoint

Set `entrypoint` under `[tool.fastapi]` in `pyproject.toml` to give the CLI and compatible editor and deployment tools a shared `module:object` import target. [CLI entrypoint configuration](https://fastapi.tiangolo.com/fastapi-cli/#configure-the-app-entrypoint-in-pyproject-toml)

```toml
[tool.fastapi]
entrypoint = "backend.main:app"
```

### ReDoc 2.x becomes the default

FastAPI 0.115.13 uses ReDoc 2.x for the built-in `/redoc` page. Customizations that depend on the bundled UI's markup should target ReDoc 2.x.

### External documentation for the API

FastAPI 0.117.0 accepts `external_docs` on the application constructor and emits it as the top-level `externalDocs` object in OpenAPI. Supply a `url` and an optional `description`.

```python
from fastapi import FastAPI

app = FastAPI(external_docs={"url": "https://example.com/api-guide"})
```

### Official FastAPI development skill

Run `uvx library-skills` in your project to install the official FastAPI skill for coding agents working with your installed FastAPI version. [FastAPI development guide](https://fastapi.tiangolo.com/ai-development/)

*Batch attribution: `frontend-cli-and-protocol`, `2025-06`, `2025-09`, `2026-11-fastapi-fastapi-release-notes`.*
