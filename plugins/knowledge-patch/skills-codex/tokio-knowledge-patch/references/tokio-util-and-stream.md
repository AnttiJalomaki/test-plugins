# Companion crates

## tokio-util compatibility

### Minimum Rust versions
Version boundary: Changed in 0.7.8, 0.7.11, 0.7.12, and 0.7.17

The minimum supported Rust version for `tokio-util` rose to 1.56 in 0.7.8, 1.63 in 0.7.11, 1.70 in 0.7.12, and 1.71 in 0.7.17.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Minimum Tokio dependency
Version boundary: Changed in 0.7.1 and 0.7.18

The Tokio dependency floor rose to 1.6 in `tokio-util` 0.7.1 and to 1.44.0 in 0.7.18.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Minimum Rust version for tokio-util
Version boundary: Changed in 0.7.20

`tokio-util` requires Rust 1.85 or newer.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

## Framing, codecs, and I/O adapters

### Recovering one-sided framing buffers
Version boundary: Added in 0.7.17

`FramedRead::into_parts()` and `FramedWrite::into_parts()` let callers recover the transport, codec, and buffered data when they consume a one-sided framing adapter.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Framing constructor bounds
Version boundary: Changed in 0.7.7 and 0.7.17

The 0.7.7 release restores the `Encoder` bound on the `FramedParts` constructor. The 0.7.17 release relaxes unnecessary bounds on constructors for `Framed`, `FramedRead`, and `FramedWrite`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Framed buffer capacities
Version boundary: Changed in 0.7.16

`Framed::with_capacity()` applies the requested initial capacity to both the read and write buffers.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Length-delimited encoding from byte slices
Version boundary: Added in 0.7.20

`LengthDelimitedCodec` accepts a borrowed `&[u8]` as the payload to `Encoder::encode`.

```rust
use bytes::BytesMut;
use tokio_util::codec::{Encoder, LengthDelimitedCodec};

fn main() -> std::io::Result<()> {
    let mut codec = LengthDelimitedCodec::new();
    let mut frame = BytesMut::new();
    codec.encode(&b"hello"[..], &mut frame)?;
    Ok(())
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Runtime frame length limit
Version boundary: Changed in 0.7.20

`LengthDelimitedCodec::set_max_frame_length` caps the requested limit at the largest value the configured length field can represent.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Invalid UTF-8 at line EOF
Version boundary: Changed in 0.7.13

`LinesCodec::decode_eof()` reports invalid UTF-8 in the final line, including a line without a trailing newline.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Optional codec tracing
Version boundary: Changed in 0.7.11

Codec tracing is optional through the `tracing` Cargo feature.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Interrupted reads and vectored writes
Version boundary: Changed in 0.7.20

`tokio_util::io::read_exact_arc` and `tokio_util::io::write_all_vectored` retry I/O that returns `std::io::ErrorKind::Interrupted`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### StreamReader at EOF
Version boundary: Changed in 0.7.20

After reaching EOF, `StreamReader` returns EOF on later reads without polling the underlying stream again.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Either as a sink or writer
Version boundary: Added in 0.7.11 and 0.7.14

`tokio_util::either::Either` implements `Sink` in 0.7.11 and `AsyncWrite` in 0.7.14 when both variants implement the corresponding trait.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Buffered and seekable synchronous I/O
Version boundary: Added in 0.7.5 and 0.7.10

`SyncIoBridge` implements `std::io::BufRead` starting in 0.7.5 and `std::io::Seek` starting in 0.7.10 when the wrapped async I/O supports the corresponding operation.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

## Cancellation, task joins, and sending

### Cancellation token equality
Version boundary: Added in 0.7.19

`CancellationToken` implements `PartialEq` and `Eq`, so callers can compare tokens with `==` and use them in APIs that require equality.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Cancellation priority
Version boundary: Changed in 0.7.16

`CancellationToken::run_until_cancelled()` is biased toward the token when cancellation and future completion compete.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Keyed task joins
Version boundary: Changed in 0.7.16 and added in 0.7.19

`JoinMap` became stable in 0.7.16. Starting in 0.7.19, `JoinMap::try_join_next()` can collect a completed keyed task without waiting.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Joining tasks through a queue
Version boundary: Added in 0.7.17 and changed in 0.7.19

`tokio_util::task::JoinQueue` provides a queue of tasks to join. As of 0.7.19, `JoinQueue::try_join_next()` preserves the waker registered by a pending join.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Borrowed items through PollSender
Version boundary: Changed in 0.7.11

`PollSender` implements `Sink` for items that can borrow non-`'static` data.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

