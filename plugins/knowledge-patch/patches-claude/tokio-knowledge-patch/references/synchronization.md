# Synchronization and channels

## Broadcast channels

### Broadcast cloning soundness

*Tokio; batch `1.42.0`.*

*Tokio; batch `1.44.0`.*

*Tokio; batch `1.38.2`.*

Use 1.42.1 when broadcasting `Send + !Sync` values. This patch
synchronizes receiver calls to `Clone::clone` on the same value.
On the Tokio 1.38 line, upgrade to 1.38.2 for this broadcast soundness fix.
On the 1.44 line, use 1.44.2 or later for the broadcast cloning fix for
`Send + !Sync` payloads.

### Receiverless broadcast senders in 1.43.3

*Tokio; batch `1.43.0`.*

Starting in 1.43.3, a broadcast channel created with `broadcast::Sender::new(capacity)` starts closed because it has no receivers. Call `sender.subscribe()` to open it for delivery.

### Waiting for broadcast receivers to leave

*Tokio; batch `1.44.0`.*

Use `sender.closed().await` to wait until there are no broadcast receivers, such as when a producer should stop generating values once its last subscriber leaves.

### Weak broadcast senders

*Tokio; batch `1.44.0`.*

Use `sender.downgrade()` to keep a `broadcast::WeakSender` that allows the send side to close when the last strong sender is dropped. Call `weak.upgrade()` to get an `Option<Sender<T>>` before sending.

## mpsc receiving and permits

### Receiving batches

*Tokio; batch `1.41.0`.*

Use `receiver.blocking_recv_many(&mut buffer, limit)` in synchronous code to append up to `limit` messages to a `Vec` and get the number received. For a positive limit, a return value of zero means the channel is closed and drained.

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel(8);
tx.blocking_send(42).unwrap();
let mut batch = Vec::new();
assert_eq!(rx.blocking_recv_many(&mut batch, 8), 1);
```

*Tokio; batch `1.47.0`.*

In 1.47.4, `recv_many` can reuse a nonempty output vector when the channel is closed. With a positive limit, a return value of zero means the channel is closed and drained, even if the vector still holds messages from previous calls.

### Closed receivers and outstanding send permits

*Tokio; batch `1.43.0`.*

Starting in 1.43.4, after `Receiver::close()` the mpsc receiver's `try_recv()` returns `TryRecvError::Disconnected` once buffered messages are drained and outstanding permits are released, even if a sender handle remains alive.

*Tokio; batch `1.47.0`.*

Starting in 1.47.5, if a closed bounded mpsc channel has no queued messages and still has an outstanding send permit, `try_recv()` returns `TryRecvError::Empty` because the permit can still be used to send.

### Releasing owned mpsc permits wakes receivers

*Tokio; batch `1.47.0`.*

In 1.47.5, `OwnedPermit::release()` wakes a waiting receiver so that it can finish receiving when the channel is closed and drained and the last permit is released.

### mpsc wakeups after cancelling reservations

*Tokio; batch `1.53.0`.*

Cancelling a queued `Sender::reserve()` or `Sender::reserve_many()` wakes a waiting receiver when the cancellation returns permits. A closed, drained receiver can then finish once the last permit is returned.

### mpsc receiver waker lifetime

*Tokio; batch `1.53.0`.*

Dropping an `mpsc::Receiver` or `mpsc::UnboundedReceiver` now releases its registered waker even if sender handles are still alive.

### mpsc length underflow

*Tokio; batch `1.47.0`.*

Tokio 1.47.5 fixes an underflow in mpsc `len()` that could produce an invalid queue length.

### Owned mpsc permit channel identity

*Tokio; batch `1.46.0`.*

Use `permit.same_channel(&other_permit)` to compare two `tokio::sync::mpsc::OwnedPermit` values, or `permit.same_channel_as_sender(&sender)` to compare a permit with a bounded `Sender`. Both compare the underlying channel.

### Unwind-safe mpsc types

*Tokio; batch `1.40.0`.*

Tokio mpsc types now implement `std::panic::UnwindSafe`, allowing them to be moved into `catch_unwind` closures that satisfy the other unwind-safety bounds.

## Watch and oneshot state

### Default watch sender

*Tokio; batch `1.39.0`.*

`tokio::sync::watch::Sender<T>` implements `Default` when `T: Default`, with `T::default()` as the initial watched value.

### Marking a watch value as seen

Since 1.36, `watch::Receiver::mark_unchanged()` advances that receiver to the current version without borrowing the value. The next `changed().await` waits for a new version while the channel stays open.

### Change status on a borrowed watch value

Since 1.20, `watch::Ref::has_changed()` can report whether the borrowed value was new to the receiver when it was acquired. Read the flag from the `Ref` returned by `borrow_and_update()` to handle the same value that the receiver marked seen.

### Oneshot receiver state

*Tokio; batch `1.44.0`.*

`Receiver::is_empty()` reports whether there is a value available now. `Receiver::is_terminated()` becomes true after the receiver yields a value or a closed-channel error through `.await` or `try_recv()`.

```rust
let (tx, mut rx) = tokio::sync::oneshot::channel();
assert!(rx.is_empty());
assert!(!rx.is_terminated());
tx.send(42).unwrap();
assert_eq!(rx.try_recv().unwrap(), 42);
assert!(rx.is_terminated());
```

### Oneshot receiver waker lifetime

*Tokio; batch `1.50.0-update-2`.*

Dropping a polled `tokio::sync::oneshot::Receiver` now releases its registered waker even if the sender is still alive.

## Notifications and single assignment

### Must-use notification futures

*Tokio; batch `1.41.0`.*

`Notify::notified()` returns a `Notified` future marked `#[must_use]`. Await or poll the future to wait for a notification.

