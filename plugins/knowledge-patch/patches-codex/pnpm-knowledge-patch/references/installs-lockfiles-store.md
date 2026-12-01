# Installs, Lockfiles, Linkers, and Stores

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Install selection, dependency groups, and previews

*Source batch: `2025-01`.*

`pnpm install` includes development dependencies even when `NODE_ENV=production`.

*Source batch: `2025-05-06`.*

In pnpm 10.12.1, set `ci` in `pnpm-workspace.yaml` to explicitly mark an environment as CI (`ci: true`) or local (`ci: false`).

*Source batch: `11.6-11.9`.*

`pnpm install --dry-run` fully resolves dependencies and reports the changes it would make without writing the lockfile, manifests, or `node_modules`. A completed preview exits with status 0.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, use selectors such as `npm:pkg@^1.0.0` and `workspace:pkg@*` directly with `pnpm add` or `pnpm install`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, `pnpm install <pkg>` accepts `--offline` and `--prefer-offline`, and 12.4.2 adds `--prod` and `--dev` for this form. Boolean flags accept inline values, including `--prod=false`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `pnpm install --prod` and `pnpm install --dev` filter the installed modules while writing every group to `pnpm-lock.yaml`, so a later frozen install can use the same lockfile. The same applies to `pnpm prune` with `--prod`, `--dev`, or `--no-optional`.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `pnpm install --dev` and `pnpm fetch --dev` include optional dependencies of devDependencies, such as a tool's platform binaries. They still skip the project's own `optionalDependencies`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0, `pnpm install`, `pnpm ci`, and `pnpm install-test` outside a workspace fail with `ERR_PNPM_NO_PKG_MANIFEST` if there is no `package.json`, `package.json5`, or `package.yaml`.

## Deduplication and version resolution

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, set `autoDedupe: true` in `pnpm-workspace.yaml` or pass `--auto-dedupe` to `pnpm install` or `pnpm add` to deduplicate compatible dependency versions during installation. A frozen install keeps the recorded resolutions.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, a frozen install preserves the record of an earlier deduplication. With `autoDedupe` enabled, `pnpm run` and `pnpm exec` can reuse the install across commands in CI.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `autoDedupe: false` lets each workspace project resolve its own dependency ranges even with a shared lockfile. Peer dependencies still follow versions used by other projects. Enable `autoDedupe` when CI expects compatible versions to be consolidated by `pnpm dedupe --check`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.1, `pnpm dedupe` processes the whole workspace by default, including projects with separate lockfiles. Limit it with workspace filters and use `--fail-if-no-match` to error on an empty selection.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, `pnpm install` and `pnpm update` prefer the newest non-deprecated version that matches the range when resolving it. In 11.28, an already locked version can still be reused.

## Saving dependency ranges, aliases, and types

*Source batch: `release-blog`.*

By pnpm 11.19, set `savePrefix` in `pnpm-workspace.yaml` to `=` to save exact dependency specs such as `=1.2.3`.

```yaml
savePrefix: '='
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `pnpm add --save-types lodash` also saves the available `@types/lodash` package in `devDependencies`. Packages that ship their own declarations are skipped, and `saveTypes: true` in `pnpm-workspace.yaml` enables this by default.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `pnpm add --tilde lodash` is equivalent to `pnpm add --save-prefix=~ lodash`. Use the long `--tilde` form when migrating commands that use Yarn's `-T`.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm add <pkg>` and versionless `npm:` aliases and `jsr:` specifiers resolve the dist-tag set by `tag`, which defaults to `latest`. Set it in workspace or global config, via `PNPM_CONFIG_TAG`, or with `--config.tag=next`. An explicit tag or range installs the version it resolves to even when the saved range permits a newer version.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, `pnpm add` derives an alias's saved range from the selected version. If Vue resolves to 3.5.13, both `pnpm add v2@npm:vue` and `pnpm add v2@npm:vue@^3.0.0` save `npm:vue@^3.5.13` with the default save prefix.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm -D install <pkg>` and other save flags before `install <pkg>` work with named installs. Use `--save-types` or `--tilde` explicitly because `pnpm add -T` is ambiguous.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `pnpm add <pkg>` without a version prefers a catalog reference, then an applicable range from the workspace or a matching override, and finally the configured `tag`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `pnpm add` accepts Package URLs and saves the dependency to the ecosystem's manifest. The `pkg` prefix is reserved case-insensitively and is unavailable for named registries.

