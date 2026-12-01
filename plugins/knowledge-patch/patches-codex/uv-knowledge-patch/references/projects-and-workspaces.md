# Projects and Workspaces

## Project initialization and workspace membership

### Packaged initialization and the unpackaged layout

`uv init example` now creates a packaged application without preview, with a `uv_build` build system, source in `src/example`, and an `example` entry in `[project.scripts]`. Use `uv init --no-package example` for the unpackaged layout. (0.12.5)

```sh
uv init example
cd example
uv run example
```

In 0.11.32, preview `uv init` creates a packaged application by default. Use `uv --preview init --no-package example-app` to request the unpackaged layout. (0.11.32)

### Projects without package metadata

A `pyproject.toml` can omit `[project]` as of 0.8.18, so a dependency-group-only project can declare its groups without supplying package metadata. (0.6-0.8)

### Adding workspace subdirectories

`uv add` treats a subdirectory added from within a workspace as a workspace member by default. Use `uv add --no-workspace ./example-lib` to add it as a path dependency. (0.6-0.8)

### Literal workspace member paths

`uv init` and `uv add` record new workspace member paths as literals. A directory name containing glob characters such as `[` and `]` matches that directory by name. (2026-11-uv-release-notes)

### Project discovery from a path

From 0.10.11, `--project` accepts a `pyproject.toml` path directly and warns on other file paths. The `target-workspace-discovery` preview feature lets `uv run` discover the workspace from its target. (0.9-0.10)

## Local, editable, and Git dependencies

### Local dependencies without a build system

Directory path dependencies and workspace members depended on by another member are built and installed even without `[build-system]`, using `setuptools.build_meta:__legacy__` as the fallback. To install only a virtual dependency’s dependencies, set `package = false` on a path source or set `[tool.uv] package = false` in the dependency’s own `pyproject.toml`. (0.6-0.8)

```toml
[tool.uv.sources]
example-lib = { path = "./example-lib", package = false }
```

### Editable source conflicts

Mutually exclusive groups can use different `editable` settings for the same path dependency. When definitions can apply together, `editable = true` conflicts even with an omitted `editable` key, so declare the same setting throughout. (0.6-0.8)

### Workspace and Git dependency sources

A `path` source can target a member of another workspace, for example `lib = { path = "../other-workspace/packages/lib" }` under `[tool.uv.sources]`. Git dependencies can refer to archives stored in the repository, and Git refs in URLs must be percent-encoded where necessary, for example `@release%2F1.2`. (0.11.32)

### Git LFS for dependency sources

Git sources can opt into fetching Git LFS objects. `UV_GIT_LFS=1` enables LFS fetching through the environment. (0.9-0.10)

## Dependency groups and package selection

### Root groups and recorded workspace defaults

Commands run from a workspace member can select groups declared at the root. When syncing or exporting a selected member, request the root's groups explicitly to include them. (0.12.5)

uv records default groups and dependency-group Python requirements for workspace members and roots without a `[project]` table. Frozen sync uses each selected member's recorded defaults, and group Python requirements apply at non-project roots. (2026-10-uv-release-notes)

### Project exclusions with `--all-packages`

Project exclusion flags such as `--no-install-project` and `--no-emit-project` apply when `--all-packages` is set. (2026-09-uv-release-notes)

### Skipping packages without compatible distributions

`uv sync --no-install-package` can skip a named package even when that package has no distribution compatible with the target environment. (2026-11-uv-release-notes)

```sh
uv sync --no-install-package example-lib
```

### Rollback after failed or interrupted edits

`uv add`, `uv remove`, and `uv version` restore affected project, script, and lock files if the operation fails or is interrupted. `uv upgrade` restores `pyproject.toml` in those cases. (2026-09-uv-release-notes)

## Scripts and workspace inspection

### Inline scripts and remote requirements inputs

Options that accept `--with-requirements` or `--requirements` can read dependencies from a Python script’s PEP 723 metadata. For example, `uv pip install --requirements script.py` installs the requirements declared by `script.py`. (0.6-0.8)

