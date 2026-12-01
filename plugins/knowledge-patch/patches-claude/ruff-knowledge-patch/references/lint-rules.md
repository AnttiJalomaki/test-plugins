# Lint rules

Parenthetical labels identify source batches; release-specific and preview conditions remain in the guidance.

## Rules available without preview

### Newly stable lint rules and fixes

(0.9.0)

`A006` (builtin-shadowing lambda arguments), `FURB188` (use `removeprefix` or `removesuffix`), `PLR1716` (chained comparisons), `RUF032` (decimal from float literal), `RUF033` (defaults in `__post_init__`), and `RUF034` (useless conditional expression) can run without preview. The union fixes for `PYI016` and `PYI041` are also stable.

### Newly stable lint rules

(0.10.0)

`B911`, `C420`, `DTZ901`, `FAST003`, `LOG015`, `PLC1802`, `PLW1507`, `PTH208`, `PTH210`, `RUF040`, `RUF041`, `RUF046`, `RUF048`, `RUF051`, `SIM905`, `TC006`, `TC007`, and `UP044` can run without preview.

(0.12.0)

`FURB122`, `FURB132`, `FURB157`, `FURB162`, `FURB166`, `LOG014`, `PLC0415`, `PLR1733`, `PLW0177`, `PLW1641`, `PT028`, `PT030`, `PT031`, `RUF028`, `RUF049`, `RUF053`, `RUF057`, `RUF058`, `UP046`, `UP047`, and `UP049` can run without preview.

(0.13.0)

Select `AIR002`, `AIR301`, `AIR302`, `AIR311`, `AIR312`, `ASYNC116`, `FURB116`, `PTH211`, `PYI059`, `PYI061`, `RUF043`, `RUF059`, and `UP050` without enabling preview.

(0.15.0)

Select `ASYNC212`, `ASYNC240`, `ASYNC250`, `B912`, `FURB110`, `FURB171`, `PLC0207`, `PLW0108`, `RUF037`, `RUF060`, `RUF061`, `RUF064`, `RUF102`, `RUF103`, `RUF104`, and `UP042` without enabling preview.

(0.16.0)

Select `AIR303`, `CPY001`, `FURB164`, `FURB192`, `ISC004`, `LOG004`, `PLE0304`, `PLR0917`, `PLR1708`, `RUF036`, `RUF063`, and `RUF068` without enabling preview.

### Stable lazy-import and path checks

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, select `TID254`, `TID255`, and `RUF071` without enabling preview. `TID254` skips stub files.

## Cross-rule coverage and preview additions

### Expanded stable lint coverage

(0.9.0)

`PT006` checks parametrization calls outside decorators and accepts keyword arguments when identifying the call's arguments. `RUF008` and `RUF009` cover `attrs` classes, `PYI006` checks version comparisons in regular Python files as well as stubs, and `RET503` recognizes `typing.Never` as a non-returning annotation.

### Stabilized rule behavior

(0.12.0)

`RUF005` recognizes slices in collection concatenation, `SIM108` can rewrite suitable `if`/`else` blocks using `or`, and `FBT001` checks compound annotations containing `bool`, such as `bool | int`. The file-level `RUF100` check and the `S603` exemptions for literal arguments also reach stable mode.

### Stabilized lint behavior

(0.13.0)

- `B017` checks direct calls to `pytest.raises` and unittest exception assertions in stable mode.
- `COM812` and `COM819` check trailing commas in PEP 695 type parameter lists.
- `EM101` checks bytes literals in exception messages.
- `PGH005` checks invalid `AsyncMock` attributes such as `not_awaited`.
- `PLC0414` skips `__init__.py`, allowing explicit re-export aliases there.
- `PLE2502` checks for U+061C (Arabic Letter Mark).
- `SIM117` marks its fix for combining nested `with` statements as always safe.

(0.15.0)

The broader class-scope shadowing check for `A003` and the comment-preserving safe fix for `UP008` now apply in stable mode. `PYI016` considers `typing.Optional` when checking for duplicate union members, `SIM905` can fold calls supplying `maxsplit` without `sep`, and `UP043` checks stubs even when the target is older than Python 3.13.

### Changed rule coverage

(0.15.0)

Preview `RUF008` checks mutable defaults in `field()` calls from 0.15.1, and `PYI041` checks quoted annotations from 0.15.2. Preview `F811` checks annotated variable redeclarations from 0.15.9 and duplicate imports in `typing.TYPE_CHECKING` blocks from 0.15.15. From 0.15.18, preview `PYI033` also checks regular Python files and uses the name `legacy-type-comment`. From 0.15.21, `D418` skips stub files.