```sh
pnpm add pkg:npm/express@4.18.2
pnpm add pkg:cargo/serde@1.0.188
pnpm add pkg:pypi/requests@2.31.0
```

## Frozen installs and optional dependencies

*Source batch: `2026-03`.*

In pnpm 10.33, a CI install in frozen lockfile mode fails if the lockfile is incompatible. The fallback still works in non-frozen mode, which you can select with `pnpm install --no-frozen-lockfile`.

*Source batch: `11.10-11.17`.*

`pnpm install` and `pnpm dedupe` now fail if the registry cannot resolve a version already locked for an optional dependency, preserving those entries for other platforms.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, `pnpm install --frozen-lockfile` accepts a lockfile whose original install skipped an unresolvable optional dependency.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, a missing project directory or manifest listed in the lockfile makes a frozen install fail with `ERR_PNPM_OUTDATED_LOCKFILE`, and an incompatible workspace dependency version also fails the install, even for injected dependencies. In 12.6, removing a project from `pnpm-workspace.yaml` makes a frozen install skip dependencies used only by that project.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `pnpm install --frozen-lockfile` raises `ERR_PNPM_OUTDATED_LOCKFILE` for dependency changes inside injected workspace packages or local directory dependencies, including transitive changes and changes to a tarball URL or Git commit. This also applies with `sharedWorkspaceLockfile: false`.

## Local archives and configuration-introduced dependencies

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, replacing the archive for a local tarball dependency at the same path makes a regular `pnpm install` pick up the replacement. A frozen install rejects the changed archive even if the store still has the old archive contents.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 11.28.10 and 12.17.0, repeat installs detect local tarball or directory changes when a `readPackage` hook introduced the dependency. They also re-resolve local directories added to registry packages via `overrides` or `packageExtensions` after a manifest edit, and refresh a per-project lockfile when a tarball used by an injected workspace package changes.

## Lockfile snapshots, incremental writes, and conflicts

*Source batch: `11.4-11.5`.*

If `pnpm-lock.yaml` is missing and `node_modules/.pnpm/lock.yaml` still satisfies the manifest, `pnpm install` regenerates `pnpm-lock.yaml` from that snapshot without resolving dependencies again. `pnpm install --frozen-lockfile` still fails when `pnpm-lock.yaml` is missing.

*Source batch: `release-blog`.*

In pnpm 11.21 and 11.22, `pnpm install` can update `pnpm-lock.yaml` in place for routine dependency changes, preserving resolutions elsewhere in the graph.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `pnpm install` can merge Git conflict markers in `pnpm-lock.yaml`, retaining locked versions from both sides and merging the config dependency entries too.

*Source batch: `github-releases`.*

From 12.3, a non-frozen install can regenerate a conflicted lockfile when dependency resolution is delegated to pnpr.

*Source batch: `2026-08-2`.*

pnpm 12.1 accepts `--package-import-method`, `--hoist-pattern`, `--public-hoist-pattern`, `--no-hoist`, `--shamefully-hoist`, `--global-dir`, `--virtual-store-dir`, `--modules-dir`, `--child-concurrency`, `--no-lockfile`, `--strict-peer-dependencies`, `--side-effects-cache`, `--side-effects-cache-readonly`, `--trust-policy`, `--trust-policy-exclude`, `--trust-policy-ignore-after`, and `--optimistic-repeat-install` again. Setting flags can appear anywhere on the command line and override workspace YAML or `.npmrc`, with values accepted as `--setting=value` or `--setting value`.

In 12.1, `pnpm install --fix-lockfile` repairs broken metadata while preserving compatible locked versions, including when a workspace filter is used.

## Symlinked lockfiles and branch lockfiles

*Source batch: `11.10-11.17`.*

`pnpm install --frozen-lockfile` can read a symlinked `pnpm-lock.yaml`. An install that needs to write changes through the symlink still fails.

*Source batch: `2026-10-pnpm-release-notes-3`.*

