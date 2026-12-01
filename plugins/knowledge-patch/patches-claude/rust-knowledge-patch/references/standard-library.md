# Standard Library

[Skill index](../SKILL.md)

## Collections, slices, iterators, and ranges

### Array views of slices and raw slice pointers (1.93.0)

`as_array::<N>()` and `as_mut_array::<N>()` return `Some` when the slice has exactly `N` elements. The corresponding raw slice pointer methods return raw array pointers and check the length stored in the pointer metadata.

```rust
let slice: &[u8] = &[1, 2];
let array: Option<&[u8; 2]> = slice.as_array();
assert_eq!(array, Some(&[1, 2]));
```

### B-tree append retains the destination key (1.93.0)

When equal keys collide in `BTreeMap::append`, the destination keeps its key and takes the source's value. `BTreeSet::append` likewise keeps the destination element when two elements compare equal.

### Collecting and extending tuples of collections (1.85.0-guide)

`FromIterator` and `Extend` now work for tuples of one through twelve collections. Each collection receives the corresponding field of every input tuple.

```rust
use std::collections::VecDeque;

let columns: (Vec<_>, VecDeque<_>, Vec<_>) = [(1, 'a', true)].into_iter().collect();
assert_eq!(columns.2, vec![true]);
```

### Conditional removal from a deque (1.93.0)

`VecDeque::pop_front_if` and `pop_back_if` pass the end element to a predicate by mutable reference and remove it only when the predicate returns true. An empty deque returns `None`.

### Conditionally consuming and mapping a peeked item (1.94.0)

`Peekable::next_if_map` consumes the item when the closure returns `Ok(mapped)` and buffers the item returned in `Err(item)` for the next read. `next_if_map_mut` passes the item by mutable reference and leaves it buffered when the closure returns `None`.

### Copyable ranges with separate iterators (1.96.0)

`core::range` adds `Range`, `RangeFrom`, and `RangeToInclusive` with separate `RangeIter`, `RangeFromIter`, and `RangeToInclusiveIter` types. Construct the new bounds explicitly and accept `impl core::ops::RangeBounds<usize>` in slice APIs that should also take range literals, which still produce `core::ops` types.

```rust
use core::range::Range;

fn main() {
    let span = Range { start: 0usize, end: 2 };
    assert_eq!(&"rust"[span], "ru");
    assert_eq!(span.into_iter().count(), 2);
}
```

### Counting or taking the last item of an infinite repeat (1.92.0)

Calling `count()` or `last()` directly on a `std::iter::repeat(value)` iterator now panics. Limit it with `.take(n)` to use either operation on a finite sequence.

### Default construction for `RepeatN` (1.97.0-update-2)

`std::iter::RepeatN` now implements `Default`, so structs containing the iterator can derive `Default`.

### Default fused iterators use their inner default (1.90.0)

`Fuse::<I>::default()` now wraps `I::default()`, which can yield items if the default inner iterator does.

### Direct comparisons with `Cow` slices (2026-11-rust-release-notes)

`Vec<T, A>`, `&[T]`, and `&mut [T]` can appear on the left of `==` with `Cow<'_, [U]>` on the right.

### Disjoint mutable slice access accepts inclusive ranges (1.86.0)

Pass an array of disjoint inclusive ranges to `get_disjoint_mut` to borrow several subslices at once.

```rust
let mut values = [1, 2, 3];
let [first, rest] = values.get_disjoint_mut([0..=0, 1..=2]).unwrap();
first[0] = rest[0];
```

### Exact allocation requests from `Vec::with_capacity` (1.87.0)

When an allocation is needed, `Vec::with_capacity(n)` requests space for exactly `n` elements. The allocator can provide more space, so `capacity()` can still report a larger value.

### Extracting entries from B-trees (1.91.0)

`BTreeMap::extract_if(range, predicate)` and `BTreeSet::extract_if(range, predicate)` lazily remove and yield matching entries within a range. The map predicate receives a shared key and a mutable value, and the set predicate receives a shared element.

### Finding a slice element's index (1.94.0)

