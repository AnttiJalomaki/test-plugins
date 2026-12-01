# Dependency Resolution and Lockfiles

## Resolution policies and requirement inputs

### Stable-first prerelease resolution

The default `if-necessary` policy tries stable releases first and considers prereleases when no stable candidate meets the active constraints, including constraints discovered transitively. The old `if-necessary-or-explicit` name is a deprecated alias, and `--prerelease-package` can set a policy for an individual dependency. (0.12.5)

```sh
uv lock --prerelease disallow
```

### Dependency exclusions and scoped overrides

uv supports dependency exclusions from 0.9.8. Starting in 0.10.8, those exclusions also apply to inline scripts and when upgrading tools with `uv tool upgrade`. (0.9-0.10)

Exclusions apply to direct requirements too. Scoped exclusions and overrides can restrict a rule to part of the dependency graph, and a scoped override can add a dependency. (0.11.32)

### Resolving with selected source overrides

`--no-sources` requires a fresh resolution, so it conflicts with `--frozen`. (0.6-0.8)

Use `--no-sources-package` to ignore the configured source for a selected dependency while keeping source overrides for the other dependencies. (0.9-0.10)

```sh
uv lock --no-sources-package example-lib
```

### Dependency bounds when adding requirements

`uv add --bounds` and the `add-bounds` configuration setting are stable in 0.10. Bounds also apply when adding dependencies to a script using `uv add --script`. (0.9-0.10)

### Dependency group upgrades and editable installs

Use `uv lock --upgrade-group dev` to upgrade dependencies in a group and `uv sync --no-editable-package example-lib` to install a selected package non-editably. `uv pip install --no-editable` also accepts editable inputs and installs them non-editably. (0.11.32)

### Editable requirements in constraints

uv rejects `-e` entries in constraints files included with `-c`. Put editable requirements in a requirements file passed with `-r`, or pass them directly with `--editable`. (2026-10-uv-release-notes)

### One path per requirements-file option

Each occurrence of `--constraint`, `--override`, `--exclude`, or `--build-constraint` takes a single path, including paths with spaces. Repeat the flag for multiple paths, for example `-c a.txt -c 'b constraints.txt'`, or keep space-separated lists in `UV_CONSTRAINT`, `UV_OVERRIDE`, `UV_EXCLUDE`, and `UV_BUILD_CONSTRAINT`. (2026-10-uv-release-notes)

### Python upper bounds in pip checks

`uv pip check` and `uv pip install --strict` ignore `Requires-Python` upper bounds, matching uv's resolver. (2026-10-uv-release-notes)

### PEP 508 requirement syntax

Markers accept operators directly before a parenthesized expression, for example `python_version >= '3.12' and(sys_platform == 'linux')`. Validation of `[build-system].requires` by `uv_build` accepts direct URLs, including Mercurial URLs and archive URLs without filename extensions. (2026-10-uv-release-notes)

### Release cutoffs and eligible artifacts

`exclude-newer` accepts a relative duration for a rolling release cutoff, with per-package opt-outs. In 0.10, changing the cutoff keeps locked versions that still qualify. Use `--upgrade` or `--upgrade-package` to request upgrades for eligible packages. (0.9-0.10)

`exclude-newer` omits distributions uploaded after the cutoff from lockfiles and generated requirements hashes, even for releases with eligible artifacts. (2026-09-uv-release-notes)

### Preview upgrades of declared constraints and index selection

`uv upgrade` can update a single declared constraint or multiple declarations of the same dependency split by environment markers. It rejects Git revision upgrades. (0.11.32)

`uv upgrade` honors configured and command-line index settings, including credentials. (2026-09-uv-release-notes)

## Lockfile freshness, validation, and representation

### Lockfile and environment freshness checks

`uv lock --check` and `uv sync --check` return exit status `1` when the lockfile or environment is stale. Exit status `2` denotes an error. (0.6-0.8)

### Preview enforcement of canonical lockfile formatting

`uv lock --check` and commands using `--locked` reject lockfiles whose formatting differs from uv's canonical output. Use `uv --preview lock --refresh` to rewrite the file. (0.11.32)

### Lockfile validation and diagnostics

uv checks that dependency requirements in `uv.lock` match locked versions and reports dependencies whose package entries are missing. When `--locked` rejects a lockfile, uv explains why it needs updating. (2026-11-uv-release-notes)

### Equivalent requirements and platform markers

uv can reuse a lockfile when dependency declarations are semantically equivalent. Enable `lockfile-normalization` to also write normalized requirement declarations to the lockfile. (2026-09-uv-release-notes)

Equivalent platform markers written in different forms pass the marker comparison in `uv lock --locked`. (2026-11-uv-release-notes)

### Preview lockfiles without package metadata

uv can read and write lockfiles that omit `package.metadata` in preview. Lockfile validation still checks direct URL constraints. (0.12.5)

`lock-without-metadata` supports all dependency types and retains `package.metadata` for remote URL dependencies so uv can validate them offline. (2026-09-uv-release-notes)

### Preview lockfile resolution inputs

Enable `resolution-inputs` to omit unused resolution settings and redundant runtime constraints from `uv.lock`, including redundant constraints involving prereleases. Unused settings are ignored when checking lockfile freshness. (2026-09-uv-release-notes)

### Preview frozen commands without a workspace manifest

Enable `frozen-lockfile` to use `uv sync`, `uv export`, `uv tree`, and `uv workspace metadata` with `--frozen` and only `uv.lock`. This enables dependency-only container layers before copying project sources. (2026-10-uv-release-notes)