From 12.16.0, pnpm can update the target of a symlinked `pnpm-lock.yaml` while preserving the link. Allow the target directory in global `config.yaml` or via `PNPM_CONFIG_SYMLINKED_LOCKFILE_TARGET_DIRS`. Workspace YAML cannot grant this access.

```yaml
symlinkedLockfileTargetDirs:
  - /srv/pnpm/lockfiles
```

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, with `gitBranchLockfile` enabled, a frozen install on a detached HEAD reads lockfiles of local and remote-tracking branches containing the checked-out commit and writes the shared `pnpm-lock.yaml`.

## Lockfile formats, resolution settings, and cycles

*Source batch: `2026-09`.*

pnpm 12 resolves cyclic peer dependencies in a consistent order. Existing frozen installs can still use their lockfiles, while the first install that re-resolves can change the lockfile keys for peer variants in dependency cycles.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.10.0, opt in to recording `autoDedupe`, `dedupeInjectedDeps`, `dedupePeerDependents`, and `linkWorkspacePackages` in `pnpm-lock.yaml`. An install treats differing values as outdated, and a lockfile that records `autoDedupe` can be reused across machines.

```yaml
lockfile:
  includeResolutionSettings: true
```

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0, opt in to an experimental JSON-like YAML lockfile with one `packages` entry per version and peer versions stored as properties. pnpm reads either format regardless of the write setting. In 12.20.0, v13 records local directory packages' dependency specifiers, so frozen installs reject specifier changes even if the locked versions satisfy them. pnpm 11.28.12 can read the v13 boot document to switch to the project's pinned pnpm.

```yaml
lockfile:
  format: v13
```

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, v13 stores local directory dependency specifiers alongside resolved versions under `dependencies` and `optionalDependencies`, with `injected: true` on an injected entry in place of the old `dependenciesMeta` field. Run `pnpm install` to rewrite an earlier v13 lockfile, and expect `pnpm deploy` to carry `lockfile.format` and `lockfileIncludeTarballUrl` into the deployed workspace YAML.

## Lockfile registry identity and routing changes

*Source batch: `2025-01`.*

For dependencies added by URL, pnpm records the final resolved URL in `pnpm-lock.yaml` after following redirects.

*Source batch: `release-blog`.*

pnpm 11.20 records packages resolved from named registries under registry-qualified keys in `pnpm-lock.yaml`. This keeps resolutions separate when two registries supply the same package name and version.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, a plain range and a prefixed specifier that resolve the same package and version from the same registry share the lockfile key `<name>@<prefix>:<version>` when that registry has a prefix. When several prefixes name one registry, pnpm uses the lexicographically first one, and a regular install may rewrite existing keys.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0 and 11.28.11, a named prefix that points to the default `registry` shares the plain lockfile key with unprefixed requests. A regular install rewrites previously qualified keys for that registry.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, a regular install re-resolves packages after a scope moves to another registry in `registries` if local workspace state records the old route. Frozen installs and fresh clones without that state use the recorded lockfile, and changing the default registry keeps the existing resolutions.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, set `serverType: pnpr` on a `registries` entry to let pnpm omit that registry's tarball URLs from `pnpm-lock.yaml`.

## Importing existing lockfiles and Yarn patches

*Source batch: `2026-09`.*

From 12.3.2, `pnpm import` covers every workspace project in the shared lockfile and prefers versions recorded in `package-lock.json`, `npm-shrinkwrap.json`, or `yarn.lock` within the ranges allowed by manifests, catalogs, and overrides. It resolves locally even with pnpr configured and raises `ERR_PNPM_LOCKFILE_NOT_FOUND` for a missing source lockfile or `ERR_PNPM_YARN_LOCKFILE_PARSE_FAILED` for an unparseable Yarn lockfile.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26 and 12.4, `pnpm import` honors `lockfileDir` and branch lockfiles, preserving other lockfiles and restoring the destination on failure.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm import` converts Yarn `patch:` dependencies to the patched package version and adds the patch file to `patchedDependencies` in `pnpm-workspace.yaml`. A missing patch file produces a warning and the dependency is imported without the patch.

## Clean installs and safe workspace cleanup

*Source batch: `11.0.0`.*

`pnpm ci` runs `pnpm clean` and then `pnpm install --frozen-lockfile`. `pnpm clean` removes `node_modules` across the workspace, and `pnpm clean --lockfile` removes `pnpm-lock.yaml` as well.

*Source batch: `github-releases`.*

In 12.1, running `pnpm clean` or `pnpm purge` from a workspace subdirectory removes each project's own modules directory. pnpm resolves a relative `modulesDir` against each project.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm ci` preserves `pnpm-lock.yaml` and installs from it in frozen mode even with `--lockfile` or `--config.lockfile=true`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, `pnpm ci` checks the lockfile against the manifest before deleting modules, and `pnpm ci` and `pnpm clean` honor `--filter`, `--filter-prod`, and `--workspace-root`. `pnpm clean --lockfile` also removes per-project lockfiles and lockfiles in a custom `lockfileDir`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, `pnpm clean`, `pnpm purge`, and `pnpm ci` leave external `modulesDir` contents intact and unlink a symlinked `node_modules` without altering its target.