Commands that read Python scripts as requirements inputs can read inline metadata from scripts without a filename extension or from HTTP(S) URLs. Remote `pylock.toml` inputs are also supported. (0.9-0.10)

### Script lockfile requirements

For inline scripts, `--locked` and `--frozen` require an existing script lockfile. (0.11.32)

### Workspace inspection and package selection

`uv workspace dir` prints the workspace directory and `uv workspace list --paths` lists member paths. Both utilities are stable in 0.10, while `uv workspace metadata` is still in preview. (0.9-0.10)

### Preview workspace script discovery

`uv --preview workspace list --scripts` lists workspace scripts, including extensionless scripts with a shebang. (0.11.32)

### Preview workspace metadata, environment selection, and schema

`uv workspace metadata` reports locked dependency information, module owners, workspace-exclusive groups, and best-effort details about the active environment. `--sync` reports `environment.root`, and `--sync --active` targets the active virtual environment. Metadata inspection also accepts `--script`. (0.11.32)

`uv workspace metadata` is read-only by default. Pass `--sync` to allow changes, and use `uv check` lock modes to control how the check command retrieves workspace metadata. (2026-09-uv-release-notes)

`uv workspace metadata --quiet` preserves the JSON on standard output while suppressing diagnostics. (0.12.5)

`uv workspace metadata` reports installed packages outside the selected resolution as well as packages in it. Each module's owners are now nested inside an object in the JSON output. (2026-10-uv-release-notes)

Pass `--output-version` to request the schema version your JSON consumer expects. (2026-11-uv-release-notes)

```sh
uv --preview workspace metadata --output-version "$SCHEMA_VERSION"
```

## Isolated builds and build validation

### Extra build dependencies and runtime matching

`extra-build-dependencies` is stable in 0.10 and can be used without enabling preview. (0.9-0.10)

`extra-build-dependencies`, in preview in 0.6-0.8, can add dependencies to a package’s isolated build, with `match-runtime = true` selecting the version resolved for runtime. Runtime matching requires static package metadata, and an object entry with its own version specifier must explicitly set `match-runtime = false`. (0.6-0.8)

### Installation order without build isolation

uv installs packages that use isolated builds before the packages selected to build without isolation, so the latter can use dependencies already installed in the target environment. (0.6-0.8)

### Preview build-dependency validation

Enable `build-dependency-check` to validate build requirements when running `uv build --no-build-isolation`. Pass `--skip-dependency-check` to bypass that validation. (2026-09-uv-release-notes)

```sh
uv build --no-build-isolation --preview-features build-dependency-check
```

### Preview lazy imports in build hooks

Enable `build-lazy-imports` to run build-backend hooks with lazy imports on CPython 3.15 and later. (2026-09-uv-release-notes)

### Build restrictions and backend pins

`--no-build` allows metadata builds for first-party workspace projects. uv uses the bundled `uv_build` backend only when its version satisfies the active version pins. (2026-09-uv-release-notes)

### Build metadata and license validation

`uv build` requires UTF-8 license files and a match for every `project.license-files` glob. In 0.10.10, `uv_build` rejects invalid classifiers and warns on license classifiers. (0.9-0.10)

`uv_build` supports PEP 794's `import-names` and `import-namespaces`, and source distributions can preserve compatibility with TOML 1.0 readers when project metadata uses TOML 1.1. PEP 517 `backend-path` entries must exist and resolve inside the source tree, including after resolving symlinks. (0.11.32)

### Build output directory safety

`uv build --clear` rejects an output directory that contains the source project or input source distribution, including through symlinks. Choose a directory such as `dist/` inside the project when building from the project directory. (2026-10-uv-release-notes)

### Custom build cache keys

uv rejects invalid custom build cache keys, so an invalid entry now needs to be corrected before the build can proceed. (2026-10-uv-release-notes)
