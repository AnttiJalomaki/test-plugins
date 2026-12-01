# Starlette

## Application registration, templates, and runtime requirements

### Declarative registration in Starlette 1.0

`Starlette` and `Router` remove `on_startup`, `on_shutdown`, `on_event()`, and `add_event_handler()`. Move setup and cleanup into `lifespan=`, and replace the removed `Router.startup()` and `Router.shutdown()` calls with lifespan management. Use `Route` and `WebSocketRoute` entries in `routes=` in place of the old decorators, and use the `Starlette` constructor's `exception_handlers=` and `middleware=` for handler and middleware registration. [Removal details](https://github.com/encode/starlette/pull/3117)

### Template configuration in Starlette 1.0

Install `jinja2` before importing `Jinja2Templates`, and pass a configured environment as `Jinja2Templates(env=env)` when migrating from `**env_options`. The legacy `TemplateResponse(name, context)` calling convention is removed, and `Jinja2Templates` enables autoescaping by default. [Template removals](https://github.com/encode/starlette/pull/3118) · [Autoescaping](https://github.com/encode/starlette/pull/3148)

### Template responses take the request directly

FastAPI 0.108.0 requires Starlette `>=0.29.0,<0.33.0` and updates the template call to pass the request directly, as in `templates.TemplateResponse(request=request, name="index.html", context={"title": "Home"})`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01080-2023-12-26)

### Python and dependency floors

