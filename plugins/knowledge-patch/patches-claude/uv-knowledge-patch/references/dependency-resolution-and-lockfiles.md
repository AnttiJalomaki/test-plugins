# Dependency Resolution and Lockfiles

## Resolution policies and requirement syntax

### Stable-first prerelease resolution (0.12.5)

The default `if-necessary` policy tries stable releases first and considers prereleases when no stable candidate meets the active constraints, including constraints discovered transitively. The old `if-necessary-or-explicit` name is a deprecated alias, and `--prerelease-package` can set a policy for an individual dependency.

```sh
uv lock --prerelease disallow
```

### Relative release cutoffs (0.9-0.10)

`exclude-newer` accepts a relative duration for a rolling release cutoff, with per-package opt-outs. In 0.10, changing the cutoff keeps locked versions that still qualify. Use `--upgrade` or `--upgrade-package` to request upgrades for eligible packages.

### Upload cutoffs for individual artifacts (2026-09-uv-release-notes)

`exclude-newer` omits distributions uploaded after the cutoff from lockfiles and generated requirements hashes, even for releases with eligible artifacts.

### Dependency exclusions (0.9-0.10)

uv supports dependency exclusions from 0.9.8. Starting in 0.10.8, those exclusions also apply to inline scripts and when upgrading tools with `uv tool upgrade`.

### Scoped dependency rules (0.11.32)

Exclusions apply to direct requirements too. Scoped exclusions and overrides can restrict a rule to part of the dependency graph, and a scoped override can add a dependency.

### Resolving without configured sources (0.6-0.8)

`--no-sources` requires a fresh resolution, so it conflicts with `--frozen`.

### Disable sources for individual dependencies (0.9-0.10)

Use `--no-sources-package` to ignore the configured source for a selected dependency while keeping source overrides for the other dependencies.

```sh
uv lock --no-sources-package example-lib
```

### PEP 508 requirement syntax (2026-10-uv-release-notes)

Markers accept operators directly before a parenthesized expression, for example `python_version >= '3.12' and(sys_platform == 'linux')`. Validation of `[build-system].requires` by `uv_build` accepts direct URLs, including Mercurial URLs and archive URLs without filename extensions.

### Python upper bounds in pip checks (2026-10-uv-release-notes)

`uv pip check` and `uv pip install --strict` ignore `Requires-Python` upper bounds, matching uv's resolver.

## Requirements hashes and constraint inputs

### Requirements-file hash checking (0.12.5)

A `--require-hashes` line in a requirements file enables hash checking in `uv pip install` and `uv pip sync`. Pin named requirements with `==` and supply at least one secure digest per requirement, such as SHA-256, on the requirement or in a matching constraints file.

### Requirements-file hashes for pins and repeated entries (2026-09-uv-release-notes)

`--require-hashes` and `--verify-hashes` check supplied hashes for registry requirements pinned with `===` and apply hash constraints to every occurrence of a repeated requirement. Hashes on a public-version pin also apply to matching local versions when no exact local-version hash is supplied.

### Hash checking in included constraints (2026-10-uv-release-notes)

A `--require-hashes` directive in a constraints file included with `-c` requires hashes for the whole installation. `--no-require-hashes` and `require-hashes = false` still verify supplied hashes, and relocking verifies unchanged requirements against existing lockfile hashes.

### Editable requirements in constraints (2026-10-uv-release-notes)

uv rejects `-e` entries in constraints files included with `-c`. Put editable requirements in a requirements file passed with `-r`, or pass them directly with `--editable`.

### One path per requirements-file option (2026-10-uv-release-notes)

Each occurrence of `--constraint`, `--override`, `--exclude`, or `--build-constraint` takes a single path, including paths with spaces. Repeat the flag for multiple paths, for example `-c a.txt -c 'b constraints.txt'`, or keep space-separated lists in `UV_CONSTRAINT`, `UV_OVERRIDE`, `UV_EXCLUDE`, and `UV_BUILD_CONSTRAINT`.

### Direct archive hashes (0.11.32)

uv verifies direct URL hashes in `pyproject.toml` dependencies and preserves direct archive hashes in `uv pip freeze`. Use the same hash algorithm across repeated hashes for a direct archive.

### Verification of index and lockfile hashes (2026-09-uv-release-notes)

uv verifies PEP 658 metadata sidecars, wheels, and source distributions against hashes supplied by the index. It verifies source archives against hashes in `uv.lock` before reading their metadata or running their build backends.

### Hashes for reachable wheels (2026-11-uv-release-notes)

uv filters out unreachable wheels before requiring hashes for `uv.lock`.

## Lockfile freshness, validation, and reuse

### Lockfile and environment freshness checks (0.6-0.8)

`uv lock --check` and `uv sync --check` return exit status `1` when the lockfile or environment is stale. Exit status `2` denotes an error.

### Lockfile validation and diagnostics (2026-11-uv-release-notes)

uv checks that dependency requirements in `uv.lock` match locked versions and reports dependencies whose package entries are missing. When `--locked` rejects a lockfile, uv explains why it needs updating.

