# Dependencies and Workspaces

## Workspaces, catalogs, and import maps

### Catalog entries in Deno imports (2.9.0)

Reference workspace catalog entries in the `imports` field of `deno.json`. For example, if the default catalog defines `hono`, set `"imports": {"hono": "catalog:"}`. [Release change](https://github.com/denoland/deno/pull/35168)

### Mixed Deno and npm workspaces (2.0-guide)

The `workspace` array in the root `deno.json` can list a directory with `package.json` alongside one with `deno.json`. For example, `web` can be an npm project and `shared` a Deno package.

```json
{
  "workspace": ["./web", "./shared"]
}
```

### Workspace aliases (2.8.3)

A `package.json` dependency using `workspace:` can refer to a workspace member under a different name. For example, use `{"dependencies": {"tools": "workspace:@example/tools@*"}}`.

### Workspace dependency catalogs (2.8-guide)

Set shared dependency ranges in the root `deno.json` under `catalog` or in named entries under `catalogs`. Workspace members use `catalog:` or `catalog:<name>` in `package.json` dependency declarations, and overrides can reference catalogs too.

```json
{"workspace": ["./api"], "catalog": {"hono": "^4.6.0"}, "catalogs": {"tools": {"typescript": "^6.0.0"}}}
```

In `api/package.json`, use `{"dependencies": {"hono": "catalog:"}, "devDependencies": {"typescript": "catalog:tools"}}`.

### Workspace member globs (2.1-guide)

The root `deno.json` can use `"workspace": ["./packages/*"]` to include matching package directories.

### Workspace membership warnings (2.8.2)

Workspace configuration emits a warning for missing member directories or when the starting directory is inside the workspace root but outside its listed members.

### Workspace package links at the root (2.9.0)

Deno links npm workspace members into the root `node_modules` by their package names. [Release change](https://github.com/denoland/deno/pull/35383)

## Installing and updating dependencies

### Additional npm configuration (2.8-guide)

Set `min-release-age=72h` in `.npmrc` to require a minimum package age. Deno also honors `certfile` and `keyfile` for registry mutual TLS and `email` on `_auth` entries, and `NPM_CONFIG_REGISTRY` takes precedence over the registry in `.npmrc`.

### Catalog dependencies in update commands (2.8.3)

`deno outdated` and `deno update` now include dependencies declared through workspace catalogs.

### Checking and updating dependencies (2.1-guide)

`deno outdated` reports JSR and npm dependencies from both `deno.json` and `package.json`. Add `--update` to write updates within the declared ranges, `--latest` to allow versions outside those ranges, or `--recursive` to include workspace members.

```sh
deno outdated '@std/*'
deno outdated '!@std/fmt'
deno outdated --update chalk@5.2
```

### Configuration for global installs (2.2.0-update-2)

`deno install --global` warns when it discovers a configuration file automatically and leaves that file out of the installed command. Specify the configuration explicitly if the command depends on it. [Install change](https://github.com/denoland/deno/pull/27745)

### Declared dependency listing (2.9-guide)

`deno list` shows requirements and resolved versions from `deno.json` and `package.json`. Use `--depth 2` for two levels, `--prod` for production dependencies, `-r` for all workspace members, or a quoted filter such as `deno list "*eslint*"`.

### Dependency paths (2.8-guide)

`deno why qs` shows the installed versions and the dependency paths that lead to each, across both npm and JSR. Use a version-qualified name such as `deno why qs@6.15.1` to narrow the result.

### Dependency saving with `deno add` (2.9.3)

Use `--no-save` to install a package without recording it in the project manifest. Use `--save-optional` to add an npm package to `optionalDependencies` in `package.json`. [Release change](https://github.com/denoland/deno/pull/36039)

```sh
deno add --no-save npm:chalk
deno add --save-optional npm:fsevents
```

### Dependency updates (2.4.0)

Run `deno update` from your project to update its dependencies.

### Empty project initialization (2.6-guide)

`deno init --empty` creates a `deno.json` containing `{}` without generating starter code.

### Environment files for dependency commands (2.8.3)

Dependency and registry subcommands accept `--env-file`, as in `deno install --env-file=.env`. Set variables that control Deno itself in the process environment before launch.

### Exact dependency versions (2.7-guide)

Use `deno add --save-exact npm:express` to save a resolved version without a caret. `--exact` is an alias, and both forms also work with `deno install`.

### Frozen CI installs (2.8-guide)

`deno ci` requires `deno.lock`, removes any existing `node_modules`, and installs in frozen mode so manifest changes that require a lockfile update fail the command. It accepts `--prod` and `--skip-types`.

### Global install arguments (2.6-guide)

`deno install -g` requires `--` before arguments intended for the installed script, as in `deno install -g ./tool.ts -- --verbose`. A single invocation can also install multiple packages, as in `deno install -g npm:prettier npm:typescript`.

### Global install root ending in `bin` (2.3.0)

If `DENO_INSTALL_ROOT` already ends in `bin`, `deno install --global` puts executables directly in that directory.

### Global npm install layout (2.7.0)

Global installs of `npm:` packages now use a `node_modules` directory in `manual` mode. The `-g` form accepts `--node-modules-dir`, as in `deno install -g --node-modules-dir=manual npm:prettier`.

### Global npm package selection (2.8.0)

The npm default also applies to bare names in global installs, so `deno install -g prettier` selects the npm package. Use `jsr:` to select a JSR package explicitly.

### Hoisted npm layout (2.8-guide)

Set `{"nodeModulesDir": "manual", "nodeModulesLinker": "hoisted"}` in `deno.json` for tools that expect an npm-style hoisted `node_modules` layout. The default linker is `isolated`.

### Importing other package managers' lockfiles (2.9-guide)

When `deno.lock` is absent, `deno install` can seed it from `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, or `bun.lock`, carrying over resolved versions and integrity hashes.

### Install reports (2.5.0)

`deno add`, `deno cache`, and all forms of `deno install` print an install report. Package script and deprecation warnings appear after the report.

### Interactive dependency updates (2.2-guide)

Run `deno outdated --update --interactive` to select which dependencies to update. The command can now update entries in external import maps and preserves exact version specifiers when updating.

### JSR dependencies in `package.json` (2.7-guide)

Declare a dependency as `"dependencies": { "@std/path": "jsr:^1.0.9" }` in `package.json`, then run `deno install`. A project can use this form without a `deno.json`.

### JSR initializer flag (2.7.0)

Select a JSR initializer explicitly with `deno init --jsr <package>`.

### JSR packages on disk (2.9-guide)

Set `{"jsrDepsInNodeModules": true}` in `deno.json` to install JSR dependencies through the npm compatibility registry when using `node_modules`. The full package is available on disk and linked under its original `@scope/name`, so external tools can resolve it and the package can read its bundled assets via `import.meta.dirname`.

### Latest-version checks (2.2-guide)

`deno outdated --latest` can report versions outside the declared ranges without writing updates. `deno outdated` now errors when it finds no configuration files.

### Lifecycle script workspace directory (2.8.2)

When installing a workspace member’s dependency, the dependency’s lifecycle scripts receive that member’s directory in `INIT_CWD`.

### Local file dependencies (2.3.0)

`deno install` resolves `file:` dependencies declared in the local `package.json`, such as `"dependencies": {"my-package": "file:../my-package"}`.

### Local package links and the deprecated patch setting

**2.9-guide:** Run `deno link ../my-lib` to add the directory to the project's `links` and import it by the name in its `deno.json`. Remove it with `deno unlink my-lib` or `deno unlink ../my-lib`.

**2.8.3:** Use a glob in `deno.json` to link multiple local packages, for example `{"links": ["../local-packages/*"]}`.

**2.4-guide:** Rename `patch` to `links` in `deno.json` to avoid a deprecation warning for local package overrides. For example, set `"links": ["../cowsay"]`.

**2.3-guide:** Add a local package directory to `patch` in `deno.json` to override a package whose name already exists in npm. Use `"nodeModulesDir": "auto"` or `"manual"`, and rerun `deno install` after each local package update in manual mode.

```json
{
  "nodeModulesDir": "auto",
  "patch": ["../local-npm-package"]
}
```

### Lockfile merge conflicts (2.9-guide)

Deno resolves Git conflict markers in `deno.lock` by merging additive sections and choosing the higher version for conflicting specifiers.

### Lockfile v5 (2.3.0)

Deno now writes lockfile version 5 by default. A lockfile entry can omit the tarball URL when it matches the registry default.

### Lockfile-only dependency updates (2.8.0)

Run `deno update --lockfile-only` to update resolved dependency versions in `deno.lock` while leaving dependency declarations in the project manifests intact.

### Lockfile-only installs (2.6-guide)

`deno install --lockfile-only` updates `deno.lock` without downloading or installing the packages. Run `deno install` afterward to install from the updated lockfile.

### Manifest selection (2.8-guide)

In a project with both manifests, use `deno add --package-json express` to write the dependency to `package.json`. The same flag works with `install`, `remove`, and `uninstall`.

### Noninteractive npm initialization (2.6.0)

Use `deno init --yes --npm vite` to skip Deno’s permission prompt for the npm initializer.

### npm as the default CLI registry (2.8-guide)

`deno add express` and `deno install express` now resolve bare package names through npm. Use `jsr:` for an explicit JSR dependency and `npm:` for a direct npm registry import such as `import express from "npm:express"`.

### npm executable links after lifecycle scripts (2.1.0)

Deno sets up npm package `bin` entries again after lifecycle scripts run. This makes executable targets generated during installation available through their declared commands.

### npm lifecycle commands with hoisted dependencies (2.9.2)

With the hoisted npm layout, lifecycle scripts resolve binaries from their dependencies in the hoisted `node_modules` tree. [Release change](https://github.com/denoland/deno/pull/35762)

### npm metadata in dependency updates (2.9.0-update-2)

`deno update` refreshes npm registry metadata so it can discover versions published since the metadata was cached. [Release change](https://github.com/denoland/deno/pull/35380)

### npm package information (2.8.3)

`deno info --json` includes a `localPath` field on npm package entries. To apply a minimum dependency age during resolution, use a command such as `deno info --minimum-dependency-age=120 main.ts`.

### npm peer version mismatches (2.3.0)

Deno can resolve an npm peer dependency to a version outside its declared range and warn about the mismatch.

### npm project initialization (2.1-guide)

`deno init --npm vite` runs the npm project initializer and prompts before granting its script full permissions.

### npm registries without checksum metadata (2.3.0)

Deno can install packages from npm registries that omit both the shasum and integrity fields.

### npm settings and package-manager detection (2.1-guide)

`deno add` and `deno install` honor `.npmrc`. Deno sets `npm_config_user_agent` when running npm packages or tasks.

### Package initializer reloads (2.2.0)

When `deno init` runs an npm or JSR package initializer, it forces a reload so it fetches the initializer again.

### pnpm lockfile seeding in workspaces (2.9.0-update-2)

When Deno seeds `deno.lock` from a pnpm lockfile, it includes workspace member dependencies and catalog dependencies. [Release change](https://github.com/denoland/deno/pull/35376)

### pnpm workspace migration (2.9-guide)

`deno install` detects `pnpm-workspace.yaml` and migrates its package globs and catalogs into `package.json` or `deno.json`. Rerun the install when prompted.

### Prereleases selected by npm dist-tags (2.9.1-update-2)

When Deno adds an npm dependency by dist-tag and the tag selects a prerelease, Deno records the exact prerelease version. [Release change](https://github.com/denoland/deno/pull/35586)

### Production installs (2.8-guide)

Run `deno install --prod` to skip both `devDependencies` and `@types/*` packages.

### Project templates with `deno create` (2.7-guide)

`deno create npm:vite -- my-project` runs npm’s `create-vite` initializer with `my-project` as an argument. For JSR templates, `deno create jsr:@std/http` uses the package’s `./create` export.

### Registry flags for `deno add` (2.3-guide)

Use `--npm` or `--jsr` to choose the registry for unprefixed package names. Explicit specifiers can select a different registry in the same command, as in `deno add --npm chalk react jsr:@std/fs`.

### Registry selection during installation (2.3.0)

Use `deno install --npm chalk` or `deno install --jsr @std/path` to select the registry for an unprefixed dependency name.

### Run package binaries with `deno x` (2.6-guide)

Run `deno x cowsay "Hello"` or install the `dx` alias with `deno x --install-alias`. Bare package names default to npm, JSR packages need an explicit `jsr:` prefix, and local files are rejected. The command defaults to `--allow-all` when no permission flags are passed. Accepting a package download prompt also lets its lifecycle scripts run.

### Selecting a package for a binary (2.8-guide)

Use `deno x --package npm:typescript tsc` to select an npm package when the executable has a different name. The short form is `-p`.

### Symlinked lockfiles (2.8.3)

Deno writes lockfile updates through a `deno.lock` symlink to its target, preserving the symlink.

### Targeted npm installs (2.8-guide)

`deno install --os=linux --arch=arm64` selects optional native npm dependencies for Linux on Arm64 regardless of the host platform. Use npm platform names such as `win32` and architecture names such as `x64`.

### Transitive npm dependency overrides (2.7-guide)

Deno honors `overrides` in `package.json`. In this example, `cookie` is pinned throughout the dependency graph and `qs` is pinned under `express`.

```json
{
  "dependencies": { "express": "^4.18.0" },
  "overrides": { "cookie": "0.7.0", "express": { "qs": "6.13.0" } }
}
```

### Type-only dependencies in lockfile updates (2.9.4)

When `deno outdated` updates dependencies, it retains lockfile entries for packages used only by type imports. [Release change](https://github.com/denoland/deno/pull/36140)

### Uninstalling several global tools (2.9.2)

Pass multiple names to one invocation, for example `deno uninstall -g tool-a tool-b`. [Release change](https://github.com/denoland/deno/pull/29352)

### Unscoped dependency aliases (2.9.5)

Run `deno add --unscoped jsr:@std/collections` to add the package under the import alias `collections`. [Release change](https://github.com/denoland/deno/pull/36319)

### Update dependencies by package pattern (2.4.0-update-2)

Pass a quoted glob as a positional argument to update matching dependencies, as in `deno update "@std/*"`. [Release notes](https://deno.com/blog/v2.4#easier-dependency-management-with-deno-update)

### Vendoring with `deno ci` (2.8.2)

When vendoring is enabled, `deno ci` includes dependencies referenced by type-only imports.

### Version bumps in directories with both manifests (2.8.3)

Run `deno bump-version -c deno.json patch` to select the Deno config when the same directory also contains `package.json`.

### Workspace-local dependency directories (2.9-guide)

`deno install` creates a `node_modules` directory with a populated `.bin` for each workspace member, so tools launched from a member can find that member's dependencies.

## Package resolution and registries

### Abbreviated npm metadata in cached-only mode (2.9.6)

With `--cached-only`, Deno can resolve npm packages from abbreviated registry metadata already in the cache. [Release change](https://github.com/denoland/deno/pull/36526)

### Bundled npm dependencies (2.5-guide)

Deno now supports npm packages that declare `bundleDependencies` in `package.json`.

### Cached-only resolution of deprecated npm packages (2.9.3)

With `--cached-only`, resolving a deprecated npm package skips the registry request for its deprecation information. [Release change](https://github.com/denoland/deno/pull/35903)

### Compiler option dependencies in the lockfile (2.1.0)

`deno.lock` tracks dependencies specified in TypeScript compiler options, including dependencies referenced only through those options.

### Conditional npm exports (2.4-guide)

Use `deno run --conditions=react-server app.jsx` to select a custom `package.json` export condition. Without the flag, the default conditions are `deno`, `node`, `import`, and `default`. CommonJS `require()` also handles conditional exports.

### Dependencies in global installs (2.9.0-update-2)

`deno install --global` now resolves dependencies declared in `package.json` when resolving imports for the entry point. [Release change](https://github.com/denoland/deno/pull/35135)

### Encoded npm package subpaths (2.9.1-update-2)

Deno percent-decodes the subpath of an `npm:` specifier before resolving it within the package. [Release change](https://github.com/denoland/deno/pull/35505)

### Hoisting direct dependencies (2.8.2)

In a hoisted npm layout, a direct dependency takes precedence at the top level over a higher version required transitively.

### Import maps from external Deno configs (2.8.3)

Workspace resolution can discover import maps from external `deno.json` files. [Discovery change](https://github.com/denoland/deno/pull/34803)

### JSR export lookup (2.2.0-update-2)

Deno fetches a JSR package's exports for the version recorded in the lockfile. [Resolution change](https://github.com/denoland/deno/pull/27237)

### JSR version tags in `deno add` (2.8.2)

Use `deno add jsr:@std/path@latest` to select a JSR dependency by its `latest` tag.

### Local paths in published npm metadata (2.8-guide)

Deno skips `file:` and `link:` dependency specifiers found in npm registry metadata, allowing installation to proceed when published packages still list local paths.

### Matching npm registry credentials (2.9.5)

Deno matches `.npmrc` credentials against the registry request's authority and path. For example, `//registry.example.com:8443/npm/:_authToken=${NPM_TOKEN}` scopes the token to that registry endpoint. [Release change](https://github.com/denoland/deno/pull/36359)

### Native npm executables (2.8.2)

An npm package’s `bin` entry can point to a native executable.

### npm and workspace resolution (2.2-guide)

Deno discovers `.npmrc` in the home and project directories and accepts `workspace:^` and `workspace:~` dependency specifiers for workspace members. For CommonJS detection problems, try `deno run --unstable-detect-cjs main.ts`.

### npm binary entry-point resolution (2.9.0)

Deno skips import-map resolution for the main module of an npm package binary. [Release change](https://github.com/denoland/deno/pull/35097)

### npm executable names with path separators (2.9.1)

Deno normalizes npm executable names that contain path separators. To specify a command name directly, use a plain key in the `bin` map and put the script path in its value, as in `{"bin": {"tool": "./bin/tool.js"}}`. [Release change](https://github.com/denoland/deno/pull/35555)

### npm package link names (2026-10-deno-release-notes)

Deno now rejects invalid npm package link names. [Release change](https://github.com/denoland/deno/pull/37047)

### npm tarball registry selection (2.9.4)

Package tarball downloads that would use `registry.npmjs.org` now use the configured npm registry. [Release change](https://github.com/denoland/deno/pull/36187)

### Package engine constraints (2.9-guide)

`deno install` treats `package.json` `engines` constraints as advisory, warning if the current Node or Deno version falls outside its declared range.

### Package export conditions from the environment (2.4.0)

Set `DENO_NODE_CONDITIONS=react-server` to supply a custom package export condition through the environment.

### Package manifest preference (2.9-guide)

Set `{"preferPackageJson": true}` in `deno.json` to have `deno add`, `deno install`, and `deno remove` write dependency changes to `package.json`. Deno creates that manifest if needed.

### Package subpath imports (2.6-guide)

A `package.json` `imports` map can use keys beginning with `#/`. For example, `"imports": {"#/util": "./util.js"}` lets modules in the package use `import "#/util"`.

### Remote module 404s (2.9.0)

Deno caches HTTP 404 responses when loading remote modules. [Release change](https://github.com/denoland/deno/pull/35138)

### Scoped npm registry credentials (2.8.2)

Scoped registry credentials also apply when the npm registry serves the package tarball from the same origin.

### Stable latest versions for JSR dependencies (2.9.5)

`deno outdated` uses stable JSR releases when reporting the latest version. [Release change](https://github.com/denoland/deno/pull/36325)

### Symlinked npm binary entry points (2.9.1-update-2)

Deno resolves symlinks in an npm package binary's entry-point path before loading the module. [Release change](https://github.com/denoland/deno/pull/35554)

### Symlinked npm package directories (2.9.4)

Deno rejects symlinked destination directories when populating npm packages on disk. [Release change](https://github.com/denoland/deno/pull/36191)
