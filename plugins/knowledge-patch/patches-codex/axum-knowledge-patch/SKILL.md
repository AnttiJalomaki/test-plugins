---
name: axum-knowledge-patch
description: Axum
version: "0.8.0"
license: MIT
metadata:
  author: Nevaberry
---


# Axum compatibility guidance

Use this skill when migrating Axum applications or checking extractor, routing,
response, middleware, serving, and streaming compatibility. The references
provide the detailed guidance and examples for axum, axum-core, axum-extra,
and axum-macros.

## Reference index

| Reference | Topics |
| --- | --- |
| [Dependency and release compatibility](references/dependency-and-release-compatibility.md) | Cargo features, prost compatibility, minimum Rust versions, yanked dependencies |
| [Extractors and request bodies](references/extractors-and-request-bodies.md) | Optional extraction, Host, path and JSON parsing, body limits, multipart, rejection diagnostics |
| [Responses and middleware](references/responses-and-middleware.md) | Response parts, body sizes, content length, middleware, redirects, downloads |
| [Routing and serving](references/routing-and-serving.md) | Sync bounds, listeners, CONNECT, typed paths, typed queries, trailing-slash redirects |
| [WebSockets and streaming](references/websockets-and-streaming.md) | Upgrade routing, close frames, termination, subprotocols, SSE, JsonLines |

## Breaking changes and deprecations

### Handler bounds and path capture counts

Axum's `Router` and `MethodRouter` require `Sync` for stored handlers and Tower
services. When migrating a closure handler, check that its captured values
are `Sync`.

`Path<(A, B)>` and tuple-struct extractors require an exact capture count.
A route with three captures rejects `Path<(A, B)>` even if its first two
values deserialize successfully.

### Optional extractors must opt in

In axum 0.8, `Option<T>` is an extractor only if `T` implements
`OptionalFromRequestParts` or `OptionalFromRequest`. For optional authentication,
the implementation can return `Ok(None)` when credentials are absent and a
rejection for invalid credentials or a database error. Axum propagates that
rejection to the client.

Stable axum 0.8.0 supports `Query<T>` only as a required extractor;
`Option<Path<T>>` can reject malformed captures. `Option<Json<T>>` and
`Option<Extension<T>>` are supported starting in 0.8.3, and
`Option<Multipart>` starts in 0.8.5.

### Moved and removed APIs

To keep using `Host` after its move out of axum, add the `axum-extra`
dependency and import `axum_extra::extract::Host`.

Unreleased axum-extra: the next release removes `Host`, `Scheme`, and
`OptionalPath`, plus `HostRejection` and `FailedToResolveHost`.
`Host` and `Scheme` were deprecated in 0.12.4;
`OptionalPath` was deprecated in 0.10.0.

`Serve::tcp_nodelay` and `WithGracefulShutdown::tcp_nodelay` were removed.
Use `axum::serve::ListenerExt` to configure accepted TCP streams before serving.
`axum::serve` is generic over the listener and its I/O type.

The inherent `WebSocket::close` was removed. Send
`socket.send(Message::Close(None)).await?`, or pass a `CloseFrame` with a code
and reason in `Some`.

### axum-extra features and dependency compatibility

In axum-extra 0.12, remove `async-stream` from the dependency's feature list.
Enable `cached` for `Cached`, `optional-path` for `OptionalPath`, and
`with-rejection` for `WithRejection`. Handler, middleware, and routing utilities
require `handler`, `middleware`, and `routing`, respectively.

Use `prost = "0.14"` for message types passed to axum-extra's Protobuf
integration so they implement the matching `prost::Message` trait.
See the dependency reference for crate-specific Rust requirements and
yanked-release guidance.

### Middleware and response body changes

In axum-extra 0.12, services wrapped with `option_layer` return responses whose
body type is `axum::body::Body`. Update bounds expecting the original body type.

Axum defers setting `Content-Length` until after middleware runs.
Middleware that adds a body can leave the automatic header unset.

Unreleased axum-core: converting `()` to a response produces a body with an
unknown size. This also affects standalone `HeaderMap` and `Extensions`
responses; an automatic `Content-Length: 0` is no longer inferred.

## Extractor quick reference

### Parsing and rejection diagnostics

