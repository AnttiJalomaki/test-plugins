# Node.js compatibility

- [Documented Node.js compatibility](#documented-nodejs-compatibility)
- [Node.js modules and VM](#nodejs-modules-and-vm)
- [Node-API and native addons](#node-api-and-native-addons)
- [TypeScript declarations](#typescript-declarations)
- [Node.js and Web Crypto](#nodejs-and-web-crypto)
- [Node.js runtime APIs](#nodejs-runtime-apis)

## Documented Node.js compatibility

### Legacy assertion comparisons and messages
Version boundary: unversioned, documented as of 2026-12-20

`assert.deepEqual()` in legacy mode uses `Bun.deepEquals()` semantics even for comparisons that use loose `==` equality in Node.js. Function-valued and printf-style assertion messages receive no special formatting.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Console output capture
Version boundary: unversioned, documented as of 2026-12-20

Console output goes directly to the stdout and stderr file descriptors, so replacing `process.stdout.write` cannot capture it. Object formatting uses Bun’s inspector, `console.trace()` writes to stdout, and `console.time*()` writes to stderr.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### UDP multicast membership
Version boundary: unversioned, documented as of 2026-12-20

`addMembership()` leaves an unbound `node:dgram` socket unbound. Call `bind()` before joining a multicast group.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Diagnostic channels and subscription lifetime
Version boundary: unversioned, documented as of 2026-12-20

Keep a reference to a `Channel` because its subscribers do not keep it alive. Bun provides built-in HTTP client and UDP channels, but lacks `boundedChannel()` and built-in channels for `http.server.*`, `net`, `module`, `console`, `child_process`, and `worker_threads`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### DNS resolver limitations
Version boundary: unversioned, documented as of 2026-12-20

`node:dns` lacks `resolveTlsa()` and ignores the `Resolver` option `maxTimeout`. Only the promise-based `dns.promises.Resolver` can be subclassed.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Temporal filesystem timestamps
Version boundary: unversioned, documented as of 2026-12-20

`fs.Stats` lacks the `Temporal.Instant` timestamp getters, such as `atimeInstant`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTP server listeners
Version boundary: unversioned, documented as of 2026-12-20

`http.Server` has a separate class hierarchy from `net.Server` and ignores the `listen(handle)` overload and the `fd`, `ipv6Only`, and `signal` listen options. The server’s `keepAlive` and `keepAliveInitialDelay` options have no effect.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTPS server and socket APIs
Version boundary: unversioned, documented as of 2026-12-20

`https.Server` uses `http.Server` with TLS options and lacks `setSecureContext()`, `addContext()`, `SNICallback`, and `handshakeTimeout` support. HTTPS uses its own request socket type, with `encrypted`, `authorized`, and `servername` available and `getPeerCertificate()` and `getCipher()` absent.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Operating system identity values
Version boundary: unversioned, documented as of 2026-12-20

`os.userInfo()` takes `username`, `shell`, and `homedir` from the environment variables `USER`, `SHELL`, and `HOME`. On Linux arm64, `os.machine()` returns `"arm64"` where Node returns `"aarch64"`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Glob matching in node:path
Version boundary: unversioned, documented as of 2026-12-20

`path.matchesGlob()` allows `*` to match dotfiles and lacks extglob support.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Stream state checks
Version boundary: unversioned, documented as of 2026-12-20

`stream.isReadable()`, `isWritable()`, `isErrored()`, and `Readable.isDisturbed()` only understand Node.js streams.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TTY streams on redirected descriptors
Version boundary: unversioned, documented as of 2026-12-20

`tty.ReadStream` and `tty.WriteStream` extend the filesystem stream classes. Constructing either with a valid non-TTY file descriptor returns a stream with `isTTY` set to `false`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Async hooks and context across messaging events
Version boundary: unversioned, documented as of 2026-12-20

`createHook()`, `executionAsyncId()`, `triggerAsyncId()`, and `executionAsyncResource()` are stubs except for the `init` hook for `process.nextTick`, and async IDs, including `EventEmitterAsyncResource.asyncId`, are always `0`. `AsyncLocalStorage` context does not propagate into `MessagePort`, `BroadcastChannel`, or `Worker` events.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Child process IPC and stdio
Version boundary: unversioned, documented as of 2026-12-20

Use JSON serialization for IPC between Bun and Node.js since `serialization: "advanced"` only works between Bun processes. `net.Socket`, `net.Server`, and `dgram.Socket` handles can cross that boundary, while HTTP server sockets cannot.

`subprocess.channel` lacks `ref()` and `unref()`, child `stdout` or `stderr` cannot be passed as another child’s `stdio`, and `spawnSync()` omits extra `stdio` pipes from its `output`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Cluster load balancing for HTTP
Version boundary: unversioned, documented as of 2026-12-20

Each cluster worker’s HTTP or HTTPS server binds its own socket. HTTP request load balancing across workers is supported only on Linux via `SO_REUSEPORT`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Key types, ciphers, and engines in node:crypto
Version boundary: unversioned, documented as of 2026-12-20

`node:crypto` lacks the `ed448`, `x448`, `rsa-pss`, `dsa`, and `dh` key types and the CCM, OCB, XTS, and `chacha20-poly1305` ciphers. Its EC curves are limited to P-224, P-256, P-384, and P-521.

`setEngine()` throws, `setFips()` has no effect, and `secureHeapUsed()` returns `undefined`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Error handling in node:domain
Version boundary: unversioned, documented as of 2026-12-20

A domain catches only synchronous errors thrown inside `run()` or `bind()` and errors emitted by emitters registered through `add()`. Timer, `process.nextTick`, promise, and other async callback errors bypass the domain, and `Domain.members` is unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Ignored HTTP/2 options
Version boundary: unversioned, documented as of 2026-12-20

`node:http2` accepts but ignores `maxDeflateDynamicTableSize`, `peerMaxConcurrentStreams`, `streamResetBurst`, `streamResetRate`, and `maxOriginSetSize`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Module hooks and source map lookup
Version boundary: unversioned, documented as of 2026-12-20

Bun supports overriding `require.cache` and `module._resolveFilename`, but `module.register()` and `syncBuiltinESMExports()` have no effect, and `registerHooks()` is unavailable. `findSourceMap()` always returns `undefined`, and Bun lacks `getSourceMapsSupport()`, `setSourceMapsSupport()`, `Module#load()`, `findPackageJSON()`, `stripTypeScriptTypes()`, and `module.isPreloading`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TCP file descriptor handling
Version boundary: unversioned, documented as of 2026-12-20

`net.Server.listen(handle)` only accepts a handle of the form `{ fd }`. `new net.Socket({ fd })` wraps an existing descriptor for writes only, and `BlockList` lacks `toJSON()` and `fromJSON()`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Performance observers and placeholder metrics
Version boundary: unversioned, documented as of 2026-12-20

Import `node:perf_hooks` to get Node-specific additions on global `performance`, and use the module’s `PerformanceObserver` for Node-only entries such as `function`, `http`, `http2`, and `net`. Bun emits no `gc`, `dns`, or `resource` entries, and `performance.markResourceTiming()` has no effect.

`eventLoopUtilization()` always returns zeros and `performance.nodeTiming` holds placeholder values.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Process diagnostics and title
Version boundary: unversioned, documented as of 2026-12-20

`process.getActiveResourcesInfo()`, `_getActiveHandles()`, and `_getActiveRequests()` always return empty arrays. `process.report.writeReport()` writes nothing, `process.setSourceMapsEnabled()` has no effect, and assigning `process.title` has no effect on macOS and Linux.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TLS session resumption and socket methods
Version boundary: unversioned, documented as of 2026-12-20

`node:tls` lacks `pskCallback`, OCSP stapling through `requestOCSP`, and the server’s `'newSession'` and `'resumeSession'` events. Bun ignores `ticketKeys`, so resumption cannot span processes.

`tlsSocket.renegotiate()` always fails, while `getEphemeralKeyInfo()` and `getSharedSigalgs()` return no information.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Debug logging and transferable abort APIs
Version boundary: unversioned, documented as of 2026-12-20

`util.debuglog()` ignores its callback and returns a function without an `enabled` property. `node:util` lacks `diff`, `transferableAbortSignal`, and `transferableAbortController`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Serialization and profiling in node:v8
Version boundary: unversioned, documented as of 2026-12-20

`serialize()` and `deserialize()` use JavaScriptCore’s wire format, so those payloads are incompatible with V8’s format. `Serializer`, `Deserializer`, `queryObjects()`, `startCpuProfile()`, `startHeapProfile()`, `takeCoverage()`, `stopCoverage()`, and `promiseHooks` are unavailable, and `setFlagsFromString()` ignores its input.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### VM dynamic import and memory reporting
Version boundary: unversioned, documented as of 2026-12-20

The VM module classes are available without `--experimental-vm-modules`. If `importModuleDynamically` returns a promise for a `vm.Module`, `import()` resolves to the `vm.Module` object itself, and `vm.measureMemory()` reports whole-heap figures for every context.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### WASI command execution and exit behavior
Version boundary: unversioned, documented as of 2026-12-20

`bun ./program.wasm` runs a WASI command directly, or use `WASI.start()` with `wasiImport` when instantiating the module yourself. `getImportObject()`, `initialize()`, and `sock_accept` are unavailable, and Bun ignores `version`, `stdin`, `stdout`, `stderr`, and `returnOnExit`, so `proc_exit` exits the Bun process.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Worker options and MessagePort methods
Version boundary: unversioned, documented as of 2026-12-20

`Worker` ignores `trackUnmanagedFds`, and `execArgv` only sets `process.execArgv` inside the worker. `worker.performance.eventLoopUtilization()` is a stub, and `moveMessagePortToContext()` and `locks` are unavailable.

Loading `node:worker_threads` installs the EventEmitter-style `on()`, `once()`, and `off()` methods on `MessagePort`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Inspector session commands
Version boundary: unversioned, documented as of 2026-12-20

Inspector `Session` supports precise coverage in the `Profiler` domain, `Runtime.enable`, and `NodeTracing`. `Runtime.evaluate`, `HeapProfiler`, and `Network` are unavailable, and `inspector.open()` throws in workers.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### SQLite backups, paths, and builds
Version boundary: unversioned, documented as of 2026-12-20

`node:sqlite` `backup()` blocks the event loop until the copy completes, and database paths passed as a `Buffer` or `Uint8Array` must be valid UTF-8 to avoid `ERR_INVALID_ARG_VALUE`. `loadExtension()` requires a full SQLite build, as do `createSession()` and `applyChangeset()` on older macOS releases.

Select a full build with `require("bun:sqlite").Database.setCustomSQLite(path)` before opening a database.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Node test filtering and concurrency
Version boundary: unversioned, documented as of 2026-12-20

Run in-process `node:test` files with `bun test`. In `node:test`, `test.only()` and `{ only: true }` are accepted without filtering, `--test-only` and `t.runOnly()` are unavailable, and subtests run serially even when `concurrency` is set.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Programmatic Node test runner options
Version boundary: unversioned, documented as of 2026-12-20

`node:test` `run()` requires an explicit `files` list. Options such as `globPatterns`, `watch`, `coverage`, `shard`, `only`, and `testNamePatterns` throw `ERR_NOT_IMPLEMENTED`, and test-level `signal` aborts are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Blob construction and BYOB reads
Version boundary: unversioned, documented as of 2026-12-20

The `Blob` constructor ignores `endings`, and `blob.stream()` does not support BYOB readers.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Request options and response headers
Version boundary: unversioned, documented as of 2026-12-20

`fetch()` ignores `integrity`, and `Request` ignores `credentials`, `integrity`, `referrer`, and `referrerPolicy` and lacks `keepalive` and `duplex`. A string-backed `Response` omits the default `content-type` from its `headers`, although `Bun.serve()` still sends it.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Structured clone transfers and error causes
Version boundary: unversioned, documented as of 2026-12-20

`structuredClone()` can transfer only `ArrayBuffer` and `MessagePort`, and cloned `Error` objects lose their `cause`. `ReadableStream`, `WritableStream`, and `TransformStream` are also unavailable for transfer via `postMessage()`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Web Crypto algorithm support
Version boundary: unversioned, documented as of 2026-12-20

`SubtleCrypto` provides `supports()` and `getPublicKey()` and supports `ChaCha20-Poly1305`. It lacks Node’s experimental `Ed448`, `X448`, `AES-OCB`, `Argon2*`, `cSHAKE*`, `KMAC*`, `KT128`/`KT256`, `TurboSHAKE*`, and `ML-KEM-512` algorithms.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### WebAssembly memory64 opt-in
Version boundary: unversioned, documented as of 2026-12-20

WebAssembly memory64 is disabled by default. Set `BUN_JSC_useWasmMemory64=1` to enable it.

```sh
BUN_JSC_useWasmMemory64=1 bun app.js
```

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Node.js modules and VM

### createRequire from virtual paths
Version boundary: Changed in Bun 1.2.2

`createRequire()` now resolves modules from virtual paths even when the base path is absent on disk. This supports Nuxt in Vite 6.

```js
const { createRequire } = require("node:module")
const requireFromRenderer = createRequire("file:///app/@vue/server-renderer")
const vue = requireFromRenderer("vue")
```

Source: <https://bun.sh/blog/bun-v1.2.2#nuxt-vite-6>

### CommonJS child module tracking
Version boundary: Added in Bun 1.2.6

When a CommonJS module loads another module through `require()`, Bun tracks the loaded module in the parent's `module.children` array.

Source: <https://bun.sh/blog/bun-v1.2.6#support-for-module-children-in-node-module>

### Function compilation in `node:vm`
Version boundary: Added in Bun 1.2.6

Bun supports `compileFunction()` from `node:vm`. For example, `compileFunction("return value + 1", ["value"])(2)` returns `3`.

Source: <https://bun.sh/blog/bun-v1.2.6#implemented-vm-compilefunction-from-node-vm>

### Catch-all route callbacks
Version boundary: Changed in Bun 1.2.6

The global `"/*"` route in `Bun.serve()` accepts a callback, as in `Bun.serve({ routes: { "/*": () => new Response("Hello") } })`.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-global-catch-all-routes-with-callback-handlers-in-bun-serve>

### Explicit `undefined` options in `node:vm`
Version boundary: Changed in Bun 1.2.7

`vm.runInNewContext()` uses the defaults when `timeout`, `cachedData`, or `produceCachedData` is explicitly set to `undefined`.

Source: <https://bun.sh/blog/bun-v1.2.7>

### CommonJS extension handlers
Version boundary: Added in Bun 1.2.9

Register a handler in `require.extensions` to load a custom file extension through CommonJS. With a `file.custom` present, this handler supplies its exports.

```js
require.extensions[".custom"] = (module, filename) => {
  module._compile('module.exports = "hi!";', filename);
};
console.log(require("./file.custom"));
```

Source: <https://bun.sh/blog/bun-v1.2.9#support-for-require-extensions>

### Lookup paths for `require.resolve()`
Version boundary: Added in Bun 1.2.9

Pass `paths` to specify additional module lookup locations, as in `require.resolve("my-package", { paths: ["./lib", "./src"] })`.

Source: <https://bun.sh/blog/bun-v1.2.9#support-for-require-resolve-paths-option>

### Compiled code caching in `vm.Script`
Version boundary: Added in Bun 1.2.12

Bun supports the `produceCachedData` and `cachedData` options in `node:vm`'s `Script` constructor. Use `script.createCachedData()` to retrieve compiled data and pass it to another `Script` created from the same source.

```js
import { Script } from "node:vm";

const code = "40 + 2";
const script = new Script(code, { produceCachedData: true });
const cachedData = script.createCachedData();
const reusedScript = new Script(code, { cachedData });
console.log(reusedScript.runInThisContext()); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.12>

### ECMAScript modules in `node:vm`
Version boundary: Added in Bun 1.2.15

`vm.SourceTextModule` evaluates ECMAScript modules in a VM context. Return dependency modules from the linker using the same context, then evaluate the entry module and read its exports through `namespace`.

```js
import vm from "node:vm";

const context = vm.createContext({});
const entry = new vm.SourceTextModule(
  'import { n } from "./dep.js"; export const result = n + 1;',
  { context },
);
await entry.link(async () => new vm.SourceTextModule("export const n = 41;", { context }));
await entry.evaluate();
console.log(entry.namespace.result); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.15>

### Synthetic modules in `node:vm`
Version boundary: Added in Bun 1.2.16

Declare the export names in `vm.SyntheticModule` and assign their values with `this.setExport()` in the evaluation callback. Link and evaluate the module before reading its exports.

```js
import vm from "node:vm";

const module = new vm.SyntheticModule(["answer"], function () {
  this.setExport("answer", 42);
});
await module.link(() => {});
await module.evaluate();
console.log(module.namespace.answer); // 42
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### vm.constants.DONT_CONTEXTIFY
Version boundary: Added in Bun 1.2.19

Pass `vm.constants.DONT_CONTEXTIFY` in place of a context object to make the new context's `globalThis` behave more like a typical global object. With `vm.createContext()`, it is the same object returned to the caller.

```js
import vm from "node:vm";

const context = vm.createContext(vm.constants.DONT_CONTEXTIFY);
console.log(vm.runInContext("globalThis", context) === context); // true
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Source map inspection in node:module
Version boundary: Added in Bun 1.2.19

`node:module` exports `findSourceMap()` and `SourceMap`. Construct a `SourceMap` from a source map payload and use `.findEntry(line, column)` to look up the original location for a generated position.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Dynamic imports of unavailable Node.js modules from CommonJS
Version boundary: Changed in Bun 1.3.10

In CommonJS, a dynamic `import()` of an unknown `node:` module now rejects at runtime, so `try`/`catch` around an awaited import can handle the failure.

Source: <https://bun.sh/blog/bun-v1.3.10>

### `SourceTextModule` linking and VM microtasks
Version boundary: Added in Bun 1.4.0

`vm.SourceTextModule` supports `moduleRequests`, `linkRequests()`, `instantiate()`, and `hasTopLevelAwait()`, and evaluation can resume after top-level `await`. `vm.createContext()` supports `{ microtaskMode: "afterEvaluate" }`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-compatible compile cache
Version boundary: Added in Bun 1.4.0

Set `NODE_COMPILE_CACHE` or call `enableCompileCache()` from `node:module` to persist bytecode between runs.

```sh
NODE_COMPILE_CACHE=~/.cache/bun bun app.js
```

Source: <https://bun.sh/blog/bun-v1.4>

## Node-API and native addons

### Node-API classification of buffer views
Version boundary: Changed in Bun 1.2.3

`napi_is_buffer()` returns true for views such as `Uint8Array`, `BigUint64Array`, and `DataView`, and for an empty `Buffer`. `napi_is_typedarray()` recognizes `Uint8Array` and `BigUint64Array` as typed arrays.

Source: <https://bun.sh/blog/bun-v1.2.3#node-api-improvements-for-arraybuffer-handling>

### Per-addon Node-API environments
Version boundary: Changed in Bun 1.2.5

Each Node-API addon gets its own `napi_env`, so two addons can store data in their respective environments without sharing the same slot.

Source: <https://bun.sh/blog/bun-v1.2.5#much-better-node-api-compatibility>

### libuv functions for native addons
Version boundary: Added in Bun 1.2.9

Node-API addons can use `uv_mutex_init`, `uv_mutex_init_recursive`, `uv_mutex_lock`, `uv_mutex_trylock`, `uv_mutex_unlock`, `uv_mutex_destroy`, `uv_hrtime`, and `uv_once`.

Source: <https://bun.sh/blog/bun-v1.2.9#more-supported-libuv-symbols>

### Node-API async work callbacks and cancellation
Version boundary: Changed in Bun 1.2.9

`napi_create_async_work()` returns `napi_invalid_arg` for a `NULL` `execute` callback, and queued work still runs with a `NULL` `complete` callback. `napi_cancel_async_work()` can cancel queued work before it starts, and any supplied `complete` callback receives `napi_cancelled`.

Source: <https://bun.sh/blog/bun-v1.2.9#napi-async-work-creation-and-cancelation-fixes>

### String finalizers in older Node-API addons
Version boundary: Changed in Bun 1.2.10

Bun runs string finalizers for older Node-API addons outside ongoing JavaScript execution.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-string-finalizers-in-n-api-native-modules>

### Disabling native addons
Version boundary: Added in Bun 1.2.13

Bun recognizes the `"node-addons"` package export condition when native addons are enabled. Run `bun --no-addons app.js` to disable that condition and make calls to `process.dlopen()` throw `ERR_DLOPEN_DISABLED`.

Source: <https://bun.sh/blog/bun-v1.2.13>

### V8 C++ APIs for native addons
Version boundary: Added in Bun 1.2.19

Bun supports additional V8 C++ APIs used by native Node.js addons, including `v8::Array::New`, `v8::Object::Get`, `v8::Object::Set`, and `v8::Value::StrictEquals`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### V8 value predicates for native addons
Version boundary: Added in Bun 1.3.5

Native Node.js addons can use the V8 C++ methods `v8::Value::IsMap()`, `v8::Value::IsArray()`, `v8::Value::IsInt32()`, and `v8::Value::IsBigInt()` on Bun.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Node-API type checks for async-context callbacks
Version boundary: Changed in Bun 1.3.8

`napi_typeof` returns `napi_function` for callbacks wrapped in `AsyncContextFrame`. This fixes type checks in native addons used with `AsyncLocalStorage.run()`.

Source: <https://bun.sh/blog/bun-v1.3.8>

### Node-API finalizer order at exit
Version boundary: Changed in Bun 1.3.13

`napi_wrap` finalizers run in last-in, first-out order at process exit. A finalizer can call `napi_delete_reference()`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-API version 10
Version boundary: Changed in Bun 1.4.0

Bun reports Node-API version 10 and ships the Node 26 public headers and five new `NAPI_EXPERIMENTAL` `node_api_*` functions.

Source: <https://bun.sh/blog/bun-v1.4>

### Node-API cleanup on explicit exit
Version boundary: Changed in Bun 1.4.1

Calling `process.exit()` on the main thread now skips native addon finalizers and cleanup hooks, matching Node.js.

Source: <https://bun.com/blog/bun-v1.4.1#node-js-compatibility-improvements>

## TypeScript declarations

### TypeScript declarations alongside Node.js and DOM types
Version boundary: Changed in Bun 1.2.7

Bun revised its TypeScript declarations for compatibility with Node.js and DOM declarations. In setups where the `Buffer` argument previously failed the `Uint8Array` type check, `Buffer.from("foo").equals(Buffer.from("bar"))` now type-checks.

Source: <https://bun.sh/blog/bun-v1.2.7>

### Environment variable types in `process.env`
Version boundary: Changed in Bun 1.2.8

Types declared in `Bun.Env` now apply to `process.env` as well as `Bun.env`.

Source: <https://bun.sh/blog/bun-v1.2.8>

### Web API declarations without DOM types
Version boundary: Changed in Bun 1.2.8

Bun's TypeScript declarations support `AbortSignal.abort()`, `AbortSignal.timeout()`, `AbortSignal.any()`, and `BroadcastChannel` without DOM types. `URLSearchParams` declarations work with `@types/node` whether the DOM library is enabled or disabled.

Source: <https://bun.sh/blog/bun-v1.2.8>

### `Bun.$` as a TypeScript type
Version boundary: Added in Bun 1.2.11

Use `Bun.$` as the type of a shell instance, as in `const shell: Bun.$ = Bun.$.nothrow();`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### Node-compatible types for web globals without the DOM library
Version boundary: Changed in Bun 1.2.19

When the TypeScript DOM library is absent, `@types/bun` fills in globals such as `EventSource` and `Performance` using the corresponding Node-compatible types. When the library is present, the declarations merge with the DOM types.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Environment variable type declarations
Version boundary: Changed in Bun 1.2.19

Augmenting the type of `import.meta.env` no longer adds those fields to the type of `process.env`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Writable require.main type
Version boundary: Changed in Bun 1.2.20

Bun's TypeScript declarations permit assignment to `require.main`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### TypeScript 5.9 type compatibility
Version boundary: Changed in Bun 1.2.20

`@types/bun` supports TypeScript 5.9. The `ArrayBuffer` declaration conflict no longer requires `skipLibCheck: true`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### DOM type precedence
Version boundary: Changed in Bun 1.3

When the TypeScript DOM library is enabled, `@types/bun` always prefers the DOM types. Bun-specific options, such as the extra options accepted by its `WebSocket` constructor, can then produce type errors.

Source: <https://bun.sh/blog/bun-v1.3>

### Subprocess option types
Version boundary: Changed in Bun 1.3.2

Replace the deprecated `Bun.Spawn.OptionsObject` alias with `Bun.Spawn.BaseOptions` or the specific `spawn` or `spawnSync` options type. The subprocess declarations cover `detached`, `onDisconnect` for IPC channel closure, and `lazy` to defer stdout and stderr reads until accessed.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Loader type declarations
Version boundary: Changed in Bun 1.3.3

Bun's TypeScript `Loader` type now includes `"css"`, `"jsonc"`, `"yaml"`, and `"html"`.

Source: <https://bun.sh/blog/bun-v1.3.3>

### React types dependency
Version boundary: Removed in Bun 1.3.3

`@types/bun` drops its dependency on `@types/react`.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Server protocol type declaration
Version boundary: Changed in Bun 1.3.4

The TypeScript type for the server returned by `Bun.serve()` now includes its existing `protocol` property.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Compatibility with Node.js 25 types
Version boundary: Changed in Bun 1.3.5

`@types/bun` works with `@types/node@25`, including the changed `process.noDeprecation` type in `@types/node@25.0.2`.

Source: <https://bun.sh/blog/bun-v1.3.5>

### TypeScript types from import attributes
Version boundary: Added in Bun 1.4.1

With TypeScript 7.1 or later, `bun-types` uses the import's `with { type }` attribute for `text`, `file`, `md`, `markdown`, `toml`, `yaml`, `jsonc`, `json5`, `xml`, `sqlite`, and `html`. For example, `import html from "./index.html" with { type: "text" }` gives a `string`, while older TypeScript versions use the file extension.

Source: <https://bun.sh/blog/bun-v1.4.1#import-attributes-are-typed-on-typescript-7-1>

## Node.js and Web Crypto

### X25519 key generation
Version boundary: Added in Bun 1.2.1

Pass `"x25519"` to `generateKeyPair()` or `generateKeyPairSync()` from `node:crypto` to generate keys for Diffie-Hellman key exchange.

Source: <https://bun.sh/blog/bun-v1.2.1#x25519-support-in-crypto-generatekeypair>

### HKDF in `node:crypto`
Version boundary: Added in Bun 1.2.6

Bun supports both `hkdf()` and `hkdfSync()` from `node:crypto`. For example, `hkdfSync("sha256", inputKey, salt, "", 32)` derives 32 bytes with no context information.

Source: <https://bun.sh/blog/bun-v1.2.6#hkdf-support>

### Prime generation and checks in `node:crypto`
Version boundary: Added in Bun 1.2.6

Bun implements `generatePrime()`, `generatePrimeSync()`, `checkPrime()`, and `checkPrimeSync()` from `node:crypto`.

Source: <https://bun.sh/blog/bun-v1.2.6#prime-functions-support>

### Lowercase names from `node:crypto`
Version boundary: Changed in Bun 1.2.7

`crypto.getHashes()` and `crypto.getCiphers()` again return lowercase names, such as `sha256` in the hash list.

Source: <https://bun.sh/blog/bun-v1.2.7>

### Explicit `undefined` options in `cipher.setAAD()`
Version boundary: Changed in Bun 1.2.10

In `node:crypto`, `cipher.setAAD()` treats explicit `undefined` values for `options.encoding` and `options.plaintextLength` as omitted.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-node-crypto-setaad-undefined-checks>

### Structured cloning of crypto keys
Version boundary: Added in Bun 1.2.11

`structuredClone()` accepts both `CryptoKey` and `node:crypto` `KeyObject` instances. The `KeyObject` hierarchy includes `SecretKeyObject`, `PublicKeyObject`, and `PrivateKeyObject`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### ArrayBuffer results from prime generation
Version boundary: Changed in Bun 1.2.11

With default options, `node:crypto` provides the prime from `generatePrime()` or `generatePrimeSync()` as an `ArrayBuffer`. Previous Bun releases used a `Buffer`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### BigInt seeds for xxHash64
Version boundary: Changed in Bun 1.2.21

`Bun.hash.xxHash64` correctly handles `bigint` seeds larger than 32 bits.

Source: <https://bun.sh/blog/bun-v1.2.21>

### SHA-3 in Web Crypto and `node:crypto`
Version boundary: Added in Bun 1.3.13

SHA3-224, SHA3-256, SHA3-384, and SHA3-512 are available to `createHash()` and `createHmac()` and listed by `getHashes()` in `node:crypto`. Web Crypto supports them in `subtle.digest()` and for HMAC signing and verification.

```js
import { createHash } from "node:crypto";
console.log(createHash("sha3-256").update("hello").digest("hex"));
const digest = await crypto.subtle.digest("SHA3-256", new TextEncoder().encode("hello"));
```

Source: <https://bun.sh/blog/bun-v1.3.13>

### X25519 in `SubtleCrypto.deriveBits()`
Version boundary: Added in Bun 1.3.13

`crypto.subtle.deriveBits()` accepts X25519 keys and rejects small-order public keys. Passing `null` or `0` for the length returns the full 32-byte shared secret.

```js
const local = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const peer = await crypto.subtle.generateKey("X25519", false, ["deriveBits"]);
const algorithm = { name: "X25519", public: peer.publicKey };
const bits = await crypto.subtle.deriveBits(algorithm, local.privateKey, null);
```

Source: <https://bun.sh/blog/bun-v1.3.13>

### Post-quantum signatures and encapsulation in Web Crypto
Version boundary: Added in Bun 1.4.0

`crypto.subtle` supports `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` for signing and verification, and `ML-KEM-768` and `ML-KEM-1024` through `encapsulateBits()`, `encapsulateKey()`, `decapsulateBits()`, and `decapsulateKey()`. Keys support `spki`, `pkcs8`, `jwk`, `raw-public`, and `raw-seed` import and export formats.

```js
const { publicKey, privateKey } = await crypto.subtle.generateKey("ML-KEM-768", true, [
  "encapsulateBits", "decapsulateBits",
]);
const { ciphertext } = await crypto.subtle.encapsulateBits({ name: "ML-KEM-768" }, publicKey);
const secret = await crypto.subtle.decapsulateBits({ name: "ML-KEM-768" }, privateKey, ciphertext);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Post-quantum key support in `node:crypto`
Version boundary: Added in Bun 1.4.0

Generate key pairs with `ml-dsa-44`, `ml-dsa-65`, `ml-dsa-87`, `ml-kem-768`, or `ml-kem-1024`. `sign()` and `verify()` support ML-DSA keys, and `createPublicKey()` and `createPrivateKey()` can import PEM, DER, encrypted PKCS#8, and JWK with `kty: "AKP"`. The `node:crypto` `encapsulate()` and `decapsulate()` methods are slated for a later release.

```js
import { generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ml-dsa-65");
const data = Buffer.from("hello");
const signature = sign(undefined, data, privateKey);
console.log(verify(undefined, data, publicKey, signature));
```

Source: <https://bun.sh/blog/bun-v1.4>

### Argon2 memory cost validation
Version boundary: Changed in Bun 1.4.0

`Bun.password.hash()` requires a `memoryCost` of at least `8` for Argon2. Hashes produced by Bun 1.3 with a lower cost still verify.

Source: <https://bun.sh/blog/bun-v1.4>

### Argon2 in `node:crypto`
Version boundary: Added in Bun 1.4.1

`argon2()` and `argon2Sync()` now implement `argon2d`, `argon2i`, and `argon2id`. The async form runs on the thread pool and takes a callback.

```js
import { argon2Sync } from "node:crypto";

const tag = argon2Sync("argon2id", {
  message: "pw",
  nonce: "saltsalt",
  parallelism: 1,
  tagLength: 32,
  memory: 8,
  passes: 1,
});
```

Source: <https://bun.sh/blog/bun-v1.4.1#node-crypto-supports-crypto-argon2-and-crypto-argon2sync>

### Default digest for EC signatures
Version boundary: Changed in Bun 1.4.1

In `node:crypto`, `crypto.sign(null, data, ecKey)` now defaults to SHA-256 for an elliptic-curve key.

Source: <https://bun.com/blog/bun-v1.4.1#node-js-compatibility-improvements>

### RSA signature digests in `node:crypto`
Version boundary: Changed in Bun 1.4.5

RSA signatures using SHA-3, SHA-512/224, SHA-512/256, or RIPEMD-160 now work in `node:crypto`. These combinations previously threw `ERR_OSSL_RSA_UNKNOWN_ALGORITHM_TYPE`.

Source: <https://bun.sh/blog/bun-v1.4.5>

## Node.js runtime APIs

### Native error checks for Bun diagnostics
Version boundary: Changed in Bun 1.2.2

`util.types.isNativeError()` now returns `true` for Bun's `ResolveMessage` and `BuildMessage` errors. This lets pnpm run under Bun.

Source: <https://bun.sh/blog/bun-v1.2.2#pnpm-now-works-with-bun>

### Errors from unimplemented performance hooks
Version boundary: Changed in Bun 1.2.5

Calling `monitorEventLoopDelay()` or `createHistogram()` from `node:perf_hooks` now throws because both APIs are still unimplemented.

Source: <https://bun.sh/blog/bun-v1.2.5#fixed-behavior-in-node-perf-hooks>

### Negative boolean options and default arguments in `util.parseArgs()`
Version boundary: Added in Bun 1.2.11

Set `allowNegative: true` to make `--no-color` set the boolean option `color` to `false`. When `args` is omitted, `parseArgs()` reads the program arguments from `process.argv`.

```sh
bun -p 'require("node:util").parseArgs({ allowNegative: true, options: { color: { type: "boolean" } } }).values.color' -- --no-color
```

Source: <https://bun.sh/blog/bun-v1.2.11>

### Recording histograms with `node:perf_hooks`
Version boundary: Added in Bun 1.2.15

`createHistogram()` now records samples and reports statistics. Set the range and precision with `const histogram = createHistogram({ lowest: 1, highest: 1_000_000, figures: 3 })`, then call `histogram.record(100)` and read quantiles with `histogram.percentile(50)`.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Abort controllers as promise timer options
Version boundary: Changed in Bun 1.2.16

A timer from `node:timers/promises` can take an `AbortController` directly as its options argument. The timer uses the controller's `signal` and rejects with `AbortError` on cancellation.

```js
import { setTimeout } from "node:timers/promises";

const controller = new AbortController();
const timer = setTimeout(100, undefined, controller);
controller.abort();
await timer.catch((error) => console.log(error.name)); // AbortError
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### Reported Node.js version
Version boundary: Changed in Bun 1.2.18

Bun reports `"v24.3.0"` in `process.version` and `"24.3.0"` in `process.versions.node`. The update also changes the reported Node-API version, allowing many native addons built for Node.js 24 to run in Bun.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Disposable promise-based readline interfaces
Version boundary: Added in Bun 1.2.21

Interfaces created by `node:readline/promises` implement `Symbol.dispose`, so they can be declared with `using`.

```ts
import { createInterface } from "node:readline/promises";

using readline = createInterface({ input: process.stdin, output: process.stdout });
console.log(await readline.question("Name? "));
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Event loop delay histograms
Version boundary: Added in Bun 1.2.22

`monitorEventLoopDelay()` from `node:perf_hooks` returns an `IntervalHistogram`. Call `enable()` and `disable()` to start and stop sampling, and read values such as `histogram.percentile(99)` in nanoseconds.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Node-compatible workers, cluster, and WebSockets
Version boundary: Added in Bun 1.4

`node:worker_threads` supports `resourceLimits`, `stdout`, `stderr`, and `eval`, and `node:cluster` can share a listening socket across workers. The `ws` client emits `"upgrade"` and `"unexpected-response"`, and Bun implements `node:repl`, `node:trace_events`, and `node:domain`.

Source: <https://bun.sh/blog/bun-v1.4>

### Node.js 26 compatibility boundary
Version boundary: Changed in Bun 1.4.0

Bun reports Node.js 26 and `process.versions.modules` is `147`, so packages selecting prebuilt native addons by `NODE_MODULE_VERSION` need a build for `147`. Use `res.writeHead()` in place of the removed `res.writeHeader()`, and drain paused streams by calling size-less `read()` until it returns `null` because it now yields one buffered chunk at a time unless `setEncoding()` is in use.

Source: <https://bun.sh/blog/bun-v1.4>

### Exceptions from Node-style callbacks
Version boundary: Changed in Bun 1.4.0

Exceptions thrown in `node:fs`, `node:dns`, and `crypto.pbkdf2()` callbacks now reach `uncaughtException` in place of `unhandledRejection`. Exceptions in TLS `onread` callbacks and `secureConnection` listeners also become uncaught exceptions.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:cluster` scheduling and handle passing
Version boundary: Added in Bun 1.4.0

Bun supports round-robin scheduling, `cluster.SCHED_NONE` shared handles, UDP clustering, and passing a socket to a worker with `worker.send(message, socket)`.

Source: <https://bun.sh/blog/bun-v1.4>

### Scoped `AsyncLocalStorage` values
Version boundary: Added in Bun 1.4.0

`AsyncLocalStorage` accepts `name` and `defaultValue`. A `using` declaration with `withScope()` restores the previous store when the scope exits.

```js
import { AsyncLocalStorage } from "node:async_hooks";
const store = new AsyncLocalStorage({ name: "requestId", defaultValue: "-" });
{
  using scope = store.withScope("request-1");
  console.log(store.getStore()); // request-1
}
console.log(store.getStore()); // -
```

Source: <https://bun.sh/blog/bun-v1.4>
