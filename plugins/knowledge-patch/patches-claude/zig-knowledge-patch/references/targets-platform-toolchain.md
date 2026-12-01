# Targets, platform, and toolchain

## Platform requirements and target names

### Minimum operating-system versions

Batch: `0.15.1`.

The standard library and compiler require DragonFly BSD 6.0, FreeBSD 14.0, Linux 5.10, NetBSD 10.1, OpenBSD 7.6, macOS 13.0, Solaris 11, or Windows 10 at minimum on those respective platforms.

### Windows and musl target triples

Batch: `0.14.0-update-2`.

Replace `arm-windows-gnu` with `thumb-windows-gnu` and use little-endian targets in place of the removed `armeb-windows-gnu` and `aarch64_be-windows-gnu`. For musl, replace `mips[el]-linux-musl` and `powerpc-linux-musl` with their `musleabihf` forms and `mips64[el]-linux-musl` with its `muslabi64` form. Use the new `musleabi` ABI for soft-float 32-bit MIPS and PowerPC, `muslabin32` for MIPS64 with 32-bit pointers, and `x86_64-linux-muslx32` for x86-64 with 32-bit pointers.

## Backend selection and code generation

### Default x86-64 Debug backend

Batch: `0.15.1`.

Debug builds for x86-64 now default to the self-hosted backend except on NetBSD, OpenBSD, and Windows. Select LLVM with `-fllvm` or set `.use_llvm = true` on a build compile step.

### LLVM SPIR-V backend

Batch: `0.15.1`.

Select LLVM's SPIR-V backend with `-fllvm`. The self-hosted SPIR-V backend remains the default.

### ReleaseSmall frame pointers on x86

Batch: `0.14.0-update-2`.

ReleaseSmall now defaults to `-fno-omit-frame-pointer` on x86 targets.

## C sanitizer configuration

### Per-module C sanitizer mode

Batch: `0.15.1`.

`-fsanitize-c=full` links the UBSan runtime, while `-fsanitize-c=trap` emits traps and is also available as `zig cc -fsanitize-trap=undefined`. The build field `sanitize_c` now takes `?std.zig.SanitizeC`, so migrate booleans to `.full` and `.off`.

### C sanitizer runtime overrides

Batch: `0.14.0-update-2`.

Debug C builds include the UBSan runtime by default. Override runtime linkage with `-fubsan-rt` to include it or `-fno-ubsan-rt` to omit it.

## libc cross-compilation and linking

### BSD dynamic libc cross-compilation

Batch: `0.15.1`.

Zig ships headers and dynamic libc stubs for cross-compiling to FreeBSD 14+ and NetBSD 10.1+.

### Cross-compiling against glibc 2.39

Batch: `0.13.0-update-2`.

Select glibc 2.39 with a versioned GNU ABI target such as `-target x86_64-linux-gnu.2.39`.

### glibc cross-compilation

Batch: `0.14.0-update-2`.

glibc 2.40 and 2.41 are available as cross-compilation targets, for example `-target x86_64-linux-gnu.2.41`.

### Native static glibc and cross-compiled musl

Batch: `0.15.1`.

`zig cc` now honors `-static` for native glibc and `-dynamic` for cross-compiled musl. Bundled glibc is dynamic-only when cross-compiling and now offers glibc 2.42.

### GNU shared-object linker scripts

Batch: `0.14.0-update-2`.

If an ELF library's `.so` is a GNU linker script, pass `-fallow-so-scripts` to `zig build` to allow it. Libraries referenced inside the script follow the same search rules as other linker inputs.