`Query` and `Form` use `serde_path_to_error`; parse rejections can include the
path of the failing field. For named path parameters, match
`ErrorKind::DeserializeError { key, value, message }` on
`FailedToDeserializePathParams::kind()` to obtain the parameter name,
input value, and deserializer message.

From axum 0.8.5, `Json<T>` rejects non-whitespace bytes after a valid JSON
document. Send a single document per request body.

With axum-extra 0.9.2 or later, use `is_missing()` on `TypedHeaderRejection`
or `TypedHeaderRejectionReason` to distinguish an absent header from an
invalid value.

Starting in axum-extra 0.9.3, enable `tracing` to log built-in extractor
rejections at trace level. With an environment-based filter, set
`RUST_LOG=axum::rejection=trace`.

### Body limits and multipart fields

Starting in axum-core 0.5.3, custom extractors can call `DefaultBodyLimit::apply`
on the mutable request before passing it to a buffering extractor.
The extractor reference includes the implementation example.

Starting in axum-extra 0.12.5, `JsonLines` enforces axum's default request body
limit. Configure `DefaultBodyLimit` for routes accepting larger
newline-delimited JSON streams.

Enable axum-extra's `multipart` feature to use `axum_extra::extract::Multipart`
from 0.10.0. Finish processing or drop the current field before calling
`next_field()` again; field exclusivity is checked at runtime.

Unreleased axum-extra: multipart `Content-Disposition` parameters are escaped,
and field names and filenames containing newlines are rejected.

## Routing and serving quick reference

### CONNECT and WebSocket upgrade routing

Use `routing::connect(handler)`, `routing::connect_service(service)`, or the
corresponding `MethodRouter` methods for CONNECT requests.
`MethodFilter::CONNECT` is available for method filters; axum 0.8.9 corrects
CONNECT endpoint registration in `MethodRouter`.

Register a `WebSocketUpgrade` handler with
`.route("/ws", axum::routing::any(ws_endpoint))` to accept HTTP/1.1 GET upgrades
and HTTP/2 extended CONNECT on the same path.

### Typed routing

Starting in axum-extra 0.12.6, `vpath!` rejects legacy `:var` and `*var`
captures at compile time. Use brace-style captures such as
`vpath!("/users/{id}")`.

Starting in axum-extra 0.12.3, `typed-routing` also enables `routing`, so a
separate `routing` feature entry can be omitted.

With axum-macros 0.5.1, `#[derive(TypedPath)]` works when
`OptionalFromRequestParts` is in scope. Upgrade the macros crate if that
trait import causes the derive to fail compilation.

Unreleased axum-extra: the typed routing API adds
`axum_extra::routing::RouterExt::typed_query`.

### Trailing-slash redirects

Unreleased axum-extra: `RouterExt::route_with_tsr` redirects only requests
whose method the supplied `MethodRouter` handles. Separate GET and POST
registrations on the same path can coexist because redirects are registered
by method. The routing reference includes an example.

## Response quick reference

Starting in axum-extra 0.12.3, `ErasedJson::pretty` appends a newline.
Include it in snapshots and exact body comparisons.

From axum 0.8.5, constructing a `Redirect` with a location that cannot be
encoded as a header succeeds; converting it into a response returns HTTP 500.

Starting in axum-extra 0.12.6, `Attachment` and `FileStream` escape quotes and
backslashes in `Content-Disposition` filenames. Pass the original filename
to the response constructor.

Unreleased axum-core: an `IntoResponseParts` implementation can read the status
with `ResponseParts::status` and change it through `status_mut`.
Use `Body::unknown` when constructing a `HEAD` response if the size of the
corresponding `GET` body is unknown. The response reference includes the
custom response-part implementation example.

## Streaming quick reference

From axum 0.8.5, SSE data fields can contain arbitrary bytes, including bytes
that cannot be represented in a Rust string. Disabling axum's `tokio` feature
leaves the `sse` module and `Sse` type available.

From axum 0.8.5, `WebSocket` implements `FusedStream`. Use `is_terminated()`
to check whether the stream ended in a loop that polls several streams.

From axum 0.8.9, inspect client subprotocol offers with
`WebSocketUpgrade::requested_protocols()` and select one with
`set_selected_protocol` before calling `on_upgrade`.
