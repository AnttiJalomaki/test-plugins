# Dependencies and Workspaces

Use the batch attributions beside each topic for version-specific behavior.

## Workspaces, catalogs, and local links

### Local file dependencies

(2.3.0) `deno install` resolves `file:` dependencies declared in the local `package.json`, such as `"dependencies": {"my-package": "file:../my-package"}`.

### Local package overrides and links

(2.3-guide) Add a local package directory to `patch` in `deno.json` to override a package whose name already exists in npm. Use `"nodeModulesDir": "auto"` or `"manual"`, and rerun `deno install` after each local package update in manual mode.

```json
{
  "nodeModulesDir": "auto",
  "patch": ["../local-npm-package"]
}
```

(2.4-guide) Rename `patch` to `links` in `deno.json` to avoid a deprecation warning for local package overrides. For example, set `"links": ["../cowsay"]`.

(2.8.3) Use a glob in `deno.json` to link multiple local packages, for example `{"links": ["../local-packages/*"]}`.

(2.9-guide) Run `deno link ../my-lib` to add the directory to the project's `links` and import it by the name in its `deno.json`. Remove it with `deno unlink my-lib` or `deno unlink ../my-lib`.

### Local paths in published npm metadata

(2.8-guide) Deno skips `file:` and `link:` dependency specifiers found in npm registry metadata, allowing installation to proceed when published packages still list local paths.

### Mixed workspaces and member discovery

(2.0-guide) The `workspace` array in the root `deno.json` can list a directory with `package.json` alongside one with `deno.json`. For example, `web` can be an npm project and `shared` a Deno package.

```json
{
  "workspace": ["./web", "./shared"]
}
```

(2.1-guide) The root `deno.json` can use `"workspace": ["./packages/*"]` to include matching package directories.

(2.8.2) Workspace configuration emits a warning for missing member directories or when the starting directory is inside the workspace root but outside its listed members.

### npm and workspace resolution

(2.2-guide) Deno discovers `.npmrc` in the home and project directories and accepts `workspace:^` and `workspace:~` dependency specifiers for workspace members. For CommonJS detection problems, try `deno run --unstable-detect-cjs main.ts`.

### Transitive npm dependency overrides

(2.7-guide) Deno honors `overrides` in `package.json`. In this example, `cookie` is pinned throughout the dependency graph and `qs` is pinned under `express`.

```json
{
  "dependencies": { "express": "^4.18.0" },
  "overrides": { "cookie": "0.7.0", "express": { "qs": "6.13.0" } }
}
```

### Workspace aliases

(2.8.3) A `package.json` dependency using `workspace:` can refer to a workspace member under a different name. For example, use `{"dependencies": {"tools": "workspace:@example/tools@*"}}`.

### Workspace dependency catalogs

(2.8-guide) Set shared dependency ranges in the root `deno.json` under `catalog` or in named entries under `catalogs`. Workspace members use `catalog:` or `catalog:<name>` in `package.json` dependency declarations, and overrides can reference catalogs too.

```json
{"workspace": ["./api"], "catalog": {"hono": "^4.6.0"}, "catalogs": {"tools": {"typescript": "^6.0.0"}}}
```

In `api/package.json`, use `{"dependencies": {"hono": "catalog:"}, "devDependencies": {"typescript": "catalog:tools"}}`.

