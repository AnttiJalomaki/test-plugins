# WASI Interface Migration

## Replace the removed I/O package

WASI 0.3 has no `wasi:io` package. Replace `pollable` and `subscribe()` with
a future returned by the operation and await it for completion. Replace
`input-stream` with a returned `stream<u8>` and `output-stream` with a
`stream<u8>` parameter. (Source batch: `wasi-0.3-guide`.)

See [WASI Native Async](wasi-async.md) for the read and write patterns.

## Migrate socket calls and capabilities

Replace the 0.2 `start-foo` and `finish-foo` pair with one call. TCP
`connect` is an `async func`, while `bind` and `listen` are plain functions.
(Source batch: `wasi-0.3-guide`.)

```wit
connect: async func(remote-address: ip-socket-address) -> result<_, error-code>;
```

Network access is granted at the world level. Remove the `network` resource
argument from bind, connect, and DNS lookup calls. Update socket imports to
the consolidated `types` and `ip-name-lookup` interfaces.

Consume the `stream<tcp-socket>` returned by TCP `listen` for incoming
connections.

## Migrate HTTP resources and handler worlds

`wasi:http` uses `request` and `response` resources, with `stream<u8>`
bodies and a future for trailers. The handler returns the response directly.
Move from `proxy` to `service` when exporting a handler, and use
`middleware` when the component also imports a handler.
(Source batch: `wasi-0.3-guide`.)

```wit
handle: async func(request: request) -> result<response, error-code>;
```

The `service` and `middleware` worlds both import `wasi:http/client` for
outbound requests. A runtime can wire the `middleware` world's imported
`handler` directly to a downstream component in the same process.
(Source batch: `wasi-0.3.0`.)

## Rename clock imports and types

Update `wasi:clocks` imports from `wall-clock` to `system-clock` and use the
renamed `instant` type in place of `datetime`.
(Source batch: `wasi-0.3-guide`.)

## Use shared CLI types

Use the new `wasi:cli/types` interface for types shared among the CLI
interfaces. (Source batch: `wasi-0.3-guide`.)

## Publish WIT for Phase 2 proposals

Phase 2 proposals must publish their WIT in an OCI registry and document
portability criteria. Timezone conversion and outbound HTTP 1xx response
handling are separate Phase 2 proposals for Clocks and HTTP.
(Source batch: `wasi-releases`.)
[Phase 2 proposals](https://wasi.dev/releases#phase-2---proposed-spec-text-available-cg--wg)
