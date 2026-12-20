# Responses and middleware

## Response status and headers

### Automatic content length is set after middleware
Version boundary: Changed in 0.8.0

Middleware can add a body without setting `Content-Length` itself because axum waits until after middleware to set it.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### Invalid redirect locations yield HTTP 500
Version boundary: Changed in 0.8.5

Constructing a `Redirect` with a location that is invalid as a header value succeeds. Converting it with `IntoResponse` returns HTTP 500.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

### Log an internal error and return HTTP 500
Version boundary: Added in 0.10.0

Use the `InternalServerError` response to log an internal error while sending HTTP 500 to the client.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### Custom response parts can set the HTTP status (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

An `IntoResponseParts` implementation can read the status with `ResponseParts::status` and set it through `ResponseParts::status_mut`. For example, `*parts.status_mut() = http::StatusCode::ACCEPTED;` sets HTTP 202.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Successful CONNECT responses drop framing headers
Version boundary: unversioned, documented as of 2026-12-21

Axum removes `Content-Length` and `Transfer-Encoding` when it removes the body from a successful `CONNECT` response.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

### `ForceStatusCode` applies when response parts fail
Version boundary: unversioned, documented as of 2026-12-21

`ForceStatusCode` applies its configured status even when response parts fail to convert.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

## Response bodies and middleware

### `option_layer` uses Axum’s response body type
Version boundary: Changed in 0.12.0

`option_layer` maps the wrapped service’s response body to `axum::body::Body`. Type bounds on the resulting service must account for that body type.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.0>

### Pretty JSON responses end with a newline
Version boundary: Changed in 0.12.3

`ErasedJson::pretty` appends a newline to the response body.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.3>

### Unit works as a no-op response part
Version boundary: Added in 0.4.3

`()` implements `IntoResponseParts`, so a response tuple such as `((), "ok")` can use it as an empty response part.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Chained byte buffers can be returned directly
Version boundary: Added in 0.1.2

`bytes::Chain<T, U>` implements `IntoResponse`, so a handler can return the result of `bytes::Buf::chain` as its response body.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Response bodies can declare an unknown size (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

`Body::unknown` models a body of unknown size, which can help when handling `HEAD` requests.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Unit responses have an unknown body size (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

Converting `()` with `IntoResponse` yields a body of unknown size. This also applies to conversions that delegate to it, including `HeaderMap` and `Extensions`.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

## File responses

### File range responses handle empty files
Version boundary: Changed in 0.12.3

`FileStream::try_range_response` can handle an empty file without triggering integer underflow.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.3>

### File response filenames escape quotes and backslashes
Version boundary: Changed in 0.12.6

`Attachment` and `FileStream` escape double quotes and backslashes in `Content-Disposition` filenames to prevent header parameter injection.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.6>

### `Attachment::filename` preserves non-ASCII names
Version boundary: unversioned, documented as of 2026-12-21

`Attachment::filename` retains UTF-8 filenames containing non-ASCII characters. It previously dropped those filenames.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>
