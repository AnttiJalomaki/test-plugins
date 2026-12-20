# Language and runtime

## Scopes, comprehensions, and functions

### `locals()` in module and class comprehensions
Version boundary: Changed in 3.13

Calling `locals()` inside a comprehension at module or class scope behaves as if the comprehension ran in a nested function. The result excludes the containing scope's locals, including when the comprehension runs through `exec()` or `eval()`.

Source: <https://docs.python.org/3/3.13.html>

### Unpacking in comprehensions
Version boundary: Added in 3.15

Use `*` to flatten list and set comprehensions or generator expressions, including asynchronous generator expressions. Use `**` in a dictionary comprehension to merge mappings, with later values replacing earlier values for the same key.

```python
items = [*part for part in [[1, 2], [3]]]
values = (*part for part in [[1, 2], [3]])
merged = {**part for part in [{"x": 1}, {"x": 2}]}
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Keyword-only defaults when constructing functions
Version boundary: Added in 3.13.0a3

Pass `kwdefaults` to `types.FunctionType` to supply defaults for the constructed function’s keyword-only parameters.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Context decorators on generators and coroutines
Version boundary: Changed in 3.15

`ContextDecorator` and `AsyncContextDecorator`, including decorators made with `contextmanager()` and `asynccontextmanager()`, now keep the context open across iteration or `await` when decorating generator, async generator, or coroutine functions.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Lazy imports

### Declaring lazy imports
Version boundary: Added in 3.15

Use `lazy import` and `lazy from` at module scope to defer loading and any import error until the bound name is first used. Explicit lazy imports exclude `try`, `except`, and `finally` blocks, star imports, and future imports, while code that also runs on older Python versions can list fully qualified names in `__lazy_modules__` to make ordinary imports lazy on 3.15.

```python
__lazy_modules__ = ["json"]
import json
lazy from pathlib import Path
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Lazy import settings

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0b2

`sys.lazy_modules` is a set. With `PYTHON_LAZY_IMPORTS=all`, imports work in code passed to `exec()` inside a function. Python 3.15.0b3 drops support for the `none` mode, including `-X lazy_imports=none`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Resolving lazy submodule imports
Version boundary: Changed in 3.15.0rc3

Lazily imported sibling submodules resolve independently. `lazy import pkg.sub as alias` binds the actual submodule and raises `ModuleNotFoundError` at resolution if there is no such submodule, even if `pkg` exposes an attribute named `sub`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Resolved entries in `sys.lazy_modules`
Version boundary: Changed in 3.15.0rc3

A lazy import of an already loaded module leaves no entry in `sys.lazy_modules`. When `lazy from pkg import attr` resolves, Python removes the `pkg.attr` entry.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Module attribute hooks and lazy imports
Version boundary: Changed in 3.15.1

A module's own lazy imports resolve before its module-level `__getattr__()` can shadow them.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Package startup and distribution metadata

### Package startup configuration

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0b1

PEP 829 adds `<name>.start` files alongside `<name>.pth` files to replace `import` lines in the latter. As of 3.15.0b2, use `site.StartupState` to gather startup files with `addsitedir()`, `addusersitepackages()`, or `addsitepackages()` before running their code with `process()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Variables available to legacy `.pth` code
Version boundary: Changed in 3.15.0b3

`site` again supplies `sitedir` when executing `.pth` code, restoring compatibility with setuptools `-nspkg.pth` files. Python 3.15.0rc2 also restores `fullname` for `.pth` files generated before 3.15.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### End of import lines in .pth files
Version boundary: Changed in 3.18

Python is scheduled to start silently ignoring `import` lines in `.pth` files in 3.18.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Required encoding for .pth files
Version boundary: Changed in 3.20

Python is scheduled to stop decoding `.pth` files in the locale encoding by default in 3.20. Those files must then be encoded in `utf-8-sig`.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Missing distribution metadata
Version boundary: Changed in 3.15

`importlib.metadata.metadata()` and `Distribution.metadata` raise `MetadataNotFound` when a distribution metadata directory lacks its metadata file. Previously these reads returned an empty `PackageMetadata` object.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Garbage collection and interpreter flags

### Generation-1 garbage collection across patch releases
Version boundary: Changed in 3.14.0

In 3.14.0 through 3.14.4, `gc.collect(1)` performs an increment of collection. Python 3.14.5 restores the 3.13 generational collector, so `gc.collect(1)` again collects generation 1.

Source: <https://docs.python.org/3/3.14.html>

### Replacing the interpreter flags object

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0b3

`sys.set_int_max_str_digits()` and the C API's `PyConfig_Set()` replace `sys.flags` with a new object. Read `sys.flags` again after either call to see the updated flags.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Copying, pickling, and identity

### Copying and pickling itertools iterators
Version boundary: Removed in 3.14

Iterators from `itertools` no longer support `copy.copy()`, `copy.deepcopy()`, or pickling. These operations have emitted `DeprecationWarning` since 3.12.

Source: <https://docs.python.org/3/3.14.html>

### Built-in named sentinels
Version boundary: Added in 3.15

`sentinel` creates unique values that preserve identity when copied and can appear directly in union annotations. A sentinel can be pickled when it is importable by module and name.

```python
MISSING = sentinel("MISSING")
value: str | MISSING = MISSING
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Copying weak sets
Version boundary: unversioned, documented as of 2026-12-21

`copy.copy()` and `copy.deepcopy()` now raise `TypeError` for `weakref.WeakSet`. Use the weak set’s `copy()` method.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Text, regular expressions, and dates

### Unicode grapheme boundaries

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0a5

`unicodedata.iter_graphemes(text)` iterates over grapheme clusters using Unicode Standard Annex #29. For example, `list(unicodedata.iter_graphemes("e\u0301"))` returns one cluster containing both code points.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Explicit regular expression prefix matching

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Deprecated in 3.15.0b1

`re.match()` and `re.Pattern.match()` are soft deprecated in favor of `re.prefixmatch()` and `re.Pattern.prefixmatch()`, which were added in 3.15.0a7.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Whitespace in t-string interpolation expressions
Version boundary: Changed in 3.15.0rc3

`string.templatelib.Interpolation.expression` preserves trailing whitespace before the closing `}` or the `!`, `:`, or `=` delimiter. An explicit line continuation following the debug `=` belongs to the debug text.

```python
assert t"{42 }".interpolations[0].expression == "42 "
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Day-of-month parsing without a year

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0b1

`strptime()` raises `ValueError` when the format includes `%d` without a year directive. A yearless `%e` emits `DeprecationWarning`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
