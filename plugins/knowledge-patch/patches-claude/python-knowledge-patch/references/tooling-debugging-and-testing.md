# Tooling, debugging, and testing

## Command-line parsing and utilities

### Parser program names

*(3.14.0)*

`argparse.ArgumentParser` now derives its default `prog` from the invocation, so help for a module can show `python -m package.module`. A parent parser's custom `usage` has no effect on a subparser's default `prog`. Pass `prog=` explicitly to keep help output stable.

### Nested argument groups

*(whatsnew-3.14)*

`argparse` now raises `ValueError` when `add_argument_group()` is called on an argument group, or when either group-creation method is called on a mutually exclusive group. Create display groups on the parser and place a mutually exclusive group inside a display group when needed.

### Single-dash options in `argparse`

*(whatsnew-3.15)*

`parser.add_argument('-f', '-foo')` now infers `dest='foo'`, so pass `dest='f'` if callers expect the previous namespace attribute. `BooleanOptionalAction` also supports single-dash long options and alternate prefix characters.

### `argparse` suggestions by default

*(whatsnew-3.15)*

`ArgumentParser` now defaults to `suggest_on_error=True`. Pass `suggest_on_error=False` when you need to suppress suggestions for mistyped arguments.

### Optional arguments and ordered parsing in getopt

*(3.14.0)*

Use `getopt.getopt(["--color"], "", ["color=?"])` to declare a long option with an optional value. For short options, append two colons, as in `"c::"`. Prefix the short-option specification with `-` in `getopt.gnu_getopt()` to return intermixed options and non-option arguments in input order.

### MIME-type command exit statuses

*(whatsnew-3.14)*

The public `python -m mimetypes` CLI exits with `1` for a failed lookup and `2` for invalid command-line arguments. Read error messages from stderr.

## Debugger, console, and source lookup

### Post-mortem exception chains in `pdb`

*(3.13.0)*

Use `exceptions` to navigate chained exceptions in a post-mortem session. `p $_exception` prints the exception in the current debugging context.

### Reused inline debugger sessions

*(whatsnew-3.14)*

`breakpoint()` and `pdb.set_trace()` reuse the most recent `Pdb` instance that called `set_trace()`, preserving its displays and commands. Inline breakpoints stop in the calling frame even if that frame matches the debugger’s `skip` pattern.

### Local exit from an embedded console

*(3.13.0)*

`code.interact(local_exit=True)` lets `exit()` and `quit()` return control to the caller with `sys.stdin` still open.

### PyREPL prompt conversion

*(2026-10-python-release-notes-2)*

PyREPL converts `sys.ps1` and `sys.ps2` to strings before displaying them. If conversion raises, it uses the default prompts.

### Source lines for ZIP imports

*(2026-10-python-release-notes-1)*

For a module imported from a ZIP archive on `sys.path`, `linecache.getline(module.__file__, lineno)` can retrieve the source line using the filename alone. The same lookup works for tools such as `pdb` and `doctest` when they have only the filename.

### Recovery from corrupt IDLE settings

*(2026-10-python-release-notes-1)*

If IDLE cannot parse a user configuration file, it renames the file with a `.bad` suffix, starts with defaults, and lists the affected files in a warning.

## Profiling, timing, and async diagnostics

### Deterministic profiling

*(whatsnew-3.15)*

`profiling.tracing` contains the deterministic profiler and `cProfile` remains an alias. Migrate from `profile` to `profiling.tracing` before `profile` is removed in 3.17.

### Sampling captures and views

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `python -m profiling.sampling` to sample Python processes. The `dump` subcommand takes one stack snapshot. Use `--subprocesses` to collect separate profiles for spawned Python processes, `--live` for an interactive view, `--jsonl` for line-delimited data, or `--binary` to save a capture for the `replay` subcommand.

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Beta 4 changed the binary profile format, so recreate captures made with earlier prereleases for replay on later builds. For async-aware capture, use `--gecko --async-aware` because `--binary` rejects `--async-aware`.

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Use `--opcodes` to record the active bytecode instruction in supported output formats, `--heatmap` for line-level sampling, and `--diff-flamegraph` to compare two profiling runs.

### Timing calibration

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`timeit.Timer.autorange()` can use a configurable target duration. From the command line, run `python -m timeit --target-time 0.5 'sum(range(100))'` to set the calibration target to half a second.