### New preview lint rules

(0.13.0)

Version 0.13.2 adds `ASYNC240` for blocking path methods in async code, `B912` for `map()` without an explicit `strict` argument, and `RUF065` for eager conversion in logging calls. From 0.13.3, `RUF065` accepts `%r` with an explicit `repr()` argument.

### Additional preview lint rules

(0.15.0)

- 0.15.1 adds `RUF069` for exact float equality comparisons. 0.15.3 adds `D420` for docstring section order, `PLR1712` for swaps using temporary variables, and `RUF070` for unnecessary assignments before `yield`.
- 0.15.6 adds `B043` for `delattr` with a constant attribute name and `RUF071` for `os.path.commonprefix`, with an unsafe fix. 0.15.8 adds `RUF050` for unnecessary conditionals, `RUF072` for useless `finally` blocks, and `RUF073` for applying `%` formatting to an f-string.
- 0.15.14 adds `PLW0717` for too many statements in a `try` block, `RUF074` for incorrect decorator order, and `RUF075` for fallible context managers. 0.15.16 adds `ASYNC119` for yields inside context managers in async generators, and 0.15.18 adds `D421` for property docstrings starting with verbs.
- `RUF076` for autouse fixtures appears in 0.15.17 and is removed in 0.15.20. Version 0.15.21 adds `UP051` to lint and fix deprecated `abc` decorators.

## Type checking, annotations, and generics

### Type-checking blocks

(0.9.0)

In preview, `TC008` flags quoted aliases more eagerly in `TYPE_CHECKING` blocks and skips stubs. From 0.9.5, preview recognizes guards using any symbol named `TYPE_CHECKING`.

### Type-checking guards

(0.10.0)

Stable linting recognizes guards using local variables named `TYPE_CHECKING`. Replace legacy `if 0:` and `if False:` type-checking guards with `if TYPE_CHECKING:`.

### Type-checking diagnostics

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.0 accounts for references whose runtime use is ambiguous in its type-checking analysis. The type-checking rules skip annotations in function scopes.

### Assertions in type-checking blocks

(0.16.1)

`S101` exempts assertions in `TYPE_CHECKING` blocks.

### Type-only imports on Python 3.15

(2026-09-astral-sh-ruff-release-notes)

From 0.16.8, `TC001`, `TC002`, and `TC003` prefer `lazy import` for type-only dependencies when targeting Python 3.15 or later. This changes their usual `TYPE_CHECKING` suggestion for those targets.

### Custom type variables for `Self`

(0.10.0)

`PYI019` detects replaceable type variables more accurately. Its diagnostic now spans the full function header, which can affect suppression placement.

### String annotations for `Self`

(0.12.0)

`PYI019` now checks string annotations for custom type variables that can be replaced with `Self`.

### Redundant default type arguments in stubs

(0.13.0)

Preview `UP043` now runs on `.pyi` files.

### Numeric unions in single-dispatch functions

(changelog)

From 0.16.2, `PYI041` accounts for `singledispatch` functions when checking for redundant numeric unions.

### `get_type_hints` import migration

(0.11.0)

From 0.11.13, `UP035` applies its `get_type_hints()` migration only when targeting Python 3.13 or newer.

### `typing_extensions.Text`

(0.16.0)

Stable `UP019` now recognizes `typing_extensions.Text` as well as `typing.Text` when suggesting `str`.

### Deprecated typing suggestions

(2026-09-astral-sh-ruff-release-notes)

`UP035` stops recommending `typing.no_type_check_decorator` in 0.16.7 and deprecated `ByteString` aliases in 0.16.8.

### TypeForm imports

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, `UP035` suggests importing `TypeForm` from `typing` when targeting Python 3.15.

### PEP 695 linting

(0.9.0)

0.9.3 adds preview rules `UP046` for converting generic classes and `UP047` for converting generic functions to PEP 695 syntax. 0.9.5 adds `UP049` for private PEP 695 type parameter names and `RUF053` for mixing old-style and PEP 695 type variables in a class.

### Type alias modernization with type parameter defaults

(0.16.0)

In preview, `UP040` skips type alias rewrites that would require `TypeVar` defaults in the new syntax when targeting Python earlier than 3.13.

### Context manager iterator annotations

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.16.10 adds preview rule `UP052` for context manager iterator annotations. Enable it with `ruff check --preview --select UP052 .`.

### `ImportCycleError` version gating