Use `element_offset` with a reference to an element of the slice. For `let values = [10, 20, 30];`, `values.element_offset(&values[1])` returns `Some(1)`.

### Finding the range of a borrowed view (1.98.0)

`str::substr_range` returns the byte range of a substring within its parent string, and `[T]::subslice_range` returns the element range within its parent slice. They take an existing view and return `Option<Range<usize>>`.

### Fixed-size slice windows (1.94.0)

`slice.array_windows()` yields overlapping `&[T; N]` windows. A closure's array pattern can supply the const length.

```rust
let increasing = [1, 2, 4].array_windows().all(|[a, b]| a < b);
assert!(increasing);
```

### Inclusive range types in `core::range` (1.95.0)

`core::range::RangeInclusive` and its separate iterator type `core::range::RangeInclusiveIter` are stable.

### Inserting and keeping a B-tree entry handle (1.92.0)

Call `.insert_entry(value)` on a `btree_map::Entry` to insert or replace the value and get its `OccupiedEntry`. The same method on a `VacantEntry` inserts the value and returns the occupied entry.

### Legacy range types (1.98.0)

`std::range::legacy` provides names for the original range types used by range literals. Converting an exhausted legacy inclusive range with `std::range::RangeInclusive::from` can panic, so convert it before iteration when you need the original bounds.

### Owned slices from mutable slices (1.84.0)

`Box<[T]>`, `Rc<[T]>`, and `Arc<[T]>` now accept `&mut [T]` directly through `From` when `T: Clone`.

```rust
let mut values = [1_u8, 2];
let owned: Box<[u8]> = Box::from(&mut values[..]);
```

### Ranges over nonzero integers (1.96.0)

Ranges can now iterate over nonzero integer values, such as an inclusive range whose endpoints are both `NonZeroU32`.

### Slice splitting advances the remaining slice (1.87.0)

`split_off` on `&mut &[T]` and `split_off_mut` on `&mut &mut [T]` take a one-sided range, return the selected end, and update the slice binding to the remainder. An out-of-bounds range returns `None`.

```rust
let mut remaining: &[u8] = &[1, 2, 3];
assert_eq!(remaining.split_off(..2), Some(&[1, 2][..]));
assert_eq!(remaining, &[3]);
```

### Trimming optional prefixes and suffixes (2026-11-rust-release-notes)

`str` and slices now offer `trim_prefix` and `trim_suffix`, and `Path` offers `trim_prefix`. These methods return the original borrowed value when the requested prefix or suffix is absent.

### Unwind safety of vector iterators (1.93.0)

`std::vec::IntoIter<T>` can implement `UnwindSafe` for `T: UnwindSafe` even when `T` lacks `RefUnwindSafe`.

## Allocation, uninitialized storage, and cleanup

### Allocating zero-filled storage (1.92.0)

`Box`, `Rc`, and `Arc` now offer `new_zeroed` and `new_zeroed_slice` for zero-filled `MaybeUninit` storage. Call `assume_init` only when the stored bytes are valid for the element type.

```rust
let values = Box::<[u16]>::new_zeroed_slice(2);
let values = unsafe { values.assume_init() };
assert_eq!(&*values, &[0, 0]);
```

### Element views of uninitialized arrays (1.95.0)

`MaybeUninit<[T; N]>` and `[MaybeUninit<T>; N]` convert in both directions via `From`. Use `AsRef` or `AsMut` to borrow the storage as `[MaybeUninit<T>; N]` or a slice of `MaybeUninit<T>` and initialize individual elements in place.

### Initializing slices of `MaybeUninit` (1.93.0)

Use `write_copy_of_slice` or `write_clone_of_slice` on `&mut [MaybeUninit<T>]` to fill it from a same-length slice and get back `&mut [T]`. For slices initialized separately, `assume_init_ref`, `assume_init_mut`, and `assume_init_drop` require every element to be initialized.

```rust
let mut storage = [std::mem::MaybeUninit::<u8>::uninit(); 3];
let initialized = storage.write_copy_of_slice(&[1, 2, 3]);
assert_eq!(&*initialized, &[1, 2, 3]);
```

