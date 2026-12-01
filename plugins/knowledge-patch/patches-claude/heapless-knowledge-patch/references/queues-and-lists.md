# Queues, deques, and sorted linked lists

## Migrate MPMC queue names and aliases

`mpmc::MpMcQueue`, `MpMcQueueView`, and `MpMcQueueInner` are now `Queue`,
`QueueView`, and `QueueInner` in the same module (since 0.9.0).

Replace imports of `Q2`, `Q4`, `Q8`, `Q16`, `Q32`, and `Q64` with
`mpmc::Queue<T, N>` using the corresponding capacity.

```rust
let queue = heapless::mpmc::Queue::<u8, 8>::new();
```

Dropping the queue now drops elements still enqueued.

## Split an SPSC queue in const code

`spsc::Queue::split` can run in const contexts (since 0.9.0).

## Handle sorted linked list return types

`SortedLinkedList::pop` now returns `Option<T>` with `None` for an empty
list (since 0.9.0).

Let Rust infer iterator and mutable lookup types where code previously
named `Iter`, `IterInner`, `FindMut`, or `FindMutInner` from
`sorted_linked_list`.

## Use deque collection traits

`Deque` implements `Extend`, `PartialEq`, and `Eq` (since 0.9.0).
