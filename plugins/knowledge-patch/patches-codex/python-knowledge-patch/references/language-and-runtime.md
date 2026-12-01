# Language and runtime

## Comprehensions, methods, classes, and exceptions

### `locals()` in module and class comprehensions (whatsnew-3.13)

A comprehension at module or class scope has its own view of `locals()` again. To use the enclosing namespace, pass it through the outermost iterable, as in `[ns['value'] for ns in (locals(),)]` when the enclosing scope defines `value`.

### Partial objects used as methods (whatsnew-3.13)

Using a `functools.partial` object as a method can emit `FutureWarning`. Declare the class attribute as `callback = staticmethod(partial(func, arg))` to preserve calls that pass only the explicitly supplied arguments.

### Slots on tuple subclasses (whatsnew-3.15)

Tuple subclasses, including subclasses of classes created by `collections.namedtuple()`, can declare nonempty `__slots__`. The special `__dict__` and `__weakref__` slots can now be declared on any class.

### Unpacking in comprehensions (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Unpack each iteration's result directly in a comprehension. Use `[*chunk for chunk in [[1, 2], [3]]]` to flatten sequences or `{**part for part in [{"a": 1}, {"b": 2}]}` to merge mappings.

### Signed literals in match patterns (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`case +1:` now accepts an explicit unary plus. Use a single sign on the imaginary part of a complex literal pattern, as in `case 1+1j:`.

### Callable exception-group predicates (3.13.0)

`BaseExceptionGroup.split()` and `.subgroup()` accept callable instances and bound methods as predicates. For example, `group.split(selected_errors.__contains__)` separates exceptions found in a collection.

### Named sentinels (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Define `MISSING = sentinel("MISSING")` at module scope and compare with `value is MISSING`. Pass `repr="<missing>"` to customize its displayed representation. C extensions can test for this type with `PySentinel_Check()` or `PySentinel_CheckExact()`.

## Startup paths and package entry points

### Hidden `.pth` startup files (3.13.0)

`site` skips `.pth` files whose names start with a dot or whose filesystem attributes mark them hidden.

### Package startup configuration (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `<name>.start` files for package startup entry points alongside `<name>.pth` path files. To collect startup configuration across several directories before running it, create a `site.StartupState()`, call its `addsitedir()`, `addusersitepackages()`, or `addsitepackages()` methods, then call `process()`.

### Migrating executable `.pth` lines (whatsnew-3.15)

Put a no-argument entry point such as `mypkg.startup:initialize` in `mypkg.start`. A matching `.start` file suppresses executable `import` lines in `mypkg.pth` while the path entries still extend `sys.path`.

### Startup path configuration (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

A `._pth` file suppresses the user site-packages directory even if the file contains `import site`. Use `python -X pathconfig_warnings=0 app.py` to suppress warnings from module search path initialization.

## Lazy imports and custom loaders

### Explicit lazy imports (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `lazy import json` or `lazy from decimal import Decimal` at module scope to defer loading until the imported name is first used. Set `PYTHON_LAZY_IMPORTS=all` to opt into automatic lazy imports. `sys.lazy_modules` is a set, and beta 3 removes the `none` mode.

### Selective lazy imports (whatsnew-3.15)

Set `__lazy_modules__` to a container of fully qualified module names to defer regular imports and their errors until first use. Call `sys.set_lazy_imports_filter()` with a callback `(importing, imported, fromlist)` that returns `False` for imports that must load eagerly.

```python
__lazy_modules__ = {"json"}
import json
```

### Lazy imports and module attribute hooks (2026-10-python-release-notes-1)

Module attribute lookup resolves an existing lazy import before consulting the module's `__getattr__()` fallback, so the hook can no longer shadow that import.

### Custom import finder discovery (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Implement `discover()` in a custom `importlib.abc.MetaPathFinder` or `PathEntryFinder` to enumerate module or submodule names for imports backed by sources such as a database.

