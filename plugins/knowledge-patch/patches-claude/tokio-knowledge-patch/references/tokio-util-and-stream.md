# Companion crates: tokio-util and tokio-stream

## tokio-util framing and codecs

### Choosing a length field by integer type

Since 0.7.1, `LengthDelimitedCodec::builder().length_field_type::<u16>()` selects a two-byte frame length field. The integer type sets the width of the field used on the wire.

### Runtime frame length limits

*tokio-util; batch `2026-10-tokio-release-notes`.*

`LengthDelimitedCodec::set_max_frame_length` now caps the requested limit to what the configured length field can represent. Choose a wider length field when the protocol needs a higher limit.

### Encoding borrowed byte slices

*tokio-util; batch `2026-10-tokio-release-notes`.*

`LengthDelimitedCodec` can encode `&[u8]` directly, so callers can frame borrowed payloads.

```rust
use bytes::BytesMut;
use tokio_util::codec::{Encoder, LengthDelimitedCodec};

fn encode_frame(payload: &[u8]) -> std::io::Result<BytesMut> {
    let mut frame = BytesMut::new();
    LengthDelimitedCodec::new().encode(payload, &mut frame)?;
    Ok(frame)
}
```

### Recovering one-sided framing buffers

Since 0.7.17, call `into_parts()` on a `FramedRead` or `FramedWrite` to recover the underlying I/O object, codec, and buffered data when taking the adapter apart.

### Framed constructor bounds

Version 0.7.17 relaxes the trait bounds on framed constructors, so generic code can construct the adapter before it needs the bounds for reading or writing frames.

### Framed read capacity

Since 0.7.16, the capacity passed to `Framed::with_capacity` also applies to the read buffer. Large initial capacities can therefore allocate more memory when upgrading from earlier releases.

### Framed reads after EOF or an error

Since 0.6.6, `Framed` can resume after EOF when the underlying reader later supplies more data. Since 0.6.9, the stream returns `None` on the next poll after yielding an error.

### Invalid UTF-8 at line EOF

Use 0.7.13 or later to get the corrected UTF-8 error handling when `LinesCodec::decode_eof` encounters invalid bytes in the last buffered line.

### Optional codec tracing

Since 0.7.11, codecs can be built without `tracing`. Enable the `tracing` feature when the application relies on codec trace events.

## tokio-util I/O adapters and sinks

### Completing vectored writes

Since 0.7.19, use `tokio_util::io::write_all_vectored` when every buffer in a vectored write must be sent. A single `write_vectored` call can consume only part of the buffers.

### Arc-backed exact reads

Version 0.7.14 adds `tokio_util::io::read_exact_arc` for reading an exact byte count into reference-counted storage.

### Retrying interrupted I/O

*tokio-util; batch `2026-10-tokio-release-notes`.*

`tokio_util::io::read_exact_arc` and `write_all_vectored` now retry operations that return `std::io::ErrorKind::Interrupted`.

### StreamReader buffered data and EOF

Since 0.7.1, use `let (stream, chunk) = reader.into_inner_with_chunk();` to recover the underlying stream and any unread part of the buffered chunk from a `StreamReader`.

*tokio-util; batch `2026-10-tokio-release-notes`.*

Once its underlying stream returns `None`, `StreamReader` stops polling it and returns EOF on subsequent reads.

### Buffered and seekable synchronous I/O

`SyncIoBridge` can satisfy synchronous APIs that require `std::io::BufRead` starting in 0.7.5, or `std::io::Seek` starting in 0.7.10, when the underlying async I/O supports the corresponding operation.

### Writing through either branch

When both branches support the same sink item type, `tokio_util::either::Either` can be used as a `Sink` since 0.7.11. Since 0.7.14 it also implements `AsyncWrite` when both branches do.

### Sending borrowed values through a sink

Since 0.7.11, `PollSender<T>` implements `Sink<T>` without requiring `T: 'static`. A bounded channel can serve as a sink for borrowed values while those borrows are valid.

## tokio-util task collection and cancellation

### Joining tasks through a queue

Version 0.7.17 adds `tokio_util::task::JoinQueue` for collecting task results. Since 0.7.19, probing it with `try_join_next()` preserves the waker registered by an existing waiter.

### Joining keyed tasks

`tokio_util::task::JoinMap` is stable as of 0.7.16. Version 0.7.19 adds `try_join_next()` to retrieve a completed keyed task without waiting.

