---
name: bun-knowledge-patch
description: Bun version-specific behavior for JavaScript and TypeScript projects. Use when building, serving, testing, or managing packages with Bun, or checking runtime and Node.js compatibility.
---

# Bun knowledge patch

## Reference index

- [Builds and frontend development](references/build-and-frontend.md)
- [Databases and storage](references/databases-and-storage.md)
- [HTTP and networking](references/http-and-networking.md)
- [Node.js compatibility](references/node-compatibility.md)
- [Packages and workspaces](references/packages-and-workspaces.md)
- [Runtime APIs and platforms](references/runtime-and-platform.md)
- [Testing](references/testing.md)

## Breaking changes and deprecations

- [Built-in HTTP routing](references/http-and-networking.md#built-in-http-routing)
- [Workspace installs default to the isolated linker](references/packages-and-workspaces.md#workspace-installs-default-to-the-isolated-linker), [Default linker selection](references/packages-and-workspaces.md#default-linker-selection)
- [Subprocess option types](references/node-compatibility.md#subprocess-option-types), [Compile target type rename](references/build-and-frontend.md#compile-target-type-rename), [React types dependency](references/node-compatibility.md#react-types-dependency)
- [WebSocket client agent option](references/http-and-networking.md#websocket-client-agent-option), [Removed HTTP server inspector option](references/http-and-networking.md#removed-http-server-inspector-option)
- [Removed `bun feedback` command](references/runtime-and-platform.md#removed-bun-feedback-command), [WebAssembly module descriptors](references/runtime-and-platform.md#webassembly-module-descriptors)
- [Recursive directory removal in `node:fs`](references/runtime-and-platform.md#recursive-directory-removal-in-nodefs), [Recursive `fs.rmdir()` restored](references/runtime-and-platform.md#recursive-fsrmdir-restored)
- [Lockfile versions 2 and 3](references/packages-and-workspaces.md#lockfile-versions-2-and-3), [Deprecated package versions](references/packages-and-workspaces.md#deprecated-package-versions)
- [Publishing tags, registries and provenance](references/packages-and-workspaces.md#publishing-tags-registries-and-provenance)

## Common workflows

- **Build and develop**. [Bundling](references/build-and-frontend.md#bundler-options-plugins-and-output), [HTML and frontend development](references/build-and-frontend.md#frontend-development-and-html-css-and-jsx), [Standalone executables](references/build-and-frontend.md#standalone-executables-and-bytecode), [Type checking and formatting](references/build-and-frontend.md#javascript-and-typescript-transforms-and-tooling)
- **Install and manage packages**. [Installation and linkers](references/packages-and-workspaces.md#installation-linkers-and-dependency-resolution), [Scripts and executables](references/packages-and-workspaces.md#package-scripts-executables-and-project-setup), [Workspaces and dependencies](references/packages-and-workspaces.md#dependency-and-workspace-management), [Lockfiles and catalogs](references/packages-and-workspaces.md#lockfiles-catalogs-and-overrides)
- **Serve routes and make requests**. [HTTP servers](references/http-and-networking.md#http-servers-and-routes), [Fetch](references/http-and-networking.md#fetch-http-clients-and-proxies), [WebSockets](references/http-and-networking.md#websockets), [TLS](references/http-and-networking.md#tls-and-certificates)
- **Run tests**. [Test selection and isolation](references/testing.md#test-selection-execution-and-isolation), [Assertions and mocks](references/testing.md#assertions-mocks-timers-and-snapshots), [Reports and coverage](references/testing.md#reports-coverage-and-debugging)
- **Connect to databases and storage**. [Bun.SQL](references/databases-and-storage.md#bunsql-queries-and-connection-options), [SQLite](references/databases-and-storage.md#sqlite), [Redis and Valkey](references/databases-and-storage.md#redis-and-valkey), [S3](references/databases-and-storage.md#s3)
