# Tooling and Operations

## Tool execution and interpreter selection

### Executable provenance in `uvx` (0.6-0.8)

`uvx foo` requires the requested distribution or one of its dependencies to provide the `foo` executable. Explicit `--from` allows running a command from `PATH` with the requested tool environment.

### Global Python pins for tools (0.9-0.10)

`uv tool run` and `uv tool install` use the pin set with `uv python pin --global` when there is no explicit Python request. An installed tool keeps its interpreter unless `--reinstall` or `--python` is supplied, and a saved explicit `--python` request takes precedence over the global pin.

### Preview tool lock upgrades (2026-10-uv-release-notes)

`uv tool upgrade` supports tools installed with `tool-install-locks` enabled. Changed upgrade settings are saved even when the installed tool version stays the same.

### Local CPython version identifiers in `uvx` (2026-11-uv-release-notes)

`uvx` can run tools with CPython builds whose versions contain a local identifier, such as a custom build with a `+local` suffix.

## Type checking and formatting

### Preview type checking with `uv check` (0.11.32)

`uv check` runs ty and uses the locked ty version when one is available. `uv --preview check --package api` checks a selected workspace member, and `uv --preview check --all-packages` checks the whole workspace. `--script` uses the script's locked dependencies, and `--no-sync` still allows uv to update the lockfile. Set `TY` or `RUFF` to a binary path for `uv check` or `uv format`, respectively.

### Preview type-checking controls (0.12.5)

Use `uv check --fix` for automatic fixes or `uv check --no-install-project` (also `UV_NO_INSTALL_PROJECT=1`) to install dependencies without building or installing the project. Script checking now requires `--script`, and the ty subprocess honors uv's color, progress, and quiet settings.

### Preview Python and project selection for `uv check` (2026-09-uv-release-notes)

`uv check` works outside workspaces and in projects managed without uv, and honors `--python` and `UV_PYTHON`. When it selects members of a virtual workspace automatically, it respects ty exclusions.

### Formatter version selection (0.9-0.10)

`uv format` in 0.10.0 uses Ruff 0.15.0 and its 2026 style. Use `uv format --version 0.14.14` to retain the earlier style. Starting in 0.10.3, preview mode supports Ruff version constraints and `exclude-newer`.

## Preview dependency audits and malware checks

### Preview dependency auditing (0.9-0.10)

`uv audit` checks dependencies against OSV and includes links in its reports. The preview command appears in CLI help starting in 0.10.12.

### Preview audit controls and reports (0.11.32)

`uv audit` supports JSON and SARIF, reports adverse project statuses, and checks the dependency set selected by extras and groups. Use `--script` for inline-script dependencies, `--ignore` or `--ignore-until-fixed` to suppress advisories, and `--service-url` or `--service-format` to select the audit service.

### Preview malware checks (0.11.32)

uv can block installation of a locked package flagged as malware. The `audit.malware-check` and `audit.malware-check-url` settings control the check and its endpoint.

### Preview tool audit and malware checks (0.12.5)

`uv tool audit` can audit one or all installed tools. Preview malware checks for locked tools run before cache reuse.

### Preview audit selection and reporting (2026-10-uv-release-notes)

`uv audit --no-default-groups` excludes default groups, and advisory reports prefer PYSEC IDs, then GHSA IDs, then CVEs. Both `uv audit` and `uv tool audit` error in offline mode.

### Preview audit report matching (2026-11-uv-release-notes)

`uv audit` groups aliased OSV records into one vulnerability. It also reports quarantined packages when the index URLs differ only in redacted query values.

## Build dependencies, isolation, and metadata

### Extra build dependencies and runtime matching (0.6-0.8; 0.9-0.10)

`extra-build-dependencies` is stable in 0.10 and can be used without enabling preview (0.9-0.10); it was a preview feature in 0.6-0.8. It can add dependencies to a package’s isolated build, with `match-runtime = true` selecting the version resolved for runtime. Runtime matching requires static package metadata, and an object entry with its own version specifier must explicitly set `match-runtime = false`.

### Installation order without build isolation (0.6-0.8)

uv installs packages that use isolated builds before the packages selected to build without isolation, so the latter can use dependencies already installed in the target environment.

### Build metadata validation (0.9-0.10)

`uv build` requires UTF-8 license files and a match for every `project.license-files` glob. In 0.10.10, `uv_build` rejects invalid classifiers and warns on license classifiers.

### Build metadata and validation (0.11.32)

`uv_build` supports PEP 794's `import-names` and `import-namespaces`, and source distributions can preserve compatibility with TOML 1.0 readers when project metadata uses TOML 1.1. PEP 517 `backend-path` entries must exist and resolve inside the source tree, including after resolving symlinks.

### Hashes in build constraints (2026-09-uv-release-notes)

`build-constraint-dependencies` entries can carry hashes to verify downloaded build dependencies.

### Preview required hashes for build dependencies (2026-10-uv-release-notes)

Use `--require-build-hashes` to require hashes for direct and transitive build requirements.

### Preview build-dependency validation (2026-09-uv-release-notes)

Enable `build-dependency-check` to validate build requirements when running `uv build --no-build-isolation`. Pass `--skip-dependency-check` to bypass that validation.

```sh
uv build --no-build-isolation --preview-features build-dependency-check
```

### Preview lazy imports in build hooks (2026-09-uv-release-notes)

