# Standard Library

## Const library operations

### Layout, memory, and collection operations in const code
Version boundary: Changed in 1.85.0

Const code can now use `Layout::{for_value, array, align_to, pad_to_align, extend}`, `mem::{size_of_val, align_of_val, swap}`, `ptr::swap`, `NonNull::new`, and `MaybeUninit::write`. It can also construct hash maps and sets with `HashMap::with_hasher` or `HashSet::with_hasher`, using a hasher builder such as `BuildHasherDefault::new()`.

Source: <https://releases.rs/docs/1.85.0/#stabilized-apis>

### More floating-point methods work in const contexts
Version boundary: Changed in 1.85.0

Const code can now use `recip`, `to_degrees`, `to_radians`, `max`, `min`, `clamp`, `abs`, `signum`, and `copysign` on `f32` and `f64`.

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#stabilized-apis>

### String splitting in const contexts
Version boundary: Changed in 1.86.0

Const code can now use `str::is_char_boundary`, `split_at`, `split_at_checked`, `split_at_mut`, and `split_at_mut_checked`, as in `const PARTS: (&str, &str) = "left/right".split_at(4);`.

Source: <https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/>

### Slice copying and flattening in const code
Version boundary: Changed in 1.87.0

Const code can now use `<[T]>::copy_from_slice` and call `as_flattened` or `as_flattened_mut` on a slice of arrays.

Source: <https://releases.rs/docs/1.87.0/>

### Cell and pointer operations in const code
Version boundary: Changed in 1.88.0

Const code can now use `Cell::{replace, get, get_mut, from_mut, as_slice_of_cells}`, `NonNull::replace`, `<*mut T>::replace`, and `std::ptr::swap_nonoverlapping`.

Source: <https://releases.rs/docs/1.88.0/>

### Slice reversal and floating-point rounding in const code
Version boundary: Changed in 1.90.0

Const code can now use `<[T]>::reverse` and the `floor`, `ceil`, `trunc`, `fract`, `round`, and `round_ties_even` methods on `f32` and `f64`.

Source: <https://releases.rs/docs/1.90.0/>

### Slice rotation in const code
Version boundary: Changed in 1.92.0

Slice methods `rotate_left` and `rotate_right` can now run in const contexts.

Source: <https://releases.rs/docs/1.92.0/>

### Fused multiply-add in constants
Version boundary: Changed in 1.94.0

Both `f32::mul_add` and `f64::mul_add` can now run in const contexts, as in `const Y: f64 = 2.0_f64.mul_add(3.0, 4.0);`.

Source: <https://blog.rust-lang.org/2026/03/05/Rust-1.94.0/>

### Control characters in const code
Version boundary: Changed in 1.97.0

`char::is_control` can now run in const contexts, as in `const TAB_IS_CONTROL: bool = '\t'.is_control();`.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

## Collections, strings, and slices

### Collecting and extending tuples of collections
Version boundary: Changed in 1.85.0

`FromIterator` and `Extend` now support tuples of collections with one through twelve elements. Each field of an input tuple goes into the corresponding collection.

```rust
fn main() {
    let columns: (Vec<_>, Vec<_>, Vec<_>) = std::iter::once((1, 2, 3)).collect();
    assert_eq!(columns, (vec![1], vec![2], vec![3]));
}
```

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#fromiterator-and-extend-for-tuples>

### Allocation size requested by Vec::with_capacity
Version boundary: Changed in 1.87.0

When `Vec::with_capacity(n)` allocates, it is guaranteed to request space for exactly `n` elements. The value reported by `Vec::capacity()` can still differ from `n`.

Source: <https://releases.rs/docs/1.87.0/>

### B-tree key identity during append
Version boundary: Changed in 1.93.0

When two keys compare equal, `BTreeMap::append` now retains the key already in the destination map and takes the value from the appended map.

Source: <https://releases.rs/docs/1.93.0/>

### Exact-length array views of slices
Version boundary: Added in 1.93.0

