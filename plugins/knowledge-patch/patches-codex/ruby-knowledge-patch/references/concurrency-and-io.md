# Concurrency and IO

## Ractor communication, loading, and storage

### Ractor ports

Since 4.0.0.

Replace `Ractor.yield` and `Ractor#take` with sends and receives on `Ractor::Port`. The port accepts `send` or `<<` and provides `receive`, `close`, and `closed?`. Each Ractor's `default_port` backs its existing send and receive operations, and `close_incoming` and `close_outgoing` are removed.

```ruby
reply = Ractor::Port.new
Ractor.new(reply) { |port| port << :done }
reply.receive # => :done
```

### Ractor termination and selection

Since 4.0.0.

Use `ractor.join` to wait for termination and `ractor.value` to retrieve the result. `Ractor.select` accepts only Ractors and ports, and selecting a Ractor waits for termination. The lower-level lifecycle API is `monitor` and `unmonitor`.

### Shareable Ractor callables

Since 4.0.0.

`Ractor.shareable_proc` and `Ractor.shareable_lambda` create callables that can be shared across Ractors.

### Loading libraries from Ractors

Since 3.4.0.

`require` can run from a non-main Ractor, with loading performed on the main Ractor. `Ractor._require(feature)` is available to route loading to the main Ractor, and `Ractor.main?` checks whether the caller is already there.

### Ractor-local storage

Since 3.4.0.

`Ractor[key]` and `Ractor[key] = value` access the current Ractor's storage. Use `Ractor.store_if_absent(:cache) { {} }` for thread-safe initialization.

## Fiber scheduling and exception delivery

### Fiber scheduler offloading

Since 3.4.0.

Schedulers can implement the optional `blocking_operation_wait` hook to move blocking operations out of the event loop.

### Fiber scheduler hooks

Since 4.0.0.

The scheduler can implement `fiber_interrupt` to deliver an exception to a fiber, such as when its pending IO is closed, and `yield` to keep processing with signal exceptions disabled. Asynchronous `IO#close` can use the restored `io_close` hook, and flushing an IO write buffer now invokes `io_write`.

### Exception causes across threads and fibers

Since 4.0.0.

`Thread#raise` and `Fiber#raise` now accept the `cause:` keyword to set the delivered exception's cause.

## IO, filesystem, and process behavior

### IO timeouts and pipe commands

Since 4.0.0.

`IO.select` accepts `Float::INFINITY` for an indefinite wait. Ruby removes implicit subprocess creation via a leading `|` in `Kernel#open` and the affected `IO` class methods.

### Negative IO read lengths

From `2026-11-ruby-release-notes`.

The Ruby 4.0.10 backport for `IO#sysread` and `IO#pread` adds a negative-length check for calls that supply an output buffer.

### Byte-limited IO reads

From `2026-11-ruby-release-notes`.

With a `nil` separator, `IO#gets(nil, limit)` now reads past a `0xFF` byte that occurs before the limit.

### File creation time on Linux

Since 4.0.0.

`File::Stat#birthtime` can return file creation time on Linux when both the kernel and filesystem support it through `statx`.

### Failed process launches on Windows

From `2026-11-ruby-release-notes`.

If `Process.spawn` fails to change to its `chdir:` directory on Windows, Ruby 4.0.10 restores the parent process's environment, umask, and redirections.
