---
name: python-knowledge-patch
description: Load when migrating to Python 3.13–3.15 or checking version-specific behavior, deprecations, and workflows in those releases.
---

# Python 3.13–3.15

## References

- [Build and distribution](references/build-and-distribution.md)
- [C API and extensions](references/c-api-and-extensions.md)
- [Concurrency and asyncio](references/concurrency-and-asyncio.md)
- [Data, I/O, and serialization](references/data-io-and-serialization.md)
- [Filesystems, operating systems, and platforms](references/filesystem-os-and-platforms.md)
- [Language and runtime](references/language-and-runtime.md)
- [Networking and security](references/networking-and-security.md)
- [Tooling, debugging, and testing](references/tooling-debugging-and-testing.md)
- [Typing and introspection](references/typing-and-introspection.md)

## Breaking changes and deprecations

### Asyncio task factories across patch releases
Version boundary: Changed in 3.13.3

The new `**kwargs` forwarding in `asyncio.create_task()`, `loop.create_task()`, and `TaskGroup.create_task()` broke the custom task factory contract in 3.13.3. Python 3.13.4 restored the previous factory contract for the remainder of the 3.13 series and kept support for passing extra keyword arguments to `Task` and custom factories.

Source: <https://docs.python.org/3/3.13.html>

### AST constructor defaults and validation
Version boundary: Changed in 3.13

Omitted optional, list, and `expr_context` fields default to `None`, `[]`, and `ast.Load()`, respectively. Missing required fields and unknown keyword arguments produce a `DeprecationWarning` and will raise an exception in 3.15. User-defined `ast.AST` subclasses opt in by defining `_field_types`.

Source: <https://docs.python.org/3/3.13.html>

### Copying and pickling itertools iterators
Version boundary: Removed in 3.14

Iterators from `itertools` no longer support `copy.copy()`, `copy.deepcopy()`, or pickling. These operations have emitted `DeprecationWarning` since 3.12.

Source: <https://docs.python.org/3/3.14.html>

### Nested argparse groups
Version boundary: Removed in 3.14

Calling `add_argument_group()` on an argument group now raises `ValueError`. On a mutually exclusive group, both `add_argument_group()` and `add_mutually_exclusive_group()` raise `ValueError`.

Source: <https://docs.python.org/3/3.14.html>

### SQLite connection and callback arguments
Version boundary: Changed in 3.15

All `sqlite3.connect()` parameters after `database` are keyword-only. The first three arguments of `Connection.create_function()` and `create_aggregate()`, and the first argument of `set_authorizer()`, `set_progress_handler()`, and `set_trace_callback()`, are positional-only.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Path component prefixes
Version boundary: Deprecated in 3.15.0a6

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` to find a shared prefix of whole path components.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Common workflows

### Declaring lazy imports
Version boundary: Added in 3.15

Use `lazy import` and `lazy from` at module scope to defer loading and any import error until the bound name is first used. Explicit lazy imports exclude `try`, `except`, and `finally` blocks, star imports, and future imports, while code that also runs on older Python versions can list fully qualified names in `__lazy_modules__` to make ordinary imports lazy on 3.15.

```python
__lazy_modules__ = ["json"]
import json
lazy from pathlib import Path
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Nested package resource paths
Version boundary: Changed in 3.13

`importlib.resources` accepts multiple positional path components in `is_resource()`, `path()`, and the binary and text variants of `open_*` and `read_*`. These functions are supported again, and the text variants now take `encoding` and `errors` by keyword.

```python
from importlib.resources import read_text

text = read_text("importlib", "resources", "__init__.py", encoding="utf-8")
```

Source: <https://docs.python.org/3/3.13.html>

### Live asyncio task graphs
Version boundary: Added in 3.14

Use `python -m asyncio ps PID` for a table of a running process’s tasks, coroutine stacks, and awaiters, or `python -m asyncio pstree PID` for a tree of the same relationships. If a cycle prevents tree construction, `pstree` reports an error and lists the cycle paths.

Source: <https://docs.python.org/3/3.14.html>
