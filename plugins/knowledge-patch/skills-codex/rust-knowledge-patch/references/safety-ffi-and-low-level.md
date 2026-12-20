# Safety, FFI, and Low-Level Programming

## Raw pointers, references, and pinning

### Raw trait-object pointer upcasts
Version boundary: Added in 1.86.0

A raw pointer such as `*const dyn Sub` can now coerce to `*const dyn Super` when `Super` is a supertrait of `Sub`. Passing a raw trait-object pointer with an invalid vtable to safe code may cause undefined behavior, so code should avoid constructing such pointers even temporarily while their validity remains undecided.

Source: <https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/>

### Debug assertions on null pointer access
Version boundary: Added in 1.86.0

With debug assertions enabled, nonzero-sized reads and writes through a null pointer and reborrows of a null pointer into a reference now panic without unwinding. These checks require debug assertions in the code performing the operation and must not be relied on for soundness.

Source: <https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/>

### Pointer metadata in debug output
Version boundary: Changed in 1.87.0

The `Debug` implementation for raw pointers prints metadata when present. For example, formatting a raw slice pointer with `{:?}` now includes the slice length.

Source: <https://releases.rs/docs/1.87.0/>

### Raw trait-object casts that add auto traits
Version boundary: Changed in 1.87.0

Casts that trigger `ptr_cast_add_auto_to_object` now produce a hard error. For example, casting `*const dyn Trait` to `*const (dyn Trait + Send)` fails if `Trait` does not imply `Send`.

Source: <https://releases.rs/docs/1.87.0/>

### Implicit references through raw pointers
Version boundary: Added in 1.88.0

The `dangerous_implicit_autorefs` lint warns by default when dereferencing a raw pointer implicitly creates a reference. It is scheduled to become deny-by-default in the next Rust release.

Source: <https://releases.rs/docs/1.88.0/>

### Returning raw pointers to locals
Version boundary: Added in 1.91.0

The warn-by-default `dangling_pointers_from_locals` lint flags returns of raw pointers to locals that will be dropped when the function returns, as in `fn f() -> *const u8 { let x = 0; &x }`.

Source: <https://blog.rust-lang.org/2025/10/30/Rust-1.91.0/>

### Raw pointers to union fields in safe code
Version boundary: Changed in 1.92.0

Safe code can form a raw pointer to a union field with `&raw const` or `&raw mut`. Dereferencing the resulting pointer still requires `unsafe`.

```rust
union Word {
    bits: u32,
}

fn bits_ptr(word: &mut Word) -> *mut u32 {
    &raw mut word.bits
}
```

Source: <https://releases.rs/docs/1.92.0/>

### Temporary lifetimes in `pin!` and formatting macros
Version boundary: Changed in 1.92.0

Rustc no longer applies temporary lifetime extension to the arguments of `pin!` and formatting macro invocations that are themselves outside a lifetime-extending position.

Source: <https://releases.rs/docs/1.92.0/>

### Downstream `DerefMut` implementations for `Pin`
Version boundary: Changed in 1.92.0

A downstream crate can no longer implement `DerefMut` for `Pin<LocalType>`, even when it defines `LocalType`.

Source: <https://releases.rs/docs/1.92.0/>

### Unsizing coercions into `Pin<P>`
Version boundary: Changed in 1.96.0

An unsizing coercion to `Pin<P>` now requires the destination pointer type `P` to implement `Deref`.

Source: <https://releases.rs/docs/1.96.0/>

### Deref coercions in `pin!`
Version boundary: Changed in 1.97.0

`pin!` no longer allows deref coercions on its argument. With `x: &mut T`, `pin!(x)` produces `Pin<&mut &mut T>`, including in contexts that previously coerced it to `Pin<&mut T>`.

Source: <https://releases.rs/docs/1.97.0/>

### Trait object vtable generation
Version boundary: Changed in 1.98.1

In Rust 1.98.0, `rustc` could generate a trait object vtable with a null pointer where a function pointer should be. Rust 1.98.1 fixes the miscompilation, which caused undefined behavior and could lead to segmentation faults.

Source: <https://blog.rust-lang.org/2026/09/03/Rust-1.98.1/>

## C interop, calling conventions, and unwinding

### Drop glue during unwinding in extern C functions
Version boundary: Changed in 1.84.0

When unwinding inside an `extern "C"` function, Rust now runs drop glue, so destructors can run during cleanup.

Source: <https://releases.rs/docs/1.84.0/#language>

### Unsupported calling conventions are hard errors
Version boundary: Changed in 1.84.0

Declaring a function with a calling convention unsupported on the current target now produces a hard error.

Source: <https://releases.rs/docs/1.84.0/#compiler>

