# WASI Interface Migration

## Pin the released Preview 2 WIT definitions

From `wasi-0.2.0-update-2`: the WASI repository collected the released `@0.2.0`
WIT definitions under `preview2/`. Pin the repository to
`256b651a3108610c076a12ec1915d9f9ca46e6b9` to generate bindings against the
original release definitions.

## Host existing and newer components together

From `wasi-0.3-guide`: existing 0.2 components can keep using their 0.2 imports.
A 0.3 runtime can implement those imports with 0.3 primitives at the host
boundary. `wasmtime serve` supports both versions from the same executable by
dispatching per component.

## Replace the removed I/O package

From `wasi-0.3-guide`: WASI 0.3 has no `wasi:io` package.

| Previous API | Replacement |
| --- | --- |
| `pollable` and `subscribe()` | A future returned by the operation; await it for completion |
| `input-stream` | A returned `stream<u8>` |
| `output-stream` | A `stream<u8>` parameter |

See [async operations](async-component-model.md) for read completion and
stream-based writes.

## Replace split socket operations

From `wasi-0.3-guide`: replace the 0.2 `start-foo` and `finish-foo` pair with one
call. TCP `connect` is an `async func`, while `bind` and `listen` are plain
functions.

```wit
connect: async func(remote-address: ip-socket-address) -> result<_, error-code>;
```

## Update socket capabilities and incoming connections

From `wasi-0.3-guide`: network access is granted at the world level. Remove the
`network` resource argument from bind, connect, and DNS lookup calls. Update
socket imports to the consolidated `types` and `ip-name-lookup` interfaces.
Consume the `stream<tcp-socket>` returned by TCP `listen` for incoming
connections.

## Migrate HTTP resources and handler worlds

From `wasi-0.3-guide`: `wasi:http` uses `request` and `response` resources, with
`stream<u8>` bodies and a future for trailers. The handler returns the
response directly.

```wit
handle: async func(request: request) -> result<response, error-code>;
```

Move from `proxy` to `service` when exporting a handler. Use `middleware` when
the component also imports a handler.

From `wasi-0.3.0`: the `service` and `middleware` worlds both import
`wasi:http/client` for outbound requests. A runtime can wire the `middleware`
world's imported `handler` directly to a downstream component in the same
process.

## Rename clock imports and types

From `wasi-0.3-guide`: update `wasi:clocks` imports from `wall-clock` to
`system-clock` and use the renamed `instant` type in place of `datetime`.

## Use shared CLI types

From `wasi-0.3-guide`: use the new `wasi:cli/types` interface for types shared
among the CLI interfaces.

## Work with Phase 2 proposals

From `wasi-releases`: Phase 2 proposals must publish their WIT in an OCI
registry and document portability criteria. Timezone conversion and outbound
HTTP 1xx response handling are separate Phase 2 proposals for Clocks and HTTP.

See [Phase 2 proposals](https://wasi.dev/releases#phase-2---proposed-spec-text-available-cg--wg).

## Test runtime conformance

From `wasi-releases`: use `wasi-testsuite` to test WASI 0.1 and 0.3 interfaces
across runtimes. Its runner provides adapters for Wasmtime, jco, and WAMR,
among others.

See the [test suite](https://github.com/WebAssembly/wasi-testsuite).
