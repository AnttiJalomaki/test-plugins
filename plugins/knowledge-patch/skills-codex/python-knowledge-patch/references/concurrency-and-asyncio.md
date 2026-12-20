# Concurrency and asyncio

## Creating and cancelling tasks

### Custom asyncio task factories across 3.13 releases (whatsnew-3.13)

Python 3.13.3 briefly changed keyword forwarding to custom task factories. Python 3.13.4 restored the earlier factory contract while retaining explicit extra `**kwargs` support in `asyncio.create_task()`, `loop.create_task()`, and `TaskGroup.create_task()`.

### Asyncio task factory keyword arguments (whatsnew-3.14)

`asyncio.create_task()`, `loop.create_task()`, and `TaskGroup.create_task()` forward keyword arguments to the task constructor or the custom factory, including `name` and `context`. A factory can accept `(loop, coro, **kwargs)` and return `asyncio.Task(coro, loop=loop, **kwargs)` to preserve those options, including `context=None`.

### Async task-group cancellation (3.13.0)

When an externally cancelled `asyncio.TaskGroup` also has to raise an `ExceptionGroup`, it reissues cancellation on the parent task so the next `await` can deliver `CancelledError`. Task groups preserve `Task.cancelling()`, and `Task.uncancel()` can rescind a cancellation that has yet to be delivered when the count reaches zero.

### Cancelling an asyncio task group (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Call `group.cancel()` inside an `asyncio.TaskGroup` to cancel its unfinished tasks and exit the group without propagating a `CancelledError` from that cancellation.

### Exceptions from shielded futures (2026-10-python-release-notes-1)

If `asyncio.shield()` is cancelled and its inner future subsequently fails, the loop reports the future's exception only if it goes unretrieved.

### Cancelling an `as_completed()` iteration step (2026-10-python-release-notes-1)

Cancelling a pending `anext()` on an `asyncio.as_completed()` iterator preserves all awaitables for subsequent iteration.

## Streams, transports, and server shutdown

### Async stream delimiters (3.13.0)

`StreamReader.readuntil()` accepts a tuple of byte separators and returns data through the first match, including the separator. For example, `await reader.readuntil((b"\n", b"\0"))` reads through either a newline or a NUL.

### Async server shutdown (3.13.0)

`asyncio.Server.wait_closed()` waits for the server to close and its active connections to finish. Call `server.close()` first to stop accepting connections, then use `server.close_clients()` for graceful client closure or `server.abort_clients()` for immediate closure before awaiting `server.wait_closed()`.

### Exceptions in synchronous asyncio connection callbacks (2026-10-python-release-notes-1)

If a synchronous `client_connected_cb` passed to `asyncio.start_server()` raises, asyncio reports the exception and closes the transport. This allows `Server.wait_closed()` to finish once the server and its other connections close.

### Unix socket cleanup after asyncio server close (whatsnew-3.13)

A server created with `loop.create_unix_server()` now removes its Unix socket path by default when it closes. Update any separate shutdown cleanup to tolerate an already-removed path.

### Empty asyncio datagrams (whatsnew-3.13)

`DatagramTransport.sendto(b"")` now sends a zero-length datagram. Skip the call explicitly if empty data should produce no packet.

### Asyncio TLS shutdown timeouts (2026-10-python-release-notes-2)

`ssl_shutdown_timeout` applies even if the peer has sent EOF while data queued for it remains unread. The transport aborts the connection with `TimeoutError` when the timeout expires.

### UDP connection resets on the asyncio proactor loop (2026-10-python-release-notes-2)

`asyncio.ProactorEventLoop` now reports `ConnectionResetError` on UDP sockets, matching `asyncio.SelectorEventLoop`.

## Thread contexts, iteration, and waits

### Thread context inheritance (3.14.0)

On free-threaded builds, a new `threading.Thread` defaults to a copy of the context of the caller of `start()`. Other builds default to an empty context. Pass `context=contextvars.Context()` or `context=contextvars.copy_context()` when the behavior needs to be independent of `-X thread_inherit_context`.

### Context-local warning filters (3.14.0)

`warnings.catch_warnings()` stores filters in a context variable when `sys.flags.context_aware_warnings` is true, so concurrent uses can have independent filters. The flag defaults to true on free-threaded builds and false on other builds. Enable it at startup with `python -X context_aware_warnings=1 app.py`.

### Concurrent iteration (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

The `threading` module provides `serialize_iterator` and `synchronized_iterator()` for sharing iteration across threads. Use `threading.concurrent_tee()` when each consumer needs its own iterator over the same input.

### NaN timeouts on condition-based waits (2026-10-python-release-notes-2)

`threading.Condition.wait()` now raises `ValueError` for a NaN timeout. The same applies to blocking operations that use it, including `threading.Event.wait()`, `threading.Semaphore.acquire()`, and `queue.Queue.get()`.

### Locks during interpreter shutdown (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`threading.Lock` and `threading.RLock` acquisition can raise `PythonFinalizationError` during interpreter shutdown if Python detects that the acquisition would deadlock.

## Starting processes and handling worker failures

### Forkserver preload failures (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`multiprocessing.set_forkserver_preload(["package"], on_error="warn")` emits `ImportWarning` for preload import failures. Use `"fail"` to raise an exception or keep the default `"ignore"` to tolerate failures silently.

### Multiprocessing without a writable temporary directory (2026-10-python-release-notes-1)

`multiprocessing` defaults to `spawn` in environments where it would normally select `forkserver` but cannot find a writable temporary directory. This lets the default context start processes on a read-only filesystem.

### Interpreter options in multiprocessing children (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

The `spawn` and `forkserver` start methods now propagate all command-line `-X` options to child interpreters, including `context_aware_warnings`, `cpu_count`, and `thread_inherit_context`.

### Broken process pool futures (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

If a worker exits unexpectedly, each pending `ProcessPoolExecutor` future gets its own `BrokenProcessPool` instance. Handle it per future and avoid deduplicating pool failures by exception identity.

## Keeping decorated contexts active

### Context decorators on generators and coroutines (whatsnew-3.15)

`ContextDecorator` and `AsyncContextDecorator`, including context managers created with `@contextmanager` and `@asynccontextmanager`, now keep the context open during iteration or awaiting when used to decorate generators, coroutines, or async generators.
