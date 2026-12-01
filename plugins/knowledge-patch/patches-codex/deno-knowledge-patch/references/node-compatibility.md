# Node Compatibility

## HTTP, TLS, DNS, and sockets

### Default Node TLS host (2.4.0-update-2)

`connect()` from `node:tls` uses `localhost` when the host is omitted. [Release change](https://github.com/denoland/deno/pull/29231)

### Encrypted PKCS#12 bags in Node TLS (2.8.3)

`createSecureContext({ pfx, passphrase })` from `node:tls` accepts PKCS#12 bags encrypted with PBES2 and AES-CBC.

### HTTP forward proxy requests (2.2.0-update-2)

`node:http` supports requests through an HTTP forward proxy. [HTTP change](https://github.com/denoland/deno/pull/27871)

### HTTP socket reuse after retry (2.8.1)

When `node:http` transparently retries a request, it resets `req.reusedSocket` so the flag reflects the retry's connection.

### HTTP/2 on the override listener (2.9.0)

The Node HTTP listener configured through `DENO_SERVE_ADDRESS` also supports HTTP/2. [Release change](https://github.com/denoland/deno/pull/35089)

### HTTP/2 over an existing socket (2.8.0)

Use `performServerHandshake(socket)` from `node:http2` to create a server-side HTTP/2 session on an existing socket.

### Informational Node HTTP responses (2.2.0)

A `node:http` client request now emits `information` for interim responses such as HTTP 103 Early Hints. Register a listener with `req.on("information", ({ statusCode, headers }) => console.log(statusCode, headers))`.

### IPv6 hosts in Node HTTP (2.7.0)

`node:http` now supports IPv6 hosts.

### Node `ServerResponse` subclassing (2.1.0-update-2)

`ServerResponse` from `node:http` supports ES5-style subclassing, as used by `light-my-request`. [Release change](https://github.com/denoland/deno/pull/26210)

### Node HTTP and subprocess behavior (2.2-guide)

`node:http` supports a custom `createConnection` in `request()` and propagates socket errors to the client request. `node:child_process` respects an explicit child environment, and `node:worker_threads` keeps the event loop alive while async work is pending.

### Node HTTP and TLS connections (2.4-guide)

The Node compatibility layer supports HTTP over Unix sockets and mutual TLS connections.

### Node HTTP listen address override (2.8.2)

`DENO_SERVE_ADDRESS` can override the address a `node:http` server listens on.

### Node HTTP proxy configuration (2.8.2)

The global proxy configuration for outgoing `node:http` and `node:https` requests can use proxy settings from the environment. [Node HTTP proxy support](https://github.com/denoland/deno/pull/34257)

### Node HTTP response headers (2.5.0)

Use `res.setHeaders(new Headers({ "content-type": "text/plain" }))` on a `node:http` server response to set headers in bulk.

### Node HTTP server cancellation (2.5.0)

`node:http` servers accept an abort signal in the listen options. Start with `server.listen({ port: 8000, signal: controller.signal })` and call `controller.abort()` to close the listener.

### Node HTTP streaming timeouts (2.9.0)

The Node HTTP server's `requestTimeout` excludes active streaming responses. [Release change](https://github.com/denoland/deno/pull/35291)

### Node HTTP upgrade selection (2.8.0)

Set `shouldUpgradeCallback` on `node:http`’s `createServer()` options to decide which requests enter the upgrade path, for example `{ shouldUpgradeCallback: (req) => req.url === "/ws" }`.

### Node networking compatibility (2.7-guide)

Node-compatible networking supports listening on, connecting to, and opening named pipes. A `node:http` agent with `keepAlive` enabled can reuse connections, and `node:tls` supports `setDefaultCACertificates()`.

### Node proxy environment settings (2.8.3)

Node's HTTP proxy configuration can read proxy environment variables without granting the program `--allow-env`.

### Node reverse service lookup (2.6.0)

`node:dns` implements `lookupService()` to resolve an IP address and port into a hostname and service name.

### Node socket addressing (2.8.0)

When the host is omitted, `node:net` servers bind the IPv6 wildcard for dual-stack listening. `node:net` also exports `SocketAddress` and can bind to abstract Unix socket addresses such as `"\0worker"`.

### Node TCP address family (2.6.0)

For a listening TCP server in `node:net`, `server.address().family` returns `"IPv4"` or `"IPv6"` as a string.

### Node TLS certificate verification (2.4.0-update-2)

`node:tls` honors `rejectUnauthorized: false`, allowing a client connection to proceed when certificate verification fails. [Release change](https://github.com/denoland/deno/pull/29245)

### Node TLS client session resumption (2.9.6)

Client connections made through `node:tls` only resume a TLS session when the caller requests resumption. [Release change](https://github.com/denoland/deno/pull/36592)

### Node TLS over JavaScript streams (2.5.0)

`node:tls` can wrap a JavaScript duplex stream supplied as the `socket` option in `tls.connect({ socket: stream })`.

### Node TLS root certificates (2.0.0)

`node:tls` exports `rootCertificates`, so Node-compatible code can read the built-in root certificate list.

### Node TLS server lifetime (2.4.0-update-2)

Call `server.unref()` on a `node:tls` server to let the process exit when the server is the only remaining active handle. [Release change](https://github.com/denoland/deno/pull/29279)

### Node TLS server negotiation (2.8.0)

`node:tls` servers support `ALPNCallback` to select an application protocol and `SNICallback` to select a TLS context for the client’s requested server name.

### Node UDP multicast and broadcast (2.4.0-update-2)

`node:dgram` supports multicast group membership and the socket methods `setMulticastLoopback()`, `setMulticastTTL()`, and `setBroadcast()`. [Group membership](https://github.com/denoland/deno/pull/29207) [Loopback](https://github.com/denoland/deno/pull/29241) [Multicast TTL](https://github.com/denoland/deno/pull/29232) [Broadcast](https://github.com/denoland/deno/pull/29195)

### Promisified Node DNS lookups (2.4.0-update-2)

Calling a promisified `lookup()` from `node:dns` with `{ all: true }` resolves to an array of address records. [Release change](https://github.com/denoland/deno/pull/29167)

### Request access from Node HTTP responses (2.4.0-update-2)

Read `res.req` on a `node:http` `ServerResponse` to access the incoming request associated with that response. [Release change](https://github.com/denoland/deno/pull/29211)

### String ports in `dns.lookupService()` (2.9.6)

`lookupService()` from `node:dns` accepts a numeric string for the port, such as `"443"`. [Release change](https://github.com/denoland/deno/pull/36546)

### TLS certificate arrays (2.8.1)

`createSecureContext()` from `node:tls` accepts arrays for `cert`, `key`, and `pfx`. For example, use `createSecureContext({ cert: [rsaCert, ecCert], key: [rsaKey, ecKey] })` to configure RSA and EC credentials together.

### TLS credentials from PKCS#12 (2.8.1)

`createSecureContext({ pfx, passphrase })` loads both the certificate and the private key from the PKCS#12 bundle. PKCS#12 MAC algorithms beyond SHA-1 are supported.

### TLS shutdown over JavaScript streams (2.9.1)

A `node:tls` socket backed by a JavaScript stream sends a TLS `close_notify` alert on shutdown, allowing the peer to recognize a clean closure. [Release change](https://github.com/denoland/deno/pull/35582)

### TLS sockets without a client certificate (2.8.1)

On a `node:tls` server, `socket.authorized` is `false` when the client presents no certificate. A successful handshake on a server that accepts clients without certificates can therefore leave the socket unauthorized.

### WebSocket upgrades from Node HTTP (2.8-guide)

A server using `node:http` can hand an upgrade to `Deno.upgradeWebSocket()` to use Deno's native WebSocket implementation.

### X.509 v1 certificates in Node compatibility (2026-10-deno-release-notes)

Deno aligns the Node compatibility layer's handling of X.509 v1 certificates with OpenSSL. [Release change](https://github.com/denoland/deno/pull/36933)

## Module loading, globals, and compatibility defaults

### Additional `node:module` exports (2.8.2)

`node:module` exports `findPackageJSON()` for locating a package manifest, `stripTypeScriptTypes()` for stripping types from source text, and `syncBuiltinESMExports()`.

### Additional Node APIs

**2.2-guide:** Deno adds `process.cpuUsage()`, `node:inspector/promises`, `crypto.hash()`, and `X509Certificate#checkHost()`, and supports `Float16Array` serialization in `node:v8`. `node:crypto` supports AES-CTR with 128-, 192-, or 256-bit keys and nondefault IV lengths for `aes-128-gcm` and `aes-256-gcm`.

**2.1-guide:** Deno implements `findSourceMap()` in `node:module`, `process.getBuiltinModule()`, and `crc32()` in `node:zlib`. `node:net` also accepts `autoSelectFamily` in `createConnection()`.

### Asynchronous Node loader hooks (2.8.0)

`register()` from `node:module` runs loader hooks in a separate worker thread. Use `deno run --experimental-loader ./hooks.mjs main.mjs` to load a hooks module from the CLI.

### Bare Node builtin imports (2.9-guide)

Imports such as `import "fs"` resolve to Node builtins by default. Explicit `deno.json` imports and `package.json` dependency mappings take precedence, followed by builtins and then packages in `node_modules`.

### CommonJS defaults for `require()` (2.8.2)

When `require()` loads a `.js` file with no explicit module type, Deno defaults to CommonJS.

### CommonJS errors when requiring ES modules (2.8.0)

`require()` reports `ERR_REQUIRE_ASYNC_MODULE` for an ES module graph with top-level `await` and `ERR_REQUIRE_CYCLE_MODULE` for an unsupported cycle between CommonJS and ES modules.

### CommonJS loading of ES modules (2.3.0)

When CommonJS uses `require()` on an ES module that exports a binding named `"module.exports"`, it gets that binding directly. An ES module can set it with `export { api as "module.exports" }`.

### CommonJS package detection (2.1-guide)

Deno’s default module detection treats `.js` files as CommonJS when their nearest `package.json` declares `"type": "commonjs"`.

### CommonJS resolution for extensionless modules (2.2.0-update-2)

Deno considers modules without a file extension as CommonJS candidates during resolution. [Resolution change](https://github.com/denoland/deno/pull/27904)

### Compile-cache polyfill reverted (2.8.1)

Deno reverted its polyfill for `node:module`'s `enableCompileCache()` and its companion APIs. Keep compile-cache setup optional in code targeting this release.

### Dynamic imports in Node VM code (2.8.2)

Code running in `node:vm` can use a dynamic import callback. A dynamic import without a callback throws `ERR_VM_DYNAMIC_IMPORT_CALLBACK_MISSING`.

### ES modules in Node VM contexts (2.8.0)

`node:vm` supports `SourceTextModule` for ESM source and `SyntheticModule` for programmatically supplied exports. `SourceTextModule` exposes `moduleRequests`, `linkRequests()`, and `instantiate()` and supports contexts configured with `microtaskMode: "afterEvaluate"`.

### Loader registration on Module (2.8.1)

The default `Module` export from `node:module` exposes the static `register()` method. With `import Module from "node:module"`, call `Module.register("./hooks.mjs", import.meta.url)`.

### Node compatibility defaults and exports (2.4-guide)

The built-in type checker defaults to `@types/node` 22.15.14. `node:sqlite` exports `StatementSync`, and `DatabaseSync.exec()` returns `undefined`.

### Node compatibility mode (2.4-guide)

`DENO_COMPAT=1 deno run app.js` enables CommonJS detection, Node globals, bare Node builtin imports, and sloppy imports together. To enable extension inference on its own, use the stable `deno run --sloppy-imports app.js`.

### Node compatibility target (2.9-guide)

`process.version` reports `v26.3.0` and `process.versions.napi` reports `10`. Deno also implements `process.resourceUsage()` and `isInternalThread` from `node:worker_threads`, and preserves `AsyncLocalStorage` context across `node:net` callbacks.

### Node globals and timer defaults

**2.6.0:** Global `setTimeout()` and `setInterval()` now return Node timer objects by default. Use `ReturnType<typeof setTimeout>` to type a stored timeout handle.

**2.5-guide:** Run `deno run --unstable-node-globals main.ts` or set `DENO_COMPAT=1` to enable Node-style global timers in 2.5. `setTimeout()` and `setInterval()` then return timer objects with `ref()` and `unref()`, and the corresponding clear functions accept those objects.

**2.4-guide:** `Buffer`, `global`, `setImmediate`, and `clearImmediate` are available in application code by default. Remove `--unstable-node-globals` from commands that used it to expose them.

**2.1-guide:** `deno run --unstable-node-globals main.js` enables `Buffer`, `global`, `setImmediate`, and `clearImmediate` in application code.

### Synchronous ES module exports (2.8.2)

Deno recognizes the `module-sync` condition in `package.json` exports for ES module entry points whose dependency graph has no top-level `await`.

### Synchronous module loader hooks

**2.9.1-update-2:** Node's synchronous module loader can load TypeScript modules that are already in Deno's module graph. [Release change](https://github.com/denoland/deno/pull/35527)

**2.9.0:** Register either `resolve` or `load` by itself with `node:module`'s `registerHooks()`. Resolve hooks also cover nested imports, and ESM hooks handle import attributes and custom module types. [Optional hooks](https://github.com/denoland/deno/pull/35235) [Nested imports](https://github.com/denoland/deno/pull/35169) [ESM hook support](https://github.com/denoland/deno/pull/35028)

**2.8-guide:** `node:module` supports synchronous `registerHooks({ resolve, load })` in scripts and compiled binaries. Register hooks before the affected imports run, either with a preload such as `deno run --import ./loader.ts main.ts` or before a dynamic import as in this `greeter.ts`.

```ts
import module from "node:module";

module.registerHooks({
  resolve(specifier, context, nextResolve) {
    if (specifier === "virtual:greeting") {
      return { url: specifier, shortCircuit: true };
    }
    return nextResolve(specifier, context);
  },
  load(url, context, nextLoad) {
    if (url === "virtual:greeting") {
      return { format: "module", source: 'export default "hello";', shortCircuit: true };
    }
    return nextLoad(url, context);
  },
});

console.log((await import("virtual:greeting")).default);
```

Build the example with `deno compile -A --output greeter greeter.ts`.

## Utilities, diagnostics, and native addons

### `Float16Array` in native addons (2.9.6)

Deno's Node-API implementation supports `Float16Array` values in native addons. [Release change](https://github.com/denoland/deno/pull/36572)

### Async context in Node rejection handlers (2.7.0)

A `process.on("unhandledRejection", handler)` handler now retains the `AsyncLocalStorage` context associated with the rejected promise.

### Comparing values with Node's diff utility (2.9.5)

Import `diff` from `node:util` and call `diff(["before"], ["after"])` to get the edit operations between the two arrays. [Release change](https://github.com/denoland/deno/pull/36289)

### Event loop delay monitoring (2.1.0)

`node:perf_hooks` supports `monitorEventLoopDelay()` to collect a histogram of event loop delays.

### Heap snapshots near the V8 heap limit (2.9.2)

Call `setHeapSnapshotNearHeapLimit(2)` from `node:v8` to let V8 write up to two heap snapshots as it approaches its heap limit. [Release change](https://github.com/denoland/deno/pull/35694)

### libuv functions for native addons (2.9.5)

Node native addons can use the libuv functions `uv_handle_size()` and `uv_strerror()` under Deno. [Release change](https://github.com/denoland/deno/pull/36308)

### Node assertion call tracking (2.4.0-update-2)

Import `CallTracker` from `node:assert` to verify that functions were called the expected number of times. [Release change](https://github.com/denoland/deno/pull/29271)

### Node assertion messages (2026-10-deno-release-notes)

Deno's Node compatibility layer supports assertion message functions and format arguments. [Release change](https://github.com/denoland/deno/pull/36944)

### Node error codes on Web API validation (2.9.5)

WHATWG API validation errors carry Node-compatible `code` properties, which callers can use to distinguish validation failures. [Release change](https://github.com/denoland/deno/pull/36288)

### Node function timing (2.6.0)

`performance.timerify()` from `node:perf_hooks` wraps a function so a `PerformanceObserver` subscribed to `"function"` entries can record how long calls take.

### Node heap and garbage-collection diagnostics (2.8.0)

`node:v8` exposes `GCProfiler` for collecting GC statistics. Use `queryObjects(Constructor)` from `node:v8` or `node:util` to count live objects matching a constructor.

### Node host architecture metadata (2.7.0)

Read `process.config.variables.host_arch` for the host architecture exposed by the Node compatibility layer.

### Node peak resident memory on macOS (2026-09-denoland-deno-release-notes)

On macOS, `process.resourceUsage().maxRSS` reports peak resident memory in kilobytes. [Release change](https://github.com/denoland/deno/pull/36784)

### Node performance observations (2.8.0)

`node:perf_hooks` provides `createHistogram()` for recording custom samples. `PerformanceObserver` can receive HTTP client and server entries and HTTP/2 session and stream entries.

### Node promise lifecycle hooks (2.9.5)

Import `promiseHooks` from `node:v8` to observe promise lifecycle events. Register an initialization callback with `const stop = promiseHooks.onInit(callback)` and call `stop()` to unregister it. [Release change](https://github.com/denoland/deno/pull/36281)

### Node runtime feature flags (2.7.0-update-2)

Deno implements `process.features` for Node-compatible runtime capability checks. [Release change](https://github.com/denoland/deno/pull/31864)

### Node source map lookup (2.8.0)

`node:module` exports `SourceMap` for querying a source map directly. For example, `new SourceMap(payload).findEntry(lineOffset, columnOffset)` looks up the original location for a generated position.

### Node system error messages (2.6.0-update-2)

Use `getSystemErrorMessage(errno)` from `node:util` to look up the message associated with a numeric system error code. [Release change](https://github.com/denoland/deno/pull/31147)

### Node utility APIs (2.8.1)

`node:util` exports `getSystemErrorMap()` for looking up system error names and messages by numeric code. Use `transferableAbortSignal(signal)` or `transferableAbortController().signal` to obtain a signal you can pass in a message's transfer list.

### Node utility colors on redirected output (2.9.0-update-2)

`node:util`’s `styleText()` suppresses color on streams that are not TTYs, such as redirected output. [Release change](https://github.com/denoland/deno/pull/35236)

### Node WASI Preview 1 (2.8.0)

Use `WASI` from `node:wasi`, initialized with `new WASI({ version: "preview1" })`, to run WebAssembly modules compiled for WASI Preview 1.

### Node-API add-ons on BSD (2.1.0-update-2)

Deno can load Node-API add-ons on FreeBSD and OpenBSD. [Release change](https://github.com/denoland/deno/pull/26605)

### Parsing dotenv text with Node utilities (2.7.0-update-2)

Use `parseEnv` from `node:util` to parse dotenv text into an object, as in `parseEnv("PORT=8080")`. [Release change](https://github.com/denoland/deno/pull/32183)

### Pending exceptions in Node-API callbacks (2026-10-deno-release-notes)

Deno ignores a Node-API callback's return value when the callback leaves an exception pending. [Release change](https://github.com/denoland/deno/pull/36942)

### Proxy inspection (2.8.1)

`inspect()` from `node:util` can format a proxy without invoking its traps, so inspection does not trigger their side effects.

### Unimplemented Node API errors (2.1.0)

The Node compatibility layer's standard unimplemented-operation error now carries the code `ERR_NOT_IMPLEMENTED`.

## Processes, workers, events, and timers

### Async Node intervals (2.1.0)

Use `setInterval` from `node:timers/promises` for an interval you can consume with `for await...of`.

### Broadcast channel references (2.7.0-update-2)

A `BroadcastChannel` from `node:worker_threads` supports `unref()` so it can stay open without keeping the process alive. Call `ref()` to restore the reference. [Release change](https://github.com/denoland/deno/pull/32036)

### Canceling promisified Node timeouts (2.6.0-update-2)

With `setTimeout` from `node:timers` and `promisify` from `node:util`, pass an abort signal as in `promisify(setTimeout)(1000, undefined, { signal })` to cancel the pending timer. [Release change](https://github.com/denoland/deno/pull/30855)

### Closing Node IPC pipes (2.1.0-update-2)

Closing a `node:child_process` IPC pipe cancels pending writes to it. [Release change](https://github.com/denoland/deno/pull/26504)

### Color support on Node output streams (2.7.0-update-2)

Call `process.stdout.hasColors()` or `process.stderr.hasColors()` to check color support on the stream you plan to write to. [Release change](https://github.com/denoland/deno/pull/31985)

### Deno subcommands in Node subprocesses (2.9.1-update-2)

`node:child_process` passes explicit Deno subcommands through to the spawned Deno executable, as in `spawn(Deno.execPath(), ["check", "main.ts"])`. [Release change](https://github.com/denoland/deno/pull/35599)

### Extra pipes to Deno subprocesses (2.9.2)

When spawning Deno through `node:child_process`, use `stdio: ["inherit", "inherit", "inherit", "pipe"]` to set up a pipe on file descriptor 3. The parent accesses it through `child.stdio[3]`. [Release change](https://github.com/denoland/deno/pull/34133)

### Immediate exit from Node workers (2.7.0-update-2)

Calling `process.exit()` inside a `node:worker_threads` worker immediately stops execution in that worker. [Release change](https://github.com/denoland/deno/pull/32169)

### In-process Node inspector controls (2.7-guide)

`node:inspector` supports `open()`, `close()`, and `url()`.

### Named Node process report export (2.9.1)

Import `report` directly from `node:process` to access the diagnostic report API. [Release change](https://github.com/denoland/deno/pull/35400)

```ts
import { report } from "node:process";

console.log(report.getReport());
```

### Node async hook coverage (2.5-guide)

Async hooks now track `process.nextTick()` callbacks as `TickObject` resources.

### Node child processes (2.7-guide)

`node:child_process` supports `timeout` and `killSignal` in `spawn()`, URL entry points in `fork()`, and shell redirections in `exec()`. Piped stdio streams are sockets and are unreferenced by default, and child processes honor `--require` and `--inspect-publish-uid` in `NODE_OPTIONS`.

### Node cluster and child-process handles (2.8.0)

`node:cluster` runs on Unix, where `child.send(message, handle)` can also pass `net.Socket` and `net.Server` handles. Child-process IPC supports passing `dgram.Socket` handles as well.

### Node dotenv loading (2.4.0-update-2)

`loadEnvFile()` is available as a named export of `node:process`. It loads variables into `process.env` and returns `undefined`. [Named export](https://github.com/denoland/deno/pull/29237) [Return value](https://github.com/denoland/deno/pull/29717)

### Node event listener inspection (2.4.0-update-2)

`getMaxListeners()` is available from `node:events`. An event emitter also accepts `emitter.listenerCount(eventName, listener)` to count registrations of a specific listener. [Listener limits](https://github.com/denoland/deno/pull/29636) [Listener counts](https://github.com/denoland/deno/pull/29664)

### Node experimental flags in subprocesses (2.5.0)

Deno ignores Node.js `--experimental-*` flags when spawning a child through `node:child_process`.

### Node process and IPC compatibility (2.6-guide)

`node:process` exports `ppid` and supports `setuid()`, `setgid()`, `seteuid()`, and `setegid()`. Child-process IPC supports `fork("./worker.cjs", { serialization: "advanced" })`.

### Node process compatibility properties (2.6.0-update-2)

`process.moduleLoadList` evaluates to `undefined`. `process.sourceMapsEnabled` is present as a compatibility stub. [Module list](https://github.com/denoland/deno/pull/31022) [Source map property](https://github.com/denoland/deno/pull/31358)

### Node process memory limits (2.7.0)

Deno's `node:process` now exposes `process.constrainedMemory()` for querying the OS memory constraint on the process.

### Node worker creation events (2.4.0-update-2)

Listen for the `worker` event on `process` to observe the creation of a Node worker thread. [Release change](https://github.com/denoland/deno/pull/29345)

### Node worker error events (2.7.0-update-2)

A terminal error in a `node:worker_threads` worker emits an `"error"` event on the parent’s `Worker` object. [Release change](https://github.com/denoland/deno/pull/32052)

### Node worker reference state (2.7.0-update-2)

`worker.ref()` and `worker.unref()` are idempotent. One `ref()` call restores the reference after any number of `unref()` calls. [Release change](https://github.com/denoland/deno/pull/32161)

### Node worker threads (2.7-guide)

`node:worker_threads` supports worker stdin, forwards stdout to the parent by default, and validates `execArgv`. Workers expose `threadName` and `cpuUsage()`, and `terminate()` resolves to the worker’s exit code.

### Own properties on Node's process object (2.2.0-update-2)

`env` is now an own property of `process` from `node:process`. A check such as `Object.hasOwn(process, "env")` returns `true`. [Process change](https://github.com/denoland/deno/pull/27891)

### Repeated Node child process signals (2026-09-denoland-deno-release-notes)

With `node:child_process`, call `child.kill()` again to send another signal to a child that is still running. [Release change](https://github.com/denoland/deno/pull/36644)

### Sender IDs in Node worker messages (2.9.0-update-2)

The `process` listener for `workerMessage` receives the sender’s thread ID as its second argument, after the message value. [Release change](https://github.com/denoland/deno/pull/35374)

### Web Locks in Node worker threads (2.9.4)

Import `locks` from `node:worker_threads` to use Web Locks for coordination across threads. [Release change](https://github.com/denoland/deno/pull/35963)

### Worker thread messages (2.8.0)

Use `postMessageToThread(threadId, value)` from `node:worker_threads` to send directly to a thread by ID. A `MessagePort` can also clone a `node:crypto` `KeyObject` in a posted message.

### Writable Node stdin terminal flag (2.6.0-update-2)

`process.stdin.isTTY` can be assigned, for example when simulating terminal input in a test. [Release change](https://github.com/denoland/deno/pull/31464)

## Crypto, buffers, compression, and streams

### `ArrayBuffer` input for Node gzip (2.1.0-update-2)

Pass an `ArrayBuffer` directly to `gzip()` or `gzipSync()` from `node:zlib`. [Release change](https://github.com/denoland/deno/pull/26762)

### Backpressure when adapting Node readables (2.9.5)

The Web stream returned by `Readable.toWeb()` applies backpressure to the Node readable as the consumer slows down. [Release change](https://github.com/denoland/deno/pull/36321)

### HKDF with typed arrays (2.5.0)

`node:crypto`'s `hkdfSync()` now derives the correct bytes when passed typed array inputs other than `Uint8Array`.

### Node Buffer backing storage (2.4.0-update-2)

`Buffer` supports resizable `ArrayBuffer` backing storage. The backing `ArrayBuffer` of the shared Buffer pool is marked untransferable. [Resizable buffers](https://github.com/denoland/deno/pull/29578) [Pool transfer behavior](https://github.com/denoland/deno/pull/29612)

### Node Buffer search length (2.9.4)

`Buffer.indexOf()`, `Buffer.lastIndexOf()`, and `Buffer.includes()` accept an additional length argument to bound the search. [Release change](https://github.com/denoland/deno/pull/35872)

### Node cryptographic key formats (2.8.0)

`node:crypto` supports AES Key Wrap with and without padding, and can import and export encrypted PKCS#8 private keys in PEM and DER formats.

### Node duplex stream conversion (2.9.3)

`Duplex.toWeb()` from `node:stream` emits deprecation warning `DEP0201` when called with the `type` option. [Release change](https://github.com/denoland/deno/pull/35972)

### Node hash and HMAC constructors (2.4.0-update-2)

The `Hash` and `Hmac` constructors are deprecated. Create instances with `createHash()` and `createHmac()` from `node:crypto`. [Release change](https://github.com/denoland/deno/pull/29774)

### Node key objects in RSA operations (2.4.0-update-2)

Pass a `KeyObject` directly to `publicEncrypt()` or `privateDecrypt()` from `node:crypto`. [Release change](https://github.com/denoland/deno/pull/29798)

### Node Zstandard compression (2.7-guide)

`node:zlib` supports Zstandard compression. Its stream write callbacks now run asynchronously.

### Promise-based Node key generation (2.1.0)

`generateKeyPair` from `node:crypto` supports `promisify` from `node:util`, so you can await the generated key pair.

```ts
import { generateKeyPair } from "node:crypto";
import { promisify } from "node:util";

const { publicKey, privateKey } = await promisify(generateKeyPair)("ed25519", {});
```

### Raw ChaCha20 in Node crypto (2.9.4)

Use `createCipheriv("chacha20", key, iv)` from `node:crypto` to create a raw ChaCha20 cipher. [Release change](https://github.com/denoland/deno/pull/36016)

### SPKAC support in Node crypto (2.4.0-update-2)

`Certificate` from `node:crypto` supports verifying SPKAC data and extracting its public key or challenge. [Release change](https://github.com/denoland/deno/pull/29828)

### UTF-8 byte order marks in Node buffers (2.4.0-update-2)

`Buffer.toString("utf8")` preserves a leading byte order mark as `U+FEFF` in the decoded string. [Release change](https://github.com/denoland/deno/pull/29896)

## SQLite databases and statements

### Built-in SQLite (2.2-guide)

Deno supports `DatabaseSync` from `node:sqlite` for local or in-memory databases. Run this file-backed example with `deno run --allow-read --allow-write db.ts`.

```ts
import { DatabaseSync } from "node:sqlite";

const db = new DatabaseSync("test.db");
console.log(db.prepare("SELECT ? AS name").all("Bob"));
db.close();
```

### Node SQLite authorization and tag stores (2.7-guide)

`node:sqlite` supports `DatabaseSync.setAuthorizer()` and `SQLTagStore`. Deno enables SQLite’s defensive option for `DatabaseSync` connections.

### Node SQLite functions, backups, and statement options (2.6-guide)

`node:sqlite` exports `backup()`, and `DatabaseSync` supports `function()`, `aggregate()`, and automatic closing with `using`. Statements expose `columns()` and `setAllowUnknownNamedParameters()`. Deno permits `ATTACH DATABASE` when launched with `--allow-all`.

### Read-only SQLite databases (2.2.0)

Pass `{ readOnly: true }` to open an existing database without allowing SQL writes, as in `new DatabaseSync("data.db", { readOnly: true })`.

### Reusing a Node SQLite statement iterator (2.6.0-update-2)

After an iterator from `StatementSync.iterate()` is exhausted, call `iterate()` again on the same statement to start a new traversal. [Release change](https://github.com/denoland/deno/pull/31361)

### SQLite batch execution and row iteration (2.2.0)

`DatabaseSync.exec()` executes multiple SQL statements from one string. `StatementSync.iterate()` yields rows one at a time and accepts named bindings, for example `db.prepare("SELECT :id AS id").iterate({ ":id": 42n })`.

### SQLite database images and limits (2.8.0)

`node:sqlite` can copy a database through a serialized image with `replica.deserialize(db.serialize())`, where both objects are `DatabaseSync` connections. `DatabaseSync` also exposes its SQLite limits via `db.limits`.

### SQLite deserialization during callbacks (2.9.3)

Defer `DatabaseSync.deserialize()` until the active SQLite callback on that connection has returned. Deno now guards against deserialization during callbacks. [Release change](https://github.com/denoland/deno/pull/36023)

### SQLite extension loading (2.3.0)

A `DatabaseSync` connection from `node:sqlite` supports loading a native SQLite extension with `db.loadExtension(path)`.

### SQLite integer and BLOB values (2.2.0)

Prepared statements accept `bigint` bindings, and BLOB columns return `Uint8Array`. Reading an SQLite integer as a JavaScript number throws `RangeError` when the value is outside the safe integer range.

### SQLite sessions and changesets (2.2.0)

Use `DatabaseSync.createSession()` to track changes and `applyChangeset()` to replay them on another database with the same schema. The `node:sqlite` constants include conflict responses such as `constants.SQLITE_CHANGESET_OMIT`.

```js
import { DatabaseSync } from "node:sqlite";

const source = new DatabaseSync(":memory:");
const replica = new DatabaseSync(":memory:");
const schema = "CREATE TABLE items (id INTEGER PRIMARY KEY)";
source.exec(schema);
replica.exec(schema);

const session = source.createSession();
source.exec("INSERT INTO items VALUES (1)");
replica.applyChangeset(session.changeset());
session.close();
source.close();
replica.close();
```

### SQLite statement SQL getters (2.2.0)

On a prepared statement, `sourceSQL` exposes the original SQL and `expandedSQL` exposes it with bound values substituted.

### SQLite version in Node process metadata (2.6.0)

Read `process.versions.sqlite` to get the bundled SQLite version.

## Filesystem and file descriptors

### File URLs with non-UTF-8 paths (2.8.3)

Use `fileURLToPathBuffer()` from `node:url` when a file URL can contain path bytes that cannot be represented as UTF-8.

### File watcher open errors (2.8.1)

`watch()` from `node:fs` reports failures opening the watcher through its `error` event. Attach an `error` listener to the returned `FSWatcher` to handle those failures.

### Flushing Node file writes (2.9.5)

Use `await writeFile("out.txt", "data", { flush: true })` with `writeFile` from `node:fs/promises` to sync the file before the write resolves. [Release change](https://github.com/denoland/deno/pull/36290)

### Following symlinks in Node filesystem globs (2.9.2)

Pass `{ followSymlinks: true }` to `fs.glob()` from `node:fs` to traverse symlinks while matching paths. [Release change](https://github.com/denoland/deno/pull/35524)

### Node directory listing order (2.9.5)

`readdir()` from `node:fs` returns entries in sorted order to match Node. [Release change](https://github.com/denoland/deno/pull/36341)

### Node file descriptor mode on Windows (2.6.0-update-2)

`fchmod()` from `node:fs` is implemented on Windows. [Release change](https://github.com/denoland/deno/pull/30704)

### Node file descriptor permissions and ownership (2.4.0-update-2)

`node:fs` supports `fchmod()` and `fchmodSync()` to change the mode of an open file, and `fchown()` and `fchownSync()` to change its owner and group. [File mode](https://github.com/denoland/deno/pull/29791) [Ownership](https://github.com/denoland/deno/pull/29408)

### Node file-reading options (2.6.0)

`FileHandle.readFile()` honors the `signal` option for cancellation. The `node:fs` functions `readFile()` and `readFileSync()` honor their `flag` option.

### Node filesystem and crypto compatibility (2.6-guide)

`FileHandle` supports `appendFile()` and `readLines()`, `node:fs/promises` exports `statfs()`, and `fs.glob()` accepts a file URL as `cwd`. `node:crypto` accepts `ArrayBuffer` inputs to `timingSafeEqual()` and honors `authTagLength` in `createCipheriv()` for GCM.

### Node filesystem APIs

**2.7-guide:** `node:fs` exports `openAsBlob()`, and `FileHandle` supports `readableWebStream()` and `readv()`. `fs.rm()` removes a symlink without following it to its target.

**2.2-guide:** `node:fs` accepts file descriptors in `readFile()` and `readFileSync()` and supports the `recursive` option in `readdir()`. Promise-based `FileHandle` now implements `chmod()`, `stat()`, `truncate()`, `writev()`, `chown()`, `sync()`, and `utimes()`.

### Node filesystem globbing (2.4-guide)

Deno supports `glob()` and `globSync()` in `node:fs` and `glob()` in `node:fs/promises`. The promise API yields paths through an async iterator, as in `for await (const path of glob("**/*.ts")) console.log(path)`.

### Node filesystem watch options (2.8.0)

`node:fs`’s `watch()` supports `encoding` for the event’s filename. Pass `{ signal: controller.signal }` to `watch()` or `node:fs/promises`’s `watch()` to stop watching when the controller aborts.

### Node symlink filesystem APIs (2.4.0)

`node:fs` exposes `lchmod`, `lchmodSync`, and `fs.promises.lchmod`. `node:fs/promises` exports `lchown` and `lutimes`.

### Optional Node file close callback (2.6.0-update-2)

`fs.close(fd)` accepts an omitted callback. Supply a callback when you need to observe completion or handle an error. [Release change](https://github.com/denoland/deno/pull/30720)

### Options objects for Node file descriptor writes (2.6.0-update-2)

Pass an options object with `offset`, `length`, and `position` when writing a buffer with `write()` or `writeSync()` from `node:fs`. [Release change](https://github.com/denoland/deno/pull/30999)

```js
import { closeSync, openSync, writeSync } from "node:fs";

const fd = openSync("output.txt", "w");
try {
  writeSync(fd, Buffer.from("hello"), { offset: 1, length: 2, position: 0 });
} finally {
  closeSync(fd);
}
```

### Promise-based file descriptor stats (2.7.0)

Deno removed `fs.promises.fstat`. Call `fileHandle.stat()` for a file opened with `node:fs/promises`.

### Raw bytes from Node realpath (2.6.0-update-2)

Pass `{ encoding: "buffer" }` to `realpath()` from `node:fs` to receive the resolved path as a `Buffer`. [Release change](https://github.com/denoland/deno/pull/30885)
