# Installation, Lockfiles, and Stores

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Install, fetch, clean, and prune

### Production environment and dependency installation (2025-01)

`pnpm install` includes development dependencies even when `NODE_ENV=production`.

### Fetch can run before local dependencies are available (2026-01-02)

From pnpm 10.29, `pnpm fetch` skips local `file:` dependencies. In a Docker build, the fetch step can run before copying the local dependency directories into the image.

### Clean installs and workspace cleanup (11.0.0)

`pnpm ci` runs `pnpm clean` and then `pnpm install --frozen-lockfile`. `pnpm clean` removes `node_modules` across the workspace, and `pnpm clean --lockfile` removes `pnpm-lock.yaml` as well.

### Populate only the virtual store (11.0.0)

Set `virtualStoreOnly: true` to populate the virtual store and skip importer symlinks, hoisting, bin links, and lifecycle scripts.

### Preview an install without disk writes (11.6-11.9)

`pnpm install --dry-run` fully resolves dependencies and reports the changes it would make without writing the lockfile, manifests, or `node_modules`. A completed preview exits with status 0.

### Remove dependencies without a registry round trip (2026-08)

Deleting a dependency from `package.json` and reinstalling can update the lockfile without registry access, and 11.22 extends this to `pnpm remove`. pnpm still needs a full resolution if a surviving package resolves a peer through the removed dependency.

### Workspace pruning is recursive (2026-08)

`pnpm prune` now runs recursively by default in a workspace, so `pnpm prune --prod` prunes each project while preserving its production workspace links.

### Production flag alias (2026-08-2)

In 11.25, `--production` is again accepted as an alias of `--prod` on `install`, `fetch`, `prune`, `update`, `list`, `why`, and `sbom`.

### Native CLI flags and lockfile repair (2026-08-2)

pnpm 12.1 accepts `--package-import-method`, `--hoist-pattern`, `--public-hoist-pattern`, `--no-hoist`, `--shamefully-hoist`, `--global-dir`, `--virtual-store-dir`, `--modules-dir`, `--child-concurrency`, `--no-lockfile`, `--strict-peer-dependencies`, `--side-effects-cache`, `--side-effects-cache-readonly`, `--trust-policy`, `--trust-policy-exclude`, `--trust-policy-ignore-after`, and `--optimistic-repeat-install` again. Setting flags can appear anywhere on the command line and override workspace YAML or `.npmrc`, with values accepted as `--setting=value` or `--setting value`.

In 12.1, `pnpm install --fix-lockfile` repairs broken metadata while preserving compatible locked versions, including when a workspace filter is used.

### Lifecycle and boolean CLI flags (2026-09)

In 12.3.2, `pnpm update --ignore-scripts` skips lifecycle scripts. In 12.3.4, pnpm 12 restores boolean flags on the commands that accepted them in pnpm 11, including `pnpm install --unsafe-perm` and `pnpm add foo --offline`, and adds `--unsafe-perm` to `pnpm remove`.

### Cleaning from a workspace subdirectory (github-releases)

In 12.1, running `pnpm clean` or `pnpm purge` from a workspace subdirectory removes each project's own modules directory. pnpm resolves a relative `modulesDir` against each project.

### Protocol-prefixed install selectors (2026-09-pnpm-release-notes-1)

In 12.4, use selectors such as `npm:pkg@^1.0.0` and `workspace:pkg@*` directly with `pnpm add` or `pnpm install`.

### Flags for installing a named package (2026-09-pnpm-release-notes-1)

In 12.4, `pnpm install <pkg>` accepts `--offline` and `--prefer-offline`, and 12.4.2 adds `--prod` and `--dev` for this form. Boolean flags accept inline values, including `--prod=false`.

### Keep all dependency groups in filtered lockfiles (2026-09-pnpm-release-notes-1)

In 12.5, `pnpm install --prod` and `pnpm install --dev` filter the installed modules while writing every group to `pnpm-lock.yaml`, so a later frozen install can use the same lockfile. The same applies to `pnpm prune` with `--prod`, `--dev`, or `--no-optional`.

### Move a project with its installed dependencies (2026-09-pnpm-release-notes-2)

On macOS and Linux, 12.6 lets `pnpm install`, `pnpm run`, and `pnpm exec` reuse `node_modules` and its bin shims after the entire project moves or is copied. The first command checks the tree and records the new location. In 11.28, `pnpm install` and `pnpm run` repair a moved single project by reinstalling it.

### Validate recursive removals before editing manifests (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm remove -r` fails before editing manifests if any requested dependency is absent from every selected project. In 11.28, preflight also respects `--save-prod`, `--save-dev`, and `--save-optional`.

### Optional dependencies of development packages (2026-09-pnpm-release-notes-3)

In 11.28.1, `pnpm install --dev` and `pnpm fetch --dev` include optional dependencies of devDependencies, such as a tool's platform binaries. They still skip the project's own `optionalDependencies`.

### Run lifecycle scripts on an up-to-date install (2026-10-pnpm-release-notes-1)

In 12.9.1, set `optimisticRepeatInstall: false` to run projects' own lifecycle scripts, such as `prepare`, when `pnpm install` finds `node_modules` up to date.

### Fetch packages without writing node_modules (2026-10-pnpm-release-notes-1)

In 12.11.1, `enable-modules-dir=false` (`enableModulesDir: false` in the Node.js addon) fetches host-compatible registry packages into the store without writing under `node_modules`. From 12.11.2, this also fetches packages reused from an existing lockfile.

### Keep the lockfile during pnpm ci (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm ci` preserves `pnpm-lock.yaml` and installs from it in frozen mode even with `--lockfile` or `--config.lockfile=true`.

### Honor umask when creating project files (2026-10-pnpm-release-notes-3)

In 12.17.0, pnpm applies the process umask to new project files, including workspace state, deployed files, and patches. This lets a different user in a container read those files when the umask permits it. Edits to existing files preserve their modes.

### Install commands require a manifest outside workspaces (2026-11-pnpm-release-notes-1)

In 12.19.0, `pnpm install`, `pnpm ci`, and `pnpm install-test` outside a workspace fail with `ERR_PNPM_NO_PKG_MANIFEST` if there is no `package.json`, `package.json5`, or `package.yaml`.

### Fetch and inspect selected workspace projects (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm -r fetch --filter <pkg>` fetches selected per-project lockfiles with `sharedWorkspaceLockfile: false`, and `pnpm peers` checks each selected lockfile. In 12.25.0, `pnpm fetch --filter <pkg>` also limits fetching to the selection with a shared lockfile.