(2026-09-astral-sh-ruff-release-notes)

From 0.16.7, `PLW0133` treats `ImportCycleError` as a built-in exception only when targeting Python 3.15 or later.

### Legacy positional-only parameters in constructors

(2026-10-astral-sh-ruff-release-notes)

From 0.17.1, `PYI063` detects double-underscore positional-only parameter names such as `__value` in `__new__` methods.

### Quoted exit method annotations

(2026-10-astral-sh-ruff-release-notes)

From 0.17.1, `PYI036` accounts for quoted annotations when checking exit method signatures.

### Class annotation lookup

(0.12.0)

From 0.12.1, `RUF063` checks for class annotation lookups such as `cls.__dict__.get("__annotations__")`.

### PEP 585 future-import checks

(0.14.0)

Preview `FA102` checks annotations using additional PEP 585-compatible APIs for a missing `from __future__ import annotations`.

### Future annotations and `collections.abc`

(0.16.0)

Stable `FA102` now checks additional PEP 585-compatible APIs, including those from `collections.abc`, when detecting a missing `from __future__ import annotations`.

## Imports, aliases, and package initializers

### Import-order exemptions

(0.9.0)

`E402` allows `pytest.importorskip(...)` between module imports. It also exempts `sys.path += ...` from 0.9.5 and `site.addsitedir(...)` from 0.9.7.

### Default NumPy typing alias

(0.11.0)

From 0.11.3, the default import conventions include `import numpy.typing as npt`, which `ICN001` enforces when selected.

### First-party import classification

(0.11.0)

From 0.11.9, preview import sorting checks the full dotted module path against project roots when deciding whether an import is first-party.

### First-party import detection

(0.13.0)

Stable import sorting now checks the full dotted module path on disk when inferring first-party imports. For example, a local `foo/` directory can coexist with a third-party `foo.bar` import when `bar` exists only in the installed package.

### Required-import ordering

(0.14.0)

`I002` inserts ordinary required imports after `__future__` imports from 0.14.0. From 0.14.12, it inserts required imports in alphabetical order.

### Isort section headings

(0.15.0)

From 0.15.1, `lint.isort.import-heading` adds comments above configured sections when sorting imports.

```toml
[tool.ruff.lint.isort.import-heading]
first-party = "Project imports"
```

### Default import aliases

(0.16.1)

`extend-aliases` can override Ruff's default import aliases.

### Default datetime import alias

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, `ICN001` enforces `import datetime as dt` when selected with the default import conventions.

### Conditional imports

(0.14.0)

From 0.14.3, preview `F401` falls back to stable unused-import behavior for imports of the same module in alternate branches.

### Private import of `os._exit`

(changelog)

From 0.16.4, `PLC2701` allows `from os import _exit`.

### Import spacing in typing stubs

(breaking-changes)

From 0.3.0, Ruff's import sorter always leaves one blank line after imports in `.pyi` files, regardless of `lines-after-imports`.

### Import sorting with pragmas

(changelog)

From 0.16.6, preview `I001` excludes pragma comments from its line-length calculation.

### Lazy modules declared at module level

(2026-09-astral-sh-ruff-release-notes)

Ruff 0.16.8 recognizes imports made lazy through `__lazy_modules__`, including when the assignment is conditional.

```python
__lazy_modules__ = ["json"]
import json
```

### Lazy imports in deferred annotations

(2026-09-astral-sh-ruff-release-notes)

From 0.16.9, preview `TID255` allows lazy imports referenced in deferred annotations.

### Nonempty package initializers

(0.14.0)

From 0.14.11, preview `RUF067` flags nonempty `__init__.py` modules.

### Docstrings in package initializers

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, preview `RUF067` permits docstrings in strict mode.

### Duplicate exports

(0.14.0)

From 0.14.14, preview `RUF068` flags duplicate names in `__all__`, such as `__all__ = ["load", "load"]`.

## Pytest and shared clock mocks

### Pytest warning checks

(0.9.0)

0.9.2 adds preview rules `PT029`, `PT030`, and `PT031` for `pytest.warns` calls and context blocks. From 0.9.3, `PT031` accepts empty `for` loops in the warning block.

### Empty loops in `pytest.raises` blocks

(0.10.0)

`PT012` permits a `for` statement with an empty body inside a `with pytest.raises(...)` block.

### Pytest calls outside context managers

(0.12.0)

Preview `RUF061` flags direct calls to `pytest.raises`, `pytest.warns`, and `pytest.deprecated_call` outside their context-manager form. From 0.12.3, preview `B017` also checks non-context-manager calls for overly broad exception assertions.

