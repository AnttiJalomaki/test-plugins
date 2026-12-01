# Frontend, CLI, and documentation

## Serving a frontend

### Frontend mounts on routers

Source: `fastapi-release-notes-part-001`.

FastAPI 0.138.0 allows an `APIRouter` to serve a built frontend through `router.frontend()`. Include the router in the application to expose the mount. [Release notes](https://fastapi.tiangolo.com/release-notes/#01380-2026-06-20)

```python
from fastapi import APIRouter, FastAPI

app = FastAPI()
router = APIRouter()
router.frontend("/", directory="dist")
app.include_router(router)
```

### Frontend route precedence

Source: `frontend-cli-and-protocol`.

FastAPI tries regular path operations before looking for frontend files, even when the path operation is registered on another router. [Frontend routing](https://fastapi.tiangolo.com/tutorial/frontend/#serve-a-frontend)

### Fallback methods, paths, and files

Source: `fastapi-release-notes-part-001`, `frontend-cli-and-protocol`.

Starting in FastAPI 0.138.2, only `GET` and `HEAD` requests are eligible for the frontend fallback. FastAPI 0.139.1 fixes fallback for paths containing dots, such as `/users/john.doe`. [Method handling](https://fastapi.tiangolo.com/release-notes/#01382-2026-06-29) · [Dotted paths](https://fastapi.tiangolo.com/release-notes/#01391-2026-07-16)

The default `fallback="auto"` picks `404.html` with status `404` when that file exists, then uses `index.html` for browser navigation if only that file exists. The `index.html` fallback requires an explicit `Accept` of `text/html` or `application/xhtml+xml`, so a missing asset requested with `Accept: */*` still returns `404`. [Automatic fallback](https://fastapi.tiangolo.com/tutorial/frontend/#fallback-auto) · [Client-side routing](https://fastapi.tiangolo.com/tutorial/frontend/#client-side-routing)

```python
from fastapi import FastAPI

app = FastAPI()
app.frontend("/", directory="dist", fallback="index.html")
```

Set `fallback=None` to return the normal `404` for missing files. [Disable fallback](https://fastapi.tiangolo.com/tutorial/frontend/#disable-fallback)

### Directory check timing

Source: `2026-08`, `frontend-cli-and-protocol`.

FastAPI 0.141.0 adds `check_dir="auto"` to `app.frontend()`. Use it to defer the frontend directory check during local development with `fastapi dev`.

```python
from fastapi import FastAPI

app = FastAPI()
app.frontend("/", directory="frontend/dist", check_dir="auto")
```

For a missing build directory, the default check warns when `FASTAPI_ENV=development` (set by `fastapi dev` if unset) and raises during app creation otherwise. Set `check_dir=True` to always check at app creation or `check_dir=False` to defer the check until request handling. [Directory checks](https://fastapi.tiangolo.com/tutorial/frontend/#check-directory)

### Frontend dependencies, middleware, tasks, and headers

Source: `2026-07`, `frontend-cli-and-protocol`, `2026-08`.

FastAPI 0.139.0 adds dependency support to `app.frontend()`. Attach a cookie authentication dependency to check the user's session before serving the frontend. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.139.0)

Frontend requests run through HTTP middleware and inherit dependencies declared on the application, on the router, and in `include_router(..., dependencies=[...])`. [Dependencies and middleware](https://fastapi.tiangolo.com/tutorial/frontend/#dependencies-and-middleware)

FastAPI 0.141.1 runs tasks that frontend dependencies register with `BackgroundTasks` and includes headers they set on the injected `Response` in the frontend response.

## Router inclusion and endpoint discovery

### Live router inclusion and route traversal

Source: `fastapi-release-notes-part-001`, `2026-10-fastapi-fastapi-release-notes`.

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

### Empty paths on prefixless routers

Source: `fastapi-release-notes-part-001`.

FastAPI 0.137.1 lets a router constructed with `APIRouter()` declare a path operation with `@router.get("")`. This is useful when `include_router(..., prefix="/items")` supplies the entire path. [Release notes](https://fastapi.tiangolo.com/release-notes/#01371-2026-06-15)

### A parameter shared by path and query routes

Source: `fastapi-release-notes-part-005`.

FastAPI 0.32.0 supports path templates in `include_router()` prefixes. Starting in 0.39.0, the same handler can use a parameter as optional query input on `/profile` and as required path input on `/users/{user_id}/profile`. [Router prefixes](https://fastapi.tiangolo.com/release-notes/#0320-2019-07-12) · [Parameter defaults](https://fastapi.tiangolo.com/release-notes/#0390-2019-09-29)

```python
from typing import Optional

from fastapi import APIRouter, FastAPI

app = FastAPI()
router = APIRouter()


@router.get("/profile")
def read_profile(user_id: Optional[str] = None):
    return {"user_id": user_id}


app.include_router(router)
app.include_router(router, prefix="/users/{user_id}")
```

### WebSockets on prefixed routers

Source: `fastapi-release-notes-part-004`.

FastAPI 0.75.2 fixes application of an `APIRouter` prefix to its WebSocket routes. A router created with `APIRouter(prefix="/chat")` can declare `@router.websocket("/connect")` to serve `/chat/connect`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0752-2022-04-17)

### Default response class during route inspection

Source: `fastapi-release-notes-part-004`.

FastAPI 0.62.0 can expose a `DefaultPlaceholder` as `route.response_class` in route inspection code. When the attribute holds a placeholder, read `route.response_class.value` to get the class it wraps. [Release notes](https://fastapi.tiangolo.com/release-notes/#0620-2020-11-29)

## CLI installation and application discovery

### Standard dependencies become opt-in

Source: `fastapi-release-notes-part-002`.

FastAPI 0.111.x installed the CLI and Uvicorn with the base package. Starting in 0.112.0, use the `standard` extra to install them, and invoke the CLI as a module with `python -m fastapi`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01120-2024-08-02)

```sh
pip install "fastapi[standard]"
python -m fastapi --help
```

### FastAPI Cloud CLI installation

Source: `2025-07`.

FastAPI 0.116.0 adds `fastapi-cloud-cli` to `fastapi[standard]`, enabling `fastapi deploy` for FastAPI Cloud. Use the `standard-no-fastapi-cloud-cli` extra to omit the Cloud CLI from a standard installation.

```sh
pip install "fastapi[standard-no-fastapi-cloud-cli]"
```

### FastAPI CLI entrypoint

Source: `frontend-cli-and-protocol`.

Set `entrypoint` under `[tool.fastapi]` in `pyproject.toml` to give the CLI and compatible editor and deployment tools a shared `module:object` import target. [CLI entrypoint configuration](https://fastapi.tiangolo.com/fastapi-cli/#configure-the-app-entrypoint-in-pyproject-toml)

```toml
[tool.fastapi]
entrypoint = "backend.main:app"
```

### Official FastAPI development skill

Source: `2026-11-fastapi-fastapi-release-notes`.

Run `uvx library-skills` in your project to install the official FastAPI skill for coding agents working with your installed FastAPI version. [FastAPI development guide](https://fastapi.tiangolo.com/ai-development/)

## Documentation and templates

### ReDoc 2.x becomes the default

Source: `2025-06`.

FastAPI 0.115.13 uses ReDoc 2.x for the built-in `/redoc` page. Customizations that depend on the bundled UI's markup should target ReDoc 2.x.

### External documentation for the API

Source: `2025-09`.

FastAPI 0.117.0 accepts `external_docs` on the application constructor and emits it as the top-level `externalDocs` object in OpenAPI. Supply a `url` and an optional `description`.

```python
from fastapi import FastAPI

app = FastAPI(external_docs={"url": "https://example.com/api-guide"})
```

### Template responses take the request directly

Source: `fastapi-release-notes-part-003`.

FastAPI 0.108.0 requires Starlette `>=0.29.0,<0.33.0` and updates the template call to pass the request directly, as in `templates.TemplateResponse(request=request, name="index.html", context={"title": "Home"})`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01080-2023-12-26)
