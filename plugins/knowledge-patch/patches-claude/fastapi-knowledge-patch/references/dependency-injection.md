# Dependency injection

## Resource lifetime and cleanup

### Cleanup scope for yield dependencies

FastAPI 0.121.0 adds `scope` to `Depends()` for dependencies that use `yield`. Use `scope="function"` for teardown after the path operation returns and before FastAPI sends the response (including parameterless top-level dependencies as of 0.121.1), or `scope="request"` for teardown after the response is sent.

```python
from io import StringIO
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def get_buffer():
    with StringIO("ready") as buffer:
        yield buffer


@app.get("/status")
def status(buffer: Annotated[StringIO, Depends(get_buffer, scope="function")]):
    return {"status": buffer.read()}
```

### Scopes for nested yield dependencies

A request-scoped `yield` dependency can use a `yield` sub-dependency only if the sub-dependency is also request-scoped. A function-scoped `yield` dependency can use either scope, so a sub-dependency can stay open through the cleanup of the dependency that uses it. [Scope for sub-dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/#scope-for-sub-dependencies)

### Resource lifetime during streaming

FastAPI 0.118.0 runs teardown for dependencies with `yield` after sending the response and keeps uploaded files open until then. A `StreamingResponse` iterator can read from an `UploadFile` or use a resource yielded by a dependency while it streams the body.

### Early yield cleanup and background tasks

FastAPI 0.106.0 moves cleanup for `yield` dependencies before the response is sent, allowing a teardown `HTTPException` to determine the response. On 0.106.0 through 0.117.x, pass IDs or other independent data to background tasks and open resources such as database sessions inside the task. [Release notes](https://fastapi.tiangolo.com/release-notes/#01060-2023-12-25)

### Exceptions caught by yield dependencies

FastAPI 0.110.0 removed automatic forwarding of exceptions caught in a dependency with `yield`. Use bare `raise` after logging or rollback to propagate the original exception. [Exception handling in yield dependencies](https://fastapi.tiangolo.com/advanced/advanced-dependencies/#dependencies-with-yield-and-except-technical-details)

### Dependency cleanup on cancellation

FastAPI 0.162.5 fixes cleanup of synchronous dependencies on cancellation. Use 0.162.7 or later for the corresponding fix to async `yield` dependencies. [Synchronous cleanup](https://github.com/fastapi/fastapi/pull/16734) · [Asynchronous cleanup](https://github.com/fastapi/fastapi/pull/16739)

### Yield dependency cleanup under load

FastAPI 0.82.0 lets the cleanup of synchronous dependencies with `yield` run even when the thread pool capacity limiter is saturated. This fixes deadlocks when cleanup needs to return a database connection to its pool. [Release notes](https://fastapi.tiangolo.com/release-notes/#0820-2022-09-04)

### Context variables in yield dependencies

FastAPI 0.74.0 preserves the context across `yield` in async dependencies. A dependency can call `token = state.set(value)` before yielding and `state.reset(token)` in its `finally` block. [Release notes](https://fastapi.tiangolo.com/release-notes/#0740-2022-02-17)

*Batch attribution: `2025-11`, `dependency-lifecycle`, `2025-09`, `fastapi-release-notes-part-003`, `2026-11-fastapi-fastapi-release-notes`, `fastapi-release-notes-part-004`.*

## Dependency concurrency, cache, and scopes

### Dependency concurrency limits

FastAPI 0.163.0 adds `Depends(max_concurrency=...)` to cap concurrent use of a dependency. [Release change](https://github.com/fastapi/fastapi/pull/16746)

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


async def get_status() -> str:
    return "ready"


@app.get("/")
async def read_status(
    status: Annotated[str, Depends(get_status, max_concurrency=4)],
):
    return {"status": status}
```

### Cache reuse for unscoped dependencies

FastAPI 0.123.0 restores request-local cache reuse for dependencies whose dependency trees use no scopes.

### Scopes in nested security dependencies

FastAPI 0.122.1 fixes propagation of security scopes through nested dependencies. FastAPI 0.123.8 fixes OAuth2 scope declarations and scheme deduplication in OpenAPI, and 0.123.9 covers additional cases such as a scoped parent with a child security scheme that declares no scopes.

*Batch attribution: `2026-11-fastapi-fastapi-release-notes`, `2025-11`.*

## Dependency declarations and callable inspection

### Partial and wrapped callables

FastAPI 0.123.5 accepts `functools.partial()` in `Depends()` and resolves forward references on functions decorated with `functools.wraps()`. FastAPI 0.123.6 fixes combinations of wrapping and partial application for synchronous and asynchronous functions and classes used as dependencies or path operations.

```python
from functools import partial
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def format_name(prefix: str, name: str) -> str:
    return prefix + name


@app.get("/hello")
def greet(message: Annotated[str, Depends(partial(format_name, "Hello "))]):
    return {"message": message}
```

### Class dependencies that define `__call__`

FastAPI 0.123.10 fixes using `Depends(MyClass)` to inject a newly constructed instance when `MyClass` defines `__call__`.

### Inferred generic dependencies

FastAPI 0.110.1 fixes argument-less `Depends()` for parameterized generic classes. The parameter annotation can supply the dependency. [Release notes](https://fastapi.tiangolo.com/release-notes/#01101-2024-04-02)

```python
from typing import Generic, TypeVar

from fastapi import Depends, FastAPI
from typing_extensions import Annotated

app = FastAPI()
T = TypeVar("T")


class Store(Generic[T]):
    def __init__(self, namespace: str = "public"):
        self.namespace = namespace


@app.get("/store")
def read_store(store: Annotated[Store[int], Depends()]):
    return {"namespace": store.namespace}
```

### Response objects supplied by dependencies

FastAPI 0.128.2 accepts `Annotated[Response, Depends(...)]` so a dependency can supply the object for a `Response`-typed parameter. [Release change](https://github.com/fastapi/fastapi/pull/14794)

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Response

app = FastAPI()

def make_message() -> Response:
    return Response("ready", media_type="text/plain")

@app.get("/message")
def message(response: Annotated[Response, Depends(make_message)]) -> Response:
    return response
```

### One dependency for HTTP and WebSocket connections

Starting in FastAPI 0.61.0, a dependency can declare an `HTTPConnection` parameter to access application state from either an HTTP request or a WebSocket. Use `Depends(get_region)` on either kind of route after setting `app.state.region`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0610-2020-08-09)

```python
from starlette.requests import HTTPConnection


def get_region(connection: HTTPConnection):
    return connection.app.state.region
```

### Hashable dependency markers

Starting in FastAPI 0.121.3, the objects returned by `Depends()` and `Security()` are hashable, so tooling can use them as dictionary keys or set members.

### Parameter and dependency marker factories

Starting in FastAPI 0.22.0, the top-level `Path`, `Query`, `Header`, `Cookie`, `Body`, `Form`, `File`, `Depends`, and `Security` imports are factories that return marker instances. Use the underlying marker classes when subclassing or calling `isinstance()`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0220-2019-05-16)

*Batch attribution: `2025-11`, `fastapi-release-notes-part-003`, `2025-12`, `fastapi-release-notes-part-004`, `fastapi-release-notes-part-005`.*

## Application and router lifespans

### Lifespan hooks for mounted applications

FastAPI runs startup and shutdown hooks only for the main application. Put setup and cleanup that mounted applications depend on in the main application's lifespan. [Sub-applications](https://fastapi.tiangolo.com/advanced/events/#sub-applications)

### Lifespans on nested routers

Starting in FastAPI 0.112.2, `include_router()` merges lifespan contexts from included routers, including routers nested through another router. Use `APIRouter(lifespan=...)` to run a router's setup and cleanup with the application's lifespan. [Release notes](https://fastapi.tiangolo.com/release-notes/#01122-2024-08-24)

```python
from contextlib import asynccontextmanager

from fastapi import APIRouter, FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.ready = True
    try:
        yield
    finally:
        app.state.ready = False


child = APIRouter(lifespan=lifespan)
parent = APIRouter()
parent.include_router(child)

app = FastAPI()
app.include_router(parent)
```

### Router lifecycle callbacks

FastAPI 0.128.6 fixes callback handling for `APIRouter(on_startup=..., on_shutdown=...)`. [Release change](https://github.com/fastapi/fastapi/pull/14873)

*Batch attribution: `dependency-lifecycle`, `fastapi-release-notes-part-002`, `2025-12`.*
