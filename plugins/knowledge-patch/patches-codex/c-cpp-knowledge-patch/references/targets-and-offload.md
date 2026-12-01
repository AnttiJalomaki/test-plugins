# Targets and Offload

## Arm and AArch64 target configuration

### Arm leaf frame pointers

**Source: clang-20.1.**

On 32-bit Arm, `-fno-omit-frame-pointer` now retains frame pointers in leaf functions. Add `-momit-leaf-frame-pointer` to omit them in leaf functions while retaining them elsewhere.

### AArch32 thread-pointer selection

**Source: clang-21.1.**

`-mtp=auto` is now the default and uses the `TPIDRURO` register where the target provides it. Select `-mtp=soft` to retain calls to `__aeabi_read_tp` on those targets.

### Arm assembly and NEON selection

**Source: clang-21.1.**

The assembler now enables features from the FPU associated with the selected CPU or architecture. Use `+nosimd` to disable NEON and its dependent features, or enable a dependent feature to select NEON automatically.

### Pointer-authentication feature detection

**Source: clang-21.1.**

Use `#ifdef __PTRAUTH__` to detect the pointer authentication qualifier and intrinsics. The deprecated `__has_feature(ptrauth_qualifier)` and `__has_feature(ptrauth_intrinsics)` checks are now restricted to `arm64e`.

### AArch64 literal-load deprecation

**Source: gcc-16.1.**

PC-relative literal loads are deprecated on AArch64. Review target-specific build flags that enable them.

## X86 intrinsics and AVX10 options

### X86 MMX intrinsics and SSE2

**Source: clang-20.1.**

Header intrinsics such as `_mm_add_pi8` now require SSE2 even with MMX enabled. Use MMX inline assembly on MMX-only targets, or replace removed builtins such as `__builtin_ia32_paddb` with the corresponding header intrinsic on SSE2 targets.

### AVX10 option migration by compiler release

**Source: clang-20.1.**

The unsuffixed `-mavx10.1` and `-mno-avx10.1` spellings are disabled. The unsuffixed AVX10.2 enable and disable flags alias their 512-bit forms, and `-mno-avx10.1-512` now disables both AVX10.1 widths.

**Source: clang-21.1.**

Use `-mavx10.1` and `-mno-avx10.1` for the 512-bit AVX10.1 feature set. The width-suffixed AVX10 options and `-m[no-]evex512` now warn, and the 256-bit maximum register-size option is going away.

**Source: clang-22.1.**

Replace width-suffixed AVX10 options and feature names with the unsuffixed forms, and remove `evex512` feature requests. The driver also removed `-mevex512` and `-mno-evex512`. The `clang-cl` driver adds `/arch:AVX10.1`, `/arch:AVX10.2`, `/vlen`, `/vlen=256`, and `/vlen=512`.

## LoongArch and RISC-V targets

### LoongArch relaxation and LASX targeting

**Source: clang-22.1.**

Linker relaxation defaults on for LoongArch64, and `-gsplit-dwarf` now works with `-mrelax` on LoongArch. `__attribute__((target("lasx")))` also enables `lsx`.

### RISC-V interrupt attributes

**Source: clang-21.1.**

Select SiFive CLIC handler behavior with `__attribute__((interrupt("SiFive-CLIC-preemptible")))` or `__attribute__((interrupt("SiFive-CLIC-stack-swap")))`. For Qualcomm `Xqciint` handlers use `interrupt("qci-nest")` or `interrupt("qci-nonest")`.

### RISC-V target option changes

**Source: clang-22.1.**

Use `-march=unset` to derive the ISA from `-mcpu` or the platform default after an earlier `-march`, and use `__attribute__((interrupt("rnmi")))` for `Smrnmi` handlers. `-gsplit-dwarf` now works with linker relaxation, and `__GCC_CONSTRUCTIVE_SIZE` and `__GCC_DESTRUCTIVE_SIZE` now expand to 64.

## WebAssembly and WASI

### WebAssembly CPU defaults

**Source: clang-20.1.**

The generic CPU now enables bulk memory and nontrapping floating-point-to-integer conversions. Use `-mno-bulk-memory` and `-mno-nontrapping-fptoint` for engines missing those features, or select the new `-mcpu=lime1` baseline when targeting Lime1.