`as_array::<N>()` and `as_mut_array::<N>()` give an array view when the slice length is exactly `N` and return `None` otherwise. The methods are also available on `*const [T]` and `*mut [T]`, respectively, and return raw array pointers in those cases.

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Index ranges for borrowed substrings and subslices
Version boundary: Added in 1.98.0

Use `text.substr_range(part)` to get the byte range of an existing substring in `text`, or `slice.subslice_range(part)` to get the element range of an existing subslice in `slice`.

Source: <https://releases.rs/docs/1.98.0/>

### Comparing vectors and slices with `Cow` slices
Version boundary: Added in 1.100.0

`Vec<T, A>`, `&[T]`, and `&mut [T]` now implement `PartialEq<Cow<'_, [U]>>` for direct comparison with a `Cow` slice on the right-hand side.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

## Iterators, ranges, and comparison

### Default value of a fused iterator
Version boundary: Changed in 1.90.0

`Default` for `core::iter::Fuse<I>` now wraps `I::default()`. The fused iterator can yield items if the default underlying iterator does.

Source: <https://releases.rs/docs/1.90.0/>

### Terminal operations on `repeat`
Version boundary: Changed in 1.92.0

`last()` and `count()` now panic on iterators from `std::iter::repeat`.

Source: <https://releases.rs/docs/1.92.0/>

### Unwind safety of vector iterators
Version boundary: Changed in 1.93.0

`std::vec::IntoIter<T>` no longer requires `T: RefUnwindSafe` to implement `UnwindSafe`.

Source: <https://releases.rs/docs/1.93.0/>

### Deprecation of `Eq::assert_receiver_is_total_eq`
Version boundary: Deprecated in 1.95.0

Providing a manual implementation of `Eq::assert_receiver_is_total_eq` now triggers a future-compatibility warning.

Source: <https://releases.rs/docs/1.95.0/>

### Copyable ranges in `core::range`
Version boundary: Added in 1.96.0

The new `Range`, `RangeFrom`, `RangeInclusive`, and `RangeToInclusive` can be `Copy` when their bounds are `Copy`. They use `IntoIterator` to produce separate iterators, and `RangeInclusive` exposes its bounds as public fields.

Range expressions such as `0..2` still produce `core::ops` types. An `impl RangeBounds<T>` parameter can accept either family.

```rust
use core::range::Range;

fn main() {
    let span = Range { start: 0_usize, end: 2 };
    let copy = span;
    assert_eq!(&"rust"[span], &"rust"[copy]);
}
```

Source: <https://blog.rust-lang.org/2026/05/28/Rust-1.96.0/>

### Iterating over `NonZero` ranges
Version boundary: Added in 1.96.0

Ranges of `NonZero` integers can now be iterated directly, yielding `NonZero` items.

Source: <https://releases.rs/docs/1.96.0/>

### Default construction for `RepeatN`
Version boundary: Added in 1.97.0

`std::iter::RepeatN<T>` now implements `Default`, so a struct with a `RepeatN` field can derive `Default`.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### Legacy range types
Version boundary: Added in 1.98.0

`std::range::legacy` names the legacy range types alongside the new `std::range` types. The release also documents that `RangeInclusive::from(legacy::RangeInclusive)` can panic.

Source: <https://releases.rs/docs/1.98.0/>

## Integers, floating-point operations, and formatting

### Formatting width and precision limits
Version boundary: Changed in 1.87.0

Formatting width and precision are now limited to 16 bits on all targets.

Source: <https://releases.rs/docs/1.87.0/>

### Set-bit queries on integers
Version boundary: Added in 1.97.0

Integer primitives and `NonZero` integers have `highest_one` and `lowest_one` to locate a set bit, and `isolate_highest_one` and `isolate_lowest_one` to retain only that bit. Unsigned primitives and their `NonZero` types also have `bit_width`.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### Algebraic floating-point operations
Version boundary: Added in 1.98.0

On `f32` and `f64`, `algebraic_add`, `algebraic_sub`, `algebraic_mul`, `algebraic_div`, and `algebraic_rem` let the compiler apply real-number algebraic identities even where they can change the result of ordinary floating-point evaluation. For example, `a.algebraic_add(b).algebraic_add(c)` can be regrouped as `a + (b + c)`. The results can vary with the optimizations chosen, and the operations always have defined behavior.