### Platform C char signedness
Version boundary: Changed in 1.85.0

`core::ffi::c_char` switches between `i8` and `u8` on many Tier 2 and Tier 3 targets, mostly embedded Arm and RISC-V, to better match the platform's C `char`. The `libc` crate matches the change as of 0.2.169.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### C string conversion errors
Version boundary: Changed in 1.86.0

`CStr::from_bytes_with_nul` now uses an enum for `FromBytesWithNulError`, so callers can match on the reason the conversion failed.

Source: <https://releases.rs/docs/1.86.0/>

### `Copy` for `FromBytesUntilNulError`
Version boundary: Added in 1.97.0

`std::ffi::FromBytesUntilNulError` now implements `Copy`, so passing the error by value leaves it available for reuse.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### WebAssembly C ABI compatibility error
Version boundary: Changed in 1.86.0

The `wasm_c_abi` future-compatibility warning is now a hard error. Users of `wasm-bindgen` should upgrade to at least 0.2.89 to avoid a compilation failure.

Source: <https://releases.rs/docs/1.86.0/>

### Vector types in non-Rust ABIs
Version boundary: Changed in 1.88.0

Using a vector type with a non-Rust ABI is now a hard error if the required target feature is missing.

Source: <https://releases.rs/docs/1.88.0/>

### 128-bit integers in C function signatures
Version boundary: Changed in 1.89.0

`i128` and `u128` can now appear in `extern "C"` functions without triggering `improper_ctypes_definitions`. The Rust types match the layout and ABI of C's `__int128` and `unsigned __int128` where available, but platforms without those types may have no C equivalent, and `_BitInt(128)` may use a different ABI, as on x86-64.

Source: <https://blog.rust-lang.org/2025/08/07/Rust-1.89.0/>

### Unsupported ABIs in function pointer types
Version boundary: Changed in 1.90.0

Rustc now rejects unsupported ABIs in all positions, including function pointer types used in trait impls. For example, a trait impl for `extern "stdcall" fn()` is rejected on `aarch64-unknown-linux-gnu`.

Source: <https://releases.rs/docs/1.90.0/>

### C-style variadics for additional ABIs
Version boundary: Added in 1.91.0

Stable Rust can declare C-style variadic functions in `extern` blocks for `sysv64`, `win64`, `efiapi`, and `aapcs`. Stabilization covers declarations only.

```rust
unsafe extern "win64" {
    fn log_values(count: std::ffi::c_int, ...);
}
```

Source: <https://releases.rs/docs/1.91.0/>

### C-style variadic declarations with the system ABI
Version boundary: Added in 1.93.0

Stable Rust now accepts C-style variadic declarations in `extern "system"` blocks.

```rust
unsafe extern "system" {
    fn log_values(count: std::ffi::c_int, ...);
}
```

Source: <https://releases.rs/docs/1.93.0/>

### Discriminant range for C enums
Version boundary: Added in 1.93.0

A `#[repr(C)]` enum whose discriminant values do not fit in either `c_int` or `c_uint` now triggers a future-compatibility warning.

Source: <https://releases.rs/docs/1.93.0/>

### AVR `c_double` width
Version boundary: Changed in 1.96.0

On AVR targets, `c_double` is now `f32`, matching the default 32-bit C `double` ABI.

Source: <https://releases.rs/docs/1.96.0/>

### C `void` return types
Version boundary: Added in 1.98.0

The warn-by-default `c_void_returns` lint flags use of `core::ffi::c_void` as a return type.

Source: <https://releases.rs/docs/1.98.0/>

## Representation, symbols, and runtime linkage

### Conflicting symbol attributes are linted
Version boundary: Added in 1.85.0

Rustc lints items that combine `no_mangle` and `export_name`.

Source: <https://releases.rs/docs/1.85.0/#language>

### 128-bit enum representations
Version boundary: Added in 1.89.0

Enums can use `#[repr(i128)]` or `#[repr(u128)]` on stable Rust, as in `#[repr(u128)] enum Tag { Large = 1u128 << 64 }`.

Source: <https://releases.rs/docs/1.89.0/>

### Caller tracking on unmangled functions
Version boundary: Changed in 1.92.0

A function can combine `#[track_caller]` and `#[no_mangle]`. Every declaration of the function must also specify `#[track_caller]`.

```rust
#[track_caller]
#[unsafe(no_mangle)]
pub fn tracked() {}
```

Source: <https://releases.rs/docs/1.92.0/>

### Ignored C-layout fields in transparent types
Version boundary: Added in 1.93.0

Rustc now emits a future-compatibility warning when it would ignore a `repr(C)` field in a `repr(transparent)` type.

Source: <https://releases.rs/docs/1.93.0/>

