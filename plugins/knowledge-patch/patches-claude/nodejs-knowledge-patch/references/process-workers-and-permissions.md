# Processes, Workers, Async Context, and Permissions

## Process control and child processes

### Deprecated process feature properties
Version boundary: Deprecated in 23.4.0

Node.js deprecates `process.features.ipv6`, `process.features.uv`, and the `process.features.tls_*` properties.

Source: nodejs-23.4.0-changelog-v23.md

### Process-level reference controls
Version boundary: Added in 23.6.0

Use `process.ref(resource)` and `process.unref(resource)` to control whether a supported resource keeps the event loop alive.

Source: <https://nodejs.org/en/blog/release/v23.6.0#other-notable-changes>

### Replace the current process with `process.execve()`
Version boundary: Added in 23.11.0

On supported platforms, `process.execve()` replaces the running Node.js process with another executable. This example passes an argument vector and preserves the current environment.

```js
import process from 'node:process';

process.execve('/bin/echo', ['echo', 'hello'], process.env);
```

Source: <https://nodejs.org/en/blog/release/v23.11.0#notable-changes>

### Empty shell options
Version boundary: Deprecated in 24.2.0

Passing an empty string as `options.shell` to a child-process API is deprecated.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Optional argument vector for `process.execve()`
Version boundary: Changed in 24.5.0

On supported platforms, `process.execve()` can be called with just the executable path, for example `process.execve('/bin/true')`.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### Default environment for `process.execve()`
Version boundary: Changed in 24.10.0

Omitting the `env` argument to `process.execve()` now uses the current process environment.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Catchable process replacement failures
Version boundary: Changed in 26.1.0

`process.execve()` now throws a catchable exception if the underlying `execve(2)` call fails.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Worker threads

### Asynchronously disposable workers
Version boundary: Added in 24.2.0

A `Worker` supports asynchronous disposal, so `await using` can manage its lifetime.

```js
import { Worker } from 'node:worker_threads'

await using worker = new Worker(new URL('./worker.mjs', import.meta.url))
```

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Web Locks for worker threads
Version boundary: Added in 24.5.0

Worker threads can use the Web Locks API to coordinate access to named resources.

Source: <https://nodejs.org/en/blog/release/v24.5.0#other-notable-changes>

### TCP servers and sockets in worker transfers
Version boundary: Added in 26.6.0

Worker threads can transfer TCP `net.Server` and `net.Socket` instances.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### TCP handle transfers on Windows
Version boundary: Added in 26.7.0

Node.js supports transferring TCP handles on Windows.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

## Async context and hooks

### Named async-local storage with a default value
Version boundary: Added in 24.0.0

The `AsyncLocalStorage` constructor accepts a `name` and a `defaultValue`. The latter is returned by `getStore()` outside a context.

```js
import { AsyncLocalStorage } from 'node:async_hooks'

const storage = new AsyncLocalStorage({ name: 'request', defaultValue: 'anonymous' })
console.log(storage.getStore())
```

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Stack overflow exceptions in async hooks
Version boundary: Changed in 24.13.0

Node.js now rethrows stack overflow exceptions in `node:async_hooks`.

Source: <https://nodejs.org/en/blog/release/v24.13.0#notable-changes>

### Promise tracking in async hooks
Version boundary: Added in 24.14.0

`createHook()` from `node:async_hooks` accepts a `trackPromises` option. Set it to `false` to disable promise tracking for the hook.

Source: nodejs-24.14.0-changelog-v24.md

### Scoped `AsyncLocalStorage` contexts
Version boundary: Added in 25.9.0

`AsyncLocalStorage` supports scoping a context change to the lifetime of a `using` declaration.

Source: <https://nodejs.org/en/blog/release/v25.9.0#other-notable-changes>

## Permission Model

### Stable permission model
Version boundary: Changed in 23.5.0

The permission model is now stable. Enable it with `--permission`.

Source: nodejs-23.5.0-changelog-v23.md

### Internal workers under the Permission Model
Version boundary: Changed in 23.6.1

