# Registries, Authentication, Globals, and Publishing

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Registry routes, prefixes, and command overrides

*Source batch: `2025-02`.*

Supply a scoped registry for one invocation with the direct `--@scope:registry` option.

```sh
pnpm --@scope:registry=https://scope.example.com/npm add @scope/pkg
```

*Source batch: `11.0.0`.*

Use `registries` in `pnpm-workspace.yaml` to configure the default and scoped registries.

```yaml
registries:
  default: https://registry.npmjs.org/
  "@my-org": https://private.example.com/
```

*Source batch: `11.1-11.3`.*

The built-in `gh:` prefix selects the GitHub Packages npm registry. Define more aliases or override `gh` under `namedRegistries` in `pnpm-workspace.yaml`. pnpm uses the matching per-URL credentials from `.npmrc`.

```yaml
namedRegistries:
  work: https://npm.work.example.com/
```

```sh
pnpm add gh:@acme/private
pnpm add 'work:@corp/lib@^2.0.0'
```

*Source batch: `11.10-11.17`.*

The global `config.yaml` now accepts `registries` for default and scoped registry URLs and `namedRegistries` for aliases.

*Source batch: `2026-09`.*

In 11.23, a `registries` entry can declare its scopes, bare-specifier prefix, and tarball layout together. Use `'@'` in `scopes` for the default registry and a prefix such as `work` to resolve specifiers like `work:^1.0.0`.

```yaml
registries:
  https://npm.example.com/artifactory/api/npm/npm-virtual/:
    scopes: ['@acme']
    prefix: work
    serverType: artifactory
```

Set `serverType` in `pnpm-workspace.yaml` so pnpm can reconstruct omitted lockfile tarball URLs for `artifactory` or `npm`-compatible mirrors. An entry can also set `supportsTimeField: true` when its abbreviated metadata includes publish times, overriding `registrySupportsTimeField` for that registry. Older scope-to-URL maps still work, and the deprecated `namedRegistries` supplies prefixes missing from `registries`. Use `pnpm config get registries` to see the merged routes.

*Source batch: `release-blog`.*

In pnpm 11.20, use the built-in `npmjs:` prefix to resolve a dependency from the public npm registry even if the project's default registry points elsewhere.

```json
{
  "dependencies": {
    "picocolors": "npmjs:^1.1.1"
  }
}
```

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, `--registry` takes precedence over scope routing for commands including `view`, `access`, `dist-tag`, `stage`, and `unpublish`. Commands such as `whoami`, `bugs`, `docs`, and `repo` also honor an explicit registry.

## JSR dependencies and publish aliases

*Source batch: `2025-04`.*

`pnpm add jsr:<name>` accepts an optional `@<range>` and uses `https://npm.jsr.io/` when `@jsr:registry` is unset. For `@foo/bar` at range `^0.1.2`, pnpm records `jsr:^0.1.2` in `package.json` and rewrites it to the npm-compatible alias `npm:@jsr/foo__bar@^0.1.2` on publish.

```sh
pnpm add jsr:@foo/bar
pnpm add jsr:@foo/bar@^0.1.2
```

## Python and Cargo registries

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, use `cargo.indexUrl` to select a custom sparse registry and authenticate with pnpm registry credentials. Crates.io additionally accepts `CARGO_REGISTRY_TOKEN` or credentials in `$CARGO_HOME/credentials.toml`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5.0, a `registries` entry can declare `ecosystem: pypi` or `ecosystem: cargo`, with `npm` as the default and credentials read from `.npmrc`. In 12.5.1, PyPI registries use exact names or trailing-prefix patterns in `packages` to route matching packages exclusively to their assigned registry, including transitive and build dependencies, and `packages: ['*']` selects the default index.

```yaml
registries:
  https://internal.example/simple/:
    ecosystem: pypi
    packages: ['acme-*']
  https://pypi.org/simple/:
    ecosystem: pypi
    packages: ['*']
```

## URL-scoped credentials and environment precedence

*Source batch: `10.34.0`.*

pnpm binds unscoped `_authToken`, `_auth`, `username`/`_password`, `tokenHelper`, and inline `cert`/`key` to the registry declared in the same config source when it loads that source. Later registry overrides leave those settings bound to the original URL, and the deprecation warning names the source and URL.

*Source batch: `11.6-11.9`.*

