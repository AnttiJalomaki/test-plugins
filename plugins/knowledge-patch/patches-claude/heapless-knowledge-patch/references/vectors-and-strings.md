# Vectors, strings, and buffer APIs

## Handle capacity failure

The following APIs now return `CapacityError` on capacity failure
(since 0.9.0):

- `String::push`
- `String::push_str`
- `Vec::from_slice`
- `Vec::extend_from_slice`
- `Vec::resize`
- `Vec::resize_default`

Update error matches and functions that propagated `()`.

## Read vector capacity in runtime and const code

Replace `Vec::storage_capacity()` with `capacity()` in runtime code.
`capacity()` is no longer const, so use the owned vector's capacity parameter
`N` directly when a const expression needs the capacity (since 0.9.0).

## Convert UTF-16 input

`String::from_utf16` converts UTF-16 code units into a bounded string
(since 0.9.0). Match malformed input with `FromUtf16Error::DecodeUtf16`,
the new name for the `DecodeUtf16Error` variant.

## Convert between bounded and allocated vectors

Enable the `alloc` feature to use `TryFrom` in either direction between
`heapless::Vec` and `alloc::vec::Vec` (since 0.9.0).

```rust
extern crate alloc;
let allocated = alloc::vec![1_u8, 2, 3];
let bounded = heapless::Vec::<u8, 8>::try_from(allocated).unwrap();
let allocated_again = alloc::vec::Vec::try_from(bounded).unwrap();
```

## Initialize a vector from an array

An array can initialize a bounded vector directly through `From`; this
conversion is infallible (since 0.9.0).

```rust
let bytes: heapless::Vec<u8, 3> = [1, 2, 3].into();
```

## Remove ranges and access buffers

`Vec` and `String` support range removal with `drain` (since 0.9.0).
`Vec::spare_capacity_mut` gives access to its unused storage, and
`Vec<u8, N>` implements `bytes::Buf` and `bytes::BufMut` for use with
byte-buffer APIs.

## Store C strings

`heapless::CString` provides fixed-capacity storage for a NUL-terminated
C string (since 0.9.0).
