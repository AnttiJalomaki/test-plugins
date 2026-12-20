# Diagnostics and Performance

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Diagnostic channels and tracing](#diagnostic-channels-and-tracing)
- [Inspector access, protocol, and runtime probes](#inspector-access-protocol-and-runtime-probes)
- [CPU, heap, and garbage collection profiles](#cpu-heap-and-garbage-collection-profiles)
- [Memory limits and statistics](#memory-limits-and-statistics)
- [Event loop and performance measurements](#event-loop-and-performance-measurements)
- [Reports, call sites, environment tracing, and log inspection](#reports-call-sites-environment-tracing-and-log-inspection)

## Diagnostic channels and tracing

### Diagnostics channel subscription deprecation revoked

**Source batch: 24.8.0.**

`DEP0163` is revoked. `Channel#subscribe()` and `Channel#unsubscribe()` are supported methods on a `node:diagnostics_channel` channel instance.

### Diagnostics tracing lifecycle and stability

**Source batch: 26.8.0.** Stable diagnostics tracing.

`TracingChannel` in `node:diagnostics_channel` is now stable. [Tracing stability](https://github.com/nodejs/node/pull/64525)

**Source batch: 26.0.0.** Tracing callbacks that return plain values.

`TracingChannel.tracePromise()` applies its promise tracing lifecycle when the callback returns a non-Promise value. [Tracing change](https://github.com/nodejs/node/pull/61766)

**Source batch: 26.5.0.** Promise identity in diagnostics tracing.

`TracingChannel.tracePromise()` now returns the original thenable from the traced callback, preserving its identity for the caller. [Thenable return value](https://github.com/nodejs/node/pull/62407)

### Bounded diagnostics channels

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, `node:diagnostics_channel` adds `BoundedChannel` and scopes for scoped diagnostic instrumentation. [Diagnostics channels and scopes](https://github.com/nodejs/node/pull/61680)

### HTTP object-creation diagnostics

**Source batch: 23.2.0.**

Subscribe to `http.client.request.created` and `http.server.response.created` through `node:diagnostics_channel` to observe client requests and server responses as the objects are created.

```js
import { subscribe } from 'node:diagnostics_channel';

const createdAt = new WeakMap();
subscribe('http.client.request.created', ({ request }) => {
  createdAt.set(request, performance.now());
});
subscribe('http.server.response.created', ({ response }) => {
  createdAt.set(response, performance.now());
});
```

### HTTP/2 diagnostic channels

**Source batch: 24.1.0.** HTTP/2 client stream diagnostics.

Subscribe to `http2.client.stream.created` to observe client stream creation and `http2.client.stream.start` to observe request start.

```js
import { subscribe } from 'node:diagnostics_channel';

subscribe('http2.client.stream.created', () => console.count('Streams created'));
subscribe('http2.client.stream.start', () => console.count('Requests started'));
```

**Source batch: 24.2.0.** HTTP/2 stream lifecycle diagnostics.

Subscribe through `node:diagnostics_channel` to `http2.server.stream.created`, `http2.server.stream.start`, `http2.server.stream.finish`, and `http2.server.stream.error` on the server. On the client, the new channels are `http2.client.stream.finish`, `http2.client.stream.error`, and `http2.client.stream.close`.

**Source batch: 24.3.0.** HTTP/2 server stream close diagnostics.

Subscribe to `http2.server.stream.close` through `node:diagnostics_channel` to observe when an HTTP/2 server stream closes.

**Source batch: 25.2.0.** HTTP/2 client request-body diagnostics.

`node:http2` exposes diagnostics channels for client-stream request bodies through `node:diagnostics_channel`. [Request-body channels](https://github.com/nodejs/node/pull/60480)

### Client socket diagnostics in 24.2.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

The `net.client.socket` diagnostics channel now publishes for every client socket creation. Subscribers should account for events from cases that previously went unreported. [Client socket publication](https://github.com/nodejs/node/pull/58349)

### Web Locks diagnostics

**Source batch: 25.9.0.**

Web Locks activity is now available through `node:diagnostics_channel` subscriptions. [Web Locks channels](https://github.com/nodejs/node/pull/62123)

### Console diagnostics

**Source batch: 23.7.0.**

The `console.log`, `console.info`, `console.debug`, `console.warn`, and `console.error` diagnostics channels let subscribers observe console calls and their arguments.

### Perfetto tracing

**Source batch: 26.7.0.**

Node.js source builds can enable Perfetto as a trace events backend. Use a build with Perfetto enabled when collecting traces for a Perfetto workflow. [Perfetto backend](https://github.com/nodejs/node/pull/64565)

## Inspector access, protocol, and runtime probes

### SIGUSR1 inspector activation

**Source batch: 23.7.0.**

Run `node --disable-sigusr1 app.js` to prevent `SIGUSR1` from starting the inspector on Unix.

**Source batch: 24.8.0.** Stable `--disable-sigusr1`.

The `--disable-sigusr1` startup flag is now stable.

### Inspector bindings on public addresses

**Source batch: 23.11.0.**

Node.js now emits a warning when the inspector binds to a public IP address. For local debugging, use a loopback binding such as `node --inspect=127.0.0.1:9229 app.js`.

### Worker inspection in Chrome DevTools

**Source batch: 24.1.0.**

Start the application with `node --inspect app.js` and attach Chrome DevTools to the process. You can select a worker thread in the debugger and set breakpoints in its code.

### Inspector network traffic and payloads

**Source batch: 23.7.0.** Undici network inspection.

Run `node --inspect --experimental-network-inspection app.js` to inspect Undici HTTP traffic, including built-in `fetch()` requests, in the inspector's Network panel.

**Source batch: 24.7.0.** WebSocket inspection.

With experimental network inspection enabled, the inspector's Network panel can show WebSocket activity.

**Source batch: 24.11.0.** WebSocket handshake inspection.

24.11.1 lets the inspector report WebSocket handshake responses. [Handshake inspection](https://github.com/nodejs/node/pull/60225)

**Source batch: 24.8.0.** HTTP/2 network inspection.

Run an application that makes `node:http2` requests with `node --inspect-wait --experimental-network-inspection app.js`. In `about:inspect`, open the dedicated DevTools for Node and use the Network tab to track the requests.

**Source batch: nodejs-24.20.0-changelog-part-004.** Inspector network data in 24.2.0.

The inspector protocol supports `Network.dataReceived` notifications, and `Network.Response` can include `mimeType` and `charset`. [Data notifications](https://github.com/nodejs/node/pull/58001) · [Response metadata](https://github.com/nodejs/node/pull/58192)

**Source batch: 24.3.0.** Inspector network payloads.

The inspector network protocol supports retrieving sent and received payloads for captured requests.

**Source batch: 24.11.0.** Inspector network payload limits.

24.11.1 adds size limits to the inspector's buffer for captured network payloads. [Payload buffer limits](https://github.com/nodejs/node/pull/60236)

**Source batch: 25.2.0.** HTTP bodies in the inspector.

The inspector can show HTTP response bodies and both request and response bodies for HTTP/2 traffic. [HTTP response bodies](https://github.com/nodejs/node/pull/60572) · [HTTP/2 bodies](https://github.com/nodejs/node/pull/60483)

### Loading resources through the inspector

**Source batch: 24.5.0.**

Inspector clients have initial support for `Network.loadNetworkResource` to request resources by URL.

### Inspector storage inspection

**Source batch: 25.5.0.**

The inspector now has initial support for inspecting storage. [Storage inspection](https://github.com/nodejs/node/pull/61139)

### Inspector target discovery

**Source batch: 25.9.0.**

Inspector clients can use the Chrome DevTools Protocol command `Target.getTargets` to list available debug targets. [Inspector command](https://github.com/nodejs/node/pull/62487)

### Precise coverage startup

**Source batch: 24.18.0.**

The inspector now exposes its precise coverage start operation to the JavaScript runtime. [Precise coverage](https://github.com/nodejs/node/pull/63079)

### Command-line debugger and expression probes

**Source batch: 24.18.0.** Command-line debugger help.

Run `node inspect --help` to see help for the command-line debugger. [Debugger help](https://github.com/nodejs/node/pull/63201)

**Source batch: nodejs-24.20.0-changelog-part-002.** Runtime expression probes in 24.16.0.

Use `node inspect` probes to evaluate expressions at selected points during execution without editing the application. [Expression probes](https://github.com/nodejs/node/pull/62713)

**Source batch: 26.4.0.** Debugger probe hit limit.

The command-line debugger's probe mode accepts `--max-hit` to cap probe hits. [Probe hit limit](https://github.com/nodejs/node/pull/63704)

**Source batch: 26.6.0.** Conditional debugger probes.

Use `--cond` in `node inspect` probe mode to limit probe hits to those that satisfy a condition. [Probe conditions](https://github.com/nodejs/node/pull/64328)

### Programmatic SIGINT stack traces

**Source batch: 24.6.0.**

Call `util.setTraceSigInt(true)` to enable stack traces on `SIGINT` at runtime, or pass `false` to disable them.

## CPU, heap, and garbage collection profiles

### Heap profiling through NODE_OPTIONS

**Source batch: 23.1.0.**

`NODE_OPTIONS` now accepts `--heap-prof`, so you can enable a heap profile when a launcher controls the Node.js command line.

```sh
NODE_OPTIONS=--heap-prof node app.js
```

### CPU profiling through NODE_OPTIONS

**Source batch: 23.9.0.**

`NODE_OPTIONS` now accepts `--cpu-prof`, `--cpu-prof-dir`, `--cpu-prof-interval`, and `--cpu-prof-name`. Use it to profile a process when its launcher controls the command line.

```sh
NODE_OPTIONS='--cpu-prof --cpu-prof-name=app.cpuprofile' node app.js
```

### Process IDs in CPU profile filenames

**Source batch: 24.5.0.**

Node.js expands `${pid}` in `--cpu-prof-name` to the process ID. Quote the filename in the shell so the placeholder reaches Node.js.

```sh
node --cpu-prof --cpu-prof-name='cpu-${pid}.cpuprofile' app.js
```

### Programmatic CPU profiling in `node:v8`

**Source batch: 25.0.0.**

The `node:v8` module can now profile the current thread from JavaScript, so code can profile a selected interval of execution. [CPU profiling API](https://github.com/nodejs/node/pull/59807)

### Programmatic V8 heap profiles

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, `node:v8` adds a heap-profiling API for collecting allocation profiles from JavaScript. [Heap profiling API](https://github.com/nodejs/node/pull/62273)

### Per-worker CPU profiles

**Source batch: 24.8.0.**

Call `await worker.startCpuProfile()` from the parent thread while the worker is running. Call `await handle.stop()` on the returned handle to collect that worker's CPU profile.

### Per-worker heap profiles

**Source batch: 24.9.0.**

From the parent thread, call `const handle = await worker.startHeapProfile()` on a running worker. Call `const profile = await handle.stop()` to collect the worker's allocation profile.

### Heap snapshots on V8 out-of-memory failures

**Source batch: 24.11.0.**

The 24.11.1 CLI docs list `--heap-snapshot-on-oom` as a V8 flag for capturing a heap snapshot when V8 runs out of memory. [CLI documentation change](https://github.com/nodejs/node/pull/60260)

```sh
node --heap-snapshot-on-oom app.js
```

### Stable heap-limit snapshots in 24.13.1

**Source batch: 24.13.0.**

The `--heapsnapshot-near-heap-limit` flag for capturing snapshots as the V8 heap approaches its limit is now stable. [Heap snapshot flag](https://github.com/nodejs/node/pull/60956)

### V8 GC profiling

**Source batch: 24.13.0.** Explicit resource management for GC profiles in 24.13.1.

`v8.GCProfiler` supports `using`, which stops the profiler on scope exit. Call `stop()` explicitly to retrieve the profile. [GCProfiler disposal](https://github.com/nodejs/node/pull/61191)

**Source batch: 26.7.0.** Minor mark-sweep in V8 GC profiles.

Reports from `v8.GCProfiler` now include minor mark-sweep collections. [GC profile events](https://github.com/nodejs/node/pull/64688)

## Memory limits and statistics

### V8 heap limits

**Source batch: 24.6.0.** Percentage-based V8 old-space limit.

Use `node --max-old-space-size-percentage=50 app.js` to limit V8's old space to half the available system memory. The percentage flag takes precedence over `--max-old-space-size`.

**Source batch: nodejs-24.20.0-changelog-part-003.** 32-bit V8 heap limits in 24.11.1.

Use a fixed limit such as `--max-old-space-size=512` on 32-bit platforms. The percentage-based `--max-old-space-size-percentage` option is limited to 64-bit platforms. [Platform support](https://github.com/nodejs/node/pull/60144)

**Source batch: 25.9.0.** Total V8 heap limit.

Use `node --max-heap-size=1024 app.js` to set a limit for the entire V8 heap. [Heap size flag](https://github.com/nodejs/node/pull/58708)

### C++ heap statistics

**Source batch: 23.10.0.**

Use `getCppHeapStatistics()` from `node:v8` to inspect memory usage in V8's C++ heap.

### Cumulative V8 heap allocations

**Source batch: 25.2.0.**

`v8.getHeapStatistics().total_allocated_bytes` reports cumulative bytes allocated by the current isolate, including memory that has since been collected. [Heap statistic](https://github.com/nodejs/node/pull/60573)

### Stable V8 object queries in 24.13.1

**Source batch: 24.13.0.**

`v8.queryObjects()` is now stable. Use it to count live objects matching a constructor when investigating retained objects. [Object query stability](https://github.com/nodejs/node/pull/60957)

### Worker heap statistics in 24.0.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

From the parent thread, use `await worker.getHeapStatistics()` to get V8 heap statistics for a running `Worker`. [Worker heap statistics API](https://github.com/nodejs/node/pull/57888)

### Stable startup snapshots in 24.13.1

**Source batch: 24.13.0.**

The `--build-snapshot` and `--build-snapshot-config` flags for generating V8 startup snapshots are now stable. [Startup snapshot flags](https://github.com/nodejs/node/pull/60954)

## Event loop and performance measurements

### Per-thread CPU usage

**Source batch: 23.9.0.**

`process.threadCpuUsage()` returns the calling thread's user and system CPU time in microseconds. Pass a previous reading to get the CPU time used since that reading.

```js
const start = process.threadCpuUsage();
const payload = JSON.stringify(Array.from({ length: 10_000 }, (_, i) => i));
console.log(process.threadCpuUsage(start));
```

### Node-specific performance properties

**Source batch: 25.2.0.**

Use `node:perf_hooks` for Node-specific performance properties such as event-loop utilization. [Performance properties](https://github.com/nodejs/node/pull/60370)

### Per-iteration event loop delay sampling

**Source batch: 26.5.0.**

`node:perf_hooks` supports sampling event loop delay on each loop iteration, so a delay histogram can capture individual iterations. [Event loop delay sampling](https://github.com/nodejs/node/pull/62935)

### Minor mark-sweep GC entries

**Source batch: 26.5.0.**

Use `constants.NODE_PERFORMANCE_GC_MINOR_MARK_SWEEP` from `node:perf_hooks` to identify minor mark-sweep collections in GC performance entries. [GC kind constant](https://github.com/nodejs/node/pull/63877)

### Histogram hypothesis testing

**Source batch: 26.8.0.**

Histograms in `node:perf_hooks` now support statistical hypothesis testing for comparing recorded measurements. [Histogram hypothesis testing](https://github.com/nodejs/node/pull/65416)

### URLs in HTTP performance entries in 26.6.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

HTTP performance entries now report the port and proxied request path correctly in `entry.detail.req.url`. Check metrics labels or assertions that use this field. [HTTP performance entry fix](https://github.com/nodejs/node/pull/64311)

## Reports, call sites, environment tracing, and log inspection

### Diagnostic report schema version

**Source batch: 23.5.0.**

Diagnostic reports now have corrected field names and a new schema version. Use `header.reportVersion` when selecting a version-specific parser.

### Worker names in diagnostic reports

**Source batch: 24.7.0.**

Diagnostic reports now include worker names, which lets you identify named workers in a report.

### Call-site capture

**Source batch: 23.3.0.** Call-site capture and source maps.

Use the plural `getCallSites()` export from `node:util`. It now supports source maps to map call-site locations back to the original source.

**Source batch: 23.7.0.** Call-site records.

Use `columnNumber` for the column on records returned by `util.getCallSites()`. The records also expose `scriptId`.

**Source batch: 23.11.0.** Optional source-map setting for call sites.

`util.getCallSites(5, {})` now accepts an options object with no `sourceMap` field.

**Source batch: 24.10.0.** Removed `util.getCallSite()` alias.

The singular `util.getCallSite()` alias has been removed. Migrate remaining imports or calls to `getCallSites()`.

### Environment variable access tracing

**Source batch: 23.4.0.**

Use `--trace-env` to log environment variable accesses to stderr. Use `--trace-env-js-stack` or `--trace-env-native-stack` to include JavaScript or native stacks, respectively.

```sh
node --trace-env-js-stack app.js
```

### Per-stream console inspection options

**Source batch: 24.10.0.**

A `Console` can now use different `inspectOptions` for `stdout` and `stderr`, such as a deeper object view for error logs. [Console change](https://github.com/nodejs/node/pull/60082)

### Proxy inspection output

**Source batch: 26.0.0.**

`util.inspect()` now marks proxied objects as proxies in its output. [Proxy inspection](https://github.com/nodejs/node/pull/61029)

### Debug logger status with initialization callbacks in 24.9.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

The optimized logger passed to the callback of `util.debuglog(section, callback)` now exposes `.enabled`. Code that switches to that logger can use the property to guard expensive log arguments. [Debug logger fix](https://github.com/nodejs/node/pull/59858)
