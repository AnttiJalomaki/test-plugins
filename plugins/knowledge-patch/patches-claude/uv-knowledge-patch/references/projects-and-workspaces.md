# Projects and Workspaces

## Project initialization and workspace membership

### Packaged and unpackaged initialization (0.11.32; 0.12.5)

`uv init example` now creates a packaged application without preview, with a `uv_build` build system, source in `src/example`, and an `example` entry in `[project.scripts]`. Use `uv init --no-package example` for the unpackaged layout.

```sh
uv init example
cd example
uv run example
```

In 0.11.32, preview `uv init` creates a packaged application by default. Use `uv --preview init --no-package example-app` to request the unpackaged layout.

### Projects without package metadata (0.6-0.8)

A `pyproject.toml` can omit `[project]` as of 0.8.18, so a dependency-group-only project can declare its groups without supplying package metadata.

### Adding workspace subdirectories (0.6-0.8)

`uv add` treats a subdirectory added from within a workspace as a workspace member by default. Use `uv add --no-workspace ./example-lib` to add it as a path dependency.

### Literal workspace member paths (2026-11-uv-release-notes)

`uv init` and `uv add` record new workspace member paths as literals. A directory name containing glob characters such as `[` and `]` matches that directory by name.

## Dependency sources, bounds, and edits

### Local dependencies without a build system (0.6-0.8)

Directory path dependencies and workspace members depended on by another member are built and installed even without `[build-system]`, using `setuptools.build_meta:__legacy__` as the fallback. To install only a virtual dependency’s dependencies, set `package = false` on a path source or set `[tool.uv] package = false` in the dependency’s own `pyproject.toml`.

```toml
[tool.uv.sources]
example-lib = { path = "./example-lib", package = false }
```

### Editable source conflicts (0.6-0.8)

Mutually exclusive groups can use different `editable` settings for the same path dependency. When definitions can apply together, `editable = true` conflicts even with an omitted `editable` key, so declare the same setting throughout.

### Workspace and Git dependency sources (0.11.32)

A `path` source can target a member of another workspace, for example `lib = { path = "../other-workspace/packages/lib" }` under `[tool.uv.sources]`. Git dependencies can refer to archives stored in the repository, and Git refs in URLs must be percent-encoded where necessary, for example `@release%2F1.2`.

### Git LFS for dependency sources (0.9-0.10)

Git sources can opt into fetching Git LFS objects. `UV_GIT_LFS=1` enables LFS fetching through the environment.

### Dependency bounds when adding requirements (0.9-0.10)

`uv add --bounds` and the `add-bounds` configuration setting are stable in 0.10. Bounds also apply when adding dependencies to a script using `uv add --script`.

### Dependency group upgrades and editable installs (0.11.32)

Use `uv lock --upgrade-group dev` to upgrade dependencies in a group and `uv sync --no-editable-package example-lib` to install a selected package non-editably. `uv pip install --no-editable` also accepts editable inputs and installs them non-editably.

### Preview upgrades of declared dependency constraints (0.11.32)

`uv upgrade` can update a single declared constraint or multiple declarations of the same dependency split by environment markers. It rejects Git revision upgrades.

### Preview index selection for `uv upgrade` (2026-09-uv-release-notes)

`uv upgrade` honors configured and command-line index settings, including credentials.

### Rollback after failed or interrupted edits (2026-09-uv-release-notes)

`uv add`, `uv remove`, and `uv version` restore affected project, script, and lock files if the operation fails or is interrupted. `uv upgrade` restores `pyproject.toml` in those cases.

## Workspace discovery and inspection

### Project discovery from a path (0.9-0.10)

From 0.10.11, `--project` accepts a `pyproject.toml` path directly and warns on other file paths. The `target-workspace-discovery` preview feature lets `uv run` discover the workspace from its target.

### Workspace inspection and package selection (0.9-0.10)

`uv workspace dir` prints the workspace directory and `uv workspace list --paths` lists member paths. Both utilities are stable in 0.10, while `uv workspace metadata` is still in preview.

### Preview workspace script discovery (0.11.32)

