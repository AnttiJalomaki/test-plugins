# Configuration, CLI, and Server

Version and batch attributions scope the guidance below.

## Python targets and configuration discovery

### Historical Python target defaults

**breaking-changes:**

The fallback target dropped from Python 3.10 to 3.8 in 0.0.284, following the announcement in 0.0.283. Version 0.8.0 raised it to Python 3.9 for projects without a configured or inferred target.

### Python target discovery from project metadata

**0.10.0:**

The change to infer the Python target from `requires-python` when `target-version` is unset first ships in 0.11.0.

**0.11.0:**

When `ruff.toml` leaves `target-version` unset, Ruff reads `[project].requires-python` from a sibling `pyproject.toml`, including one that contains only project metadata. Ruff also looks for the nearest parent `pyproject.toml` when it finds no project configuration, and its `requires-python` takes precedence over user-level settings.

### Configuration inheritance and Python targets

**0.15.0:**

Ruff resolves the full `extend` chain before falling back to the default Python version. A `target-version` in an inherited configuration can therefore apply when the local configuration omits it.

### Python target defaults and syntax diagnostics

**0.12.0:**

Stable linting now reports compiler-level and version-specific syntax errors, such as using `match` before Python 3.10. Without an explicit or inferred target, syntax checks use Python 3.13 while lint rules still use Python 3.9.

**0.14.0:**

Without an explicit or inferred target, Ruff 0.14.0 uses Python 3.14 for syntax diagnostics and Python 3.10 for lint rules. Set `target-version` explicitly to check compatibility with an older Python release. From 0.14.11, preview also accepts Python 3.15 as a target.

```toml
[tool.ruff]
preview = true
target-version = "py315"
```

**2026-10-astral-sh-ruff-release-notes:**

Without an explicit or inferred Python target, Ruff 0.17.0 uses Python 3.11 for lint rules and Python 3.15 for syntax diagnostics.

### Per-file Python target

**0.9.0:**

From 0.9.8, `per-file-target-version` lets particular files use a different Python target from the project default. In `pyproject.toml`:

```toml
[tool.ruff]
target-version = "py39"

[tool.ruff.per-file-target-version]
"scripts/*.py" = "py312"
```

### Required Ruff version

**0.14.0:**

From 0.14.11, Ruff checks `required-version` before parsing rule selectors, so an older installation can report the version mismatch even when the configuration names rules it has never seen.

### User configuration on macOS

**0.13.0:**

Ruff now uses the XDG location for user configuration on macOS, typically `~/.config/ruff/ruff.toml`. Move any settings still in `~/Library/Application Support/ruff/ruff.toml` to the XDG location.

## Renamed and removed configuration options

### Unprefixed `flake8-builtins` settings

**0.10.0:**

The `builtins-`-prefixed option names are deprecated. For example, use `allowed-modules` in `pyproject.toml`.

```toml
[tool.ruff.lint.flake8-builtins]
allowed-modules = ["logging"]
```

### Unused-import allowlist

**breaking-changes:**

Version 0.7.0 moved `lint.allow-unused-imports` into the Pyflakes settings. For example, in `pyproject.toml`:

```toml
[tool.ruff.lint.pyflakes]
allowed-unused-imports = ["example"]
```

### Removed update-check option

**breaking-changes:**

From 0.0.267, an `update-check` setting causes an error even when set to `false`. Remove it from configuration and CLI invocations.

## Suppression syntax and scope

### Unified suppression parsing

**0.10.0:**

File-level and inline `noqa` comments now share a parser. Ruff recognizes more suppressions and reports errors for some malformed comments it previously accepted.

### Range suppressions

**0.14.0:**

In preview, use paired `ruff: disable` and `ruff: enable` comments to suppress rules over a range. From 0.14.9, `RUF100` checks for unused range suppressions. Version 0.14.11 adds diagnostics for invalid or unmatched directives and consolidates diagnostics for matched pairs. From 0.14.10, `ERA001` recognizes the directives and leaves them in place.

```python
# ruff: disable[F401]
import decimal
# ruff: enable[F401]
```

### Block suppressions and validation

**0.15.0:**

Block suppressions with `ruff: disable` and `ruff: enable` work in stable mode. From 0.15.2, the CLI drops the warning for invalid inline `noqa` comments. From 0.15.3, `RUF102` checks unknown codes in both inline and file-level suppressions, and `RUF100` limits its checks to known codes.

### Logical-line and file-level suppressions

**0.15.0:**

From 0.15.12, preview supports `ruff: ignore` for a logical line and `ruff: file-ignore` for the whole file. From 0.15.17, preview suppression comments accept rule names, resolve logical-line suppressions inside block suppressions, and account for diagnostic parent ranges. From 0.15.21, `ruff check --preview --add-ignore .` writes `ruff: ignore` comments.

```python
# ruff: file-ignore[E501]

import os  # ruff: ignore[unused-import]
```

### Logical-line suppressions

**0.16.0:**

Stable linting accepts `ruff: ignore[...]` at the end of the diagnostic line or on the preceding line. Ruff now inserts a space after `ruff:` when it writes suppression comments.

