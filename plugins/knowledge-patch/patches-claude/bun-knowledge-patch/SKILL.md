---
name: bun-knowledge-patch
description: Bun release changes and Node.js compatibility for version-sensitive builds, packages, runtime APIs, servers, storage, and tests.
---

# Bun knowledge patch

Load this skill when implementing, upgrading, or troubleshooting a Bun project. Check the version boundary on each entry against the Bun release you are using.

## Reference index

- [Builds and frontend development](references/build-and-frontend.md). HTML, dev servers, bundler options, bytecode, standalone executables, modules, TypeScript, and JSX.
- [Databases and storage](references/databases-and-storage.md). SQL, PostgreSQL, MySQL and MariaDB, SQLite, Redis and Valkey, S3, and credential storage.
- [HTTP and networking](references/http-and-networking.md). HTTP routing, cookies, fetch, proxies, WebSockets, sockets, DNS, TLS, and Node HTTP APIs.
- [Node.js compatibility](references/node-compatibility.md). Node.js modules, filesystem, workers, native addons, crypto, diagnostics, and utilities.
- [Packages and workspaces](references/packages-and-workspaces.md). Manifests, installs, lockfiles, workspaces, registries, publishing, and dependency updates.
- [Runtime APIs and platforms](references/runtime-and-platform.md). CLI, environment, platforms, subprocesses, Bun Shell, files, streams, FFI, and Web APIs.
- [Testing](references/testing.md). Test selection, scheduling, assertions, mocks, timers, coverage, JUnit, and the Node test runner.

## Breaking changes and deprecations

### Removed HTTP server inspector option
Version boundary: Removed in Bun 1.3.14

Bun silently ignores the former `Bun.serve({ inspector: true })` option. Use `bun --inspect server.ts` to attach a debugger.

Source: <https://bun.sh/blog/bun-v1.4>

### WebSocket client agent option
Version boundary: Removed in Bun 1.3.6

Bun's global `WebSocket` constructor no longer accepts `agent`. For an `http.Agent`, import `WebSocket` from `ws` and pass `{ agent }` to that constructor.

Source: <https://bun.sh/blog/bun-v1.4>

### Subprocess option types
Version boundary: Changed in Bun 1.3.2

Replace the deprecated `Bun.Spawn.OptionsObject` alias with `Bun.Spawn.BaseOptions` or the specific `spawn` or `spawnSync` options type. The subprocess declarations cover `detached`, `onDisconnect` for IPC channel closure, and `lazy` to defer stdout and stderr reads until accessed.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Other changes to check when upgrading

- [Failed builds reject by default](references/build-and-frontend.md#failed-builds-reject-by-default), [Linked source maps by default](references/build-and-frontend.md#linked-source-maps-by-default), and [React types dependency](references/build-and-frontend.md#react-types-dependency).
- [Package metadata command rename](references/packages-and-workspaces.md#package-metadata-command-rename), [Removed `bun feedback` command](references/runtime-and-platform.md#removed-bun-feedback-command), and [Deprecated package versions](references/packages-and-workspaces.md#deprecated-package-versions).
- [Recursive directory removal in `node:fs`](references/node-compatibility.md#recursive-directory-removal-in-nodefs) and [Recursive `fs.rmdir()` restored](references/node-compatibility.md#recursive-fsrmdir-restored).
- [WebAssembly module descriptors](references/runtime-and-platform.md#webassembly-module-descriptors).

## Common workflows

- Install dependencies in a workspace. [Workspace installs default to the isolated linker](references/packages-and-workspaces.md#workspace-installs-default-to-the-isolated-linker), [Default linker selection](references/packages-and-workspaces.md#default-linker-selection), and [Shared store when opting into the isolated linker](references/packages-and-workspaces.md#shared-store-when-opting-into-the-isolated-linker).
- Build a frontend or server executable. [HTML imports in static routes](references/build-and-frontend.md#html-imports-in-static-routes), [Frontend dev server from HTML entry points](references/build-and-frontend.md#frontend-dev-server-from-html-entry-points), and [Compile an HTML entry point into an executable](references/build-and-frontend.md#compile-an-html-entry-point-into-an-executable).
- Serve HTTP requests. [Built-in HTTP routing](references/http-and-networking.md#built-in-http-routing), [Method-specific static HTTP routes](references/http-and-networking.md#method-specific-static-http-routes), and [Method-specific `Bun.serve()` routes](references/http-and-networking.md#method-specific-bunserve-routes).
- Work with object storage and databases. [S3 object listing and pagination](references/databases-and-storage.md#s3-object-listing-and-pagination), [MySQL and MariaDB in Bun.SQL](references/databases-and-storage.md#mysql-and-mariadb-in-bunsql), and [SQLite in Bun.SQL](references/databases-and-storage.md#sqlite-in-bunsql).
- Run tests and report results. [JUnit test reports](references/testing.md#junit-test-reports), [Concurrent tests](references/testing.md#concurrent-tests), and [JUnit results for retries](references/testing.md#junit-results-for-retries).
- Check Node.js compatibility. [Node.js 26 compatibility boundary](references/node-compatibility.md#nodejs-26-compatibility-boundary) and the [Node.js compatibility reference](references/node-compatibility.md).
