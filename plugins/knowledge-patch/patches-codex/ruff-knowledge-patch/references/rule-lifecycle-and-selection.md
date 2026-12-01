# Rule Lifecycle and Selection

Version and batch attributions scope the guidance below.

## Default selections and precedence

### Rule selection precedence

**breaking-changes:**

From 0.0.238, Ruff starts with the highest-priority `select` from the CLI, project configuration, or inherited configuration, in that order. A CLI selection can reset project ignores. For example, `ruff check --select F .` enables `F401` even if the project sets `ignore = ["F401"]`.

### Preview default lint selection

**0.15.0:**

From 0.15.2, enabling preview expands the implicit selection to 412 rules, compared with 59 in stable mode. Some stable defaults are omitted, including `E402` and the star-import checks `F403`, `F405`, and `F406`. Version 0.15.6 trims the preview set again. Set an explicit selection to keep using the stable default selectors in preview.

```toml
[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

### Expanded default lint selection

**0.16.0:**

Stable linting now enables 413 rules by default, up from 59. The previous defaults `E401`, `E402`, `E701`, `E702`, `E703`, `E711`, `E712`, `E713`, `E714`, `E721`, `E731`, `E741`, `E742`, `E743`, `F403`, `F405`, `F406`, and `F722` are no longer in the default set. Set `lint.select` explicitly to preserve a project's previous rule set.

### Default lint selection

**2026-10-astral-sh-ruff-release-notes:**

Ruff 0.17.0 enables `F406` by default and drops `DTZ001`, `DTZ005`, `DTZ006`, `DTZ007`, `DTZ011`, `DTZ012`, and `DTZ901` from the default set. Add those rules to `lint.extend-select` to keep running them alongside the new defaults.

## Deprecations, removals, and code migrations

### Deprecated rules

**0.10.0:**

`UP038` (`non-pep604-isinstance`) and `S320` (`suspicious-xmle-tree-usage`) are deprecated.

### Removed and deprecated rules

**0.12.0:**

Remove `S320` (`suspicious-xmle-tree-usage`) from rule selections and suppressions. The `pandas-df-variable-name` rule is deprecated.

### Deprecated rule selection and removals

**0.13.0:**

Select deprecated rules by exact code. Group and prefix selections skip them. Remove the retired rules `PD901` (`pandas-df-variable-name`) and `UP038` (`non-pep604-isinstance`) from selectors and suppressions.

### Preview rule split and recode

**0.9.0:**

`UP007` covers `Union` and the new `UP045` covers `Optional` in preview. Update selectors and suppressions that used the preview code `RUF025` to use `RUF037`.

### Separate `Optional` modernization rule

**0.12.0:**

In stable linting, `UP007` now covers `typing.Union` and `UP045` covers `typing.Optional`. Use `UP045` in selectors and suppressions intended for `Optional`, for example `# noqa: UP045`.

### Unsafe markup rule code

**0.10.0:**

`unsafe-markup-use` becomes stable under code `S704`. Update selectors and suppressions that use its old code, `RUF035`.

### First argument of `__new__`

**0.10.0:**

`PLW0211` takes over first-argument name checks for `__new__` methods from `N804`. Enable `PLW0211` to retain this check.

### Airflow preview rule codes

**0.11.0:**

In 0.11.3, update selectors and suppressions from `AIR301` to `AIR002`, from `AIR302` to `AIR301`, and from `AIR303` to `AIR302` to follow the recoded checks. Version 0.11.5 splits some `AIR302` checks into `AIR312`, 0.11.6 splits some `AIR301` checks into `AIR311`, and 0.11.11 moves checks from `AIR312` back to `AIR302`.

### Useless try-except rule code

**breaking-changes:**

From 0.7.0, use `TRY203` in selectors and suppressions that referred to `TRY302` for `useless-try-except`.

### Misplaced comparison constant rule code

**breaking-changes:**

From 0.0.226, use `SIM300` in place of deprecated `PLC2201` for comparisons with the constant on the left.

### Cache decorator rewrite rule code

**breaking-changes:**

From 0.0.225, `UP033` covers the rewrite from `@functools.lru_cache(maxsize=None)` to `@functools.cache`. Update any `UP011` suppression for that rewrite to `UP033`, while keeping `UP011` for removing empty decorator parentheses.

## Rule names, categories, and redirects

### Rule names in diagnostics and selectors

**0.15.0:**

From 0.15.17, `ruff rule unused-import` looks up a rule by name. Preview CLI, language-server, and playground diagnostics use names from 0.15.18, with support in editor suppression hovers and code actions from 0.15.19. From 0.15.20, preview also accepts names in rule selectors and warns about unknown selectors. From 0.15.22, preview rules `RUF105`, `RUF106`, and `RUF201` flag legacy `noqa` comments, codes in `ruff: ignore` comments, and codes in configuration selectors, respectively.

```sh
ruff check --preview --select unused-import .
```

### Human-readable rule names in preview

**0.16.1:**

A new option lets you keep rule codes in place of human-readable names while preview remains enabled.