### Code generation attributes on bodyless trait methods
Version boundary: Added in 1.94.0

Code generation attributes on trait methods without a body now trigger a future-compatibility warning. These attributes currently have no effect in that position.

Source: <https://releases.rs/docs/1.94.0/>

### Precedence of repeated symbol attributes
Version boundary: Changed in 1.96.0

When `export_name`, `link_name`, or `link_section` is repeated on an item, the first occurrence of that attribute takes precedence.

Source: <https://releases.rs/docs/1.96.0/>

### Empty export names
Version boundary: Changed in 1.97.0

Rustc now rejects an empty string in an `export_name` attribute.

Source: <https://releases.rs/docs/1.97.0/>

### Definitions of runtime symbols
Version boundary: Added in 1.98.0

`invalid_runtime_symbol_definitions` is deny-by-default and `suspicious_runtime_symbol_definitions` is warn-by-default. They currently target definitions of `core` runtime symbols such as `memcmp`, `memset`, and `strlen`.

Source: <https://releases.rs/docs/1.98.0/>

### Field layout in `repr(transparent)` types
Version boundary: Changed in 1.98.0

A field's layout can no longer count as trivial for `#[repr(transparent)]` if the field's type is `#[repr(C)]`, has private fields, or is `#[non_exhaustive]`.

Source: <https://releases.rs/docs/1.98.0/>

## Inline assembly and target intrinsics

### Warnings for ABI-sensitive target features
Version boundary: Added in 1.84.0

Rustc warns when `-Ctarget-feature` toggles a feature that can cause an unsound ABI mismatch.

Source: <https://releases.rs/docs/1.84.0/#language>

### Inline assembly on s390x and Arm64EC
Version boundary: Added in 1.84.0

Inline assembly is now stable on s390x and Arm64EC.

Source: <https://releases.rs/docs/1.84.0/#language>

### Declarations in legacy std::arch calls
Version boundary: Changed in 1.84.0

Legacy syntax for calling `std::arch` functions no longer permits declaring items or bodies such as closures, inline consts, or async blocks.

Source: <https://releases.rs/docs/1.84.0/#compatibility-notes>

### Safe functions with target features
Version boundary: Added in 1.86.0

A function marked `#[target_feature]` can now be declared safe. A safe call or coercion to a function pointer requires a caller marked with the requisite target features, and the function cannot satisfy an `Fn`, `FnMut`, or `FnOnce` bound. At other call sites an `unsafe` call requires the caller to ensure the feature is available.

```rust
#[target_feature(enable = "avx2")]
fn requires_avx2() {}

#[target_feature(enable = "avx2")]
fn also_requires_avx2() {
    requires_avx2();
}
```

Source: <https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/>

### Rust blocks as inline assembly jump targets
Version boundary: Added in 1.87.0

An `asm!` operand written as `label { ... }` lets assembly jump to a Rust block of type `()` or `!`, and execution continues after `asm!` if the block returns. Combining labels with output operands in the same invocation remains unstable.

```rust
// x86 and x86_64
fn main() {
    unsafe {
        core::arch::asm!("jmp {}", label { println!("jumped"); });
    }
}
```

Source: <https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/>

### Safe calls to architecture intrinsics
Version boundary: Changed in 1.87.0

Most `std::arch` intrinsics whose only safety requirement is an enabled target feature can now be called from safe code with the requisite features enabled. For example, an AVX2-enabled function can call `_mm256_add_epi32` without an `unsafe` block.

Source: <https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/>

### LoongArch32 inline assembly
Version boundary: Added in 1.91.0

Stable Rust now supports inline assembly on LoongArch32.

Source: <https://releases.rs/docs/1.91.0/>

### Conditional assembly templates and operands
Version boundary: Added in 1.93.0

Use `#[cfg(...)]` on individual template strings and operands in `asm!`, `global_asm!`, or `naked_asm!`.

```rust
#[cfg(any(target_arch = "x86", target_arch = "x86_64"))]
fn example() {
    unsafe {
        core::arch::asm!(
            "nop",
            #[cfg(target_feature = "sse2")]
            "mov eax, {value}",
            #[cfg(target_feature = "sse2")]
            value = const 123,
            #[cfg(target_feature = "sse2")]
            out("eax") _,
        );
    }
}
```

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Half-precision SIMD intrinsics
Version boundary: Added in 1.94.0

Rust stabilized x86 `avx512fp16` and AArch64 NEON fp16 intrinsics that do not depend directly on the unstable `f16` type.

Source: <https://blog.rust-lang.org/2026/03/05/Rust-1.94.0/>

### Inline assembly on PowerPC
Version boundary: Added in 1.95.0

