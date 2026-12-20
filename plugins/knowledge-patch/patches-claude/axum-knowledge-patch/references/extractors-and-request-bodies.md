# Extractors and request bodies

## Optional extraction

### Optional extractors must opt in
Version boundary: Changed in 0.8.0

To use `Option<T>` as a handler extractor, `T` must implement `OptionalFromRequestParts` or `OptionalFromRequest`. For example, `Option<AuthenticatedUser>` can yield `None` when a token is absent and still return an error response when the token is invalid or the database connection fails.

Source: <https://tokio.rs/blog/2025-01-01-announcing-axum-0-8-0>

### Optional paths can reject the request
Version boundary: Changed in 0.8.0

A handler with `Option<Path<T>>` can reject requests on path extraction errors that previously yielded `None`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### `Query` no longer supports optional extraction
Version boundary: Removed in 0.8.0

`Query<T>` loses its `OptionalFromRequestParts` implementation, so `Option<Query<T>>` is unavailable as a handler argument.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### `Json` and `Extension` support optional extraction
Version boundary: Added in 0.8.3

Handlers can use `Option<Json<T>>` and `Option<Extension<T>>`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.3>

### `Multipart` supports optional extraction
Version boundary: Added in 0.8.5

Handlers can use `Option<Multipart>`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

## `axum-extra` extractor deprecations and optional extraction

### Deprecated extractors removed (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

The deprecated `Host`, `Scheme`, and `OptionalPath` extractors have been removed from the unreleased code. This also removes `HostRejection`, whose sole variant was `FailedToResolveHost`.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `Host` and `Scheme` deprecation
Version boundary: Deprecated in 0.12.4

The `Host` and `Scheme` extractors are deprecated starting in 0.12.4.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `Host` supports optional extraction
Version boundary: Added in 0.10.2

`axum-extra` added optional extraction for `Host`, allowing `Option<axum_extra::extract::Host>` in a handler on versions that still provide the extractor.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `OptionalPath<T>` deprecation
Version boundary: Deprecated in 0.10.0

The standalone `OptionalPath<T>` extractor is deprecated starting in 0.10.0.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### axum-extra’s `Query` loses optional extraction
Version boundary: Removed in 0.10.0

The multi-value `axum_extra::extract::Query<T>` loses its `OptionalFromRequestParts` implementation. Handlers can no longer take it as `Option<axum_extra::extract::Query<T>>`.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

## Path, query, and form deserialization

### Tuple path extraction checks the capture count
Version boundary: Changed in 0.8.0

When `Path<T>` deserializes a tuple or tuple struct, the number of route captures must match its arity exactly. A route with two captures rejects `Path<(u64,)>`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### Query and form errors identify failing fields
Version boundary: Changed in 0.8.0

`Query` and `Form` use `serde_path_to_error` to report which field failed to deserialize.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### Named path errors expose the offending value
Version boundary: Added in 0.8.0

For a named path parameter parse error, `FailedToDeserializePathParams::kind()` can report `ErrorKind::DeserializeError` with the `key`, `value`, and `message`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### Path extractors return errors for unsupported values
Version boundary: unversioned, documented as of 2026-12-21

`Path` and `InnerPath` return an extraction error when a key-value pair contains an unsupported tuple or array value. This case previously panicked.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

## JSON request bodies

### JSON bodies reject trailing data
Version boundary: Changed in 0.8.5

The `Json` extractor rejects bodies with trailing data after the JSON document, such as two concatenated JSON objects.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

### `JsonDeserializer` rejects trailing data
Version boundary: unversioned, documented as of 2026-12-21

Axum-extra’s `JsonDeserializer` rejects non-whitespace after the first JSON value.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

## Request body limits

### Custom extractors can change the default body limit
Version boundary: Added in 0.5.3

Use `DefaultBodyLimit::apply` inside a custom extractor to change the request’s default body limit before calling an extractor that observes it.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Body limits can be defined in constants
Version boundary: Changed in 0.4.4

Both `DefaultBodyLimit::max` and `DefaultBodyLimit::disable` can be called in a `const` context.

```rust
use axum_core::extract::DefaultBodyLimit;

const LIMIT: DefaultBodyLimit = DefaultBodyLimit::max(64 * 1024);
```

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Multipart body limit errors are specific
Version boundary: Changed in 0.12.6

Exceeding the multipart body limit returns an error message specific to that condition.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.6>

### `JsonLines` respects the default body limit
Version boundary: Changed in 0.12.5

The default request body limit now applies when `JsonLines` extracts newline-delimited JSON.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `Multipart` reports 413 through multiple body limits
Version boundary: unversioned, documented as of 2026-12-21

The `Multipart` extractors in axum and axum-extra return `413 Payload Too Large` when a request exceeds a body limit even if the body has been limited more than once.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>, <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

## Multipart fields

### Multipart field names and filenames reject newlines (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

Multipart handling escapes `Content-Disposition` parameters and rejects newlines in field names and filenames.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### axum-extra’s `Multipart` checks field exclusivity at runtime
Version boundary: Added in 0.7.0

Only one field can be active at a time. The `axum-extra` extractor enforces that rule at runtime, so the caller must drop the current field before advancing.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

## Custom extraction and rejections

### `BytesMut` ignores non-data frames (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

When extracting from a custom request body, `BytesMut` skips non-data frames such as trailers, matching the `Bytes` extractor.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Rejection display includes the underlying error
Version boundary: Changed in 0.5.0

The `Display` implementation for rejections generated by `define_rejection!` includes the inner error’s display text when present, matching `body_text()`.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

### Trace built-in extractor rejections
Version boundary: Added in 0.9.3

Enable the `axum-extra` Cargo feature `tracing` and set the log filter to `axum::rejection=trace` to log built-in extractor rejections.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `Cached` uses the wrapped extractor’s rejection
Version boundary: Changed in 0.2.0

`<Cached<T> as FromRequest>::Rejection` is `T::Rejection`. With `CachedRejection` removed, match the wrapped extractor’s rejection directly.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>
