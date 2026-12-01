# Queues and history buffers

The guidance in this reference is attributed to 0.9.0.

## Migrate MPMC queue names

`mpmc::MpMcQueue`, `MpMcQueueView`, and `MpMcQueueInner` are now `Queue`,
`QueueView`, and `QueueInner` in the same module.

Replace imports of `Q2`, `Q4`, `Q8`, `Q16`, `Q32`, and `Q64` with
`mpmc::Queue<T, N>` using the corresponding capacity.

```rust
let queue = heapless::mpmc::Queue::<u8, 8>::new();
```

Dropping the queue now drops elements still enqueued.

## Split an SPSC queue in const code

`spsc::Queue::split` can run in const contexts.

## Update history buffer names

Import `HistoryBuf` and `HistoryBufView` from the renamed `history_buf` module.
The storage types are now `OwnedHistoryBufStorage` and `ViewHistoryBufStorage`.

## Access and iterate retained history

Use `oldest`, `oldest_index`, and `recent_index` to locate the ends of the
retained history. `OldestOrdered` supports reverse iteration.

## Serialize and deserialize history

`HistoryBuf` supports Serde serialization and deserialization.