### Running a future with a cancellation token

`CancellationToken::run_until_cancelled` arrived in 0.7.12. Since 0.7.14, `token.run_until_cancelled_owned(work).await` can take ownership of the token, and 0.7.16 changes `run_until_cancelled` to favor the token when polling races with cancellation.

### Cancellation token equality

Since 0.7.19, `CancellationToken` implements `PartialEq` and `Eq`, so callers can compare token handles directly with `==`.

### Pinning a task to a worker thread

Since 0.7.0, `LocalPoolHandle::spawn_pinned` takes a factory that creates a future on the chosen worker. The future can keep values such as an `Rc` across awaits.

```rust
use std::rc::Rc;
use tokio_util::task::LocalPoolHandle;

async fn run_local() -> Result<u32, tokio::task::JoinError> {
    let pool = LocalPoolHandle::new(1);
    pool.spawn_pinned(|| async {
        let value = Rc::new(42);
        tokio::task::yield_now().await;
        *value
    })
    .await
}
```

### Running a future in a selected Tokio context

`TokioContext`, introduced in 0.4.0, enters a selected Tokio runtime while its wrapped future is polled. Use it when polling a future that needs access to a specific runtime's services.

## tokio-util delay queues

### Inspecting deadlines and peek ordering

Since 0.7.8, use `DelayQueue::peek()` to get the next entry's key without removing it. Since 0.7.11, `queue.deadline(&key)` retrieves the deadline for a key.

*tokio-util; batch `2026-10-tokio-release-notes`.*

Use 0.7.20 or later when relying on `DelayQueue::peek()` for deadline ordering. Earlier versions could return a key for an entry with a later deadline.

### Wakeups after removing, resetting, or clearing entries

Since 0.7.12, removing the last item in a `DelayQueue` wakes a pending consumer so it can observe the empty queue. Since 0.7.19, resetting an entry to an already expired deadline also wakes the consumer.

*tokio-util; batch `2026-10-tokio-release-notes`.*

`DelayQueue::clear()` now wakes a pending consumer so it can observe that the queue is empty.

### Polling delay expirations

Starting in 0.7.0, `DelayQueue::poll_elapsed` yields entries without a `Result` layer. Match an expired entry as `Poll::Ready(Some(expired))`.

## tokio-stream batching, adapters, and completion

### Batched `StreamMap` reads

Since 0.1.16, `next_many` appends up to `limit` `(key, item)` pairs to a caller-provided vector and returns the number appended. Use `poll_next_many` for the same operation from a custom `poll` implementation.

```rust
async fn read_batch() {
    let mut streams = tokio_stream::StreamMap::new();
    streams.insert("source", tokio_stream::iter([10, 20]));
    let mut batch = Vec::new();
    let count = streams.next_many(&mut batch, 16).await;
    assert_eq!(count, batch.len());
}
```

### Explicit stream close notifications

Since 0.1.13, wrap a source in `tokio_stream::StreamNotifyClose::new` to receive one final `None` as a stream item. In a `StreamMap`, match `Some((key, None))` from `next().await` to identify the source that ended.

### Receiver stream size hints

In 0.1.18, `ReceiverStream` and `UnboundedReceiverStream` implement `Stream::size_hint`. Use `tokio_stream::Stream::size_hint(&stream)` to query the item bounds before collecting.

### Public stream adapter types

Starting in 0.1.16, stream adapter types are public under `tokio_stream::adapters`. Use a concrete type such as `tokio_stream::adapters::ChunksTimeout<S>` when a signature needs to name the adapter.

### Throttling pinned streams

Starting in 0.1.12, `Throttle` methods no longer require the underlying stream to implement `Unpin`.

## tokio-stream timers and buffered chunks

### Repeating stream timeouts

`StreamExt::timeout_repeating` takes a `tokio::time::Interval` and can yield timeout errors while waiting for the upstream stream to produce items. The method arrived in 0.1.13, and 0.1.14 raises the minimum Tokio dependency to 1.15 so it compiles.

### Constructing timed chunks outside a runtime

Since 0.1.11, you can call `StreamExt::chunks_timeout` before entering a Tokio runtime. Poll the resulting adapter on a runtime with time enabled.

### Recovering a partial timed chunk

Since 0.1.18, use `ChunksTimeout::into_remainder` to recover items buffered for the next chunk when you stop using the adapter.
