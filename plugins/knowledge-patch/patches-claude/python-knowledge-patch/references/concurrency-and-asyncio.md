# Concurrency and asyncio

## Asyncio tasks and executors

### Asyncio task factories across patch releases
Version boundary: Changed in 3.13.3

The new `**kwargs` forwarding in `asyncio.create_task()`, `loop.create_task()`, and `TaskGroup.create_task()` broke the custom task factory contract in 3.13.3. Python 3.13.4 restored the previous factory contract for the remainder of the 3.13 series and kept support for passing extra keyword arguments to `Task` and custom factories.

Source: <https://docs.python.org/3/3.13.html>

### Live asyncio task graphs
Version boundary: Added in 3.14

Use `python -m asyncio ps PID` for a table of a running process’s tasks, coroutine stacks, and awaiters, or `python -m asyncio pstree PID` for a tree of the same relationships. If a cycle prevents tree construction, `pstree` reports an error and lists the cycle paths.

Source: <https://docs.python.org/3/3.14.html>

### Resuming completion iteration after cancellation
Version boundary: Changed in 3.15.1

An `asyncio.as_completed()` iterator continues to yield every awaitable after a pending iteration step is cancelled.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Default executors for asyncio
Version boundary: unversioned, documented as of 2026-12-21

`loop.set_default_executor()` now rejects `concurrent.futures.InterpreterPoolExecutor`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Asyncio streams and transports

### Asyncio TLS shutdown timeouts
Version boundary: Changed in 3.15.2

When the peer has sent EOF and leaves queued data unread, closing an `asyncio` TLS transport now honors `ssl_shutdown_timeout`. The transport aborts with `TimeoutError` when the timeout expires.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### UDP connection resets on the asyncio proactor loop
Version boundary: Changed in 3.15.2

`asyncio.ProactorEventLoop` now reports `ConnectionResetError` on UDP sockets, matching `asyncio.SelectorEventLoop`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Peer disconnects during asyncio stream closure
Version boundary: unversioned, documented as of 2026-12-21

`asyncio.StreamWriter.wait_closed()` now suppresses `BrokenPipeError`, `ConnectionResetError`, and `ConnectionAbortedError` when the peer closed the connection.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Subprocesses and pipes

### Waiting for asyncio subprocesses with open pipes
Version boundary: Changed in 3.15.0rc1

`asyncio.subprocess.Process.wait()` returns when the process exits, even if a descendant inherited one of its pipes and is still holding it open.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Pipe read errors from Windows subprocesses
Version boundary: unversioned, documented as of 2026-12-21

On Windows, `subprocess.Popen.communicate()` now propagates read errors, such as `UnicodeDecodeError`, to the caller when a timeout is used or more than one stream is a pipe. On all platforms, a read failure closes the affected pipe.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Multiprocessing and shared memory

### Forkserver preload failures

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0a6

`multiprocessing.set_forkserver_preload(["my_module"], on_error="warn")` emits `ImportWarning` if a preload import fails. The default `"ignore"` suppresses the failure and `"fail"` raises the exception.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Multiprocessing without a writable temporary directory
Version boundary: Changed in 3.15.1

When no temporary directory is writable, `multiprocessing` defaults to `spawn` where it would otherwise default to `forkserver`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Interpreter options in multiprocessing children
Version boundary: Changed in 3.15.0a8

`multiprocessing` now propagates every Python command-line `-X` option to children started with `spawn` or `forkserver`, including options such as `lazy_imports` and `warn_default_encoding` that were previously omitted.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Managed set proxy registration
Version boundary: unversioned, documented as of 2026-12-21

The proxy returned by `multiprocessing.managers.SyncManager.set()` is now registered as a `collections.abc.MutableSet`. This replaces its `MutableMapping` registration.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Lifetime of shared-memory buffer views
Version boundary: Changed in 3.15.3

An exported `multiprocessing.shared_memory.SharedMemory.buf` stays usable after the `SharedMemory` object is garbage collected.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Threading, timeouts, and locale

### NaN timeouts on condition-based waits
Version boundary: Changed in 3.15.2

`threading.Condition.wait()` raises `ValueError` for a NaN timeout. This also applies to blocking calls built on it, including `threading.Event.wait()`, `threading.Semaphore.acquire()`, and `queue.Queue.get()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Locale changes visible to other threads
Version boundary: Changed in 3.14

`locale.nl_langinfo()` now temporarily sets `LC_CTYPE` in some cases. Other threads can observe the temporary locale change.

Source: <https://docs.python.org/3/3.14.html>
