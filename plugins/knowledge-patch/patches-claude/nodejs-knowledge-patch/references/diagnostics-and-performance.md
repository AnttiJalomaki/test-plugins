# Diagnostics and Performance

## Profiling, heap snapshots, and performance

### Heap profiling through `NODE_OPTIONS`
Version boundary: Changed in 23.1.0

Node.js now accepts `--heap-prof` in `NODE_OPTIONS`.

```sh
NODE_OPTIONS=--heap-prof node app.js
```

Source: nodejs-23.1.0-changelog-v23.md

### CPU usage for the current thread
Version boundary: Added in 23.9.0

Call `process.threadCpuUsage()` to measure CPU time used by the calling thread.

Source: <https://nodejs.org/en/blog/release/v23.9.0#notable-changes>

### CPU profiling through `NODE_OPTIONS`
Version boundary: Changed in 23.9.0

Node.js accepts the `--cpu-prof` family of flags in `NODE_OPTIONS`.

```sh
NODE_OPTIONS=--cpu-prof node app.js
```

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### V8 C++ heap statistics
Version boundary: Added in 23.10.0

Call `getCppHeapStatistics()` from `node:v8` to inspect V8's C++ heap from JavaScript.

Source: <https://nodejs.org/en/blog/release/v23.10.0#other-notable-changes>

### Disposable event loop delay histograms
Version boundary: Added in 24.2.0

The histogram returned by `monitorEventLoopDelay()` supports synchronous disposal at scope exit, as in `using histogram = monitorEventLoopDelay()`.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Process IDs in CPU profile filenames
Version boundary: Added in 24.5.0

`--cpu-prof-name` substitutes the Node.js process ID for a literal `${pid}`. In a POSIX shell, run `node --cpu-prof --cpu-prof-name='cpu-${pid}.cpuprofile' app.js` to pass the placeholder through to Node.js.

Source: <https://nodejs.org/en/blog/release/v24.5.0#other-notable-changes>

### Percentage-based V8 old-space limits
Version boundary: Added in 24.6.0

Node.js can now set the V8 old-space size limit as a percentage.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Per-worker CPU usage
Version boundary: Added in 24.6.0

Call `worker.cpuUsage()` to measure CPU usage for that worker.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Worker CPU profiling
Version boundary: Added in 24.8.0

The worker API can capture a CPU profile for an individual worker thread.

Source: <https://nodejs.org/en/blog/release/v24.8.0#other-notable-changes>

### Worker heap profiling
Version boundary: Added in 24.9.0

`node:worker_threads` supports capturing a heap profile for an individual worker.

Source: <https://nodejs.org/en/blog/release/v24.9.0#notable-changes>

### Heap snapshots on out-of-memory failures
Version boundary: Changed in 24.11.1

The documentation now lists the V8 flag `--heap-snapshot-on-oom` for taking a heap snapshot on an out-of-memory failure.

```sh
node --heap-snapshot-on-oom app.js
```

Source: <https://nodejs.org/en/blog/release/v24.11.1#commits>

### Programmatic V8 CPU profiling
Version boundary: Added in 24.12.0

The `node:v8` module now supports capturing a CPU profile from JavaScript.

Source: <https://nodejs.org/en/blog/release/v24.12.0#notable-changes>

### Starting precise coverage from JavaScript
Version boundary: Added in 24.18.0

The inspector exposes precise code coverage startup to the JavaScript runtime.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Minor mark-sweep GC events
Version boundary: Added in 24.19.0

Use `constants.NODE_PERFORMANCE_GC_MINOR_MARK_SWEEP` from `node:perf_hooks` to identify minor mark-sweep GC events.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Total allocated bytes in V8 heap statistics
Version boundary: Added in 25.2.0

`v8.getHeapStatistics()` now returns `total_allocated_bytes`.

Source: <https://nodejs.org/en/blog/release/v25.2.0#notable-changes>

### Node-specific performance properties
Version boundary: Changed in 25.2.0

Non-standard `performance` properties moved to `node:perf_hooks`.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### Stable `v8.queryObjects()`
Version boundary: Changed in 25.4.0

The `node:v8` API for querying heap objects by constructor is now stable.

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Explicit resource management for `GCProfiler`
Version boundary: Added in 25.5.0

A `GCProfiler` from `node:v8` can be scoped with a `using` declaration.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### Event loop delay sampling
Version boundary: Added in 26.5.0