### Validate before cleaning for CI (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm ci` checks the lockfile against the manifest before deleting modules, and `pnpm ci` and `pnpm clean` honor `--filter`, `--filter-prod`, and `--workspace-root`. `pnpm clean --lockfile` also removes per-project lockfiles and lockfiles in a custom `lockfileDir`.

### Clean safely with external modules directories (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm clean`, `pnpm purge`, and `pnpm ci` leave external `modulesDir` contents intact and unlink a symlinked `node_modules` without altering its target.

## Lockfile compatibility, repair, and validation

### Redirected dependency URLs in the lockfile (2025-01)

For dependencies added by URL, pnpm records the final resolved URL in `pnpm-lock.yaml` after following redirects.

### Reject incompatible lockfiles in frozen CI installs (2026-03)

In pnpm 10.33, a CI install in frozen lockfile mode fails if the lockfile is incompatible. The fallback still works in non-frozen mode, which you can select with `pnpm install --no-frozen-lockfile`.

### Read two-document pnpm 11 lockfiles (2026-03)

When `pnpm-lock.yaml` contains two YAML documents, pnpm 10.33 reads the second and skips the first. pnpm 11 uses the first document for pnpm version integrity hashes and config dependency resolutions.

### Rebuild a missing lockfile from the installed snapshot (11.4-11.5)

If `pnpm-lock.yaml` is missing and `node_modules/.pnpm/lock.yaml` still satisfies the manifest, `pnpm install` regenerates `pnpm-lock.yaml` from that snapshot without resolving dependencies again. `pnpm install --frozen-lockfile` still fails when `pnpm-lock.yaml` is missing.

### Install with a symlinked lockfile (11.10-11.17)

`pnpm install --frozen-lockfile` can read a symlinked `pnpm-lock.yaml`. An install that needs to write changes through the symlink still fails.

### Frozen installs enforce the package-manager pin (2026-09)

If the manifest pin is missing from `packageManagerDependencies` or the lockfile pins a different version, `pnpm install --frozen-lockfile` fails with `ERR_PNPM_FROZEN_LOCKFILE_WITH_OUTDATED_LOCKFILE`. Run a plain install to refresh the lockfile. From 11.24, frozen installs can use a matching pin as-is even when installing pnpm requires re-resolution or the entry names a different engine package.

### Lockfile changes for dependency cycles (2026-09)

pnpm 12 resolves cyclic peer dependencies in a consistent order. Existing frozen installs can still use their lockfiles, while the first install that re-resolves can change the lockfile keys for peer variants in dependency cycles.

### Import existing workspace lockfiles (2026-09)

From 12.3.2, `pnpm import` covers every workspace project in the shared lockfile and prefers versions recorded in `package-lock.json`, `npm-shrinkwrap.json`, or `yarn.lock` within the ranges allowed by manifests, catalogs, and overrides. It resolves locally even with pnpr configured and raises `ERR_PNPM_LOCKFILE_NOT_FOUND` for a missing source lockfile or `ERR_PNPM_YARN_LOCKFILE_PARSE_FAILED` for an unparseable Yarn lockfile.

### Lockfile conflicts with a pnpr resolver (github-releases)

From 12.3, a non-frozen install can regenerate a conflicted lockfile when dependency resolution is delegated to pnpr.

### Incremental lockfile updates (release-blog)

In pnpm 11.21 and 11.22, `pnpm install` can update `pnpm-lock.yaml` in place for routine dependency changes, preserving resolutions elsewhere in the graph.

### Merge lockfile conflicts (2026-09-pnpm-release-notes-1)

In 12.5, `pnpm install` can merge Git conflict markers in `pnpm-lock.yaml`, retaining locked versions from both sides and merging the config dependency entries too.

### Import into alternate lockfiles (2026-09-pnpm-release-notes-1)

In 11.26 and 12.4, `pnpm import` honors `lockfileDir` and branch lockfiles, preserving other lockfiles and restoring the destination on failure.

### Freeze a lockfile with skipped optional dependencies (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm install --frozen-lockfile` accepts a lockfile whose original install skipped an unresolvable optional dependency.

### Frozen installs validate workspace project changes (2026-09-pnpm-release-notes-2)

In 11.28, a missing project directory or manifest listed in the lockfile makes a frozen install fail with `ERR_PNPM_OUTDATED_LOCKFILE`, and an incompatible workspace dependency version also fails the install, even for injected dependencies. In 12.6, removing a project from `pnpm-workspace.yaml` makes a frozen install skip dependencies used only by that project.

### Populate the pinned pnpm for offline installs (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm fetch` also installs the pnpm version pinned in `pnpm-lock.yaml` when it differs from the running version. A subsequent `pnpm install --offline` can switch to that version from the store.

### Replace a local tarball in place (2026-09-pnpm-release-notes-3)

In 12.7.0, replacing the archive for a local tarball dependency at the same path makes a regular `pnpm install` pick up the replacement. A frozen install rejects the changed archive even if the store still has the old archive contents.

### Frozen installs with branch lockfiles on a detached HEAD (2026-09-pnpm-release-notes-3)

In 11.28.1, with `gitBranchLockfile` enabled, a frozen install on a detached HEAD reads lockfiles of local and remote-tracking branches containing the checked-out commit and writes the shared `pnpm-lock.yaml`.

### Record resolution settings in the lockfile (2026-10-pnpm-release-notes-1)

In 12.10.0, opt in to recording `autoDedupe`, `dedupeInjectedDeps`, `dedupePeerDependents`, and `linkWorkspacePackages` in `pnpm-lock.yaml`. An install treats differing values as outdated, and a lockfile that records `autoDedupe` can be reused across machines.

```yaml
lockfile:
  includeResolutionSettings: true
```

### Filtered installs in sparse checkouts (2026-10-pnpm-release-notes-2)

In 11.28.6 and 12.14.0, `pnpm install --filter <pkg>` preserves the lockfile importers, packages, and catalog entries of workspace projects absent from disk, even when the filter selects every project on disk. In 11.28.6, `catalogPrune` also preserves catalog entries the lockfile still references for those projects.

### Frozen installs check local dependency graphs (2026-10-pnpm-release-notes-2)

In 11.28.7, `pnpm install --frozen-lockfile` raises `ERR_PNPM_OUTDATED_LOCKFILE` for dependency changes inside injected workspace packages or local directory dependencies, including transitive changes and changes to a tarball URL or Git commit. This also applies with `sharedWorkspaceLockfile: false`.