Enable `build-lazy-imports` to run build-backend hooks with lazy imports on CPython 3.15 and later.

### Build restrictions and backend pins (2026-09-uv-release-notes)

`--no-build` allows metadata builds for first-party workspace projects. uv uses the bundled `uv_build` backend only when its version satisfies the active version pins.

## Distribution acceptance and build output

### Distribution acceptance (0.11.32)

uv may reject malformed or ambiguous ZIP and TAR archives accepted by earlier releases. Wheels with multiple `.dist-info` directories and wheels or source distributions with mismatched package names are rejected.

### Supported distribution archives (0.12.5)

Source distributions must use `.tar.gz` or legacy `.zip`, including those referenced by existing lockfiles. ZIP entries, including wheel entries, must use stored, DEFLATE, or zstd compression.

### Reserved interpreter names in wheels (0.12.5)

uv rejects wheel entry points that match reserved interpreter names case-insensitively, including names such as `Python`, `python.py`, and `Python.exe`. It also rejects wheel data files whose installation would overwrite an interpreter.

### Wheel acceptance checks (2026-11-uv-release-notes)

uv rejects wheels advertised by an index under a different package name and wheels whose ZIP data descriptor and central directory disagree on compressed size.

### Tar archive handling and sdist hashes (2026-10-uv-release-notes)

uv 0.13 stabilizes `tar-codec` for archive extraction, sdist builds, and publish-time metadata reads, with stricter validation and potentially different sdist bytes and hashes. Set `UV_LEGACY_TAR_BACKEND=1` for archives that require the legacy reader. uv 0.13.1 restores support for sdists with hard links or full-length tar user or group names.

### Build output directory safety (2026-10-uv-release-notes)

`uv build --clear` rejects an output directory that contains the source project or input source distribution, including through symlinks. Choose a directory such as `dist/` inside the project when building from the project directory.

### Custom build cache keys (2026-10-uv-release-notes)

uv rejects invalid custom build cache keys, so an invalid entry now needs to be corrected before the build can proceed.

## Configuration, checks, and cache reports

### Preview settings in configuration files (0.11.32)

Preview features can be configured in `uv.toml` or `pyproject.toml`.

### Environment controls for automation (0.11.32)

Set `UV_NO_SYSTEM_CONFIG=1` to skip system configuration or `UV_NO_PROJECT=1` to skip project discovery. `UV_NO_INSTALL_PROJECT`, `UV_NO_INSTALL_WORKSPACE`, and `UV_NO_INSTALL_LOCAL` expose the corresponding sync installation exclusions to CI jobs.

### Environment overrides for boolean settings (2026-10-uv-release-notes)

Use `UV_NO_CACHE=false`, `UV_OFFLINE=false`, or `UV_SYSTEM_CERTS=false` to override the corresponding `true` value in configuration.

### Settings inspection (2026-09-uv-release-notes)

`--show-settings` prints the settings and exits before running the command.

### Pip install and sync checks with JSON output (2026-09-uv-release-notes)

`uv pip install --check` and `uv pip sync --check` report planned changes without modifying the environment. Both commands support `--output-format json` with `--check` and `--dry-run`.

```sh
uv pip sync --check --output-format json requirements.txt
```

### Package-operation exit codes (2026-09-uv-release-notes)

Package operations return exit status `1` for expected failures and `2` for recognized operational and internal failures.

### Preview cache size and cleanup reports (0.12.5)

`uv cache size --output-format` selects automatic formatting, human-readable sizes, or raw bytes. The `cache-physical-space` feature reports physically reclaimed space during cleanup and falls back to logical file sizes if the filesystem lacks physical-space accounting.

## Releases, cache compatibility, and source builds

### Release, cache, lockfile, and crate compatibility (0.11.32)

Breaking changes bump uv's minor version, and patch releases can include enhancements. Cache formats can change in either release, while the public `uv.lock` schema version changes only in a breaking minor release. The `uv`, `uv-build`, and `uv-version` crates follow uv's policy, with CLI versioning for `uv` and `uv-build` and an unstable Rust API. Other uv crates use `0.0.x` and bump the patch on every uv release without a stability guarantee.

### Cache and build backend on upgrade (2026-10-uv-release-notes)

After upgrading to 0.13, uv may download or rebuild dependencies as it repopulates changed cache entries. Multiple uv versions can still share a cache directory, and projects that cap `uv_build` below 0.13 can update the build requirement to `uv_build>=0.13.0,<0.14` to adopt the new backend.

### Signed release binaries (2026-09-uv-release-notes)

Starting with 0.12.12, executables in the macOS and Windows release archives and in `uv` and `uv_build` wheels for those platforms are code-signed. macOS executables are Developer ID-signed and notarized, and Windows executables have timestamped Authenticode signatures.

### Default installer and interpreter download mirror (0.9-0.10)

Starting in 0.10.8, standalone installers download uv from the project's release mirror, and managed CPython downloads also use the project's mirror by default. `uv format` starts downloading Ruff from the mirror in 0.10.10.

### Big-endian PowerPC binaries (0.9-0.10)

On big-endian PPC64, build uv from source starting with 0.10, when prebuilt releases for that architecture end.

### Rust version for source builds (2026-11-uv-release-notes)

Building uv from source requires Rust 1.98 or later.

### Rust URL API opt-in (2026-10-uv-release-notes)

Enable the `unsafe-url` feature of `uv-pep508` to use its raw `url::Url` APIs.