*Source batch: `2026-08`.*

`pnpm prune` now runs recursively by default in a workspace, so `pnpm prune --prod` prunes each project while preserving its production workspace links.

## Fetching, offline seeding, and read-only stores

*Source batch: `2026-01-02`.*

From pnpm 10.29, `pnpm fetch` skips local `file:` dependencies. In a Docker build, the fetch step can run before copying the local dependency directories into the image.

*Source batch: `11.6-11.9`.*

Use `frozenStore: true` or `--frozen-store` on Node.js 22.15+, 23.11+, or 24+ with a store already populated with the required packages and any patched or approved build outputs. The option is incompatible with `--force` and a configured pnpr server, and a missing required build in the global virtual store fails with `ERR_PNPM_FROZEN_STORE_NEEDS_BUILD`.

```sh
pnpm install --frozen-store --offline --frozen-lockfile
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm fetch` also installs the pnpm version pinned in `pnpm-lock.yaml` when it differs from the running version. A subsequent `pnpm install --offline` can switch to that version from the store.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.1, `enable-modules-dir=false` (`enableModulesDir: false` in the Node.js addon) fetches host-compatible registry packages into the store without writing under `node_modules`. From 12.11.2, this also fetches packages reused from an existing lockfile.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `pnpm install --offline` and `pnpm add --offline` resolve a version range to the newest matching version with a tarball already in the store.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `pnpm store add ./tarballs/*.tgz` seeds a store for `pnpm install --offline --frozen-lockfile` when the lockfile pins those registry archives. From 12.19.0, `pnpm store add ./tarballs` recursively imports `.tgz`, `.tar.gz`, and `.tar` files. Populate the store before enabling `frozenStore`, which makes `store add` fail with `ERR_PNPM_FROZEN_STORE_WRITE` in 11.28.11 and 12.18.0.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.21.0, importing downloaded archives with `pnpm store add` from the project also makes them available to `pnpm install --offline --frozen-lockfile` for tarball URL and hosted Git dependencies with a locked `integrity`. From 12.25.0, `pnpm store add <directory>` follows tarball symlinks outside the directory and fails with `ERR_PNPM_STORE_ADD_NO_TARBALLS` if it finds no tarballs.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, `pnpm -r fetch --filter <pkg>` fetches selected per-project lockfiles with `sharedWorkspaceLockfile: false`, and `pnpm peers` checks each selected lockfile. In 12.25.0, `pnpm fetch --filter <pkg>` also limits fetching to the selection with a shared lockfile.

## Virtual stores, package imports, and store indexes

*Source batch: `2025-01`.*

The Windows default for `virtual-store-dir-max-length` is 60 characters.

*Source batch: `2025-05-06`.*

In pnpm 10.12.1, the experimental global virtual store lets projects symlink dependencies into a shared store, by default at `<store-path>/links` (`pnpm store path` prints `<store-path>`). Set `enableGlobalVirtualStore: true` in the root `pnpm-workspace.yaml` or run `pnpm config -g set enable-global-virtual-store true` to enable it globally. pnpm automatically disables it in CI.

*Source batch: `2026-09`.*