### Package-manager pins with a custom lockfile directory (2026-10-pnpm-release-notes-2)

In 11.28.7, pnpm resolves a relative `lockfileDir` from the workspace root and records the pinned pnpm version in the lockfile in that directory.

### Write through a symlinked lockfile (2026-10-pnpm-release-notes-3)

From 12.16.0, pnpm can update the target of a symlinked `pnpm-lock.yaml` while preserving the link. Allow the target directory in global `config.yaml` or via `PNPM_CONFIG_SYMLINKED_LOCKFILE_TARGET_DIRS`. Workspace YAML cannot grant this access.

```yaml
symlinkedLockfileTargetDirs:
  - /srv/pnpm/lockfiles
```

### Detect changes to local dependencies introduced by configuration (2026-10-pnpm-release-notes-3)

In 11.28.10 and 12.17.0, repeat installs detect local tarball or directory changes when a `readPackage` hook introduced the dependency. They also re-resolve local directories added to registry packages via `overrides` or `packageExtensions` after a manifest edit, and refresh a per-project lockfile when a tarball used by an injected workspace package changes.

### Write a v13 lockfile (2026-11-pnpm-release-notes-1)

In 12.19.0, opt in to an experimental JSON-like YAML lockfile with one `packages` entry per version and peer versions stored as properties. pnpm reads either format regardless of the write setting. In 12.20.0, v13 records local directory packages' dependency specifiers, so frozen installs reject specifier changes even if the locked versions satisfy them. pnpm 11.28.12 can read the v13 boot document to switch to the project's pinned pnpm.

```yaml
lockfile:
  format: v13
```

### Restore catalog links with frozen installs (2026-11-pnpm-release-notes-1)

In 12.19.0 and 11.28.12, `workspace:` entries in catalogs stay in the lockfile with `excludeLinksFromLockfile: true`, so a frozen install can restore the links after `node_modules` is removed. Frozen installs also accept an empty directory for a locked workspace project, such as a submodule that has yet to be checked out.

### Rewrite earlier v13 lockfiles (2026-11-pnpm-release-notes-2)

In 12.22.0, v13 stores local directory dependency specifiers alongside resolved versions under `dependencies` and `optionalDependencies`, with `injected: true` on an injected entry in place of the old `dependenciesMeta` field. Run `pnpm install` to rewrite an earlier v13 lockfile, and expect `pnpm deploy` to carry `lockfile.format` and `lockfileIncludeTarballUrl` into the deployed workspace YAML.

## Resolution, deduplication, and peer dependencies

### Workspace and catalog references in peer ranges (2025-01)

In pnpm 10.1, a `peerDependencies` range can use a `workspace:` or `catalog:` reference as one alternative in a wider version range.

```json
{
  "peerDependencies": {
    "example-package": "workspace:* || ^1.0.0"
  }
}
```

### Strict peer checks respect ignored issues (2025-05-06)

With `strictPeerDependencies` enabled, pnpm 10.11 allows installation to proceed when `peerDependencyRules` ignores every peer dependency issue.

### Prefer root workspace versions for missing peers (2025-08)

When pnpm automatically installs a missing peer dependency, it now prefers a version already used by a direct dependency of the root workspace package. This can change the selected peer version after upgrading.

### Deduplicate recursive peer dependencies (2026-03)

In pnpm 10.33, set `dedupePeers: true` in `pnpm-workspace.yaml` to use `name@version` in peer dependency suffixes. Dropping nested suffixes such as `(foo@1.0.0(bar@2.0.0))` reduces duplicate package instances when peers have peers of their own.

```yaml
dedupePeers: true
```

### Inspect peer dependency issues (11.0.0)

Run `pnpm peers check` to report missing or unmet peers from the lockfile. Installation output no longer renders the tree of peer dependency issues.

### Missing locked optional dependencies fail resolution (11.10-11.17)

`pnpm install` and `pnpm dedupe` now fail if the registry cannot resolve a version already locked for an optional dependency, preserving those entries for other platforms.

### Protocols in peer dependencies (11.10-11.17)

`peerDependencies` accepts named registries, `npm:` aliases, and `file:`, Git, or URL specifiers. pnpm uses the original specifier for auto-installation and checks compatibility against its version range, such as `^5` in `npm:bar@^5`, or against `*` if it has no version.

### Root versions and optional peers (github-releases)

In 12.2, an automatically installed optional peer resolves within its declared peer range even if the workspace root uses an incompatible version of the same package.

### Workspace-wide dedupe (2026-09-pnpm-release-notes-1)

In 12.4.1, `pnpm dedupe` processes the whole workspace by default, including projects with separate lockfiles. Limit it with workspace filters and use `--fail-if-no-match` to error on an empty selection.

### Automatic dependency deduplication (2026-09-pnpm-release-notes-2)

In 12.6, set `autoDedupe: true` in `pnpm-workspace.yaml` or pass `--auto-dedupe` to `pnpm install` or `pnpm add` to deduplicate compatible dependency versions during installation. A frozen install keeps the recorded resolutions.

### Prefer non-deprecated versions (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm install` and `pnpm update` prefer the newest non-deprecated version that matches the range when resolving it. In 11.28, an already locked version can still be reused.

### Optional peers in filtered dependency groups (2026-09-pnpm-release-notes-3)

In 12.7.0, `--prod` and `--dev` installs and dependency reports leave out a dependency from the excluded group when its only role is to satisfy an optional peer of an included dependency. Required peers still count.

### Automatic deduplication on CI (2026-09-pnpm-release-notes-4)

In 12.8.2, a frozen install preserves the record of an earlier deduplication. With `autoDedupe` enabled, `pnpm run` and `pnpm exec` can reuse the install across commands in CI.

### Link TypeScript declarations for peers (2026-10-pnpm-release-notes-1)

In 12.12.0, set `addMissingPeerTypes: true` to make the project's peer type packages visible to its dependencies with the global virtual store. For example, a dependency with a `react` peer gets the project's `@types/react` linked next to it.

### Packages that declare an optional peer and a dependency (2026-10-pnpm-release-notes-2)

In 12.14.0, when a package declares the same name as a dependency and an optional peer, the shallowest path to that package determines whether pnpm links a dependency or binds a peer. In 11.28.7, an existing install can bind that peer when a later install adds a provider, and the lockfile records the peer even when the package's own dependency supplies it.

### Check peers of globally installed packages (2026-10-pnpm-release-notes-3)

