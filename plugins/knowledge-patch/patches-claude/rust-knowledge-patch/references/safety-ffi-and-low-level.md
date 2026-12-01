# Safety, FFI, and Low-Level Programming

[Skill index](../SKILL.md)

## Raw pointers, provenance, validity, and initialization

### Const evaluation can prove more pointers non-null (1.86.0)

The compiler uses alignment to recognize more pointers as definitely non-null during const evaluation, allowing `is_null()` to return `false` in more const expressions.

### Constructing zero-sized values (2026-11-rust-release-notes)

`unsafe { std::mem::conjure_zst::<T>() }` constructs an inhabited zero-sized value. The caller must uphold any safety invariants associated with constructing it, such as holding the lock represented by a zero-sized token.

### Direct function-to-integer casts (1.93.0)

The warn-by-default `function_casts_as_integer` lint catches casts from a function item directly to an integer. To use the function address as an integer, write `handler as *const () as usize`.

### Integer-to-pointer transmutes (1.91.0)

The new `integer_to_ptr_transmutes` lint warns by default. To reconstruct a pointer from an address whose provenance was exposed, use `ptr::with_exposed_provenance` or `ptr::with_exposed_provenance_mut`, which now also work in const contexts.

### Legacy pointer intrinsics (1.89.0)

Switch from the deprecated `std::intrinsics` versions of `copy`, `copy_nonoverlapping`, and `write_bytes` to the corresponding `std::ptr` functions. The old names now denote intrinsics that cannot coerce to function pointers and lack debug precondition checks. Use `std::ptr::drop_in_place` for the removed intrinsic of the same name.

### Moving `ManuallyDrop<Box<T>>` after dropping the box (1.98.0)

Rust 1.98 documents the guarantee that a `ManuallyDrop<Box<T>>` can be moved after `ManuallyDrop::drop` has dropped the box. That move was undefined behavior before the compiler fix in 1.96.

### Null arguments are checked by rustc (1.88.0)

The new `invalid_null_arguments` lint reports calls that pass null where an argument requires a non-null pointer. The check comes from `clippy::invalid_null_ptr_usage`.

### Null checks on raw-pointer access (1.86.0)

With debug assertions enabled, nonzero-sized reads and writes through null raw pointers and reborrows that form references from them cause a non-unwinding panic. A dependency gets these checks only if it was itself built with debug assertions.

### Null dereference lint (1.93.0)

`deref_nullptr` is now deny-by-default. A dereference the lint can identify as null fails compilation under the default lint settings.

### Null in pointer validity contracts (1.96.0)

The standard library's definition of a pointer valid for reading or writing excludes null, even for zero-byte accesses. Individual methods can explicitly allow null as an exception.

### Provenance APIs on `NonNull` (1.89.0)

Use `NonNull::without_provenance` to construct a pointer from an address alone. `expose_provenance` returns the address and exposes the pointer's provenance for later reconstruction with `NonNull::with_exposed_provenance`.

### Raw borrows of dereferenced pointers (1.84.0)

Taking `&raw const *ptr` or `&raw mut *ptr` directly from a raw pointer is now safe. The borrow forms a pointer without accessing the pointee.

```rust
fn reborrow(ptr: *mut u32) -> *mut u32 {
    &raw mut *ptr
}
```

### Raw pointer casts cannot add trait-object auto traits (1.87.0)

The `ptr_cast_add_auto_to_object` lint is now a hard error. Keep required auto traits in the original trait object type before casting its raw pointer.

### Raw pointer defaults (1.88.0)

Thin raw pointers now implement `Default` with a null value, so a struct with a field such as `ptr: *mut u8` can derive `Default`.

### Raw pointer dereferences can implicitly create references (1.88.0)

The new warn-by-default `dangerous_implicit_autorefs` lint catches operations such as `(*ptr)[0]` on a raw slice pointer, where indexing implicitly borrows the pointee. If the pointee can validly be borrowed, make the borrow explicit with `(&*ptr)[0]`. The lint becomes deny-by-default in 1.89.

### Raw pointers to local variables (1.91.0)

The warn-by-default `dangling_pointers_from_locals` lint catches raw pointers returned from functions that point to locals, including pointers produced by coercing `&local`. Return the owned value or take a reference to a caller-owned value.

### Raw trait-object upcasts require valid vtables (1.86.0)

A raw pointer to a trait object can upcast to a raw pointer to a supertrait in safe code. Keep the vtable valid when constructing raw trait-object pointers, since an upcast can use it without dereferencing the data pointer.

### Safe raw borrows of union fields (1.92.0)

Use `&raw const` or `&raw mut` on a union field in safe code. Reading through the resulting pointer still requires `unsafe` and an initialized, valid value.

```rust
union Word {
    bits: u32,
    bytes: [u8; 4],
}

fn bits_ptr(word: &mut Word) -> *mut u32 {
    &raw mut word.bits
}
```

### Volatile access to non-Rust memory (1.90.0)