```python
import math  # ruff: ignore[F401]

# ruff: ignore[F401]
import os
```

**0.16.0-update-2:**

A `ruff: ignore` comment above a multiline function definition covers the whole header, including parameters on later lines.

```python
# ruff: ignore[N803]
def combine(
    firstValue,
    secondValue,
):
    return firstValue, secondValue
```

### File-wide suppressions and reasons

**0.16.0-update-2:**

Stable linting accepts `ruff: file-ignore[...]` to suppress the specified rules throughout a file. Any `ruff` suppression directive can include an optional reason after the closing bracket.

```python
# ruff: file-ignore[F401] Imports are kept for interactive use
import pathlib
```

### Generating stable suppression comments

**0.16.0-update-2:**

Use `ruff check --add-ignore` to write `ruff: ignore[...]` comments in stable mode.

```sh
ruff check --add-ignore example.py
```

## Suppression validation and placement

### Invalid suppression warnings

**0.9.0:**

From 0.9.7, `ruff check` can warn about invalid `noqa` comments even when it reports no lint diagnostics.

### File-level suppression checks

**0.11.0:**

Stable `PGH004` now flags blanket file-level suppressions such as `# ruff: noqa`. From 0.11.5, `RUF100` also detects unused codes in selective file-level suppressions such as `# ruff: noqa: F401`.

### Invalid suppression codes as lint diagnostics

**0.11.0:**

From 0.11.4, select preview rule `RUF102` (`invalid-rule-code`) to flag unrecognized rule codes in `noqa` comments.

### Redirected rule codes in suppressions

**0.13.0:**

From 0.13.1, `RUF102` follows rule code redirects when validating suppression comments.

### Invalid Ruff suppression hints

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.6, `RUF102` omits the suggestion to set `lint.external` when it flags a Ruff-specific suppression.

### Redirects in suppression comments

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.5, preview `RUF101` (`redirected-noqa`) checks for redirected selectors in other suppression comments as well as `noqa`.

### Pydoclint suppression placement

**breaking-changes:**

From 0.8.0, `DOC` diagnostics point to the first line of the docstring. Move any inline `noqa` for these diagnostics to that line.

### Redundant open mode suppressions

**0.10.0:**

`UP015` now points at the redundant mode argument. In a multiline call, put the suppression on that argument's line.

```python
open(
    "notes.txt",
    "r",  # noqa: UP015
)
```

### Suppression insertion and diff flags

**0.13.0:**

From 0.13.3, `ruff check` rejects combining `--add-noqa` with `--diff`.

### Reasons for generated suppressions

**0.14.0:**

From 0.14.5, `ruff check --add-noqa` can attach a reason to the suppression comments it writes.

## CLI commands, exit status, and terminal output

### CLI completion

**0.9.0:**

From 0.9.4, shell tab completion supports configuration option names for `ruff config`.

### Subcommands and positional paths

**breaking-changes:**

Version 0.0.237 introduced `ruff rule`, `ruff clean`, and `ruff generate-shell-completion` for the older `--explain`, `--clean`, and `--generate-shell-completion` options. Use an explicit `check` subcommand for a path with the same name as a command, for example `ruff check -- rule`.

### Exit status after writing formatted files

**0.11.0:**

From 0.11.1, `ruff format --exit-non-zero-on-format` writes formatting changes and exits with status 1 when it reformats any file.

```sh
ruff format --exit-non-zero-on-format .
```

### Fix-only exit status

**breaking-changes:**

From 0.0.265, a successful `ruff check --fix-only .` exits zero even when it applies fixes. Use `ruff check --fix-only --exit-non-zero-on-fix .` to get a nonzero exit status when files change.

### CLI report format options

**breaking-changes:**

From 0.1.0, set `output-format` in configuration or use `RUFF_OUTPUT_FORMAT=json ruff check .`. Migrate any uses of `format`, `RUFF_FORMAT`, or `ruff check --format` that set the report format. From 0.3.0, `ruff rule` and `ruff linter` also require `--output-format` in place of `--format`.

### Watch output format

**0.14.0:**

From 0.14.3, preview watch mode honors the requested diagnostic format, for example `ruff check --preview --watch --output-format concise .`.

### CLI output

**0.15.0:**

Stable `ruff check --watch` defaults to `full` and honors `--output-format`. Pass `--color` to force colored output. From 0.15.1, `ruff format --check --silent` suppresses diagnostics and the GitHub output format identifies annotations as `ruff` in lowercase. From 0.15.3, GitHub output includes subdiagnostics.

### Diagnostic colors

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.4, `NO_COLOR` takes precedence over settings that request colored diagnostics. `CLICOLOR=0 ruff check .` also disables diagnostic colors.

### CLI reporting

**0.14.0:**

From 0.14.5, `ruff linter --output-format=json` includes upstream linter URLs. Version 0.14.6 adds hyperlinks to terminal lint diagnostics, and 0.14.7 makes `ruff check --statistics` indicate when only some violations for a rule have fixes.

### Rule links in CLI statistics

**changelog:**

From 0.16.3, `ruff check --statistics` hyperlinks the rule codes in its output.

