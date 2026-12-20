# Native Addons, Embedding, and Builds

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Platform support, compilers, and build configuration](#platform-support-compilers-and-build-configuration)
- [Native addon ABI and Node-API declarations](#native-addon-abi-and-node-api-declarations)
- [Node-API objects, buffers, and finalizers](#node-api-objects-buffers-and-finalizers)
- [C++ embedding and library symbols](#c-embedding-and-library-symbols)
- [Experimental foreign function interface](#experimental-foreign-function-interface)

## Platform support, compilers, and build configuration

### Platform and build requirements

**Source batch: 23.0.0.**

Windows now requires Windows 10 or later on a supported 64-bit architecture. Source builds use C++20, warn on GCC versions older than 12.2, and use GCC 12 on AIX. Native addons tied to the Node.js module ABI need builds for `NODE_MODULE_VERSION` 131.

**Source batch: 24.0.0.**

The macOS minimum is 13.5, ARMv7 support is experimental, and 32-bit PowerPC and s390 support ended. Source builds require Xcode 16.1 or later on macOS and ClangCL on Windows, and Python 3.8 support ended.

### Source builds and native addons

**Source batch: 25.0.0.**

Source builds raise the minimum to Clang 19 and Xcode 16.4 on macOS, and Windows build scripts can drop the `vcbuild nocorepack` option. Build ABI-bound native addons for `NODE_MODULE_VERSION` 141. Opting into experimental Node-API with `NAPI_EXPERIMENTAL` now produces a warning. [Clang minimum](https://github.com/nodejs/node/pull/59048) · [Xcode minimum](https://github.com/nodejs/node/pull/60079) · [Windows build flag](https://github.com/nodejs/node/pull/57772) · [Addon ABI](https://github.com/nodejs/node/pull/59805) · [Node-API warning](https://github.com/nodejs/node/pull/58280)

### Supported platforms and source builds

**Source batch: 26.0.0.**

Source builds using GCC require 13.2 or newer, Windows builds use the Windows 11 SDK, and Python 3.9 support ended. AIX and IBM i builds target POWER9, and support for POWER8 and IBM z13 ended. [GCC](https://github.com/nodejs/node/pull/62555) · [Windows SDK](https://github.com/nodejs/node/pull/61973) · [Python](https://github.com/nodejs/node/pull/61177) · [AIX and IBM i](https://github.com/nodejs/node/pull/62296) · [Platform support](https://github.com/nodejs/node/pull/61005)

### Rust for source builds with Temporal

**Source batch: 26.0.0.**

Install `rustc` and `cargo` when building with Temporal enabled. The build honors the `CARGO` environment variable when choosing the executable. [Toolchain checks](https://github.com/nodejs/node/pull/61467) · [Cargo override](https://github.com/nodejs/node/pull/62421)

### Minimum Rust compiler version

**Source batch: 26.7.0.**

Source builds that use Rust now require `rustc` 1.86 or later. [Rust compiler requirement](https://github.com/nodejs/node/pull/64543)

### Python 3.14 source builds in 24.13.1

**Source batch: 24.13.0.**

Python 3.14 is now supported for building Node.js from source. [Build support](https://github.com/nodejs/node/pull/59983)

### Visual Studio 2026 source builds

**Source batch: 25.4.0.**

Windows source builds now support Visual Studio 2026. [Visual Studio support](https://github.com/nodejs/node/pull/60727)

### Power and IBM Z build targets in 26.8.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

The build now targets POWER9 and IBM z14 on the respective architectures. Check the target CPU generation before deploying a build to older hardware. [CPU build targets](https://github.com/nodejs/node/pull/65439)

### Intel macOS release support

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.3.0, Intel macOS moves to Tier 2. Universal binaries still cover both Intel and Apple Silicon Macs, but their availability may end during the Node.js 26 release line. [macOS release support](https://github.com/nodejs/node/pull/63055)

### Source builds on RISC-V

**Source batch: nodejs-26.6.0-changelog-part-002.**

Native `riscv64` source builds require GCC 14 or newer. [RISC-V compiler requirement](https://github.com/nodejs/node/pull/62607)

### OpenHarmony source builds in 24.2.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

Node.js can now be built from source for OpenHarmony. [Build support](https://github.com/nodejs/node/pull/58350)

### Cross-compilation emulator

**Source batch: 26.5.0.**

Source builds can now set an emulator through `./configure` for cross-compilation. [Emulator configuration](https://github.com/nodejs/node/pull/53899)

### Source builds with debug symbols

**Source batch: 25.4.0.**

Pass `./configure --debug-symbols` to compile with `-g` while keeping DCHECKs disabled. [Debug symbols flag](https://github.com/nodejs/node/pull/61100)

### Deprecated source-build flag

**Source batch: 26.8.0.**

Remove `--enable-static` from configure commands. The option is deprecated because it is already enabled unconditionally. [Configure flag deprecation](https://github.com/nodejs/node/pull/65103)

### Experimental features in source builds

**Source batch: 24.18.0.**

Use `./configure --enable-all-experimentals` to enable experimental features at build time. [Build flag](https://github.com/nodejs/node/pull/62755)

### Shared libraries in source builds

**Source batch: 25.4.0.**

Use `./configure --shared-hdr-histogram --shared-gtest` to build against externally provided HDR Histogram and GoogleTest libraries. The switches can also be used independently. [HDR Histogram](https://github.com/nodejs/node/pull/61280) · [GoogleTest](https://github.com/nodejs/node/pull/61279)

### Source builds with shared nbytes

**Source batch: 25.5.0.**

Pass `./configure --shared-nbytes` to build against an external nbytes library. [Configure flag](https://github.com/nodejs/node/pull/61341)

### Shared SQLite build requirements

**Source batch: 23.3.0.**

When building with `--shared-sqlite`, compile the linked SQLite library with both `SQLITE_ENABLE_SESSION` and `SQLITE_ENABLE_PREUPDATE_HOOK`.

### Source builds without SQLite

**Source batch: 24.1.0.**

Configure a source build with `--without-sqlite` to omit the `node:sqlite` built-in.

```sh
./configure --without-sqlite && make
```

### Amaro in GN builds

**Source batch: 23.3.0.**

GN builds now honor the `node_use_amaro` build argument. Set `node_use_amaro = false` to build without Amaro.

### OpenSSL 4.0 source builds

**Source batch: 25.9.0.**

Node.js can compile and link against OpenSSL 4.0. [OpenSSL 4.0 build support](https://github.com/nodejs/node/pull/62410)

## Native addon ABI and Node-API declarations

### Native addon ABI

**Source batch: 24.0.0.**

Use builds targeting `NODE_MODULE_VERSION` 137 for native addons tied to the Node.js module ABI.

**Source batch: 26.0.0.**

Build ABI-bound native addons for `NODE_MODULE_VERSION` 147. [ABI change](https://github.com/nodejs/node/commit/75c3bcc3ec)

### Node-API version 10

**Source batch: 23.6.0.**

This release exposes Node-API version 10. Check `process.versions.napi` when selecting an addon build that requires that version.

### Node-API headers

**Source batch: 25.2.0.** Experimental Node-API declarations in `node.h`.

`node.h` no longer defines `NAPI_EXPERIMENTAL` unconditionally. If a native build uses experimental Node-API declarations through that header, define `NAPI_EXPERIMENTAL` before including it. [Header change](https://github.com/nodejs/node/pull/60345)

**Source batch: 26.0.0.** Explicit Node-API header.

`node.h` now brings in `node_api_types.h`. Include `<node_api.h>` directly in addons that call Node-API functions. [Header change](https://github.com/nodejs/node/pull/60496)

## Node-API objects, buffers, and finalizers

### ArrayBuffer-backed buffers in Node-API

**Source batch: 23.0.0.**

`napi_create_buffer_from_arraybuffer` creates a `Buffer` over a byte range of an existing `ArrayBuffer`, sharing its backing memory.

### Node-API references in finalizers

**Source batch: 23.5.0.**

A Node-API finalizer can now call `napi_delete_reference()` directly to release a reference.

### Node-API object creation and symbol correction

**Source batch: 25.2.0.** Initial properties in Node-API object creation.

Native addons can use `napi_create_object_with_properties()` to create a JavaScript object with its initial properties in one call. [Node-API addition](https://github.com/nodejs/node/pull/59953)

**Source batch: 24.13.0.** Node-API object-creation symbol in 24.13.1.

Use the corrected symbol `node_api_create_object_with_properties` in native addons. [Symbol correction](https://github.com/nodejs/node/pull/61319)

### Node-API prototype setter in 24.13.1

**Source batch: 24.13.0.**

Native addons can now set a JavaScript object's prototype directly through Node-API. [Prototype setter](https://github.com/nodejs/node/pull/60711)

### Node-API support for Float16Array in 24.13.1

**Source batch: 24.13.0.**

Native addons can create and inspect `Float16Array` values through the Node-API typed-array functions. [Float16Array support](https://github.com/nodejs/node/pull/58879)

### Node-API shared backing buffers

**Source batch: 24.9.0.** Shared buffers in Node-API.

Native addons can use the experimental `node_api_create_sharedarraybuffer()` and `node_api_is_sharedarraybuffer()` functions to create and identify JavaScript `SharedArrayBuffer` values.

**Source batch: 24.13.0.** Shared DataView buffers in Node-API in 24.13.1.

`napi_create_dataview()` can take a `SharedArrayBuffer` as its backing buffer. [DataView backing buffers](https://github.com/nodejs/node/pull/60473)

**Source batch: 24.18.0.** Shared backing buffers for native typed arrays.

Native addons can pass a `SharedArrayBuffer` as the backing buffer to `napi_create_typedarray()`. [Typed array backing buffers](https://github.com/nodejs/node/pull/62710)

**Source batch: nodejs-26.6.0-changelog-part-002.** External backing memory for shared buffers.

Native addons can use `napi_create_external_sharedarraybuffer()` in 26.1.0 to expose existing native memory as a JavaScript `SharedArrayBuffer`. [External shared buffers](https://github.com/nodejs/node/pull/62623)

### Finalization of aborted thread-safe functions

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, an aborted Node-API thread-safe function runs its finalizer after its queue drains. Use that finalizer to release native state needed by queued work. [Thread-safe function finalization](https://github.com/nodejs/node/pull/61956)

## C++ embedding and library symbols

### Removed C++ embedding APIs

**Source batch: 25.0.0.**

Update embedders that use `node::EmitBeforeExit`, `node::EmitExit`, `node::CreatePlatform`, `node::FreePlatform`, `node::InitializeNodeWithArgs`, or the `node.h` callback helpers that take no async context. These APIs were removed. [Exit helpers](https://github.com/nodejs/node/pull/58469) · [Platform and initialization helpers](https://github.com/nodejs/node/pull/58470) · [Callback helpers](https://github.com/nodejs/node/pull/58471)

### ES modules in the C++ embedder API

**Source batch: 24.14.0.**

The C++ embedder API gains initial support for loading ES modules in an embedded Node.js environment. [Embedder support](https://github.com/nodejs/node/pull/61548)

### Registering embedder contexts

**Source batch: 24.18.0.**

The C++ embedder API exposes `node::RegisterContext` to register a V8 context as Node.js-managed. [Context registration](https://github.com/nodejs/node/pull/62322)

### Shared library symbols in 24.13.1

**Source batch: 24.13.0.**

Shared `libnode` builds now export V8 `libplatform` symbols for embedders. [Shared library exports](https://github.com/nodejs/node/pull/61144)

### OpenSSL contexts in native addons

**Source batch: 25.9.0.**

Native addons can access OpenSSL contexts through the C++ `crypto::GetSSLCtx` API. [Native crypto API](https://github.com/nodejs/node/pull/62254)

## Experimental foreign function interface

### Experimental foreign function interface

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, `node:ffi` can load dynamic libraries and call native symbols. Enable it with `node --experimental-ffi app.mjs`, or use `node --experimental-ffi --permission --allow-ffi app.mjs` with the Permission Model. [FFI module and startup flags](https://github.com/nodejs/node/pull/62072)

### FFI function signatures in 26.3.0

**Source batch: nodejs-26.6.0-changelog-part-002.**

Use the canonical signature properties with `DynamicLibrary.getFunction()` and `getFunctions()` because the aliases were removed. Reserve `'void'` for the return type and use an empty parameter list for a native function with no arguments. [Signature aliases](https://github.com/nodejs/node/pull/63482) · [Parameter validation](https://github.com/nodejs/node/pull/63504)

### FFI floating-point type names

**Source batch: 26.7.0-update-2.**

Use `'float32'` and `'float64'` to declare single- and double-precision types in `node:ffi` signatures. [FFI type names](https://github.com/nodejs/node/pull/64874)

### Platform library suffix for FFI

**Source batch: 26.7.0-update-2.**

Use `ffi.suffix` when constructing shared-library paths for `node:ffi` to select the filename suffix for the current platform. [FFI library paths](https://github.com/nodejs/node/pull/64805)

### Current event loop for native calls

**Source batch: 26.6.0.**

With `node:ffi` enabled, call `getCurrentEventLoop()` to obtain the calling thread's libuv event loop pointer for native functions that take a `uv_loop_t*`. [FFI event loop](https://github.com/nodejs/node/pull/64323)

### FFI pointer buffers

**Source batch: 26.8.0.**

FFI pointer parameters reject direct `SharedArrayBuffer` inputs and detached `ArrayBuffer` objects or views. To pass an address backed by a `SharedArrayBuffer`, obtain it with `getRawPointer()`. [Shared buffers as arguments](https://github.com/nodejs/node/pull/65233) · [Detached buffers](https://github.com/nodejs/node/pull/65083) · [Detached views](https://github.com/nodejs/node/pull/65086) · [Raw pointer support](https://github.com/nodejs/node/pull/64864)

### FFI library lifetime

**Source batch: nodejs-26.6.0-changelog-part-002.** Scoped FFI library handles.

`DynamicLibrary` supports `Symbol.dispose` in 26.1.0. Declare a handle with `using` so the library closes when the enclosing scope exits. [Library disposal](https://github.com/nodejs/node/pull/62925)

**Source batch: nodejs-26.6.0-changelog-part-001.** Fast FFI calls after library close in 26.7.0.

Fast `node:ffi` callables now reject calls after their shared library closes. Finish using those callables before closing the library. [Closed library calls](https://github.com/nodejs/node/pull/64860)
