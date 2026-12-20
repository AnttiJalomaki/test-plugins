# Synchronization and channels

## mpsc channels and permits

### Unwind-safe mpsc types
Version boundary: Changed in 1.40.0

Tokio’s `mpsc` channel types implement `std::panic::UnwindSafe`, allowing closures passed to `catch_unwind` to capture them by value.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### Batched blocking mpsc receives
Version boundary: Added in 1.41.0

`mpsc::Receiver::blocking_recv_many` lets synchronous code receive a batch from a bounded Tokio channel. It appends up to the supplied limit to the buffer and returns the number of messages received.

```rust
use tokio::sync::mpsc;

fn receive_batch(rx: &mut mpsc::Receiver<u32>, messages: &mut Vec<u32>) -> usize {
    rx.blocking_recv_many(messages, 32)
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Disconnection after closing an mpsc receiver
Version boundary: Changed in 1.43.4

After `mpsc::Receiver::close()`, `Receiver::try_recv()` returns `TryRecvError::Disconnected` once the channel has fully drained.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Channel identity for owned mpsc permits
Version boundary: Added in 1.46.0

`tokio::sync::mpsc::OwnedPermit::same_channel` compares an owned permit’s channel with another owned permit’s channel. `same_channel_as_sender` compares it with a `Sender`’s channel.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Batched receives on closed mpsc channels
Version boundary: Changed in 1.47.4

Calling `recv_many` on a closed mpsc channel with a nonempty destination vector no longer panics.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### mpsc length underflow
Version boundary: Changed in 1.47.5

Tokio fixes an underflow when calculating an mpsc channel’s `len()`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Receiver wakeups on owned mpsc permit release
Version boundary: Changed in 1.47.5

`mpsc::OwnedPermit::release()` now notifies waiting receivers when it releases the permit.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Outstanding permits on closed mpsc channels
Version boundary: Changed in 1.47.5

If no message is ready and the closed channel still has outstanding permits, `mpsc::Receiver::try_recv()` returns `TryRecvError::Empty`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### mpsc receiver waker lifetime
Version boundary: Changed in 1.53.0

Dropping an `mpsc::Receiver` or `mpsc::UnboundedReceiver` drops its stored receive waker even while senders still exist.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### mpsc receiver wakeups when queued reservations return permits
Version boundary: Changed in 1.53.0

An mpsc receiver now wakes when a queued `Sender::reserve()` or `Sender::reserve_many()` operation returns permits to the channel.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### In-flight sends on unbounded channels
Version boundary: Changed in 1.55.0

`UnboundedReceiver::len`, `is_empty`, and `try_recv` account for sends that are still in flight.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Broadcast and watch channels

### Default watch sender
Version boundary: Added in 1.39.0

`watch::Sender` implements `Default`, so a sender for a defaultable type can be constructed with `tokio::sync::watch::Sender::<u32>::default()`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Cooperative watch and broadcast receivers
Version boundary: Changed in 1.41.0

`watch::Receiver::changed` and `broadcast::Receiver::recv` participate in cooperative scheduling and can yield when the task runs out of budget, even when a value is ready.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Broadcast soundness on the 1.38 release line
Version boundary: Changed in 1.38.2

The broadcast channel soundness fix for `Send` values that are `!Sync` is available on the 1.38 release line starting in 1.38.2.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.38.2>

### Broadcast channel soundness
Version boundary: Changed in 1.42.1

The broadcast channel accepts `Send` values that are `!Sync`. This release fixes a soundness issue by synchronizing `clone()` calls for those values.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Broadcast soundness on the 1.44 release line
Version boundary: Changed in 1.44.2

On the 1.44 release line, the broadcast soundness fix for messages whose type is `Send` and `!Sync` is available starting in 1.44.2.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Initial broadcast sender state
Version boundary: Changed in 1.43.3

A sender created by `broadcast::Sender::new()` starts in the closed state.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Waiting for broadcast receivers to close
Version boundary: Added in 1.44.0

A producer can await `broadcast::Sender::closed()` to learn when the channel has no remaining receivers.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Weak broadcast senders
Version boundary: Added in 1.44.0

`tokio::sync::broadcast::WeakSender` refers to a broadcast sender without keeping the sending side of the channel open.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

## One-shot channels

### One-shot receiver state
Version boundary: Added in 1.44.0

`oneshot::Receiver::is_terminated()` checks whether the receiver has completed. `is_empty()` checks for a queued value and can be true while the receiver is still waiting for a send.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### One-shot receiver waker lifetime
Version boundary: Changed in 1.50.0

Dropping a `tokio::sync::oneshot::Receiver` also drops its stored receive waker.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Notifications and single-assignment values

### Waking the newest Notify waiter
Version boundary: Added in 1.38.0

`tokio::sync::Notify::notify_last()` wakes the most recently registered waiter.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Must-use notification futures
Version boundary: Changed in 1.41.0

The `Notified` future returned by `Notify::notified()` is marked `#[must_use]`. Discarding it triggers the `unused_must_use` lint.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Single-assignment synchronization
Version boundary: Added in 1.47.0

`tokio::sync::SetOnce<T>` shares a value that can be set once, similar to `std::sync::OnceLock<T>`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.47.0>

### Cancel safety of `SetOnce::wait`
Version boundary: unversioned, documented as of 2025-10-14

`tokio::sync::SetOnce::wait()` is cancel-safe, so a `tokio::select!` branch can drop and recreate the wait when another branch wins.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Priority of `notify_waiters()`
Version boundary: Changed in 1.51.0

`tokio::sync::Notify` gives `notify_waiters()` priority when notifications overlap.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Semaphores and reader-writer locks

### Nonzero `RwLock` reader limit
Version boundary: Changed in 1.47.5

An `RwLock` configured with `max_readers` must have a nonzero reader limit.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Forgetting permits on a closed semaphore
Version boundary: Changed in 1.51.1

A closed `tokio::sync::Semaphore` stays closed when permits are forgotten.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Semaphore acquisition limit
Version boundary: Changed in 1.51.5 and 1.53.2

Semaphore acquisition now checks the requested permit count against `Semaphore::MAX_PERMITS`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.51.5>, <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.2>

### Blocking semaphore acquisition
Version boundary: Added in 1.54.0

`tokio::sync::Semaphore` gains `blocking_acquire` methods for waiting for permits from synchronous code.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Owned guards from blocking `RwLock` calls
Version boundary: Added in 1.55.0

Synchronous code can call `blocking_read_owned` or `blocking_write_owned` on an `Arc<tokio::sync::RwLock<T>>` to acquire a guard that owns its reference to the lock.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>
