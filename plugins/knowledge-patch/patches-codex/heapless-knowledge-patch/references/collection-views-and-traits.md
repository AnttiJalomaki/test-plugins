# Collection views and traits

The guidance in this reference is attributed to 0.9.0.

## Borrow collections with different fixed capacities

Unsized views let borrowed APIs accept collections with different fixed
capacities through one parameter type. The views include `VecView`,
`StringView`, `BinaryHeapView`, `LinearMapView`, `HistoryBufView`, `DequeView`,
`SortedLinkedListView`, and `QueueView` in both `spsc` and `mpmc`.

```rust
fn byte_count(bytes: &heapless::VecView<u8>) -> usize {
    bytes.len()
}
```

## Infer sorted linked list index types

`SortedLinkedList` now uses `LenType` for its `Idx` parameter, allowing Rust
to infer the index type.

## Handle sorted linked list return types

`SortedLinkedList::pop` now returns `Option<T>` with `None` for an empty list.

Let Rust infer iterator and mutable lookup types where code previously named
`Iter`, `IterInner`, `FindMut`, or `FindMutInner` from `sorted_linked_list`.

## Extend and compare deques

`Deque` implements `Extend`, `PartialEq`, and `Eq`.