Node.js throws on internal worker use when the Permission Model is enabled.

Source: nodejs-23.6.1-changelog-v23.md

### Removal of the experimental permission flag
Version boundary: Removed in 24.0.0

Node.js dropped the `--experimental-permission` spelling. Use `--permission` in startup commands and scripts.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### Implicit entry-point read permission
Version boundary: Changed in 24.2.0

The Permission Model grants read access to the application entry-point file implicitly. For example, `node --permission app.js` can load `app.js` without an explicit `--allow-fs-read` grant for that file.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Permission Model flags inherited by spawned Node.js processes
Version boundary: Changed in 24.4.0

When a process running under the Permission Model spawns another Node.js process, the child inherits the parent's Permission Model flags.

Source: <https://nodejs.org/en/blog/release/v24.4.0#notable-changes>

### Native addon permission checks
Version boundary: Added in 24.4.0

With the Permission Model enabled, call `process.permission.has('addon')` to check whether the process may load native addons.

Source: <https://nodejs.org/en/blog/release/v24.4.0#notable-changes>

### File descriptor timestamp updates under the Permission Model
Version boundary: Changed in 24.13.0

Node.js disables `futimes`, which updates timestamps through an open file descriptor, when the Permission Model is enabled.

Source: <https://nodejs.org/en/blog/release/v24.13.0#notable-changes>

### Symlink permissions
Version boundary: Changed in 24.13.0

Under the Permission Model, symlink APIs now require both full filesystem read access and full filesystem write access.

Source: <https://nodejs.org/en/blog/release/v24.13.0#notable-changes>

### File handle timestamp updates under the Permission Model
Version boundary: Changed in 24.17.0

`FileHandle.utimes()` is now disabled when the Permission Model is enabled.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### Dropping permissions at runtime
Version boundary: Added in 24.20.0

`process.permission.drop()` lets an application revoke permissions while it is running.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Permission Model audit flag
Version boundary: Added in 24.20.0

Use `--permission-audit` to enable audit mode for the Permission Model.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Network access under the Permission Model
Version boundary: Added in 25.0.0

Grant network access to an application running under the Permission Model with `node --permission --allow-net app.js`.

Source: <https://nodejs.org/en/blog/release/v25.0.0#notable-changes>

### Inspector access under the Permission Model
Version boundary: Added in 25.0.0

Grant inspector access to an application running under the Permission Model with `node --permission --allow-inspector app.js`.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-minor-commits>

### IPC connections under the Permission Model
Version boundary: Changed in 25.3.0

The Permission Model now checks network permission when connecting to a Unix domain socket or a Windows named pipe.

Source: <https://nodejs.org/en/blog/release/v25.3.0#notable-changes>

### Permission checks for `fs.realpath.native()`
Version boundary: Changed in 25.8.2

With the Permission Model enabled, `fs.realpath.native()` now checks filesystem permissions when resolving a path.

Source: <https://nodejs.org/en/blog/release/v25.8.2#notable-changes>

### QUIC under the Permission Model
Version boundary: Added in 26.2.0

Experimental QUIC now honors the Permission Model's `--allow-net` flag.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Pipe operations under the Permission Model
Version boundary: Changed in 26.3.1

With the Permission Model enabled, opening a pipe or changing its mode (`chmod`) now requires the network (`net`) permission scope (CVE-2026-48936).

Source: <https://nodejs.org/en/blog/release/v26.3.1>

### Permission Model audit mode
Version boundary: Changed in 26.6.0

In audit mode, denied access no longer throws.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Heap snapshots near the limit under the Permission Model
Version boundary: Changed in 26.7.0

`v8.setHeapSnapshotNearHeapLimit()` is supported under the Permission Model.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Permission Model warning codes
Version boundary: Changed in 26.7.0

The Permission Model now uses distinct warning codes so callers can distinguish its warnings by code.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Recursive file watches under the Permission Model
Version boundary: Changed in 26.13.1

Recursive `fs.watch()` no longer reports descendants denied by the Permission Model.

Source: <https://nodejs.org/en/blog/release/v26.13.1>
