# Migration and configuration

Parenthetical labels identify source batches; release-specific and preview conditions remain in the guidance.

## Default rules and selection precedence

### Expanded default lint selection

(0.16.0)

Stable linting now enables 413 rules by default, up from 59. The previous defaults `E401`, `E402`, `E701`, `E702`, `E703`, `E711`, `E712`, `E713`, `E714`, `E721`, `E731`, `E741`, `E742`, `E743`, `F403`, `F405`, `F406`, and `F722` are no longer in the default set. Set `lint.select` explicitly to preserve a project's previous rule set.

### Default lint selection

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.0 enables `F406` by default and drops `DTZ001`, `DTZ005`, `DTZ006`, `DTZ007`, `DTZ011`, `DTZ012`, and `DTZ901` from the default set. Add those rules to `lint.extend-select` to keep running them alongside the new defaults.

### Preview default lint selection

(0.15.0)

From 0.15.2, enabling preview expands the implicit selection to 412 rules, compared with 59 in stable mode. Some stable defaults are omitted, including `E402` and the star-import checks `F403`, `F405`, and `F406`. Version 0.15.6 trims the preview set again. Set an explicit selection to keep using the stable default selectors in preview.

```toml
[tool.ruff.lint]
select = ["E4", "E7", "E9", "F"]
```

### Rule selection precedence

(breaking-changes)

From 0.0.238, Ruff starts with the highest-priority `select` from the CLI, project configuration, or inherited configuration, in that order. A CLI selection can reset project ignores. For example, `ruff check --select F .` enables `F401` even if the project sets `ignore = ["F401"]`.

## Deprecated rules, renamed checks, and removed options

### Deprecated rules

(0.10.0)

`UP038` (`non-pep604-isinstance`) and `S320` (`suspicious-xmle-tree-usage`) are deprecated.

### Removed and deprecated rules

(0.12.0)

Remove `S320` (`suspicious-xmle-tree-usage`) from rule selections and suppressions. The `pandas-df-variable-name` rule is deprecated.

### Deprecated rule selection and removals

(0.13.0)

Select deprecated rules by exact code. Group and prefix selections skip them. Remove the retired rules `PD901` (`pandas-df-variable-name`) and `UP038` (`non-pep604-isinstance`) from selectors and suppressions.

### Preview rule split and recode

(0.9.0)

`UP007` covers `Union` and the new `UP045` covers `Optional` in preview. Update selectors and suppressions that used the preview code `RUF025` to use `RUF037`.

### Separate `Optional` modernization rule

(0.12.0)

In stable linting, `UP007` now covers `typing.Union` and `UP045` covers `typing.Optional`. Use `UP045` in selectors and suppressions intended for `Optional`, for example `# noqa: UP045`.

### Unsafe markup rule code

(0.10.0)

`unsafe-markup-use` becomes stable under code `S704`. Update selectors and suppressions that use its old code, `RUF035`.

### First argument of `__new__`

(0.10.0)

`PLW0211` takes over first-argument name checks for `__new__` methods from `N804`. Enable `PLW0211` to retain this check.

### Useless try-except rule code

(breaking-changes)

From 0.7.0, use `TRY203` in selectors and suppressions that referred to `TRY302` for `useless-try-except`.

### Misplaced comparison constant rule code

(breaking-changes)

From 0.0.226, use `SIM300` in place of deprecated `PLC2201` for comparisons with the constant on the left.

### Cache decorator rewrite rule code

(breaking-changes)

From 0.0.225, `UP033` covers the rewrite from `@functools.lru_cache(maxsize=None)` to `@functools.cache`. Update any `UP011` suppression for that rewrite to `UP033`, while keeping `UP011` for removing empty decorator parentheses.

### Removed update-check option

(breaking-changes)

From 0.0.267, an `update-check` setting causes an error even when set to `false`. Remove it from configuration and CLI invocations.

## Rule names, categories, and version requirements

### Rule names in diagnostics and selectors

(0.15.0)

From 0.15.17, `ruff rule unused-import` looks up a rule by name. Preview CLI, language-server, and playground diagnostics use names from 0.15.18, with support in editor suppression hovers and code actions from 0.15.19. From 0.15.20, preview also accepts names in rule selectors and warns about unknown selectors. From 0.15.22, preview rules `RUF105`, `RUF106`, and `RUF201` flag legacy `noqa` comments, codes in `ruff: ignore` comments, and codes in configuration selectors, respectively.

```sh
ruff check --preview --select unused-import .
```

### Human-readable rule names in preview

(0.16.1)

A new option lets you keep rule codes in place of human-readable names while preview remains enabled.

### Rules without codes

(changelog)

From 0.16.5, preview supports lint rules identified by their names alone. Use the rule name when selecting one of these rules.

### Preview category selectors

(changelog)