### Import timing for cached modules

*(whatsnew-3.14)*

Use `python -X importtime=2 -c 'import json; import json'` to include imports of modules that are already loaded. Those rows contain `cached` in both timing columns, so import timing parsers must accept text there.

### Asyncio await graphs

*(whatsnew-3.14)*

Run `python -m asyncio ps PID` for a task table with coroutine stacks and awaiters, or `python -m asyncio pstree PID` for the tree. The tree command reports the paths of any await cycles it finds, and code running in the process can use `asyncio.capture_call_graph()` or `asyncio.print_call_graph()`.

### Limiting faulthandler thread dumps

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Pass `max_threads=` to `faulthandler.dump_traceback()`, `dump_traceback_later()`, `enable()`, or `register()` to cap the number of thread tracebacks emitted. For example, call `faulthandler.dump_traceback(max_threads=16)`.

## Bytecode, warnings, and monitoring

### Disassembly offsets and caches

*(whatsnew-3.13)*

`dis` now displays logical labels for jump targets and exception handlers. Add offsets with `python -m dis -O script.py` or `dis.dis(func, show_offsets=True)`. In `dis.get_instructions()`, inspect `Instruction.cache_info` for inline caches. That iterator now ignores the deprecated `show_caches` argument.

### Code object line tables

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`code.co_lnotab` was removed. Use `code.co_lines()` to iterate over bytecode offset ranges and their source line numbers.

### Regular expressions in startup warning filters

*(whatsnew-3.15)*

Surround the message or module field with `/` to make `-W` and `PYTHONWARNINGS` interpret that field as a regular expression. For example, `python -W 'ignore:/^legacy /:DeprecationWarning' app.py` filters deprecation warnings whose message starts with `legacy `.

### Module names for syntax warning filters

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Pass a module name when compiling or parsing source if warning filters need to match its import name. `compile()`, `ast.parse()`, `symtable.symtable()`, and `InspectLoader.source_to_code()` now accept a module name for this purpose.

### Per-code exception monitoring

*(whatsnew-3.15)*

`sys.monitoring` can enable `PY_THROW`, `PY_UNWIND`, `RAISE`, `EXCEPTION_HANDLED`, and `RERAISE` per code object. Returning `sys.monitoring.DISABLE` from a callback now disables that event for the tool across the code object.

## Logging lifetimes and failures

### Queue listener lifetime

*(3.14.0)*

`logging.handlers.QueueListener` supports `with listener:` to start the listener on entry and stop it on exit. Enter with a stopped listener, since starting a listener that is already running now raises `RuntimeError`.

### Timed log rotation and backup handling

*(3.13.0)*

`logging.handlers.TimedRotatingFileHandler` can identify backups for deletion when a deterministic `namer` leaves the timestamp intact. Rollover also preserves an existing backup when a repeated time produces the same destination name.

*(2026-10-python-release-notes-2)*

`logging.handlers.TimedRotatingFileHandler` continues scheduling rollovers after a failed rollover or a backup filename collision, such as one caused by a daylight saving time change.

### Log file open failures

*(2026-10-python-release-notes-1)*

During logging, `logging.FileHandler` and `logging.handlers.WatchedFileHandler` now honor `logging.raiseExceptions` when opening a log file fails.

### Syslog hostname resolution

*(2026-10-python-release-notes-1)*

`logging.handlers.SysLogHandler` can be created even if the configured hostname cannot be resolved. It retries resolution when emitting a record.

## Tests and C tooling

### Skipped doctests

*(3.13.0)*

`doctest.DocTestRunner.run()` reports the skipped-example count as `result.skipped`. A `DocTestCase` with every example skipped is reported as skipped by `unittest`.

### Abstract unittest classes

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`unittest` loaders skip abstract `TestCase` subclasses. Keep shared tests in an abstract base and implement its abstract methods in the concrete classes you want to discover.

### Warnings inside unittest assertions

*(whatsnew-3.15)*

`assertWarns()` and `assertWarnsRegex()` let warnings outside the expected category or pattern surface. Nest warning assertions when a call is expected to emit several warnings.

### Previewing Argument Clinic changes

*(2026-10-python-release-notes-1)*

Run Argument Clinic with `--dry-run` to list files it would change, or use `--diff` to print the proposed changes as a unified diff on standard output.
