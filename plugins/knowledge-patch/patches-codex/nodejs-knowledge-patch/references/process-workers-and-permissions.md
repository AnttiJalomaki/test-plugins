# Processes, Workers, Async Context, and Permissions

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Permission grants, propagation, audit, and revocation](#permission-grants-propagation-audit-and-revocation)
- [Filesystem and diagnostic permissions](#filesystem-and-diagnostic-permissions)
- [Child processes, replacement, and process lifetime](#child-processes-replacement-and-process-lifetime)
- [Worker identity, resource coordination, and handle transfer](#worker-identity-resource-coordination-and-handle-transfer)
- [Async local storage and async hooks](#async-local-storage-and-async-hooks)

## Permission grants, propagation, audit, and revocation

### Permission Model startup and process propagation

**Source batch: 24.0.0.** Permission flag removal.

Replace `--experimental-permission` with `--permission` in startup commands and `NODE_OPTIONS`. The old alias was removed.

**Source batch: 23.5.0.** Stable Permission Model.

Enable the stable Permission Model with `--permission`, as in `node --permission --allow-fs-read=. app.js`.

**Source batch: 24.4.0.** Permission flags in spawned Node.js processes.

With `--permission` and `--allow-child-process`, a Node.js child started with `spawn(process.execPath, …)` inherits the parent's Permission Model flags. The child runs with the inherited access restrictions.

**Source batch: 26.5.0.** Permission Model flags from `NODE_OPTIONS`.

Permission Model settings now propagate to child Node.js processes when the parent enables the model through `NODE_OPTIONS`. [Permission propagation](https://github.com/nodejs/node/pull/63972)

### Network and inspector permissions

**Source batch: 25.0.0.**

With `--permission`, grant network access with `--allow-net` and inspector access with `--allow-inspector`. [Network permission](https://github.com/nodejs/node/pull/58517) · [Inspector permission](https://github.com/nodejs/node/pull/59711)

```sh
node --permission --allow-net app.js
node --permission --allow-inspector --inspect app.js
```

### Network permission for local IPC connections

**Source batch: 25.3.0.**

With `--permission` enabled, outgoing `node:net` connections to Unix domain sockets and Windows named pipes now require `--allow-net`. [IPC permission change](https://github.com/nodejs/node/commit/bdf5873d44)

### Network permission for pipe operations

**Source batch: 26.3.1.**

With `--permission` enabled, opening a pipe or changing its mode now requires `--allow-net`. [Pipe permission checks](https://github.com/nodejs/node/commit/a67dd46891)

### QUIC under the Permission Model

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.2.0, QUIC supports the Permission Model's `--allow-net` grant. Include that flag when running a QUIC application with `--permission`. [QUIC network permission](https://github.com/nodejs/node/pull/63184)

### Permission Model entry-point reads

**Source batch: 24.2.0.**

With `node --permission ./app.mjs`, the Permission Model implicitly grants read access to `app.mjs`. Add `--allow-fs-read` grants for other paths the application needs to read.

### Dropping grants and native addon loading

**Source batch: 24.4.0.** Checking native addon permission.

With the Permission Model enabled, use `process.permission.has('addon')` to check whether native addon loading is allowed by `--allow-addons`.

**Source batch: 24.20.0.** Dropping permissions at runtime.

With the Permission Model enabled, use `process.permission.drop()` to revoke a grant once the application has finished the work that needed it. [Permission revocation](https://github.com/nodejs/node/pull/62672)

```js
// After completing initialization that writes files:
process.permission.drop('fs.write');
```

**Source batch: nodejs-24.20.0-changelog-part-001.** Revoking native addon loading.

Use `process.permission.drop('addon')` to revoke native addon loading after initialization has loaded the addons it needs. [Addon permission revocation](https://github.com/nodejs/node/pull/64007)

### Permission audits and warning codes

**Source batch: 26.6.0.** Permission Model audit mode.

In audit mode, an operation can continue when a Permission Model check denies access. [Audit mode behavior](https://github.com/nodejs/node/pull/64426)

**Source batch: 24.20.0.** Permission audit CLI flag.

Run an application with `--permission-audit` to identify which Permission Model grants its workload requires before enforcing a policy. [Audit flag](https://github.com/nodejs/node/pull/61869) · [Audit mode documentation](https://github.com/nodejs/node/pull/64791)

```sh
node --permission-audit app.js
```

**Source batch: 26.7.0-update-2.** Permission Model warning codes.

Permission Model warnings now have distinct codes. A `process.on('warning', handler)` handler can distinguish them by `warning.code`. [Permission warning codes](https://github.com/nodejs/node/pull/64414)

### Internal workers under the Permission Model in 23.6.1

**Source batch: 23.6.0.**

With the Permission Model enabled, 23.6.1 rejects use of internal workers, including the worker used by asynchronous module customization hooks registered through `module.register()`.

## Filesystem and diagnostic permissions

### Timestamp operations under the Permission Model

**Source batch: 24.13.0.** File timestamps under the Permission Model.

With `--permission` enabled, `fs.futimes()` and `fs.futimesSync()` are disabled. Use `fs.utimes()` on an allowed path when the timestamp update can be path-based. [Permission change](https://github.com/nodejs/node/commit/89adaa21fd)

**Source batch: 24.17.0.** File handle timestamps under the Permission Model.

`FileHandle.utimes()` is now disabled when Node.js runs with `--permission`. [File handle restriction](https://github.com/nodejs/node/commit/cf85d54839)

### Symbolic links under the Permission Model

**Source batch: 24.13.0.**

Creating symbolic links under `--permission` now requires unrestricted filesystem read and write grants. A grant scoped to the target or link path is insufficient. [Symlink permissions](https://github.com/nodejs/node/commit/7302b4dae1)

### Native realpath permissions in 24.14.1

**Source batch: 24.14.0.**

In 24.14.1, `fs.realpath.native()` checks filesystem read permissions when the Permission Model is enabled. Calls on paths outside the read allowlist can fail with `ERR_ACCESS_DENIED`. [Permission check](https://github.com/nodejs/node/commit/bfdecef9da)

### Promise-based filesystem permission checks

**Source batch: 25.8.2.**

With `--permission` enabled, `node:fs/promises` performs an additional permission check. Handle permission-denied promise rejections when running filesystem operations with restricted access. [Permission check](https://github.com/nodejs/node/commit/04a886c735)

### Shared prefixes in filesystem grants

**Source batch: 22.23.2.**

A path that is a common prefix of multiple filesystem grants now requires a grant that covers the path itself. [Filesystem grant matching](https://github.com/nodejs/node/commit/440329f624)

### Diagnostic report output permissions

**Source batch: 24.17.0.** Diagnostic report permissions after changing directories.

With `--permission` enabled, `process.report.writeReport()` accounts for a prior `process.chdir()` when checking write access to the report destination. [Report permissions](https://github.com/nodejs/node/commit/a1bbc24f96)

**Source batch: 22.23.2.** Diagnostic report output path.

With `--permission` enabled, diagnostic report writes check filesystem write access against the final output path, including the filename. [Report path check](https://github.com/nodejs/node/commit/ed18b9cc07)

### Trace event output permissions

**Source batch: 22.23.2.**

With `--permission` enabled, trace event files require filesystem write access. Include the trace output path in `--allow-fs-write`. [Trace output permission check](https://github.com/nodejs/node/commit/0566c3cccd)

### Heap-limit snapshots under the Permission Model

**Source batch: 26.7.0.**

The Permission Model now supports `v8.setHeapSnapshotNearHeapLimit()` for configuring automatic heap snapshots. [Heap snapshot permissions](https://github.com/nodejs/node/pull/64808)

### Recursive filesystem watches under the Permission Model

**Source batch: 2026-11-node.js-release-notes.**

With `--permission` enabled, `fs.watch(path, { recursive: true })` excludes descendants for which the process lacks filesystem read permission.

## Child processes, replacement, and process lifetime

### Shell-mode child process arguments

**Source batch: 23.11.0.** Shell-mode child-process arguments.

Passing an `args` array to `spawn()` or `execFile()` with `{ shell: true }` is documentation-deprecated under `DEP0190`. Use an argument array with a direct launch when passing untrusted values.

**Source batch: 24.0.0.** Shell-mode child-process warnings.

Passing an argument array together with `{ shell: true }` to `spawn()` or `execFile()` now triggers the `DEP0190` runtime warning.

### Deprecated empty child-process shell option

**Source batch: 24.2.0.**

An empty string for `options.shell` is deprecated. Use `shell: true` to select the default shell or supply a nonempty executable path to choose a specific shell.

### Callback and IPC migrations

**Source batch: 25.0.0.**

Await `worker.terminate()` for the worker's exit code and read the child process IPC channel through `subprocess.channel`. The termination callback, `subprocess._channel`, and the `process` event `multipleResolves` reached end of life. [Worker termination](https://github.com/nodejs/node/pull/58528) · [Child process channel](https://github.com/nodejs/node/pull/58527) · [Multiple resolution event](https://github.com/nodejs/node/pull/58707)

### Replacing the running process

**Source batch: 23.11.0.**

On supported POSIX platforms, `process.execve(file, args, env)` replaces the running Node.js process and returns only on failure. Include the executable name as `args[0]` and pass the environment explicitly.

```js
process.execve('/bin/echo', ['echo', 'ready'], process.env);
```

**Source batch: 24.5.0.** Optional argument list for `process.execve()`.

Call `process.execve('/bin/echo')` to replace the running process when you have no arguments to pass.

**Source batch: 24.10.0.** Default environment for `process.execve()`.

When `env` is omitted from `process.execve()`, the replacement process inherits `process.env`.

**Source batch: nodejs-26.6.0-changelog-part-002.** Process replacement failures.

In 26.1.0, a failed `execve(2)` call throws from `process.execve()`. A caller can catch the error and continue in the original process. [Process replacement errors](https://github.com/nodejs/node/pull/62878)

### Ref and unref for event-loop resources

**Source batch: 23.6.0.**

Use `process.unref(resource)` to let the process exit while a refable resource is active, and `process.ref(resource)` to let that resource keep the event loop alive again.

```js
const timer = setTimeout(() => console.log('ready'), 1000);
process.unref(timer);
```

### Exit listeners and unsettled top-level await

**Source batch: 23.10.0.**

When an unsettled top-level `await` causes the process to exit, `process.on('exit', (code) => { ... })` now receives the corresponding exit code.

### Deprecated process feature probes

**Source batch: 23.4.0.**

`process.features.ipv6`, `process.features.uv`, and the `tls_*` feature probes are deprecated. Drop the IPv6 and libuv checks and use `process.features.tls` to check for TLS support.

## Worker identity, resource coordination, and handle transfer

### Internal worker detection

**Source batch: 23.7.0.**

The `isInternalWorker` export from `node:worker_threads` is `true` inside a worker created by Node.js for internal work, such as the worker for asynchronous module hooks. It is `false` in the main thread and in application-created workers.

### Worker thread names and CPU usage

**Source batch: 23.8.0.** Native thread names.

Node.js now names its threads for OS-level debugging. Set the `name` option on `new Worker()` to identify application workers in system debuggers and profilers.

**Source batch: 25.5.0.** Native thread name prefix.

Runtime thread names now use the `node-` prefix in OS debuggers and profilers. [Thread names](https://github.com/nodejs/node/pull/61307)

**Source batch: 24.6.0.** Worker names and CPU usage from JavaScript.

Read `worker.threadName` from the parent or `threadName` from `node:worker_threads` inside a worker. For a running worker, `await worker.cpuUsage()` returns user and system CPU time in microseconds, and `await worker.cpuUsage(previous)` returns the difference from a previous reading.

### Web Locks in worker threads

**Source batch: 24.5.0.**

Worker threads can use the Web Locks API to coordinate access to shared resources by lock name.

### Transferring TCP handles between workers

**Source batch: 26.6.0.** TCP handles in worker threads.

TCP servers and sockets can now be transferred between worker threads. For an existing TCP socket, send it in the message and the transfer list with `worker.postMessage(socket, [socket])`. [TCP handle transfers](https://github.com/nodejs/node/pull/64225)

**Source batch: 26.7.0.** Windows worker TCP handle transfers.

Worker-to-worker TCP handle transfers now also work on Windows. [Windows TCP handle transfer](https://github.com/nodejs/node/pull/64460)

## Async local storage and async hooks

### Async local storage defaults, names, scopes, and callbacks

**Source batch: nodejs-24.20.0-changelog-part-004.** Async local storage defaults and names in 24.0.0.

Create an instance with `new AsyncLocalStorage({ defaultValue: null, name: 'requests' })` to make `getStore()` return `null` outside an active context. Read the configured name from the instance's `name` property. [Storage options](https://github.com/nodejs/node/pull/57766)

**Source batch: 25.9.0.** Scoped async local storage.

`AsyncLocalStorage` supports `using` scopes, which tie the lifetime of a storage scope to the enclosing block. [AsyncLocalStorage scopes](https://github.com/nodejs/node/pull/61674)

**Source batch: 24.0.0.** Async context in stream completion callbacks.

The callback passed to `stream.finished()` runs with the `AsyncLocalStorage` context from registration, so it can still read request-scoped state when the stream finishes elsewhere.

### Promise tracking in async hooks

**Source batch: 24.14.0.**

Set `trackPromises` to `false` when creating a `node:async_hooks` hook that only needs non-promise resources. Leave promise tracking enabled for a hook that depends on promise lifecycle events. [Promise tracking option](https://github.com/nodejs/node/pull/61415)

### Stack overflows in async hooks

**Source batch: 24.13.0.**

Node.js rethrows stack-overflow exceptions encountered in `node:async_hooks`. [Exception handling](https://github.com/nodejs/node/commit/ac030753c4)
