# Node.js compatibility

- [Module loading and resolution](#module-loading-and-resolution)
- [Filesystem APIs](#filesystem-apis)
- [Workers and child processes](#workers-and-child-processes)
- [Virtual machines and V8](#virtual-machines-and-v8)
- [Native addons](#native-addons)
- [Cryptography APIs](#cryptography-apis)
- [Diagnostics and async context](#diagnostics-and-async-context)
- [Utilities and streams](#utilities-and-streams)

## Module loading and resolution

### CommonJS detection for ambiguous modules
Version boundary: Changed in Bun 1.2

Bun treats a top-level `"use strict"` directive as a CommonJS signal when the file extension, package type, and module syntax leave the format ambiguous.

Source: <https://bun.sh/blog/bun-v1.2#better-commonjs-detection>

### CommonJS entry-point checks with imports
Version boundary: Changed in Bun 1.2

Bun rewrites `require.main === module` to `import.meta.main`, so the check can appear alongside ESM imports.

Source: <https://bun.sh/blog/bun-v1.2#other-changes>

### Module resolution through NODE_PATH
Version boundary: Added in Bun 1.2.2

Set `NODE_PATH` to let Bun resolve packages outside the parent `node_modules` directories.

```sh
NODE_PATH=/path/to/global/modules bun run my-script.js
```

Source: <https://bun.sh/blog/bun-v1.2.2#node-path-support>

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

### Built-in module resolution with `node:`
Version boundary: Changed in Bun 1.2.6

Bun preserves the `node:` prefix when resolving modules. Importing an unknown built-in such as `node:nonexistent` throws `ERR_UNKNOWN_BUILTIN_MODULE` and includes the prefixed name in the message.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-node-prefix-consistency>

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

### Preserve symlinks during module resolution
Version boundary: Added in Bun 1.2.9

Run `bun --preserve-symlinks app/index.js` or set `NODE_PRESERVE_SYMLINKS=1`. A package symlinked into the application's `node_modules` can then resolve dependencies installed alongside the symlink.

Source: <https://bun.sh/blog/bun-v1.2.9#added-support-for-preserving-symlinks-during-module-resolution>

### Source map inspection in node:module
Version boundary: Added in Bun 1.2.19

`node:module` exports `findSourceMap()` and `SourceMap`. Construct a `SourceMap` from a source map payload and use `.findEntry(line, column)` to look up the original location for a generated position.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Errors from Bun module resolution
Version boundary: Changed in Bun 1.2.20

Failures from `Bun.resolve()` and `Bun.resolveSync()` consistently throw `Error` objects.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Writable require.main type
Version boundary: Changed in Bun 1.2.20

Bun's TypeScript declarations permit assignment to `require.main`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Dynamic imports after a failed require
Version boundary: Changed in Bun 1.3.2

If `require()` or `import.meta.require` fails because an ES module uses top-level `await`, Bun evicts the failed load from the cache so a later dynamic `import()` can load and evaluate the module.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Barrel import configuration
Version boundary: Added in Bun 1.3.10

Bun can defer loading unused named re-exports from pure barrel files when their package declares `"sideEffects": false` in `package.json` or is listed in `optimizeImports`. A local export or namespace import causes all submodules to load as usual, and `export *` re-exports always load.

```js
await Bun.build({ entrypoints: ["./app.ts"], optimizeImports: ["antd"] });
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Dynamic imports of unavailable Node.js modules from CommonJS
Version boundary: Changed in Bun 1.3.10

In CommonJS, a dynamic `import()` of an unknown `node:` module now rejects at runtime, so `try`/`catch` around an awaited import can handle the failure.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Node-compatible compile cache
Version boundary: Added in Bun 1.4.0

Set `NODE_COMPILE_CACHE` or call `enableCompileCache()` from `node:module` to persist bytecode between runs.

```sh
NODE_COMPILE_CACHE=~/.cache/bun bun app.js
```

Source: <https://bun.sh/blog/bun-v1.4>

### Extension fallback for wildcard package targets
Version boundary: Changed in Bun 1.4.0

When a wildcard target in `package.json` `exports` or `imports` points to a missing file, Bun retries with known extensions or substitutes `.ts` for `.js`.

Source: <https://bun.sh/blog/bun-v1.4>

### Experimental module graphs
Version boundary: Added in Bun 1.4.3

Experimental `Bun.ModuleGraph` runs app instances in one process with separate module state, `require.cache`, timers, and I/O, without a security sandbox. Use `graph.run(fn, ...args)` to run a function in the graph's context, exposed as `Bun.ModuleGraph.current`, and `graph.dispose()` or `using` to tear it down like `worker.terminate()`.

Source: <https://bun.com/blog/bun-v1.4.3>

### Module hooks and source map lookup
Version boundary: unversioned, documented as of 2026-12-20

Bun supports overriding `require.cache` and `module._resolveFilename`, but `module.register()` and `syncBuiltinESMExports()` have no effect, and `registerHooks()` is unavailable. `findSourceMap()` always returns `undefined`, and Bun lacks `getSourceMapsSupport()`, `setSourceMapsSupport()`, `Module#load()`, `findPackageJSON()`, `stripTypeScriptTypes()`, and `module.isPreloading`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Filesystem APIs

### Default values in the fs.Stats constructor
Version boundary: Changed in Bun 1.2.1

Calling `new fs.Stats()` without arguments now yields `undefined` for numeric fields and invalid `Date` objects for timestamps, matching Node.js.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-stats>

### Bigint results from fs.fstatSync()
Version boundary: Changed in Bun 1.2.1

`fs.fstatSync(fd, { bigint: true })` now honors the option and returns `BigIntStats` with bigint numeric fields, including nanosecond timestamps.

Source: <https://bun.sh/blog/bun-v1.2.1#fs-fstatsync-bigint-support>

### Node filesystem glob APIs
Version boundary: Added in Bun 1.2.2

Bun implements `fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` with single-pattern support only. Array patterns and `withFileTypes` are reserved for later versions.

```js
import { glob } from "node:fs/promises"

for await (const file of glob("**/*.js", {
  cwd: "./src",
  exclude: (path) => path.includes("node_modules"),
})) {
  console.log(file)
}
```

Source: <https://bun.sh/blog/bun-v1.2.2#fs-glob-fs-globsync-and-fs-promises-glob>

### Node filesystem APIs for embedded files
Version boundary: Added in Bun 1.2.3

In a compiled single-file executable, a path imported with `with { type: "file" }` now works with `fs.promises.readFile()`, `fs.promises.stat()`, `fs.statSync()`, and `fs.existsSync()`.

```ts
import { readFile } from "node:fs/promises"
import asset from "./asset.txt" with { type: "file" }

console.log(await readFile(asset, "utf8"))
```

Source: <https://bun.sh/blog/bun-v1.2.3#node-fs-support-for-embedded-files-in-single-file-executables>

### Recursive `mkdirSync()` return paths on Windows
Version boundary: Changed in Bun 1.2.13

When `fs.mkdirSync()` recursively creates an absolute Windows path, the returned path of the first directory created includes the `\\?\` prefix. For example, `mkdirSync("C:\\path\\to\\directory", { recursive: true })` returns `\\?\C:\path` if `C:\path` was the first directory created.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Optional filesystem glob options
Version boundary: Changed in Bun 1.2.17

`fs.glob()`, `fs.promises.glob()`, and `fs.globSync()` accept calls without an options argument, such as `globSync("*.js")` from `node:fs`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Directories in filesystem glob results
Version boundary: Changed in Bun 1.2.18

The `node:fs` APIs `fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` match both directories and files by default.

Source: <https://bun.sh/blog/bun-v1.2.18>

### StatWatcher stop event
Version boundary: Changed in Bun 1.2.18

Calling `.stop()` on the `StatWatcher` returned by `fs.watchFile()` emits its `stop` event asynchronously on the next tick.

Source: <https://bun.sh/blog/bun-v1.2.18>

### File watching ignores access-time changes
Version boundary: Changed in Bun 1.2.18

A change to access time (`atime`) alone does not trigger a `change` event from `fs.watchFile()`.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Pattern arrays in Node filesystem globs
Version boundary: Added in Bun 1.2.19

`fs.glob()`, `fs.globSync()`, and `fs.promises.glob()` accept an array of input patterns. Their `exclude` option also accepts an array of glob patterns as an alternative to a callback.

```js
import { globSync } from "node:fs";

const files = globSync(["**/*.js", "**/*.ts"], { exclude: ["b/**"] });
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### FileHandle.readLines()
Version boundary: Added in Bun 1.3.1

On a file handle from `node:fs/promises`, iterate `file.readLines({ encoding: "utf8" })` with `for await...of`. It handles empty lines and CRLF and accepts the same options as `createReadStream()`.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Windows named-pipe access checks
Version boundary: Changed in Bun 1.3.4

On Windows, `fs.access()` and `fs.accessSync()` can check named-pipe paths such as `\\.\pipe\my-pipe`.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Recursive and recreated-file watches on Linux
Version boundary: Changed in Bun 1.3.14

On Linux, `fs.watch(dir, { recursive: true })` reports changes inside subdirectories created after the watch starts. A watch on a file also resumes emitting `change` events when the file is deleted, recreated, and then modified.

Source: <https://bun.sh/blog/bun-v1.3.14>

### File watcher filtering and cancellation
Version boundary: Added in Bun 1.4.0

File watchers accept an `ignore` predicate. `fs.promises.watch()` also accepts an abort signal.

```js
import { watch } from "node:fs/promises";
const controller = new AbortController();
const watcher = watch(".", {
  recursive: true,
  ignore: (path) => path.includes("node_modules"),
  signal: controller.signal,
});
for await (const event of watcher) console.log(event);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Disposable temporary directories and file-handle I/O
Version boundary: Added in Bun 1.4.0

Bun implements `mkdtempDisposable()` and the `FileHandle` methods `pull()` and `writer()` in its Node filesystem APIs.

Source: <https://bun.sh/blog/bun-v1.4>

### File watcher overflow notification
Version boundary: Changed in Bun 1.4

On Linux and Windows, when the kernel's event queue overflows, `fs.watch()` emits a `change` event with a `null` filename to every live watcher.

Source: <https://bun.sh/blog/bun-v1.4>

### Temporal filesystem timestamps
Version boundary: unversioned, documented as of 2026-12-20

`fs.Stats` lacks the `Temporal.Instant` timestamp getters, such as `atimeInstant`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Glob matching in node:path
Version boundary: unversioned, documented as of 2026-12-20

`path.matchesGlob()` allows `*` to match dotfiles and lacks extglob support.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Workers and child processes

### Preload scripts in workers
Version boundary: Added in Bun 1.1.35

Set `preload` in the `Worker` constructor options to load scripts before the worker entrypoint runs.

```js
new Worker("./worker.js", { preload: ["./preload.js"] });
```

Source: <https://bun.sh/blog>

### Worker environment data
Version boundary: Added in Bun 1.2.13

Call `setEnvironmentData()` in the parent before creating a worker, then read the value with `getEnvironmentData()` inside the worker. Both functions come from `node:worker_threads`.

```js
// main.js
import { Worker, setEnvironmentData } from "node:worker_threads";
setEnvironmentData("timeout", 1000);
new Worker("./worker.js");

// worker.js
import { getEnvironmentData } from "node:worker_threads";
console.log(getEnvironmentData("timeout")); // 1000
```

Source: <https://bun.sh/blog/bun-v1.2.13>

### Worker creation events
Version boundary: Added in Bun 1.2.13

Creating a `node:worker_threads` worker emits a `"worker"` event on `process`. Register `process.on("worker", (worker) => console.log(worker.threadId))` to observe new workers and their thread IDs.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Unhandled exceptions in Node.js workers
Version boundary: Changed in Bun 1.2.14

When a `node:worker_threads` worker has an unhandled exception, its `"error"` listener receives an `Error` object. The message is available as `error.message`.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Worker heap snapshots
Version boundary: Added in Bun 1.2.15

Call `await worker.getHeapSnapshot()` on a `node:worker_threads` worker to capture its heap in V8 heap snapshot format.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Runtime flags for `child_process.fork()`
Version boundary: Added in Bun 1.2.17

Pass runtime flags using `fork("./child.js", { execArgv: ["--smol"] })`. The forked Bun process receives them in `process.execArgv`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Node-compatible workers, cluster, and WebSockets
Version boundary: Added in Bun 1.4

`node:worker_threads` supports `resourceLimits`, `stdout`, `stderr`, and `eval`, and `node:cluster` can share a listening socket across workers. The `ws` client emits `"upgrade"` and `"unexpected-response"`, and Bun implements `node:repl`, `node:trace_events`, and `node:domain`.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker messaging, shared environment, and introspection
Version boundary: Added in Bun 1.4.0

`node:worker_threads` supports `postMessageToThread()`, the `workerMessage` event, `markAsUntransferable()`, `markAsUncloneable()`, and the worker methods `getHeapStatistics()`, `cpuUsage()`, and `startCpuProfile()`. Pass `{ env: SHARE_ENV }` with `SHARE_ENV` imported from `node:worker_threads` to share a live, writable `process.env` with the worker.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker exit behavior
Version boundary: Changed in Bun 1.4.0

`await worker.terminate()` resolves with the exit code after the worker and any workers it started have stopped, and messages it already posted arrive before `exit`. A worker that reaches an unsettled top-level `await` with no work left exits with code 13, and `process.abort()` in a worker ends only that worker.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:cluster` scheduling and handle passing
Version boundary: Added in Bun 1.4.0

Bun supports round-robin scheduling, `cluster.SCHED_NONE` shared handles, UDP clustering, and passing a socket to a worker with `worker.send(message, socket)`.

Source: <https://bun.sh/blog/bun-v1.4>

### Worker messages arrive after `online`
Version boundary: Changed in Bun 1.4.2

A `node:worker_threads` worker now emits `online` before delivering its first message, matching Node.js. A listener registered immediately after awaiting `online` can receive that message.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Child process IPC and stdio
Version boundary: unversioned, documented as of 2026-12-20

Use JSON serialization for IPC between Bun and Node.js since `serialization: "advanced"` only works between Bun processes. `net.Socket`, `net.Server`, and `dgram.Socket` handles can cross that boundary, while HTTP server sockets cannot.

`subprocess.channel` lacks `ref()` and `unref()`, child `stdout` or `stderr` cannot be passed as another child’s `stdio`, and `spawnSync()` omits extra `stdio` pipes from its `output`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Cluster load balancing for HTTP
Version boundary: unversioned, documented as of 2026-12-20

Each cluster worker’s HTTP or HTTPS server binds its own socket. HTTP request load balancing across workers is supported only on Linux via `SO_REUSEPORT`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Worker options and MessagePort methods
Version boundary: unversioned, documented as of 2026-12-20

`Worker` ignores `trackUnmanagedFds`, and `execArgv` only sets `process.execArgv` inside the worker. `worker.performance.eventLoopUtilization()` is a stub, and `moveMessagePortToContext()` and `locks` are unavailable.

Loading `node:worker_threads` installs the EventEmitter-style `on()`, `once()`, and `off()` methods on `MessagePort`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Virtual machines and V8

### Function compilation in `node:vm`
Version boundary: Added in Bun 1.2.6

Bun supports `compileFunction()` from `node:vm`. For example, `compileFunction("return value + 1", ["value"])(2)` returns `3`.

Source: <https://bun.sh/blog/bun-v1.2.6#implemented-vm-compilefunction-from-node-vm>

### Explicit `undefined` options in `node:vm`
Version boundary: Changed in Bun 1.2.7

`vm.runInNewContext()` uses the defaults when `timeout`, `cachedData`, or `produceCachedData` is explicitly set to `undefined`.

Source: <https://bun.sh/blog/bun-v1.2.7>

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

### V8 heap snapshots as bytes
Version boundary: Added in Bun 1.3.10

Pass `"arraybuffer"` as the second argument to `Bun.generateHeapSnapshot("v8")` to get an `ArrayBuffer` of UTF-8 JSON that can be written directly to disk.

```js
await Bun.write("heap.heapsnapshot", Bun.generateHeapSnapshot("v8", "arraybuffer"));
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### `SourceTextModule` linking and VM microtasks
Version boundary: Added in Bun 1.4.0

`vm.SourceTextModule` supports `moduleRequests`, `linkRequests()`, `instantiate()`, and `hasTopLevelAwait()`, and evaluation can resume after top-level `await`. `vm.createContext()` supports `{ microtaskMode: "afterEvaluate" }`.

Source: <https://bun.sh/blog/bun-v1.4>

### Serialization and profiling in node:v8
Version boundary: unversioned, documented as of 2026-12-20

`serialize()` and `deserialize()` use JavaScriptCore’s wire format, so those payloads are incompatible with V8’s format. `Serializer`, `Deserializer`, `queryObjects()`, `startCpuProfile()`, `startHeapProfile()`, `takeCoverage()`, `stopCoverage()`, and `promiseHooks` are unavailable, and `setFlagsFromString()` ignores its input.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### VM dynamic import and memory reporting
Version boundary: unversioned, documented as of 2026-12-20

The VM module classes are available without `--experimental-vm-modules`. If `importModuleDynamically` returns a promise for a `vm.Module`, `import()` resolves to the `vm.Module` object itself, and `vm.measureMemory()` reports whole-heap figures for every context.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Native addons

### Node-API from Bun's C compiler
Version boundary: Added in Bun 1.2

The experimental `cc()` API from `bun:ffi` can compile C at runtime and call functions that use Node-API. Include `<node/node_api.h>` in the C source and declare the function's signature in `cc({ source, symbols: { hello_napi: { args: ["napi_env"], returns: "napi_value" } } })`. Bun supplies the environment when JavaScript calls the symbol.

Source: <https://bun.sh/blog/bun-v1.2#how-does-it-work>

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

## Cryptography APIs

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

### Key types, ciphers, and engines in node:crypto
Version boundary: unversioned, documented as of 2026-12-20

`node:crypto` lacks the `ed448`, `x448`, `rsa-pss`, `dsa`, and `dh` key types and the CCM, OCB, XTS, and `chacha20-poly1305` ciphers. Its EC curves are limited to P-224, P-256, P-384, and P-521.

`setEngine()` throws, `setFips()` has no effect, and `secureHeapUsed()` returns `undefined`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Web Crypto algorithm support
Version boundary: unversioned, documented as of 2026-12-20

`SubtleCrypto` provides `supports()` and `getPublicKey()` and supports `ChaCha20-Poly1305`. It lacks Node’s experimental `Ed448`, `X448`, `AES-OCB`, `Argon2*`, `cSHAKE*`, `KMAC*`, `KT128`/`KT256`, `TurboSHAKE*`, and `ML-KEM-512` algorithms.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Diagnostics and async context

### Errors from unimplemented performance hooks
Version boundary: Changed in Bun 1.2.5

Calling `monitorEventLoopDelay()` or `createHistogram()` from `node:perf_hooks` now throws because both APIs are still unimplemented.

Source: <https://bun.sh/blog/bun-v1.2.5#fixed-behavior-in-node-perf-hooks>

### Recording histograms with `node:perf_hooks`
Version boundary: Added in Bun 1.2.15

`createHistogram()` now records samples and reports statistics. Set the range and precision with `const histogram = createHistogram({ lowest: 1, highest: 1_000_000, figures: 3 })`, then call `histogram.record(100)` and read quantiles with `histogram.percentile(50)`.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Warning suppression through NODE_NO_WARNINGS
Version boundary: Changed in Bun 1.2.19

Bun honors the `NODE_NO_WARNINGS` environment variable to suppress warnings.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Event loop delay histograms
Version boundary: Added in Bun 1.2.22

`monitorEventLoopDelay()` from `node:perf_hooks` returns an `IntervalHistogram`. Call `enable()` and `disable()` to start and stop sampling, and read values such as `histogram.percentile(99)` in nanoseconds.

Source: <https://bun.sh/blog/bun-v1.2.22>

### CPU profiling with `node:inspector`
Version boundary: Added in Bun 1.3.7

Bun supports `Profiler.enable`, `Profiler.disable`, `Profiler.start`, `Profiler.stop`, and `Profiler.setSamplingInterval` on inspector sessions. Both `node:inspector` and `node:inspector/promises` work, and `Profiler.stop` returns the profile in Chrome DevTools Protocol format.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Exceptions from Node-style callbacks
Version boundary: Changed in Bun 1.4.0

Exceptions thrown in `node:fs`, `node:dns`, and `crypto.pbkdf2()` callbacks now reach `uncaughtException` in place of `unhandledRejection`. Exceptions in TLS `onread` callbacks and `secureConnection` listeners also become uncaught exceptions.

Source: <https://bun.sh/blog/bun-v1.4>

### Process warning flags
Version boundary: Added in Bun 1.4.0

Bun honors `--no-warnings`, `--trace-warnings`, `--trace-deprecation`, `--redirect-warnings`, and `--disable-warning`. The default warning printer is registered as a `warning` listener, so `process.removeAllListeners("warning")` removes it.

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

### Trace event files
Version boundary: Added in Bun 1.4.0

Enable Chrome trace-format output with `--trace-events-enabled` and select timer, filesystem, or HTTP events with `--trace-event-categories`. Files default to `node_trace.${rotation}.log`, and `--trace-event-file-pattern` sets a custom pattern.

```sh
bun --trace-events-enabled --trace-event-categories=node.fs.async,node.http app.js
```

Source: <https://bun.sh/blog/bun-v1.4>

### Diagnostic channels and subscription lifetime
Version boundary: unversioned, documented as of 2026-12-20

Keep a reference to a `Channel` because its subscribers do not keep it alive. Bun provides built-in HTTP client and UDP channels, but lacks `boundedChannel()` and built-in channels for `http.server.*`, `net`, `module`, `console`, `child_process`, and `worker_threads`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Async hooks and context across messaging events
Version boundary: unversioned, documented as of 2026-12-20

`createHook()`, `executionAsyncId()`, `triggerAsyncId()`, and `executionAsyncResource()` are stubs except for the `init` hook for `process.nextTick`, and async IDs, including `EventEmitterAsyncResource.asyncId`, are always `0`. `AsyncLocalStorage` context does not propagate into `MessagePort`, `BroadcastChannel`, or `Worker` events.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Error handling in node:domain
Version boundary: unversioned, documented as of 2026-12-20

A domain catches only synchronous errors thrown inside `run()` or `bind()` and errors emitted by emitters registered through `add()`. Timer, `process.nextTick`, promise, and other async callback errors bypass the domain, and `Domain.members` is unavailable.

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

### Debug logging and transferable abort APIs
Version boundary: unversioned, documented as of 2026-12-20

`util.debuglog()` ignores its callback and returns a function without an `enabled` property. `node:util` lacks `diff`, `transferableAbortSignal`, and `transferableAbortController`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Inspector session commands
Version boundary: unversioned, documented as of 2026-12-20

Inspector `Session` supports precise coverage in the `Profiler` domain, `Runtime.enable`, and `NodeTracing`. `Runtime.evaluate`, `HeapProfiler`, and `Network` are unavailable, and `inspector.open()` throws in workers.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Utilities and streams

### Zero-filled buffer allocation
Version boundary: Added in Bun 1.2.1

Run `bun --zero-fill-buffers script.js` to zero-fill all newly allocated buffers, including those from `Buffer.allocUnsafe()`.

Source: <https://bun.sh/blog/bun-v1.2.1#zero-filled-buffers-with-zero-fill-buffers-flag>

### Negative boolean options and default arguments in `util.parseArgs()`
Version boundary: Added in Bun 1.2.11

Set `allowNegative: true` to make `--no-color` set the boolean option `color` to `false`. When `args` is omitted, `parseArgs()` reads the program arguments from `process.argv`.

```sh
bun -p 'require("node:util").parseArgs({ allowNegative: true, options: { color: { type: "boolean" } } }).values.color' -- --no-color
```

Source: <https://bun.sh/blog/bun-v1.2.11>

### `TextDecoder` encoding labels
Version boundary: Changed in Bun 1.2.12

Invalid labels containing a NUL byte, such as `"utf-8\0"`, now throw a `RangeError`. The `encoding` property returns the normalized name for every supported encoding, including `"utf-16be"`.

Source: <https://bun.sh/blog/bun-v1.2.12>

### Boolean coercion for `TextDecoder`'s `fatal` option
Version boundary: Changed in Bun 1.2.12

`TextDecoder` now coerces `fatal` to a boolean. For example, `new TextDecoder("utf-8", { fatal: 1 }).fatal` returns `true`, while `0` and `null` coerce to `false`.

Source: <https://bun.sh/blog/bun-v1.2.12>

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

### Zstandard in `node:zlib`
Version boundary: Added in Bun 1.2.17

`node:zlib` supports Zstandard compression and decompression through its synchronous, asynchronous, and streaming APIs.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Disposable promise-based readline interfaces
Version boundary: Added in Bun 1.2.21

Interfaces created by `node:readline/promises` implement `Symbol.dispose`, so they can be declared with `using`.

```ts
import { createInterface } from "node:readline/promises";

using readline = createInterface({ input: process.stdin, output: process.stdout });
console.log(await readline.question("Name? "));
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Streaming compression and decompression
Version boundary: Added in Bun 1.3.3

`CompressionStream` and `DecompressionStream` accept `"brotli"` and `"zstd"` alongside `"gzip"`, `"deflate"`, and `"deflate-raw"`. Pass either stream to `pipeThrough()` to process data without buffering the whole payload.

```js
const restored = new Blob(["hello"]).stream()
  .pipeThrough(new CompressionStream("zstd"))
  .pipeThrough(new DecompressionStream("zstd"));
```

Source: <https://bun.sh/blog/bun-v1.3.3>

### Experimental iterator-based streams
Version boundary: Added in Bun 1.4.0

Run `bun --experimental-stream-iter app.js` to enable the experimental `node:stream/iter` and `node:zlib/iter` APIs.

Source: <https://bun.sh/blog/bun-v1.4>

### Bounded Buffer searches
Version boundary: Added in Bun 1.4.0

`Buffer#indexOf()`, `lastIndexOf()`, and `includes()` accept an `end` parameter to limit the search.

Source: <https://bun.sh/blog/bun-v1.4>

### WHATWG encodings in `TextDecoder`
Version boundary: Added in Bun 1.4.0

`TextDecoder` recognizes all Encoding Standard labels, including `iso-8859-5` and its alias `csisolatin5`. Streaming decoding handles multibyte boundaries and BOMs according to the standard.

Source: <https://bun.sh/blog/bun-v1.4>

### Compression dictionaries in `node:zlib`
Version boundary: Added in Bun 1.4.0

`node:zlib` supports Brotli and Zstandard dictionaries. `zstdCompress()` also accepts explicit `undefined` or `null` options.

Source: <https://bun.sh/blog/bun-v1.4>

### Legacy assertion comparisons and messages
Version boundary: unversioned, documented as of 2026-12-20

`assert.deepEqual()` in legacy mode uses `Bun.deepEquals()` semantics even for comparisons that use loose `==` equality in Node.js. Function-valued and printf-style assertion messages receive no special formatting.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Console output capture
Version boundary: unversioned, documented as of 2026-12-20

Console output goes directly to the stdout and stderr file descriptors, so replacing `process.stdout.write` cannot capture it. Object formatting uses Bun’s inspector, `console.trace()` writes to stdout, and `console.time*()` writes to stderr.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Stream state checks
Version boundary: unversioned, documented as of 2026-12-20

`stream.isReadable()`, `isWritable()`, `isErrored()`, and `Readable.isDisturbed()` only understand Node.js streams.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TTY streams on redirected descriptors
Version boundary: unversioned, documented as of 2026-12-20

`tty.ReadStream` and `tty.WriteStream` extend the filesystem stream classes. Constructing either with a valid non-TTY file descriptor returns a stream with `isTTY` set to `false`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>