Use `pnpm_config_//…` or `npm_config_//…` to supply credentials without an `.npmrc`, including when replacing auth placeholders in a project `.npmrc`, which pnpm stopped expanding in 11.5.3. Use `env` in shell commands because these keys contain characters that shell assignments reject. The encoded URL binds the credential to that registry, CLI options override these variables, and `pnpm_config_` wins over `npm_config_` for the same key.

```sh
env "pnpm_config_//registry.npmjs.org/:_authToken=$NPM_TOKEN" pnpm install
```

*Source batch: `11.6-11.9`.*

Put the package scope between the registry URL and `_authToken` in the auth key. pnpm uses the matching token for installs and publishes, falls back to the registry-wide token for other scopes, and writes the scope-specific key on `pnpm login --registry=https://registry.example.com/ --scope=@team-a`.

```ini
@team-a:registry=https://registry.example.com/
@team-b:registry=https://registry.example.com/
//registry.example.com/:@team-a:_authToken=TEAM_A_TOKEN
//registry.example.com/:@team-b:_authToken=TEAM_B_TOKEN
//registry.example.com/:_authToken=FALLBACK_TOKEN
```

*Source batch: `11.10-11.17`.*

pnpm reads `_auth` only from the global `config.yaml` or the `pnpm_config__auth` environment variable, which takes JSON. Key the mapping by registry URL, then use `@` for registry-wide credentials or a scope such as `@org` for scope-specific credentials.

```sh
export pnpm_config__auth='{"https://registry.npmjs.org":{"@":{"authToken":"ci-token"},"@org":{"authToken":"org-token"}}}'
```

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, a registry's `authToken` under `_auth` can use an environment placeholder such as `${NPM_TOKEN}` in global `config.yaml` or `pnpm_config__auth`.

*Source batch: `2025-12`.*

In pnpm 10.27, an environment variable reference in `tokenHelper` or `<url>:tokenHelper` causes a configuration error. Use a literal helper path.

*Source batch: `github-releases`.*

pnpm 12.3 strips surrounding quotes from `.npmrc` values, including tokens expanded from the environment.

```ini
//registry.example.com/:_authToken="${TOKEN}"
```

## Login, scope routing, logout, and credential storage

*Source batch: `11.1-11.3`.*

`pnpm login --scope acme` normalizes the scope to `@acme` and saves its registry mapping alongside the token in the pnpm auth file. Both `pnpm login` and `pnpm logout` honor `registries.default` from `pnpm-workspace.yaml`.

*Source batch: `2026-08-2`.*

pnpm ignores a `scope` in `pnpm-workspace.yaml` and warns. Set the login scope with `pnpm login --scope acme`, `PNPM_CONFIG_SCOPE`, or global configuration.

In 12.1, `pnpm login` and `pnpm adduser` save tokens under `_auth` in global `config.yaml` and record scoped routes under `registries`. Existing `auth.ini` tokens still work, and `pnpm logout` removes credentials from both locations. Explicit `registry` or `registries` settings take precedence over routes inferred from stored global credentials. The `pnpm_config__auth` environment variable can still override repository routing.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm login` writes the token to `auth.ini` in the pnpm configuration directory and removes any earlier token for the same registry or scope from global `config.yaml`'s `_auth`. An unscoped login leaves the default registry as configured, and `--scope` still adds a route under global `registries`.

## Certificate authorities, HTTP credentials, and network trust

*Source batch: `2025-12`.*

In pnpm 10.25, `.npmrc` accepts inline `cert`, `ca`, and `key` values scoped to a registry URL. For example, the registry-specific CA entry takes the form `//registry.example.com/:ca=-----BEGIN CERTIFICATE-----...`.

*Source batch: `11.1-11.3`.*

A relative `cafile` path resolves from the directory of the `.npmrc` that defines it, including when you invoke `pnpm --dir <project> install` from elsewhere.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, `NODE_EXTRA_CA_CERTS` extends the bundled CA roots on Linux systems without system CA certificates. This allows installs to use the extra CA on minimal images that previously failed with `UnknownIssuer`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