### Full diagnostic output

**0.12.0:**

From 0.12.9, `ruff check --output-format full` prints the rule code and message on the first line, followed by the location on a separate `--> path:line:column` line.

### Default fix display in preview

**0.12.0:**

From 0.12.12, preview lint output shows fixes by default.

### Formatter check output

**0.13.0:**

From 0.13.3, `ruff format --check --preview` displays formatting diffs and supports choosing an output format.

### Fix diffs in check output

**0.16.0:**

`ruff check` and `ruff format --check` now show diffs for proposed changes in their default diagnostic output.

### Formatter check output formats

**0.16.0:**

`ruff format --check` supports the same output formats as the linter in stable mode, including `github` and `gitlab` for CI annotations.

```sh
ruff format --check --output-format github .
```

### Unsafe and manual fixes in CLI diagnostics

**2026-10-astral-sh-ruff-release-notes:**

The default `full` output shows unsafe and display-only edits in 0.17.0, regardless of `unsafe-fixes`. Applying unsafe fixes automatically still requires opting in.

### Nonprinting characters in fix diffs

**2026-11-astral-sh-ruff-release-notes:**

From 0.17.4, diagnostic fix diffs make more nonprinting characters visible when showing proposed edits.

## Machine-readable diagnostics

### GitLab report fields

**0.9.0:**

From 0.9.10, integrations consuming `ruff check --output-format gitlab` can read the rule code from `check_name`. The `description` field holds the diagnostic message.

**0.12.0:**

`ruff check --output-format gitlab` includes column numbers from 0.12.8 and the rule code in each diagnostic’s `description` from 0.12.9.

### GitLab violation fingerprints

**breaking-changes:**

From 0.0.288, GitLab report fingerprints omit violation positions. On the first report after upgrading across the change, GitLab can mark existing violations fixed and report them again as new.

### SARIF report fixes

**0.13.0:**

From 0.13.1, `ruff check --output-format sarif` includes available fixes in the report.

### Nullable JSON diagnostic fields

**0.16.0:**

JSON consumers must accept `null` for `filename`, `location`, `end_location`, `fix.edits[].location`, and `fix.edits[].end_location`. Missing filenames previously appeared as an empty string, and missing positions appeared as row 1, column 1.

### Multiple edits per JSON fix

**breaking-changes:**

From 0.0.260, consumers of JSON reports must read `content`, `location`, and `end_location` from each element of `fix.edits`. The fix message remains at `fix.message`.

### JUnit report attributes

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.0, JUnit consumers should read `skipped` in place of `disabled` on each `<testsuite>`. The root `<testsuites>` element also provides `skipped`.

## Editor configuration and server migration

### Native editor server

**2026-10-astral-sh-ruff-release-notes:**

Ruff 0.17.0 removes support for `ruff-lsp`. The VS Code extension always uses the native server and ignores `ruff.nativeServer`. [Editor migration guide](https://docs.astral.sh/ruff/editors/migration/)

### Inline editor configuration

**0.9.0:**

From 0.9.8, `ruff.configuration` also accepts an inline object. For example, in VS Code settings:

```json
{
  "ruff.configuration": {
    "line-length": 100
  }
}
```

### Language-server logging and debugging

**0.9.0:**

The server's `logLevel` setting controls logging and defaults to `info`. From 0.9.7, `ruff.printDebugInformation` returns the debug information as a string that includes document-specific details.

**0.10.0:**

The server stops writing `ruff.printDebugInformation` output to its log.

### Language-server formatter backend

**0.13.0:**

The language server can use uv as an alternative formatter backend.

### Workspace trust for the uv formatter

**2026-10-astral-sh-ruff-release-notes:**

From 0.16.10, the language server skips invoking `uv format` in untrusted workspaces.

## Editor diagnostics, code actions, and workspaces

### Language-server code actions

**0.9.0:**

Ruff filters code-action requests to its own diagnostics and respects `unsafe-fixes` for code actions from 0.9.3. From 0.9.7, Ruff ignores `source.organizeImports.ruff` and `source.fixAll.ruff` requests targeting an individual notebook cell.

**changelog:**

From 0.16.4, the language server offers display-only fixes and marks safe fixes as preferred code actions.

### Notebooks and editor diagnostics

**0.15.0:**

The language server identifies notebooks via LSP `didOpen`. From 0.15.18 it exposes subdiagnostics and secondary annotations as related information. From 0.15.21, Ruff reports syntax errors in individual notebook cells.

### TOML diagnostics and formatting registration

**0.16.1:**

The Ruff language server now lints TOML files and reports diagnostics through LSP.

**changelog:**

From 0.16.2, the language server registers formatting dynamically to exclude TOML files.

### Notebook pull diagnostics

**changelog:**

From 0.16.4, LSP clients can request diagnostics for individual notebook cells.

### Exclusions in nested workspaces

**0.16.1:**

The language server now accounts for exclusions when indexing nested Ruff workspaces.

### Unrecognized LSP enum values

**0.16.1:**

The language server now tolerates unrecognized enumeration values in LSP messages.
