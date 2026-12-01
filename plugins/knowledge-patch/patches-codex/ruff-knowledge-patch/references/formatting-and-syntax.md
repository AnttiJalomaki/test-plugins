# Formatting and Syntax

Version and batch attributions scope the guidance below.

## Python formatter style

### 2025 stable formatter style

**0.9.0:**

Ruff now formats expressions inside f-strings, can alternate quotes for nested strings, preserves hex escape casing in debug expressions, and chooses quote style per literal in implicitly concatenated f-strings. Implicitly concatenated strings are joined when they fit on a single line, and the formatter no longer warns about selecting `ISC001`.
Long `assert` messages get parentheses in preference to breaking the assertion expression. The formatter also parenthesizes long `match` guards and adjusts case patterns, return annotation parentheses, comprehension filters with leading comments, single-manager `with` statements targeting Python 3.8 or older, and dynamic widths for docstring code blocks.

### Single-context-manager formatting

**0.10.0:**

The formatter omits unnecessary parentheses around a single context manager with a trailing comment.

### Preview formatter changes

**0.14.0:**

From 0.14.1, the preview formatter can emit `except ValueError, TypeError:` when targeting Python 3.14 or newer. From 0.14.4 it preserves blank lines after function headers without docstrings and avoids extra parentheses around long `match` patterns with `as` captures. Version 0.14.10 adds fluent formatting of method chains and keeps lambda parameters together when the lambda body wraps.

### 2026 stable formatter style

**0.15.0:**

The 2026 style brings the preview behavior for wrapped lambdas, unparenthesized exception lists on Python 3.14+, blank first lines in function bodies, and long `match` captures into stable formatting. It also allows omitting padding between an escaped quote and the closing triple quotes, and enforces a blank line before decorated classes in stub files.

### Multiline f-string format specifiers

**0.12.0:**

The formatter keeps the closing `}` on the same line as the format specifier in a multiline f-string, matching the grammar in Python 3.13.4. From 0.12.1, Ruff rejects newlines in format specifiers of f-strings and t-strings delimited by a single pair of quotes.

### Nested string quotes

**0.15.0:**

From 0.15.9, `format.nested-string-quote-style` controls quoting for nested string literals. Run `ruff config format.nested-string-quote-style` to see the choices supported by the installed version.

### Nested strings in format specifications

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.7, the formatter alternates nested string quotes inside expressions interpolated into format specifications.

### Formatter width and exclusions

**0.15.0:**

Version 0.15.13 raises the maximum accepted `line-length`. From 0.15.21, `ruff format --extend-exclude 'generated/**' .` adds a command-line exclusion alongside the configured exclusions. The preview formatter also preserves whitespace in comments from 0.15.21.

## Formatting suppressions and warnings

### Format suppression on single lines

**0.14.0:**

From 0.14.6, `# fmt: skip` applies to single-line compound statements such as `if ready: run()  # fmt: skip`. From 0.14.12, it also applies to multiple statements sharing a logical line.

### Identifiers in formatter warnings

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.8, formatter incompatibility warnings include both the rule name and code.

## Markdown code blocks

### Markdown formatting support

**0.15.0:**

Use `ruff format --preview README.md` to format Python code blocks in Markdown. From 0.15.1, preview skips unlabeled blocks and supports `pycon` fences, Quarto language markers such as `{python}`, and formatting through the language server. From 0.15.5, preview discovers Markdown files by default.

**0.16.0:**

`ruff format` now formats Python code blocks in Markdown by default, so `ruff format README.md` works in stable mode.

### Markdown fence labels

**0.16.0-update-2:**

Ruff recognizes the fenced code block labels `python`, `py`, `python3`, `py3`, `pyi`, and `pycon`. It formats `pyi` blocks as stub files and `pycon` blocks as REPL sessions.

### Markdown formatting suppressions

**0.16.0-update-2:**

Use `<!-- fmt: off -->` and `<!-- fmt: on -->` around a region of a Markdown document. Inside a Python fence, use `# fmt: off` and `# fmt: on`. Add `"*.md"` to `extend-exclude` to opt out for Markdown files entirely.

````markdown
<!-- fmt: off -->
```py
x =      "keep spacing"
```
<!-- fmt: on -->
````

## Import spacing, pragmas, and line length

### Import spacing in typing stubs

**breaking-changes:**

From 0.3.0, Ruff's import sorter always leaves one blank line after imports in `.pyi` files, regardless of `lines-after-imports`.

### Type-checker pragmas

**0.12.0:**

Ruff treats `ty:` comments as pragmas.

