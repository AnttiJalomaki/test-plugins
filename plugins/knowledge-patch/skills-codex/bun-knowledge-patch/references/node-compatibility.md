# Node.js compatibility

Read version-attributed behavior in its stated release context.

## Topics

- [Compatibility limits](#compatibility-limits)
- [Modules and VM contexts](#modules-and-vm-contexts)
- [Native addons and Node-API](#native-addons-and-node-api)
- [Filesystem APIs](#filesystem-apis)
- [Workers and cluster](#workers-and-cluster)
- [Processes and async context](#processes-and-async-context)
- [Streams, buffers, and encodings](#streams-buffers-and-encodings)
- [Cryptography](#cryptography)
- [Diagnostics, inspector, and performance](#diagnostics-inspector-and-performance)
- [Utilities and terminal APIs](#utilities-and-terminal-apis)

## Compatibility limits

### Async hooks and message context (nodejs-compatibility)

Low-level async IDs are always `0`, including `EventEmitterAsyncResource.asyncId`, and `createHook()` callbacks are limited to `init` for `process.nextTick()`. `AsyncLocalStorage` context does not propagate into `MessagePort`, `BroadcastChannel`, or `Worker` events.

### Buffer size limit (nodejs-compatibility)

A single `Buffer` can hold at most 4 GiB (`buffer.constants.MAX_LENGTH` is `2 ** 32`).

### Child process IPC and stdio (nodejs-compatibility)

Use JSON serialization for IPC between Bun and Node.js because `serialization: "advanced"` requires Bun at both ends. IPC supports `net.Socket`, `net.Server`, and `dgram.Socket` handles but excludes HTTP servers, `subprocess.channel.ref()` and `.unref()` are unavailable, and `spawnSync()` omits extra stdio pipes from `output`.

### Console output capture (nodejs-compatibility)

The global console writes directly to the stdout and stderr file descriptors, bypassing replacements for `process.stdout.write` and `process.stderr.write`. `console.trace()` writes to stdout, and `console.time*()` writes to stderr.

### Diagnostics channels (nodejs-compatibility)

Keep a reference to a `Channel` while using it because a subscription alone does not keep it alive. Built-in `http.server.*`, `net`, `module`, `console`, `child_process`, and `worker_threads` channels and `boundedChannel()` are unavailable.

### DNS resolver differences (nodejs-compatibility)

Subclass `dns.promises.Resolver` if you need to extend a resolver. The callback-style `dns.Resolver` cannot be subclassed, the `maxTimeout` option is ignored, and `resolveTlsa()` is unavailable.

### Fetch and request options (nodejs-compatibility)

`fetch()` ignores `integrity`. `Request` also ignores `credentials`, `referrer`, and `referrerPolicy`, and lacks `keepalive` and `duplex`.

### HTTP server listeners (nodejs-compatibility)

`http.Server` does not inherit from `net.Server`. It ignores `listen(handle)`, the `fd`, `ipv6Only`, and `signal` listen options, and the server-level `keepAlive` and `keepAliveInitialDelay` options.

### HTTPS server and socket methods (nodejs-compatibility)

`https.Server` uses `http.Server` with TLS options. HTTPS request sockets expose `encrypted`, `authorized`, and `servername` but lack `getPeerCertificate()` and `getCipher()`, and the HTTPS server lacks `setSecureContext()`, `addContext()`, `SNICallback`, and `handshakeTimeout` support.

### Ignored HTTP/2 limits (nodejs-compatibility)

`node:http2` accepts but ignores `maxDeflateDynamicTableSize`, `peerMaxConcurrentStreams`, `streamResetBurst`, `streamResetRate`, and `maxOriginSetSize`.

### Inspector session commands (nodejs-compatibility)

`node:inspector` and `node:inspector/promises` sessions support `Profiler`, `Runtime.enable`, and `NodeTracing`. `Runtime.evaluate` and `HeapProfiler` are unavailable through `Session`, and `inspector.open()` throws in a worker.

### Legacy assertion semantics (nodejs-compatibility)

Legacy `assert.deepEqual()` applies `Bun.deepEquals()` rules and skips Node's loose `==` coercion. Function-valued and printf-style assertion messages receive no special formatting.

### Legacy domain error handling (nodejs-compatibility)

`Domain` catches synchronous exceptions inside `run()` and `bind()` and errors from emitters passed to `add()`. Errors from timers, `process.nextTick()`, promises, and other async callbacks bypass the domain.

### Module loader hooks (nodejs-compatibility)

Use `Bun.plugin()` for loader customization because `module.register()` has no effect and `registerHooks()` is missing. `Module#load()`, `findPackageJSON()`, `stripTypeScriptTypes()`, and `getSourceMapsSupport()` / `setSourceMapsSupport()` are also unavailable, and `syncBuiltinESMExports()` is a no-op.

### Node crypto algorithms and controls (nodejs-compatibility)

`node:crypto` has no `ed448`, `x448`, `rsa-pss`, `dsa`, or `dh` key types, supports only P-224/256/384/521 EC curves, and lacks CCM, OCB, and XTS ciphers. Use Web Crypto for ChaCha20-Poly1305, which is absent from `node:crypto`, and account for `setFips()` being a no-op, `setEngine()` throwing, and `secureHeapUsed()` returning `undefined`.

### OS user information (nodejs-compatibility)

`os.userInfo()` takes `username`, `shell`, and `homedir` from `USER`, `SHELL`, and `HOME`. On Linux ARM64, `os.machine()` returns `"arm64"`.

### Path glob matching (nodejs-compatibility)

`path.matchesGlob()` matches dotfiles with `*` and lacks extglob support.

### Performance observation (nodejs-compatibility)

Use `PerformanceObserver` from `node:perf_hooks` to observe `function`, `net`, `http`, and `http2` entries. The runtime emits no `gc`, `dns`, or `resource` entries, and importing `node:perf_hooks` adds `timerify()`, a zero-valued `eventLoopUtilization()`, and placeholder `nodeTiming` to global `performance`.

### Process diagnostics and control (nodejs-compatibility)

`process.getActiveResourcesInfo()`, `_getActiveHandles()`, and `_getActiveRequests()` return empty arrays, and `process.report.writeReport()` writes nothing. Setting `process.title` has no effect on macOS and Linux, and `process.setSourceMapsEnabled()` is a no-op.

### SQLite backups and native libraries (nodejs-compatibility)

`node:sqlite`'s `backup()` blocks the event loop, and binary database paths must be valid UTF-8. On macOS, call `require("bun:sqlite").Database.setCustomSQLite(path)` before opening the database if you need extension loading or the system library lacks the session and changeset APIs.

### Stream state checks (nodejs-compatibility)

`stream.isReadable()`, `stream.isWritable()`, `stream.isErrored()`, and `Readable.isDisturbed()` work only with Node.js streams.

### Structured clone transfer limits (nodejs-compatibility)

Only `ArrayBuffer` and `MessagePort` are transferable, so web streams cannot go in a transfer list for `postMessage()` or `structuredClone()`. Cloned `Error` objects lose their `cause`.

### TCP file descriptor wrapping (nodejs-compatibility)

`new net.Socket({ fd })` wraps an existing descriptor for writes only. When passing a handle to `net.Server.listen()`, use an object with `fd`.

### Temporal file timestamps (nodejs-compatibility)

`fs.Stats` lacks `atimeInstant`, `mtimeInstant`, `ctimeInstant`, and `birthtimeInstant`.

### TLS session resumption (nodejs-compatibility)

`node:tls` ignores `ticketKeys` and lacks the server events `'newSession'` and `'resumeSession'`, so session resumption across processes is unavailable. `pskCallback` and OCSP stapling via `requestOCSP` are unsupported, and socket renegotiation always fails.

### Trace timing and categories (nodejs-compatibility)

Bun writes `node:trace_events` output at process exit. The `node.async_hooks` category records timers only, and the `v8` category is a placeholder.

### TTY streams on redirected descriptors (nodejs-compatibility)

`node:tty` streams extend filesystem streams. Constructing one on a non-terminal file descriptor succeeds with `isTTY` set to `false`.

### UDP multicast membership (nodejs-compatibility)

Call `socket.bind()` before `socket.addMembership()` on a `node:dgram` socket. Adding membership does not bind the socket implicitly.

### Utility API gaps (nodejs-compatibility)

`node:util` lacks `diff()`, `transferableAbortSignal()`, and `transferableAbortController()`. `debuglog()` ignores its callback and returns a logger without an `enabled` property.

### V8 serialization format (nodejs-compatibility)

Read and write `node:v8` serialized data with the same runtime because Bun's `serialize()` and `deserialize()` use a wire format incompatible with Node.js. The `Serializer` and `Deserializer` classes are unavailable.

### VM import results and memory accounting (nodejs-compatibility)

If `importModuleDynamically` returns a promise that fulfills with a `vm.Module`, `import()` resolves to the module object itself. `vm.measureMemory()` reports whole-heap figures for each context.

### WASI commands and process exit (nodejs-compatibility)

Run a WASI command with `bun ./program.wasm`, or use the `WASI` instance's `wasiImport` when instantiating it yourself. `getImportObject()` and `initialize()` are unavailable, and the `version`, `returnOnExit`, `stdin`, `stdout`, and `stderr` options are ignored, so a guest call to `proc_exit` exits the host process.

### Worker thread options and message ports (nodejs-compatibility)

`Worker` ignores `trackUnmanagedFds`, and `execArgv` only populates the worker's `process.execArgv`. Import `node:worker_threads` before calling EventEmitter-style methods such as `port.on()` on a global `MessagePort`.

## Modules and VM contexts

### `createRequire()` from virtual paths (1.2.2)

`createRequire()` from `node:module` can now resolve dependencies from a virtual file path that does not exist on disk. For example, `createRequire("file:///app/@vue/server-renderer")("vue")` resolves `vue` from that location in a Nuxt project under `/app`.

### CommonJS child modules (1.2.6)

`module.children` now contains the child modules loaded by the current CommonJS module through `require()`.

### CommonJS detection (1.2-guide)

A leading `"use strict"` marks an otherwise ambiguous module as CommonJS. Bun rewrites `require.main === module` to `import.meta.main`, so that entrypoint check can coexist with ESM imports.

### CommonJS entrypoint ID (1.2.6)

`module.id` is `"."` in the CommonJS entrypoint and the file's absolute path when it is loaded as a dependency.

### CommonJS loader for unknown extensions (1.3-guide)

`require()` loads files with unrecognized extensions as JavaScript. Review calls such as `require("./asset.custom")` if they relied on the file loader.

### Compiling functions with `node:vm` (1.2.6)

Bun implements `vm.compileFunction()` for compiling a function body with named parameters. For example, `vm.compileFunction("return value * 2", ["value"])(4)` returns `8`.

### Custom CommonJS extensions (1.2.9)

Register a loader in `require.extensions` to handle a custom file suffix. For example, with `message.custom` beside the script, compile a CommonJS export when that file is required.

```js
require.extensions[".custom"] = (module, filename) => {
  module._compile('module.exports = "hello";', filename);
};

console.log(require("./message.custom")); // hello
```

### Dynamic imports of unsupported Node built-ins (1.3.10)

In CommonJS, a dynamic import of an unsupported `node:` module now rejects at runtime, so `try`/`catch` around `await import("node:sqlite")` can handle the failure.

### Module resolution hooks (1.3.2)

`Module._resolveFilename` forwards the options object to overridden implementations and uses `options.paths` for lookup. A supplied `paths` value must be an array or resolution throws `ERR_INVALID_ARG_TYPE`.

### Node.js built-in modules (1.4)

Bun implements `node:repl`, `node:trace_events`, and `node:domain`. The `node:quic` and `node:sqlite` modules are also available.

### Programmatic sourcemap lookup (1.2.19)

Import `SourceMap` and `findSourceMap()` from `node:module`. Use `new SourceMap(payload).findEntry(line, column)` to map a generated position to its original location, or use `findSourceMap()` to retrieve a map associated with a file.

### Search locations for `require.resolve()` (1.2.9)

Pass `paths` to resolve a package from explicit search locations, as in `require.resolve("my-package", { paths: ["./lib", "./src"] })`.

### Unknown built-in module errors (1.2.6)

Bun preserves the `node:` prefix during resolution. Importing an unknown built-in such as `node:nonexistent` throws `ERR_UNKNOWN_BUILTIN_MODULE`.

### VM contexts with ordinary globals (1.2.19)

With `vm` imported from `node:vm`, create a context using `const context = vm.createContext(vm.constants.DONT_CONTEXTIFY)`. In that context, `vm.runInContext("globalThis", context) === context` is true.

### VM module evaluation and linking

**1.4-3 — VM module linking and microtasks.**

`vm.SourceTextModule` supports `moduleRequests`, `linkRequests()`, `instantiate()`, and `hasTopLevelAwait()`. Use `vm.createContext({}, { microtaskMode: "afterEvaluate" })` to drain context microtasks after evaluation.

**1.2.16 — Synthetic modules in `node:vm`.**

Use `vm.SyntheticModule` to expose values computed in JavaScript as module exports. Declare their names in the constructor and set their values with `this.setExport()` in the evaluation callback.

```js
import vm from "node:vm";

const synthetic = new vm.SyntheticModule(["answer"], function () {
  this.setExport("answer", 42);
});
await synthetic.link(() => {});
await synthetic.evaluate();
console.log(synthetic.namespace.answer); // 42
```

**1.2.15 — ECMAScript modules in `node:vm`.**

Use `vm.SourceTextModule` to evaluate an ES module in a VM context. Resolve static imports with `link()`, then call `evaluate()` and read the module's exports from `namespace`.

```js
import vm from "node:vm";

const context = vm.createContext({ multiplier: 5 });
const entry = new vm.SourceTextModule(
  `import { n } from "./dep.js"; export const result = n * multiplier;`,
  { context },
);
await entry.link(async (specifier) => {
  if (specifier === "./dep.js") {
    return new vm.SourceTextModule("export const n = 10;", { context });
  }
  throw new Error(`Unknown import ${specifier}`);
});
await entry.evaluate();
console.log(entry.namespace.result); // 50
```

### VM script cache and default options

**1.2.12 — Cached code in `node:vm` scripts.**

`vm.Script` supports the `produceCachedData` and `cachedData` options and exposes `createCachedData()`. Pass the cache back when constructing a script from the same source.

```js
import { Script } from "node:vm";

const source = "40 + 2";
const script = new Script(source, { produceCachedData: true });
const cachedData = script.createCachedData();
const result = new Script(source, { cachedData }).runInNewContext();
```

**1.2.7 — Explicit `undefined` in `node:vm` options.**

`vm.runInNewContext()` applies the default when `timeout`, `cachedData`, or `produceCachedData` is explicitly `undefined`.

## Native addons and Node-API

### Disable native addons (1.2.13)

Run `bun --no-addons app.js` to disable native addon loading. With the flag set, `process.dlopen()` throws `ERR_DLOPEN_DISABLED` and package export resolution skips the `"node-addons"` condition.

### DuckDB native addon compatibility (1.2.2)

Bun now loads the DuckDB native addon. The fix handles Node-API addons whose `napi_register_module_v1` entry point returns a null pointer.

### libuv functions for native add-ons (1.2.9)

Node-API add-ons can use `uv_mutex_init`, `uv_mutex_init_recursive`, `uv_mutex_destroy`, `uv_mutex_lock`, `uv_mutex_trylock`, `uv_mutex_unlock`, `uv_hrtime`, and `uv_once`.

### Native addon finalization and explicit exit

**1.4.1 — Node-API cleanup on explicit exit.**

Calling `process.exit()` on the main thread now skips native addon finalizers and cleanup hooks. Complete any essential cleanup before explicitly exiting.

**1.4-3 — Node-API version and finalizers.**

Bun reports Node-API version 10 and provides Node 26's five experimental `node_api_*` functions. At process exit, `napi_wrap` finalizers run in reverse registration order and may call `napi_delete_reference()`.

### Native addon V8 APIs

**1.3.5 — V8 value checks for native addons.**

Native addons can use `v8::Value::IsMap()`, `IsArray()`, `IsInt32()`, and `IsBigInt()`.

**1.2.19 — V8 APIs for native addons.**

Addons can now use `v8::Array::New`, `v8::Object::Get`, `v8::Object::Set`, and `v8::Value::StrictEquals` on Bun.

**1.2-guide — Native addons using V8 APIs.**

The partial V8 C++ API implementation lets `cpu-features` load in Bun 1.2. Support for `node-canvas@v2` and `node-sqlite3` is still pending in this release.

### Native error classification for pnpm (1.2.2)

`util.types.isNativeError()` now returns `true` for Bun's `ResolveMessage` and `BuildMessage` errors, allowing pnpm to run under Bun.

### Node-API async work (1.2.9)

`napi_create_async_work` returns `napi_invalid_arg` for a null execute callback and permits a null completion callback. `napi_cancel_async_work` can cancel queued work before execution starts, and any completion callback receives `napi_cancelled`.

### Node-API buffers and shared memory

**1.2.18 — ArrayBuffer-backed native addon buffers.**

`napi_create_buffer_from_arraybuffer` creates a buffer that shares the input ArrayBuffer's memory, so a write through either view affects both.

**1.2.3 — Node-API buffer recognition.**

`napi_is_buffer()` reports true for `Buffer`, `Uint8Array`, `BigUint64Array`, and `DataView` instances. `napi_is_typedarray()` reports true for both of those typed arrays.

### Node-API module state (1.2.5)

Each native Node-API module receives its own `napi_env`, so multiple modules that store per-environment data can coexist in one process.

## Filesystem APIs

### `fs.Dir` error handling (1.2.2)

Closing an already-closed directory now produces `ERR_DIR_CLOSED`. `dir.read()` raises a `TypeError` for an invalid callback argument.

### BigInt file descriptor stats (1.2.1)

`fs.fstatSync(fd, { bigint: true })` returns `BigIntStats` with integer fields such as `size` and nanosecond timestamps such as `mtimeNs` as `bigint` values.

### Defaults for an empty `fs.Stats` (1.2.1)

Constructing `new fs.Stats()` without arguments gives `undefined` for numeric fields such as `size` and `mtimeMs`, and `Invalid Date` for date fields such as `mtime`.

### Disposable temporary directories and file handles (1.4-3)

`node:fs/promises` supports `await using tmp = await mkdtempDisposable("./scratch-")` for a temporary directory removed at scope exit. `FileHandle` also exposes `pull()` and `writer()`.

### Filesystem glob patterns and results

**1.2.19 — Multiple patterns in filesystem globs.**

`fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` now accept arrays of inclusion patterns and glob strings in the `exclude` array. With `globSync` imported from `node:fs`, use `globSync(["**/*.js", "**/*.ts"], { exclude: ["dist/**"] })`.

**1.2.18 — Directory matches in filesystem globs.**

`fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` now include matching directories by default. Code that opens every match as a file should filter out directories first.

**1.2.17 — Optional glob options.**

`fs.glob()`, `fs.promises.glob()`, and `fs.globSync()` now accept calls that omit the options argument. For example, `globSync("*.js")` from `node:fs` searches the current directory.

**1.2.2 — Node-style filesystem globbing.**

Bun implements `fs.glob()`, `fs.globSync()`, and `fs.promises.glob()`. In this release, pass one pattern per call and work with path strings.

```js
import { glob } from "node:fs/promises";

for await (const path of glob("**/*.js", {
  cwd: "./src",
  exclude: (path) => path.includes("node_modules"),
})) {
  console.log(path);
}
```

### Named pipe access on Windows (1.3.4)

On Windows, `fs.access()` and `fs.accessSync()` from `node:fs` can check named pipe paths such as `\\.\pipe\my-pipe`.

### Node file watching

**1.4-4 — File watcher overflow notifications.**

On Linux and Windows, `fs.watch()` emits a `change` event with a `null` filename when the kernel event queue overflows. Rescan the watched paths if you maintain an index from watch events.

**1.4-3 — Filesystem watch options.**

Pass an `ignore` predicate to `fs.watch()` or `fs.promises.watch()` to omit matching paths. The promise API also accepts a `signal` to cancel the async iterator, as in `watch("./src", { recursive: true, ignore: path => path.includes("node_modules"), signal })`.

**1.3.14 — Recursive file watching on Linux.**

`fs.watch(dir, { recursive: true })` picks up subdirectories created after the watch starts. A watched file that is deleted and recreated emits `change` again on subsequent edits.

**1.2.18 — Polling file watcher events.**

An `fs.watchFile()` watcher emits `stop` on the next tick after `watcher.stop()`. Changes to access time alone no longer emit a `change` event.

### Read lines from a file handle (1.3.1)

`FileHandle.readLines()` from `node:fs/promises` lets you iterate over lines with `for await`. It accepts stream options such as `encoding` and handles empty lines and CRLF line endings.

```js
import { open } from "node:fs/promises";

const file = await open("file.txt");
try {
  for await (const line of file.readLines({ encoding: "utf8" })) {
    console.log(line);
  }
} finally {
  await file.close();
}
```

### Recursive `mkdirSync()` paths on Windows (1.2.13)

When recursively creating an absolute path on Windows, `fs.mkdirSync()` returns the first directory it created with the `\\?\` prefix. For example, `mkdirSync("C:\\path\\to\\directory", { recursive: true })` returns `\\?\C:\path` if `C:\path` is the first directory created.

### Recursive removal with `node:fs` (1.4-2)

`fs.rmdir(path, { recursive: true })` now throws `ERR_INVALID_ARG_VALUE`. Use `await fs.rm(path, { recursive: true, force: true })` with `node:fs/promises`. Omit unset `recursive`, `force`, `retryDelay`, and `maxRetries` options instead of passing `undefined` explicitly.

## Workers and cluster

### Cluster scheduling and socket passing (1.4-3)

`node:cluster` supports round-robin scheduling, `cluster.SCHED_NONE` shared handles, and UDP clustering. Pass a socket to a worker with `worker.send(message, socket)`.

### Worker constructor options (1.4)

`Worker` from `node:worker_threads` supports `resourceLimits`, `stdout`, `stderr`, and `eval`.

### Worker environment and messaging

**release-index — Preload a module in a Worker.**

Pass `preload` when constructing a Bun `Worker` to run a setup module before the worker's entry point.

```js
const worker = new Worker("./worker.ts", { preload: ["./setup.ts"] });
```

**1.4-3 — Worker messaging, environment, and profiling.**

`node:worker_threads` supports `postMessageToThread()` with the receiving thread's `process` event `'workerMessage'`, plus `markAsUntransferable()` and `markAsUncloneable()`. Pass `{ env: SHARE_ENV }` to share a live, writable environment. A worker exposes `getHeapStatistics()`, `cpuUsage()`, and `startCpuProfile()`.

**1.2.23 — Transferred worker message ports.**

After transferring a `MessagePort` to a `node:worker_threads` worker, receive messages with either `port.on("message", handler)` or `port.addEventListener("message", handler)`.

**1.2.13 — Worker environment data.**

Use `setEnvironmentData()` from `node:worker_threads` before creating a worker to make structured data available to it through `getEnvironmentData()`.

```js
// main.js
import { Worker, setEnvironmentData } from "node:worker_threads";
setEnvironmentData("config", { timeoutMs: 1000 });
new Worker("./worker.js");
```

```js
// worker.js
import { getEnvironmentData } from "node:worker_threads";
console.log(getEnvironmentData("config").timeoutMs); // 1000
```

### Worker heap snapshots (1.2.15)

Call `worker.getHeapSnapshot()` on a `node:worker_threads` worker to capture its heap in V8 snapshot format.

### Worker lifecycle and errors

**2026-09-bun-release-notes — Worker startup event order.**

In Bun 1.4.2, a `node:worker_threads` worker emits `'online'` before delivering its first `'message'`. The parent can await `'online'` before attaching its message listener, even when the worker posts during startup.

**1.4-3 — Worker shutdown.**

`await worker.terminate()` resolves with the exit code after the worker and any nested workers have stopped. Messages posted before exit are delivered before `'exit'`. An unsettled top-level `await` exits with code 13, and `process.abort()` inside a worker stops only that worker.

**1.2.14 — Uncaught exceptions in Node.js workers.**

When a `node:worker_threads` worker throws an uncaught exception, its `"error"` listener receives an `Error` object with the original error message.

**1.2.13 — Process event for worker creation.**

Register `process.on("worker", (worker) => console.log(worker.threadId))` before creating a `node:worker_threads` worker to observe its creation. The listener receives the `Worker` instance.

## Processes and async context

### Available memory on Linux (1.3.13)

`os.freemem()` uses `MemAvailable` from `/proc/meminfo`, which includes reclaimable page cache.

### CPU limits in Linux containers (1.3.12)

`os.availableParallelism()` and `navigator.hardwareConcurrency` now account for Linux cgroup CPU limits, so applications can size worker pools to their container quota.

### Exceptions in native callbacks (1.4-2)

Exceptions thrown inside `node:fs`, `node:dns`, or `crypto.pbkdf2()` callbacks now reach `uncaughtException`. Handle recoverable exceptions inside the callback or update error monitoring to listen for that event.

### Live parent process IDs (1.3.13)

`process.ppid` reflects the current parent process on each read, so it can observe reparenting after the original parent exits.

### Node.js 26 compatibility (1.4-2)

`process.versions.modules` is `147`, so packages that select native addon binaries by `NODE_MODULE_VERSION` need a build for that ABI. Replace `res.writeHeader()` with `res.writeHead()`. A paused binary readable's size-less `read()` returns one buffered chunk, so drain it until `read()` returns `null`. Streams configured with `setEncoding()` still return their full buffered string.

### Process environment and warning flags (1.4-3)

Assigning `process.env.TZ` changes the local-time rendering of existing `Date` instances, values assigned to `process.env` become strings, and `structuredClone(process.env)` works. Bun honors `--no-warnings`, `--trace-warnings`, `--trace-deprecation`, `--redirect-warnings`, and `--disable-warning`.

### Process memory-pressure notifications (1.4)

Listen for `memoryPressure` on `process` to release caches when the OS is low on memory. macOS reports `warning` or `critical`, and Linux and Windows report `critical`.

```js
const cache = new Map();
process.on("memoryPressure", () => cache.clear());
```

### Process reports on Windows (1.2.23)

On Windows, `process.report.getReport()` now returns diagnostics that include system information, JavaScript heap statistics, stack traces, and loaded libraries.

### Reported Node.js version (1.2.18)

`process.version` now returns `"v24.3.0"` and `process.versions.node` returns `"24.3.0"`.

### Runtime feature detection (1.2.19)

`process.features.typescript` is `"transform"`. The `require_module` and `openssl_is_boringssl` properties on `process.features` are both `true`.

### Scoped async context (1.4-3)

`AsyncLocalStorage` accepts `defaultValue` and `name`. Use `withScope()` with `using` to restore the previous context when the block ends.

```js
import { AsyncLocalStorage } from "node:async_hooks";
const requestId = new AsyncLocalStorage({ defaultValue: "-", name: "requestId" });
{
  using scope = requestId.withScope("abc");
  console.log(requestId.getStore()); // abc
}
console.log(requestId.getStore()); // -
```

### Suppress process warnings (1.2.19)

Bun now honors `NODE_NO_WARNINGS=1` when running scripts.

## Streams, buffers, and encodings

### `TextDecoder` encoding labels (1.2.12)

Encoding labels containing a NUL byte now throw a `RangeError`. The `.encoding` property returns the normalized name for every supported encoding, so `new TextDecoder("utf-16be").encoding` returns `"utf-16be"`.

### `TextDecoder` fatal option coercion (1.2.12)

`TextDecoder` now coerces `fatal` to a boolean. In JavaScript, `new TextDecoder("utf-8", { fatal: 1 }).fatal` is `true`, and passing `0` or `null` makes it `false`.

### Async iteration on standard output and error (1.2.20)

`process.stdout` and `process.stderr` expose `[Symbol.asyncIterator]` when backed by a TTY or pipe.

### Bounded Buffer searches (1.4-3)

Buffer instances support the `end` bound in `indexOf()`, `lastIndexOf()`, and `includes()`.

### Clearing immediates and timers (1.2.18)

Use `clearImmediate()` for `setImmediate()` handles. Use either `clearTimeout()` or `clearInterval()` for handles from `setTimeout()` and `setInterval()`.

### Compression dictionaries (1.4-3)

`node:zlib` supports Brotli and Zstandard dictionaries.

### Experimental iterable streams (1.4-3)

Run `bun --experimental-stream-iter app.js` to import `node:stream/iter` and `node:zlib/iter`.

### Legacy encodings in TextDecoder (1.4-3)

`TextDecoder` recognizes every WHATWG encoding label, including previously missing single-byte encodings such as `new TextDecoder("iso-8859-5")`.

### Monitor Web Stream completion (1.4-4)

`finished(stream, callback)` from `node:stream` accepts WHATWG `ReadableStream` and `WritableStream` instances.

### Passing an AbortController to promise timers (1.2.16)

Functions in `node:timers/promises` now accept an `AbortController` directly as the options argument. For example, `setTimeout(100, undefined, controller)` rejects with an `AbortError` if `controller.abort()` is called before the timer completes.

### Zero-filled buffer allocations (1.2.1)

Run `bun --zero-fill-buffers script.js` to zero-fill new buffers, including those created by `Buffer.allocUnsafe()`.

### Zstandard in `node:zlib` (1.2.17)

`node:zlib` now supports Zstandard compression and decompression through its synchronous, asynchronous, and streaming APIs.

## Cryptography

### Argon2 in `node:crypto` (1.4.1)

Bun implements `argon2()` and `argon2Sync()` for `argon2d`, `argon2i`, and `argon2id`. The async form runs on the thread pool and takes a callback.

```js
import { argon2Sync } from "node:crypto";

const key = argon2Sync("argon2id", {
  message: "pw", nonce: "saltsalt", parallelism: 1,
  tagLength: 32, memory: 8, passes: 1,
});
```

### Cloning cryptographic keys (1.2.11)

`structuredClone()` accepts both `node:crypto` `KeyObject` and Web Crypto `CryptoKey` instances. The `KeyObject` hierarchy includes `SecretKeyObject`, `PublicKeyObject`, and `PrivateKeyObject`.

```js
import { generateKeySync } from "node:crypto";

const key = generateKeySync("aes", { length: 128 });
console.log(key.equals(structuredClone(key))); // true
```

### Default digest for EC signatures (2026-09-bun-release-notes)

In Bun 1.4.1, `crypto.sign(null, data, ecKey)` uses SHA-256 when signing with an elliptic-curve key.

### HKDF key derivation (1.2.6)

Bun implements `hkdf()` and `hkdfSync()` from `node:crypto`.

### Post-quantum signatures and key encapsulation

**1.4-update-2 — Signing with ML-DSA in `node:crypto`.**

Generate keys with `ml-dsa-44`, `ml-dsa-65`, or `ml-dsa-87` and pass `undefined` as the algorithm to `sign()` and `verify()`. ML-DSA public keys exported as JWK use `kty: "AKP"`.

```js
import { generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ml-dsa-65");
const message = Buffer.from("hello");
const signature = sign(undefined, message, privateKey);
console.log(verify(undefined, message, publicKey, signature)); // true
```

**1.4-2 — Web Crypto key encapsulation.**

Bun 1.4.0 adds ML-KEM key-pair generation to `node:crypto`. Use `crypto.subtle` for ML-KEM-768 and ML-KEM-1024 encapsulation and decapsulation. The 1.4.0 release notes list the Node Crypto `encapsulate()` and `decapsulate()` methods as planned for a later release.

```js
const algorithm = { name: "ML-KEM-768" };
const { publicKey, privateKey } = await crypto.subtle.generateKey(
  algorithm, true, ["encapsulateBits", "decapsulateBits"]
);
const { ciphertext } = await crypto.subtle.encapsulateBits(algorithm, publicKey);
const secret = await crypto.subtle.decapsulateBits(algorithm, privateKey, ciphertext);
```

**1.4 — Post-quantum cryptography.**

`crypto.subtle` and `node:crypto` support ML-DSA signatures.

### Prime generation and checking

**1.2.11 — Default return type for prime generation.**

By default, `generatePrimeSync()` returns an `ArrayBuffer` and `generatePrime()` passes an `ArrayBuffer` to its callback. Use `Buffer.from(prime)` when you need Buffer methods.

**1.2.6 — Prime generation and checking.**

Bun implements `generatePrime()`, `generatePrimeSync()`, `checkPrime()`, and `checkPrimeSync()` from `node:crypto`.

### RSA signature digests (2026-11-bun-release-notes)

RSA signatures in `node:crypto` now support SHA-3, SHA-512/224, SHA-512/256, and RIPEMD-160. These digests previously raised `ERR_OSSL_RSA_UNKNOWN_ALGORITHM_TYPE` for RSA signatures.

### RSA verification algorithm default (1.2.22)

`crypto.verify()` from `node:crypto` defaults to SHA-256 for RSA keys when its algorithm argument is `null` or `undefined`.

### SHA-3 hashing and HMAC (1.3.13)

`node:crypto` supports `sha3-224`, `sha3-256`, `sha3-384`, and `sha3-512` in `createHash()`, `createHmac()`, and `getHashes()`. Web Crypto accepts the corresponding `SHA3-*` names for `subtle.digest()` and as the hash for HMAC signing and verification.

```js
import { createHash } from "node:crypto";
const input = new TextEncoder().encode("hello");
const hex = createHash("sha3-256").update(input).digest("hex");
const digest = await crypto.subtle.digest("SHA3-256", input);
```

### Undefined options in `cipher.setAAD()` (1.2.10)

`node:crypto` now treats an explicit `undefined` for `encoding` or `plaintextLength` in the `cipher.setAAD()` options as an omitted property.

### X.509 hex fields (1.4-2)

`X509Certificate.serialNumber`, the legacy certificate modulus, and the corresponding peer-certificate fields now use uppercase hex. Normalize case when comparing stored serials or moduli.

### X25519 key agreement in Web Crypto (1.3.13)

`crypto.subtle.deriveBits()` accepts X25519 keys and rejects small-order public keys. Pass `null` or `0` for the full 32-byte secret.

```js
const local = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const peer = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const secret = await crypto.subtle.deriveBits(
  { name: "X25519", public: peer.publicKey }, local.privateKey, null,
);
```

### X25519 key generation (1.2.1)

`node:crypto` supports `"x25519"` in `generateKeyPair()` and `generateKeyPairSync()` for Diffie–Hellman key exchange. For DER-encoded keys, use SPKI for the public key and PKCS#8 for the private key.

```ts
import { generateKeyPairSync } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("x25519", {
  publicKeyEncoding: { type: "spki", format: "der" },
  privateKeyEncoding: { type: "pkcs8", format: "der" },
});
```

## Diagnostics, inspector, and performance

### Chrome DevTools inspector (1.4-3)

Open a discoverable inspector with `inspector.open(9229, "127.0.0.1")` from `node:inspector`, get its endpoint with `inspector.url()`, and use `waitForDebugger()` to block until a debugger attaches. The inspector also supports the V8 `Profiler` coverage methods.

### Continuous profiling with `dd-trace` (1.4)

`dd-trace` supports request tracing on Bun, and `@datadog/pprof` supports continuous CPU profiling.

### HTTP and filesystem instrumentation (1.4)

OpenTelemetry's `@opentelemetry/instrumentation-http` and `@opentelemetry/instrumentation-fs` export spans for `node:http` and `node:fs`. Their `shimmer` and `require-in-the-middle` dependencies can patch bundled code.

### Node trace event files (1.4-3)

Run `bun --trace-events-enabled --trace-event-categories=node.fs.async,node.http app.js` to capture filesystem and HTTP events. Bun writes Chrome trace data to `node_trace.<rotation>.log` by default. Change the filename with `--trace-event-file-pattern`.

### Performance histograms

**1.2.22 — Event loop delay histogram.**

`monitorEventLoopDelay()` from `node:perf_hooks` is now implemented. Use `histogram.enable()` and `histogram.disable()` to control sampling, and read values such as `histogram.percentile(99)` in nanoseconds.

**1.2.15 — Sample histograms in `node:perf_hooks`.**

`createHistogram()` is now implemented. Set `lowest`, `highest`, and `figures` to configure the recording range and precision.

```js
import { createHistogram } from "node:perf_hooks";

const histogram = createHistogram({ lowest: 1, highest: 1_000_000, figures: 3 });
histogram.record(100);
histogram.record(200);
console.log(histogram.percentile(50));
```

**1.2.5 — Unsupported performance hooks.**

Calling `monitorEventLoopDelay()` or `createHistogram()` from `node:perf_hooks` now throws because these functions are pending implementation.

### Programmatic CPU profiling (1.3.7)

`node:inspector` and `node:inspector/promises` support `Profiler.enable`, `Profiler.disable`, `Profiler.start`, `Profiler.stop`, and `Profiler.setSamplingInterval`. Stopping returns the CPU profile in Chrome DevTools Protocol format.

```js
import inspector from "node:inspector/promises";

const session = new inspector.Session();
session.connect();
await session.post("Profiler.enable");
await session.post("Profiler.start");
const { profile } = await session.post("Profiler.stop");
session.disconnect();
```

### V8 profiling and string inspection (1.4-3)

`node:v8` provides `GCProfiler` and `isStringOneByteRepresentation()`.

## Utilities and terminal APIs

### ANSI styles on redirected output (1.4-update-2)

`styleText()` from `node:util` supports hex colors and returns plain text when the destination stream is not a TTY. Pass `{ validateStream: false }` as its third argument to force ANSI escape codes.

### Disposable promise-based readline interfaces (1.2.21)

`createInterface()` from `node:readline/promises` now implements `Symbol.dispose` and can be declared with `using` to close it at scope exit.

### Interactive input after piped stdin (1.2.22)

After piped stdin ends, `createReadStream("/dev/tty")` can read interactive input from the controlling terminal. `tty.ReadStream` also supports `ref()` and `unref()` to control whether it keeps the event loop alive.

### IPv6 interface scope IDs (1.2.19)

Read the IPv6 scope ID from `scopeid` on entries returned by `os.networkInterfaces()`. Code that read `scope_id` needs the new field name.

### Negated options and default arguments in `util.parseArgs()` (1.2.11)

Set `allowNegative: true` to accept `--no-<name>` for a boolean option and set its value to `false`. When `args` is omitted, `parseArgs()` reads the command-line arguments from `process.argv`.

```js
import { parseArgs } from "node:util";

const { values } = parseArgs({
  args: ["--no-color"],
  options: { color: { type: "boolean" } },
  allowNegative: true,
});
console.log(values.color); // false
```

### Node-compatible interactive mode (1.4-3)

Run `bun --interactive` to open the Node-compatible `node:repl` with top-level `await`, completion, and persistent history.

### Promisifying promise-returning functions (1.2.13)

`util.promisify()` now warns when the wrapped function already returns a promise. Call promise-returning functions directly to avoid the warning.

### Readline commit errors (1.2.11)

In `node:readline/promises`, `Readline.commit()` now rejects on write errors. Handle the rejection when applying queued terminal operations such as `clearLine()`.

### Terminal resize events on Windows (1.3.3)

When the Windows terminal changes size, `process.stdout` emits a `resize` event and the process receives `SIGWINCH`.