(2.9.0) Reference workspace catalog entries in the `imports` field of `deno.json`. For example, if the default catalog defines `hono`, set `"imports": {"hono": "catalog:"}`. [Release change](https://github.com/denoland/deno/pull/35168)

### Workspace dependency directories and links

(2.9-guide) `deno install` creates a `node_modules` directory with a populated `.bin` for each workspace member, so tools launched from a member can find that member's dependencies.

(2.9.0) Deno links npm workspace members into the root `node_modules` by their package names. [Release change](https://github.com/denoland/deno/pull/35383)

## Dependency updates, versions, and lockfiles

### Checking and updating dependencies

(2.1-guide) `deno outdated` reports JSR and npm dependencies from both `deno.json` and `package.json`. Add `--update` to write updates within the declared ranges, `--latest` to allow versions outside those ranges, or `--recursive` to include workspace members.

```sh
deno outdated '@std/*'
deno outdated '!@std/fmt'
deno outdated --update chalk@5.2
```

(2.2-guide) Run `deno outdated --update --interactive` to select which dependencies to update. The command can now update entries in external import maps and preserves exact version specifiers when updating.

(2.2-guide) `deno outdated --latest` can report versions outside the declared ranges without writing updates. `deno outdated` now errors when it finds no configuration files.

(2.4.0) Run `deno update` from your project to update its dependencies.

(2.8.3) `deno outdated` and `deno update` now include dependencies declared through workspace catalogs.

(2.9.0-update-2) `deno update` refreshes npm registry metadata so it can discover versions published since the metadata was cached. [Release change](https://github.com/denoland/deno/pull/35380)

(2.9.4) When `deno outdated` updates dependencies, it retains lockfile entries for packages used only by type imports. [Release change](https://github.com/denoland/deno/pull/36140)

(2.9.5) `deno outdated` uses stable JSR releases when reporting the latest version. [Release change](https://github.com/denoland/deno/pull/36325)

(2.4.0-update-2) Pass a quoted glob as a positional argument to update matching dependencies, as in `deno update "@std/*"`. [Release notes](https://deno.com/blog/v2.4#easier-dependency-management-with-deno-update)

### CommonJS package detection

(2.1-guide) Deno’s default module detection treats `.js` files as CommonJS when their nearest `package.json` declares `"type": "commonjs"`.

### Compiler option dependencies in the lockfile

(2.1.0) `deno.lock` tracks dependencies specified in TypeScript compiler options, including dependencies referenced only through those options.

### Declared dependency listing

(2.9-guide) `deno list` shows requirements and resolved versions from `deno.json` and `package.json`. Use `--depth 2` for two levels, `--prod` for production dependencies, `-r` for all workspace members, or a quoted filter such as `deno list "*eslint*"`.

### Dependency paths

(2.8-guide) `deno why qs` shows the installed versions and the dependency paths that lead to each, across both npm and JSR. Use a version-qualified name such as `deno why qs@6.15.1` to narrow the result.

### Encoded npm package subpaths

(2.9.1-update-2) Deno percent-decodes the subpath of an `npm:` specifier before resolving it within the package. [Release change](https://github.com/denoland/deno/pull/35505)

### Exact dependency versions

(2.7-guide) Use `deno add --save-exact npm:express` to save a resolved version without a caret. `--exact` is an alias, and both forms also work with `deno install`.

### JSR dependencies in `package.json`

(2.7-guide) Declare a dependency as `"dependencies": { "@std/path": "jsr:^1.0.9" }` in `package.json`, then run `deno install`. A project can use this form without a `deno.json`.

### JSR packages on disk

(2.9-guide) Set `{"jsrDepsInNodeModules": true}` in `deno.json` to install JSR dependencies through the npm compatibility registry when using `node_modules`. The full package is available on disk and linked under its original `@scope/name`, so external tools can resolve it and the package can read its bundled assets via `import.meta.dirname`.

### Lockfile merge conflicts

(2.9-guide) Deno resolves Git conflict markers in `deno.lock` by merging additive sections and choosing the higher version for conflicting specifiers.

### Lockfile seeding and pnpm migration

(2.9-guide) When `deno.lock` is absent, `deno install` can seed it from `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, or `bun.lock`, carrying over resolved versions and integrity hashes.

(2.9-guide) `deno install` detects `pnpm-workspace.yaml` and migrates its package globs and catalogs into `package.json` or `deno.json`. Rerun the install when prompted.

(2.9.0-update-2) When Deno seeds `deno.lock` from a pnpm lockfile, it includes workspace member dependencies and catalog dependencies. [Release change](https://github.com/denoland/deno/pull/35376)

### Lockfile v5

(2.3.0) Deno now writes lockfile version 5 by default. A lockfile entry can omit the tarball URL when it matches the registry default.

### Lockfile-only installs and updates

(2.6-guide) `deno install --lockfile-only` updates `deno.lock` without downloading or installing the packages. Run `deno install` afterward to install from the updated lockfile.

(2.8.0) Run `deno update --lockfile-only` to update resolved dependency versions in `deno.lock` while leaving dependency declarations in the project manifests intact.

### Minimum dependency age

(2.6-guide) Set `"minimumDependencyAge": "120"` in `deno.json` or run `deno install --minimum-dependency-age=120` to limit resolution to versions at least two hours old. Values can be minutes, an ISO 8601 duration like `P2D`, or an absolute cutoff such as `2025-09-16` or `2025-09-16T12:00:00+00:00`.

(2.8.2) The `minimumDependencyAge` configuration accepts an object that omits `age`. If the npm version tagged `latest` is too recent for the configured minimum age, resolution can fall back to an older eligible version.

(2.9-guide) New npm resolutions default to a 24-hour minimum release age unless explicitly configured. Set `min-release-age=0` in `.npmrc` to opt out.

(2.9.1-update-2) Fallback to an age-eligible release also applies to dist-tags other than `latest` when the tagged version is too recent. [Release change](https://github.com/denoland/deno/pull/35561)

(2.9.2) Use a wildcard in `minimumDependencyAge.exclude` in `deno.json` to exempt matching package names. For example, `{"minimumDependencyAge":{"exclude":["@example/*"]}}` exempts packages in the `@example` scope. [Release change](https://github.com/denoland/deno/pull/35746)

(2.9.3) `--min-dep-age` is an alias for `--minimum-dependency-age`, so `deno install --min-dep-age=120` requires newly resolved versions to be at least 120 minutes old. Deno now rejects out-of-range values for `minimumDependencyAge`. [CLI alias](https://github.com/denoland/deno/pull/35914) [Configuration validation](https://github.com/denoland/deno/pull/36051)

(2.9.4) `deno add` and `deno remove` honor `--minimum-dependency-age` when resolving dependencies. For example, `deno add --minimum-dependency-age=120 npm:chalk` applies the age limit while adding Chalk. [Release change](https://github.com/denoland/deno/pull/36099)

(2.9.4) `deno x` honors both `--minimum-dependency-age` and `minimumDependencyAge` in `deno.json` when resolving a package to run. For example, run `deno x --minimum-dependency-age=120 npm:prettier --version`. [Release change](https://github.com/denoland/deno/pull/36025)

### npm package information

(2.8.3) `deno info --json` includes a `localPath` field on npm package entries. To apply a minimum dependency age during resolution, use a command such as `deno info --minimum-dependency-age=120 main.ts`.

### npm peer version mismatches

(2.3.0) Deno can resolve an npm peer dependency to a version outside its declared range and warn about the mismatch.

### npm settings and package-manager detection

(2.1-guide) `deno add` and `deno install` honor `.npmrc`. Deno sets `npm_config_user_agent` when running npm packages or tasks.

### Package engine constraints

(2.9-guide) `deno install` treats `package.json` `engines` constraints as advisory, warning if the current Node or Deno version falls outside its declared range.

### Package export conditions from the environment

(2.4.0) Set `DENO_NODE_CONDITIONS=react-server` to supply a custom package export condition through the environment.

### Package manifest selection

(2.8-guide) In a project with both manifests, use `deno add --package-json express` to write the dependency to `package.json`. The same flag works with `install`, `remove`, and `uninstall`.

(2.9-guide) Set `{"preferPackageJson": true}` in `deno.json` to have `deno add`, `deno install`, and `deno remove` write dependency changes to `package.json`. Deno creates that manifest if needed.

### Package subpath imports

(2.6-guide) A `package.json` `imports` map can use keys beginning with `#/`. For example, `"imports": {"#/util": "./util.js"}` lets modules in the package use `import "#/util"`.

### Package version bumps

(2.8-guide) `deno bump-version` accepts `patch`, `minor`, `major`, or `prerelease`, updating every member and matching `jsr:` constraints in the root config and import map when run at the workspace root. Without an increment, workspace mode derives bumps from Conventional Commits, honors manual version edits since the base ref, and accepts `--start` or `--base` to set the comparison range.

`deno bump-version --base=main --dry-run` previews the planned version changes.

(2.8.3) Run `deno bump-version -c deno.json patch` to select the Deno config when the same directory also contains `package.json`.

### Selecting a package for a binary

(2.8-guide) Use `deno x --package npm:typescript tsc` to select an npm package when the executable has a different name. The short form is `-p`.

### Symlinked lockfiles

(2.8.3) Deno writes lockfile updates through a `deno.lock` symlink to its target, preserving the symlink.

### Symlinked npm package directories

(2.9.4) Deno rejects symlinked destination directories when populating npm packages on disk. [Release change](https://github.com/denoland/deno/pull/36191)

## Registries, metadata, and module resolution

### Cached-only npm metadata

(2.9.3) With `--cached-only`, resolving a deprecated npm package skips the registry request for its deprecation information. [Release change](https://github.com/denoland/deno/pull/35903)

(2.9.6) With `--cached-only`, Deno can resolve npm packages from abbreviated registry metadata already in the cache. [Release change](https://github.com/denoland/deno/pull/36526)

### Conditional npm exports

(2.4-guide) Use `deno run --conditions=react-server app.jsx` to select a custom `package.json` export condition. Without the flag, the default conditions are `deno`, `node`, `import`, and `default`. CommonJS `require()` also handles conditional exports.

### npm and JSR registry selection

(2.3-guide) Use `--npm` or `--jsr` to choose the registry for unprefixed package names. Explicit specifiers can select a different registry in the same command, as in `deno add --npm chalk react jsr:@std/fs`.

(2.3.0) Use `deno install --npm chalk` or `deno install --jsr @std/path` to select the registry for an unprefixed dependency name.

(2.8-guide) `deno add express` and `deno install express` now resolve bare package names through npm. Use `jsr:` for an explicit JSR dependency and `npm:` for a direct npm registry import such as `import express from "npm:express"`.

(2.8.0) The npm default also applies to bare names in global installs, so `deno install -g prettier` selects the npm package. Use `jsr:` to select a JSR package explicitly.

(2.8.2) Use `deno add jsr:@std/path@latest` to select a JSR dependency by its `latest` tag.

### npm registries without checksum metadata

(2.3.0) Deno can install packages from npm registries that omit both the shasum and integrity fields.

### npm tarball registry selection

(2.9.4) Package tarball downloads that would use `registry.npmjs.org` now use the configured npm registry. [Release change](https://github.com/denoland/deno/pull/36187)

### Scoped npm registry credentials

(2.8.2) Scoped registry credentials also apply when the npm registry serves the package tarball from the same origin.

## Installation, manifests, scripts, and binaries

### Additional npm configuration

(2.8-guide) Set `min-release-age=72h` in `.npmrc` to require a minimum package age. Deno also honors `certfile` and `keyfile` for registry mutual TLS and `email` on `_auth` entries, and `NPM_CONFIG_REGISTRY` takes precedence over the registry in `.npmrc`.

### Bundled npm dependencies

(2.5-guide) Deno now supports npm packages that declare `bundleDependencies` in `package.json`.

### Dependency saving with `deno add`

(2.9.3) Use `--no-save` to install a package without recording it in the project manifest. Use `--save-optional` to add an npm package to `optionalDependencies` in `package.json`. [Release change](https://github.com/denoland/deno/pull/36039)

```sh
deno add --no-save npm:chalk
deno add --save-optional npm:fsevents
```

### Environment files for dependency commands

(2.8.3) Dependency and registry subcommands accept `--env-file`, as in `deno install --env-file=.env`. Set variables that control Deno itself in the process environment before launch.

### Frozen CI installs

(2.8-guide) `deno ci` requires `deno.lock`, removes any existing `node_modules`, and installs in frozen mode so manifest changes that require a lockfile update fail the command. It accepts `--prod` and `--skip-types`.

### Global installs and arguments

(2.3.0) If `DENO_INSTALL_ROOT` already ends in `bin`, `deno install --global` puts executables directly in that directory.

(2.6-guide) `deno install -g` requires `--` before arguments intended for the installed script, as in `deno install -g ./tool.ts -- --verbose`. A single invocation can also install multiple packages, as in `deno install -g npm:prettier npm:typescript`.

(2.7.0) Global installs of `npm:` packages now use a `node_modules` directory in `manual` mode. The `-g` form accepts `--node-modules-dir`, as in `deno install -g --node-modules-dir=manual npm:prettier`.

(2.9.0-update-2) `deno install --global` now resolves dependencies declared in `package.json` when resolving imports for the entry point. [Release change](https://github.com/denoland/deno/pull/35135)

(2.2.0-update-2) `deno install --global` warns when it discovers a configuration file automatically and leaves that file out of the installed command. Specify the configuration explicitly if the command depends on it. [Install change](https://github.com/denoland/deno/pull/27745)

### Hoisted npm dependencies

(2.8-guide) Set `{"nodeModulesDir": "manual", "nodeModulesLinker": "hoisted"}` in `deno.json` for tools that expect an npm-style hoisted `node_modules` layout. The default linker is `isolated`.

(2.8.2) In a hoisted npm layout, a direct dependency takes precedence at the top level over a higher version required transitively.

(2.9.2) With the hoisted npm layout, lifecycle scripts resolve binaries from their dependencies in the hoisted `node_modules` tree. [Release change](https://github.com/denoland/deno/pull/35762)

### Import maps from external Deno configs

(2.8.3) Workspace resolution can discover import maps from external `deno.json` files. [Discovery change](https://github.com/denoland/deno/pull/34803)

### Install reports

(2.5.0) `deno add`, `deno cache`, and all forms of `deno install` print an install report. Package script and deprecation warnings appear after the report.

### JSR dependencies with pnpm and Yarn

(release-and-news-index) Projects managed with pnpm or Yarn can add packages from JSR through their existing package manager. [JSR package installation](https://deno.com/blog/add-jsr-with-pnpm-yarn)

### JSR export lookup

(2.2.0-update-2) Deno fetches a JSR package's exports for the version recorded in the lockfile. [Resolution change](https://github.com/denoland/deno/pull/27237)

### Lifecycle script approval and execution

(2.1.0) Deno sets up npm package `bin` entries again after lifecycle scripts run. This makes executable targets generated during installation available through their declared commands.

(2.6-guide) If `deno install` warns about unapproved npm lifecycle scripts, run `deno approve-scripts` to select the packages that may run them. Deno saves the selection as `allowScripts` in `deno.json`.

(2.8.2) When installing a workspace member’s dependency, the dependency’s lifecycle scripts receive that member’s directory in `INIT_CWD`.

(2.5.0-update-2) When `deno install` skips an npm dependency’s build scripts, you can rerun the install with `--allow-scripts` scoped to the exact package version shown in the warning. [Release notes](https://deno.com/blog/v2.5#dependency-management)

```sh
deno install --allow-scripts=npm:sharp@0.34.3
```

### npm executable entry points

(2.8.2) An npm package’s `bin` entry can point to a native executable.

(2.9.0) Deno skips import-map resolution for the main module of an npm package binary. [Release change](https://github.com/denoland/deno/pull/35097)

(2.9.1-update-2) Deno resolves symlinks in an npm package binary's entry-point path before loading the module. [Release change](https://github.com/denoland/deno/pull/35554)

(2.9.1) Deno normalizes npm executable names that contain path separators. To specify a command name directly, use a plain key in the `bin` map and put the script path in its value, as in `{"bin": {"tool": "./bin/tool.js"}}`. [Release change](https://github.com/denoland/deno/pull/35555)

### Prereleases selected by npm dist-tags

(2.9.1-update-2) When Deno adds an npm dependency by dist-tag and the tag selects a prerelease, Deno records the exact prerelease version. [Release change](https://github.com/denoland/deno/pull/35586)

### Production installs

(2.8-guide) Run `deno install --prod` to skip both `devDependencies` and `@types/*` packages.

### Skip scripts when running an npm binary

(2.8.3) Run `deno x --ignore-scripts npm:prettier --version` to run a package binary without running its install lifecycle scripts.

### Targeted npm installs

(2.8-guide) `deno install --os=linux --arch=arm64` selects optional native npm dependencies for Linux on Arm64 regardless of the host platform. Use npm platform names such as `win32` and architecture names such as `x64`.

### Uninstalling several global tools

(2.9.2) Pass multiple names to one invocation, for example `deno uninstall -g tool-a tool-b`. [Release change](https://github.com/denoland/deno/pull/29352)

### Unscoped dependency aliases

(2.9.5) Run `deno add --unscoped jsr:@std/collections` to add the package under the import alias `collections`. [Release change](https://github.com/denoland/deno/pull/36319)

### Vendoring with `deno ci`

(2.8.2) When vendoring is enabled, `deno ci` includes dependencies referenced by type-only imports.
