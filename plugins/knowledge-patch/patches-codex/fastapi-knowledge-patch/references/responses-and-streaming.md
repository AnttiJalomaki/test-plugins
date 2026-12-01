# Responses and streaming

## JSON serialization and response models

### Pydantic serialization replaces specialized JSON response classes

Source: `2026-02`.

FastAPI 0.131.0 deprecates `ORJSONResponse` and `UJSONResponse`. To migrate, remove the custom response class and declare a return type or `response_model` so the default response uses the Pydantic JSON serialization added in 0.130.0. [Serialization](https://fastapi.tiangolo.com/release-notes/#01300-2026-02-22) · [Deprecation](https://fastapi.tiangolo.com/release-notes/#01310-2026-02-22)

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str


@app.get("/item")
def read_item() -> Item:
    return Item(name="Book")
```

### Response models with an explicit JSON response class

Source: `streaming-and-responses`.

When a route declares `response_class=JSONResponse` and returns ordinary data, FastAPI applies the response model and passes JSON-compatible content to `JSONResponse`. The response class handles encoding that content to bytes. [JSON responses](https://fastapi.tiangolo.com/advanced/custom-response/#json-responses)

### Response-model options for returned iterables

Source: `2026-08`.

FastAPI 0.140.11 applies `response_model_*` options when an endpoint returns an `Iterable[T]` as a regular response. This route returns `[{"name":"Book"}]`.

```python
from collections.abc import Iterable

from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str
    in_stock: bool = True


@app.get("/items", response_model_exclude_defaults=True)
def list_items() -> Iterable[Item]:
    return [Item(name="Book")]
```

### Default exclusion inside dictionaries

Source: `2026-08`.

FastAPI 0.140.9 propagates `jsonable_encoder(..., exclude_defaults=True)` to dictionary keys and values. Default-valued fields are therefore omitted from Pydantic models encoded inside dictionaries.

### Default factories on Pydantic V1 response fields

Source: `2025-09`.

FastAPI 0.117.0 honors `Field(default_factory=...)` when a field is missing from data validated against a Pydantic V1 response model.

### Encoder configuration on Pydantic V1 models

Source: `2025-09`.

FastAPI 0.117.0 preserves a Pydantic V1 model's configured `json_encoders` when calling `jsonable_encoder()`. Passing a per-call `custom_encoder` leaves subsequent encodes of the model unaffected.

### Response models validate None

Source: `fastapi-release-notes-part-004`.

Starting in FastAPI 0.80.0, returning `None` from a route whose `response_model` excludes it causes an internal server error. Declare `response_model=Optional[Item]` if JSON `null` is a valid result. [Release notes](https://fastapi.tiangolo.com/release-notes/#0800-2022-08-23)

### Response validation for objects with attributes

Source: `fastapi-release-notes-part-005`.

Starting in FastAPI 0.30.0, response-model validation receives the object returned by the handler directly. When upgrading a handler that returns an ORM record or another attribute-based object, set `orm_mode = True` in the response model's inner `Config` class. [Release notes](https://fastapi.tiangolo.com/release-notes/#0300-2019-06-20)

### Response subclass filtering with default exclusion

Source: `fastapi-release-notes-part-005`.

FastAPI 0.37.0 fixes a leak of fields from a returned subclass of the declared response model when the legacy `skip_defaults` option is enabled. [Release notes](https://fastapi.tiangolo.com/release-notes/#0370-2019-08-31)

### Renamed flags for excluding unset fields

Source: `fastapi-release-notes-part-004`.

FastAPI 0.61.0 removes `response_model_skip_defaults` from route decorators and `skip_defaults` from `jsonable_encoder()`. Use `response_model_exclude_unset=True` on the decorator or `jsonable_encoder(item, exclude_unset=True)` when encoding directly. [Release notes](https://fastapi.tiangolo.com/release-notes/#0610-2020-08-09)

### Explicit JSONResponse content

Source: `fastapi-release-notes-part-004`.

FastAPI 0.77.0 upgrades Starlette to 0.19.0, which requires the `content` argument when constructing a `JSONResponse`. Pass `JSONResponse(content=None)` to return JSON `null`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0770-2022-05-10)

## JSON Lines and raw streams

### Generator routes and JSON Lines item schemas

Source: `2026-02`, `streaming-and-responses`.

Starting in FastAPI 0.134.0, a path operation can yield items to send one JSON value per line. Set `response_class=StreamingResponse` on a generator route to send raw chunks. [Release notes](https://fastapi.tiangolo.com/release-notes/#01340-2026-02-27)

```python
from collections.abc import AsyncIterable

from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


@app.get("/items")
async def stream_items() -> AsyncIterable[dict[str, int]]:
    yield {"id": 1}
    yield {"id": 2}


@app.get("/data", response_class=StreamingResponse)
async def stream_data() -> AsyncIterable[bytes]:
    yield b"first chunk"
    yield b"second chunk"
```

JSON Lines responses use `application/jsonl`. Annotate an async generator with `AsyncIterable[T]` or a sync generator with `Iterable[T]` to validate, filter, document, and serialize each item as `T`, or omit the annotation to use `jsonable_encoder()`. [JSON Lines tutorial](https://fastapi.tiangolo.com/tutorial/stream-json-lines/#stream-json-lines-with-fastapi)

### Raw stream content types

Source: `streaming-and-responses`.

A raw generator route’s return annotation is optional and serves type checkers only. Set `media_type` on a `StreamingResponse` subclass and use it as the route’s `response_class` to supply a `Content-Type` header. [Raw streaming guide](https://fastapi.tiangolo.com/advanced/stream-data/#no-annotation) · [Media type example](https://fastapi.tiangolo.com/advanced/stream-data/#a-custom-pngstreamingresponse)

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


class BinaryStream(StreamingResponse):
    media_type = "application/octet-stream"


@app.get("/data", response_class=BinaryStream)
def stream_data():
    yield b"first chunk"
```

### Stream item types on included routers

Source: `2026-08`.

FastAPI 0.140.8 preserves a streaming route's item type when the route is registered through `include_router()`.

### Status codes for SSE and JSON Lines streams

Source: `2026-08`.

FastAPI 0.140.13 honors the route decorator's `status_code` for Server-Sent Events and JSON Lines streaming responses.

### Non-finite floats in streams

Source: `2026-10-fastapi-fastapi-release-notes`.

FastAPI 0.143.3 fixes serialization of NaN and infinity in JSON Lines and Server-Sent Events payloads. [Release change](https://github.com/fastapi/fastapi/pull/16509)

## Server-Sent Events

### SSE routes and JSON payloads

Source: `2026-03`, `streaming-and-responses`.

FastAPI 0.135.0 adds built-in Server-Sent Events (SSE) support for streaming updates from a path operation to clients over HTTP. [Release notes](https://fastapi.tiangolo.com/release-notes/#01350-2026-03-01) · [SSE tutorial](https://fastapi.tiangolo.com/tutorial/server-sent-events/)

Use `response_class=EventSourceResponse` from `fastapi.sse` on a generator route, including POST routes, to send each yielded item as JSON in an SSE `data:` field. Annotate the generator with `AsyncIterable[T]` or `Iterable[T]` for item validation, serialization, and OpenAPI documentation, or omit the annotation to use `jsonable_encoder()`. [SSE tutorial](https://fastapi.tiangolo.com/tutorial/server-sent-events/#stream-sse-with-fastapi) · [SSE with POST](https://fastapi.tiangolo.com/tutorial/server-sent-events/#sse-with-post)

```python
from collections.abc import AsyncIterable

from fastapi import FastAPI
from fastapi.sse import EventSourceResponse

app = FastAPI()


@app.post("/progress", response_class=EventSourceResponse)
async def stream_progress() -> AsyncIterable[dict[str, int]]:
    yield {"percent": 25}
```

### SSE fields and literal payloads

Source: `streaming-and-responses`.

Yield `ServerSentEvent` from `fastapi.sse` to set `event`, `id`, `retry` in milliseconds, or `comment`. Use `data` for JSON encoding and `raw_data` for literal text, with at most one payload field per event. [Event fields](https://fastapi.tiangolo.com/tutorial/server-sent-events/#serversentevent) · [Raw data](https://fastapi.tiangolo.com/tutorial/server-sent-events/#raw-data)

```python
from collections.abc import AsyncIterable

from fastapi import FastAPI
from fastapi.sse import EventSourceResponse, ServerSentEvent

app = FastAPI()


@app.get("/updates", response_class=EventSourceResponse)
async def stream_updates() -> AsyncIterable[ServerSentEvent]:
    yield ServerSentEvent(data={"ready": True}, event="update", id="1", retry=5000)
    yield ServerSentEvent(raw_data="[DONE]", event="done")
```

### SSE keepalive and proxy headers

Source: `streaming-and-responses`.

FastAPI sends a `ping` comment every 15 seconds while the stream is idle and sets `Cache-Control: no-cache` and `X-Accel-Buffering: no` to control caching and proxy buffering. [SSE defaults](https://fastapi.tiangolo.com/tutorial/server-sent-events/#technical-details)

### Validation of outgoing SSE fields

Source: `fastapi-release-notes-part-001`.

FastAPI 0.136.2 validates outgoing Server-Sent Event fields. Applications that generate malformed field values need to correct them before upgrading. [Release notes](https://fastapi.tiangolo.com/release-notes/#01362-2026-05-23)

## Bodyless responses

### None return annotations for bodyless responses

Source: `2025-09`.

FastAPI 0.117.0 accepts `-> None` on a route with a bodyless status such as `204 No Content`.

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/acknowledge", status_code=204)
def acknowledge() -> None:
    return None
```

### Bodyless HTTP 205 responses

Source: `fastapi-release-notes-part-003`.

Starting in FastAPI 0.109.1, FastAPI treats `205 Reset Content` as bodyless. For routes declared with `status_code=205`, omit the response model and return no payload. [Release notes](https://fastapi.tiangolo.com/release-notes/#01091-2024-02-03)

### Empty responses for 1xx, 204, and 304

Source: `fastapi-release-notes-part-004`.

FastAPI 0.79.0 strips automatically generated response bodies for `1xx`, `204`, and `304` status codes. This release removes `fastapi.openapi.constants.STATUS_CODES_WITH_NO_BODY` and moves the check to a function in `fastapi.utils`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0790-2022-07-14)

## Files, exceptions, and response declarations

### Returning a path for FileResponse

Source: `fastapi-release-notes-part-004`.

FastAPI 0.66.0 lets a route declared with `response_class=FileResponse` return a filesystem path directly. [Release notes](https://fastapi.tiangolo.com/release-notes/#0660-2021-07-04)

```python
from fastapi import FastAPI
from fastapi.responses import FileResponse

app = FastAPI()


@app.get("/report", response_class=FileResponse)
def read_report():
    return "report.pdf"
```

### HTTPException header mappings

Source: `2025-12`.

FastAPI 0.128.7 types `HTTPException.headers` as `Mapping[str, str]`, so typed callers can pass read-only mappings such as `MappingProxyType` directly. [Release change](https://github.com/fastapi/fastapi/pull/12997)

### HTTPException in custom middleware

Source: `fastapi-release-notes-part-004`.

FastAPI 0.81.0 added propagation of `HTTPException` raised by custom middleware. [Release notes](https://fastapi.tiangolo.com/release-notes/#0810-2022-08-26)

### Response class decorator keyword

Source: `fastapi-release-notes-part-005`.

FastAPI 0.19.0 renames the route decorator keyword `content_type` to `response_class`, as in `@app.get("/report", response_class=HTMLResponse)`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0190-2019-04-26)
