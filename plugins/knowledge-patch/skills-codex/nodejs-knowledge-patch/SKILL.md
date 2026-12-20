---
name: nodejs-knowledge-patch
description: "Node.js"
---

# Node.js Knowledge Patch

Load this skill when upgrading Node.js or checking which release introduced, changed, deprecated, or removed a feature.

## References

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

- Runtime and permission flags — [Global API opt-out flags](references/runtime-and-web-platform.md#global-api-opt-out-flags), [Removal of the experimental permission flag](references/process-workers-and-permissions.md#removal-of-the-experimental-permission-flag)
- Module loading and TypeScript — [Experimental default module type flag](references/modules-and-typescript.md#experimental-default-module-type-flag), [TypeScript transformation flag](references/modules-and-typescript.md#typescript-transformation-flag), [Extensionless files in ES module packages](references/modules-and-typescript.md#extensionless-files-in-es-module-packages)
- Filesystem and Buffers — [Removal of `Dirent.path`](references/filesystem-and-streams.md#removal-of-direntpath), [File descriptors in `fs.truncate()`](references/filesystem-and-streams.md#file-descriptors-in-fstruncate), [Recursive `rmdir`](references/filesystem-and-streams.md#recursive-rmdir), [Closing file handles during garbage collection](references/filesystem-and-streams.md#closing-file-handles-during-garbage-collection), [`SlowBuffer` in 24.0.0](references/filesystem-and-streams.md#slowbuffer-removal-and-restoration), [`SlowBuffer` in 25.0.0](references/filesystem-and-streams.md#slowbuffer)
- HTTP and streams — [HTTP/2 priority signaling](references/networking-http-and-tls.md#http2-priority-signaling), [HTTP/2 padding callback](references/networking-http-and-tls.md#http2-padding-callback), [HTTP response header alias](references/networking-http-and-tls.md#http-response-header-alias), [Legacy stream modules](references/filesystem-and-streams.md#legacy-stream-modules), [Readable stream chunk boundaries](references/filesystem-and-streams.md#readable-stream-chunk-boundaries)
- Assertions and diagnostics — [`assert.CallTracker`](references/testing-and-assertions.md#assertcalltracker), [Singular call-site API](references/diagnostics-and-performance.md#singular-call-site-api)
- Cryptography and QUIC — [Short GCM authentication tags](references/crypto-and-compression.md#short-gcm-authentication-tags), [`CryptoKey` in QUIC session keys](references/networking-http-and-tls.md#cryptokey-in-quic-session-keys)
- Platform, build, and ABI changes — [Platform and build requirements](references/native-addons-and-builds.md#platform-and-build-requirements), [Source-build compiler requirements](references/native-addons-and-builds.md#source-build-compiler-requirements), [Source build toolchains](references/native-addons-and-builds.md#source-build-toolchains-1), [Power and IBM Z platform support](references/native-addons-and-builds.md#power-and-ibm-z-platform-support), [Native addon ABI](references/native-addons-and-builds.md#native-addon-abi), [FFI function signature aliases](references/native-addons-and-builds.md#ffi-function-signature-aliases)

## Deprecations

- Process and filesystem APIs — [Deprecated process feature properties](references/process-workers-and-permissions.md#deprecated-process-feature-properties), [Deprecated argument types for `fs.existsSync()`](references/filesystem-and-streams.md#deprecated-argument-types-for-fsexistssync), [Empty shell options](references/process-workers-and-permissions.md#empty-shell-options), [Closing directories during garbage collection](references/filesystem-and-streams.md#closing-directories-during-garbage-collection), [Direct filesystem access constants](references/filesystem-and-streams.md#direct-filesystem-access-constants)
- HTTP and modules — [HTTP constructors called without `new`](references/networking-http-and-tls.md#http-constructors-called-without-new), [Private HTTP modules](references/networking-http-and-tls.md#private-http-modules), [Asynchronous module hook registration](references/modules-and-typescript.md#asynchronous-module-hook-registration), [Runtime warning for asynchronous module hooks](references/modules-and-typescript.md#runtime-warning-for-asynchronous-module-hooks)
- Crypto and utilities — [`CryptoKey` in classic crypto APIs](references/crypto-and-compression.md#cryptokey-in-classic-crypto-apis), [Documentation-only deprecation for `Hmac.digest()`](references/crypto-and-compression.md#documentation-only-deprecation-for-hmacdigest), [Documentation deprecation of `util.isNativeError()`](references/runtime-and-web-platform.md#documentation-deprecation-of-utilisnativeerror)
- Build flags and diagnostics — [Static source-build flag](references/native-addons-and-builds.md#static-source-build-flag), [Diagnostics channel deprecation revoked](references/diagnostics-and-performance.md#diagnostics-channel-deprecation-revoked)

## Common workflows

- Plan a release upgrade — [Annual major releases and LTS](references/cli-config-sea-and-releases.md#annual-major-releases-and-lts), [Alpha releases for compatibility testing](references/cli-config-sea-and-releases.md#alpha-releases-for-compatibility-testing), [Node.js 26 and 27 transition dates](references/cli-config-sea-and-releases.md#nodejs-26-and-27-transition-dates)
- Load modules and run TypeScript — [Experimental `require(esm)` enabled by default](references/modules-and-typescript.md#experimental-requireesm-enabled-by-default), [The `module-sync` exports condition](references/modules-and-typescript.md#the-module-sync-exports-condition), [Stable JSON modules and import attributes](references/modules-and-typescript.md#stable-json-modules-and-import-attributes), [Stable `require(esm)` and CLI controls](references/modules-and-typescript.md#stable-requireesm-and-cli-controls), [Stable TypeScript type stripping](references/modules-and-typescript.md#stable-typescript-type-stripping)
- Run tests and measure coverage — [Programmatic test runner options](references/testing-and-assertions.md#programmatic-test-runner-options), [Global test setup and teardown](references/testing-and-assertions.md#global-test-setup-and-teardown), [Default TypeScript test discovery](references/testing-and-assertions.md#default-typescript-test-discovery), [Test coverage for files the tests never load](references/testing-and-assertions.md#test-coverage-for-files-the-tests-never-load)
- Configure Node.js and package an app — [Stable `.env` file support](references/cli-config-sea-and-releases.md#stable-env-file-support), [JSON configuration file stability](references/cli-config-sea-and-releases.md#json-configuration-file-stability), [Build single executable applications directly with Node.js](references/cli-config-sea-and-releases.md#build-single-executable-applications-directly-with-nodejs)
- Set runtime permissions — [Stable permission model](references/process-workers-and-permissions.md#stable-permission-model), [Permission Model flags inherited by spawned Node.js processes](references/process-workers-and-permissions.md#permission-model-flags-inherited-by-spawned-nodejs-processes), [Permission Model audit mode](references/process-workers-and-permissions.md#permission-model-audit-mode), [Dropping permissions at runtime](references/process-workers-and-permissions.md#dropping-permissions-at-runtime)
- Configure proxies and CA certificates — [Environment proxy for fetch](references/networking-http-and-tls.md#environment-proxy-for-fetch), [Built-in HTTP and HTTPS client proxies](references/networking-http-and-tls.md#built-in-http-and-https-client-proxies), [Global proxy configuration at runtime](references/networking-http-and-tls.md#global-proxy-configuration-at-runtime), [Inspecting TLS CA certificates](references/networking-http-and-tls.md#inspecting-tls-ca-certificates), [Replacing the default TLS CA list at runtime](references/networking-http-and-tls.md#replacing-the-default-tls-ca-list-at-runtime)
- Work with SQLite — [SQLite connection defaults](references/sqlite.md#sqlite-connection-defaults), [Read-only SQLite connections](references/sqlite.md#read-only-sqlite-connections), [Explicit SQLite statement finalization](references/sqlite.md#explicit-sqlite-statement-finalization), [SQLite release candidate](references/sqlite.md#sqlite-release-candidate)
- Profile and inspect an application — [Heap profiling through `NODE_OPTIONS`](references/diagnostics-and-performance.md#heap-profiling-through-node_options), [Programmatic V8 CPU profiling](references/diagnostics-and-performance.md#programmatic-v8-cpu-profiling), [Worker inspection in Chrome DevTools](references/diagnostics-and-performance.md#worker-inspection-in-chrome-devtools), [Inspector target discovery](references/diagnostics-and-performance.md#inspector-target-discovery)