Source: <https://blog.rust-lang.org/2026/08/20/Rust-1.98.0/>

### Decimal formatting into an integer buffer
Version boundary: Added in 1.98.0

Every primitive integer can write its decimal representation into a `core::fmt::NumBuffer` for that type. The returned `&str` borrows the buffer.

```rust
fn decimal(n: i32, buf: &mut core::fmt::NumBuffer<i32>) -> &str {
    n.format_into(buf)
}
```

Source: <https://blog.rust-lang.org/2026/08/20/Rust-1.98.0/>

## Allocation, cleanup, and panic information

### Thread-local state in global allocators
Version boundary: Changed in 1.93.0

A Rust global allocator can now use `std::thread_local!` and `std::thread::current()` without those APIs re-entering the global allocator.

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Panic source locations
Version boundary: Changed in 1.98.0

The location returned by `PanicInfo::location()` or `PanicHookInfo::location()` is now a reference to `Location<'static>`. The lifetime of the outer reference is still tied to the borrow of the panic information.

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

## Files, streams, and processes

### Read-only file removal on Windows
Version boundary: Changed in 1.86.0

On recent versions of Windows, `std::fs::remove_file` now removes read-only files.

Source: <https://releases.rs/docs/1.86.0/>

### Merging child output with an anonymous pipe
Version boundary: Added in 1.87.0

Create a reader and writer with `std::io::pipe()?` and route both child streams to the same pipe with `.stdout(writer.try_clone()?).stderr(writer)`. Drain the reader before waiting for the child so a full pipe cannot block it from exiting.

Source: <https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/>

### Seeking through a limited reader
Version boundary: Added in 1.89.0

`std::io::Take` now implements `Seek` for a seekable reader, so code can seek on the reader returned by `Read::take`.

Source: <https://releases.rs/docs/1.89.0/>

### SIGPIPE on UnixStream writes
Version boundary: Changed in 1.90.0

`UnixStream` now uses `MSG_NOSIGNAL` to suppress `SIGPIPE` on writes. Programs that relied on the signal to terminate should exit when a socket write returns an error.

Source: <https://releases.rs/docs/1.90.0/>

### Sending files between threads on UEFI
Version boundary: Added in 1.97.0

`std::fs::File` now implements `Send` on UEFI.

Source: <https://releases.rs/docs/1.97.0/>

### Windows socket writes after write shutdown
Version boundary: Changed in 1.97.0

On Windows, writing to a socket after shutting down its write side now returns `io::ErrorKind::BrokenPipe`. This replaces the previous `Other` error kind for `WSAESHUTDOWN`.

Source: <https://releases.rs/docs/1.97.0/>

### File locking on Solaris
Version boundary: Changed in 1.98.0

`std::fs::File::lock` now reports that the operation is unsupported on Solaris.

Source: <https://releases.rs/docs/1.98.0/>

## Environment, threads, and time

### Windows home-directory lookup ignores HOME
Version boundary: Changed in 1.85.0

On Windows, `std::env::home_dir()` now ignores `HOME`. The function is still deprecated in this release.

Source: <https://releases.rs/docs/1.85.0/#libraries>

### Home-directory lookup is no longer deprecated
Version boundary: Changed in 1.87.0

`std::env::home_dir()` is no longer deprecated.

Source: <https://releases.rs/docs/1.87.0/>

### Empty HOME on Unix
Version boundary: Changed in 1.90.0

On Unix, `std::env::home_dir()` now uses its fallback when `HOME` is set to an empty string.

Source: <https://releases.rs/docs/1.90.0/>

### Thread stack size errors
Version boundary: Changed in 1.91.0

`std::thread` now returns an error when setting the thread stack size fails. This failure previously panicked inside the standard library.

Source: <https://releases.rs/docs/1.91.0/>

### Checked system-time subtraction on Windows
Version boundary: Changed in 1.94.0

On Windows, checked subtraction from a `std::time::SystemTime` returns `None` if the resulting time would precede the Windows epoch of January 1, 1601.

Source: <https://releases.rs/docs/1.94.0/>