### WASI target rename

**Source: clang-22.1.**

Use `--target=wasm32-wasip1`. The old `wasm32-wasi` spelling now warns by default.

## Windows runtime and coroutine support

### Windows Blocks runtime linkage

**Source: clang-21.1.**

Use `-static-libclosure` when compiling Windows code for a statically linked Blocks runtime. The flag changes code generation, so supply the runtime explicitly at link time.

### Windows coroutine support

**Source: c-and-c-clang-cxx-status-current.**

Clang still has coroutine stability and ABI limitations on Windows. On 32-bit x86 Windows, coroutine use emits a warning and `__cpp_impl_coroutine` is undefined.

## GPU drivers, device code, and OpenCL

### CUDA offloading driver

**Source: clang-20.1.**

CUDA uses the new driver by default, enabling device LTO and `-fgpu-rdc` with static libraries, and its RDC binaries are incompatible with those produced by `nvcc`. Select the old driver with `--no-offload-new-driver`.

### Large compressed offload bundles

**Source: clang-20.1.**

Set `COMPRESSED_BUNDLE_FORMAT_VERSION=3` to opt in to the experimental CUDA/HIP bundle format with 64-bit size fields for bundles over 4 GB.

### AMDGPU code objects

**Source: clang-21.1.**

The default code-object version is 6. Binaries built with this format require ROCm 6.3 or later.

### CUDA and HIP deduction guides

**Source: clang-22.1.**

C++17 class template argument deduction now works in device code. Leave explicit guides unannotated so they apply to both host and device. Host-only, device-only, and kernel annotations are errors, and spelling out both host and device is deprecated.

### Offload builtin detection

**Source: clang-22.1.**

In offload builds, `__has_builtin` reports availability for the active compilation target. This lets the host and device compilation passes take different branches of the same builtin check.

### OpenCL feature macros

**Source: clang-22.1.**

Use `-cl-ext` to select OpenCL extensions and features. SPIR-V header-only feature macros are no longer enabled unconditionally or managed through `-D__undef_<feature>`.

### OpenACC implementation status

**Source: clang-21.1.**

Use `-fopenacc` for OpenACC 3.4 semantic checking and AST generation. Partial lowering requires a Clang-IR build and `-fclangir`, and stops before LLVM IR and code generation.

## OpenMP runtime, launches, and mappings

### OpenMP device-runtime builds

**Source: clang-20.1.**

Remove `LIBOMPTARGET_DEVICE_ARCHITECTURES` from OpenMP DeviceRTL CMake invocations. The runtime now uses generic IR and builds support for both AMDGPU and NVPTX regardless of that setting.

### Multidimensional OpenMP GPU launches

**Source: clang-20.1.**

In the `target teams ompx_bare` extension, pass multiple expressions to `num_teams` and `thread_limit` to specify GPU launch dimensions, as in `#pragma omp target teams ompx_bare num_teams(2, 3) thread_limit(8, 4)`.

### OpenMP clause parsing

**Source: clang-22.1.**

The frontend gains support for `need_device_addr` in `adjust_args`. In OpenMP 6.0 or later, it also accepts an optional argument to `nowait`. With OpenMP 6.1 or later, `need_device_ptr` accepts `fb_nullify` or `fb_preserve` as an optional fallback.

### OpenMP device address lookup

**Source: clang-22.1.**

`use_device_ptr` and `use_device_addr` now preserve the host address on lookup failure. Array sections in `use_device_addr` require a named variable as the base.

### OpenMP conditional pointer attachment

**Source: clang-22.1.**

Clang now attaches a mapped base pointer when both pointer and pointee are present and at least one mapping is new. For multiple levels of pointer dereference, it avoids mapping intermediate expressions.

## Objective-C and Swift interoperability

### Swift attributes on Objective-C types

**Source: clang-20.1.**

Apply `swift_attr` to a type to expose Swift concurrency information at that position, such as the sendability of a block parameter.

```objc
@interface Service
- (void)handle:(void (^ __attribute__((swift_attr("@Sendable"))))(id))handler;
@end
```
