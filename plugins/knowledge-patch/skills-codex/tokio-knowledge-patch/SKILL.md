---
name: tokio-knowledge-patch
description: "Tokio"
---

# Tokio knowledge patch

## References

- [Compatibility and upgrade floors](references/compatibility.md)
- [Async I/O and filesystem](references/io-and-filesystem.md)
- [Networking, processes, and signals](references/networking-process-signals.md)
- [Runtime, tasks, and scheduling](references/runtime-and-tasks.md)
- [Synchronization and channels](references/synchronization.md)
- [Companion crates `tokio-util` and `tokio-stream`](references/tokio-util-and-stream.md)

## Breaking changes and upgrade checks

- [Yanked Tokio 1.39.0 release](references/compatibility.md#yanked-release)
- [Rust and dependency requirements](references/compatibility.md#rust-and-dependency-requirements)
- [Cargo opt-ins for unstable task dumps and io_uring](references/compatibility.md#cargo-features-for-unstable-task-dumps-and-io_uring)
- [Blocking sockets passed to `from_std`](references/networking-process-signals.md#blocking-sockets-passed-to-from_std)
- [Removal of the unstable alternate multi-threaded runtime](references/runtime-and-tasks.md#alternate-multi-threaded-runtime)
- [Nonzero runtime event interval](references/runtime-and-tasks.md#nonzero-runtime-event-interval) and [runtime I/O poll limits](references/runtime-and-tasks.md#runtime-io-poll-limits)
- [Positive I/O buffer sizes](references/io-and-filesystem.md#positive-io-buffer-sizes)
- [Broadcast channel soundness by release line](references/synchronization.md#broadcast-channels)

## Deprecations

- [TCP linger setters](references/networking-process-signals.md#deprecated-tcp-linger-setters)
- [AsyncFd registration](references/io-and-filesystem.md#asyncfd-registration)

## Common workflows

- [Configure a local runtime and run local tasks](references/runtime-and-tasks.md#local-runtimes-and-localset)
- [Spawn and join tasks and use task IDs](references/runtime-and-tasks.md#task-spawning-joining-and-ids)
- [Use cooperative scheduling in custom async code](references/runtime-and-tasks.md#cooperative-scheduling-and-blocking)
- [Copy data and use in-memory streams](references/io-and-filesystem.md#copying-and-in-memory-streams)
- [Configure file buffers and update timestamps](references/io-and-filesystem.md#file-apis-and-buffering)
- [Convert and check readiness of sockets](references/networking-process-signals.md#socket-conversion-and-readiness)
- [Spawn and manage child processes](references/networking-process-signals.md#child-processes)
- [Receive mpsc messages in batches and handle closed channels](references/synchronization.md#mpsc-channels)
- [Manage multiple streams](references/tokio-util-and-stream.md#managing-multiple-streams)
- [Configure framing and codecs](references/tokio-util-and-stream.md#framing-and-codecs)
