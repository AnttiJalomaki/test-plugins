---
name: axum-knowledge-patch
description: Use when upgrading Axum, axum-core, axum-extra, or axum-macros or checking version-specific routing, serving, extractors, responses, middleware, WebSockets, and streaming behavior.
---

# Axum knowledge patch

## References

- [Dependency and release compatibility](references/dependency-and-release-compatibility.md)
- [Extractors and request bodies](references/extractors-and-request-bodies.md)
- [Responses and middleware](references/responses-and-middleware.md)
- [Routing and serving](references/routing-and-serving.md)
- [WebSockets and streaming](references/websockets-and-streaming.md)

## Breaking changes and deprecations

- Axum 0.8.0
  - [Routed handler and service bounds](references/routing-and-serving.md#routed-handlers-and-services-require-sync)
  - [Optional extractor opt-in](references/extractors-and-request-bodies.md#optional-extractors-must-opt-in), [optional path errors](references/extractors-and-request-bodies.md#optional-paths-can-reject-the-request), and [optional query removal](references/extractors-and-request-bodies.md#query-no-longer-supports-optional-extraction)
  - [Tuple path captures](references/extractors-and-request-bodies.md#tuple-path-extraction-checks-the-capture-count)
  - [TCP stream configuration](references/routing-and-serving.md#tcp-stream-configuration-moves-to-the-listener)
  - [WebSocket close frames](references/websockets-and-streaming.md#websocket-close-frames-are-sent-explicitly)
- axum-extra
  - [Explicit utility features](references/dependency-and-release-compatibility.md#utilities-require-explicit-cargo-features) and [the removed async-stream feature](references/dependency-and-release-compatibility.md#the-async-stream-feature-was-removed)
  - [Response body type for option_layer](references/responses-and-middleware.md#option_layer-uses-axums-response-body-type) and [brace-style captures in vpath!](references/routing-and-serving.md#vpath-requires-brace-style-captures)
  - [Host and Scheme deprecation](references/extractors-and-request-bodies.md#host-and-scheme-deprecation), [OptionalPath deprecation](references/extractors-and-request-bodies.md#optionalpatht-deprecation), and [unreleased extractor removals](references/extractors-and-request-bodies.md#deprecated-extractors-removed-unreleased)
  - [Optional multi-value query removal](references/extractors-and-request-bodies.md#axum-extras-query-loses-optional-extraction)

## Common workflows

- Check [minimum Rust versions for Axum](references/dependency-and-release-compatibility.md#minimum-rust-version-increases-within-08) and [for axum-core](references/dependency-and-release-compatibility.md#axum-core-raises-its-minimum-rust-version).
- Configure [custom extractor body limits](references/extractors-and-request-bodies.md#custom-extractors-can-change-the-default-body-limit) and [trace extractor rejections](references/extractors-and-request-bodies.md#trace-built-in-extractor-rejections).
- Register [typed paths with custom rejections](references/routing-and-serving.md#typed-paths-support-withrejection) or [trailing-slash redirects (unreleased)](references/routing-and-serving.md#trailing-slash-redirects-follow-the-routes-methods-unreleased).
- Register [WebSocket upgrades for HTTP/1.1 and HTTP/2](references/websockets-and-streaming.md#http2-websocket-routes-can-use-any) or select [WebSocket subprotocols](references/websockets-and-streaming.md#websocket-subprotocols-can-be-selected-dynamically).
- Check [content length after middleware](references/responses-and-middleware.md#automatic-content-length-is-set-after-middleware) and [custom response status (unreleased)](references/responses-and-middleware.md#custom-response-parts-can-set-the-http-status-unreleased).
