# Fixes and Safety

Version and batch attributions scope the guidance below.

## Future annotations and runtime typing

### Runtime-compatible typing rewrites

**breaking-changes:**

Ruff 0.0.268 removed `keep-runtime-typing` and 0.0.276 restored it with version-aware behavior. With `keep-runtime-typing = true` in the Pyupgrade settings, `UP006` leaves `List[int]` intact on Python 3.7 and 3.8 even with postponed annotations, so libraries can evaluate the type at runtime. The setting allows the `list[int]` rewrite on Python 3.9 and newer.

### Future annotations autofixes

**0.12.0:**

`FA100` gains an autofix in 0.12.1. From 0.12.4, preview fixes for `TC001`, `TC002`, `TC003`, `UP037`, and `RUF013` can insert `from __future__ import annotations` when it enables a rewrite.

### Future annotation imports in stable fixes

**0.13.0:**

Enable `lint.future-annotations` to let stable autofixes insert `from __future__ import annotations`. This lets `TC001`–`TC003` move more imports into `TYPE_CHECKING` blocks, `RUF013` use `|` in annotations targeting Python before 3.10, and `UP037` unquote more annotations.

```toml
[tool.ruff.lint]
future-annotations = true
```

### Future annotations in modernization fixes

**0.15.0:**

Preview `UP006` can insert `from __future__ import annotations` as part of a fix from 0.15.6. Preview `UP007` and `UP045` gain that ability from 0.15.17. From 0.15.14, `TC001`–`TC003` skip strict behavior when `lint.future-annotations` is enabled.

## Type variables, aliases, and PEP 695 conversions

### Type variable autofixes

**0.9.0:**

In 0.9.5 preview, `PYI018` can remove unused private type variables, and `PYI019` can fix custom type variables used for `Self` in regular `.py` files as well as stubs.

### Type alias modernization with type parameter defaults

**0.16.0:**

In preview, `UP040` skips type alias rewrites that would require `TypeVar` defaults in the new syntax when targeting Python earlier than 3.13.

### PEP 695 conversion constraints and safety

**0.16.1:**

In preview, `UP040`, `UP046`, and `UP047` withhold fixes when a defaulted `TypeVar` precedes one without a default.

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.8, applying a `UP040` type alias fix automatically always requires opting into unsafe fixes. `UP040`, `UP046`, and `UP047` skip conversions of `TypeVarTuple` and `ParamSpec` declarations that specify bounds or constraints.

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.2, `UP040`, `UP046`, `UP047`, and `RUF053` avoid producing invalid syntax for type variables with starred constraints.

### Runtime string union autofix

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.6, preview `TC010` (`runtime-string-union`) offers a fix for unions with quoted operands in runtime expressions.

## Numeric rewrites

### Number-related autofix safety

**0.11.0:**

From 0.11.7, the `FURB161` fix is unsafe except for integers and booleans. From 0.11.10, `FURB116` fixes are safe only for number literals.

### Numeric fix safety

**0.12.0:**

`FURB163` marks fixes involving `log2`, `log10`, `*args`, or comment deletion as unsafe. From 0.12.4, `FURB164` generally marks `Decimal.from_float` rewrites as unsafe, with integer and boolean cases marked safe from 0.12.6.

### Bounded split autofix

**0.12.0:**

Preview `PLC0207` gains an autofix in 0.12.6, such as adding `maxsplit=1` to `text.split("-")[0]`. From 0.12.8, the fix is unsafe when the call uses `*args` unpacking.

## Pathlib and whole-file I/O

### Pathlib autofixes and manual suggestions

**0.12.0:**

Preview gains fixes for `PTH202` in 0.12.1, `PTH100`, `PTH106`, `PTH107`, `PTH108`, `PTH110`, `PTH111`, `PTH112`, `PTH113`, `PTH114`, `PTH115`, `PTH117`, `PTH119`, `PTH120`, `PTH203`, `PTH204`, and `PTH205` in 0.12.3, `PTH109` in 0.12.4, `PTH101`, `PTH104`, `PTH105`, and `PTH121` in 0.12.5, `PTH102` and `PTH103` in 0.12.10, and `PTH211` in 0.12.11. The `PTH100` fix becomes unsafe in 0.12.11, followed by `PTH119` and `PTH120` in 0.12.12.

**0.13.0:**

From 0.13.1, preview `PTH123` offers an autofix and the `PTH111` fix is classified as unsafe.

**changelog:**

Preview `PTH116` gains an autofix in 0.16.4.

**changelog:**

From 0.16.6, `PTH208` displays a suggested edit for `os.listdir` calls that can be applied manually.

### `readlines()` fix safety

**0.12.0:**

`FURB129` marks its fix for iterating over `readlines()` as safe in 0.12.0. From 0.12.1, it treats the fix as unsafe when the `readlines()` call contains comments.

### Whole-file I/O autofixes

**0.14.0:**

Preview `FURB101` and `FURB103` gain fixes for whole-file reads and writes. From 0.14.5, `FURB101` can also fix annotated assignments. From 0.14.10, both rules cover more `Path.open()` calls.

**changelog:**

From 0.16.4, preview `FURB101` and `FURB103` skip `open()` calls that take a file descriptor.

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.5, preview `FURB103` withholds its whole-file write fix when the `write()` call is nested inside an expression.

## Super calls and class-level lambdas

### `super()` fix safety

**0.12.0:**

From 0.12.2, preview `UP008` can apply its `super()` rewrite as a safe fix when the edit span contains no comments. From 0.12.3, Ruff suppresses the rewrite for calls with keyword arguments.

