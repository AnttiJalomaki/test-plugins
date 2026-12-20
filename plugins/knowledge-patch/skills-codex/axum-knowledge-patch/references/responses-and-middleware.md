# Responses and middleware

## Response parts and bodies

### Custom status through axum-core response parts (unreleased)

Unreleased. An `IntoResponseParts` implementation can read the status with `ResponseParts::status` and change it through `status_mut`.

```rust
use axum_core::response::{IntoResponseParts, ResponseParts};
use http::StatusCode;
use std::convert::Infallible;

struct Created;

impl IntoResponseParts for Created {
    type Error = Infallible;

    fn into_response_parts(self, mut parts: ResponseParts) -> Result<ResponseParts, Self::Error> {
        *parts.status_mut() = StatusCode::CREATED;
        Ok(parts)
    }
}

async fn create() -> (Created, &'static str) {
    (Created, "created")
}
```

### Unknown response body size in axum-core (unreleased)

Unreleased. Use `Body::unknown` when constructing a `HEAD` response if the size of the corresponding `GET` body is unknown.

### Unit response body size in axum-core (unreleased)

Unreleased. Converting `()` to a response produces a body with an unknown size, which also affects standalone `HeaderMap` and `Extensions` responses. An automatic `Content-Length: 0` is no longer inferred for these responses.

### Unit as a no-op response part in axum-core

Starting in axum-core 0.4.3, `()` implements `IntoResponseParts`. A generic response tuple can use it when the only value to send is the body, as in `((), "ok")`.

### Chained byte buffer responses in axum-core

Axum-core 0.1.2 adds `IntoResponse` for `bytes::buf::Chain`, so a handler can return a chained buffer directly.

```rust
use axum_core::response::IntoResponse;
use bytes::{Buf, Bytes};

async fn handler() -> impl IntoResponse {
    Bytes::from_static(b"hello ").chain(Bytes::from_static(b"world"))
}
```

## Middleware and response headers

### Automatic content length after middleware (axum 0.8.0)

Axum defers setting `Content-Length` until after middleware runs. Middleware that adds a body can leave the automatic header unset.

### axum-extra option_layer response bodies (0.12.0)

Responses from services wrapped with `option_layer` now have body type `axum::body::Body`. Update any service bounds that still expect the original response body type.

### axum-extra Either as a Tower layer or service

Starting in 0.5.0, `Either` implements Tower's `Layer` and `Service` traits. Use it when two middleware or service branches need to share a concrete type.

## JSON, redirects, and internal errors

### Pretty erased JSON in axum-extra

Starting in 0.12.3, `ErasedJson::pretty` appends a newline to the response body. Include it in snapshots and exact body comparisons.

### Invalid axum redirect locations

From 0.8.5, constructing a `Redirect` with a location that cannot be encoded as a header succeeds. Converting that redirect into a response returns HTTP 500.

### Logging errors through axum-extra responses

From 0.10.0, `InternalServerError` logs the supplied error and returns HTTP 500.

## Downloads

### axum-extra download filename escaping

Starting in 0.12.6, `Attachment` and `FileStream` escape `"` and `\` in `Content-Disposition` filenames. Pass the original filename to the response constructor.

### axum-extra empty-file range responses

Starting in 0.12.3, `FileStream::try_range_response` handles empty files without an integer underflow. Use that release or later if a ranged download can target a zero-byte file.
