# Releases and Updates

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Package-manager pins and version switching

### pnpm version selection and self-update (2025-01)

`manage-package-manager-versions` defaults to `true`, so pnpm selects its version from `packageManager` in `package.json`. Use `pnpm self-update` to update pnpm itself, since `pnpm add --global pnpm` and `pnpm add --global @pnpm/exe` now fail.

### pnpm version syntax in `packageManager` (2025-02)

The version in a pnpm `packageManager` declaration must omit the leading `v`, as in `"packageManager": "pnpm@10.4.0"`.

### Automatic version management during CLI switching (2025-10)

In pnpm 10.20, when pnpm hands off to a different pnpm CLI version, it sets `managePackageManagerVersions` to `false` for that handoff to prevent another switch.

### Skip the project package manager check for global commands (2025-12)

In pnpm 10.27, commands run with `--global` skip the `packageManager` check when a project declares that field. pnpm prints a warning that it skipped the check.

### Package manager mismatch policy (11.0.0)

Use `pmOnFail: download` (the default) or `pmOnFail: ignore` to replace `managePackageManagerVersions: true` or `false`, respectively. Use `pmOnFail: warn` in place of `packageManagerStrict: false` or `COREPACK_ENABLE_STRICT=0`, and `pmOnFail: error` in place of `packageManagerStrictVersion: true`.

### Bypass a package manager pin (11.0.0)

Use `pnpm with` to run a specified or current pnpm version for a single invocation, bypassing the project's `packageManager` pin.

### Manifest initialization and package manager ranges (11.0.0)

`pnpm init` defaults to `"type": "module"` and writes `devEngines.packageManager` when `init-package-manager` is enabled. A version range in `devEngines.packageManager` resolves to an exact version in `pnpm-lock.yaml` that pnpm reuses while it still satisfies the range.

### Pin the latest pnpm on initialization (2026-08-2)

When pinning in 11.25, `pnpm init` uses the package-manager registry's `latest` version. It falls back to the running pnpm version when offline, when lookup fails or times out, or when the tag is older or rejected by `minimumReleaseAge` or `trustPolicy`.

### Record a package-manager range that already matches (2026-08-2)

When the current pnpm version satisfies a manually declared `devEngines.packageManager` range, pnpm records that running version in `pnpm-lock.yaml` under `packageManagerDependencies` and keeps the original range as its specifier.

### Exact pnpm pins in new manifests (2026-09)

When `pnpm init` pins pnpm, it writes an exact version in both `packageManager` and `devEngines.packageManager` so Corepack can read the pin. During `pnpm self-update`, simple `^` and `~` ranges in `devEngines.packageManager.version` keep their operator and move to the installed version.

### Package-manager pins in child processes (github-releases)

After an automatic version switch in 11.25 or 12.1, a pnpm process launched by a script can switch to the version pinned in its own project. The switch guard applies to the immediate handoff.

### Run global commands with the invoked pnpm (2026-09-pnpm-release-notes-2)

In 11.28, commands such as `pnpm add -g` and `pnpm bin -g` use the invoked pnpm even in a project that pins a different version. Running `pnpm self-update` in a pinned project updates the global pnpm as well.

### Options supported by the pinned pnpm (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, automatic version switching forwards options the invoking pnpm does not recognize to the project's pinned version. For example, `pnpm install --auto-dedupe` works when the pinned version supports the flag.

### Switch to pinned pnpm with unreadable config (2026-10-pnpm-release-notes-1)

In 12.12.0, pnpm can switch to the version pinned in `packageManager` or `devEngines.packageManager` even if the invoking version cannot read the configuration. This covers malformed workspace YAML and rejected settings in global config, `.npmrc`, or `_auth`.

### Apply release age when locking a pnpm range (2026-10-pnpm-release-notes-1)

In 11.28.4, if the running pnpm satisfies `devEngines.packageManager` but is too new under `minimumReleaseAge`, pnpm records the newest eligible version in the range in `pnpm-lock.yaml`. If there is no eligible version, it records the running version.

### Apply the pinned pnpm version consistently (2026-10-pnpm-release-notes-3)

In 11.28.10 and 12.16.1, commands including `--version` and `self-update` apply both manifest pin fields and forward `--config.<key>` and `lockfileDir` during version selection and lockfile sync. In 12.17.0, pnpm installs or repairs the pinned native binary for the current host even if `supportedArchitectures` excludes it.

## Self-update, bootstrap, and distribution management

### Project manifest settings during self-update (2025-03)

In pnpm 10.6, `pnpm self-update` skips the `pnpm` settings in the current directory's `package.json`.

### Self-update to pnpm 11 and later (2025-11)

Starting in pnpm 10.23, `pnpm self-update` installs the regular `pnpm` package when the target version is 11 or later. pnpm 10.23 also used the configured npm registry for self-updates. pnpm 10.24 reverted that registry change.