In 12.17.0, run `pnpm peers check --global` (or `pnpm peers check -g`) to diagnose peer issues after a global install or update.

### Resolve workspace projects independently with autoDedupe off (2026-10-pnpm-release-notes-3)

In 12.16.0, `autoDedupe: false` lets each workspace project resolve its own dependency ranges even with a shared lockfile. Peer dependencies still follow versions used by other projects. Enable `autoDedupe` when CI expects compatible versions to be consolidated by `pnpm dedupe --check`.

### Scope optional peers to each project (2026-11-pnpm-release-notes-1)

In 12.19.0, set `projectScopedOptionalPeers: true` to fill missing optional peers only from the project's own dependency tree while retaining other peer deduplication. In 12.19.0 and 11.28.12, `dedupePeerDependents: false` also blocks providers from other workspace projects, with the root still eligible under `resolvePeersFromWorkspaceRoot: true`.

### Retain and remove peer bindings (2026-11-pnpm-release-notes-2)

In 12.21.0, an unchanged install keeps a valid locked peer provider even when a direct dependency offers another compatible version, while explicit `add` or `update` requests take precedence. From 12.25.0, removing the last provider drops the optional peer binding, and `pnpm dedupe` or `pnpm install --fix-lockfile` can clear stale bindings from an existing lockfile.

## Platforms and engine compatibility

### Per-command platform selection (2025-07)

In pnpm 10.14, `pnpm install`, `pnpm add`, and `pnpm dlx` accept `--os`, `--cpu`, and `--libc` to set the corresponding `supportedArchitectures` values for one invocation.

```sh
pnpm install --os=linux --cpu=x64 --libc=glibc
```

### Platform filtering for optional dependencies (11.6-11.9)

pnpm can infer missing `os`, `cpu`, and `libc` fields from the package name when registry metadata or the lockfile omits them. This lets pnpm skip downloading optional binaries for platforms outside `supportedArchitectures`.

### Engine checks inside optional subtrees (2026-09)

With `engineStrict` enabled in pnpm 12, an incompatible required dependency of an installable package fails the install even when the parent was reached through `optionalDependencies`. Incompatible packages reached only through optional edges can still be skipped.

### Platform lists for supported architectures (2026-09-pnpm-release-notes-1)

In 12.5, `supportedArchitectures` accepts either the `os`, `cpu`, and `libc` mapping or a list that selects complete targets. Write each target as `<os>-<cpu>` with an optional Linux C library suffix, a Rust target triple, or `current` for the host, with glibc as the default for Linux targets.

```yaml
supportedArchitectures: [current, linux-x64-musl, darwin-arm64, win32-x64]
```

### Keep platform filtering with forced installs (2026-09-pnpm-release-notes-2)

In 11.28, set `forceIgnoresPlatform: false` to make `pnpm install --force` skip optional dependencies whose `os`, `cpu`, or `libc` excludes the host. The default is `true`, which installs those optional dependencies on forced installs.

### Platform filtering on forced installs (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm install --force` skips optional dependencies incompatible with the host's `os`, `cpu`, or `libc`. Set `forceIgnoresPlatform: true` in `pnpm-workspace.yaml` to install optional dependencies for every platform when forcing an install.

### Select and prefetch platform variants (2026-11-pnpm-release-notes-1)

In 12.18.0, the lockfile records every variant and install links the one matching the host, falling back to the version's default archive. If neither exists, optional dependencies are skipped and required dependencies fail. A list such as `supportedArchitectures: [current, linux-x64-manylinux_2_28, darwin-arm64-macos_14_0]` also prefetches other targets and can specify ABI tags such as `linux-x64-napi8` or `linux-x64-node127`.

In 12.19.0, `pnpm install` and `pnpm fetch` also cache the other targets' variant dependencies, excluding Git dependencies. If the list or mapping specifies exactly one platform other than `current`, install links that platform's variant and dependencies, falls back if its required floor or ABI is absent, and relinks after a target or host change even with a frozen lockfile.

### Check engines and platforms across the workspace (2026-11-pnpm-release-notes-1)

In 12.19.0, `install`, `add`, `update`, `remove`, `run -r`, and `exec -r` check every workspace project's `engines`, `os`, `cpu`, and `libc`, including the root. Platform mismatches warn, an incompatible `engines.pnpm` fails, and an incompatible `engines.node` warns or fails with `engineStrict`. Projects that download Node.js through `devEngines.runtime` are checked against their own runtime in 12.19.0 and 11.28.12.

### Engine checks use the runtime being installed (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, pnpm checks `engines.node` against the Node.js runtime for the selected dependency groups and uses its resolved version if locked. Production installs skip runtimes declared only in `devEngines.runtime` for this check.

## Linkers, hoisting, and package maps

### Virtual store directory names on Windows (2025-01)

The Windows default for `virtual-store-dir-max-length` is 60 characters.

### Limit hoisting to projects or their dependencies (11.4-11.5; 2026-11-pnpm-release-notes-2)

**11.4-11.5:**

With `nodeLinker: hoisted`, set `hoistingLimits` in `pnpm-workspace.yaml`. The default `none` lets dependencies hoist as far as possible, `workspaces` stops at each workspace package, and `dependencies` stops at each workspace package's direct dependencies.

```yaml
nodeLinker: hoisted
hoistingLimits: workspaces
```

**2026-11-pnpm-release-notes-2:**

In 12.25.0, set `hoistingLimits: projects` with the hoisted linker to stop hoisting at each workspace project. The former value `workspaces` is still accepted.

### Generate and load Node.js package maps (11.6-11.9; 2026-09-pnpm-release-notes-1; 2026-10-pnpm-release-notes-2)

**11.6-11.9:**

Isolated and hoisted installs generate `node_modules/.package-map.json`, and `nodeExperimentalPackageMap: true` adds Node's `--experimental-package-map` option to `NODE_OPTIONS` for pnpm-managed scripts. Set `nodePackageMapType` to `standard` to expose only declared dependencies or `loose` to include additional packages reachable through the installed layout.

```yaml
nodeExperimentalPackageMap: true
nodePackageMapType: standard
```

**2026-09-pnpm-release-notes-1:**

In 12.4.1, pnpm writes `node_modules/.package-map.json` only with `nodeExperimentalPackageMap` enabled. An install with the setting disabled removes a map from a previous install.

**2026-10-pnpm-release-notes-2:**

In 12.13.0, `nodePackageMap.mode: write-only` generates `node_modules/.package-map.json` for other tools, and `mode: load` also enables it in Node.js. `nodePackageMap.type` replaces `nodePackageMapType`, and the old settings still work.