### Keeping a box allocation after extracting its value (2026-11-rust-release-notes)

`Box::take` returns the inner value and keeps the allocation available for reuse as a `Box<MaybeUninit<T>>`.

### Per-allocation allocators for `Box` and `Vec` (2026-11-rust-release-notes)

`std::alloc::Allocator` is stable, with implementations for `Global`, `System`, and references and smart pointers to allocators. Stable `Box<T, A>` and `Vec<T, A>` APIs include selected `_in` constructors and raw conversions that carry the allocator alongside the pointer.

```rust
use std::alloc::System;

let value = Box::new_in(42, System);
let buffer = Vec::<u8, _>::with_capacity_in(16, System);
```

### Scope cleanup with `DropGuard` (2026-11-rust-release-notes)

`core::mem::DropGuard::new(value, cleanup)` lets code access the value through `Deref` and `DerefMut`, then passes it to the cleanup closure when the guard drops, including on early return or unwinding. `DropGuard::dismiss(guard)` consumes the guard and returns the value while skipping cleanup.

```rust
use std::mem::DropGuard;
use std::num::ParseIntError;

fn extend_parsed(out: &mut Vec<u32>, items: &[&str]) -> Result<(), ParseIntError> {
    let len = out.len();
    let mut out = DropGuard::new(out, move |out| out.truncate(len));
    for item in items {
        out.push(item.parse()?);
    }
    DropGuard::dismiss(out);
    Ok(())
}
```

### Thread-local state in global allocators (1.93.0)

A custom `#[global_allocator]` can now call `std::thread::current()` and use `std::thread_local!`. The standard library routes allocations for these operations through the system allocator. Keep user-supplied initializers free of calls that re-enter the global allocator.

## Numbers, booleans, and characters

### Algebraic floating-point operations (1.98.0)

`f32` and `f64` now offer `algebraic_add`, `algebraic_sub`, `algebraic_mul`, `algebraic_div`, and `algebraic_rem`. Rust may reassociate a chain such as `a.algebraic_add(b).algebraic_add(c)`, so the result can vary with optimization while the operations remain safe for all inputs.

### Carry and borrow operations (1.91.0)

Unsigned `carrying_add` and `borrowing_sub` accept an incoming carry or borrow as a `bool` and return the result and an outgoing `bool`. `carrying_mul` and `carrying_mul_add` return the low and high words of the product plus the supplied carry and, for `carrying_mul_add`, an additional addend.

### Checked integer-to-boolean conversion (1.95.0)

`bool::try_from(n)` accepts integer `0` as `false` and `1` as `true`. Other integer values return an error.

### Checked signed differences (1.91.0)

On unsigned integers, `checked_signed_diff` subtracts the argument and returns the result in the corresponding signed type or `None` on overflow. For example, `3_u32.checked_signed_diff(5)` returns `Some(-2)`.

### Floating-point sign and magnitude methods in `core` (1.84.0)

`f32` and `f64` expose `copysign`, `abs`, and `signum` in `#![no_std]` code.

### Integer parse error kinds are copyable and hashable (1.90.0)

`std::num::IntErrorKind` implements `Copy` and `Hash`, so `*err.kind()` can be used as a hash-map key for a `ParseIntError`.

### Module-level character APIs (1.97.0)

The constants and functions in `std::char` are deprecated. Use the associated items on the primitive `char`, such as `char::MAX` and `char::from_u32(n)`.

### Nonzero characters (1.89.0)

`std::num::NonZero<char>` can represent a Rust character other than NUL.

### Nonzero unsigned midpoints (1.85.0)

Unsigned `NonZero` types such as `NonZeroU32` now support `a.midpoint(b)`, which computes the midpoint without overflow and returns the same nonzero type.

### Set-bit positions and masks (1.97.0)

Integer `highest_one` and `lowest_one` return the zero-based index of the highest or lowest set bit, with `None` for zero. Their `NonZero` counterparts return the index directly. Use `isolate_highest_one` or `isolate_lowest_one` for a mask of the same type, and `bit_width` on unsigned integers and their `NonZero` forms for the number of bits needed to represent the value.