`ptr::read_volatile` and `ptr::write_volatile` now permit access outside Rust allocations, including at address zero when the target defines a valid access there. This supports memory-mapped I/O.

### Warnings for raw pointers to dropped temporaries (1.84.0)

The compiler now lints raw pointers derived from temporaries that drop immediately. Bind the owning value to a local that lives through the pointer's use.

### Well-formed types in field offsets (1.93.0)

Rust now checks the type supplied to `offset_of!(Type, field)` for well-formedness. Supply any generic bounds the type requires.

## Foreign calling conventions, layouts, and symbols

### 128-bit enum representations (1.89.0)

Use `#[repr(i128)]` or `#[repr(u128)]` on an enum to give its discriminants a 128-bit integer representation.

```rust
#[repr(u128)]
enum Flag {
    High = 1u128 << 100,
}
```

### 128-bit integers in the C ABI (1.89.0)

`i128` and `u128` can appear in `extern "C"` functions without an `improper_ctypes_definitions` warning. They match C's signed and unsigned `__int128` where available. Check the target ABI before pairing them with `_BitInt(128)`, which has a different ABI on x86-64.

### C double ABI on AVR (1.96.0)

On AVR, `core::ffi::c_double` is now `f32` to match the target's default C `double`. Use `c_double` in FFI declarations that follow the C ABI.

### C `void` return types (1.98.0)

The warn-by-default `c_void_returns` lint flags `core::ffi::c_void` as a return type. Omit the return type in a Rust FFI declaration for a C function returning `void`.

### C-style variadics with more ABIs (1.91.0)

Declare foreign variadic functions in extern blocks using the `sysv64`, `win64`, `efiapi`, or `aapcs` ABI on supported targets. This declaration uses the x86-64 System V ABI.

```rust
unsafe extern "sysv64" {
    fn printf(format: *const core::ffi::c_char, ...) -> core::ffi::c_int;
}
```

### `c_char` signedness matches more platform ABIs (1.85.0)

`core::ffi::c_char` changes between `i8` and `u8` on affected Tier 2 and Tier 3 targets, mostly embedded Arm and RISC-V. Use `c_char` in bindings to C `char` and update to `libc` 0.2.169 or later if you also use `libc`'s definition.

### Caller tracking on unmangled functions (1.92.0)

A Rust-ABI function can combine `#[track_caller]` with `#[unsafe(no_mangle)]`. Put `#[track_caller]` on every declaration of the function.

```rust
#[track_caller]
#[unsafe(no_mangle)]
pub fn caller_line() -> u32 {
    std::panic::Location::caller().line()
}
```

### Cleanup during unwinding in `extern "C"` functions (1.84.0)

With `panic=unwind`, Rust now runs drop glue while unwinding inside an `extern "C"` function. A panic that reaches the C ABI boundary still aborts the process.

### Combining `no_mangle` and `export_name` is linted (1.85.0)

Use `no_mangle` to export the item's name or `export_name` to supply a different symbol name. The compiler now warns when both attributes appear on the same item.

### Fields counted in transparent layouts

(1.93.0) A zero-sized `#[repr(C)]` field that would be ignored for `#[repr(transparent)]` now triggers a future-incompatibility warning. Use a marker such as `PhantomData` when the field only carries type information.

(1.98.0) Rustc applies stricter checks to which fields count toward a `#[repr(transparent)]` layout. Even zero-sized, alignment-one fields count when their types have `#[repr(C)]`, private fields, or `#[non_exhaustive]`.

### Out-of-range C enum discriminants (1.93.0)

A `#[repr(C)]` enum now triggers a future-incompatibility warning when its discriminants fit in neither `c_int` nor `c_uint`. Choose an explicit integer representation if the ABI calls for a wider discriminant.

### Precedence of repeated linkage attributes (1.96.0)

When `export_name`, `link_name`, or `link_section` is repeated on an item, the first occurrence of that attribute takes precedence.

### Runtime symbol definition lints (1.98.0)

Rustc checks definitions of core runtime symbols such as `memcmp`, `memset`, and `strlen` with the deny-by-default `invalid_runtime_symbol_definitions` lint and the warn-by-default `suspicious_runtime_symbol_definitions` lint.

### Unsupported calling conventions in declarations and pointer types

(1.84.0) Declaring a function with a calling convention the target does not support now fails compilation. Use `#[cfg(...)]` to restrict the declaration to the targets that support it.

(1.89.0) Rust now lints `stdcall`, `fastcall`, and `cdecl` on targets other than 32-bit x86. Use `extern "C"` to select the target's C calling convention.

(1.90.0) The compiler now also rejects an unsupported ABI in a function pointer type, including in trait implementations. Gate uses of types like `extern "stdcall" fn()` to platforms that support the ABI.

### Variadic declarations with the system ABI (1.93.0)

Stable code can now declare foreign variadic functions as `unsafe extern "system" { fn platform_log(format: *const core::ffi::c_char, ...); }` on targets that support the ABI.

