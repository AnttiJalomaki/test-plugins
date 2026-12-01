# Native APIs and Source Builds

Read each entry with its release or state-version condition. Batch labels attribute the guidance; historical migrations retain their original release context.

## C++ headers and configuration

### C++ headers and public configuration macros

*Batch: 2.28.0.*

Include headers via `nix/<component>/...` using the pkg-config include root `-I${includedir}`. Headers now include the configuration they need, so remove forced `-include` flags for Nix configuration headers and update direct uses of the surviving public macros, for example `HAVE_ACL_SUPPORT` to `NIX_SUPPORT_ACL`, `HAVE_BOEHMGC` to `NIX_USE_BOEHMGC`, and `SYSTEM` to `NIX_LOCAL_SYSTEM`.

```cpp
#include <nix/store/derived-path.hh>  // formerly derived-path.hh
#include <nix/util/configuration.hh>  // formerly config.hh
```

*Batch: 2.28.0-update-2.*

When downstream code reads a Nix feature macro directly, include the corresponding component configuration header. The installed configuration headers now expose only public macros.

```cpp
#include <nix/store/config.hh>
#include <nix/expr/config.hh>
```

## C evaluation, values, and flakes

### C API symbols in plugins

*Batch: 2.35.2.*

The `nix` binary exports symbols from its C bindings. A plugin using the C API can resolve them at load time without linking the corresponding `libnix*c.so` libraries.

### C primop errors are retained in thunks

*Batch: 2.34.0.*

A failed C API primop now leaves its error in the thunk that invoked it. Use `NIX_ERR_RECOVERABLE` when forcing the thunk again should retry the primop.

```c
nix_set_err_msg(context, NIX_ERR_RECOVERABLE, msg);
```

### Evaluation state in C callbacks

*Batch: 2.34.0.*

Nix 2.34.1 fixes the `EvalState *` passed to C primops and external-value JSON and XML printing callbacks. Calling C API functions such as `nix_alloc_value()` with this pointer could segfault in 2.34.0.

### Fetcher configuration in the C API

*Batch: 2.29.0.*

Use the `nix-fetchers-c` library to manage the `nix.conf` settings for built-in fetchers from C code.

### Flake loading and locking in the C API

*Batch: 2.29.0.*

C callers can now load and lock flakes directly. Select a locking mode with `nix_flake_lock_flags_set_mode_check`, `nix_flake_lock_flags_set_mode_virtual`, or `nix_flake_lock_flags_set_mode_write_as_needed`. Calling `nix_flake_lock_flags_add_input_override` also selects virtual locking.

### Flake settings in the C evaluator builder

*Batch: 2.28.0.*

`nix_flake_init_global` was removed. Attach flake settings to the evaluator builder after creating it and before building the evaluation state.

```c
nix_eval_state_builder *builder = nix_eval_state_builder_new(ctx, store);
HANDLE_ERROR(ctx);
nix_flake_settings_add_to_eval_state_builder(ctx, settings, builder);
HANDLE_ERROR(ctx);
```

### Lazy list and attribute access in the C API

*Batch: 2.32.0.*

Use `nix_get_list_byidx_lazy()` to get a list element, `nix_get_attr_byname_lazy()` to look up an attribute by name, or `nix_get_attr_byidx_lazy()` to look it up by index. These functions let callers pass the resulting value to another collection or function without forcing it.

### Mutable values for indexed C attribute access

*Batch: 2.32.0.*

Pass a mutable `nix_value *` to `nix_get_attr_name_byidx` and `nix_get_attr_byidx` because these functions may modify the value during lookup. Existing binaries are ABI-compatible.

### Single-path copy and hash lookup in the C API

*Batch: 2.34.0.*

`nix_store_query_path_from_hash_part()` resolves a store path from its hash part. `nix_store_copy_path()` copies one path between stores and lets the caller select repair and signature checking.

## Native libraries, source builds, and release images

### mdBook 0.5 compatibility

*Batch: 2.32.0-update-2.*

The Nix manual can now be built with mdBook 0.5.

### Meson and Ninja for source builds

*Batch: 2.26.0.*

Building Nix from source now uses Meson and Ninja. Update build scripts that depend on the removed Make-based build system.

### Release container images on GHCR

*Batch: 2.34.0.*

`ghcr.io/nixos/nix` now publishes the same `amd64` and `arm64` release images as Docker Hub's `nixos/nix`. GHCR receives release images only.

### Remote builds from applications using `libnixstore`

*Batch: 2.25.0.*

Applications that link `libnixstore` and use remote builders must put the `nix` executable on `PATH` or set `build-hook` explicitly. The Perl bindings also removed `getBinDir`.

### S3 authentication in static builds

*Batch: 2.34.0.*

Static builds now support S3 authentication through the `libstore:s3-aws-auth` Meson option.

### S3 cache build dependencies

*Batch: 2.33.0.*

For S3 support, build Nix with curl 7.75.0 or later. Include `aws-crt-cpp` to access authenticated buckets. Builds without it can still use public buckets that require no authentication.