Set `virtualStoreType: global` in `pnpm-workspace.yaml` or use `PNPM_CONFIG_VIRTUAL_STORE_TYPE=global`. The default is `project`, and `virtualStoreType` takes precedence over `enableGlobalVirtualStore`. With the global store, pnpm-spawned project commands use `NODE_PATH` for hoisted CommonJS dependencies and an included resolve hook for ESM.

*Source batch: `2025-12`.*

In pnpm 10.27, unscoped packages in the global virtual store move under an `@` directory.

*Source batch: `11.0.0`.*

When a package is absent from the new v11 store index, pnpm fetches it again on demand.

*Source batch: `2026-09`.*

On Linux, `packageImportMethod: auto` now tries hardlinks before cloning. Set `packageImportMethod: clone` to request clones explicitly. If no directory above the project accepts a hardlink, pnpm creates the default store in `<project>/node_modules/.pnpm-store`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.13.0, set `storeIndexFormat: files` for a store that several machines use over a network filesystem. Each package gets a separate index file, avoiding the cross-machine locking problems of the default SQLite index.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, pnpm puts store operation locks and other per-user lock files under `XDG_RUNTIME_DIR` when only the current user can write to that directory. On Linux and macOS, set it to a private writable directory when a sandbox blocks the `/tmp` fallback.

*Source batch: `2026-09-pnpm-release-notes-2`.*

On macOS in 12.6, set either of these options in global `config.yaml` to exclude newly created modules, virtual-store, or package-store directories from Time Machine. The corresponding environment variables are `PNPM_CONFIG_MACOS_BACKUP_EXCLUDE_MODULES_DIR` and `PNPM_CONFIG_MACOS_BACKUP_EXCLUDE_STORE_DIR`.

```yaml
macosBackup:
  excludeModulesDir: true
  excludeStoreDir: true
```

## Project registration, relocation, and pruning

*Source batch: `2025-12`.*

In pnpm 10.27, `pnpm store prune` removes unused packages from the global virtual store's `links/` directory. It follows project symlinks registered under `<storeDir>/v10/projects/` to keep packages reachable from active projects, including dependencies of workspace members.

*Source batch: `2026-01-02`.*

In pnpm 10.28, a store located in a subdirectory of a project skips adding that project's symlink to its project registry.

*Source batch: `2026-09-pnpm-release-notes-2`.*

On macOS and Linux, 12.6 lets `pnpm install`, `pnpm run`, and `pnpm exec` reuse `node_modules` and its bin shims after the entire project moves or is copied. The first command checks the tree and records the new location. In 11.28, `pnpm install` and `pnpm run` repair a moved single project by reinstalling it.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, `pnpm store prune` removes packages referenced only by expired `pnpm dlx` cache entries in the same pass. In 11.28.3, this cleanup requires at least one other project registered in the store.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3, `pnpm store prune` stops if reading a registered project directory fails with a permission error or another error other than a missing directory.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, `pnpm store prune` retains packages still in use through copies or clones, including patched and built packages and installs with `packageImportMethod: copy`. It also recognizes projects that used a symlinked path to the same store.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm store prune` also clears the `metadata*` directories under the cache directory, which can clear stale integrity metadata after registry republishing. In 11.28.10, pruning preserves other stores and global packages if `cacheDir` points to their parent directory.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm store prune` removes unused Python environments and Cargo crates that no Cargo workspace links. An install using the global virtual store fails if it cannot register its project in the store.

## Linker and hoisting settings

*Source batch: `11.0.0`.*

Set `virtualStoreOnly: true` to populate the virtual store and skip importer symlinks, hoisting, bin links, and lifecycle scripts.

*Source batch: `11.4-11.5`.*

With `nodeLinker: hoisted`, set `hoistingLimits` in `pnpm-workspace.yaml`. The default `none` lets dependencies hoist as far as possible, `workspaces` stops at each workspace package, and `dependencies` stops at each workspace package's direct dependencies.

