---
name: axum-knowledge-patch
description: "Axum"
---

# Axum knowledge patch

Load this skill when upgrading Axum or checking version-specific behavior in Axum, `axum-core`, `axum-extra`, or `axum-macros`.

## Reference index

- [Dependency and release compatibility](references/dependency-and-release-compatibility.md)
- [Extractors and request bodies](references/extractors-and-request-bodies.md)
- [Responses and middleware](references/responses-and-middleware.md)
- [Routing and serving](references/routing-and-serving.md)
- [WebSockets and streaming](references/websockets-and-streaming.md)

## Breaking changes and deprecations

### Axum

- [Routed handlers and services require `Sync`](references/routing-and-serving.md#routed-handlers-and-services-require-sync)
- [Tuple path extraction checks the capture count](references/extractors-and-request-bodies.md#tuple-path-extraction-checks-the-capture-count)
- [Optional paths can reject the request](references/extractors-and-request-bodies.md#optional-paths-can-reject-the-request) and [`Query` no longer supports optional extraction](references/extractors-and-request-bodies.md#query-no-longer-supports-optional-extraction)
- [TCP stream configuration moves to the listener](references/routing-and-serving.md#tcp-stream-configuration-moves-to-the-listener) and [WebSocket close frames are sent explicitly](references/websockets-and-streaming.md#websocket-close-frames-are-sent-explicitly)
- [JSON bodies reject trailing data](references/extractors-and-request-bodies.md#json-bodies-reject-trailing-data) and [Invalid redirect locations yield HTTP 500](references/responses-and-middleware.md#invalid-redirect-locations-yield-http-500)

### axum-extra

- [Utilities require explicit Cargo features](references/dependency-and-release-compatibility.md#utilities-require-explicit-cargo-features) and [The `async-stream` feature was removed](references/dependency-and-release-compatibility.md#the-async-stream-feature-was-removed)
- [`option_layer` uses Axum’s response body type](references/responses-and-middleware.md#option_layer-uses-axums-response-body-type)
- [`vpath!` requires brace-style captures](references/routing-and-serving.md#vpath-requires-brace-style-captures)
- [`Host` and `Scheme` deprecation](references/extractors-and-request-bodies.md#host-and-scheme-deprecation), [`OptionalPath<T>` deprecation](references/extractors-and-request-bodies.md#optionalpatht-deprecation), and [Deprecated extractors removed (unreleased)](references/extractors-and-request-bodies.md#deprecated-extractors-removed-unreleased)
- [axum-extra’s `Query` loses optional extraction](references/extractors-and-request-bodies.md#axum-extras-query-loses-optional-extraction)

## Common workflows

- [Check minimum Rust versions and yanked releases](references/dependency-and-release-compatibility.md#minimum-rust-versions-and-yanked-releases)
- [Choose an optional extractor](references/extractors-and-request-bodies.md#optional-extraction-in-axum)
- [Set request body limits](references/extractors-and-request-bodies.md#request-body-limits)
- [Inspect and trace extractor rejections](references/extractors-and-request-bodies.md#extractor-rejections-and-tracing)
- [Configure typed routes](references/routing-and-serving.md#typed-routing)
- [Build response bodies and middleware](references/responses-and-middleware.md#response-bodies-and-middleware)
- [Handle WebSocket upgrades, close frames, and subprotocols](references/websockets-and-streaming.md#websockets)
- [Send server-sent events](references/websockets-and-streaming.md#server-sent-events)
