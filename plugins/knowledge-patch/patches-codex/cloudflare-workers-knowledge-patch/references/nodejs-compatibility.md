# Node.js Compatibility

## Enable compatibility and identify module coverage

### Node.js compatibility enabled by default

(2026-07-30-2026-08-14)

Starting with compatibility date `2026-08-04`, Workers enable `nodejs_compat` and `nodejs_compat_v2` behavior by default and tooling ignores either explicit enable flag as redundant. For older dates, opt in with `nodejs_compat`. To turn Node.js compatibility off entirely, remove both enable flags and add both opt-out flags.

```jsonc
{
  "compatibility_date": "2026-08-04",
  "compatibility_flags": ["no_nodejs_compat", "no_nodejs_compat_v2"]
}
```

### Bundled Node.js polyfills

(nodejs-compatibility)

With Node.js compatibility enabled, Wrangler injects `unenv` polyfills from compatibility date `2024-09-23` onward. A package can import a shim successfully even when its mocked methods silently do nothing or throw `[unenv] <method name> is not implemented yet!`.

### Native Node.js API coverage

(nodejs-compatibility; nodejs-runtime)

Workers provide partial native support for `node:test` and list the deprecated `node:punycode` as natively supported. The `enable_nodejs_punycode_module` flag is enabled automatically on compatibility dates of 2025-12-04 or later with `nodejs_compat`. Native implementations target the Node.js Current release unless a documented API difference applies.

Workers provide native `node:net` support. The native implementations of `node:console`, `node:dns`, `node:module`, `node:os`, and `node:perf_hooks` cover only part of each module's Node.js API.

### Node.js modules and process

(2025)

With `nodejs_compat`, 2025-09-15 enables `node:fs`, `node:os`, and the expanded `process` implementation, which exposes unsupported features as `undefined` and can be reverted with `disable_nodejs_process_v2`. `node:console` is enabled from 2025-09-21, with a `node:vm` stub from 2025-10-01 and stubs for `node:cluster`, `node:domain`, `node:trace_events`, and `node:wasi` from 2025-12-04.

### Node.js module stubs

(2026)

With `nodejs_compat`, 2026-01-29 adds importable stubs for `node:_stream_wrap`, `node:dgram`, `node:inspector`, and `node:sqlite`. The 2026-03-17 date adds stubs for `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8`, and `node:worker_threads`. The per-module flags follow `enable_nodejs_<module>_module` and `disable_nodejs_<module>_module`, with `stream_wrap` for `node:_stream_wrap`.

### Overrides for 2025 Node.js stubs

(nodejs-runtime)

The per-module overrides also cover `node:http2`, `node:vm`, `node:cluster`, `node:domain`, `node:trace_events`, and `node:wasi`. This configuration enables the VM stub before its default date and disables the runtime HTTP/2 stub.

```jsonc
{
  "compatibility_date": "2025-09-15",
  "compatibility_flags": ["nodejs_compat", "enable_nodejs_vm_module", "disable_nodejs_http2_module"]
}
```

### End-of-life Node.js APIs

(2025; compatibility-flags)

With `nodejs_compat`, 2025-09-01 enables `remove_nodejs_compat_eol`, which rolls up version-specific API removals as their dates take effect, including APIs removed in Node.js 23. Use `add_nodejs_compat_eol` or a targeted opt-out such as `add_nodejs_compat_eol_v23` to restore availability when a dependency imports an old API. Restored APIs may still be stubs.

With `remove_nodejs_compat_eol` enabled, the Node.js 22.x removals take effect at compatibility date 2027-04-30 and the 24.x removals at 2028-04-30. Use `add_nodejs_compat_eol_v22` or `add_nodejs_compat_eol_v24` to retain the corresponding APIs, or `remove_nodejs_compat_eol_v22` or `remove_nodejs_compat_eol_v24` to opt in early.

## Module loading and environment bindings

### JavaScript module registry enabled by default

(2026-11-cloudflare-workers-release-notes)