```yaml
nodeLinker: hoisted
hoistingLimits: workspaces
```

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, set `hoistingLimits: projects` with the hoisted linker to stop hoisting at each workspace project. The former value `workspaces` is still accepted.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `hoistWorkspacePackages: true` works with `nodeLinker: hoisted`. Workspace packages selected by `hoistPattern` or `publicHoistPattern` and their binaries are linked in the root `node_modules` unless a hoisted package or root dependency already uses the package name.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, a repeat `pnpm install` recreates `node_modules` after a change to `storeDir` or `virtualStoreDir`, and renames virtual store directories after a change to `virtualStoreDirMaxLength`. Turning on `dangerouslyAllowAllBuilds` runs previously skipped builds, and turning off `trustLockfile` verifies the lockfile.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, run an unfiltered `pnpm install` to recreate `node_modules` after changing the linker, hoist patterns, store, or virtual store. An install filtered to a subset of projects rejects those mismatches, and `pnpm add`, `pnpm remove`, and `pnpm update` reject a linker mismatch.

## Experimental loaded linker and built packages

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.10.0, the experimental `loaded` linker registers a Node.js loader for compatible dependencies in the content-addressable store. `nodeLinker.excluded` sends selected packages and their dependency trees to the global virtual store.

```yaml
nodeLinker:
  type: loaded
```

From 12.10.1, the loader and manifest live under `node_modules/.pnpm`. In 12.11.0, loading on a Node.js version outside `^24.18.0 || >=26.2.0` fails with `ERR_PNPM_LOADER_UNSUPPORTED_NODE`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0, `nodeLinker.type: loaded` can load built packages from a matching side-effects cache entry and, with cache reads and writes enabled, builds an approved dependency once even if its script only writes outside the package. Use `sideEffectsCache.exclude` when the build must run in every project. Other cache misses, native `.node` addons and their dependencies, and packages detected using filesystem imports, `__dirname`, or `import.meta` materialize automatically. Use `nodeLinker.excluded` for packages whose computed imports escape detection.

## Node.js package maps

*Source batch: `11.6-11.9`.*

Isolated and hoisted installs generate `node_modules/.package-map.json`, and `nodeExperimentalPackageMap: true` adds Node's `--experimental-package-map` option to `NODE_OPTIONS` for pnpm-managed scripts. Set `nodePackageMapType` to `standard` to expose only declared dependencies or `loose` to include additional packages reachable through the installed layout.

```yaml
nodeExperimentalPackageMap: true
nodePackageMapType: standard
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.1, pnpm writes `node_modules/.package-map.json` only with `nodeExperimentalPackageMap` enabled. An install with the setting disabled removes a map from a previous install.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.13.0, `nodePackageMap.mode: write-only` generates `node_modules/.package-map.json` for other tools, and `mode: load` also enables it in Node.js. `nodePackageMap.type` replaces `nodePackageMapType`, and the old settings still work.

```yaml
nodePackageMap:
  mode: write-only
  type: loose
```

## Platform selection and optional archives

*Source batch: `2025-07`.*

In pnpm 10.14, `pnpm install`, `pnpm add`, and `pnpm dlx` accept `--os`, `--cpu`, and `--libc` to set the corresponding `supportedArchitectures` values for one invocation.

```sh
pnpm install --os=linux --cpu=x64 --libc=glibc
```

*Source batch: `11.6-11.9`.*

pnpm can infer missing `os`, `cpu`, and `libc` fields from the package name when registry metadata or the lockfile omits them. This lets pnpm skip downloading optional binaries for platforms outside `supportedArchitectures`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `supportedArchitectures` accepts either the `os`, `cpu`, and `libc` mapping or a list that selects complete targets. Write each target as `<os>-<cpu>` with an optional Linux C library suffix, a Rust target triple, or `current` for the host, with glibc as the default for Linux targets.

```yaml
supportedArchitectures: [current, linux-x64-musl, darwin-arm64, win32-x64]
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, set `forceIgnoresPlatform: false` to make `pnpm install --force` skip optional dependencies whose `os`, `cpu`, or `libc` excludes the host. The default is `true`, which installs those optional dependencies on forced installs.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm install --force` skips optional dependencies incompatible with the host's `os`, `cpu`, or `libc`. Set `forceIgnoresPlatform: true` in `pnpm-workspace.yaml` to install optional dependencies for every platform when forcing an install.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, the lockfile records every variant and install links the one matching the host, falling back to the version's default archive. If neither exists, optional dependencies are skipped and required dependencies fail. A list such as `supportedArchitectures: [current, linux-x64-manylinux_2_28, darwin-arm64-macos_14_0]` also prefetches other targets and can specify ABI tags such as `linux-x64-napi8` or `linux-x64-node127`.

In 12.19.0, `pnpm install` and `pnpm fetch` also cache the other targets' variant dependencies, excluding Git dependencies. If the list or mapping specifies exactly one platform other than `current`, install links that platform's variant and dependencies, falls back if its required floor or ABI is absent, and relinks after a target or host change even with a frozen lockfile.

## Git dependencies, submodules, and archive formats

*Source batch: `2026-08`.*

Use an explicit SSH specifier such as `git+ssh://git@github.com/owner/repo.git` to record SSH in the lockfile. Shorthand and HTTPS-style specifiers resolve over HTTPS, and private repositories require Git credentials configured before resolution because pnpm fails fast on authentication errors.