### Legacy import loaders (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

The import system and its loaders drop `load_module()`. Custom loaders should implement `exec_module()` and use the module spec for import metadata. Read the cached bytecode path from `module.__spec__.cached` because import no longer sets `module.__cached__`.

### Missing distribution metadata (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Handle `importlib.metadata.MetadataNotFound` when a distribution's metadata file is missing. Access through properties such as `Distribution.name` and `Distribution.requires` can surface the same exception.

### Imports across threads (2026-10-python-release-notes-2)

Python 3.15.2 fixes spurious deadlocks and `ImportError` during concurrent first-time submodule imports. In a cross-thread circular import, `importlib.import_module()` can return a partially initialized module, matching the `import` statement.

## Package resources and ZIP imports

### Nested package resource paths (whatsnew-3.13)

`importlib.resources` functions such as `read_text()` and `open_binary()` accept separate path components for nested resources. When supplying multiple components to a text helper, pass `encoding` and `errors` by keyword.

```python
from importlib.resources import read_text

text = read_text("my_package", "templates", "report.txt", encoding="utf-8")
```

### Package anchors for resource lookup (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`importlib.resources.files()` drops the deprecated `package=` keyword. Pass the anchor positionally or use `files(anchor='mypackage')`.

### Zstandard ZIP imports (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`zipimport` supports modules stored in ZIP entries compressed with Zstandard. Use a compression method supported by the oldest interpreter that needs to import the archive.

### Malformed UTF-8 filenames in ZIP imports (2026-10-python-release-notes-2)

`zipimport.zipimporter` now raises `zipimport.ZipImportError` for a filename flagged as UTF-8 whose bytes are invalid UTF-8.

## Interpreter flags and warning filters

### Interpreter flag snapshots (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`sys.set_int_max_str_digits()` and the embedding API `PyConfig_Set()` replace `sys.flags` when updating it. Read `sys.flags` again after changing the configuration to get the new values.

### Syntax checking with `-O` (whatsnew-3.14)

Optimized builds now catch invalid syntax even inside assertions that optimization removes. For example, `python -O -c 'assert await 1'` raises `SyntaxError` because the `await` occurs outside an async function.

### Byte comparison warning flags (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

The `-b` and `-bb` command-line options are deprecated and scheduled to stop taking effect in Python 3.17.

### Regular expressions in startup warning filters (whatsnew-3.15)

Surround the message or module field with `/` to make `-W` and `PYTHONWARNINGS` interpret that field as a regular expression. For example, `python -W 'ignore:/^legacy /:DeprecationWarning' app.py` filters deprecation warnings whose message starts with `legacy `.

### Module names for syntax warning filters (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Pass a module name when compiling or parsing source if warning filters need to match its import name. `compile()`, `ast.parse()`, `symtable.symtable()`, and `InspectLoader.source_to_code()` now accept a module name for this purpose.

## Code objects, execution states, and collection

### Code object line tables (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`code.co_lnotab` was removed. Use `code.co_lines()` to iterate over bytecode offset ranges and their source line numbers.

### Generator and coroutine states (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Generators, coroutines, and async generators expose `gi_state`, `cr_state`, and `ag_state`, respectively. These attributes return the same state strings as the corresponding `inspect` helpers, such as `GEN_RUNNING`.

### Garbage collection across 3.14 releases (whatsnew-3.14)

Python 3.14.0–3.14.4 use an incremental collector with two generations, and `gc.collect(1)` runs an increment. Python 3.14.5 restores the three-generation collector from 3.13, where `gc.collect(1)` collects through generation 1.

### Garbage collection statistics (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`gc.get_stats()` and the information passed to `gc.callbacks` expose `candidates` for the number of objects considered for collection and `duration` for the time spent collecting.

### Hashing deeply nested containers (2026-10-python-release-notes-2)

Hashing deeply nested `tuple` or `frozendict` objects can now raise `RecursionError`.