### Update to the native pnpm 12 build (11.10-11.17)

`pnpm self-update next-12` installs the native pnpm 12 executable, and project `packageManager` version switching can install it too. Self-update now honors `trustPolicy: no-downgrade` and checks that the installed version runs before activating it.

### Signature checks when updating pnpm through a mirror (2026-08)

If a registry omits signatures during an automatic package-manager switch or `pnpm self-update`, pnpm checks for a signature at `registry.npmjs.org` and verifies it against the installed integrity. If neither source provides a signature, pnpm can proceed with a warning for a registry configured outside the project while still pinning the download by integrity, and invalid signatures fail verification.

### Trusted configuration for self-update (2026-09-pnpm-release-notes-4)

In 10.34.6, `pnpm self-update` uses trusted non-project registry, authentication, proxy, and TLS settings. Configure download mirrors outside the project. Engine identity verification is protected from project settings and the default project pnpmfile.

### Self-update under Corepack (2026-09-pnpm-release-notes-4)

In 10.34.6, the update notification and `pnpm self-update` direct Corepack users to the standalone install script. Outside Corepack, the notification directs users to `pnpm self-update`.

### Configure the first native binary download (2026-10-pnpm-release-notes-1)

In 12.11.0, when the `pnpm` npm package downloads its native binary on first run, it uses `.npmrc` registry and authentication settings and honors the `npm_config_registry` and `pnpm_config_registry` overrides. `COREPACK_NPM_REGISTRY` still takes precedence, and disabling signature checks via `COREPACK_INTEGRITY_KEYS` suppresses reading the project `.npmrc` for this download.

### Self-update under Homebrew or Corepack (2026-10-pnpm-release-notes-1; 2026-10-pnpm-release-notes-2)

**2026-10-pnpm-release-notes-1:**

In 11.28.4 and 12.9.1, `pnpm self-update` rejects a Homebrew installation and prints the upgrade command for its formula, such as `brew upgrade pnpm` or `brew upgrade pnpm@11`.

**2026-10-pnpm-release-notes-2:**

In 11.28.7, `pnpm self-update` through Homebrew or Corepack updates only the project's pnpm pin.

### Network settings for downloading pnpm (2026-10-pnpm-release-notes-2)

In 12.14.0, `--registry`, `--https-proxy`, `--http-proxy`, and `--no-proxy` apply when resolving or downloading the pnpm version pinned in `packageManager`. In 11.28.9, `self-update` and pinned-version downloads also honor proxy settings, `strictSsl`, and `localAddress` from global config, `PNPM_CONFIG_*` variables, and CLI configuration.

### Proxy and CA settings for the first native binary download (2026-10-pnpm-release-notes-3)

In 12.16.0, the first-run bootstrap used under Corepack reads pnpm proxy settings from `PNPM_CONFIG_*` variables, global `config.yaml`, and the user `.npmrc`. It also trusts `.npmrc` settings `ca`, `ca[]`, and `cafile`, including registry-scoped settings. Project `.npmrc` applies while the download is signature-checked. Node.js versions that cannot add CAs after startup still need `NODE_EXTRA_CA_CERTS`.

### Update engines.pnpm with the pnpm pin (2026-11-pnpm-release-notes-1)

In 12.19.0 and 11.28.12, `pnpm self-update` also moves the project's `engines.pnpm` range to the new version and preserves `^` or `~`.

## Initialize manifests and update dependency ranges

### Default module type for new manifests (2025-05-06)

In pnpm 10.11, set `init-type` to `module` to have `pnpm init` write `"type": "module"` in the new `package.json`. For one invocation, run `pnpm init --init-type module`.

### Workspace update configuration (2025-05-06)

In pnpm 10.11, pnpm reads the `updateConfig` setting from `pnpm-workspace.yaml`.

### Scope updates to declared dependencies (2025-11)

In pnpm 10.21, `pnpm update <name>` leaves direct dependencies untouched when the named dependency is absent from `package.json`.

### Check for runtime updates (11.1-11.3)

`pnpm outdated` and `pnpm update --interactive` include Node.js, Deno, and Bun project dependencies declared with `runtime:`.

### Update accepts `--no-save` (11.6-11.9)

`pnpm update` now recognizes `--no-save` in CLI option parsing.

### New update and audit settings (11.10-11.17)

In `pnpm-workspace.yaml`, migrate `updateConfig.ignoreDependencies` to `update.ignoreDeps`, `auditLevel` to `audit.level`, and `auditConfig.ignoreGhsas` to `audit.ignore`. The new keys take precedence when both forms are set, and the old keys work until the next major version.

