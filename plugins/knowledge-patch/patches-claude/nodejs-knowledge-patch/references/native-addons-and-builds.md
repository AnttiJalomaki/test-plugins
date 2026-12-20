# Native Addons, Embedding, and Builds

## Native addons and Node-API

### Reference deletion in Node-API finalizers
Version boundary: Changed in 23.5.0

Node-API finalizers can call `napi_delete_reference()`.

Source: nodejs-23.5.0-changelog-v23.md

### Node-API version 10
Version boundary: Added in 23.6.0

Native addons can target Node-API version 10 in this release.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### Native addon ABI
Version boundary: Changed in 24.0.0

The native addon ABI identifier `NODE_MODULE_VERSION` is 137.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SharedArrayBuffer in Node-API
Version boundary: Added in 24.9.0

Native addons can work with JavaScript `SharedArrayBuffer` values through Node-API.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Object creation with properties in Node-API
Version boundary: Added in 24.12.0

Native addons can use `napi_create_object_with_properties` to create a JavaScript object with its properties in a single call.

Source: <https://nodejs.org/en/blog/release/v24.12.0#notable-changes>

### SharedArrayBuffer backed by native memory
Version boundary: Added in 24.16.0

Native addons can use `napi_create_external_sharedarraybuffer()` to expose existing native memory as a JavaScript `SharedArrayBuffer`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Finalizing aborted Node-API thread-safe functions
Version boundary: Changed in 24.16.0

When a Node-API thread-safe function is aborted, its finalizer runs after its queue drains.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SharedArrayBuffer backing for Node-API typed arrays
Version boundary: Changed in 24.18.0

Native addons can pass a `SharedArrayBuffer` as the backing buffer to `napi_create_typedarray()`.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Native addon ABI version
Version boundary: Changed in 25.0.0

The native addon ABI identifier `NODE_MODULE_VERSION` is 141.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-major-commits>

### Experimental Node-API opt-in in native addons
Version boundary: Changed in 25.2.0

Including `node.h` no longer defines `NAPI_EXPERIMENTAL` unconditionally. Addons that relied on that implicit definition now need to opt in explicitly.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### Float16Array support in Node-API
Version boundary: Added in 25.4.0

Native addons can now work with `Float16Array` values through Node-API.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### SharedArrayBuffer backing for Node-API DataViews
Version boundary: Changed in 25.4.0

`napi_create_dataview` now accepts a `SharedArrayBuffer` as the backing buffer.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Object creation helper name in Node-API
Version boundary: Changed in 25.5.0

Use `node_api_create_object_with_properties` for the Node-API helper that creates an object with its properties in a single call.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### OpenSSL contexts in native addons
Version boundary: Added in 25.9.0

Native addons can access OpenSSL contexts through the C++ API `crypto::GetSSLCtx`.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Native addon ABI
Version boundary: Changed in 26.0.0

The native addon ABI identifier `NODE_MODULE_VERSION` is 147.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Node-API header inclusion
Version boundary: Changed in 26.0.0

`node.h` includes `node_api_types.h` in place of `node_api.h`. Native code that relied on `node.h` for Node-API function declarations needs to include `node_api.h` directly.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Cleanup hooks for `node::ObjectWrap`
Version boundary: Added in 26.4.0

Native addons that use `node::ObjectWrap` can now use its cleanup hooks.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

## Embedding Node.js

### ES modules in the embedder API
Version boundary: Added in 24.14.0

The Node.js embedder API has initial support for loading ES modules in native host applications.

Source: nodejs-24.14.0-changelog-v24.md

### Registering an embedder context
Version boundary: Added in 24.18.0

Embedders can use `node::RegisterContext` to register a context as managed by Node.js.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

## Foreign function interface

### Experimental foreign function interface
Version boundary: Added in 26.1.0

Enable `node:ffi` with `--experimental-ffi` to load dynamic libraries and call native symbols. With the Permission Model enabled, it also requires `--allow-ffi`. A `DynamicLibrary` supports `Symbol.dispose` for use with `using`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### FFI function signature aliases
Version boundary: Removed in 26.3.0

The experimental FFI API removed aliases for function signature properties. Signatures that used aliases must use the canonical property names.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Experimental fast FFI calls
Version boundary: Added in 26.4.0

The experimental fast FFI call API supports AArch64 and x86_64. This release also extends fast FFI support to almost all other platforms.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Event loop access from FFI
Version boundary: Added in 26.6.0

The FFI API exposes `getCurrentEventLoop()` for native integrations that need Node.js’s current event loop.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Fast FFI calls after library closure
Version boundary: Changed in 26.7.0

The experimental fast FFI path rejects calls to functions from a library after it closes.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Fast FFI integer ranges
Version boundary: Changed in 26.7.0

Experimental fast FFI calls validate integer arguments against the range of their declared type, including 32-bit integers.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Buffer inputs for FFI pointers
Version boundary: Changed in 26.8.0

FFI's `getRawPointer()` accepts `SharedArrayBuffer` values. Direct pointer arguments reject `SharedArrayBuffer` values and detached `ArrayBuffer` and `ArrayBufferView` inputs.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Platform-specific FFI library suffix
Version boundary: unversioned, documented as of 2026-08-05