### Pytest exception checks

(0.14.0)

From 0.14.10, `PT010` allows `pytest.raises(match=...)` or `pytest.raises(check=...)` with the expected exception type omitted. From 0.14.14, `PT011` also accounts for `check`.

### Pytest decorator parentheses

(breaking-changes)

From 0.7.0, both `PT001` and `PT023` default to bare decorators when there are no arguments, such as `@pytest.fixture` and `@pytest.mark.slow`. Version 0.6.0 shipped only part of this default change.

### End-of-string anchors in pytest patterns

(2026-09-astral-sh-ruff-release-notes)

From 0.16.8, `RUF043` checks for the `\Z` anchor when looking for ambiguous regex patterns in `pytest.raises(match=...)`.

### Pytest exception group assertions

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.5 adds preview rule `ASYNC401` (`pytest-raises-exception-group`) for uses of `pytest.raises` to check exception groups. Enable it with `ruff check --preview --select ASYNC401 .`.

### Shared clock mocks

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.3 adds `shared-clock-mock` to the `suspicious` category in preview. Select it with `ruff check --preview --select shared-clock-mock .`.

## Security, async calls, and datetime checks

### Mixed-case hash names

(0.10.0)

`S324` recognizes mixed-case hash algorithm names when checking for insecure hashes.

### Literal subprocess arguments

(0.11.0)

Preview `S603` treats string and list-of-string literals as trusted input from 0.11.3. Version 0.11.9 adds tuples of string literals.

### Blocking calls in async functions

(0.12.0)

Preview adds `ASYNC212` for blocking `httpx` calls in async functions in 0.12.11 and `ASYNC250` for blocking `input()` calls in 0.12.12.

### Locally bound URL literals

(0.16.0)

Stable `S310` resolves local variables bound to string literals when checking URL-opening calls.

### PySNMP API coverage

(0.16.0)

Stable `S508` and `S509` now check calls that use the recommended API in newer versions of PySNMP.

### Subprocess checks for keyword arguments

(changelog)

From 0.16.3, `S602`, `S603`, `S607`, and `S609` also inspect keyword arguments.

### Blocking HTTP requests in async code

(changelog)

From 0.16.5, `ASYNC210` detects blocking generic HTTP requests.

### Qualified calls to `open`

(changelog)

From 0.16.6, `ASYNC230` and `PLW1514` recognize `builtins.open` calls.

### Timezone-safe `strptime` chains

(changelog)

From 0.16.5, `DTZ007` accepts timezone-safe `strptime` call chains.

### Naive datetime bounds

(changelog)

From 0.16.6, `DTZ901` flags `datetime` bounds with `tzinfo=None`.

### Tar archive zero blocks

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.4 adds the preview security rule `tarfile-ignore-zeros-true` for tar archive opens with `ignore_zeros=True`. Select it with `ruff check --preview --select tarfile-ignore-zeros-true .`.

## Docstrings and parameter documentation

### Extraneous docstring parameters

(0.14.0)

From 0.14.1, preview `DOC102` flags parameters documented in a docstring that are absent from the function signature. From 0.14.5, it understands comma-separated parameter names in NumPy-style docstrings.

### Docstring sections inside reStructuredText directives

(0.16.1)

`D214`, `D405`, and `D413` skip directive bodies when looking for docstring sections.

### Escaped variadic parameters in docstrings

(2026-10-astral-sh-ruff-release-notes)

From 0.17.2, `D417` counts backslash-escaped forms such as `\*args` and `\*\*kwargs` as documenting the corresponding parameters.

## Classes, receivers, and mutable defaults

### Overridden method argument names

(0.10.0)

`N803` exempts argument names in functions decorated with `typing.override`.

### Frozen dataclass defaults

(0.13.0)

From 0.13.1, `RUF009` allows field defaults that instantiate a nested frozen dataclass.

### Class-scope builtin shadowing

(0.13.0)

From 0.13.2, preview `A003` checks for class-scope builtin shadowing in decorators, default arguments, and attribute initializers.

### Mutable argument defaults

(0.14.0)

Preview `B006` also checks guaranteed-mutable defaults expressed through tuples, generators, and assignment expressions. From 0.14.1, its preview fix omits the annotation on the rewritten default.

### Unnecessary class properties

(0.14.0)

From 0.14.7, preview `RUF066` flags unnecessary class properties. From 0.14.12, it recognizes custom decorators listed in `lint.pydocstyle.property-decorators`.