For a shorthand dependency locked to SSH before 11.21, `pnpm update <package>` can re-record the resolution over HTTPS.

*Source batch: `2026-09`.*

In pnpm 12, a recognized hosted repository resolves to its canonical HTTPS URL even when the specifier uses SSH. pnpm uses a host archive when anonymously accessible and otherwise clones the repository. URLs for unknown hosts and URLs with embedded credentials retain their specified transport.

Configure Git URL rewriting on machines that need SSH for private repositories.

```sh
git config --global url."git@github.com:".insteadOf https://github.com/
```

*Source batch: `10.34.0`.*

The `commit` field of a Git resolution must be a 40-character hexadecimal SHA. pnpm rejects other values before invoking Git.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, installing a Git dependency also fetches its committed Git submodules.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.20.0 and 11.28.12, Git dependencies accept npm's `::` between fragment parameters, as in `github:owner/repo#v1.0.0::path:packages/foo`.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm add` and `pnpm install` accept bzip2-compressed tarballs.

## Integrity and dependency-name validation

*Source batch: `2025-12`.*

In pnpm 10.26, pnpm hashes HTTP tarball dependencies when it fetches them and records their integrity in `pnpm-lock.yaml`. Subsequent installs can detect if the archive served at the same URL has changed.

*Source batch: `10.34.0`.*

A tarball integrity mismatch against `pnpm-lock.yaml` now stops even a non-frozen install with `ERR_PNPM_TARBALL_INTEGRITY`, and the check also applies to `--force`, `--fix-lockfile`, and `pnpm update`. Use the following command to refresh locked integrity values from the registry, with a warning when pnpm accepts a mismatch.

```sh
pnpm install --update-checksums
```

*Source batch: `11.4-11.5`.*

When reading `pnpm-lock.yaml`, pnpm rejects tarball resolutions without `integrity` with `ERR_PNPM_MISSING_TARBALL_INTEGRITY`. Exemptions cover `file:` tarballs and Git-hosted tarballs identified by `gitHosted: true` or by a URL on `codeload.github.com`, `bitbucket.org`, or `gitlab.com`.

*Source batch: `11.6-11.9`.*

When registry metadata omits the checksum for a generated tarball, pnpm downloads the tarball and records its computed integrity in the lockfile. This download also happens with `pnpm install --lockfile-only`.

*Source batch: `10.34.0`.*

pnpm rejects aliases containing path-traversal segments when reading package manifests or linking dependencies into `node_modules`.

*Source batch: `11.6-11.9`.*

pnpm rejects reserved aliases such as `.bin`, `.pnpm`, and `node_modules` in lockfile importers and snapshots before fetching, regardless of the linker or supply-chain policy settings. Config dependencies in the environment lockfile must use valid npm package names and exact SemVer versions.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, registry metadata whose package name differs from the requested name fails with `ERR_PNPM_REGISTRY_NAME_MISMATCH`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `maxTarballUnpackedSize` sets the per-package unpacked size limit in bytes and defaults to 4 GiB (`4294967296`). An install that exceeds the limit fails with `ERR_PNPM_TARBALL_TOO_LARGE`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

From 12.24.0, pnpm reads tarballs using npm's interpretation or rejects the archive. From 12.25.0, an invalid manifest name in a tarball, Git, or local-directory dependency fails with `ERR_PNPM_INVALID_DEPENDENCY_NAME`, and `jsr:` rejects underscores in scope and package names.

