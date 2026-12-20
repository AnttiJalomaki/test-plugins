---
name: tokio-knowledge-patch
description: Use when upgrading Tokio, tokio-stream, or tokio-util, or checking version-specific API behavior and platform support.
---

# Tokio knowledge patch

## References

- [Compatibility and upgrade floors](references/compatibility.md)
- [Async I/O and filesystem](references/io-and-filesystem.md)
- [Networking, processes, and signals](references/networking-process-signals.md)
- [Runtime, tasks, and scheduling](references/runtime-and-tasks.md)
- [Synchronization and channels](references/synchronization.md)
- [Companion crates](references/tokio-util-and-stream.md)

## Breaking changes and deprecations

- [Yanked Tokio release](references/compatibility.md#yanked-release) and [Tokio release, Rust, and dependency requirements](references/compatibility.md#tokio-releases-rust-versions-and-dependencies).
- [`parking_lot` is opt-in with `full`](references/compatibility.md#parking_lot-is-opt-in-with-full).
- [Removal of the unstable alternate multi-threaded runtime](references/runtime-and-tasks.md#alternate-multi-threaded-runtime).
- [Blocking sockets passed to `from_std`](references/networking-process-signals.md#blocking-sockets-passed-to-from_std).
- [Positive I/O buffer sizes](references/io-and-filesystem.md#positive-io-buffer-sizes), [nonzero runtime event interval](references/runtime-and-tasks.md#nonzero-runtime-event-interval), and [runtime I/O poll limits](references/runtime-and-tasks.md#runtime-io-poll-limits).
- [Deprecated TCP linger setters](references/networking-process-signals.md#deprecated-tcp-linger-setters), [deprecated `AsyncFd` constructors](references/io-and-filesystem.md#asyncfd-registration), and [the `tokio::io::simplex` deprecation](references/io-and-filesystem.md#one-way-in-memory-io-moves-to-tokio-util).

## Common workflows

- Configure Cargo and platform support using [Cargo features and configuration](references/compatibility.md#cargo-features-and-configuration), [WASI and Emscripten](references/compatibility.md#wasi-and-emscripten), and [networking targets](references/networking-process-signals.md#networking-targets).
- Set up runtimes and spawn tasks using [runtime configuration and local tasks](references/runtime-and-tasks.md#runtime-configuration-and-local-tasks), [spawning and joining tasks](references/runtime-and-tasks.md#spawning-and-joining-tasks), and [macros and timeouts](references/runtime-and-tasks.md#macros-and-timeouts).
- Check channel closure and wakeups in [mpsc channels](references/synchronization.md#mpsc-channels), [watch and broadcast channels](references/synchronization.md#watch-and-broadcast-channels), and [notifications](references/synchronization.md#notifications).
- Work with [files](references/io-and-filesystem.md#files), [TCP and UDP sockets](references/networking-process-signals.md#tcp-and-udp-sockets), [Unix socket addresses and permissions](references/networking-process-signals.md#unix-socket-addresses-and-permissions), and [child processes](references/networking-process-signals.md#child-processes).
- Check companion-crate dependency floors and APIs in [tokio-stream compatibility](references/tokio-util-and-stream.md#tokio-stream-compatibility), [stream adapters](references/tokio-util-and-stream.md#stream-adapters), [tokio-util compatibility](references/tokio-util-and-stream.md#tokio-util-compatibility), and [codecs and framing](references/tokio-util-and-stream.md#codecs-and-framing).