Ruff 0.16.5 introduces category selectors and updates the default preview rule selection. In 0.16.6, the `pytest-fixture-autouse` rule moves to the `restriction` category. [Category selector documentation change](https://github.com/astral-sh/ruff/pull/27906)

### Renamed rule selectors

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.5 preview redirects old rule names to their replacements and adds the `renamed-rule` diagnostic (`RUF202`).

### Required Ruff version

(0.14.0)

From 0.14.11, Ruff checks `required-version` before parsing rule selectors, so an older installation can report the version mismatch even when the configuration names rules it has never seen.

## Python targets and configuration inheritance

### Historical Python target defaults

(breaking-changes)

The fallback target dropped from Python 3.10 to 3.8 in 0.0.284, following the announcement in 0.0.283. Version 0.8.0 raised it to Python 3.9 for projects without a configured or inferred target.

### Python target inference deferred

(0.10.0)

The change to infer the Python target from `requires-python` when `target-version` is unset first ships in 0.11.0.

### Python target discovery from project metadata

(0.11.0)

When `ruff.toml` leaves `target-version` unset, Ruff reads `[project].requires-python` from a sibling `pyproject.toml`, including one that contains only project metadata. Ruff also looks for the nearest parent `pyproject.toml` when it finds no project configuration, and its `requires-python` takes precedence over user-level settings.

### Configuration inheritance and Python targets

(0.15.0)

Ruff resolves the full `extend` chain before falling back to the default Python version. A `target-version` in an inherited configuration can therefore apply when the local configuration omits it.

### Per-file Python target

(0.9.0)

From 0.9.8, `per-file-target-version` lets particular files use a different Python target from the project default. In `pyproject.toml`:

```toml
[tool.ruff]
target-version = "py39"

[tool.ruff.per-file-target-version]
"scripts/*.py" = "py312"
```

### Python target defaults

(0.14.0)

Without an explicit or inferred target, Ruff 0.14.0 uses Python 3.14 for syntax diagnostics and Python 3.10 for lint rules. Set `target-version` explicitly to check compatibility with an older Python release. From 0.14.11, preview also accepts Python 3.15 as a target.

```toml
[tool.ruff]
preview = true
target-version = "py315"
```

### Python target fallbacks

(2026-10-astral-sh-ruff-release-notes)

Without an explicit or inferred Python target, Ruff 0.17.0 uses Python 3.11 for lint rules and Python 3.15 for syntax diagnostics.

## Configuration locations and file discovery

### User configuration on macOS

(0.13.0)

Ruff now uses the XDG location for user configuration on macOS, typically `~/.config/ruff/ruff.toml`. Move any settings still in `~/Library/Application Support/ruff/ruff.toml` to the XDG location.

### Default path exclusions

(breaking-changes)

Version 0.0.277 added `.ipynb_checkpoints`, `.pyenv`, `.pytest_cache`, and `.vscode` to the default exclusions, and 0.1.9 added `site-packages`. Version 0.3.0 dropped `build` from the default list. Set `extend-exclude = ["build"]` to preserve the exclusion for generated files.

### Ignore files used in discovery

(breaking-changes)

From 0.0.181, file discovery applies `.ignore`, `.gitignore`, `.git/info/exclude`, and global Git ignore files alongside Ruff's own exclusions. Use `respect-gitignore = false` to disable discovery exclusions from those files.

### Windows Python file discovery

(0.13.0)

From 0.13.2, preview linting and formatting include `.pyw` files by default.

### Extension mappings

(0.15.0)

From 0.15.2, set `extension` in the configuration file. From 0.15.3, configured extensions are included in discovery, and Quarto files require an explicit mapping. The language server supports custom extensions from 0.15.10.

```toml
[tool.ruff]
extension = { qmd = "markdown" }
```

## Rule configuration

### Unused-import allowlist

(breaking-changes)

Version 0.7.0 moved `lint.allow-unused-imports` into the Pyflakes settings. For example, in `pyproject.toml`:

```toml
[tool.ruff.lint.pyflakes]
allowed-unused-imports = ["example"]
```

### Standard-library module shadowing

(0.9.0)

`A005` is stable under the name `stdlib-module-shadowing`, formerly `builtin-module-shadowing`, and skips stub files. From 0.9.6, preview mode supports `lint.flake8-builtins.strict-checking = true` to include nested modules whose final name matches a standard-library module.

### Standard-library module shadowing default

(0.10.0)

`lint.flake8-builtins.strict-checking` defaults to `false` for `A005`. Set it to `true` to keep checking nested modules by their final name.

### Unprefixed `flake8-builtins` settings

(0.10.0)

The `builtins-`-prefixed option names are deprecated. For example, use `allowed-modules` in `pyproject.toml`.

```toml
[tool.ruff.lint.flake8-builtins]
allowed-modules = ["logging"]
```

### One-line docstrings

(0.9.0)

From 0.9.3, set `lint.pydoclint.ignore-one-line-docstrings = true` to exempt one-line docstrings from `DOC` rules.

### Disabling `typing_extensions` suggestions

(0.11.0)

From 0.11.8, set `lint.typing-extensions` to `false` to prevent Ruff from suggesting imports from `typing_extensions`.

```toml
[tool.ruff.lint]
typing-extensions = false
```

### Unicode dummy variable names

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, the default `lint.dummy-variable-rgx` treats underscore-prefixed Unicode names such as `_次` as dummy variables.

### Additional banned APIs

(2026-09-astral-sh-ruff-release-notes)

From 0.16.8, use `lint.flake8-tidy-imports.extend-banned-api` to add entries to the banned API list checked by `TID251`.

```toml
[tool.ruff.lint]
extend-select = ["TID251"]

[tool.ruff.lint.flake8-tidy-imports.extend-banned-api]
"legacy_api.load" = { msg = "Use app.api.load instead." }
```

### Magic-value comparison allowlist

(2026-10-astral-sh-ruff-release-notes)

From 0.17.2, configure an explicit allowlist of values for `PLR2004`. Run `ruff config lint.pylint` to inspect the available settings. [Allowlist change](https://github.com/astral-sh/ruff/pull/18961)
