# Routing and serving

## Routers and services

### Routed handlers and services require `Sync`
Version boundary: Changed in 0.8.0

Handlers and services added to `Router` or `MethodRouter` must implement `Sync`. A handler closure’s captures must allow the closure to satisfy that bound.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### Router service wrappers relax `Send` and `Sync` bounds
Version boundary: Changed in 0.8.7

`RouterAsService` and `RouterIntoService` have less restrictive implicit `Send` and `Sync` bounds.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.7>

### `MethodRouter` registers CONNECT endpoints correctly
Version boundary: Changed in 0.8.9

`MethodRouter` now stores a registered CONNECT endpoint in the slot used to dispatch CONNECT requests.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.9>

## Route paths and redirects

### `vpath!` requires brace-style captures
Version boundary: Changed in 0.12.6

`vpath!` rejects the deprecated `:var` and `*var` forms at compile time. Write a named capture with braces.

```rust
vpath!("/users/{id}")
```

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.6>

### Trailing-slash redirects follow the route’s methods (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

`RouterExt::route_with_tsr` redirects only the HTTP methods handled by its `MethodRouter`. You can register GET and POST separately at the same path without conflicting redirect registrations.

```rust
use axum::routing::{get, post};
use axum::Router;
use axum_extra::routing::RouterExt;

fn app() -> Router {
    Router::new()
        .route_with_tsr("/items", get(|| async { "list items" }))
        .route_with_tsr("/items", post(|| async { "create item" }))
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### `MatchedPath` for nested root routes
Version boundary: unversioned, documented as of 2026-12-21

For the root route of a router mounted with `nest_service`, `MatchedPath` omits the doubled or extra trailing slash.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

### Nested route prefixes can contain escaped braces
Version boundary: unversioned, documented as of 2026-12-21

`Router::nest` and `Router::nest_service` correctly strip the matching prefix from the request URI when the prefix pattern contains escaped braces.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

## Typed paths and queries

### `TypedPath` derives with `OptionalFromRequestParts` in scope
Version boundary: Changed in 0.5.1

You can now derive `TypedPath` while `OptionalFromRequestParts` is in scope. Previously, having the trait in scope could cause a compilation error.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-macros-v0.5.1>

### Typed paths support `WithRejection`
Version boundary: Added in 0.9.2

`WithRejection<P, R>` can wrap a typed path extractor and still implement `TypedPath`, so a typed route can use a custom rejection response.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### Typed query routing (unreleased)
Version boundary: unversioned, documented as of 2026-12-20

The `RouterExt` trait adds the `typed_query` method.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

### Empty typed queries omit the separator
Version boundary: unversioned, documented as of 2026-12-21

`TypedPath::with_query_params` omits the trailing `?` when the parameters serialize to an empty query, such as when every field serializes away because it is `None`.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>

## Listeners and connections

### TCP stream configuration moves to the listener
Version boundary: Changed in 0.8.0

`axum::serve` is generic over listener and I/O types. With `Serve::tcp_nodelay` and `WithGracefulShutdown::tcp_nodelay` removed, use `axum::serve::ListenerExt` to set properties on accepted TCP streams.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### `serve` enables `TCP_NODELAY` for TCP listeners
Version boundary: unversioned, documented as of 2026-12-21

`axum::serve` enables `TCP_NODELAY` on connections accepted from a `TcpListener`. Use `ListenerExt::tap_io` to turn it off.

```rust
use axum::{serve::ListenerExt, Router};
use tokio::net::TcpListener;

async fn run(listener: TcpListener) -> std::io::Result<()> {
    let listener = listener.tap_io(|stream| {
        stream.set_nodelay(false).expect("disable TCP_NODELAY");
    });
    axum::serve(listener, Router::new()).await
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

### Connection lifetime limits
Version boundary: unversioned, documented as of 2026-12-21

Use `Serve::connection_lifetime_limits` with `serve::ConnectionLifetimeLimits` to bound the lifetime of individual connections and force clients to rotate them. `serve::MaxConnectionAge` supports jitter and a grace period.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>