### Subtracting signed offsets from unsigned integers (1.90.0)

Unsigned integers now provide `checked_sub_signed`, `overflowing_sub_signed`, `saturating_sub_signed`, and `wrapping_sub_signed` for subtracting the corresponding signed type. For example, `10_u32.checked_sub_signed(-3_i32)` returns `Some(13)`.

### Unicode 17 character data (1.94.0)

Standard-library Unicode classification and case conversion now use Unicode 17 data.

## C strings and formatting

### Buffered decimal formatting (1.98.0)

Primitive integers can write their decimal representation into a `core::fmt::NumBuffer` for that integer type. `format_into` returns a `&str` borrowed from the buffer.

```rust
use core::fmt::NumBuffer;

fn decimal(value: i64, buffer: &mut NumBuffer<i64>) -> &str {
    value.format_into(buffer)
}
```

### Copyable C string conversion errors (1.97.0-update-2)

`std::ffi::FromBytesUntilNulError` now implements `Copy`, so passing the error by value leaves the original binding usable.

### Direct comparisons of C strings (1.90.0)

`CString` and `Cow<'_, CStr>` can each appear on the left of `==` with a borrowed `&CStr` on the right. They can also compare directly with each other, and an unborrowed `CStr` operand can compare against any of these three right-hand types.

```rust
let owned = std::ffi::CString::new("hello").unwrap();
assert_eq!(owned, c"hello");
```

### Fallible string conversion traits for `CString` (1.84.0)

`CString` implements `FromStr`, and `String` implements `TryFrom<CString>`. Parsing fails for an interior NUL and conversion to `String` fails for invalid UTF-8.

```rust
use std::{convert::TryFrom, ffi::CString};

let c: CString = "hello".parse().unwrap();
let text = String::try_from(c).unwrap();
assert_eq!(text, "hello");
```

### Formatting from a closure (1.93.0)

`std::fmt::from_fn` turns a closure over a formatter into a value that implements both `Display` and `Debug`.

```rust
let count = 3;
let message = std::fmt::from_fn(|f| write!(f, "{count} items"));
assert_eq!(message.to_string(), "3 items");
```

### Formatting widths and precisions have a 16-bit limit (1.87.0)

Keep formatting width and precision values at or below 65,535 on every target.

### Inspecting C string conversion errors (1.86.0)

`CStr::from_bytes_with_nul` now returns an enum on failure. Match on `FromBytesWithNulError` to distinguish an interior NUL from a missing NUL terminator.

## Atomics, cells, lazy values, and locks

### Accessing initialized lazy values (1.94.0)

`LazyCell::get` and `LazyLock::get` return a shared reference in `Some` once initialized, and `None` before initialization. The corresponding `get_mut` functions return a mutable reference when the value is initialized.

### Atomic pointer offsets and tags (1.91.0)

`AtomicPtr::fetch_ptr_add` and `fetch_ptr_sub` apply element offsets, while `fetch_byte_add` and `fetch_byte_sub` apply byte offsets. The `fetch_or`, `fetch_and`, and `fetch_xor` operations modify address bits while preserving provenance, so they can manipulate pointer tags.

### Closure-based atomic updates (1.95.0)

Atomic pointers, booleans, and integers now have `update` for computing a replacement from the current value and `try_update` for returning `None` from the closure to skip the write. Under contention the closure may run more than once.

### Downgrading a write lock (1.92.0)

`RwLockWriteGuard::downgrade(guard)` atomically converts the write guard to a read guard, preventing another writer from acquiring the lock during the transition.

### Mutable access through lazy values (1.89.0)

`LazyCell` and `LazyLock` now implement `DerefMut`, allowing a caller with exclusive access to mutate the initialized value through the wrapper.

### Mutable views of atomic storage (1.98.0)

Use `Atomic<T>::from_mut` or `from_mut_slice` to borrow primitive storage as atomics when their alignments match. `Atomic<T>::get_mut_slice` gives an exclusive primitive slice view of a mutable atomic slice.

### Per-element views of `Cell` arrays (1.95.0)

