---
name: axum-knowledge-patch
description: Use when upgrading Axum or working with version-specific Axum, axum-core, axum-extra, or axum-macros APIs.
---

# Axum knowledge patch

## References

- [Dependency and release compatibility](references/dependency-and-release-compatibility.md)
- [Extractors and request bodies](references/extractors-and-request-bodies.md)
- [Responses and middleware](references/responses-and-middleware.md)
- [Routing and serving](references/routing-and-serving.md)
- [WebSockets and streaming](references/websockets-and-streaming.md)

## Breaking changes

- [Axum 0.8.0 handler and service bounds](references/routing-and-serving.md#routed-handlers-and-services-require-sync)
- [Axum 0.8.0 optional extractor requirements](references/extractors-and-request-bodies.md#optional-extractors-must-opt-in)
- [Axum 0.8.0 tuple path capture counts](references/extractors-and-request-bodies.md#tuple-path-extraction-checks-the-capture-count)
- [Axum 0.8.0 TCP stream configuration](references/routing-and-serving.md#tcp-stream-configuration-moves-to-the-listener)
- [Axum 0.8.0 WebSocket close frames](references/websockets-and-streaming.md#websocket-close-frames-are-sent-explicitly)
- [`axum-extra` 0.12.0 Cargo features](references/dependency-and-release-compatibility.md#utilities-require-explicit-cargo-features)
- [`axum-extra` 0.12.6 `vpath!` captures](references/routing-and-serving.md#vpath-requires-brace-style-captures)

## Deprecations

- [`Host` and `Scheme` deprecation](references/extractors-and-request-bodies.md#host-and-scheme-deprecation)
- [`OptionalPath<T>` deprecation](references/extractors-and-request-bodies.md#optionalpatht-deprecation)
- [Unreleased removal of deprecated extractors](references/extractors-and-request-bodies.md#deprecated-extractors-removed-unreleased)

## Common workflows

- [Check minimum Rust versions](references/dependency-and-release-compatibility.md#minimum-rust-version-increases-within-08)
- [Set request body limits](references/extractors-and-request-bodies.md#request-body-limits)
- [Work with typed paths and queries](references/routing-and-serving.md#typed-paths-and-queries)
- [Register WebSocket upgrades for HTTP/1.1 and HTTP/2](references/websockets-and-streaming.md#http2-websocket-routes-can-use-any)
- [Send server-sent events](references/websockets-and-streaming.md#server-sent-events)
