---
name: bun-knowledge-patch
description: "Bun"
---

# Bun knowledge patch

## References

- [Builds and frontend development](references/build-and-frontend.md)
- [Databases and storage](references/databases-and-storage.md)
- [HTTP and networking](references/http-and-networking.md)
- [Node.js compatibility](references/node-compatibility.md)
- [Packages and workspaces](references/packages-and-workspaces.md)
- [Runtime APIs and platforms](references/runtime-and-platform.md)
- [Testing](references/testing.md)

## Breaking changes and deprecations

- Bun 1.3 and 1.3.2 workspace installs. [Workspace installs default to the isolated linker](references/packages-and-workspaces.md#workspace-installs-default-to-the-isolated-linker) and [Default linker selection](references/packages-and-workspaces.md#default-linker-selection).
- Bun 1.3.2 subprocess types. [Subprocess option types](references/runtime-and-platform.md#subprocess-option-types).
- Bun 1.3.3 React types. [React types dependency](references/build-and-frontend.md#react-types-dependency).
- Bun 1.3.6 WebSocket clients. [WebSocket client agent option](references/http-and-networking.md#websocket-client-agent-option).
- Bun 1.3.7 executable targets. [Compile target type rename](references/build-and-frontend.md#compile-target-type-rename).
- Bun 1.3.14 HTTP server debugging. [Removed HTTP server inspector option](references/http-and-networking.md#removed-http-server-inspector-option).
- Bun 1.4.0 Node.js compatibility. [Node.js 26 compatibility boundary](references/node-compatibility.md#nodejs-26-compatibility-boundary).
- Bun 1.4.0 CLI. [Removed `bun feedback` command](references/runtime-and-platform.md#removed-bun-feedback-command).
- Bun 1.4.0 and 1.4.1 recursive directory removal. [Recursive directory removal in `node:fs`](references/node-compatibility.md#recursive-directory-removal-in-nodefs) and [Recursive `fs.rmdir()` restored](references/node-compatibility.md#recursive-fsrmdir-restored).
- Bun 1.4.1 WebAssembly. [WebAssembly module descriptors](references/runtime-and-platform.md#webassembly-module-descriptors).
- Bun 1.4.4 package resolution. [Deprecated package versions](references/packages-and-workspaces.md#deprecated-package-versions).

## Common workflows

- Develop an HTML frontend or ship an executable. [Frontend development, HTML, and hot reload](references/build-and-frontend.md#frontend-development-html-and-hot-reload) and [Standalone executables and bytecode](references/build-and-frontend.md#standalone-executables-and-bytecode).
- Set up workspace dependencies. [Installing packages, linkers, and lockfiles](references/packages-and-workspaces.md#installing-packages-linkers-and-lockfiles) and [Managing dependencies, catalogs, and overrides](references/packages-and-workspaces.md#managing-dependencies-catalogs-and-overrides).
- Configure routes or diagnose client connections. [HTTP servers, routing, and responses](references/http-and-networking.md#http-servers-routing-and-responses), [Fetch, HTTP clients, and proxies](references/http-and-networking.md#fetch-http-clients-and-proxies), and [TLS configuration and certificate verification](references/http-and-networking.md#tls-configuration-and-certificate-verification).
- Query a database or work with object storage. [SQL clients, connections, and query results](references/databases-and-storage.md#sql-clients-connections-and-query-results), [SQLite](references/databases-and-storage.md#sqlite), and [S3 objects and presigned URLs](references/databases-and-storage.md#s3-objects-and-presigned-urls).
- Run subprocesses or work with files. [Processes, subprocesses, terminals, and shell](references/runtime-and-platform.md#processes-subprocesses-terminals-and-shell) and [Files, globbing, streams, and compression](references/runtime-and-platform.md#files-globbing-streams-and-compression).
- Select tests, collect coverage, or write a report. [Test discovery, filtering, and scheduling](references/testing.md#test-discovery-filtering-and-scheduling) and [Reports, coverage, and test integrations](references/testing.md#reports-coverage-and-test-integrations).
