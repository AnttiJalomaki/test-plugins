---
name: nodejs-knowledge-patch
description: Version-specific Node.js rules for upgrades, configuration, and API work. Load when checking compatibility, deprecations, or release-dependent behavior.
---

# Node.js knowledge patch

## Reference index

- [CLI, Configuration, SEA, and Releases](references/cli-config-sea-and-releases.md)
- [Cryptography and Compression](references/crypto-and-compression.md)
- [Diagnostics and Performance](references/diagnostics-and-performance.md)
- [Filesystem, Buffers, and Streams](references/filesystem-and-streams.md)
- [Modules, TypeScript, and WebAssembly](references/modules-and-typescript.md)
- [Native Addons, Embedding, and Builds](references/native-addons-and-builds.md)
- [Networking, HTTP, and TLS](references/networking-http-and-tls.md)
- [Processes, Workers, Async Context, and Permissions](references/process-workers-and-permissions.md)
- [Runtime and Web Platform](references/runtime-and-web-platform.md)
- [SQLite](references/sqlite.md)
- [Testing and Assertions](references/testing-and-assertions.md)

## Breaking changes

- Removed in 26.0.0 · [Short GCM authentication tags](references/crypto-and-compression.md#short-gcm-authentication-tags)
- Removed in 24.10.0 · [Singular call-site API](references/diagnostics-and-performance.md#singular-call-site-api)
- Removed in 24.0.0 · [Removal of `Dirent.path`](references/filesystem-and-streams.md#removal-of-direntpath)
- Removed in 24.0.0 · [File descriptors in `fs.truncate()`](references/filesystem-and-streams.md#file-descriptors-in-fstruncate)
- Removed in 25.0.0 · [Recursive `rmdir`](references/filesystem-and-streams.md#recursive-rmdir)
- Removed in 25.0.0 · [Closing file handles during garbage collection](references/filesystem-and-streams.md#closing-file-handles-during-garbage-collection)
- Removed in 24.0.0 · [`SlowBuffer` removal and restoration](references/filesystem-and-streams.md#slowbuffer-removal-and-restoration)
- Removed in 25.0.0 · [`SlowBuffer`](references/filesystem-and-streams.md#slowbuffer)
- Removed in 26.0.0 · [Legacy stream modules](references/filesystem-and-streams.md#legacy-stream-modules)
- Removed in 23.4.0 · [Experimental default module type flag](references/modules-and-typescript.md#experimental-default-module-type-flag)
- Removed in 26.0.0 · [TypeScript transformation flag](references/modules-and-typescript.md#typescript-transformation-flag)
- Removed in 26.3.0 · [FFI function signature aliases](references/native-addons-and-builds.md#ffi-function-signature-aliases)
- Removed in 26.0.0 · [HTTP response header alias](references/networking-http-and-tls.md#http-response-header-alias)
- Removed in 24.2.0 · [HTTP/2 priority signaling](references/networking-http-and-tls.md#http2-priority-signaling)
- Removed in 24.2.0 · [HTTP/2 padding callback](references/networking-http-and-tls.md#http2-padding-callback)
- Removed in 25.9.0 · [`CryptoKey` in QUIC session keys](references/networking-http-and-tls.md#cryptokey-in-quic-session-keys)
- Removed in 24.0.0 · [Removal of the experimental permission flag](references/process-workers-and-permissions.md#removal-of-the-experimental-permission-flag)
- Removed in 23.0.0 · [Global API opt-out flags](references/runtime-and-web-platform.md#global-api-opt-out-flags)
- Removed in 25.0.0 · [`assert.CallTracker`](references/testing-and-assertions.md#assertcalltracker)

## Deprecations

- Deprecated in 24.18.0 · [Documentation-only deprecation for `Hmac.digest()`](references/crypto-and-compression.md#documentation-only-deprecation-for-hmacdigest)
- Deprecated in 25.9.0 · [`CryptoKey` in classic crypto APIs](references/crypto-and-compression.md#cryptokey-in-classic-crypto-apis)
- Deprecated in 23.4.0 · [Deprecated argument types for `fs.existsSync()`](references/filesystem-and-streams.md#deprecated-argument-types-for-fsexistssync)
- Deprecated in 24.0.0 · [Direct filesystem access constants](references/filesystem-and-streams.md#direct-filesystem-access-constants)
- Deprecated in 24.9.0 · [Closing directories during garbage collection](references/filesystem-and-streams.md#closing-directories-during-garbage-collection)
- Deprecated in 25.9.0 · [Asynchronous module hook registration](references/modules-and-typescript.md#asynchronous-module-hook-registration)
- Deprecated in 26.8.0 · [Static source-build flag](references/native-addons-and-builds.md#static-source-build-flag)
- Deprecated in 24.2.0 · [HTTP constructors called without `new`](references/networking-http-and-tls.md#http-constructors-called-without-new)
- Deprecated in 24.6.0 · [Private HTTP modules](references/networking-http-and-tls.md#private-http-modules)
- Deprecated in 23.4.0 · [Deprecated process feature properties](references/process-workers-and-permissions.md#deprecated-process-feature-properties)
- Deprecated in 24.2.0 · [Empty shell options](references/process-workers-and-permissions.md#empty-shell-options)
- Deprecated in 24.2.0 · [Documentation deprecation of `util.isNativeError()`](references/runtime-and-web-platform.md#documentation-deprecation-of-utilisnativeerror)

## Common workflows

- [Load modules and customize resolution](references/modules-and-typescript.md#module-loading-and-resolution), [use TypeScript](references/modules-and-typescript.md#typescript-support)
- [Configure Node.js and watch mode](references/cli-config-sea-and-releases.md#command-line-options-configuration-and-watch-mode), [build single executable applications](references/cli-config-sea-and-releases.md#single-executable-applications)
- [Run tests](references/testing-and-assertions.md#test-discovery-configuration-and-execution), [collect coverage](references/testing-and-assertions.md#test-coverage), [mock dependencies](references/testing-and-assertions.md#mocks-and-snapshots)
- [Apply the Permission Model](references/process-workers-and-permissions.md#permission-model)
- [Configure HTTP proxies](references/networking-http-and-tls.md#http-proxies), [manage TLS certificates](references/networking-http-and-tls.md#tls-and-certificates)
- [Open and configure SQLite connections](references/sqlite.md#sqlite-availability-and-connections), [prepare statements and bind parameters](references/sqlite.md#statements-bindings-and-query-results)
- [Collect profiles and heap snapshots](references/diagnostics-and-performance.md#profiling-heap-snapshots-and-performance), [inspect diagnostic reports and stack traces](references/diagnostics-and-performance.md#diagnostic-reports-call-sites-and-stack-traces)
- [Check the release schedule and Alpha releases](references/cli-config-sea-and-releases.md#release-schedule-and-lifecycle)