The 11.28.8 standalone `@pnpm/exe` builds embed Node.js 26.12.1, and the 10.34.8 standalone executables embed Node.js 24.22.1. Both releases inherit the October 2026 Node.js distrust of affected certificate authority intermediates.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, install requests trust CAs from `ca[]=` entries in `.npmrc`. `pnpm config get ca` and `pnpm config list` report every CA from `ca=` and `ca[]=` as a JSON array when multiple are set and as a string when one is set.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, tarball downloads can send credentials over HTTP when the user's global settings explicitly declare the HTTP registry URL.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `strictSsl` and `localAddress` also work in workspace YAML for network requests, including downloads of pinned pnpm versions. In 12.17.0, pass `--strict-ssl` or `--local-address <ip>` directly.

## Network concurrency, warnings, and download progress

*Source batch: `2025-10`.*

In pnpm 10.18, `fetchWarnTimeoutMs` sets the request duration threshold in milliseconds, and `fetchMinSpeedKiBps` sets the minimum transfer speed in KiB/s. pnpm can warn about slow metadata fetches and tarball downloads.

```yaml
fetchWarnTimeoutMs: 10000
fetchMinSpeedKiBps: 100
```

*Source batch: `2025-11`.*

In pnpm 10.24, the default network concurrency is three times the number of pnpm workers, with a minimum of 16 and a maximum of 64.

*Source batch: `11.6-11.9`.*

The default is now three times the CPU core count, with a minimum of 64 and a maximum of 96. Set `networkConcurrency` to cap requests at a different value.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, `fetch-timeout` limits how long a request can go without progress, allowing a slow download to continue while data arrives.

*Source batch: `github-releases`.*

pnpm 12.3 uses the system resolver for registry hostnames on Linux. It honors the system's nameserver configuration when `/etc/resolv.conf` includes options such as `no_tld_query`.

*Source batch: `release-blog`.*

As of pnpm 11.20, an empty proxy setting no longer causes `pnpm install` to fail.

## Registry metadata cache maintenance

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, the metadata cache distinguishes registry URL paths and schemes, so the first install after upgrading refetches metadata. `pnpm cache view` shows full URLs, and scripts parsing directory names from `pnpm cache list` or `pnpm cache list-registries` need to account for the new layout.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `pnpm cache prune` removes registry metadata cache directories the running pnpm can no longer read. Use `pnpm cache prune --dry-run` to list the directories first.

## Registry queries, access, ownership, teams, and accounts

*Source batch: `11.1-11.3`.*

`pnpm bugs` reads the current manifest when called without arguments and looks up registry metadata when given package names. It falls back to the repository's `/issues` URL if the package has no `bugs` field.

*Source batch: `11.1-11.3`.*

Use `pnpm owner ls <package>` to list owners, `pnpm owner add <package> <user>` to grant ownership, and `pnpm owner rm <package> <user>` to remove it.

*Source batch: `11.1-11.3`.*

`pnpm view <package>` reports the publisher and how long ago the version was published. Use that age to check a package against `minimumReleaseAge`.

*Source batch: `11.6-11.9`.*

With no package argument, `pnpm view` searches upward for the nearest project manifest and uses its `name` for the registry lookup.

*Source batch: `11.10-11.17`.*

When a registry requires an OTP in a non-interactive terminal, the JSON error output exposes the web authentication `authUrl` and `doneUrl`.

*Source batch: `11.10-11.17`.*

`pnpm access` can list packages and collaborators, inspect and set package visibility and MFA requirements, and grant or revoke team access.

*Source batch: `11.10-11.17`.*

`pnpm team` supports `create`, `destroy`, `add`, `rm`, and `ls`, along with `--otp`, `--parseable`, and `--json`. To create a team on a particular registry, run `pnpm team create @org:team --registry https://registry.example.com/`.

*Source batch: `2026-08-2`.*

In 12.1, `pnpm view --json` and its aliases `info`, `show`, and `v` emit errors as JSON on stdout.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.13.0, `pnpm profile` views and updates registry account settings, and `pnpm token` lists, creates, and revokes registry authentication tokens.

## pnpr routing, credentials, capabilities, and endpoints

*Source batch: `11.6-11.9`.*

pnpr now serves resolution at `POST /-/pnpr/v0/resolve` and lockfile verification at `POST /-/pnpr/v0/verify-lockfile`. Update clients using the old `/v1/resolve` and `/v1/verify-lockfile` paths.

*Source batch: `11.10-11.17`.*

For dependency resolution through pnpr, the only credentials pnpm sends to the server are in the caller's `Authorization` header. Configure upstream private-registry credentials on the pnpr server.

