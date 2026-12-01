# Processes, Workers, Async Context, and Permissions

## Permission Model

### Checking native addon permission

*Source batch: `24.4.0`.*

With the Permission Model enabled, use `process.permission.has('addon')` to check whether native addon loading is allowed by `--allow-addons`.

### Diagnostic report output path

*Source batch: `22.23.2`.*

With `--permission` enabled, diagnostic report writes check filesystem write access against the final output path, including the filename. [Report path check](https://github.com/nodejs/node/commit/ed18b9cc07)

### Diagnostic report permissions after changing directories

*Source batch: `24.17.0`.*

With `--permission` enabled, `process.report.writeReport()` accounts for a prior `process.chdir()` when checking write access to the report destination. [Report permissions](https://github.com/nodejs/node/commit/a1bbc24f96)

### Dropping permissions at runtime

*Source batch: `24.20.0`.*

With the Permission Model enabled, use `process.permission.drop()` to revoke a grant once the application has finished the work that needed it. [Permission revocation](https://github.com/nodejs/node/pull/62672)

```js
// After completing initialization that writes files:
process.permission.drop('fs.write');
```

### File handle timestamps under the Permission Model

*Source batch: `24.17.0`.*

`FileHandle.utimes()` is now disabled when Node.js runs with `--permission`. [File handle restriction](https://github.com/nodejs/node/commit/cf85d54839)

### File timestamps under the Permission Model

*Source batch: `24.13.0`.*

With `--permission` enabled, `fs.futimes()` and `fs.futimesSync()` are disabled. Use `fs.utimes()` on an allowed path when the timestamp update can be path-based. [Permission change](https://github.com/nodejs/node/commit/89adaa21fd)

### Heap-limit snapshots under the Permission Model

*Source batch: `26.7.0`.*

The Permission Model now supports `v8.setHeapSnapshotNearHeapLimit()` for configuring automatic heap snapshots. [Heap snapshot permissions](https://github.com/nodejs/node/pull/64808)

### Internal workers under the Permission Model in 23.6.1

*Source batch: `23.6.0`.*

With the Permission Model enabled, 23.6.1 rejects use of internal workers, including the worker used by asynchronous module customization hooks registered through `module.register()`.

### Native realpath permissions in 24.14.1

*Source batch: `24.14.0`.*

In 24.14.1, `fs.realpath.native()` checks filesystem read permissions when the Permission Model is enabled. Calls on paths outside the read allowlist can fail with `ERR_ACCESS_DENIED`. [Permission check](https://github.com/nodejs/node/commit/bfdecef9da)

### Network and inspector permissions

*Source batch: `25.0.0`.*

With `--permission`, grant network access with `--allow-net` and inspector access with `--allow-inspector`. [Network permission](https://github.com/nodejs/node/pull/58517) · [Inspector permission](https://github.com/nodejs/node/pull/59711)

```sh
node --permission --allow-net app.js
node --permission --allow-inspector --inspect app.js
```

### Network permission for local IPC connections

*Source batch: `25.3.0`.*

With `--permission` enabled, outgoing `node:net` connections to Unix domain sockets and Windows named pipes now require `--allow-net`. [IPC permission change](https://github.com/nodejs/node/commit/bdf5873d44)

### Network permission for pipe operations

*Source batch: `26.3.1`.*

With `--permission` enabled, opening a pipe or changing its mode now requires `--allow-net`. [Pipe permission checks](https://github.com/nodejs/node/commit/a67dd46891)

### Permission audit mode

**Permission Model audit mode — `26.6.0`.**

In audit mode, an operation can continue when a Permission Model check denies access. [Audit mode behavior](https://github.com/nodejs/node/pull/64426)

**Permission audit CLI flag — `24.20.0`.**

Run an application with `--permission-audit` to identify which Permission Model grants its workload requires before enforcing a policy. [Audit flag](https://github.com/nodejs/node/pull/61869) · [Audit mode documentation](https://github.com/nodejs/node/pull/64791)

```sh
node --permission-audit app.js
```

### Permission flag removal

*Source batch: `24.0.0`.*

Replace `--experimental-permission` with `--permission` in startup commands and `NODE_OPTIONS`. The old alias was removed.

### Permission flags in spawned Node.js processes

*Source batch: `24.4.0`.*

With `--permission` and `--allow-child-process`, a Node.js child started with `spawn(process.execPath, …)` inherits the parent's Permission Model flags. The child runs with the inherited access restrictions.

### Permission Model entry-point reads

*Source batch: `24.2.0`.*

With `node --permission ./app.mjs`, the Permission Model implicitly grants read access to `app.mjs`. Add `--allow-fs-read` grants for other paths the application needs to read.

### Permission Model flags from `NODE_OPTIONS`

*Source batch: `26.5.0`.*

Permission Model settings now propagate to child Node.js processes when the parent enables the model through `NODE_OPTIONS`. [Permission propagation](https://github.com/nodejs/node/pull/63972)

### Permission Model warning codes

*Source batch: `26.7.0-update-2`.*

Permission Model warnings now have distinct codes. A `process.on('warning', handler)` handler can distinguish them by `warning.code`. [Permission warning codes](https://github.com/nodejs/node/pull/64414)

### Promise-based filesystem permission checks

*Source batch: `25.8.2`.*

With `--permission` enabled, `node:fs/promises` performs an additional permission check. Handle permission-denied promise rejections when running filesystem operations with restricted access. [Permission check](https://github.com/nodejs/node/commit/04a886c735)

### QUIC under the Permission Model

*Source batch: `nodejs-26.6.0-changelog-part-002`.*

In 26.2.0, QUIC supports the Permission Model's `--allow-net` grant. Include that flag when running a QUIC application with `--permission`. [QUIC network permission](https://github.com/nodejs/node/pull/63184)

### Recursive filesystem watches under the Permission Model

*Source batch: `2026-11-node.js-release-notes`.*

With `--permission` enabled, `fs.watch(path, { recursive: true })` excludes descendants for which the process lacks filesystem read permission.

### Revoking native addon loading

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

Use `process.permission.drop('addon')` to revoke native addon loading after initialization has loaded the addons it needs. [Addon permission revocation](https://github.com/nodejs/node/pull/64007)

### Shared prefixes in filesystem grants

*Source batch: `22.23.2`.*

A path that is a common prefix of multiple filesystem grants now requires a grant that covers the path itself. [Filesystem grant matching](https://github.com/nodejs/node/commit/440329f624)

### Stable Permission Model

*Source batch: `23.5.0`.*

Enable the stable Permission Model with `--permission`, as in `node --permission --allow-fs-read=. app.js`.

### Symbolic links under the Permission Model

*Source batch: `24.13.0`.*

Creating symbolic links under `--permission` now requires unrestricted filesystem read and write grants. A grant scoped to the target or link path is insufficient. [Symlink permissions](https://github.com/nodejs/node/commit/7302b4dae1)

### Trace event output permissions

*Source batch: `22.23.2`.*

With `--permission` enabled, trace event files require filesystem write access. Include the trace output path in `--allow-fs-write`. [Trace output permission check](https://github.com/nodejs/node/commit/0566c3cccd)

## Async context and hooks

### Async context in stream completion callbacks

*Source batch: `24.0.0`.*

The callback passed to `stream.finished()` runs with the `AsyncLocalStorage` context from registration, so it can still read request-scoped state when the stream finishes elsewhere.

### Async local storage defaults and names in 24.0.0

*Source batch: `nodejs-24.20.0-changelog-part-004`.*

Create an instance with `new AsyncLocalStorage({ defaultValue: null, name: 'requests' })` to make `getStore()` return `null` outside an active context. Read the configured name from the instance's `name` property. [Storage options](https://github.com/nodejs/node/pull/57766)

### Promise tracking in async hooks

*Source batch: `24.14.0`.*

Set `trackPromises` to `false` when creating a `node:async_hooks` hook that only needs non-promise resources. Leave promise tracking enabled for a hook that depends on promise lifecycle events. [Promise tracking option](https://github.com/nodejs/node/pull/61415)

### Scoped async local storage

*Source batch: `25.9.0`.*

`AsyncLocalStorage` supports `using` scopes, which tie the lifetime of a storage scope to the enclosing block. [AsyncLocalStorage scopes](https://github.com/nodejs/node/pull/61674)

### Stack overflows in async hooks

*Source batch: `24.13.0`.*

Node.js rethrows stack-overflow exceptions encountered in `node:async_hooks`. [Exception handling](https://github.com/nodejs/node/commit/ac030753c4)

## Workers and thread coordination

### Connection limits in cluster workers

*Source batch: `23.1.0`.*

A cluster worker normally routes connections to other workers once its server reaches `maxConnections`. Set `server.dropMaxConnection = true` on the worker's server to close excess connections at that limit.

### Internal worker detection

*Source batch: `23.7.0`.*

The `isInternalWorker` export from `node:worker_threads` is `true` inside a worker created by Node.js for internal work, such as the worker for asynchronous module hooks. It is `false` in the main thread and in application-created workers.

### Native thread name prefix

*Source batch: `25.5.0`.*

Runtime thread names now use the `node-` prefix in OS debuggers and profilers. [Thread names](https://github.com/nodejs/node/pull/61307)

### Native thread names

*Source batch: `23.8.0`.*

Node.js now names its threads for OS-level debugging. Set the `name` option on `new Worker()` to identify application workers in system debuggers and profilers.

### Web Locks in worker threads

*Source batch: `24.5.0`.*

Worker threads can use the Web Locks API to coordinate access to shared resources by lock name.

### Worker names and CPU usage from JavaScript

*Source batch: `24.6.0`.*

Read `worker.threadName` from the parent or `threadName` from `node:worker_threads` inside a worker. For a running worker, `await worker.cpuUsage()` returns user and system CPU time in microseconds, and `await worker.cpuUsage(previous)` returns the difference from a previous reading.

## Process lifecycle and child processes

### Callback and IPC migrations

*Source batch: `25.0.0`.*

Await `worker.terminate()` for the worker's exit code and read the child process IPC channel through `subprocess.channel`. The termination callback, `subprocess._channel`, and the `process` event `multipleResolves` reached end of life. [Worker termination](https://github.com/nodejs/node/pull/58528) · [Child process channel](https://github.com/nodejs/node/pull/58527) · [Multiple resolution event](https://github.com/nodejs/node/pull/58707)

### Deprecated process feature probes

*Source batch: `23.4.0`.*

`process.features.ipv6`, `process.features.uv`, and the `tls_*` feature probes are deprecated. Drop the IPv6 and libuv checks and use `process.features.tls` to check for TLS support.

### Exit listeners and unsettled top-level await

*Source batch: `23.10.0`.*

When an unsettled top-level `await` causes the process to exit, `process.on('exit', (code) => { ... })` now receives the corresponding exit code.

### Ref and unref for event-loop resources

*Source batch: `23.6.0`.*

Use `process.unref(resource)` to let the process exit while a refable resource is active, and `process.ref(resource)` to let that resource keep the event loop alive again.

```js
const timer = setTimeout(() => console.log('ready'), 1000);
process.unref(timer);
```

### Replacing the running process

**Replacing the running process — `23.11.0`.**

On supported POSIX platforms, `process.execve(file, args, env)` replaces the running Node.js process and returns only on failure. Include the executable name as `args[0]` and pass the environment explicitly.

```js
process.execve('/bin/echo', ['echo', 'ready'], process.env);
```

**Optional argument list for `process.execve()` — `24.5.0`.**

Call `process.execve('/bin/echo')` to replace the running process when you have no arguments to pass.

**Default environment for `process.execve()` — `24.10.0`.**

When `env` is omitted from `process.execve()`, the replacement process inherits `process.env`.

**Process replacement failures — `nodejs-26.6.0-changelog-part-002`.**

In 26.1.0, a failed `execve(2)` call throws from `process.execve()`. A caller can catch the error and continue in the original process. [Process replacement errors](https://github.com/nodejs/node/pull/62878)

### Shell-mode child-process arguments

**Shell-mode child-process arguments — `23.11.0`.**

Passing an `args` array to `spawn()` or `execFile()` with `{ shell: true }` is documentation-deprecated under `DEP0190`. Use an argument array with a direct launch when passing untrusted values.

**Shell-mode child-process warnings — `24.0.0`.**

Passing an argument array together with `{ shell: true }` to `spawn()` or `execFile()` now triggers the `DEP0190` runtime warning.

**Deprecated empty child-process shell option — `24.2.0`.**

An empty string for `options.shell` is deprecated. Use `shell: true` to select the default shell or supply a nonempty executable path to choose a specific shell.
