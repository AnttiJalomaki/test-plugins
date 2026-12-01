# Tooling and Operations

## Type checking and formatting

### Preview type checking, fixes, and project selection

`uv check` runs ty and uses the locked ty version when one is available. `uv --preview check --package api` checks a selected workspace member, and `uv --preview check --all-packages` checks the whole workspace. `--script` uses the script's locked dependencies, and `--no-sync` still allows uv to update the lockfile. Set `TY` or `RUFF` to a binary path for `uv check` or `uv format`, respectively. (0.11.32)

Use `uv check --fix` for automatic fixes or `uv check --no-install-project` (also `UV_NO_INSTALL_PROJECT=1`) to install dependencies without building or installing the project. Script checking now requires `--script`, and the ty subprocess honors uv's color, progress, and quiet settings. (0.12.5)

`uv check` works outside workspaces and in projects managed without uv, and honors `--python` and `UV_PYTHON`. When it selects members of a virtual workspace automatically, it respects ty exclusions. (2026-09-uv-release-notes)

### Formatter version selection

`uv format` in 0.10.0 uses Ruff 0.15.0 and its 2026 style. Use `uv format --version 0.14.14` to retain the earlier style. Starting in 0.10.3, preview mode supports Ruff version constraints and `exclude-newer`. (0.9-0.10)

## Tool execution and upgrades

### Executable provenance and local Python versions in `uvx`

`uvx foo` requires the requested distribution or one of its dependencies to provide the `foo` executable. Explicit `--from` allows running a command from `PATH` with the requested tool environment. (0.6-0.8)

`uvx` can run tools with CPython builds whose versions contain a local identifier, such as a custom build with a `+local` suffix. (2026-11-uv-release-notes)

### Preview tool lock upgrades

`uv tool upgrade` supports tools installed with `tool-install-locks` enabled. Changed upgrade settings are saved even when the installed tool version stays the same. (2026-10-uv-release-notes)

### Finding uv from subprocesses

uv sets `UV` to the path of its executable for any subprocess it launches, replacing a caller-supplied value. Read that variable to invoke the same uv executable from the subprocess. (0.6-0.8)

## Preview dependency audits and malware checks

### Audit services, selection, and reports

`uv audit` checks dependencies against OSV and includes links in its reports. The preview command appears in CLI help starting in 0.10.12. (0.9-0.10)

`uv audit` supports JSON and SARIF, reports adverse project statuses, and checks the dependency set selected by extras and groups. Use `--script` for inline-script dependencies, `--ignore` or `--ignore-until-fixed` to suppress advisories, and `--service-url` or `--service-format` to select the audit service. (0.11.32)

`uv audit --no-default-groups` excludes default groups, and advisory reports prefer PYSEC IDs, then GHSA IDs, then CVEs. Both `uv audit` and `uv tool audit` error in offline mode. (2026-10-uv-release-notes)

`uv audit` groups aliased OSV records into one vulnerability. It also reports quarantined packages when the index URLs differ only in redacted query values. (2026-11-uv-release-notes)

### Preview malware checks

uv can block installation of a locked package flagged as malware. The `audit.malware-check` and `audit.malware-check-url` settings control the check and its endpoint. (0.11.32)

### Preview tool audit and malware checks

`uv tool audit` can audit one or all installed tools. Preview malware checks for locked tools run before cache reuse. (0.12.5)

## Configuration and automation

### Preview settings in configuration files

Preview features can be configured in `uv.toml` or `pyproject.toml`. (0.11.32)

### Environment controls for automation

Set `UV_NO_SYSTEM_CONFIG=1` to skip system configuration or `UV_NO_PROJECT=1` to skip project discovery. `UV_NO_INSTALL_PROJECT`, `UV_NO_INSTALL_WORKSPACE`, and `UV_NO_INSTALL_LOCAL` expose the corresponding sync installation exclusions to CI jobs. (0.11.32)

### Environment overrides for boolean settings

Use `UV_NO_CACHE=false`, `UV_OFFLINE=false`, or `UV_SYSTEM_CERTS=false` to override the corresponding `true` value in configuration. (2026-10-uv-release-notes)

### Settings inspection

`--show-settings` prints the settings and exits before running the command. (2026-09-uv-release-notes)

### Pip install and sync checks with JSON output

`uv pip install --check` and `uv pip sync --check` report planned changes without modifying the environment. Both commands support `--output-format json` with `--check` and `--dry-run`. (2026-09-uv-release-notes)

```sh
uv pip sync --check --output-format json requirements.txt
```