```yaml
nodePackageMap:
  mode: write-only
  type: loose
```

### Global virtual store configuration (2026-09)

Set `virtualStoreType: global` in `pnpm-workspace.yaml` or use `PNPM_CONFIG_VIRTUAL_STORE_TYPE=global`. The default is `project`, and `virtualStoreType` takes precedence over `enableGlobalVirtualStore`. With the global store, pnpm-spawned project commands use `NODE_PATH` for hoisted CommonJS dependencies and an included resolve hook for ESM.

### Default store and Linux import method (2026-09)

On Linux, `packageImportMethod: auto` now tries hardlinks before cloning. Set `packageImportMethod: clone` to request clones explicitly. If no directory above the project accepts a hardlink, pnpm creates the default store in `<project>/node_modules/.pnpm-store`.

### Hoist workspace projects with the hoisted linker (2026-09-pnpm-release-notes-3)

In 12.7.0, `hoistWorkspacePackages: true` works with `nodeLinker: hoisted`. Workspace packages selected by `hoistPattern` or `publicHoistPattern` and their binaries are linked in the root `node_modules` unless a hoisted package or root dependency already uses the package name.

### Load dependencies directly from the store (2026-10-pnpm-release-notes-1)

In 12.10.0, the experimental `loaded` linker registers a Node.js loader for compatible dependencies in the content-addressable store. `nodeLinker.excluded` sends selected packages and their dependency trees to the global virtual store.

```yaml
nodeLinker:
  type: loaded
```

From 12.10.1, the loader and manifest live under `node_modules/.pnpm`. In 12.11.0, loading on a Node.js version outside `^24.18.0 || >=26.2.0` fails with `ERR_PNPM_LOADER_UNSUPPORTED_NODE`.

### Apply install setting changes to an existing tree (2026-10-pnpm-release-notes-2)

In 11.28.9, a repeat `pnpm install` recreates `node_modules` after a change to `storeDir` or `virtualStoreDir`, and renames virtual store directories after a change to `virtualStoreDirMaxLength`. Turning on `dangerouslyAllowAllBuilds` runs previously skipped builds, and turning off `trustLockfile` verifies the lockfile.

### Change linker and hoist settings across the workspace (2026-10-pnpm-release-notes-2)

In 11.28.9, run an unfiltered `pnpm install` to recreate `node_modules` after changing the linker, hoist patterns, store, or virtual store. An install filtered to a subset of projects rejects those mismatches, and `pnpm add`, `pnpm remove`, and `pnpm update` reject a linker mismatch.

### Load built dependencies from the store (2026-11-pnpm-release-notes-1)

In 12.19.0, `nodeLinker.type: loaded` can load built packages from a matching side-effects cache entry and, with cache reads and writes enabled, builds an approved dependency once even if its script only writes outside the package. Use `sideEffectsCache.exclude` when the build must run in every project. Other cache misses, native `.node` addons and their dependencies, and packages detected using filesystem imports, `__dirname`, or `import.meta` materialize automatically. Use `nodeLinker.excluded` for packages whose computed imports escape detection.

## Store access, indexes, caches, and pruning

### Experimental global virtual store (2025-05-06)

In pnpm 10.12.1, the global virtual store lets projects symlink dependencies into a shared store, by default at `<store-path>/links` (`pnpm store path` prints `<store-path>`). Set `enableGlobalVirtualStore: true` in the root `pnpm-workspace.yaml` or run `pnpm config -g set enable-global-virtual-store true` to enable it globally. pnpm automatically disables it in CI.

### Prune the global virtual store (2025-12)

In pnpm 10.27, `pnpm store prune` removes unused packages from the global virtual store's `links/` directory. It follows project symlinks registered under `<storeDir>/v10/projects/` to keep packages reachable from active projects, including dependencies of workspace members.

### Store paths for unscoped packages (2025-12)

In pnpm 10.27, unscoped packages in the global virtual store move under an `@` directory.

### Project registration with a nested store (2026-01-02)

In pnpm 10.28, a store located in a subdirectory of a project skips adding that project's symlink to its project registry.

### Store upgrade can refetch packages (11.0.0)

When a package is absent from the new v11 store index, pnpm fetches it again on demand.

### Install from a read-only store (11.6-11.9)

Use `frozenStore: true` or `--frozen-store` on Node.js 22.15+, 23.11+, or 24+ with a store already populated with the required packages and any patched or approved build outputs. The option is incompatible with `--force` and a configured pnpr server, and a missing required build in the global virtual store fails with `ERR_PNPM_FROZEN_STORE_NEEDS_BUILD`.

```sh
pnpm install --frozen-store --offline --frozen-lockfile
```

### Cache the lockfile verification log in CI (2026-08)

`pnpm cache path` prints the metadata cache directory to persist in CI, including the log that lets pnpm reuse verification of an unchanged lockfile against the same policies. `pnpm store prune` now preserves the log.

### Registry metadata cache and URLs (2026-09-pnpm-release-notes-1)

In 12.4, the metadata cache distinguishes registry URL paths and schemes, so the first install after upgrading refetches metadata. `pnpm cache view` shows full URLs, and scripts parsing directory names from `pnpm cache list` or `pnpm cache list-registries` need to account for the new layout.

### Remove obsolete registry metadata caches (2026-09-pnpm-release-notes-2)

In 12.6, `pnpm cache prune` removes registry metadata cache directories the running pnpm can no longer read. Use `pnpm cache prune --dry-run` to list the directories first.

### Time Machine exclusions (2026-09-pnpm-release-notes-2)

On macOS in 12.6, set either of these options in global `config.yaml` to exclude newly created modules, virtual-store, or package-store directories from Time Machine. The corresponding environment variables are `PNPM_CONFIG_MACOS_BACKUP_EXCLUDE_MODULES_DIR` and `PNPM_CONFIG_MACOS_BACKUP_EXCLUDE_STORE_DIR`.

```yaml
macosBackup:
  excludeModulesDir: true
  excludeStoreDir: true
```

### Offline resolution from cached tarballs (2026-09-pnpm-release-notes-3)

In 11.28.1, `pnpm install --offline` and `pnpm add --offline` resolve a version range to the newest matching version with a tarball already in the store.

### Prune packages from expired dlx entries (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, `pnpm store prune` removes packages referenced only by expired `pnpm dlx` cache entries in the same pass. In 11.28.3, this cleanup requires at least one other project registered in the store.

### Store pruning fails on unreadable projects (2026-09-pnpm-release-notes-4)