### Zero-argument super rewrites

**0.13.0:**

`UP008` requires a `__class__` closure cell before suggesting zero-argument `super()`. From 0.13.1 it skips calls where a local variable shadows the class name, and from 0.13.2 it also skips calls where `__class__` is a local variable.

### Class-level lambda fixes

**0.12.0:**

From 0.12.10, `E731` can apply its rewrite for a class-level lambda assignment as an unsafe fix.

## Logging rewrites

### Logging f-string autofix and safety

**0.12.0:**

From 0.12.11, preview `G004` offers an autofix for f-string logging calls.

**2026-11-astral-sh-ruff-release-notes:**

In 0.17.4, preview `G004` revises its logging f-string rewrite to avoid behavior changes and invalid syntax. From 0.17.5, applying the fix automatically requires opting into unsafe fixes.

## Pytest assertion and fixture fixes

### Safety of `PT018` assertion fixes

**0.16.1:**

In preview, `PT018` fixes that split compound assertions are safe unless comments are present.

### Safety of `PT022` fixes

**0.16.1:**

`PT022` fixes are now classified as unsafe and require opting into unsafe fixes for automatic application.

### Pytest yield-fixture autofix

**changelog:**

Preview `PT020` gains an autofix for deprecated yield-fixture decorators in 0.16.6.

## Lazy imports, import aliases, and NumPy

### Lazy-import autofix interaction

**changelog:**

From 0.16.6, Ruff prevents preview rules `TID254` and `TID255` from repeatedly undoing each other's fixes when both are enabled.

### Lazy-import autofixes for multi-member statements

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.7, preview `TID254` withholds its autofix on import statements with multiple members.

### Import alias collisions

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.5, `ICN001` fixes avoid introducing an import alias that would shadow an existing name.

### NumPy autofix compatibility

**changelog:**

From 0.16.3, `NPY201` offers a backward-compatible fix for `np.chararray`.

## String, dictionary, and expression rewrites

### Keyword names in dictionary fixes

**0.16.1:**

When `C408` rewrites a `dict(...)` call as a dictionary literal, it NFKC-normalizes keyword names to match Python's identifier normalization.

### `yield` expressions in `FURB192` fixes

**0.16.1:**

The `FURB192` fix parenthesizes `yield` expressions used as arguments.

### Unknown separators in `FURB105` fixes

**0.16.1:**

`FURB105` marks a fix as unsafe when it removes a separator whose value Ruff cannot determine.

### String concatenation fixes that create docstrings

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.7, `ISC003` classifies its concatenation fix as unsafe when applying it would create a docstring.

### F-string fixes that create docstrings

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.0, `F541` classifies removing an unnecessary f-string prefix as unsafe when the resulting string would become a docstring.

### Double-negation fixes

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.6, `SIM208` omits `bool(...)` from its double-negation fix when the wrapper is redundant.

## Strictness arguments, comment deletion, and other fix changes

### `zip()` and `map()` strictness

**0.14.0:**

From 0.14.1, `B905` and `B912` classify fixes that add `strict` as unsafe. From 0.14.2, both rules skip calls with fewer than two iterables and no starred arguments.

### Autofix safety changes

**0.9.0:**

`FURB171` is unsafe when the right-hand side is a string and, in 0.9.5 preview, when the fix removes comments. The `SIM201` and `SIM202` fixes become unsafe in 0.9.3, and 0.9.8 marks `PLW1507` fixes unsafe and `PYI030` fixes unsafe when they delete comments.

### Newly stable autofixes

**0.10.0:**

Stable linting includes the updated fixes for `PLR1714`, `SIM103`, and `PYI018`.

### Additional autofixes

**0.11.0:**

Version 0.11.7 adds fixes for `PERF403` and `E712`. Version 0.11.11 enables the `SIM117` fix in preview, and 0.11.12 adds a fix for `ISC003`.

### Autofix safety

**0.13.0:**

From 0.13.1, the `B004` fix and the preview `FURB171` fix are always unsafe.

### Autofix safety and availability

**0.14.0:**

Preview marks `PTH104`, `PTH105`, `PTH109`, and `PTH115` fixes unsafe when changing return types from 0.14.8, including changes in compound statements from 0.14.10. From 0.14.11, preview treats the `FURB192` fix as always unsafe, and `PLW1510` offers its fix only as a display suggestion.
From 0.14.14, deleting comments makes fixes unsafe for `B009`, `B010`, `B013`, `B014`, `B033`, `SIM910`, `SIM911`, `UP007`, `UP039`, `UP041`, `UP045`, `FURB105`, `FURB116`, `FURB136`, `FURB140`, `FURB145`, `FURB154`, `FURB157`, `FURB164`, `FURB181`, `FURB188`, `RUF019`, and `RUF020`.

**0.15.0:**

`FURB110`, `UP017`, `UP020`, and `UP033` mark fixes that delete comments unsafe, as does `RUF010` from 0.15.9. Preview `RUF036` gains a fix in 0.15.5, with a typing-context restriction and unsafe classification outside typing-only uses from 0.15.6. Preview `SIM102` makes its collapse fix safe from 0.15.10. From 0.15.17, `NPY201` drops its `np.in1d` fix. From 0.15.21, the `EXE004` fix is unsafe and `PYI061` fixes are unsafe in regular Python files. Preview `E402` gains an autofix in 0.15.22.

### Autofixes that delete comments

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.2, `PLR5501`, `PLW0120`, and `UP035` classify fixes that delete comments as unsafe.
