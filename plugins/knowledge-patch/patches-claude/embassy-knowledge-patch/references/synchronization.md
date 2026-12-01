# Synchronization, channels, and pub/sub

Version numbers below refer to `embassy-sync` unless another crate or dependency is named explicitly.

For stable Rust features and critical-section selection, see [shared feature selection](time.md#shared-feature-selection).

## Pub/sub migration and capacity

### Immediate pub/sub publishing

`embassy-sync` 0.6.0 seals `PubSubBehavior` to crate-provided implementations. Route existing direct calls to `publish_immediate` through the queue's immediate publisher.

```rust
queue.immediate_publisher().publish_immediate(message);
```

### Pub/sub capacity after unsubscribe

From `embassy-sync` 0.2.0, the channel can reclaim a queued message's slot when the last subscriber that still needs the message drops.

## Channel readiness, inspection, and wakeups

### Receive readiness

`embassy-sync` 0.6.0 adds `ready_to_receive` to `channel::Channel` and `channel::Receiver`, so a task can wait for receive readiness and take the message in a separate operation.

### Inspecting and removing queued messages

`embassy-sync` 0.7.0 adds `peek` to ordinary and priority channels for inspecting queued messages. On `priority_channel::PriorityChannel` and `priority_channel::Receiver`, use `remove_if` to remove messages that match a predicate.

### Clearing queues wakes senders

From `embassy-sync` 0.7.0, calling `clear()` wakes senders waiting for space on `Channel`, `PriorityChannel`, `PubSubChannel`, and `zerocopy_channel::Channel`.

### Signal reset preserves waiters

In `embassy-sync` 0.8.0, `Signal::reset()` preserves registered wakers, so a task already waiting can wake on the next signal.

## Streams, sinks, and channel auto traits

### Channel Stream and Sink support

In `embassy-sync` 0.7.0, `channel::Receiver` and `channel::Channel` implement `Stream`. In 0.8.0, `channel::Sender` and `channel::Channel` implement `futures_sink::Sink`.

### Send and Sync channel endpoints

`embassy-sync` 0.7.0 adds `Send + Sync` variants of the dynamic channel sender and receiver. In the same release, `zerocopy_channel::Channel` can satisfy the `Send` and `Sync` auto traits when its types permit them.

## Locks, guards, lazy values, and pipes

### Reader-writer lock

`embassy-sync` 0.7.0 adds `RwLock` for concurrent readers and exclusive writers.

### Lazy initialization

`embassy-sync` 0.6.1 adds `LazyLock` for values initialized on first access.

### Mutable access through a blocking mutex

`embassy-sync` 0.7.0 adds `blocking_mutex::Mutex::lock_mut` for mutable access to the protected value.

### Mapping guards to unsized values

In `embassy-sync` 0.8.0, `MutexGuard::map` accepts unsized targets such as slices.

### Dynamically dispatched pipes

`embassy-sync` 0.6.2 adds a dynamic-dispatch variant of `Pipe` for callers that need to work with pipes without naming their concrete type.

## Logging and async I/O dependencies

### Logging and async I/O compatibility

`embassy-sync` 0.7.0 uses `defmt` 1.0 and stays compatible with the latest `defmt` 0.3 release. Version 0.8.0 uses `embedded-io-async` 0.7.0, so use that trait version when integrating with its async I/O implementations.
