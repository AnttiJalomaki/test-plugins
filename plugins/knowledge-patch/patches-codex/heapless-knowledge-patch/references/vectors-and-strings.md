# Vectors and strings

The guidance in this reference is attributed to 0.9.0.

## Handle capacity failures

`String::push`, `String::push_str`, `Vec::from_slice`,
`Vec::extend_from_slice`, `Vec::resize`, and `Vec::resize_default` now return
`CapacityError` on capacity failure. Update error matches and functions that
propagated `()`.

## Read vector capacity

Replace `Vec::storage_capacity()` with `capacity()` in runtime code.
`capacity()` is no longer const, so use the owned vector's capacity parameter
`N` directly when a const expression needs the capacity.

## Choose a length type

`Vec`, `VecView`, and `String` accept a trailing `LenT` type parameter.
Choose a length type that can represent the collection's capacity.

```rust
let bytes = heapless::Vec::<u8, 32, u8>::new();
let text = heapless::String::<32, u8>::new();
```

## Convert UTF-16

`String::from_utf16` converts UTF-16 code units into a bounded string.
Match malformed input with `FromUtf16Error::DecodeUtf16`, the new name for
the `DecodeUtf16Error` variant.

## Convert between bounded and allocated vectors

Enable the `alloc` feature to use `TryFrom` in either direction between
`heapless::Vec` and `alloc::vec::Vec`.

```rust
extern crate alloc;
let allocated = alloc::vec![1_u8, 2, 3];
let bounded = heapless::Vec::<u8, 8>::try_from(allocated).unwrap();
let allocated_again = alloc::vec::Vec::try_from(bounded).unwrap();
```

## Initialize a vector from an array

An array can initialize a bounded vector directly through the infallible
`From` conversion.

```rust
let bytes: heapless::Vec<u8, 3> = [1, 2, 3].into();
```

## Remove ranges and access storage

`Vec` and `String` now support range removal with `drain`.
`Vec::spare_capacity_mut` gives access to its unused storage.
`Vec<u8, N>` implements `bytes::Buf` and `bytes::BufMut` for use with
byte-buffer APIs.

## Store a C string

`heapless::CString` provides fixed-capacity storage for a NUL-terminated
C string.