## Python and Cargo installation

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, enable `python.enabled` or `cargo.enabled` in `pnpm-workspace.yaml` to install Python or Rust dependencies alongside npm packages with `pnpm install`. Both ecosystems can resolve through `pnprServer` and fall back to local resolution if the server lacks support.

```yaml
python:
  enabled: true
cargo:
  enabled: true
```

```sh
pnpm add pypi:requests
pnpm add crate:serde
```

## Python manifests, environments, and editable packages

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, Python projects use `pyproject.toml`, `pylock.toml`, and a managed `.venv`, with support for frozen and offline installs. `pnpm run` and `pnpm exec` expose the environment's executables.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, each project's `.venv` links to an environment under the store's `python-envs` directory. With `frozenStore` enabled, environments live in the project's `.pnpm/python-envs` directory.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `packageImportMethod` controls how wheel files are imported into Python environments. Use `clone-or-copy` for copy-on-write with a copy fallback or `copy` for independent files, since hardlinks share file writes with the store and other environments.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `pnpm install` installs the project's own package in editable mode when `pyproject.toml` declares `[build-system]`, unless `tool.uv.package` overrides that choice. Imports and commands declared in `[project.scripts]` are available after installation.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm reads dynamic Python metadata from the build backend and can create an environment and lockfile for a project with only `requirements.txt`. Adding a requirement with `pnpm add pypi:<package>` requires a `pyproject.toml`.

## Python lockfiles, target matrices, constraints, and sources

*Source batch: `2026-09-pnpm-release-notes-1`.*

From 12.4.2, a frozen install can reuse `pylock.toml` on a compatible target when the requirements, index, and `requires-python` match and the locked graph and wheels satisfy the target's markers.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm locks every combination of `supportedArchitectures` and `python.versions` in one `pylock.toml` and installs the packages and wheels for the matching interpreter and platform. Declared environments resolve locally even with `pnprServer` configured, and the install rejects an interpreter outside the locked environments.

```yaml
supportedArchitectures: [linux-x64-manylinux_2_28, darwin-arm64]
python:
  enabled: true
  versions: ['3.12', '3.13']
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, use workspace `python.overrides` and `python.constraints` to control which versions the Python resolver can select. pnpm also reads uv overrides and constraints from `pyproject.toml`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm supports Python dependencies from Git repositories and direct wheel URLs. Declare them in `[tool.uv.sources]` and give Git dependencies `allowBuilds` approval.

## Cargo lockfiles, Git submodules, and vendored sources

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm generates `Cargo.lock` with Git dependencies that omit a version and with path or Git overrides in `[patch]` and `[replace]`. Crate changes preserve these overrides, and lockfile generation handles weak features such as `crate?/feature` and fetches the Rust standard library's dependencies when Cargo enables `build-std`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm vendors recursive Git submodules at their pinned commits for offline Cargo builds. Fetching local file submodules requires Git's `protocol.file.allow` to be set to `always`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, `pnpm install --frozen-lockfile` fails if the version in `Cargo.lock` does not satisfy a dependency requirement in `Cargo.toml`. The error identifies the crate and its locked version.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, with `cargo.enabled`, pnpm writes Cargo source replacement under `.pnpm/crates/config.toml` and includes it as optional from `.cargo/config.toml`. A checkout without `.pnpm` can still build with plain Cargo.

## Remote install backends and fallback

*Source batch: `11.1-11.3`.*

Add `@pnpm/pacquet` as a config dependency to try the experimental backend. pnpm resolves dependencies and writes the lockfile, then pacquet fetches and imports packages from it. From 11.2.2, only `install` and `i` forward their CLI flags to pacquet.

```sh
pnpm add @pnpm/pacquet --config
```

*Source batch: `11.6-11.9`.*

With `@pnpm/pacquet` 0.11.7 or newer configured as a config dependency, a plain non-frozen `pnpm install` using the isolated linker delegates resolution, lockfile writing, and installation to pacquet. pnpm still resolves dependencies for `add`, `update`, and `remove`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.21.0, `pnpm install` and `pnpm update` warn and resolve locally if the pnpr server rejects an active setting or cannot return a supported lockfile format. Remote npm resolutions must declare their lockfile format.
