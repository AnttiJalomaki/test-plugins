# Collection views and length types

## Borrow collections independently of fixed capacity

Unsized views let borrowed APIs accept collections with different fixed
capacities through one parameter type (since 0.9.0). The views include:

- `VecView`
- `StringView`
- `BinaryHeapView`
- `LinearMapView`
- `HistoryBufView`
- `DequeView`
- `SortedLinkedListView`
- `QueueView` in both `spsc` and `mpmc`

```rust
fn byte_count(bytes: &heapless::VecView<u8>) -> usize {
    bytes.len()
}
```

## Choose length types

`Vec`, `VecView`, and `String` accept a trailing `LenT` type parameter
(since 0.9.0). Choose a length type that can represent the collection's capacity.

```rust
let bytes = heapless::Vec::<u8, 32, u8>::new();
let text = heapless::String::<32, u8>::new();
```

## Infer sorted linked list index types

`SortedLinkedList` now uses `LenType` for its `Idx` parameter, allowing Rust
to infer the index type (since 0.9.0).
