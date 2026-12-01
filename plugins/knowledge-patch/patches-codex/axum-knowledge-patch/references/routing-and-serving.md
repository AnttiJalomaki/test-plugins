# Routing and serving

## Router bounds and listener configuration

### Sync requirements for routed handlers and services (axum 0.8.0)

`Router` and `MethodRouter` now require `Sync` for the handlers and Tower services they store. When migrating a closure handler, check that its captured values are `Sync`.

### TCP options on the listener (axum 0.8.0)

`axum::serve` is generic over the listener and its I/O type. With `Serve::tcp_nodelay` and `WithGracefulShutdown::tcp_nodelay` removed, use `axum::serve::ListenerExt` to configure accepted TCP streams before serving them.

## CONNECT method registration

### Axum CONNECT routing (0.8.0)

Use `routing::connect(handler)`, `routing::connect_service(service)`, or the corresponding `MethodRouter` methods to route CONNECT requests. `MethodFilter::CONNECT` is available for method filters, and 0.8.9 corrects CONNECT endpoint registration in `MethodRouter`.

### Typed CONNECT routes in axum-extra

Use `RouterExt::typed_connect` to register a CONNECT handler whose route is derived from its `TypedPath` extractor. The method is available in 0.9.5 and in the 0.10 line.

## Typed paths and route declarations

### Brace-style captures in axum-extra vpath!

Starting in 0.12.6, `vpath!` rejects legacy `:var` and `*var` captures at compile time. Use brace-style captures such as `vpath!("/users/{id}")`.

### Custom typed-path rejection wrappers in axum-extra

Starting in 0.9.2, `WithRejection<P, R>` implements `TypedPath` when `P` is a typed path. This lets a typed route use an extractor such as `WithRejection<UserPath, ApiError>`.

### TypedPath derives with OptionalFromRequestParts in scope

With `axum-macros` 0.5.1, a module can use `#[derive(TypedPath)]` while `OptionalFromRequestParts` is in scope. Upgrade the macros crate if that trait import causes the derive to fail compilation.

### Typed query routing in axum-extra (unreleased)

Unreleased. The typed routing API adds `axum_extra::routing::RouterExt::typed_query`.

## Trailing-slash redirects

### Method-aware redirects in axum-extra (unreleased)

Unreleased. `RouterExt::route_with_tsr` redirects only requests whose method the supplied `MethodRouter` handles. Separate registrations for GET and POST on the same path can now coexist because their redirects are registered by method.

```rust
use axum::{routing::{get, post}, Router};
use axum_extra::routing::RouterExt;

fn app() -> Router {
    Router::new()
        .route_with_tsr("/items", get(|| async { "read" }))
        .route_with_tsr("/items", post(|| async { "write" }))
}
```