In 11.28.3, `pnpm store prune` stops if reading a registered project directory fails with a permission error or another error other than a missing directory.

### Per-user lock directory (2026-09-pnpm-release-notes-4)

In 12.8.2, pnpm puts store operation locks and other per-user lock files under `XDG_RUNTIME_DIR` when only the current user can write to that directory. On Linux and macOS, set it to a private writable directory when a sandbox blocks the `/tmp` fallback.

### Store indexes on shared filesystems (2026-10-pnpm-release-notes-2)

In 12.13.0, set `storeIndexFormat: files` for a store that several machines use over a network filesystem. Each package gets a separate index file, avoiding the cross-machine locking problems of the default SQLite index.

### Store pruning with copied or cloned packages (2026-10-pnpm-release-notes-2)

In 11.28.9, `pnpm store prune` retains packages still in use through copies or clones, including patched and built packages and installs with `packageImportMethod: copy`. It also recognizes projects that used a symlinked path to the same store.

### Prune registry metadata and preserve nested stores (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm store prune` also clears the `metadata*` directories under the cache directory, which can clear stale integrity metadata after registry republishing. In 11.28.10, pruning preserves other stores and global packages if `cacheDir` points to their parent directory.

### Import archives for offline installs (2026-11-pnpm-release-notes-1; 2026-11-pnpm-release-notes-2)

**2026-11-pnpm-release-notes-1:**

In 12.18.0, `pnpm store add ./tarballs/*.tgz` seeds a store for `pnpm install --offline --frozen-lockfile` when the lockfile pins those registry archives. From 12.19.0, `pnpm store add ./tarballs` recursively imports `.tgz`, `.tar.gz`, and `.tar` files. Populate the store before enabling `frozenStore`, which makes `store add` fail with `ERR_PNPM_FROZEN_STORE_WRITE` in 11.28.11 and 12.18.0.

**2026-11-pnpm-release-notes-2:**

In 12.21.0, importing downloaded archives with `pnpm store add` from the project also makes them available to `pnpm install --offline --frozen-lockfile` for tarball URL and hosted Git dependencies with a locked `integrity`. From 12.25.0, `pnpm store add <directory>` follows tarball symlinks outside the directory and fails with `ERR_PNPM_STORE_ADD_NO_TARBALLS` if it finds no tarballs.

### Prune unused Rust crates and Python environments (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm store prune` removes unused Python environments and Cargo crates that no Cargo workspace links. An install using the global virtual store fails if it cannot register its project in the store.

## Dependency build caches

### Side-effects cache compatibility (2025-05-06)

pnpm 10.12.1 creates a new side-effects cache because it uses different keys from earlier versions.

### Configure local and remote build caches (2026-08-2)

Set `sideEffectsCache.read` and `sideEffectsCache.write` independently to control restoring and saving dependency build output. The opt-in `remote` tier shares signed pnpr artifacts across machines and revalidates stored artifacts against current trust, policy, platform, and source before reuse.

```yaml
sideEffectsCache:
  read: true
  write: true
  remote:
    org: acme
    packages: ['native-addon']
```

The object form takes precedence field by field over legacy settings, including `remoteSideEffectsCache.organization`. With the legacy settings, `sideEffectsCacheReadonly: true` blocks writes and selects read-only mode even alongside `sideEffectsCache: false`.

Set publishing, signing keys, builder identity, and provenance in the global config or environment. The workspace may specify the organization and eligible packages. The `PNPM_SIDE_EFFECTS_CACHE_REMOTE_` prefix takes precedence over `PNPM_REMOTE_SIDE_EFFECTS_CACHE_` for `KEY_ID`, `BUILDER_ID`, `IMAGE_DIGEST`, `ARCHITECTURE_BASELINE`, `PRIVATE_KEY`, `BUILD_ENV`, `TRUSTED_KEYS`, and `PUBLISH`. Run matching pnpr server and client versions for the updated artifact protocol.

### Command-line build-cache overrides (github-releases)

In 12.2, the `--side-effects-cache` command-line setting also overrides the object form of `sideEffectsCache` in `pnpm-workspace.yaml`.

### Remote build cache platforms and deployment (github-releases)

Remote build artifacts support x64 and arm64 on macOS and Windows in pnpm 11.25 and 12.1. The 12.1 client can connect to a pnpr tier dedicated to serving build artifacts.

### Stalled artifact publications (github-releases)

In pnpr 0.1.0-alpha.10, a publication registration expires after one hour without a check-in. This releases its in-flight slot and compatibility scopes and lets the registry reclaim unreferenced blobs.

### Object storage for remote build artifacts (release-blog)

With pnpr 0.1.0-alpha.9, the build-artifact tier can use S3-compatible object storage so multiple replicas can serve the same artifacts.

### Toggle local dependency build caching (2026-09-pnpm-release-notes-1)

In 11.26, `--side-effects-cache`, `--no-side-effects-cache`, and `PNPM_CONFIG_SIDE_EFFECTS_CACHE` control the local cache independently of the remote tier configured under `sideEffectsCache`.

### Exclude dependency builds from caching (2026-10-pnpm-release-notes-2)

In 12.14.0, `sideEffectsCache.exclude` skips local and remote cache reads and writes for matched packages, such as native addons that link to machine-specific system libraries. Each project builds the matched packages, and with the global virtual store also gets its own copies of those packages and their dependents.

```yaml
sideEffectsCache:
  exclude: ['native-addon', '@acme/*', 'system-addon@2.0.0']
```

## Pacquet and remote resolution

### Opt into the pacquet install backend (11.1-11.3)

Add `@pnpm/pacquet` as a config dependency to try the experimental backend. pnpm resolves dependencies and writes the lockfile, then pacquet fetches and imports packages from it. From 11.2.2, only `install` and `i` forward their CLI flags to pacquet.

```sh
pnpm add @pnpm/pacquet --config
```

### Resolve non-frozen installs with pacquet (11.6-11.9)

With `@pnpm/pacquet` 0.11.7 or newer configured as a config dependency, a plain non-frozen `pnpm install` using the isolated linker delegates resolution, lockfile writing, and installation to pacquet. pnpm still resolves dependencies for `add`, `update`, and `remove`.

### pnpr resolver endpoints (11.6-11.9)

pnpr now serves resolution at `POST /-/pnpr/v0/resolve` and lockfile verification at `POST /-/pnpr/v0/verify-lockfile`. Update clients using the old `/v1/resolve` and `/v1/verify-lockfile` paths.