Starlette 0.45.0 drops Python 3.8, and 0.50.0 drops Python 3.9. Starlette 0.42.0 raises the optional `httpx` and `python-multipart` minimums to 0.27.0 and 0.0.18 respectively, while 0.45.2 requires AnyIO 3.6.2 or newer. [Python 3.8](https://github.com/Kludex/starlette/pull/2823) · [Python 3.9](https://github.com/Kludex/starlette/pull/3061) · [HTTPX](https://github.com/Kludex/starlette/pull/2773) · [Multipart](https://github.com/Kludex/starlette/commit/0ba83959e609bbd460966f092287df1bbd564cc6) · [AnyIO](https://github.com/Kludex/starlette/pull/2833)

### Environment-file encoding

Starlette 0.49.0 lets `Config` read environment files in a specified encoding, for example `Config(env_file=".env", encoding="latin-1")`. [Release change](https://github.com/Kludex/starlette/pull/2996)

*Batch attribution: `starlette-release-history`, `fastapi-release-notes-part-003`.*

## Lifespan state and middleware

### Typed lifespan state

Starting in 0.52.0, define the state yielded by lifespan as a `TypedDict`, annotate the endpoint with `Request[State]`, and use key access to preserve the value type. Starlette 1.0 also supports `WebSocket[State]` with the same key access. [Request state](https://www.starlette.io/lifespan/#accessing-state) · [WebSocket state](https://github.com/encode/starlette/pull/3132)

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import TypedDict

from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import PlainTextResponse
from starlette.routing import Route

class State(TypedDict):
    message: str

@asynccontextmanager
async def lifespan(app: Starlette) -> AsyncIterator[State]:
    yield {"message": "Ready"}

async def homepage(request: Request[State]):
    return PlainTextResponse(request.state["message"])

app = Starlette(routes=[Route("/", homepage)], lifespan=lifespan)
```

### ExceptionMiddleware import

Starlette 0.45.0 removes the `starlette.exceptions.ExceptionMiddleware` import alias. Import it from `starlette.middleware.exceptions`. [Release change](https://github.com/Kludex/starlette/pull/2826)

### Route-local middleware

From 0.33.0, `Route`, `WebSocketRoute`, and `Router` accept `middleware=[Middleware(...)]` so middleware can be applied to a route or router. `Mount` also accepts that option from 0.21.0. [Route middleware](https://github.com/Kludex/starlette/pull/2349) · [Router middleware](https://github.com/Kludex/starlette/pull/2351) · [Mount middleware](https://github.com/Kludex/starlette/pull/1649)

### Reading request bodies in BaseHTTPMiddleware

From 0.28.0, a middleware dispatch function can call `await request.body()` before `await call_next(request)` and the downstream handler receives the buffered body. [Release change](https://github.com/Kludex/starlette/pull/1692)

### GZip middleware and streaming events

From 0.46.0, `GZipMiddleware` leaves server-sent events uncompressed and includes `Vary: Accept-Encoding` on responses eligible for compression. [SSE handling](https://github.com/Kludex/starlette/pull/2871) · [Vary handling](https://github.com/Kludex/starlette/pull/2865)

*Batch attribution: `starlette-release-history`.*

## CORS, cookies, and multipart requests

### Private-network CORS preflights

Starlette 0.51.0 adds `allow_private_network=True` to `CORSMiddleware` to opt in to browser preflights that request private-network access. [Release change](https://github.com/Kludex/starlette/pull/3065)

### Credentialed CORS echoes the origin

Starlette 1.0 sends an explicit `Access-Control-Allow-Origin` when credentials are allowed, including for requests matched by a wildcard origin rule. [Release change](https://github.com/encode/starlette/pull/3137)

### Multiple request cookie headers

Starting in 0.49.0, `Request.cookies` parses cookies across multiple `Cookie` header fields. [Release change](https://github.com/Kludex/starlette/pull/3029)

### Multipart field limits and upload spooling

Starting in 0.44.0, use `async with request.form(max_part_size=256 * 1024) as form:` to set the size limit in bytes for an individual non-file multipart field. In 0.46.0, the parser's separate `MultiPartParser.max_file_size` setting was renamed to `spool_max_size`, which controls when an uploaded file rolls from memory to disk. [Request form limit](https://github.com/Kludex/starlette/pull/2815) · [Spooling rename](https://github.com/Kludex/starlette/pull/2780)

*Batch attribution: `starlette-release-history`.*

## WebSocket denials and streaming file responses

### WebSocket handshake denial responses

Starlette 0.37.0 supports sending an HTTP denial response before accepting a WebSocket when the server supports the ASGI denial-response extension. Starlette 0.41.0 also allows raising `HTTPException` before acceptance, and 1.0 supports using `StreamingResponse` and `FileResponse` as denial responses. [Denial extension](https://github.com/Kludex/starlette/pull/2041) · [HTTP exceptions](https://github.com/Kludex/starlette/pull/2725) · [Streaming and file responses](https://github.com/encode/starlette/pull/3189)

### Streaming disconnects

From 0.42.0, awaiting a `StreamingResponse` in ASGI code can raise `starlette.requests.ClientDisconnect` when sending to a disconnected client. [Release change](https://github.com/Kludex/starlette/pull/2732)

### File responses and byte ranges

`FileResponse` supports HTTP byte ranges starting in 0.39.0. In 1.0, clients read the multipart media type from `Content-Type` for multiple ranges, and a 416 response includes the `bytes` unit in `Content-Range`. [Range support](https://github.com/Kludex/starlette/pull/2697) · [Multipart header](https://github.com/encode/starlette/pull/3142) · [1.0 release notes](https://www.starlette.io/release-notes/#100-march-22-2026)

### FileResponse infers the HTTP method

Remove the `method=` argument when upgrading `FileResponse` to 1.0. The response reads the method from the ASGI request scope. [Release change](https://github.com/encode/starlette/pull/3147)

### File responses can hand off paths to the server

Starlette 0.47.0 restores support for ASGI `pathsend`. Custom middleware that wraps file responses needs to account for `http.response.pathsend` events when the server advertises that extension. [Release change](https://github.com/Kludex/starlette/pull/2671)

*Batch attribution: `starlette-release-history`.*

## TestClient options

### TestClient redirect, peer address, and timeout options

Use `follow_redirects=False` in place of `allow_redirects=False`, which was removed in 0.43.0. Starlette 0.44.0 lets tests set the ASGI peer address with `TestClient(app, client=("192.0.2.10", 12345))`, and 0.46.0 deprecates passing `timeout` on test requests. [Redirect option](https://github.com/Kludex/starlette/pull/2808) · [Peer address](https://github.com/Kludex/starlette/pull/2810) · [Timeout deprecation](https://github.com/Kludex/starlette/pull/2840)

*Batch attribution: `starlette-release-history`.*