`node:perf_hooks` supports sampling event loop delay on each iteration of the event loop.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Minor mark-sweep events in GCProfiler
Version boundary: Changed in 26.7.0

`GCProfiler` from `node:v8` now includes minor mark-sweep collections in its report.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Statistical tests on histograms
Version boundary: Added in 26.8.0

Histograms in `node:perf_hooks` support statistical hypothesis testing.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

## Diagnostic reports, call sites, and stack traces

### Diagnostic report output permissions
Version boundary: Changed in 22.23.2

With the Permission Model enabled, Node.js now checks filesystem write permission against the final diagnostic report output path.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### Environment variables in diagnostic reports
Version boundary: Added in 23.3.0

A new command-line option controls whether diagnostic reports include environment variables.

Source: <https://nodejs.org/en/blog/release/v23.3.0#notable-changes>

### Plural call-site API and source maps
Version boundary: Changed in 23.3.0

The call-site API is now spelled `util.getCallSites()` and supports resolving locations through source maps.

```js
import { getCallSites } from 'node:util';

const callSites = getCallSites();
```

Source: <https://nodejs.org/en/blog/release/v23.3.0#notable-changes>

### Diagnostic report format
Version boundary: Changed in 23.5.0

Node.js corrects misspelled diagnostic report keys and increments the report format version.

Source: nodejs-23.5.0-changelog-v23.md

### Call site column and script ID
Version boundary: Changed in 23.7.0

In the objects returned by `util.getCallSites()`, the column property is now named `columnNumber`. Each call site also exposes `scriptId`.

Source: <https://nodejs.org/en/blog/release/v23.7.0#commits>

### Omitting the call-site source map option
Version boundary: Changed in 23.11.0

`util.getCallSites()` accepts an options object with `sourceMap` omitted, as in `getCallSites(5, {})`.

Source: <https://nodejs.org/en/blog/release/v23.11.0#commits>

### Type names in source-mapped stack traces
Version boundary: Changed in 24.6.0

Source-mapped stack traces now include type names.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Worker names in diagnostic reports
Version boundary: Added in 24.7.0

Diagnostic reports include worker thread names, so named workers can be identified in the report.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Singular call-site API
Version boundary: Removed in 24.10.0

Node.js removed the `util.getCallSite()` export.

Source: <https://nodejs.org/en/blog/release/v24.10.0#notable-changes>

### Diagnostic report permissions after changing directories
Version boundary: Changed in 24.17.0

With the Permission Model enabled, `process.report.writeReport()` now accounts for changes made by `process.chdir()` when checking write access.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

## Inspector and debugger

### Disable inspector activation through SIGUSR1
Version boundary: Added in 23.7.0

Start the process with `node --disable-sigusr1 app.js` to prevent `SIGUSR1` from activating the inspector.

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Thread names in debuggers
Version boundary: Changed in 23.8.0

Threads created by Node.js now have names for debugging. Pass a `name` option, as in `new Worker('./worker.js', { name: 'jobs' })`, to name a worker thread.

Source: <https://nodejs.org/en/blog/release/v23.8.0#nodejs-thread-names>

### Inspector warning for public IP addresses
Version boundary: Added in 23.11.0

Node.js now warns when the inspector binds to a public IP address.

Source: <https://nodejs.org/en/blog/release/v23.11.0#commits>

### Worker inspection in Chrome DevTools
Version boundary: Added in 24.1.0

The Node.js inspector now supports inspecting worker threads in Chrome DevTools.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### Undici traffic in the inspector
Version boundary: Added in 24.4.0

The inspector's experimental network inspection can now inspect Undici traffic data, including traffic from built-in `fetch()`.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### Inspector resource loading
Version boundary: Added in 24.5.0

The inspector has initial support for the `Network.loadNetworkResource` protocol command.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### WebSocket inspection
Version boundary: Added in 24.7.0

The Node.js inspector has initial support for inspecting WebSocket traffic.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### HTTP/2 network inspection
Version boundary: Added in 24.8.0

To inspect an app's HTTP/2 requests, start it with these flags, then open `about:inspect` in Chrome, open the dedicated DevTools for Node, and select the Network tab.

```sh
node --inspect-wait --experimental-network-inspection app.js
```

Source: <https://nodejs.org/en/blog/release/v24.8.0#http2-network-inspection-support-in-nodejs>

### Stable inspector signal opt-out
Version boundary: Changed in 24.8.0