*Source batch: `2026-09`.*

Upgrade the client and server together for the 11.23 resolve and verify-lockfile request format. The server receives scoped routes and tarball layouts from the client, checks its allowlist when it reaches an origin, and uses the client's `resolutionMode`, `autoInstallPeers`, `dedupePeers`, and `excludeLinksFromLockfile` for resolution.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, recursive batch publish sends `PUT /-/pnpr/v0/publish` and registry revision requests use `<registry>/<name>@<version>+r<revision>`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

With 12.20.0 and 11.28.12, use pnpr 0.1.0-alpha.20 or newer for remote resolution and shared build caches, and for release notes in 12.20.0. Installs require the server to confirm the requested resolution and verification policies through the capabilities advertised under `pnpr.protocols`.

## Registry artifact revisions and version-specific removal

*Source batch: `2026-08-2`.*

pnpm 11.25 accepts `<version>+rN` to select an explicit registry artifact revision, for example `pnpm add native-addon@1.2.3+r2`. With a configured pnpr server, `pnpm update --patches` refreshes revision artifacts while retaining locked package versions. Registry-backed lockfile policy checks recognize historical revisions.

*Source batch: `github-releases`.*

pnpr can proxy immutable upstream revision tarballs and preserve upstream revision history with pnpm 11.25. Replacement tarballs use non-redirecting, integrity-addressed URLs, standard integrity values, and explicit revision fields with canonical safe-integer revision numbers.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `pnpm update --patches` is removed. Registry metadata selecting a revision, a `+rN` version specifier, or a `revision` field in the lockfile now triggers `ERR_PNPM_REGISTRY_REVISIONS_UNSUPPORTED`.

## Global installations, groups, paths, and updates

*Source batch: `11.0.0`.*

`pnpm add -g` and `pnx` now use the global virtual store, with a separate manifest, modules directory, and lockfile for each install under `{pnpmHomeDir}/global/v11/{hash}/`. `pnpm remove -g <pkg>` removes the entire group containing that package, `pnpm update -g [pkg]` reinstalls into a new directory, and bare `pnpm install -g` has been removed.

*Source batch: `11.1-11.3`.*

`pnpm add -g foo bar` now installs two independent globals. Use `pnpm add -g foo,bar` to share dependencies and remove both packages as one group.

*Source batch: `2026-08`.*

Run `pnpm update --global --interactive` to choose which installed global groups to update.

*Source batch: `2026-08`.*

`pnpm add -g` and `pnpm update -g` keep the existing command available on `PATH` until the replacement is ready. A failed install leaves the previous version active.

*Source batch: `2026-08-2`.*

`pnpm update -g --latest` keeps an installed version if the `latest` tag points to an older release. Update pnpm itself with `pnpm self-update`.

*Source batch: `2026-08`.*

`pnpm root -g` and `pnpm bin -g` send warnings to stderr so scripts can capture the path on stdout. pnpm 12 supports both `pnpm root -g` and `pnpm prefix -g`.

*Source batch: `2026-09`.*

In 12.2, set `globalDir` and `globalBinDir` in global `config.yaml` or use `PNPM_CONFIG_GLOBAL_DIR` and `PNPM_CONFIG_GLOBAL_BIN_DIR`. A leading `~/` is expanded.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm add -g` shares dependency copies through the global virtual store by default. Set `virtualStoreType: project` for a separate virtual store per global install. Global commands reject explicit `--virtual-store-dir`, `--hoist-pattern`, `--link-workspace-packages`, `--shared-workspace-lockfile`, and `--config.lockfile-dir` options.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 11.28.10 and 12.17.0, rerun `pnpm add --global <pkg>` to repair an existing global command that fails to load a dependency hoisted for its package.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, run `pnpm update --global` to reinstall packages from pnpm 10's `<global-dir>/5` layout and relink their commands in the pnpm home `bin` directory. Once all packages are migrated, pnpm removes the old directory and old command links.

## Global package settings and sudo

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, put global-package-only settings under `globalPackagesConfig` in global `config.yaml`, for example `globalPackagesConfig.trustPolicyExclude`. `pnpm approve-builds -g` and `pnpm add -g --allow-build` save decisions under `globalPackagesConfig.permissions`, and the next approval migrates build settings from the global packages directory's `pnpm-workspace.yaml`, which still works with a deprecation warning.

*Source batch: `2026-08`.*

Running `pnpm setup`, `pnpm self-update`, or a command that modifies global packages through `sudo` warns that it uses root's pnpm state. pnpm 12 rejects these invocations with `ERR_PNPM_SUDO_NOT_SUPPORTED`.

## Packing workspaces, specifiers, and archives

*Source batch: `2025-05-06`.*

In pnpm 10.11, run `pnpm -r pack` to pack all packages in the workspace.

*Source batch: `2025-09`.*

pnpm 10.16 accepts `.tar.gz` archives directly, for example `pnpm publish ./package.tar.gz`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, `pnpm pack --json` emits JSON for failures as well as successes. Lifecycle script output can precede the final JSON output.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm pack foo@1.0.0` packs a registry package and checks its download against registry integrity metadata. You can also pack a Git repository such as `github:user/repo`, a tarball URL, a local directory, or a local archive.