### Registry credentials with pnpr (11.10-11.17)

For dependency resolution through pnpr, the only credentials pnpm sends to the server are in the caller's `Authorization` header. Configure upstream private-registry credentials on the pnpr server.

### Registry routing for pnpr clients (2026-09)

Upgrade the client and server together for the 11.23 resolve and verify-lockfile request format. The server receives scoped routes and tarball layouts from the client, checks its allowlist when it reaches an origin, and uses the client's `resolutionMode`, `autoInstallPeers`, `dedupePeers`, and `excludeLinksFromLockfile` for resolution.

### pnpr server compatibility (2026-11-pnpm-release-notes-1)

With 12.20.0 and 11.28.12, use pnpr 0.1.0-alpha.20 or newer for remote resolution and shared build caches, and for release notes in 12.20.0. Installs require the server to confirm the requested resolution and verification policies through the capabilities advertised under `pnpr.protocols`.

### Fall back from remote resolution (2026-11-pnpm-release-notes-2)

In 12.21.0, `pnpm install` and `pnpm update` warn and resolve locally if the pnpr server rejects an active setting or cannot return a supported lockfile format. Remote npm resolutions must declare their lockfile format.

## Deploy workspace projects

### Deploy from a shared workspace lockfile (2025-01)

The default `pnpm deploy` path requires `inject-workspace-packages=true`, which hard-links local workspace dependencies, and tries to derive a dedicated lockfile from the shared workspace lockfile. Deploy falls back to running without a lockfile if there is no shared lockfile or `force-legacy-deploy=true`.

### Deployments have a local virtual store (2026-01-02)

In pnpm 10.29, `pnpm deploy` creates a virtual store inside the deployment directory even when `enableGlobalVirtualStore` is enabled. This keeps the deployment self-contained.

### Deploy from workspaces with catalogs (11.10-11.17)

`pnpm deploy` now supports workspaces that use `catalog:` dependencies.

### Deploy linked workspace packages (2026-09)

`pnpm deploy` in 12.2 can deploy with `injectWorkspacePackages` disabled, rewriting linked packages to `file:` dependencies in the dedicated lockfile. If a linked package's peer has multiple candidates in the deployed graph, deploy raises `ERR_PNPM_DEPLOY_AMBIGUOUS_PEER`. Use an override to bind the peer to one version.

### Deploy output and executable links (2026-09-pnpm-release-notes-1)

From 12.4.2, `pnpm deploy` puts plain registry versions in the deployed manifest and keeps the peer bindings in its lockfile. From 12.5, commands exposed by workspace dependencies are linked into the deployed project's `node_modules/.bin`.

### Legacy deploy preserves locked versions (2026-09-pnpm-release-notes-1)

In 12.4.1, `pnpm deploy --legacy` prefers versions in the source workspace lockfile when they satisfy the deployed manifest's ranges.

### Deploy with a custom virtual store (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm deploy` resolves a relative `virtualStoreDir` from the destination and records it in the deployed `pnpm-workspace.yaml` for a shared-lockfile deployment. An absolute `virtualStoreDir` or an enabled global virtual store uses `node_modules/.pnpm` in the deployed project.

### Keep internal symlinks in packaged files (2026-09-pnpm-release-notes-3)

In 12.7.0, pack, deploy, and local directory installs preserve symlinks whose targets are included in the package. `pnpm pack` excludes links that point outside it.

### Package-manager pins in deployed manifests (2026-09-pnpm-release-notes-3; 2026-09-pnpm-release-notes-4)

**2026-09-pnpm-release-notes-3:**

In 12.7.0, `pnpm deploy` copies the root manifest's `packageManager` and `devEngines.packageManager` fields into the deployed manifest when the deployed project has no pin of its own.

**2026-09-pnpm-release-notes-4:**

In 11.28.3 and 12.8.2, `pnpm deploy` stops inheriting `packageManager` and `devEngines.packageManager` from the workspace root. Declare the pin in the deployed project's own manifest if its output needs one.

### Deploy injected packages with development peers (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, with `injectWorkspacePackages: true`, `pnpm deploy` accepts a workspace package that declares the same dependency in `peerDependencies` and `devDependencies`. That combination previously triggered `ERR_PNPM_DEPLOY_AMBIGUOUS_PEER`.

### Resolve peers in deployed workspace links (2026-10-pnpm-release-notes-1)

In 12.12.0, with `injectWorkspacePackages` disabled, `pnpm deploy` binds a linked workspace package's peer to the version provided by its parent when the deployed graph has multiple versions. `pnpm deploy --legacy` can also bring along a `workspace:` peer that the deployed project does not declare directly.

### Frozen installs in deployed directories (2026-10-pnpm-release-notes-2)

In 11.28.7, `pnpm deploy` creates self-contained workspace and lockfile settings so that `pnpm install --frozen-lockfile` and `verifyDepsBeforeRun` can run inside the deployed directory. Deploy records workspace peer dependencies and drops unused patch settings.

### Enforce resolution policy during legacy deploy (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm deploy --legacy` validates the workspace lockfile against resolution policies. It fails with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` if a locked version is too new.

### Preserve symlinks to internal directories on deploy (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm deploy` keeps a symlink to a directory inside the project even if that directory is excluded from the deployed files, for example a link into `node_modules`.

### Deploy offline from the source lockfile (2026-11-pnpm-release-notes-1)

In 12.19.0 and 11.28.12, `pnpm deploy --offline --trust-lockfile` uses the versions pinned in the source lockfile with a populated store when registry metadata is unavailable. This covers per-project lockfiles, `--legacy`, and npm aliases.

### Build workspace dependencies during deploy (2026-11-pnpm-release-notes-1)

In 12.19.0 and 11.28.12, `pnpm deploy` runs the build scripts of workspace projects installed as `file:` dependencies without a machine-specific `allowBuilds` key, while explicit denials still apply. Workspace dependencies with `publishConfig.directory` are installed from the publish directory with their build scripts enabled.

### Catalogs and manifests for local directories (2026-11-pnpm-release-notes-2)

In 12.22.0, a `file:` directory resolves its manifest's `catalog:` references against workspace catalogs, and a `file:` dependency on a project's `publishConfig.directory` resolves using the project's own manifest. In 12.25.0, local directories using `package.yaml` or `package.json5` also get dependency resolution, file selection, install scripts, and bin links, and those manifests work with the loaded linker and legacy deploy.

### Preserve optional peers in deployment (2026-11-pnpm-release-notes-2)