### Variadic parameter patterns and dependency warnings

(1.93.0) A bare `...` parameter in a variadic function definition now triggers a future-incompatibility warning. Give it a binding such as `mut args: ...`.

(1.97.0) Rustc now reports `varargs_without_pattern` in dependencies too.

### Vector types across non-Rust ABIs (1.88.0)

Using a vector type with a non-Rust ABI now fails to compile when the target feature required by that ABI is disabled. Enable the required feature for that ABI boundary.

## CPU features and intrinsic calls

### Calling safe functions with target features (1.86.0)

A safe `#[target_feature]` function can be called safely from a function that enables its required features, or called with `unsafe` after checking CPU support. Such a function cannot be passed directly to a generic `Fn`, `FnMut`, or `FnOnce` parameter.

```rust
#[target_feature(enable = "avx2")]
fn avx2_kernel() {}

#[target_feature(enable = "avx2")]
fn run_kernel() {
    avx2_kernel();
}
```

### Half-precision SIMD intrinsics (1.94.0)

Stable Rust now exposes x86 `avx512fp16` and AArch64 NEON `fp16` intrinsics whose signatures use stable types.

### More stable LoongArch target features (1.97.0)

Stable LoongArch code can enable `div32`, `lam-bh`, `lamcas`, `ld-seq-sa`, and `scq` with `#[target_feature]`.

### More stable RISC-V target features (1.94.0)

Stable rustc accepts 29 more RISC-V target features, covering large parts of the RVA22U64 and RVA23U64 profiles. [Feature list](https://github.com/rust-lang/rust/pull/145948)

### Restrictions on legacy intrinsic-call syntax (1.84.0)

Calls using the legacy `std::arch` syntax can no longer declare items or bodies, including closures, `const { ... }` blocks, and `async { ... }` blocks.

### s390x vector features (1.93.0)

Stable Rust now accepts s390x vector target features in `#[target_feature]` and supports runtime detection with `std::arch::is_s390x_feature_detected!("vector")`.

### Safe architecture intrinsics in target-feature functions (1.87.0)

Most `std::arch` intrinsics whose only safety requirement is a CPU feature can now be called safely from functions that enable that feature. Existing `unsafe` blocks around those calls can trigger `unused_unsafe`.

### Stable LoongArch target features (1.89.0)

LoongArch code can enable `f`, `d`, `frecipe`, `lasx`, `lbt`, `lsx`, and `lvz` with `#[target_feature]` on stable Rust.

### Stable x86 target features (1.91.0)

On x86, stable Rust accepts `sse4a` and `tbm` in `#[target_feature]`.

### Stable x86 target features and intrinsics (1.89.0)

On x86, stable Rust accepts AVX-512 features such as `avx512bw` in `#[target_feature]`, along with `kl`, `widekl`, `sha512`, `sm3`, and `sm4`. AVX-512, SHA-512, SM3, and SM4 intrinsics are available on stable.

### Warnings for ABI-sensitive target features (1.84.0)

`rustc` now warns when `-Ctarget-feature` toggles a feature in a way that can cause an ABI mismatch.

## Inline assembly templates, labels, and registers

### Conditional assembly templates and operands (1.93.0)

Put `#[cfg(...)]` directly on a template string or operand in `asm!`, `global_asm!`, or `naked_asm!`. Guard both an operand and any template strings that require it.

```rust
#[cfg(any(target_arch = "x86", target_arch = "x86_64"))]
fn conditional_nop() {
    unsafe {
        core::arch::asm!(
            "nop",
            #[cfg(target_feature = "sse2")]
            "mov eax, {value}",
            #[cfg(target_feature = "sse2")]
            value = const 123,
            out("eax") _,
        );
    }
}
```

### Inline assembly can jump to Rust blocks (1.87.0)

An `asm!` operand written as `label { ... }` is a jump target whose block evaluates to `()` or `!`. A block that returns resumes execution after `asm!`. Combining label and output operands still requires nightly.

```rust
#[cfg(target_arch = "x86_64")]
fn jump_to_rust() {
    unsafe { std::arch::asm!("jmp {}", label { println!("jumped"); }); }
}
```

### Inline assembly on PowerPC (1.95.0)

Stable Rust now supports inline assembly on PowerPC and PowerPC64.

### Inline assembly on s390x and Arm64EC (1.84.0)

`asm!` is now stable on s390x and Arm64EC.

### s390x assembly vector registers (1.96.0)

Inline assembly can now use vector registers on s390x.

### Stable assembly on LoongArch32 (1.91.0)

LoongArch32 targets now support inline assembly with `asm!` on stable Rust.

## Atomic alignment predicates

### Atomic types with primitive alignment (1.97.0)

Use the stable `target_has_atomic_primitive_alignment` predicate when code needs an atomic type with the same alignment as its corresponding primitive.

```rust
const SAME_ALIGNMENT: bool = cfg!(target_has_atomic_primitive_alignment = "64");
```