### `range` defaults

(0.16.1)

`B008` now allows `range(...)` calls in parameter defaults because `range` objects are immutable.

### Mutable class defaults in ctypes structures

(changelog)

From 0.16.4, `RUF012` exempts `ctypes.LittleEndianStructure` and related types.

### Defaults on method receivers

(2026-09-astral-sh-ruff-release-notes)

Select preview rule `RUF077` in 0.16.7 or later to flag defaults on method receivers, such as `self=None` or `cls=None`.

### Builtin shadowing in class scopes

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.0 expands the class-scope checks in `A001`.

### Private access after instance allocation

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, `SLF001` permits access to private members on instances created with `object.__new__(cls)`.

### Mutable container recognition

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.1 treats additional `collections` and `weakref` containers as mutable in lint checks. [Container recognition change](https://github.com/astral-sh/ruff/pull/29213)

### Methods without a receiver

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.5 adds preview rule `PLE0211` (`no-method-argument`) for methods that declare no arguments where a receiver is required. Enable it with `ruff check --preview --select PLE0211 .`.

### Frozen dataclasses in parameter defaults

(2026-11-astral-sh-ruff-release-notes)

From 0.17.5, `B008` permits calls that instantiate a frozen dataclass in a parameter default.

## Paths and filesystem permissions

### Path-based symlinks

(0.11.0)

From 0.11.12, preview rule `PTH211` suggests `Path(link).symlink_to(target)` for `os.symlink(target, link)`.

### Directory-relative filesystem calls

(0.11.0)

From 0.11.10, `PTH` rules exempt `os` calls that pass `dir_fd`, preserving their directory-relative behavior.

### File permission literals

(0.12.0)

From 0.12.1, `RUF064` checks for non-octal integer literals passed as `chmod` modes. In 0.12.9, preview adds a safe fix for multi-digit zero literals.

### Single-dot path suffixes

(0.12.0)

From 0.12.4, `PTH210` allows `Path(...).with_suffix(".")` when targeting Python 3.14 or newer.

### Permissions for intermediate directories

(2026-09-astral-sh-ruff-release-notes)

From 0.16.8, `RUF064` checks permission literals supplied as `parent_mode`, and `PTH103` accounts for that keyword when suggesting `pathlib` for `os.makedirs()`.

## Strings, regular expressions, and numeric comparisons

### Strip calls on known string and bytes types

(0.10.0)

`PLE1310` now checks receivers whose type Ruff knows to be `str` or `bytes`.

### Environment variable defaults

(0.10.0)

`PLW1508` also checks the type of the default argument to `os.environ.get`.

### Comparisons against `type(None)`

(0.10.0)

`FURB169` recognizes `type(expr) is type(None)` even when `expr` is a call or another expression.

### Bounded string splitting

(0.11.0)

From 0.11.12, preview rule `PLC0207` flags missing `maxsplit` where a bounded split suffices, as in `text.split("-")[0]`.

### Implicit string concatenation in collections

(0.14.0)

From 0.14.10, preview `ISC004` flags adjacent string literals inside collections, such as a missing comma in `["red" "blue"]`.

### Prefix matching in regex lint rules

(2026-09-astral-sh-ruff-release-notes)

From 0.16.7, `RUF039` and `RUF055` recognize `re.prefixmatch()` when checking regex calls.

### Float comparisons after overloaded division

(2026-09-astral-sh-ruff-release-notes)

From 0.16.9, preview `RUF069` accounts for overloaded `/` when checking comparisons for exact float equality.

### Whitespace around literal keywords

(2026-10-astral-sh-ruff-release-notes)

In 0.17.1 preview, `E271`–`E274` exclude `None`, `True`, and `False` from their keyword spacing checks.

### Unnecessary regular expression compilation

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.2 adds `unnecessary-regular-expression-compile` to the `complexity` category in preview. Select it with `ruff check --preview --select unnecessary-regular-expression-compile .`.

## Collections and control flow

### Membership tests against empty collections

(0.11.0)

From 0.11.9, preview rule `RUF060` flags membership tests such as `value in []`.

### Redundant `type` metaclass

(0.11.0)

From 0.11.12, preview rule `UP050` flags declarations such as `class C(metaclass=type)` where specifying `type` is redundant.

### `StopIteration` in generators

(0.14.0)

From 0.14.3, preview `PLR1708` flags raising `StopIteration` to end a generator. Use `return` to terminate it.

### Return values read in `finally`

(0.16.1)

`RET504` accounts for reads in a `finally` block when checking whether an assignment before a `return` is redundant.

### Full-slice deletion checks

(changelog)

From 0.16.4, preview `FURB131` (`delete-full-slice`) checks lists only.

### Infinite loop modernization

(changelog)

Select preview rule `UP048` from 0.16.3 to flag `while 1` and suggest `while True`.

### Side effects in lambda defaults

(changelog)

From 0.16.5, `SIM401` accounts for side effects in lambda default arguments when checking for a possible rewrite.

### Nested async context managers

(2026-09-astral-sh-ruff-release-notes)

From 0.16.8, `SIM117` also detects nested `async with` statements inside a synchronous `with` block.

### Out-of-bounds checks with unpacking

(2026-10-astral-sh-ruff-release-notes)

From 0.17.2, `PLE0643` accounts for starred elements when checking for out-of-bounds indexing.

### Collapsible `elif` clauses

(2026-11-astral-sh-ruff-release-notes)

From 0.17.4, `SIM102` can report a collapsible `elif` even when the preceding `if` body has multiple statements.

### Collection mutations during indexed loops

(2026-11-astral-sh-ruff-release-notes)

From 0.17.6, `PLR1733` and `PLR1736` account for modifications to the collection inside the loop when checking for unnecessary indexed lookups.

### Traceback hiding variable

(2026-11-astral-sh-ruff-release-notes)

From 0.17.6, `F841` exempts `__traceback_hide__` from unused-variable diagnostics.

## Logging and translation calls

### Logging in broad exception handlers

(0.16.0)

Stable `BLE001` now exempts handlers that log the caught exception through other `logging` methods, such as `logging.warning`, in addition to `critical`, `error`, and `exception`.

### Gettext checks for `builtins._`

(0.16.0)

Stable `INT001`, `INT002`, and `INT003` recognize more `gettext` usage patterns, including assigning the translation function to `builtins._`.

### Unpacked logging arguments

(0.16.1)

Preview `RUF065` accounts for unpacked logging arguments when checking for eager conversions.

## Airflow migrations and checks

### Preview Airflow migration checks

(0.9.0)

`AIR302` checks the `DAG` argument rename from `fail_stop` to `fail_fast` in 0.9.3 and adds checks for deprecated context keys and `BaseOperator.execute` context parameters in 0.9.4. In 0.9.5, it recognizes the move of `BashOperator` to `airflow.providers.standard.operators.bash.BashOperator`.

### Airflow preview rule codes

(0.11.0)

In 0.11.3, update selectors and suppressions from `AIR301` to `AIR002`, from `AIR302` to `AIR301`, and from `AIR303` to `AIR302` to follow the recoded checks. Version 0.11.5 splits some `AIR302` checks into `AIR312`, 0.11.6 splits some `AIR301` checks into `AIR311`, and 0.11.11 moves checks from `AIR312` back to `AIR302`.

### Airflow compatibility guards and import fixes

(0.11.0)

In 0.11.10, all preview `AIR3` rules respect the `try`/`except` compatibility guard. In 0.11.13, `AIR301`, `AIR302`, `AIR311`, and `AIR312` offer unsafe fixes for moved modules.

### Airflow migration checks

(0.12.0)

Preview `AIR301` checks `airflow.secrets.cache.SecretCache` from 0.12.9 and takes over `airflow.operators.postgres_operator.Mapping` from `AIR302` in 0.12.12. `AIR311` corrects the storage module path to `airflow.io.store` in 0.12.11 and rewrites `DatasetOrTimeSchedule(datasets=...)` to `AssetOrTimeSchedule(assets=...)` in 0.12.12.

(0.14.0)

`AIR301` adds diagnostics for `airflow.datasets.DatasetEvent`, `DAG.create_dagrun` and the deprecated `DAG` argument `concurrency`. Preview `AIR303` flags positional arguments to `HookLineageCollector.create_asset` from 0.14.11 and a dictionary passed as the second positional argument to `Asset` or `Dataset` from 0.14.14.

### New preview Airflow checks

(0.15.0)

Version 0.15.1 adds `AIR321` for deprecated Airflow 3.1 imports. Version 0.15.6 adds `AIR003` for `Variable.get()` calls outside task execution and `AIR304` for runtime-varying DAG or task constructor arguments. Version 0.15.11 adds `AIR201` for XCom pulls in template strings, 0.15.12 adds `AIR004` for task branches used as short circuits, and 0.15.14 adds `AIR202` for implicit multiple task outputs.