```yaml
update:
  ignoreDeps: ['@babel/*']
audit:
  level: high
  ignore: [GHSA-xxxx-yyyy-zzzz]
```

### No-save updates honor the manifest range (2026-08)

With `pnpm update --no-save`, an exact version outside the existing manifest range is skipped with a warning. A requested range, dist-tag, or `--latest` is resolved within the existing range.

### Preserve declared specifiers with overrides (2026-08-2)

`pnpm update` preserves the manifest range or `catalog:` reference for an overridden dependency, even if the override repeats the declared range verbatim.

### Pinning transitive updates (2026-09)

`pnpm update <name>@<version>` with an exact version requires a direct dependency in at least one selected project and otherwise fails with `ERR_PNPM_UPDATE_VERSION_ON_INDIRECT_DEP`. Use `overrides` in `pnpm-workspace.yaml` to pin a transitive dependency.

### Keep the range operator on updates (2026-09-pnpm-release-notes-1)

In 12.4.1, `pnpm update react@19.3.0` changes a manifest range of `^19.2.8` to `^19.3.0`. Updating a JSR dependency also keeps its `jsr:` prefix.

### Install TypeScript declarations with dependencies (2026-09-pnpm-release-notes-2)

In 12.6, `pnpm add --save-types lodash` also saves the available `@types/lodash` package in `devDependencies`. Packages that ship their own declarations are skipped, and `saveTypes: true` in `pnpm-workspace.yaml` enables this by default.

### Tilde ranges on add (2026-09-pnpm-release-notes-2)

In 12.6, `pnpm add --tilde lodash` is equivalent to `pnpm add --save-prefix=~ lodash`. Use the long `--tilde` form when migrating commands that use Yarn's `-T`.

### Update declared peer ranges (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm update --peer` updates ranges in `peerDependencies`.

### Filtered updates fail for absent dependencies (2026-09-pnpm-release-notes-4)

In 11.28.3, `pnpm --filter <project> update <pkg>` fails with `ERR_PNPM_NO_PACKAGE_IN_DEPENDENCIES` if none of the selected projects declares the package. This includes workspaces with a shared lockfile and a root project.

### Update package managers, runtimes, and other ecosystems (2026-10-pnpm-release-notes-3)

In 12.17.0, `pnpm outdated` and `pnpm update` include `packageManager`, `devEngines.packageManager`, `engines.runtime`, `devEngines.runtime`, and `runtime:` dependencies. With `cargo.enabled` or `python.enabled`, they also cover the corresponding manifest and lockfile pairs, `Cargo.toml` and `Cargo.lock` or `pyproject.toml` and `pylock.toml`.

### Control dist-tag selection on add (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm add <pkg>` and versionless `npm:` aliases and `jsr:` specifiers resolve the dist-tag set by `tag`, which defaults to `latest`. Set it in workspace or global config, via `PNPM_CONFIG_TAG`, or with `--config.tag=next`. An explicit tag or range installs the version it resolves to even when the saved range permits a newer version.

### Save resolved ranges for npm aliases (2026-10-pnpm-release-notes-3)

In 12.17.0, `pnpm add` derives an alias's saved range from the selected version. If Vue resolves to 3.5.13, both `pnpm add v2@npm:vue` and `pnpm add v2@npm:vue@^3.0.0` save `npm:vue@^3.5.13` with the default save prefix.

### Dependency save flags on install (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm -D install <pkg>` and other save flags before `install <pkg>` work with named installs. Use `--save-types` or `--tilde` explicitly because `pnpm add -T` is ambiguous.

### Update only the selected dependency trees (2026-10-pnpm-release-notes-3)

In 12.17.0, `pnpm update --latest <pkg>` also updates dependencies of the selected packages within their declared ranges. Excluded packages and their dependencies retain their locked versions.

### Update Cargo dependencies without breaking workspace constraints (2026-11-pnpm-release-notes-1)

In 12.18.0, an unqualified `pnpm update --latest` keeps renamed crates within range when the workspace also uses the original name, skips crates replaced by `[patch.crates-io]`, and preserves versions newer than the latest release unless an explicit version requests a downgrade. A candidate missing an enabled feature is skipped with a warning or raises an error when the crate was named explicitly. Updates preserve Cargo requirement operators, including `=`, while `savePrefix` and `saveExact` apply only when adding Cargo dependencies.

### Preserve Python requirement syntax on update (2026-11-pnpm-release-notes-1)

In 12.18.0, `pnpm update` ignores `savePrefix` and `saveExact` for Python requirements and preserves operator precision, for example moving `~=1.0` to `~=1.5` and, with `--latest`, `==1.*` to `==2.*`.

### Exclude dependencies from updates (2026-11-pnpm-release-notes-1)

In 12.18.0, negated selectors such as `pnpm update '!crate:sha2'` or `pnpm update '!pypi:requests'` exclude that dependency and update the rest, also honoring `update.ignoreDeps`.