### Rules without codes

**changelog:**

From 0.16.5, preview supports lint rules identified by their names alone. Use the rule name when selecting one of these rules.

### Preview category selectors

**changelog:**

Ruff 0.16.5 introduces category selectors and updates the default preview rule selection. In 0.16.6, the `pytest-fixture-autouse` rule moves to the `restriction` category. [Category selector documentation change](https://github.com/astral-sh/ruff/pull/27906)

### Preview rule category and fix safety

**2026-10-astral-sh-ruff-release-notes:**

In 0.17.0 preview, `FURB152` moves to the `suspicious` category and its fix requires opting into unsafe fixes.

### Renamed rule selectors

**2026-11-astral-sh-ruff-release-notes:**

Ruff 0.17.5 preview redirects old rule names to their replacements and adds the `renamed-rule` diagnostic (`RUF202`).

## Stable rules and fixes

### Newly stable lint rules and fixes

**0.9.0:**

`A006` (builtin-shadowing lambda arguments), `FURB188` (use `removeprefix` or `removesuffix`), `PLR1716` (chained comparisons), `RUF032` (decimal from float literal), `RUF033` (defaults in `__post_init__`), and `RUF034` (useless conditional expression) can run without preview. The union fixes for `PYI016` and `PYI041` are also stable.

### Newly stable lint rules

**0.10.0:**

`B911`, `C420`, `DTZ901`, `FAST003`, `LOG015`, `PLC1802`, `PLW1507`, `PTH208`, `PTH210`, `RUF040`, `RUF041`, `RUF046`, `RUF048`, `RUF051`, `SIM905`, `TC006`, `TC007`, and `UP044` can run without preview.

**0.12.0:**

`FURB122`, `FURB132`, `FURB157`, `FURB162`, `FURB166`, `LOG014`, `PLC0415`, `PLR1733`, `PLW0177`, `PLW1641`, `PT028`, `PT030`, `PT031`, `RUF028`, `RUF049`, `RUF053`, `RUF057`, `RUF058`, `UP046`, `UP047`, and `UP049` can run without preview.

**0.13.0:**

Select `AIR002`, `AIR301`, `AIR302`, `AIR311`, `AIR312`, `ASYNC116`, `FURB116`, `PTH211`, `PYI059`, `PYI061`, `RUF043`, `RUF059`, and `UP050` without enabling preview.

**0.15.0:**

Select `ASYNC212`, `ASYNC240`, `ASYNC250`, `B912`, `FURB110`, `FURB171`, `PLC0207`, `PLW0108`, `RUF037`, `RUF060`, `RUF061`, `RUF064`, `RUF102`, `RUF103`, `RUF104`, and `UP042` without enabling preview.

**0.16.0:**

Select `AIR303`, `CPY001`, `FURB164`, `FURB192`, `ISC004`, `LOG004`, `PLE0304`, `PLR0917`, `PLR1708`, `RUF036`, `RUF063`, and `RUF068` without enabling preview.

### Stable lazy-import and path checks

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.0, select `TID254`, `TID255`, and `RUF071` without enabling preview. `TID254` skips stub files.

## Additional preview checks

### PEP 695 linting

**0.9.0:**

0.9.3 adds preview rules `UP046` for converting generic classes and `UP047` for converting generic functions to PEP 695 syntax. 0.9.5 adds `UP049` for private PEP 695 type parameter names and `RUF053` for mixing old-style and PEP 695 type variables in a class.

### New preview lint rules

**0.13.0:**

Version 0.13.2 adds `ASYNC240` for blocking path methods in async code, `B912` for `map()` without an explicit `strict` argument, and `RUF065` for eager conversion in logging calls. From 0.13.3, `RUF065` accepts `%r` with an explicit `repr()` argument.

### Additional preview lint rules

**0.15.0:**

- 0.15.1 adds `RUF069` for exact float equality comparisons. 0.15.3 adds `D420` for docstring section order, `PLR1712` for swaps using temporary variables, and `RUF070` for unnecessary assignments before `yield`.
- 0.15.6 adds `B043` for `delattr` with a constant attribute name and `RUF071` for `os.path.commonprefix`, with an unsafe fix. 0.15.8 adds `RUF050` for unnecessary conditionals, `RUF072` for useless `finally` blocks, and `RUF073` for applying `%` formatting to an f-string.
- 0.15.14 adds `PLW0717` for too many statements in a `try` block, `RUF074` for incorrect decorator order, and `RUF075` for fallible context managers. 0.15.16 adds `ASYNC119` for yields inside context managers in async generators, and 0.15.18 adds `D421` for property docstrings starting with verbs.
- `RUF076` for autouse fixtures appears in 0.15.17 and is removed in 0.15.20. Version 0.15.21 adds `UP051` to lint and fix deprecated `abc` decorators.

### Context manager iterator annotations

**2026-10-astral-sh-ruff-release-notes:**

Ruff 0.16.10 adds preview rule `UP052` for context manager iterator annotations. Enable it with `ruff check --preview --select UP052 .`.