### Import sorting with pragmas

**changelog:**

From 0.16.6, preview `I001` excludes pragma comments from its line-length calculation.

### Trailing pragmas and line length

**2026-10-astral-sh-ruff-release-notes:**

In stable 0.17.0, the formatter and `I001`, `E501`, and `W505` exclude trailing pragma comments from their line-length calculations. This can change how existing import statements wrap.

## Syntax diagnostics

### Preview syntax-version diagnostics

**0.9.0:**

0.9.8 starts reporting syntax unsupported by the Python target in preview, and 0.9.9 gates those diagnostics in editors on preview mode. Version 0.9.10 adds checks for assignment expressions, positional-only parameters, and tuple unpacking in `return` and `yield` before Python 3.8, assignment expressions in decorators before 3.9, `except*` before 3.11, `type` statements and type parameter lists before 3.12, and type parameter defaults before 3.13.

### Version-specific syntax diagnostics

**0.11.0:**

Preview adds checks for tuple unpacking in `for` iterables and parenthesized `with` item lists before Python 3.9, starred annotations and subscripts before 3.11, and PEP 701 f-strings before 3.12. From 0.11.9, these diagnostics default to Ruff's latest supported Python version when no target is supplied or inferred.

### Compile-time syntax diagnostics

**0.11.0:**

From 0.11.3, preview reports errors that can arise after parsing, such as duplicate type parameter names, repeated name captures in `match` patterns, or an irrefutable `case` before the final case. Later patches add checks for duplicate mapping-pattern keys and class-pattern attributes, duplicate function parameters, and module-level `nonlocal`.

### Template string version checks

**0.12.0:**

Preview reports template strings as unsupported syntax when the target is older than Python 3.14.

### Syntax errors inside quoted types

**changelog:**

From 0.16.4, Ruff reports semantic syntax errors in string type definitions under `F722`.

### Duplicate keywords and nonlocal parameters

**changelog:**

From 0.16.4, Ruff reports duplicate keyword arguments and parameters declared `nonlocal` as syntax errors.

### Writes to `__debug__` attributes

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.4, Ruff's syntax checks also flag writes to `__debug__` on attribute targets such as `obj.__debug__ = True`.

## Python syntax, annotations, and Unicode

### Python 3.14 support

**0.11.0:**

Use `target-version = "py314"` from 0.11.8, which supports unparenthesized exception lists such as `except ValueError, TypeError:`. Version 0.11.9 accounts for deferred annotations, and 0.11.13 supports parsing and formatting template strings such as `t"Hello {name}"`.

### Template strings in lint checks

**0.13.0:**

From 0.13.1, token-based lint rules and suppression comments handle template strings. `RUF016` also recognizes template strings, generator expressions, and lambdas when checking index types.

### Python 3.15 syntax and lazy imports

**0.15.0:**

Version 0.15.6 adds parsing and semantic checks for `lazy import` and initial support for starred comprehensions such as `[*chunk for chunk in chunks]`. Import sorting retains `lazy`, preview `TID254` can require or ban lazy imports, and 0.15.13 adds a preview check for lazy imports that are evaluated eagerly. Version 0.15.14 completes PEP 798 support. From 0.15.8, `frozendict` is recognized as a builtin when targeting Python 3.15 or later.

### Unary plus in match patterns

**changelog:**

From 0.16.6, Ruff accepts unary plus in match patterns when targeting Python 3.15.

```python
match 1:
    case +1:
        pass
```

### Lazy modules declared at module level

**2026-09-astral-sh-ruff-release-notes:**

Ruff 0.16.8 recognizes imports made lazy through `__lazy_modules__`, including when the assignment is conditional.

```python
__lazy_modules__ = ["json"]
import json
```

### Python 3.15 generics and implicit names

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.7, Ruff recognizes generic forms of `slice` and `frozendict`. It drops `__cached__` from the implicit module globals when targeting Python 3.15.

### TypedDict class keywords

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.8, Ruff recognizes the PEP 728 `TypedDict` class keywords `closed` and `extra_items`.

### Quoted `TypeForm` arguments

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.8, Ruff recognizes string arguments to `typing.TypeForm`, such as `TypeForm["MyType"]`, as types.

### Unicode data

**2026-10-astral-sh-ruff-release-notes:**

Ruff 0.17.0 uses Unicode 17 for identifier normalization and named character escapes such as `\N{...}`.

### Whitespace around literal keywords

**2026-10-astral-sh-ruff-release-notes:**

In 0.17.1 preview, `E271`–`E274` exclude `None`, `True`, and `False` from their keyword spacing checks.