Through `AsRef`, `Cell<[T; N]>` can supply either `&[Cell<T>; N]` or `&[Cell<T>]`. `Cell<[T]>` can also supply the slice view through this trait.

## Files, networking, processes, and environment

### Anonymous pipes for child processes (1.87.0)

`std::io::pipe()` returns a reader and writer that can also be passed to `Command` as standard streams. To merge stdout and stderr, pass `writer.try_clone()?` to `.stdout(...)` and the original writer to `.stderr(...)`, then drain the reader before waiting for the child so a full pipe cannot stall it.

### Checked subtraction on Windows system time (1.94.0)

On Windows, `SystemTime::checked_sub` now returns `None` when the result would precede the Windows epoch of 1601-01-01.

### Environment iterators stay on their original thread (1.98.0)

`std::env::Vars` and `VarsOs` implement neither `Send` nor `Sync`. Collect the entries into an owned `Vec<_>` before sending them to another thread.

### File locking in the standard library (1.89.0)

Use `File::lock` for a blocking exclusive lock and `File::lock_shared` for a blocking shared lock. Use `try_lock` or `try_lock_shared` to attempt the corresponding lock without waiting, and `unlock` to release it explicitly.

### File locking on Solaris (1.98.0)

`std::fs::File::lock` now returns `std::io::ErrorKind::Unsupported` on Solaris.

### Home-directory lookup and deprecation status

(1.85.0-guide) `std::env::home_dir()` no longer uses `HOME` as an override on Windows. The function remains deprecated in 1.85.0.

(1.87.0) Rust has lifted the deprecation on `std::env::home_dir()`.

(1.90.0) On Unix, `std::env::home_dir()` now treats an empty `HOME` the same as an unset `HOME` and uses the platform fallback.

### Removing read-only files on Windows (1.86.0)

On recent Windows versions, `std::fs::remove_file` can now delete read-only files.

### Seeking through a read limit (1.89.0)

`std::io::Take<R>` now implements `Seek` when the underlying reader implements `Seek`.

### Socket writes after shutdown on Windows (1.97.0)

On Windows, writing to a socket after shutting down its write side now returns `io::ErrorKind::BrokenPipe`.

### TCP quick acknowledgments on Linux (1.89.0)

Import `std::os::linux::net::TcpStreamExt` to query or set `TCP_QUICKACK` on a `TcpStream` with `quickack` and `set_quickack`.

### Thread-safe command argument iterators (1.98.0)

`std::process::CommandArgs` implements `Send` and `Sync`, so it can be used across threads within the lifetime of the borrowed `Command`.

### Transferable file handles on UEFI (1.97.0-update-2)

`std::fs::File` now implements `Send` on UEFI and can be passed to APIs that require `Send`.

### `UnixStream` suppresses `SIGPIPE` (1.90.0)

Writes to a closed `UnixStream` peer now suppress `SIGPIPE`. Handle the write error explicitly if the process should exit.

### Windows child main-thread handle (2026-11-rust-release-notes)

On Windows, `std::os::windows::process::ChildExt::main_thread_handle` exposes a spawned child’s main thread handle.

### Windows child window state (2026-11-rust-release-notes)

`std::os::windows::process::CommandExt::show_window` sets the requested initial window display state for a child process.

### Windows OpenOptionsExt implementations (1.94.0)

Rust 1.94.0 added required unstable methods to the unsealed `std::os::windows::fs::OpenOptionsExt` trait. Rust 1.94.1 removes them and restores compatibility for downstream implementations.

## Threads and panic locations

### Panic location filename lifetime (1.91.0)

`Location<'a>::file()` returns a filename with lifetime `'a`, allowing it to outlive a borrow of the location.

### Raw thread pointer alignment (1.90.0)

`Thread::into_raw` now guarantees at least 8-byte alignment for the returned pointer.

### Standard library panic paths start with `library/` (1.85.0)

Tools that parse panic locations need to account for the `library/` prefix in standard library paths.

### Static filenames from panic locations (1.98.0)