```sh
uv sync --preview-features frozen-lockfile --frozen --no-install-local
```

### Hashes for reachable wheels

uv filters out unreachable wheels before requiring hashes for `uv.lock`. (2026-11-uv-release-notes)

## Hashes for requirements and build dependencies

### Requirements-file and constraint hash checking

A `--require-hashes` line in a requirements file enables hash checking in `uv pip install` and `uv pip sync`. Pin named requirements with `==` and supply at least one secure digest per requirement, such as SHA-256, on the requirement or in a matching constraints file. (0.12.5)

`--require-hashes` and `--verify-hashes` check supplied hashes for registry requirements pinned with `===` and apply hash constraints to every occurrence of a repeated requirement. Hashes on a public-version pin also apply to matching local versions when no exact local-version hash is supplied. (2026-09-uv-release-notes)

A `--require-hashes` directive in a constraints file included with `-c` requires hashes for the whole installation. `--no-require-hashes` and `require-hashes = false` still verify supplied hashes, and relocking verifies unchanged requirements against existing lockfile hashes. (2026-10-uv-release-notes)

### Direct archive hashes

uv verifies direct URL hashes in `pyproject.toml` dependencies and preserves direct archive hashes in `uv pip freeze`. Use the same hash algorithm across repeated hashes for a direct archive. (0.11.32)

### Verification of index and lockfile hashes

uv verifies PEP 658 metadata sidecars, wheels, and source distributions against hashes supplied by the index. It verifies source archives against hashes in `uv.lock` before reading their metadata or running their build backends. (2026-09-uv-release-notes)

### Hashes in build constraints

`build-constraint-dependencies` entries can carry hashes to verify downloaded build dependencies. (2026-09-uv-release-notes)

### Preview required hashes for build dependencies

Use `--require-build-hashes` to require hashes for direct and transitive build requirements. (2026-10-uv-release-notes)

## PEP 751 locks

### Filenames, format inference, and required fields

For PEP 751 locks, use `pylock.toml` or `pylock.<name>.toml`. `uv export` and `uv pip compile` infer the format from the output filename, and pip-interface commands reject arbitrary `.toml` names as requirements files. (0.6-0.8)

```sh
uv pip compile requirements.in -o pylock.app.toml
uv pip sync pylock.app.toml
```

A PEP 751 lockfile must contain a `packages` array, which may be empty, and a name such as `pylock.dev.toml` may have only one nonempty name segment between `pylock` and `toml`. A declared artifact size must match the downloaded or cached file. (0.12.5)

### Wheel filtering in PEP 751 locks

`uv pip compile` applies binary-selection options such as `--no-binary` to wheels in PEP 751 output. `pylock.toml` wheel filtering also accounts for compatibility tags and `Requires-Python` as of 0.10.5. (0.9-0.10)

### PEP 751 installation and validation

When a `pylock.toml` artifact has both a local path and a URL, uv prefers the local artifact. uv enforces `--require-hashes`, rejects duplicate active package entries and unsupported `lock-version` values, and checks each selected package's `packages.requires-python` against the environment. (0.11.32)

### Preview PEP 751 installation changes

uv warns about empty artifact hash tables ahead of future rejection and rejects wheel filenames whose package name or version disagrees with the lock entry. Installs and syncs from `pylock.toml` honor synthetic default groups. (2026-09-uv-release-notes)

### Preview PEP 751 export changes

When exporting `pylock.toml`, uv generates missing artifact hashes required by PEP 751. It also writes local paths relative to the output file. (2026-09-uv-release-notes)

### PEP 751 environment restrictions

Exported `pylock.toml` files include supported environment restrictions, which `uv pip install` and `uv pip sync` enforce when consuming the lock. (2026-10-uv-release-notes)

## Platform resolution and wheel variants

### Resolver and export controls

`uv pip compile` honors `required-environments`, and universal resolution can split by Python version when `Requires-Python` is discovered in distribution metadata. `uv tree` can emit JSON, and `uv export --emit-index-url --emit-find-links` includes those directives in requirements output. (0.11.32)

### Required wheel coverage by platform and Python version

uv checks `required-environments` against wheel coverage within each resolver fork. Darwin `platform_release` markers in `required-environments` use macOS wheel deployment targets, so a wheel that needs a newer macOS release cannot satisfy the older baseline. (2026-09-uv-release-notes)

### Preview minimum Linux libc versions

Set `minimum-libc-version` to require universal resolutions to support specified minimum versions of glibc and musl. (2026-09-uv-release-notes)

### Preview wheel variants, sources, and hardware selection

Enable `wheel-variants` for PEP 825 wheel labels and index-level variant metadata. Versions with invalid variant metadata are skipped, and platform-specific resolution can rank variants with no required properties or with properties from PEP 850 static providers. Selection also detects NVIDIA GPU capabilities, and diagnostics identify unsupported required properties. (2026-10-uv-release-notes)

Platform-specific resolutions can install wheel variants from local paths, direct URLs, and Git repositories. Variant selection detects x86-64 microarchitecture levels, AArch64 architecture versions, and Google TPUs. (2026-11-uv-release-notes)

## Exports and machine-readable reports

### Machine-readable dependency reports

`uv export` can produce a CycloneDX SBOM. In preview, `uv sync` can emit a JSON summary of the package changes it made. (0.9-0.10)

### Preview CycloneDX artifact details

CycloneDX SBOM exports in preview include distribution artifact URLs and hashes by default. (0.12.5)

### Preview batch exports

Enable `batch-export` to use `uv export --batch` and export multiple dependency selections from the same lockfile in a single invocation. (2026-09-uv-release-notes)