## DelayQueue deadlines and wakeups

### DelayQueue wakeup after reset
Version boundary: Changed in 0.7.19

Resetting a `DelayQueue` entry to an already-expired deadline wakes a consumer waiting for expirations.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Deadline ordering in DelayQueue::peek
Version boundary: Changed in 0.7.20

`DelayQueue::peek()` returns the key for the entry with the earliest deadline.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

### Wakeup when clearing a DelayQueue
Version boundary: Changed in 0.7.20

`DelayQueue::clear()` wakes a pending consumer so it can observe that the queue is empty.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio-util/CHANGELOG.md>

## tokio-stream compatibility

### Minimum Rust versions
Version boundary: Changed in 0.1.13, 0.1.15, and 0.1.16

The minimum supported Rust version for `tokio-stream` rose to 1.56 in 0.1.13, 1.63 in 0.1.15, and 1.70 in 0.1.16.

Source: tokio-tokio-stream-changelog.md

### Minimum Tokio dependency
Version boundary: Changed in 0.1.14

`tokio-stream` requires Tokio 1.15 or newer as of 0.1.14. This dependency floor is necessary for `timeout_repeating` to compile.

Source: tokio-tokio-stream-changelog.md

## Stream adapters and timed chunks

### Public stream adapter types
Version boundary: Changed in 0.1.16

The stream adapter types are public under `tokio_stream::adapters`, so they can be named in function signatures.

Source: tokio-tokio-stream-changelog.md

### Repeating stream timeouts
Version boundary: Added in 0.1.13

`StreamExt::timeout_repeating(interval)` takes a `tokio::time::Interval` and can emit successive timeout errors while waiting for an item.

Source: tokio-tokio-stream-changelog.md

### Throttling streams that require pinning
Version boundary: Changed in 0.1.12

`Throttle` methods can be used with streams that require pinning. Throttling operates at millisecond granularity.

Source: tokio-tokio-stream-changelog.md

### Constructing timed chunks outside a runtime
Version boundary: Changed in 0.1.11

`StreamExt::chunks_timeout` can construct the adapter before entering a Tokio runtime, allowing setup to occur before the stream is polled.

Source: tokio-tokio-stream-changelog.md

### Recovering a partial timed chunk
Version boundary: Added in 0.1.18

`ChunksTimeout::into_remainder()` consumes the adapter and returns the items it buffered for an unfinished chunk.

Source: tokio-tokio-stream-changelog.md

### Receiver stream size hints
Version boundary: Added in 0.1.18

`ReceiverStream` and `UnboundedReceiverStream` provide `Stream::size_hint()` estimates based on their underlying receivers.

Source: tokio-tokio-stream-changelog.md

## StreamMap batching and close notifications

### Building a StreamMap from pairs
Version boundary: Added in 0.1.8 (`FromIterator`) and 0.1.9 (`Extend`)

An iterator of `(key, stream)` pairs can be collected into a `StreamMap` or used to extend an existing map.

Source: tokio-tokio-stream-changelog.md

### Batched StreamMap reads
Version boundary: Added in 0.1.16

`StreamMap::next_many` appends up to the requested limit of `(key, item)` pairs to a caller-provided vector and returns the number appended. `poll_next_many` provides the polling form.

```rust
async fn read_batch() -> Vec<(&'static str, i32)> {
    let mut streams = tokio_stream::StreamMap::new();
    streams.insert("input", tokio_stream::iter([1, 2]));
    let mut batch = Vec::new();
    streams.next_many(&mut batch, 2).await;
    batch
}
```

Source: tokio-tokio-stream-changelog.md

### Explicit stream close notifications
Version boundary: Added in 0.1.13

`StreamNotifyClose::new(stream)` wraps items in `Some` and yields one `None` item before ending. A consumer of a `StreamMap` can use that item to identify a closed member stream by key.

Source: tokio-tokio-stream-changelog.md