`uv --preview workspace list --scripts` lists workspace scripts, including extensionless scripts with a shebang.

## Preview workspace metadata

### Preview workspace metadata and environment selection (0.11.32)

`uv workspace metadata` reports locked dependency information, module owners, workspace-exclusive groups, and best-effort details about the active environment. `--sync` reports `environment.root`, and `--sync --active` targets the active virtual environment. Metadata inspection also accepts `--script`.

### Preview read-only workspace metadata (2026-09-uv-release-notes)

`uv workspace metadata` is read-only by default. Pass `--sync` to allow changes, and use `uv check` lock modes to control how the check command retrieves workspace metadata.

### Preview quiet workspace metadata (0.12.5)

`uv workspace metadata --quiet` preserves the JSON on standard output while suppressing diagnostics.

### Preview workspace metadata schema (2026-10-uv-release-notes)

`uv workspace metadata` reports installed packages outside the selected resolution as well as packages in it. Each module's owners are now nested inside an object in the JSON output.

### Preview workspace metadata schema selection (2026-11-uv-release-notes)

Pass `--output-version` to request the schema version your JSON consumer expects.

```sh
uv --preview workspace metadata --output-version "$SCHEMA_VERSION"
```

## Dependency groups and installation selection

### Workspace-root dependency groups (0.12.5)

Commands run from a workspace member can select groups declared at the root. When syncing or exporting a selected member, request the root's groups explicitly to include them.

### Workspace group settings in lockfiles (2026-10-uv-release-notes)

uv records default groups and dependency-group Python requirements for workspace members and roots without a `[project]` table. Frozen sync uses each selected member's recorded defaults, and group Python requirements apply at non-project roots.

### Project exclusions with `--all-packages` (2026-09-uv-release-notes)

Project exclusion flags such as `--no-install-project` and `--no-emit-project` apply when `--all-packages` is set.

### Skipping packages without compatible distributions (2026-11-uv-release-notes)

`uv sync --no-install-package` can skip a named package even when that package has no distribution compatible with the target environment.

```sh
uv sync --no-install-package example-lib
```

### Preview frozen commands without a workspace manifest (2026-10-uv-release-notes)

Enable `frozen-lockfile` to use `uv sync`, `uv export`, `uv tree`, and `uv workspace metadata` with `--frozen` and only `uv.lock`. This enables dependency-only container layers before copying project sources.

```sh
uv sync --preview-features frozen-lockfile --frozen --no-install-local
```

## Inline scripts and requirements inputs

### Inline script dependencies as requirements (0.6-0.8)

Options that accept `--with-requirements` or `--requirements` can read dependencies from a Python script’s PEP 723 metadata. For example, `uv pip install --requirements script.py` installs the requirements declared by `script.py`.

### Remote and extensionless requirements inputs (0.9-0.10)

Commands that read Python scripts as requirements inputs can read inline metadata from scripts without a filename extension or from HTTP(S) URLs. Remote `pylock.toml` inputs are also supported.

### Script lockfile requirements (0.11.32)

For inline scripts, `--locked` and `--frozen` require an existing script lockfile.

## Running commands and subprocess controls

### Temporary environments for `uv run --with` (0.6-0.8)

`uv run --with` starts the process from an empty temporary virtual environment layered over the cached environment containing the added requirements. Runtime inspection such as `sys.prefix` therefore points at the temporary top layer.

### Lockfiles during isolated runs (0.6-0.8)

`uv run --isolated` leaves `uv.lock` untouched from 0.8.7 onward.

### Finding uv from subprocesses (0.6-0.8)

uv sets `UV` to the path of its executable for any subprocess it launches, replacing a caller-supplied value. Read that variable to invoke the same uv executable from the subprocess.

### Open-file limit for child processes (0.12.5)

Set `UV_RUN_RLIMIT_NOFILE` to control the open-file limit for commands launched by `uv run`.

```sh
UV_RUN_RLIMIT_NOFILE=4096 uv run python -c 'import resource; print(resource.getrlimit(resource.RLIMIT_NOFILE))'
```