Use `ffi.suffix` to construct a shared-library path with the platform-specific suffix.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### FFI floating-point type names
Version boundary: unversioned, documented as of 2026-08-05

The FFI type names include `float32` and `float64`.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

## Source builds and platform support

### Source build toolchains
Version boundary: Changed in 23.0.0

Node.js source builds use C++20 and warn if GCC is older than 12.2. AIX builds use GCC 12.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-major-commits>

### Amaro in GN builds
Version boundary: Added in 23.3.0

GN source builds now accept the `node_use_amaro` build flag.

Source: <https://nodejs.org/en/blog/release/v23.3.0#commits>

### QUIC build opt-in
Version boundary: Changed in 23.9.0

All QUIC support now requires enabling a compile-time flag that defaults to off.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Control Flow Guard for Windows builds
Version boundary: Added in 23.10.0

Windows source builds can now opt in to Control Flow Guard.

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Platform and build requirements
Version boundary: Changed in 24.0.0

The minimum supported macOS version is 13.5, and macOS source builds require Xcode 16.1 or later. ARMv7 support is experimental, and support for 32-bit PowerPC and 32-bit s390 was removed.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### Compiler and Python requirements for source builds
Version boundary: Changed in 24.0.0

Windows source builds require ClangCL after the removal of MSVC support. Source builds dropped support for Python 3.8.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Source builds without SQLite
Version boundary: Added in 24.1.0

Node.js can now be configured at build time to omit the built-in SQLite module.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### OpenHarmony source builds
Version boundary: Added in 24.2.0

Node.js adds source-build support for OpenHarmony.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### SQLite configuration in GN builds
Version boundary: Changed in 24.6.0

GN builds now honor the `node_use_sqlite` setting for built-in SQLite support.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Python 3.14 source builds
Version boundary: Added in 24.13.1

Node.js can be built from source with Python 3.14, including on Windows.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Shared HDR Histogram in source builds
Version boundary: Added in 24.14.0

Use `./configure --shared-hdr-histogram` to build Node.js against a shared HDR Histogram library.

Source: nodejs-24.14.0-changelog-v24.md

### Shared GoogleTest in source builds
Version boundary: Added in 24.14.0

Use `./configure --shared-gtest` to build with a shared GoogleTest library.

Source: nodejs-24.14.0-changelog-v24.md

### Build flag for experimental features
Version boundary: Added in 24.18.0

Use `./configure --enable-all-experimentals` to enable experimental features at build time.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Cryptography with BoringSSL
Version boundary: Added in 24.18.0

Builds using BoringSSL support ML-DSA and ML-KEM. Web Crypto on those builds also supports ChaCha20-Poly1305 and AES-KW.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Emulator selection for source builds
Version boundary: Added in 24.19.0

The source build’s `configure` script can now set an emulator.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Source-build compiler requirements
Version boundary: Changed in 25.0.0

The minimum Clang version for building Node.js from source is 19. The minimum Xcode version for macOS source builds is 16.4.

Source: <https://nodejs.org/en/blog/release/v25.0.0#2025-10-15-version-2500-current-rafaelgss>

### Visual Studio workload on Windows
Version boundary: Changed in 25.1.0

The Windows tooling switches from the Visual Studio 2019 workload to the Visual Studio 2022 workload.

Source: <https://nodejs.org/en/blog/release/v25.1.0#commits>

### Debug symbols in source builds
Version boundary: Added in 25.4.0

Use `./configure --debug-symbols` to compile with `-g` while keeping DCHECKs disabled.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Visual Studio 2026 source builds
Version boundary: Added in 25.4.0

The Windows build supports Visual Studio 2026.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Shared nbytes in source builds
Version boundary: Added in 25.5.0

Use `./configure --shared-nbytes` to build Node.js against a shared nbytes library.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### OpenSSL 4.0 source builds
Version boundary: Added in 25.9.0

Node.js can be compiled and linked against OpenSSL 4.0.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Empty library-name options in source builds
Version boundary: Changed in 25.9.0

`configure.py` now accepts empty values for library-name flags.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Source build toolchains
Version boundary: Changed in 26.0.0

The GCC minimum is 13.2, Python 3.9 support was dropped, and the supported Windows SDK is the Windows 11 SDK. Builds with Temporal check for `cargo` and `rustc` and use the `CARGO` environment variable when it is set.

Source: <https://nodejs.org/en/blog/release/v26.0.0>

### Power and IBM Z platform support
Version boundary: Changed in 26.0.0

AIX and IBM i builds target POWER9. Support for POWER8 and IBM z13 was dropped.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Intel Mac support and Universal binaries
Version boundary: Changed in 26.3.0

macOS x64 moves to Tier 2. Node.js intends to ship Universal binaries for Apple Silicon and Intel Macs for as long as practical, but may be unable to do so for the full lifetime of Node.js 26.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Rust compiler requirement
Version boundary: Changed in 26.7.0

Source builds that use Rust require `rustc` 1.86 or newer.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Static source-build flag
Version boundary: Deprecated in 26.8.0

The build setting controlled by `--enable-static` is always enabled, and the flag is deprecated.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### GCC for native RISC-V builds
Version boundary: unversioned, documented as of 2026-12-20

Native `riscv64` builds require GCC 14 or newer.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>