### Owned notification futures

Since 1.47, `Arc<Notify>::notified_owned()` returns an `OwnedNotified` without a borrow lifetime. Use `notify.clone().notified_owned()` to move the wait into a spawned task while keeping your own `Arc`.

### Most-recent-first notification

Tokio 1.38 adds `Notify::notify_last()` to wake the most recently queued waiter. Use it when that waiter should run before older waiters.

### `Notify` broadcast priority

*Tokio; batch `1.51.0`.*

When both can complete a `Notified` future, `Notify` gives `notify_waiters()` precedence over a single-waiter notification.

### SetOnce publication and cancellation-safe waiting

*Tokio; batch `1.47.0`.*

`tokio::sync::SetOnce<T>` lets one caller publish a value with `set` and lets readers wait asynchronously for initialization with `wait().await`.

```rust
async fn read_value() -> u32 {
    let value = tokio::sync::SetOnce::new();
    assert!(value.set(42).is_ok());
    *value.wait().await
}
```

*Tokio; batch `1.48.0-update-2`.*

`tokio::sync::SetOnce::wait()` is cancellation-safe. If another `tokio::select!` branch wins, a later call to `wait()` can still observe the published value.

## Semaphores and reader limits

### Semaphore acquisition limit

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.51.5 and 1.53.2 add a check against `Semaphore::MAX_PERMITS` on acquisition. Keep requested permit counts within that limit.

### Blocking semaphore acquisition

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.54 adds blocking acquisition to `tokio::sync::Semaphore`. In synchronous code, use `let permit = semaphore.blocking_acquire()?;` to hold a permit until the guard is dropped.

### Closed semaphores in 1.51.1

*Tokio; batch `1.51.0`.*

`Semaphore::forget_permits` now preserves the closed state after `close()`, so subsequent acquisitions still fail.

### Splitting and merging semaphore permits

Tokio 1.38 adds `permit.split(n)` to transfer held permits into a second guard. Use `permit.merge(other)` from 1.22 onward to combine guards from the same semaphore and release their permits together on drop.

### Positive `RwLock` reader limit

*Tokio; batch `1.47.0`.*

Starting in 1.47.5, pass a positive reader limit to `tokio::sync::RwLock::with_max_readers(value, max_readers)`.