### Package-operation exit codes

Package operations return exit status `1` for expected failures and `2` for recognized operational and internal failures. (2026-09-uv-release-notes)

## Cache behavior and compatibility

### Preview cache size and cleanup reports

`uv cache size --output-format` selects automatic formatting, human-readable sizes, or raw bytes. The `cache-physical-space` feature reports physically reclaimed space during cleanup and falls back to logical file sizes if the filesystem lacks physical-space accounting. (0.12.5)

### Cache and build backend on upgrade

After upgrading to 0.13, uv may download or rebuild dependencies as it repopulates changed cache entries. Multiple uv versions can still share a cache directory, and projects that cap `uv_build` below 0.13 can update the build requirement to `uv_build>=0.13.0,<0.14` to adopt the new backend. (2026-10-uv-release-notes)

### Release, cache, lockfile, and crate compatibility

Breaking changes bump uv's minor version, and patch releases can include enhancements. Cache formats can change in either release, while the public `uv.lock` schema version changes only in a breaking minor release. The `uv`, `uv-build`, and `uv-version` crates follow uv's policy, with CLI versioning for `uv` and `uv-build` and an unstable Rust API. Other uv crates use `0.0.x` and bump the patch on every uv release without a stability guarantee. (0.11.32)

## Distribution acceptance and archive handling

### Distribution acceptance

uv may reject malformed or ambiguous ZIP and TAR archives accepted by earlier releases. Wheels with multiple `.dist-info` directories and wheels or source distributions with mismatched package names are rejected. (0.11.32)

### Supported distribution archives

Source distributions must use `.tar.gz` or legacy `.zip`, including those referenced by existing lockfiles. ZIP entries, including wheel entries, must use stored, DEFLATE, or zstd compression. (0.12.5)

### Reserved interpreter names in wheels

uv rejects wheel entry points that match reserved interpreter names case-insensitively, including names such as `Python`, `python.py`, and `Python.exe`. It also rejects wheel data files whose installation would overwrite an interpreter. (0.12.5)

### Wheel acceptance checks

uv rejects wheels advertised by an index under a different package name and wheels whose ZIP data descriptor and central directory disagree on compressed size. (2026-11-uv-release-notes)

### Tar archive handling and sdist hashes

uv 0.13 stabilizes `tar-codec` for archive extraction, sdist builds, and publish-time metadata reads, with stricter validation and potentially different sdist bytes and hashes. Set `UV_LEGACY_TAR_BACKEND=1` for archives that require the legacy reader. uv 0.13.1 restores support for sdists with hard links or full-length tar user or group names. (2026-10-uv-release-notes)

## Containers, downloads, release binaries, and source builds

### Docker tool installation directory

Derived uv images set `UV_TOOL_BIN_DIR=/usr/local/bin`. When running `uv tool install` as a non-root user, set `UV_TOOL_BIN_DIR` to a writable directory on that user’s `PATH`. (0.6-0.8)

### Container tags and Python versions

The default Debian and Alpine images moved to Trixie and Alpine 3.22 in 0.9. In 0.10, switch from `uv:bookworm` and `uv:bookworm-slim` to the corresponding Trixie or Debian tags, from `uv:alpine3.21` to `uv:alpine3.22`, and from `uv:python3.8-*` to a newer Python tag. (0.9-0.10)

Python 3.15-based uv images have stable tags, and uv stopped publishing new Python 3.9- and 3.10-based images. The pip versions bundled upstream with CPython 3.9 and 3.10 still trust the affected eMudhra/emSign root. (2026-10-uv-release-notes)

### Default installer and interpreter download mirror

Starting in 0.10.8, standalone installers download uv from the project's release mirror, and managed CPython downloads also use the project's mirror by default. `uv format` starts downloading Ruff from the mirror in 0.10.10. (0.9-0.10)

### Signed release binaries

Starting with 0.12.12, executables in the macOS and Windows release archives and in `uv` and `uv_build` wheels for those platforms are code-signed. macOS executables are Developer ID-signed and notarized, and Windows executables have timestamped Authenticode signatures. (2026-09-uv-release-notes)

### Big-endian PowerPC binaries

On big-endian PPC64, build uv from source starting with 0.10, when prebuilt releases for that architecture end. (0.9-0.10)

### Rust version for source builds

Building uv from source requires Rust 1.98 or later. (2026-11-uv-release-notes)

### Rust URL API opt-in

Enable the `unsafe-url` feature of `uv-pep508` to use its raw `url::Url` APIs. (2026-10-uv-release-notes)
