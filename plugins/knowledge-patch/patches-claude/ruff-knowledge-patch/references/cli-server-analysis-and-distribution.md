# CLI, server, analysis, and distribution

Parenthetical labels identify source batches; release-specific and preview conditions remain in the guidance.

## Commands, completion, and exit status

### CLI completion

(0.9.0)

From 0.9.4, shell tab completion supports configuration option names for `ruff config`.

### Subcommands and positional paths

(breaking-changes)

Version 0.0.237 introduced `ruff rule`, `ruff clean`, and `ruff generate-shell-completion` for the older `--explain`, `--clean`, and `--generate-shell-completion` options. Use an explicit `check` subcommand for a path with the same name as a command, for example `ruff check -- rule`.

### Exit status after writing formatted files

(0.11.0)

From 0.11.1, `ruff format --exit-non-zero-on-format` writes formatting changes and exits with status 1 when it reformats any file.

```sh
ruff format --exit-non-zero-on-format .
```

### Fix-only exit status

(breaking-changes)

From 0.0.265, a successful `ruff check --fix-only .` exits zero even when it applies fixes. Use `ruff check --fix-only --exit-non-zero-on-fix .` to get a nonzero exit status when files change.

### `uv run` shebangs

(0.11.0)

From 0.11.1, `EXE003` accepts `uv run` in the shebang of a Python script.

### `uvx` shebangs

(0.12.0)

From 0.12.2, `EXE003` accepts `uvx` in executable Python shebangs.

## Diagnostic output and proposed edits

### CLI report format options

(breaking-changes)

From 0.1.0, set `output-format` in configuration or use `RUFF_OUTPUT_FORMAT=json ruff check .`. Migrate any uses of `format`, `RUFF_FORMAT`, or `ruff check --format` that set the report format. From 0.3.0, `ruff rule` and `ruff linter` also require `--output-format` in place of `--format`.

### Full diagnostic output

(0.12.0)

From 0.12.9, `ruff check --output-format full` prints the rule code and message on the first line, followed by the location on a separate `--> path:line:column` line.

### Default fix display in preview

(0.12.0)

From 0.12.12, preview lint output shows fixes by default.

### Formatter check output

(0.13.0)

From 0.13.3, `ruff format --check --preview` displays formatting diffs and supports choosing an output format.

### Fix diffs in check output

(0.16.0)

`ruff check` and `ruff format --check` now show diffs for proposed changes in their default diagnostic output.

### Formatter check output formats

(0.16.0)

`ruff format --check` supports the same output formats as the linter in stable mode, including `github` and `gitlab` for CI annotations.

```sh
ruff format --check --output-format github .
```

### Unsafe and manual fixes in CLI diagnostics

(2026-10-astral-sh-ruff-release-notes)

The default `full` output shows unsafe and display-only edits in 0.17.0, regardless of `unsafe-fixes`. Applying unsafe fixes automatically still requires opting in.

### Watch output format

(0.14.0)

From 0.14.3, preview watch mode honors the requested diagnostic format, for example `ruff check --preview --watch --output-format concise .`.

### CLI output

(0.15.0)

Stable `ruff check --watch` defaults to `full` and honors `--output-format`. Pass `--color` to force colored output. From 0.15.1, `ruff format --check --silent` suppresses diagnostics and the GitHub output format identifies annotations as `ruff` in lowercase. From 0.15.3, GitHub output includes subdiagnostics.

### CLI reporting

(0.14.0)

From 0.14.5, `ruff linter --output-format=json` includes upstream linter URLs. Version 0.14.6 adds hyperlinks to terminal lint diagnostics, and 0.14.7 makes `ruff check --statistics` indicate when only some violations for a rule have fixes.

### Rule links in CLI statistics

(changelog)

From 0.16.3, `ruff check --statistics` hyperlinks the rule codes in its output.

### Diagnostic colors

(2026-11-astral-sh-ruff-release-notes)

From 0.17.4, `NO_COLOR` takes precedence over settings that request colored diagnostics. `CLICOLOR=0 ruff check .` also disables diagnostic colors.