In 12.21.0, `pnpm deploy` binds optional peers of linked workspace packages that are declared only in `peerDependenciesMeta`, including when filtering dependency groups. In 12.22.0, v13 deployments with `--prod` can leave out optional peer providers supplied only by development dependencies.

## Python dependencies and environments

### Install Python and Cargo dependencies (2026-09-pnpm-release-notes-1)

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

### Python manifests and executables (2026-09-pnpm-release-notes-1)

In 12.4, Python projects use `pyproject.toml`, `pylock.toml`, and a managed `.venv`, with support for frozen and offline installs. `pnpm run` and `pnpm exec` expose the environment's executables.

### Python interpreter selection (2026-09-pnpm-release-notes-1)

In 12.5, pnpm selects the first interpreter compatible with each project's `requires-python`, preferring the version in `.python-version`. Set `python.executable` in `pnpm-workspace.yaml` to select one interpreter for all projects.

### Download missing Python interpreters (2026-09-pnpm-release-notes-1)

In 12.5, if no compatible Python interpreter is installed, pnpm downloads a compatible build for reuse across projects. With `runtimeOnFail: error` the install fails, while `warn` and `ignore` allow it to use an installed interpreter outside the requested range.

### Python environments in the store (2026-09-pnpm-release-notes-1)

In 12.5, each project's `.venv` links to an environment under the store's `python-envs` directory. With `frozenStore` enabled, environments live in the project's `.pnpm/python-envs` directory.

### Import Python wheels into environments (2026-09-pnpm-release-notes-1)

In 12.5, `packageImportMethod` controls how wheel files are imported into Python environments. Use `clone-or-copy` for copy-on-write with a copy fallback or `copy` for independent files, since hardlinks share file writes with the store and other environments.

### Editable Python projects (2026-09-pnpm-release-notes-1)

In 12.5, `pnpm install` installs the project's own package in editable mode when `pyproject.toml` declares `[build-system]`, unless `tool.uv.package` overrides that choice. Imports and commands declared in `[project.scripts]` are available after installation.

### Python workspace dependency sources (2026-09-pnpm-release-notes-1)

For a local Python dependency, declare its source in `[tool.uv.sources]` and allow its build backend under `allowBuilds` in `pnpm-workspace.yaml`, for example with `'pkg:pypi/hatchling': true`. In 12.5, pnpm installs local sources in editable mode and rejects a requirement that names a workspace project without declaring its source.

```toml
[tool.uv.sources]
shared = { workspace = true }
```

### Share a Python workspace environment (2026-09-pnpm-release-notes-1)

In 12.5, uv workspace members can resolve together into one root `pylock.toml` and `.venv`. Add this to the `pyproject.toml` that declares `[tool.uv.workspace]`.

```toml
[tool.pnpm.python]
shared-environment = true
```

### Python extras and dependency groups (2026-09-pnpm-release-notes-1)

In 12.5, select extras and groups for an individual project under `[tool.pnpm.python]` in `pyproject.toml`. Workspace defaults in `python.extras` and `python.groups` apply only where the project defines the named extra or group.

### Python project metadata (2026-09-pnpm-release-notes-1)

In 12.5, pnpm reads dynamic Python metadata from the build backend and can create an environment and lockfile for a project with only `requirements.txt`. Adding a requirement with `pnpm add pypi:<package>` requires a `pyproject.toml`.

### Reuse Python lockfiles across targets (2026-09-pnpm-release-notes-1)

From 12.4.2, a frozen install can reuse `pylock.toml` on a compatible target when the requirements, index, and `requires-python` match and the locked graph and wheels satisfy the target's markers.

### Lock Python dependencies for multiple targets (2026-09-pnpm-release-notes-1)

In 12.5, pnpm locks every combination of `supportedArchitectures` and `python.versions` in one `pylock.toml` and installs the packages and wheels for the matching interpreter and platform. Declared environments resolve locally even with `pnprServer` configured, and the install rejects an interpreter outside the locked environments.

```yaml
supportedArchitectures: [linux-x64-manylinux_2_28, darwin-arm64]
python:
  enabled: true
  versions: ['3.12', '3.13']
```

### Python constraints and overrides (2026-09-pnpm-release-notes-1)

In 12.5, use workspace `python.overrides` and `python.constraints` to control which versions the Python resolver can select. pnpm also reads uv overrides and constraints from `pyproject.toml`.

### Python Git dependencies and direct wheels (2026-09-pnpm-release-notes-1)

In 12.5, pnpm supports Python dependencies from Git repositories and direct wheel URLs. Declare them in `[tool.uv.sources]` and give Git dependencies `allowBuilds` approval.

### Build Python source distributions (2026-09-pnpm-release-notes-1)

In 12.5, pnpm can build a source distribution if the index offers no compatible wheel and the distribution has `'pkg:pypi/<distribution>': true` under `allowBuilds`. The archive and its SHA-256 are pinned in `pylock.toml` for later installs, including offline installs from the store.

## Cargo dependencies and lockfiles

### Cargo registries (2026-09-pnpm-release-notes-1)

In 12.4, use `cargo.indexUrl` to select a custom sparse registry and authenticate with pnpm registry credentials. Crates.io additionally accepts `CARGO_REGISTRY_TOKEN` or credentials in `$CARGO_HOME/credentials.toml`.

### Cargo lockfiles for Git dependencies and overrides (2026-09-pnpm-release-notes-1)

In 12.5, pnpm generates `Cargo.lock` with Git dependencies that omit a version and with path or Git overrides in `[patch]` and `[replace]`. Crate changes preserve these overrides, and lockfile generation handles weak features such as `crate?/feature` and fetches the Rust standard library's dependencies when Cargo enables `build-std`.

### Cargo Git submodules (2026-09-pnpm-release-notes-1)

In 12.5, pnpm vendors recursive Git submodules at their pinned commits for offline Cargo builds. Fetching local file submodules requires Git's `protocol.file.allow` to be set to `always`.

### Frozen installs validate Cargo dependency versions (2026-09-pnpm-release-notes-4)

In 12.8.2, `pnpm install --frozen-lockfile` fails if the version in `Cargo.lock` does not satisfy a dependency requirement in `Cargo.toml`. The error identifies the crate and its locked version.

### Vendored crate configuration (2026-10-pnpm-release-notes-1)

In 12.11.0, with `cargo.enabled`, pnpm writes Cargo source replacement under `.pnpm/crates/config.toml` and includes it as optional from `.cargo/config.toml`. A checkout without `.pnpm` can still build with plain Cargo.