### Equivalent platform markers in locked mode (2026-11-uv-release-notes)

Equivalent platform markers written in different forms pass the marker comparison in `uv lock --locked`.

### Preview enforcement of canonical lockfile formatting (0.11.32)

`uv lock --check` and commands using `--locked` reject lockfiles whose formatting differs from uv's canonical output. Use `uv --preview lock --refresh` to rewrite the file.

### Equivalent requirements and normalized locks (2026-09-uv-release-notes)

uv can reuse a lockfile when dependency declarations are semantically equivalent. Enable `lockfile-normalization` to also write normalized requirement declarations to the lockfile.

### Preview lockfile resolution inputs (2026-09-uv-release-notes)

Enable `resolution-inputs` to omit unused resolution settings and redundant runtime constraints from `uv.lock`, including redundant constraints involving prereleases. Unused settings are ignored when checking lockfile freshness.

### Preview lockfiles without package metadata (0.12.5)

uv can read and write lockfiles that omit `package.metadata` in preview. Lockfile validation still checks direct URL constraints.

### Preview lock metadata for remote URLs (2026-09-uv-release-notes)

`lock-without-metadata` supports all dependency types and retains `package.metadata` for remote URL dependencies so uv can validate them offline.

## PEP 751 locks

### PEP 751 filenames and commands (0.6-0.8)

For PEP 751 locks, use `pylock.toml` or `pylock.<name>.toml`. `uv export` and `uv pip compile` infer the format from the output filename, and pip-interface commands reject arbitrary `.toml` names as requirements files.

```sh
uv pip compile requirements.in -o pylock.app.toml
uv pip sync pylock.app.toml
```

### Wheel filtering in PEP 751 locks (0.9-0.10)

`uv pip compile` applies binary-selection options such as `--no-binary` to wheels in PEP 751 output. `pylock.toml` wheel filtering also accounts for compatibility tags and `Requires-Python` as of 0.10.5.

### PEP 751 installation and validation (0.11.32)

When a `pylock.toml` artifact has both a local path and a URL, uv prefers the local artifact. uv enforces `--require-hashes`, rejects duplicate active package entries and unsupported `lock-version` values, and checks each selected package's `packages.requires-python` against the environment.

### Additional PEP 751 validation (0.12.5)

A PEP 751 lockfile must contain a `packages` array, which may be empty, and a name such as `pylock.dev.toml` may have only one nonempty name segment between `pylock` and `toml`. A declared artifact size must match the downloaded or cached file.

### Preview PEP 751 export changes (2026-09-uv-release-notes)

When exporting `pylock.toml`, uv generates missing artifact hashes required by PEP 751. It also writes local paths relative to the output file.

### Preview PEP 751 installation changes (2026-09-uv-release-notes)

uv warns about empty artifact hash tables ahead of future rejection and rejects wheel filenames whose package name or version disagrees with the lock entry. Installs and syncs from `pylock.toml` honor synthetic default groups.

### PEP 751 environment restrictions (2026-10-uv-release-notes)

Exported `pylock.toml` files include supported environment restrictions, which `uv pip install` and `uv pip sync` enforce when consuming the lock.

## Platform coverage and preview wheel variants

### Required wheel coverage by platform and Python version (2026-09-uv-release-notes)

uv checks `required-environments` against wheel coverage within each resolver fork. Darwin `platform_release` markers in `required-environments` use macOS wheel deployment targets, so a wheel that needs a newer macOS release cannot satisfy the older baseline.

### Preview minimum Linux libc versions (2026-09-uv-release-notes)

Set `minimum-libc-version` to require universal resolutions to support specified minimum versions of glibc and musl.

### Preview wheel variants (2026-10-uv-release-notes)

Enable `wheel-variants` for PEP 825 wheel labels and index-level variant metadata. Versions with invalid variant metadata are skipped, and platform-specific resolution can rank variants with no required properties or with properties from PEP 850 static providers. Selection also detects NVIDIA GPU capabilities, and diagnostics identify unsupported required properties.

### Preview wheel variant sources and hardware selection (2026-11-uv-release-notes)

Platform-specific resolutions can install wheel variants from local paths, direct URLs, and Git repositories. Variant selection detects x86-64 microarchitecture levels, AArch64 architecture versions, and Google TPUs.

## Resolution and export reports

### Resolver and export controls (0.11.32)

`uv pip compile` honors `required-environments`, and universal resolution can split by Python version when `Requires-Python` is discovered in distribution metadata. `uv tree` can emit JSON, and `uv export --emit-index-url --emit-find-links` includes those directives in requirements output.

### Preview batch exports (2026-09-uv-release-notes)

Enable `batch-export` to use `uv export --batch` and export multiple dependency selections from the same lockfile in a single invocation.

### Machine-readable dependency reports (0.9-0.10)

`uv export` can produce a CycloneDX SBOM. In preview, `uv sync` can emit a JSON summary of the package changes it made.

### Preview CycloneDX artifact details (0.12.5)

CycloneDX SBOM exports in preview include distribution artifact URLs and hashes by default.