The `--disable-sigusr1` flag is now stable.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### WebSocket handshake responses in the inspector
Version boundary: Added in 24.11.1

The inspector can now show the handshake response when inspecting WebSocket traffic.

Source: <https://nodejs.org/en/blog/release/v24.11.1#commits>

### Runtime expression probes in the debugger
Version boundary: Added in 24.16.0

`node inspect` can probe runtime expressions without editing the program's source.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Inspector network payload buffer limits
Version boundary: Changed in 25.1.0

The inspector now limits the size of its network payload buffers, bounding how much payload data it retains during network inspection.

Source: <https://nodejs.org/en/blog/release/v25.1.0#commits>

### HTTP bodies in the inspector
Version boundary: Added in 25.2.0

The inspector can now show HTTP response bodies and both request and response bodies for HTTP/2.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### Node.js thread name prefix
Version boundary: Changed in 25.5.0

Node.js uses the `node-` prefix for its thread names, which affects the names shown by debugging tools.

Source: <https://nodejs.org/en/blog/release/v25.5.0#other-notable-changes>

### Inspector target discovery
Version boundary: Added in 25.9.0

Inspector clients can call `Target.getTargets` to list debugging targets.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Debugger probe hit limit
Version boundary: Added in 26.4.0

Use `--max-hit` in debugger probe mode to limit the number of hits.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Conditional debugger probes
Version boundary: Added in 26.6.0

Use `--cond` in `node inspect` probe mode to make a probe conditional.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

## Diagnostics channels and tracing

### Trace event file permissions
Version boundary: Changed in 22.23.2

With the Permission Model enabled, writing trace events to a file now requires filesystem write permission for that file.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### HTTP creation diagnostics
Version boundary: Added in 23.2.0

Subscribe through `node:diagnostics_channel` to `http.client.request.created` for client request creation and `http.server.response.created` for server response creation.

Source: nodejs-23.2.0-changelog-v23.md

### Environment variable access tracing
Version boundary: Added in 23.4.0

Use `--trace-env` to trace environment variable access. `--trace-env-js-stack` and `--trace-env-native-stack` include JavaScript and native stack traces, respectively.

```sh
node --trace-env -e 'void process.env.EXAMPLE'
```

Source: nodejs-23.4.0-changelog-v23.md

### HTTP/2 client stream diagnostics
Version boundary: Added in 24.1.0

Subscribe through `node:diagnostics_channel` to `http2.client.stream.created` and `http2.client.stream.start` to observe HTTP/2 client streams being created and started.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### HTTP/2 stream diagnostics
Version boundary: Added in 24.2.0

Subscribe through `node:diagnostics_channel` to `http2.server.stream.created`, `http2.server.stream.start`, `http2.server.stream.finish`, or `http2.server.stream.error` for server streams. Client streams gained `http2.client.stream.finish`, `http2.client.stream.error`, and `http2.client.stream.close`.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### HTTP/2 server stream close diagnostics
Version boundary: Added in 24.3.0

Subscribe to `http2.server.stream.close` through `node:diagnostics_channel` to observe HTTP/2 server streams closing.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### Programmatic SIGINT tracing
Version boundary: Added in 24.6.0

Node.js exposes APIs for controlling `SIGINT` tracing from code.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Diagnostics channel deprecation revoked
Version boundary: Changed in 24.8.0

Node.js revoked the `diagnostics_channel` deprecation `DEP0163`.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Debug logger status in initialization callbacks
Version boundary: Changed in 24.9.0

The logger that `util.debuglog()` passes to its initialization callback now exposes `.enabled`.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### HTTP/2 client request body diagnostics
Version boundary: Added in 25.2.0

HTTP/2 client streams now expose diagnostics channels for request bodies.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### Web Locks diagnostics
Version boundary: Added in 25.9.0

`node:diagnostics_channel` provides channels for observing Web Locks activity.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Thenable identity in diagnostics channels
Version boundary: Changed in 26.5.0

Promise tracing in `node:diagnostics_channel` returns the original thenable, preserving its object identity.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Perfetto tracing
Version boundary: Added in 26.7.0

Node.js can be built with Perfetto as a tracing backend.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Stable diagnostics tracing channels
Version boundary: Changed in 26.8.0

`TracingChannel` in `node:diagnostics_channel` is stable.

Source: <https://nodejs.org/en/blog/release/v26.8.0>
