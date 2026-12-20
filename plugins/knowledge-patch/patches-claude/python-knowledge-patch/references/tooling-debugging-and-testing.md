# Tooling, debugging, and testing

## Monitoring and profiling

### Local monitoring event restrictions
Version boundary: Changed in 3.13.0a1

Enable events such as `RAISE` and `EXCEPTION_HANDLED` with `sys.monitoring.set_events()`. Passing a non-local event to `set_local_events()` raises an exception, and returning `sys.monitoring.DISABLE` for an event that cannot be disabled locally raises `ValueError`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Separate monitoring events for each branch arm
Version boundary: Deprecated in 3.14.0a4

`sys.monitoring.events.BRANCH` is deprecated. Use the local events `BRANCH_LEFT` and `BRANCH_RIGHT` so coverage tools can disable monitoring for each arm independently.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Deterministic profiling imports
Version boundary: Changed in 3.15

Deterministic profiling now lives in `profiling.tracing`, with `cProfile` retained as a compatibility alias. Use the compatible `profiling.tracing` API in place of `profile`, which is deprecated and will be removed in 3.17.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Sampling profiler commands
Version boundary: Added in 3.15

The `profiling.sampling` CLI can `attach` to a PID, `run` a script or module, or `dump` a one-shot stack snapshot. Sampling defaults to wall time and also supports `--mode cpu`, `--mode gil`, and `--mode exception`, while `dump --async-aware` shows asyncio task stacks.

```sh
python -m profiling.sampling run -m timeit
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Binary sampling profile compatibility
Version boundary: Changed in 3.15.0b4

`profiling.sampling` now stores binary profile sample counts as 64-bit integers, making earlier binary recordings incompatible. `--binary` rejects `--async-aware` until the format supports async task data.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Linux perf without frame pointers
Version boundary: Added in 3.13.0b1

Use `python -X perf_jit script.py` or set `PYTHON_PERF_JIT_SUPPORT` to enable Python profiling through Linux perf’s JIT support on builds without frame pointers.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Debugging and formatting

### Quitting an inline debugger session
Version boundary: Changed in 3.14

Quitting `pdb` in inline mode prompts for confirmation. Replying with `y`, `Y`, Enter, or EOF confirms the quit and calls `sys.exit()`.

Source: <https://docs.python.org/3/3.14.html>

### Exception type names in captured tracebacks
Version boundary: Deprecated in 3.13.0a3

`traceback.TracebackException.exc_type` is deprecated. Use `exc_type_str` when you need the exception type name for display.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Pretty-printer formatting defaults
Version boundary: Changed in 3.15.0b1

`pprint` defaults to `indent=4` and `width=88`. The default `compact=False` layout starts a new line after opening brackets and parentheses and indents the contents. It replaces the prerelease `expand=True` option.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Warnings and tests

### Regular expressions in startup warning filters
Version boundary: Changed in 3.15

In `-W` and `PYTHONWARNINGS`, surround the message or module field with `/` to interpret that field as a regular expression. Code calling compilation or parsing APIs such as `compile()` and `ast.parse()` can supply a module name for unambiguous module-based filtering of syntax warnings.

```sh
python -W 'ignore:/^legacy /:DeprecationWarning:/^mypkg\./' app.py
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Warnings inside unittest assertions
Version boundary: Changed in 3.15

`assertWarns()` and `assertWarnsRegex()` now let nonmatching warnings through and support nested warning assertion contexts. Use additional warning assertions or warning filters for warnings that were previously swallowed.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Command-line tools

### Complete path prefixes in `compileall`
Version boundary: Changed in 3.13.0a2

`compileall` strips `stripdir` from the source path recorded in a `.pyc` file only when the entire prefix matches. A mismatch emits a warning and leaves the path intact.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### `argparse` destinations for single-dash long options
Version boundary: Changed in 3.15

`add_argument("-f", "-foo")` now infers `dest="foo"`. Pass `dest="f"` explicitly to preserve the previous attribute name.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Argument suggestions enabled by default
Version boundary: Changed in 3.15.0a2

`argparse.ArgumentParser` now defaults to `suggest_on_error=True`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Logging

### Syslog address resolution
Version boundary: Changed in 3.15.1

`logging.handlers.SysLogHandler` can be created even if its address cannot be resolved. It retries resolution when a record is emitted.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Stream argument on custom logging handlers
Version boundary: Deprecated in 3.14.0b1

Custom logging handlers using a `strm` parameter should rename it to `stream`. Support for `strm` is scheduled for removal in Python 3.16.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## 3.15.0b3 (2026-06-23)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

### Per-code monitoring of global events
Version boundary: Changed in 3.15.0b1

Global `sys.monitoring` events can be enabled and disabled per code object. Returning `sys.monitoring.DISABLE` from a callback disables the event for the entire code object for the current tool.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
