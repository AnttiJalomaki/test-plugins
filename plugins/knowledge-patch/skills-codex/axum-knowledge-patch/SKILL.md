---
name: axum-knowledge-patch
description: "Axum"
---

# Axum knowledge patch

## References

- [Dependency and release compatibility](references/dependency-and-release-compatibility.md)
- [Extractors and request bodies](references/extractors-and-request-bodies.md)
- [Responses and middleware](references/responses-and-middleware.md)
- [Routing and serving](references/routing-and-serving.md)
- [WebSockets and streaming](references/websockets-and-streaming.md)

## Breaking changes and deprecations

- [Cargo feature changes](references/dependency-and-release-compatibility.md#cargo-features) and [Rust version requirements](references/dependency-and-release-compatibility.md#rust-version-requirements)
- [Routed handlers and services require `Sync`](references/routing-and-serving.md#routed-handlers-and-services-require-sync)
- [Optional extraction](references/extractors-and-request-bodies.md#optional-extraction) and [extractor deprecations and removals](references/extractors-and-request-bodies.md#extractor-deprecations-and-removals)
- [Tuple path extraction checks the capture count](references/extractors-and-request-bodies.md#tuple-path-extraction-checks-the-capture-count)
- [TCP stream configuration moves to the listener](references/routing-and-serving.md#tcp-stream-configuration-moves-to-the-listener)
- [WebSocket close frames are sent explicitly](references/websockets-and-streaming.md#websocket-close-frames-are-sent-explicitly)
- [Brace-style captures for `vpath!`](references/routing-and-serving.md#vpath-requires-brace-style-captures)
- [Response body types and middleware](references/responses-and-middleware.md#response-bodies-and-middleware)

## Common workflows

- [Configure listeners and connection lifetimes](references/routing-and-serving.md#listeners-and-connections)
- [Apply and diagnose request body limits](references/extractors-and-request-bodies.md#request-body-limits)
- [Trace built-in extractor rejections](references/extractors-and-request-bodies.md#trace-built-in-extractor-rejections)
- [Build typed routes and queries](references/routing-and-serving.md#typed-routing)
- [Serve files and set download filenames](references/responses-and-middleware.md#file-responses)
- [Register WebSocket upgrades and select subprotocols](references/websockets-and-streaming.md#websockets)
- [Send server-sent events](references/websockets-and-streaming.md#server-sent-events)
