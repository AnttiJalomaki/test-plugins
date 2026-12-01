# Analysis, Discovery, and Distribution

Version and batch attributions scope the guidance below.

## Dependency graphs

### Dependency graph inputs and resolution

**0.11.0:**

From 0.11.9, `ruff analyze graph` can use a supplied virtual environment to resolve imports.

**0.12.0:**

`ruff analyze graph` supports `.pyi` files from 0.12.6.

**0.14.0:**

`ruff analyze graph` supports Jupyter notebooks from 0.14.4. Version 0.14.6 adds an option to omit imports inside `TYPE_CHECKING` blocks for runtime dependency analysis. From 0.14.11, graph resolution includes directories configured in `src`.

## File discovery and extension mappings

### Default path exclusions

**breaking-changes:**

Version 0.0.277 added `.ipynb_checkpoints`, `.pyenv`, `.pytest_cache`, and `.vscode` to the default exclusions, and 0.1.9 added `site-packages`. Version 0.3.0 dropped `build` from the default list. Set `extend-exclude = ["build"]` to preserve the exclusion for generated files.

### Ignore files used in discovery

**breaking-changes:**

From 0.0.181, file discovery applies `.ignore`, `.gitignore`, `.git/info/exclude`, and global Git ignore files alongside Ruff's own exclusions. Use `respect-gitignore = false` to disable discovery exclusions from those files.

### Windows Python file discovery

**0.13.0:**

From 0.13.2, preview linting and formatting include `.pyw` files by default.

### Extension mappings

**0.15.0:**

From 0.15.2, set `extension` in the configuration file. From 0.15.3, configured extensions are included in discovery, and Quarto files require an explicit mapping. The language server supports custom extensions from 0.15.10.

```toml
[tool.ruff]
extension = { qmd = "markdown" }
```

## Executable Python shebangs

### Supported Python shebangs

**0.11.0:**

From 0.11.1, `EXE003` accepts `uv run` in the shebang of a Python script.

**0.12.0:**

From 0.12.2, `EXE003` accepts `uvx` in executable Python shebangs.

## Installation, archives, and package distribution

### Standalone installer paths

**breaking-changes:**

From 0.8.0, the shell and PowerShell installers choose the first applicable directory in this order: `$XDG_BIN_HOME`, `$XDG_DATA_HOME/../bin`, then `~/.local/bin`. Update any scripts or `PATH` entries that assume the previous Cargo location.

### Release archive layout

**breaking-changes:**

From 0.5.0, release asset filenames omit the version tag, allowing scripts to use GitHub’s `/latest` URLs. The archives add one directory level, so pass `--strip-components=1` to `tar` when extracting the binary directly into its destination.

### Shell installer archive checksums

**2026-09-astral-sh-ruff-release-notes:**

From 0.16.7, the standalone shell installer embeds the checksums of the release archives it downloads.

### Signed release binaries

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.0, macOS and Windows executables in release archives and Python wheels are code-signed for publisher verification and allowlisting. The macOS executables are notarized, and the Windows executables carry timestamped Authenticode signatures.

### Conda-forge package

**2026-10-astral-sh-ruff-release-notes:**

From 0.17.0, the conda-forge package is Python-independent, includes shell completions, and adds `linux-riscv64`, `win-arm64`, and `linux-ppc64le` builds. Switch conda-forge callers using `python -m ruff` or `import ruff` to the `ruff` executable on `PATH`.

### Release downloads

**0.12.0:**

Version 0.12.6 was yanked after an incomplete PyPI upload, and 0.12.7 republishes the same code with corrected package metadata. Release binaries for `riscv64` are available from 0.12.9.

### WASM logging and release artifacts

**0.14.0:**

WASM integrations must explicitly initialize logging from 0.14.12. Version 0.14.12 was published to PyPI, and the identical 0.14.13 release provides the Git tag and release artifacts after a WASM publishing issue.

### Windows CPU compatibility

**changelog:**

Ruff 0.16.4 fixes an `InvalidInstruction` failure on Windows CPUs without `POPCNT` support.

## Containers and source builds

### Alpine container images

**0.10.0:**

The `ruff:alpine` Docker image now uses Alpine 3.21. The `ruff:alpine3.20` tag stops receiving updates.

### Images, release artifacts, and source builds

**0.15.0:**

`ruff:alpine` moves to Alpine 3.23, and `ruff:debian` and `ruff:debian-slim` move to Debian 13 (Trixie). Source builds require Rust 1.91 or later, and users of big-endian `ppc64` must build from source. From 0.15.1, GitHub releases omit WASM artifacts. From 0.15.19, Ruff crates are published on crates.io.

### Rust toolchain for source builds

**0.12.0:**

Source distributions omit `rust-toolchain.toml`. Downstream builds can use a toolchain that meets Ruff’s minimum supported Rust version without pulling the newer toolchain pinned for release builds.

### Rust version for source builds

**0.13.0:**

From 0.13.1, building Ruff from source requires Rust 1.88 or later.

**2026-10-astral-sh-ruff-release-notes:**

Building Ruff 0.16.10 from source requires Rust 1.97 or later.

**2026-11-astral-sh-ruff-release-notes:**

Ruff 0.17.6 requires Rust 1.98 or later to build from source. The project's Rust toolchain is 1.100.

### FreeBSD source builds

**2026-11-astral-sh-ruff-release-notes:**

Ruff 0.17.5 fixes FreeBSD source builds with the Rust `libc` crate at version 0.2.190.