## Manifest publishing transformations

*Source batch: `2025-11`.*

In pnpm 10.22, `publishConfig.engines` replaces the published manifest's `engines` field. This lets a project use stricter engine requirements during development than it publishes for consumers.

```json
{
  "engines": { "node": ">=24" },
  "publishConfig": {
    "engines": { "node": ">=22" }
  }
}
```

*Source batch: `11.1-11.3`.*

Pass `--skip-manifest-obfuscation` to `pnpm pack` or `pnpm publish` to keep the original `packageManager` field and publish lifecycle scripts. Packing strips the `pnpm` field even with this option enabled.

*Source batch: `release-blog`.*

By pnpm 11.19, `publishConfig.name` in `package.json` sets the name used when publishing a package with a different local `name`.

```json
{
  "name": "internal-widget",
  "publishConfig": {
    "name": "@acme/widget"
  }
}
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, a scoped package can set its publish registry with `publishConfig["@scope:registry"]`. This takes precedence over both the scoped `.npmrc` route and `publishConfig.registry`.

```json
{
  "name": "@acme/widget",
  "publishConfig": {
    "@acme:registry": "https://registry.example.com/"
  }
}
```

## Package files, bundles, symlinks, and readmes

*Source batch: `github-releases`.*

In 12.1, `pnpm pack` applies the manifest's `files` allowlist to root-level changelog, history, and notice files. List those files if they need to ship in the tarball.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm pack` and `pnpm publish` include bundled dependencies with the isolated linker, including workspace bundles and their dependencies. Bundles are also included when `publishConfig.directory` points at a build directory.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, pack, deploy, and local directory installs preserve symlinks whose targets are included in the package. `pnpm pack` excludes links that point outside it.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, `pnpm publish` includes extensionless `README` files and Markdown variants such as `readme.markdown` in registry metadata.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, `pnpm pack` and `pnpm publish` honor ignore-file negations such as `!lib/**` even after `*`, and among readme and license names, only root `README`, `LICENSE`, `LICENCE`, and `COPYING` basenames with optional extensions bypass `files` and `.npmignore`. From 12.11.1, `.npmignore` and `.gitignore` ship only when explicitly named in `files`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.13.0, `pnpm pack` and `pnpm publish` with `"files": []` include only `package.json`, the README, the license, and files named by `main` and `bin`. In 12.14.0, packing includes a gitignored directory targeted by `main`, `browser`, or `bin`, and a `files` allowlist honors ignore files inside subdirectories while skipping the package-root and workspace ignore files.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.1, explicit paths in `files` take precedence over glob and directory rules, so `["!dist/index.js", "dist/**"]` excludes `dist/index.js`. In 12.16.0, pack and publish retain `pnpm.config` in the published manifest and include its target file. In 11.28.10 they also include the target of a string `bin` field regardless of `files` or `.npmignore`.

## Publishing authentication, provenance, and OIDC

*Source batch: `11.0.0`.*

Supply an OTP to `pnpm publish` with `PNPM_CONFIG_OTP` in place of `NPM_CONFIG_OTP`. pnpm prompts interactively if the registry requires an OTP and none was supplied.

*Source batch: `11.4-11.5`.*