`core::panic::PanicInfo::location()` and `std::panic::PanicHookInfo::location()` now yield locations parameterized by `'static`. The filename returned by `Location::file()` can therefore outlive the panic hook.

### Thread stack-size errors (1.91.0)

If setting the requested stack size fails, `std::thread::Builder::spawn` returns an I/O error.

## Operations available in const contexts

### Atomic views in const contexts (1.84.0)

`from_ptr` is now const on `AtomicBool`, `AtomicPtr`, and the signed and unsigned atomic integer types.

### Cell access in const contexts (1.88.0)

Const code can now use `Cell::get`, `replace`, `get_mut`, `from_mut`, and `as_slice_of_cells`.

### Const slice rotation (1.92.0)

`rotate_left` and `rotate_right` now work on mutable slices in const contexts.

### Control-character checks in const contexts (1.97.0)

`char::is_control` can now be called in a constant initializer or `const fn`.

### Floating-point rounding in const contexts (1.90.0)

`floor`, `ceil`, `trunc`, `fract`, `round`, and `round_ties_even` now work in const code on both `f32` and `f64`.

### Fused multiply-add in constants (1.94.0)

`f32::mul_add` and `f64::mul_add` are now callable in const contexts.

### Hash collections can be initialized in const contexts (1.85.0)

Use the now-const `with_hasher` constructors for `HashMap` and `HashSet` with a const-constructible hash builder.

```rust
use std::collections::{hash_map::DefaultHasher, HashMap};
use std::hash::BuildHasherDefault;

const EMPTY: HashMap<u32, u32, BuildHasherDefault<DefaultHasher>> =
    HashMap::with_hasher(BuildHasherDefault::new());
```

### More array and ASCII operations are const (1.89.0)

Const code can now use array `as_mut_slice` and `eq_ignore_ascii_case` on byte slices and strings.

### More buffer operations are const (1.87.0)

Const code can now use slice `copy_from_slice`, `as_flattened`, and `as_flattened_mut`, `core::str::from_utf8_mut`, and buffer accessors such as `String::into_bytes`, `String::as_mut_str`, and `Vec::as_mut_slice`.

### More floating-point methods are const (1.85.0)

`f32` and `f64` methods `recip`, `to_degrees`, `to_radians`, `min`, `max`, `clamp`, `abs`, `signum`, and `copysign` now work in const contexts.

### More operations in const contexts (1.91.0)

Const code can now use `TypeId::of`, array `each_ref` and `each_mut`, `OsString::new`, and `PathBuf::new`.

### More operations in const contexts (1.95.0)

Const code can now call `fmt::from_fn`, `ControlFlow::is_break`, and `ControlFlow::is_continue`.

### More operations work in const contexts (1.86.0)

`std::hint::black_box`, `io::Cursor::get_mut`, `io::Cursor::set_position`, and `str::is_char_boundary` are now const. The string methods `split_at`, `split_at_checked`, `split_at_mut`, and `split_at_mut_checked` are also const.

### Pin operations in const contexts (1.84.0)

`Pin` methods `new`, `new_unchecked`, `get_ref`, `into_ref`, `get_mut`, `get_unchecked_mut`, `static_ref`, and `static_mut` are now usable in const contexts.

### Pointer and uninitialized-value construction in const contexts (1.85.0)

`NonNull::new` and `MaybeUninit::write` are now const.

### Pointer replacement and swapping in const contexts (1.88.0)

`NonNull::replace`, `<*mut T>::replace`, and `ptr::swap_nonoverlapping` now work in const code.

### Raw pointer inspection in const contexts (1.84.0)

Raw pointer `is_null`, `as_ref`, and `as_mut` are now usable in const contexts.

### Slice reversal in const contexts (1.90.0)

Const code can now reverse a mutable slice with `reverse`.

### Swapping values in const contexts (1.85.0)

Both `mem::swap` and `ptr::swap` are now const.

### Value sizes and allocation layouts can be computed in const contexts (1.85.0)

`mem::size_of_val` and `mem::align_of_val` are now const, as are `Layout::for_value`, `align_to`, `pad_to_align`, `extend`, and `array`.