### Nonprinting characters in fix diffs

(2026-11-astral-sh-ruff-release-notes)

From 0.17.4, diagnostic fix diffs make more nonprinting characters visible when showing proposed edits.

## Machine-readable reports

### GitLab report field

(0.9.0)

From 0.9.10, integrations consuming `ruff check --output-format gitlab` can read the rule code from `check_name`. The `description` field holds the diagnostic message.

### GitLab report details

(0.12.0)

`ruff check --output-format gitlab` includes column numbers from 0.12.8 and the rule code in each diagnostic’s `description` from 0.12.9.

### GitLab violation fingerprints

(breaking-changes)

From 0.0.288, GitLab report fingerprints omit violation positions. On the first report after upgrading across the change, GitLab can mark existing violations fixed and report them again as new.

### SARIF report fixes

(0.13.0)

From 0.13.1, `ruff check --output-format sarif` includes available fixes in the report.

### Nullable JSON diagnostic fields

(0.16.0)

JSON consumers must accept `null` for `filename`, `location`, `end_location`, `fix.edits[].location`, and `fix.edits[].end_location`. Missing filenames previously appeared as an empty string, and missing positions appeared as row 1, column 1.

### Multiple edits per JSON fix

(breaking-changes)

From 0.0.260, consumers of JSON reports must read `content`, `location`, and `end_location` from each element of `fix.edits`. The fix message remains at `fix.message`.

### JUnit report attributes

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, JUnit consumers should read `skipped` in place of `disabled` on each `<testsuite>`. The root `<testsuites>` element also provides `skipped`.

## Native editor server and formatter backend

### Native editor server

(2026-10-astral-sh-ruff-release-notes)