### Update a Rust toolchain pin (2026-11-pnpm-release-notes-2)

In 12.25.0, with `cargo.enabled: true`, `pnpm update --latest` moves the `rust-toolchain.toml` pin to the newest release in its channel. `pnpm outdated` reports that pin as `rust`, and `pnpm update --latest rust` selects it while `pnpm update --latest '!rust'` excludes it.

## GitHub Actions dependencies

### Update GitHub Actions dependencies (11.10-11.17)

`pnpm outdated` and interactive `pnpm update` include GitHub Actions by default, with `update.githubActions: false` to skip them and `--include-github-actions` or `update.githubActions: true` to opt in to non-interactive updates. Updates pin actions to commits, keep release tags in comments, and skip unreadable refs with a warning.

### Select the GitHub Actions server (11.10-11.17)

`update.githubActionsServer` accepts an HTTP(S) base URL for resolving action references. If the setting is absent, pnpm uses `GITHUB_SERVER_URL` and falls back to `https://github.com`.

### Workflow references to the same repository (github-releases)

In 12.3, `pnpm outdated` and `pnpm update` follow `$/` references to local actions and reusable workflows when checking their action dependencies. For a local action step, use the reference in `uses`.

```yaml
- uses: $/.github/actions/setup
```

## Release intents, workspace versions, and changelogs

### Plan and apply workspace releases (11.10-11.17)

`pnpm change` records changeset-compatible release intents, `pnpm change status` previews the plan, and `pnpm version -r` applies it and records consumed intents in a ledger. Recursive versioning propagates bumps through `workspace:` dependencies, supports `--filter` and `--dry-run`, and reads `fixed`, `ignore`, and `maxBump` under `versioning`.

### First release version (11.10-11.17)

When a package's manifest version is unpublished, `pnpm version -r` and `pnpm change status` plan its first release at that exact version. Pending changesets apply starting with its next release.

### Release lanes (11.10-11.17)

Use `pnpm lane beta --filter <pkg>` to move a package onto a lane that releases prereleases of the form `X.Y.Z-beta.N`, `pnpm lane main --filter <pkg>` to return it to the main lane, and `pnpm lane` to list membership. If workspace projects publish under the same name, identify them by `./`-prefixed workspace-relative paths in intents and in `versioning.lanes`, `versioning.fixed`, or `versioning.ignore`.

### Release changelog storage (11.10-11.17)

With the default `versioning.changelog.storage: registry`, publishing appends the new entry to the previous published changelog in the tarball, and a later `pnpm version -r` removes consumed intents once the registry confirms that changelog was published. Set `versioning.changelog.storage: repository` to keep `CHANGELOG.md` files in the repository.

### Major-version bands for release epics (11.10-11.17)

With `versioning.epics`, members selected by name globs, `./`-prefixed directory globs, or `!`-prefixed negations can release independently within majors `M * 100` through `M * 100 + 99`, where `M` is the lead package's major version. A new stable lead major moves every member to the new band floor in the same release plan.

### Generate changesets from dependency updates (11.10-11.17)

Use `pnpm update --changeset` or set `update.changeset: true` in `pnpm-workspace.yaml`, with `--no-changeset` to opt out for one run. With `.changeset/config.json` present, pnpm writes a patch intent for changed production or optional dependencies or a major intent for peer changes, including changes through catalogs, for named public packages outside the Changesets ignore list.

### Empty recursive version output (2026-08)

`pnpm version -r --json` returns `[]` when there are no pending changes.

### Validate workspace release versions in CI (2026-09-pnpm-release-notes-1)

Use `pnpm change check` in 11.26 or 12.4 to validate manifest versions against `versioning.epics` bands and `versioning.fixed` groups. It reports violations even for packages outside the current release.

### Version private workspace packages (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm version` applies pending bumps to private workspace packages and writes their repository `CHANGELOG.md`, including with `versioning.changelog.storage: registry`.

### Check the packages named in release intents (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm change check` validates pending intents in `.changeset/`. It fails if an intent names a package outside the workspace or one that cannot be released.

### Recursive version scripts and dry runs (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm version -r` runs `preversion`, `version`, and `postversion` for bumped packages unless you pass `--ignore-scripts` or `--dry-run`. `pnpm version -r --dry-run --json` returns planned releases as a JSON array.

### Changesets without a Changesets config file (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm update --changeset` can use an existing `.changeset` directory or workspace `versioning` without `.changeset/config.json`, and honors `versioning.ignore`.

### Allow unrelated unstaged edits during a version bump (2026-11-pnpm-release-notes-2)

In 12.24.0, a single-package version bump allows unstaged edits and untracked files excluded from the package. Staged changes still block the bump.