JavaScript Workers switch to the new module registry at compatibility date `2026-11-17`, while Python Workers use the legacy registry. Set `new_module_registry` to opt in on an earlier date or `legacy_module_registry` to opt out. With `nodejs_compat`, `require()` can load ES modules whose dependency graph has no top-level `await`. In unbundled code, `import.meta.url` identifies the current module, `import.meta.main` identifies the entrypoint, and `import.meta.resolve("./helper.js")` returns the bundle URL without loading the target or checking that it exists.

### Module exports from require()

(2026)

`require_returns_default_export` (2026-01-22) makes `require()` return the default export if present or a mutable copy of the module namespace otherwise. Use `require_returns_namespace` to keep receiving the namespace object.

### Top-level await in required modules

(compatibility-flags)

`disable_top_level_await_in_require` (2024-12-02) makes `require()` fail when the required module uses top-level `await`. Set `enable_top_level_await_in_require` to retain historical Workers behavior.

### Binding values in imported environments

(2025)

With `nodejs_compat`, the 2025-04-01 flag `nodejs_compat_populate_process_env` makes text and JSON bindings, including secrets and version metadata, available in `process.env`. Use `nodejs_compat_do_not_populate_process_env` to opt out of population alone, or explicitly set `disallow_importable_env` to also block importing `env` from `cloudflare:workers`.

### Node-compatible bundle modules

(runtime-changelog)

The `nodeJsCompatModule` bundle module type exposes Node.js globals such as `process` and `Buffer`. It supports loading built-ins through unprefixed calls such as `require("path")`.

## Networking, timers, diagnostics, and crypto

### Node.js HTTP support

(2025)

`enable_nodejs_http_modules` (2025-08-15) enables `node:http` and `node:https` clients. With `nodejs_compat`, 2025-09-01 also enables `enable_nodejs_http_server_modules` for `http.createServer()` and related server classes, which need both flags, and `enable_nodejs_http2_module` for the HTTP/2 stub.

### Unsupported TLS options

(2026)

`throw_on_not_implemented_tls_options` (2026-06-16) makes `tls.connect()` and `new TLSSocket()` throw `ERR_OPTION_NOT_IMPLEMENTED` for unsupported options such as `checkServerIdentity`. Opt out with `no_throw_on_not_implemented_tls_options`.

### Hyperdrive binding IP resolution

(2026-10-cloudflare-workers-release-notes)

A Hyperdrive binding exposes its IP as `env.HYPERDRIVE.ip` when the binding is named `HYPERDRIVE`. The runtime's `node:dns` resolves that binding's `host` to the same IP.

### Node.js global timers

(2026)

With `nodejs_compat`, `enable_nodejs_global_timers` (2026-02-10) makes global `setTimeout()` and `setInterval()` return Node-compatible timeout handles with methods such as `refresh()` and `unref()`. Use `no_nodejs_global_timers` for numeric timer IDs.

### Global setImmediate

(runtime-changelog)

`nodejs_compat_v2` exposes Node.js's `setImmediate(fn)` as a global in Workers.

### Node.js performance APIs

(2026)

With `nodejs_compat`, 2026-03-17 enables `node:perf_hooks` through `enable_nodejs_perf_hooks_module` and exposes global classes including `PerformanceObserver` and `PerformanceEntry` through `enable_global_performance_classes`. The module flag also enables those globals. The opt-outs are `disable_nodejs_perf_hooks_module` and `disable_global_performance_classes`, respectively.

### Diagnostics channel subscriptions

(2026)

With `nodejs_compat`, `diagnostics_channel_has_subscribers_getter` (2026-05-19) makes `hasSubscribers` a read-only boolean property on `Channel` and `TracingChannel`, so change `channel.hasSubscribers()` to `channel.hasSubscribers`. Opt out with `no_diagnostics_channel_has_subscribers_getter`.

### Request-bound AsyncLocalStorage snapshots

(2025)

From 2025-06-16, `bind_asynclocalstorage_snapshot_to_request` causes snapshot-bound functions to throw if called outside the request that created them. The opt-out is `do_not_bind_asynclocalstorage_snapshot_to`.

### Node.js scrypt support

(runtime-changelog)

The Workers implementation of `node:crypto` supports both `scrypt()` and `scryptSync()`.