Stable Rust now supports inline assembly on PowerPC and PowerPC64.

Source: <https://releases.rs/docs/1.95.0/>

## Memory, initialization, and allocation

### Thread-local state in global allocators
Version boundary: Changed in 1.93.0

A Rust global allocator can now use `std::thread_local!` and `std::thread::current()` without those APIs re-entering the global allocator.

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Slice-wide initialization with MaybeUninit
Version boundary: Added in 1.93.0

A `[MaybeUninit<T>]` slice now supports `write_copy_of_slice` and `write_clone_of_slice` to initialize its elements and return an initialized mutable slice. The slice methods `assume_init_ref`, `assume_init_mut`, and `assume_init_drop` require every element to be initialized.

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Conversions for arrays of `MaybeUninit`
Version boundary: Added in 1.95.0

`From` converts in either direction between `MaybeUninit<[T; N]>` and `[MaybeUninit<T>; N]`. The outer `MaybeUninit` also implements `AsRef` and `AsMut` for both the array `[MaybeUninit<T>; N]` and the slice `[MaybeUninit<T>]`.

Source: <https://blog.rust-lang.org/2026/04/16/Rust-1.95.0/>

### Moving a `ManuallyDrop` after dropping its `Box`
Version boundary: Changed in 1.98.0

After `ManuallyDrop::drop(&mut value)` drops the box in a `ManuallyDrop<Box<T>>`, moving the wrapper is guaranteed to have defined behavior. The compiler fix landed in 1.96.0, and 1.98.0 documents the guarantee.

Source: <https://blog.rust-lang.org/2026/08/20/Rust-1.98.0/>

### Mutable views of atomic storage
Version boundary: Added in 1.98.0

`from_mut` and `from_mut_slice` let supported atomic types borrow ordinary mutable values and slices as atomics. `get_mut_slice` gives a mutable view of the underlying values from a mutable slice of atomics.

Source: <https://releases.rs/docs/1.98.0/>

### Custom allocators for `Box` and `Vec`
Version boundary: Added in 1.100.0

The core `std::alloc::Allocator` API is stable, including the `Global` and `System` implementations. `Box::new_in`, `Vec::new_in`, and `Vec::with_capacity_in` let you choose the allocator for these types.

```rust
use std::alloc::System;

fn boxed() -> Box<u32, System> {
    Box::new_in(42, System)
}
```

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Scope cleanup with `DropGuard`
Version boundary: Added in 1.100.0

`core::mem::DropGuard::new(value, cleanup)` gives access to the value through `Deref` and `DerefMut`. Dropping the guard passes the value to the cleanup closure, including on early return and panic unwinding. The associated function `DropGuard::dismiss(guard)` returns the value without running the closure.

```rust
use core::mem::DropGuard;

fn push_all(out: &mut Vec<u32>, items: &[Option<u32>]) -> Option<()> {
    let len = out.len();
    let mut out = DropGuard::new(out, move |out| out.truncate(len));
    for &item in items {
        out.push(item?);
    }
    DropGuard::dismiss(out);
    Some(())
}
```

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Constructing zero-sized values with `conjure_zst`
Version boundary: Added in 1.100.0

`core::mem::conjure_zst` is an unsafe constructor for inhabited zero-sized types. The caller must ensure the value is safe to create, including any invariant that the type represents, such as a token proving a lock is held.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

## Constants and statics

### Constants referencing mutable or external memory
Version boundary: Changed in 1.90.0

A constant's final value can contain references to mutable or external memory. Rustc rejects such constants when used as patterns.

Source: <https://releases.rs/docs/1.90.0/>

### Static initializer writes
Version boundary: Changed in 1.90.0

Const evaluation now reports an error if a static's initializer writes to that same static.

Source: <https://releases.rs/docs/1.90.0/>

### Copying pointers byte by byte in const code
Version boundary: Changed in 1.93.0

Const evaluation now supports copying a pointer one byte at a time.

Source: <https://releases.rs/docs/1.93.0/>

### Constants with mutable references to statics
Version boundary: Changed in 1.93.0

Rustc now accepts `const` items that contain mutable references to statics. Those references still have to satisfy the safety requirements of `&mut`.

Source: <https://releases.rs/docs/1.93.0/>

### Implicit promotion of expressions with const blocks
Version boundary: Changed in 1.95.0

Expressions involving fallible operations lose implicit constant promotion when eligibility depends on the result of a `const { ... }` block.

Source: <https://releases.rs/docs/1.95.0/>

### `uninhabited_static` lint defaults
Version boundary: Changed in 1.96.0

`uninhabited_static` is now deny-by-default and is also reported in dependencies.

Source: <https://releases.rs/docs/1.96.0/>
