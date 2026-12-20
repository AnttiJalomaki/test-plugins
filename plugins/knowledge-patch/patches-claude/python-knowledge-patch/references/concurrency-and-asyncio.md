# Concurrency and asyncio

## Asyncio and context managers

### Resuming completion iteration after cancellation
Version boundary: Changed in 3.15.1

An `asyncio.as_completed()` iterator continues to yield every awaitable after a pending iteration step is cancelled.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Asyncio TLS shutdown timeouts
Version boundary: Changed in 3.15.2

When the peer has sent EOF and leaves queued data unread, closing an `asyncio` TLS transport now honors `ssl_shutdown_timeout`. The transport aborts with `TimeoutError` when the timeout expires.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### UDP connection resets on the asyncio proactor loop
Version boundary: Changed in 3.15.2

`asyncio.ProactorEventLoop` now reports `ConnectionResetError` on UDP sockets, matching `asyncio.SelectorEventLoop`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Waiting for asyncio subprocesses with open pipes
Version boundary: Changed in 3.15.0rc1

`asyncio.subprocess.Process.wait()` returns when the process exits, even if a descendant inherited one of its pipes and is still holding it open.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Context decorators on generators and coroutines
Version boundary: Changed in 3.15

`ContextDecorator` and `AsyncContextDecorator`, including decorators made with `contextmanager()` and `asynccontextmanager()`, now keep the context open across iteration or `await` when decorating generator, async generator, or coroutine functions.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Processes and threads

### Multiprocessing without a writable temporary directory
Version boundary: Changed in 3.15.1

When no temporary directory is writable, `multiprocessing` defaults to `spawn` where it would otherwise default to `forkserver`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Interpreter options in multiprocessing children
Version boundary: Changed in 3.15.0a8

`multiprocessing` now propagates every Python command-line `-X` option to children started with `spawn` or `forkserver`, including options such as `lazy_imports` and `warn_default_encoding` that were previously omitted.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### NaN timeouts on condition-based waits
Version boundary: Changed in 3.15.2

`threading.Condition.wait()` raises `ValueError` for a NaN timeout. This also applies to blocking calls built on it, including `threading.Event.wait()`, `threading.Semaphore.acquire()`, and `queue.Queue.get()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Locale changes visible to other threads
Version boundary: Changed in 3.14

`locale.nl_langinfo()` now temporarily sets `LC_CTYPE` in some cases. Other threads can observe the temporary locale change.

Source: <https://docs.python.org/3/3.14.html>

## 3.15.0b3 (2026-06-23)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

### Forkserver preload failures
Version boundary: Added in 3.15.0a6

`multiprocessing.set_forkserver_preload(["my_module"], on_error="warn")` emits `ImportWarning` if a preload import fails. The default `"ignore"` suppresses the failure and `"fail"` raises the exception.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
