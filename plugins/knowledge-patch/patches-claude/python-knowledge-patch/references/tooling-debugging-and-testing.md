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

### Per-code monitoring of global events

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0b1

Global `sys.monitoring` events can be enabled and disabled per code object. Returning `sys.monitoring.DISABLE` from a callback disables the event for the entire code object for the current tool.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Linux perf without frame pointers
Version boundary: Added in 3.13.0b1

Use `python -X perf_jit script.py` or set `PYTHON_PERF_JIT_SUPPORT` to enable Python profiling through Linux perf’s JIT support on builds without frame pointers.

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

### Native stack traces through JIT frames
Version boundary: Added in 3.15

On supported Linux ELF platforms, the JIT makes unwind information for generated code available to GDB. Tools using GNU `backtrace()` can also unwind through JIT frames when libgcc frame registration is available.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## AST, bytecode, and source locations

### AST constructor defaults and validation
Version boundary: Changed in 3.13

Omitted optional, list, and `expr_context` fields default to `None`, `[]`, and `ast.Load()`, respectively. Missing required fields and unknown keyword arguments produce a `DeprecationWarning` and will raise an exception in 3.15. User-defined `ast.AST` subclasses opt in by defining `_field_types`.

Source: <https://docs.python.org/3/3.13.html>

### Optional arguments to `dis.stack_effect()`
Version boundary: Changed in 3.13.0a1

When an opcode takes an argument, omitting `oparg` computes the stack effect for `oparg=0`. An argument supplied for an opcode that takes none is ignored.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Inline caches in disassembled instructions
Version boundary: Changed in 3.13

`dis.get_instructions()` now exposes cache entries through `Instruction.cache_info`. Consumers of the iterator no longer receive separate cache instructions, and the deprecated `show_caches` argument to this function has no effect.

Source: <https://docs.python.org/3/3.13.html>

### Legacy code-object line tables
Version boundary: Removed in 3.15.0b1

Code objects no longer expose the deprecated `co_lnotab` attribute. `co_lines()` provides bytecode ranges and their source line numbers.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Complete path prefixes in `compileall`
Version boundary: Changed in 3.13.0a2

`compileall` strips `stripdir` from the source path recorded in a `.pyc` file only when the entire prefix matches. A mismatch emits a warning and leaves the path intact.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Source lookup for ZIP imports
Version boundary: Changed in 3.15.1

`linecache` can read a module's source using only its filename when the module was imported from a ZIP archive on `sys.path`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Shell, debugger, and display

### Detecting the readline backend
Version boundary: Added in 3.13.0a3

Use `readline.backend` to select backend-specific configuration. Its value is `"editline"` for libedit or `"readline"` for GNU Readline.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Tab completion for imported names
Version boundary: Added in 3.15

The interactive shell completes attributes in `from ... import` statements. It imports standard-library modules automatically to get their attributes and offers to import other modules on a second Tab press.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Quitting an inline debugger session
Version boundary: Changed in 3.14

Quitting `pdb` in inline mode prompts for confirmation. Replying with `y`, `Y`, Enter, or EOF confirms the quit and calls `sys.exit()`.

Source: <https://docs.python.org/3/3.14.html>

### Pretty-printer formatting defaults
Version boundary: Changed in 3.15.0b1

`pprint` defaults to `indent=4` and `width=88`. The default `compact=False` layout starts a new line after opening brackets and parentheses and indents the contents. It replaces the prerelease `expand=True` option.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Command-line parsing

### Nested argparse groups
Version boundary: Removed in 3.14

Calling `add_argument_group()` on an argument group now raises `ValueError`. On a mutually exclusive group, both `add_argument_group()` and `add_mutually_exclusive_group()` raise `ValueError`.

Source: <https://docs.python.org/3/3.14.html>

### `argparse` destinations for single-dash long options
Version boundary: Changed in 3.15

`add_argument("-f", "-foo")` now infers `dest="foo"`. Pass `dest="f"` explicitly to preserve the previous attribute name.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Argument suggestions enabled by default
Version boundary: Changed in 3.15.0a2

`argparse.ArgumentParser` now defaults to `suggest_on_error=True`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Warnings, tracebacks, and logging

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

### Exception type names in captured tracebacks
Version boundary: Deprecated in 3.13.0a3

`traceback.TracebackException.exc_type` is deprecated. Use `exc_type_str` when you need the exception type name for display.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Stream argument on custom logging handlers
Version boundary: Deprecated in 3.14.0b1

Custom logging handlers using a `strm` parameter should rename it to `stream`. Support for `strm` is scheduled for removal in Python 3.16.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Syslog address resolution
Version boundary: Changed in 3.15.1

`logging.handlers.SysLogHandler` can be created even if its address cannot be resolved. It retries resolution when a record is emitted.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Argument Clinic

### Phasing in Argument Clinic calling conventions
Version boundary: Added in 3.13.0a1

Use `/ [from 3.15]` to phase in positional-only parameters before the marker, or `* [from 3.15]` to phase in keyword-only parameters after it. Clinic generates deprecation warnings for calls that use the old convention.

```c
/*[clinic input]
module example
example.render
    value: object
    * [from 3.15]
    compact: bool = False

Render a value.
[clinic start generated code]*/
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Previewing Argument Clinic changes
Version boundary: Added in 3.15.1

Argument Clinic's `--dry-run` lists the files it would change. Its `--diff` prints a unified diff to standard output. Neither option modifies files.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
