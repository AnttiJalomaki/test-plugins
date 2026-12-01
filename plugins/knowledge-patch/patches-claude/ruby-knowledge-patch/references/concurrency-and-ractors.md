# Concurrency and Ractors

## Migrating Ractor communication and lifecycle

### Ractor ports (4.0.0)

Replace `Ractor.yield` and `Ractor#take` with sends and receives on `Ractor::Port`. The port accepts `send` or `<<` and provides `receive`, `close`, and `closed?`. Each Ractor's `default_port` backs its existing send and receive operations, and `close_incoming` and `close_outgoing` are removed.

```ruby
reply = Ractor::Port.new
Ractor.new(reply) { |port| port << :done }
reply.receive # => :done
```

### Ractor termination and selection (4.0.0)

Use `ractor.join` to wait for termination and `ractor.value` to retrieve the result. `Ractor.select` accepts only Ractors and ports, and selecting a Ractor waits for termination. The lower-level lifecycle API is `monitor` and `unmonitor`.

### Shareable Ractor callables (4.0.0)

`Ractor.shareable_proc` and `Ractor.shareable_lambda` create callables that can be shared across Ractors.

## Loading and storing data in Ractors

### Loading libraries from Ractors (3.4.0)

`require` can run from a non-main Ractor, with loading performed on the main Ractor. `Ractor._require(feature)` is available to route loading to the main Ractor, and `Ractor.main?` checks whether the caller is already there.

### Ractor-local storage (3.4.0)

`Ractor[key]` and `Ractor[key] = value` access the current Ractor's storage. Use `Ractor.store_if_absent(:cache) { {} }` for thread-safe initialization.

## Implementing fiber schedulers and delivering exceptions

### Fiber scheduler offloading (3.4.0)

Schedulers can implement the optional `blocking_operation_wait` hook to move blocking operations out of the event loop.

### Fiber scheduler hooks (4.0.0)

The scheduler can implement `fiber_interrupt` to deliver an exception to a fiber, such as when its pending IO is closed, and `yield` to keep processing with signal exceptions disabled. Asynchronous `IO#close` can use the restored `io_close` hook, and flushing an IO write buffer now invokes `io_write`.

### Exception causes across threads and fibers (4.0.0)

`Thread#raise` and `Fiber#raise` now accept the `cause:` keyword to set the delivered exception's cause.