Ruff 0.17.0 removes support for `ruff-lsp`. The VS Code extension always uses the native server and ignores `ruff.nativeServer`. [Editor migration guide](https://docs.astral.sh/ruff/editors/migration/)

### Language-server formatter backend

(0.13.0)

The language server can use uv as an alternative formatter backend.

### Workspace trust for the uv formatter

(2026-10-astral-sh-ruff-release-notes)

From 0.16.10, the language server skips invoking `uv format` in untrusted workspaces.

### Inline editor configuration

(0.9.0)

From 0.9.8, `ruff.configuration` also accepts an inline object. For example, in VS Code settings:

```json
{
  "ruff.configuration": {
    "line-length": 100
  }
}
```

### Language-server logging and debugging

(0.9.0)

The server's `logLevel` setting controls logging and defaults to `info`. From 0.9.7, `ruff.printDebugInformation` returns the debug information as a string that includes document-specific details.

### Debug command logging

(0.10.0)

The server stops writing `ruff.printDebugInformation` output to its log.

## Editor diagnostics, code actions, and notebooks

### Language-server code actions

(0.9.0)

Ruff filters code-action requests to its own diagnostics and respects `unsafe-fixes` for code actions from 0.9.3. From 0.9.7, Ruff ignores `source.organizeImports.ruff` and `source.fixAll.ruff` requests targeting an individual notebook cell.

### Notebooks and editor diagnostics

(0.15.0)

The language server identifies notebooks via LSP `didOpen`. From 0.15.18 it exposes subdiagnostics and secondary annotations as related information. From 0.15.21, Ruff reports syntax errors in individual notebook cells.

### TOML diagnostics in editors

(0.16.1)

The Ruff language server now lints TOML files and reports diagnostics through LSP.

### Exclusions in nested workspaces

(0.16.1)

The language server now accounts for exclusions when indexing nested Ruff workspaces.

### Unrecognized LSP enum values

(0.16.1)

The language server now tolerates unrecognized enumeration values in LSP messages.

### Editor formatting registration for TOML

(changelog)

From 0.16.2, the language server registers formatting dynamically to exclude TOML files.

### Editor fix choices

(changelog)

From 0.16.4, the language server offers display-only fixes and marks safe fixes as preferred code actions.

### Notebook pull diagnostics

(changelog)

From 0.16.4, LSP clients can request diagnostics for individual notebook cells.

## Dependency analysis

### Virtual environments in dependency graphs

(0.11.0)

From 0.11.9, `ruff analyze graph` can use a supplied virtual environment to resolve imports.

### Stub files in dependency graphs

(0.12.0)

`ruff analyze graph` supports `.pyi` files from 0.12.6.

### Dependency graphs

(0.14.0)

`ruff analyze graph` supports Jupyter notebooks from 0.14.4. Version 0.14.6 adds an option to omit imports inside `TYPE_CHECKING` blocks for runtime dependency analysis. From 0.14.11, graph resolution includes directories configured in `src`.

## Installers, packages, and release artifacts

### Standalone installer paths

(breaking-changes)

From 0.8.0, the shell and PowerShell installers choose the first applicable directory in this order: `$XDG_BIN_HOME`, `$XDG_DATA_HOME/../bin`, then `~/.local/bin`. Update any scripts or `PATH` entries that assume the previous Cargo location.

### Release archive layout

(breaking-changes)

From 0.5.0, release asset filenames omit the version tag, allowing scripts to use GitHub’s `/latest` URLs. The archives add one directory level, so pass `--strip-components=1` to `tar` when extracting the binary directly into its destination.

### Alpine container images

(0.10.0)

The `ruff:alpine` Docker image now uses Alpine 3.21. The `ruff:alpine3.20` tag stops receiving updates.

### Release downloads

(0.12.0)

Version 0.12.6 was yanked after an incomplete PyPI upload, and 0.12.7 republishes the same code with corrected package metadata. Release binaries for `riscv64` are available from 0.12.9.

### WASM logging and release artifacts

(0.14.0)

WASM integrations must explicitly initialize logging from 0.14.12. Version 0.14.12 was published to PyPI, and the identical 0.14.13 release provides the Git tag and release artifacts after a WASM publishing issue.

### Images, release artifacts, and source builds

(0.15.0)

`ruff:alpine` moves to Alpine 3.23, and `ruff:debian` and `ruff:debian-slim` move to Debian 13 (Trixie). Source builds require Rust 1.91 or later, and users of big-endian `ppc64` must build from source. From 0.15.1, GitHub releases omit WASM artifacts. From 0.15.19, Ruff crates are published on crates.io.

### Windows CPU compatibility

(changelog)

Ruff 0.16.4 fixes an `InvalidInstruction` failure on Windows CPUs without `POPCNT` support.

### Shell installer archive checksums

(2026-09-astral-sh-ruff-release-notes)

From 0.16.7, the standalone shell installer embeds the checksums of the release archives it downloads.

### Conda-forge package

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, the conda-forge package is Python-independent, includes shell completions, and adds `linux-riscv64`, `win-arm64`, and `linux-ppc64le` builds. Switch conda-forge callers using `python -m ruff` or `import ruff` to the `ruff` executable on `PATH`.

### Signed release binaries

(2026-10-astral-sh-ruff-release-notes)

From 0.17.0, macOS and Windows executables in release archives and Python wheels are code-signed for publisher verification and allowlisting. The macOS executables are notarized, and the Windows executables carry timestamped Authenticode signatures.

## Source builds and Rust requirements

### Rust toolchain for source builds

(0.12.0)

Source distributions omit `rust-toolchain.toml`. Downstream builds can use a toolchain that meets Ruff’s minimum supported Rust version without pulling the newer toolchain pinned for release builds.

### Rust version for source builds

(0.13.0)

From 0.13.1, building Ruff from source requires Rust 1.88 or later.

(2026-10-astral-sh-ruff-release-notes)

Building Ruff 0.16.10 from source requires Rust 1.97 or later.

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.6 requires Rust 1.98 or later to build from source. The project's Rust toolchain is 1.100.

### FreeBSD source builds

(2026-11-astral-sh-ruff-release-notes)

Ruff 0.17.5 fixes FreeBSD source builds with the Rust `libc` crate at version 0.2.190.