When npmjs.org challenges `pnpm dist-tag add` or `pnpm dist-tag rm` for an OTP, pnpm opens the browser for two-factor authentication and retries after approval. `--otp=<code>` still supplies the code directly.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26, `pnpm unpublish` handles registry two-factor challenges through web authentication or a one-time password prompt.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.1, `pnpm dist-tag add`, `rm`, and `ls` support OIDC in CI. Enable **Allow npm dist-tag** in the package's trusted publishing settings to use them without a stored token.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.1, `pnpm publish` uses `NPM_ID_TOKEN` only if its `aud` claim matches the selected registry, such as `npm:registry.npmjs.org`. A mismatch warns and falls back to configured credentials.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, `pnpm publish --no-provenance` and `--provenance=false` disable provenance even with trusted publishing, allowing publication from a self-hosted runner. Set `provenance: false` in `pnpm-workspace.yaml` for the same behavior on each publish.

## Recursive, atomic, and staged publication

*Source batch: `2025-12`.*

In pnpm 10.25, `pnpm publish -r --force` attempts publication even when a package version already exists in the registry.

*Source batch: `11.1-11.3`.*

`pnpm stage publish` creates a staged version that becomes available to ordinary installs after approval with `pnpm stage approve`. The other `pnpm stage` subcommands are `list`, `view`, `download`, and `reject`.

*Source batch: `11.6-11.9`.*

`pnpm publish --recursive --batch` publishes all selected packages in one all-or-nothing request. The registry must implement `PUT /-/pnpm/v1/publish`, or pnpm reports `ERR_PNPM_BATCH_PUBLISH_UNSUPPORTED`.

*Source batch: `2026-08-2`.*

In 11.25, run `pnpm stage approve` with no IDs for interactive selection, or pass several IDs as in `pnpm stage approve id1 id2`. pnpm reuses the one-time password while the registry accepts it, approves workspace dependencies first, and skips selected packages whose prerequisites failed approval.

*Source batch: `release-blog`.*

In pnpm 11.24, `pnpm publish --recursive --batch` groups packages by their target registry. A credential mismatch is caught before any group is published.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `--publish-wait-timeout` makes `pnpm publish` wait for the registry to serve published versions and tarballs, failing on timeout and confirming availability before publishing any dependents in a recursive run. Set `publishWaitTimeout` in `pnpm-workspace.yaml` for a default in milliseconds, with `0` disabling the check.

```sh
pnpm publish -r --publish-wait-timeout 60000
```

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm publish` resolves `workspace:` dependencies from workspace manifests if `node_modules` is absent.

## Platform variant archives, upload jobs, and retries

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `publishConfig.variants` defines separate archives for a package version on registries with `serverType: pnpr`. `pnpm pack` writes `<name>-<version>~<tag>.tgz` for platform variants, `pnpm pack --variant linux-x64-manylinux_2_28` selects one target, and `pnpm pack --json` reports each archive's `integrity` and `size`. To publish to another registry, pass `pnpm publish --no-variants` to publish only the `any` archive.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, run `pnpm publish --upload-variant <target>` in each build job to stage an archive and get `<target>=<integrity>`, then pass those pairs with `pnpm publish --variant-integrity <target>=<integrity>`. Recursive publishing takes `<name>~<target>=<integrity>`, and a batch that references more than 256 archives with variants on one registry fails with `ERR_PNPM_BATCH_PUBLISH_TOO_MANY_ARCHIVES`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `pnpm publish --provenance` signs one statement covering every archive of a variant release. Retrying a published version succeeds if the archives, dist-tag, and provenance when signing again match, and differences raise `ERR_PNPM_PUBLISHED_RELEASE_DIFFERS`.

## Publishing branch, release notes, and hook control

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, `pnpm publish` reads `publishBranch` from `pnpm-workspace.yaml` or `PNPM_CONFIG_PUBLISH_BRANCH`. `--publish-branch` overrides the setting.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `pnpm publish` sends notes for the published version from `CHANGELOG.md` or from change intents composed by `pnpm version -r`. Use `--release-notes <file>` or `--no-release-notes` on publish, `--publication-name` with `--batch`, or `pnpm version -r --release-notes <file>` to prepend a release summary. Read the notes with `pnpm view <pkg>@<version> releaseNotes`, `pnpm outdated --notes`, or `pnpm update --interactive`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13, `pnpm pack --ignore-pnpmfile --ignore-scripts` skips the project's pnpmfile and lifecycle scripts. `pnpm publish` also accepts `--ignore-pnpmfile`.
