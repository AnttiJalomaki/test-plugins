# Registries, Publishing, and Supply Chain

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Registry routing and dependency sources

### Scoped registries on the command line (2025-02)

Supply a scoped registry for one invocation with the direct `--@scope:registry` option.

```sh
pnpm --@scope:registry=https://scope.example.com/npm add @scope/pkg
```

### Install and publish JSR dependencies (2025-04)

`pnpm add jsr:<name>` accepts an optional `@<range>` and uses `https://npm.jsr.io/` when `@jsr:registry` is unset. For `@foo/bar` at range `^0.1.2`, pnpm records `jsr:^0.1.2` in `package.json` and rewrites it to the npm-compatible alias `npm:@jsr/foo__bar@^0.1.2` on publish.

```sh
pnpm add jsr:@foo/bar
pnpm add jsr:@foo/bar@^0.1.2
```

### Registry mappings in YAML (11.0.0)

Use `registries` in `pnpm-workspace.yaml` to configure the default and scoped registries.

```yaml
registries:
  default: https://registry.npmjs.org/
  "@my-org": https://private.example.com/
```

### Install from named registries (11.1-11.3)

The built-in `gh:` prefix selects the GitHub Packages npm registry. Define more aliases or override `gh` under `namedRegistries` in `pnpm-workspace.yaml`. pnpm uses the matching per-URL credentials from `.npmrc`.

```yaml
namedRegistries:
  work: https://npm.work.example.com/
```

```sh
pnpm add gh:@acme/private
pnpm add 'work:@corp/lib@^2.0.0'
```

### Configure registries globally (11.10-11.17)

The global `config.yaml` now accepts `registries` for default and scoped registry URLs and `namedRegistries` for aliases.

### HTTPS is the default transport for Git dependencies (2026-08)

Use an explicit SSH specifier such as `git+ssh://git@github.com/owner/repo.git` to record SSH in the lockfile. Shorthand and HTTPS-style specifiers resolve over HTTPS, and private repositories require Git credentials configured before resolution because pnpm fails fast on authentication errors.

For a shorthand dependency locked to SSH before 11.21, `pnpm update <package>` can re-record the resolution over HTTPS.

### Registry settings keyed by URL (2026-09)

In 11.23, a `registries` entry can declare its scopes, bare-specifier prefix, and tarball layout together. Use `'@'` in `scopes` for the default registry and a prefix such as `work` to resolve specifiers like `work:^1.0.0`.

```yaml
registries:
  https://npm.example.com/artifactory/api/npm/npm-virtual/:
    scopes: ['@acme']
    prefix: work
    serverType: artifactory
```

Set `serverType` in `pnpm-workspace.yaml` so pnpm can reconstruct omitted lockfile tarball URLs for `artifactory` or `npm`-compatible mirrors. An entry can also set `supportsTimeField: true` when its abbreviated metadata includes publish times, overriding `registrySupportsTimeField` for that registry. Older scope-to-URL maps still work, and the deprecated `namedRegistries` supplies prefixes missing from `registries`. Use `pnpm config get registries` to see the merged routes.

### Hosted Git dependencies use canonical HTTPS (2026-09)

In pnpm 12, a recognized hosted repository resolves to its canonical HTTPS URL even when the specifier uses SSH. pnpm uses a host archive when anonymously accessible and otherwise clones the repository. URLs for unknown hosts and URLs with embedded credentials retain their specified transport.

Configure Git URL rewriting on machines that need SSH for private repositories.

```sh
git config --global url."git@github.com:".insteadOf https://github.com/
```

### Lockfile entries for named registries (release-blog)

pnpm 11.20 records packages resolved from named registries under registry-qualified keys in `pnpm-lock.yaml`. This keeps resolutions separate when two registries supply the same package name and version.

### Select the public npm registry explicitly (release-blog)

In pnpm 11.20, use the built-in `npmjs:` prefix to resolve a dependency from the public npm registry even if the project's default registry points elsewhere.

```json
{
  "dependencies": {
    "picocolors": "npmjs:^1.1.1"
  }
}
```

### Add a dependency by Package URL (2026-09-pnpm-release-notes-1)

In 12.5, `pnpm add` accepts Package URLs and saves the dependency to the ecosystem's manifest. The `pkg` prefix is reserved case-insensitively and is unavailable for named registries.

```sh
pnpm add pkg:npm/express@4.18.2
pnpm add pkg:cargo/serde@1.0.188
pnpm add pkg:pypi/requests@2.31.0
```

### Registry ecosystems and Python package routing (2026-09-pnpm-release-notes-1)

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

### Bzip2 dependency archives (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm add` and `pnpm install` accept bzip2-compressed tarballs.

### Submodules of Git dependencies (2026-09-pnpm-release-notes-2)

In 11.28, installing a Git dependency also fetches its committed Git submodules.

### Override a scoped registry for registry commands (2026-10-pnpm-release-notes-1)

In 12.11.0, `--registry` takes precedence over scope routing for commands including `view`, `access`, `dist-tag`, `stage`, and `unpublish`. Commands such as `whoami`, `bugs`, `docs`, and `repo` also honor an explicit registry.

### Named registry lockfile identity (2026-10-pnpm-release-notes-2)

In 11.28.9, a plain range and a prefixed specifier that resolve the same package and version from the same registry share the lockfile key `<name>@<prefix>:<version>` when that registry has a prefix. When several prefixes name one registry, pnpm uses the lexicographically first one, and a regular install may rewrite existing keys.

### Re-resolve packages after rerouting a scope (2026-10-pnpm-release-notes-2)

In 11.28.9, a regular install re-resolves packages after a scope moves to another registry in `registries` if local workspace state records the old route. Frozen installs and fresh clones without that state use the recorded lockfile, and changing the default registry keeps the existing resolutions.

### Tarball URLs for pnpr registries (2026-10-pnpm-release-notes-2)

In 11.28.9, set `serverType: pnpr` on a `registries` entry to let pnpm omit that registry's tarball URLs from `pnpm-lock.yaml`.

### Use double-colon separators in Git specifiers (2026-11-pnpm-release-notes-1)

In 12.20.0 and 11.28.12, Git dependencies accept npm's `::` between fragment parameters, as in `github:owner/repo#v1.0.0::path:packages/foo`.

### Keep default-registry lockfile keys unqualified (2026-11-pnpm-release-notes-1)

In 12.18.0 and 11.28.11, a named prefix that points to the default `registry` shares the plain lockfile key with unprefixed requests. A regular install rewrites previously qualified keys for that registry.

## Credentials, login, and authentication

### Literal token helper values (2025-12)

In pnpm 10.27, an environment variable reference in `tokenHelper` or `<url>:tokenHelper` causes a configuration error. Use a literal helper path.

### Publication one-time passwords (11.0.0)

Supply an OTP to `pnpm publish` with `PNPM_CONFIG_OTP` in place of `NPM_CONFIG_OTP`. pnpm prompts interactively if the registry requires an OTP and none was supplied.

### Log in to a scoped registry (11.1-11.3)

`pnpm login --scope acme` normalizes the scope to `@acme` and saves its registry mapping alongside the token in the pnpm auth file. Both `pnpm login` and `pnpm logout` honor `registries.default` from `pnpm-workspace.yaml`.

### Unscoped credentials bind to the registry in their config source (10.34.0)

pnpm binds unscoped `_authToken`, `_auth`, `username`/`_password`, `tokenHelper`, and inline `cert`/`key` to the registry declared in the same config source when it loads that source. Later registry overrides leave those settings bound to the original URL, and the deprecation warning names the source and URL.

### Browser-based 2FA for distribution tags (11.4-11.5)

When npmjs.org challenges `pnpm dist-tag add` or `pnpm dist-tag rm` for an OTP, pnpm opens the browser for two-factor authentication and retries after approval. `--otp=<code>` still supplies the code directly.

### URL-scoped registry credentials from the environment (11.6-11.9)

Use `pnpm_config_//…` or `npm_config_//…` to supply credentials without an `.npmrc`, including when replacing auth placeholders in a project `.npmrc`, which pnpm stopped expanding in 11.5.3. Use `env` in shell commands because these keys contain characters that shell assignments reject. The encoded URL binds the credential to that registry, CLI options override these variables, and `pnpm_config_` wins over `npm_config_` for the same key.

```sh
env "pnpm_config_//registry.npmjs.org/:_authToken=$NPM_TOKEN" pnpm install
```

### Use separate scope tokens on a shared registry (11.6-11.9)

Put the package scope between the registry URL and `_authToken` in the auth key. pnpm uses the matching token for installs and publishes, falls back to the registry-wide token for other scopes, and writes the scope-specific key on `pnpm login --registry=https://registry.example.com/ --scope=@team-a`.

```ini
@team-a:registry=https://registry.example.com/
@team-b:registry=https://registry.example.com/
//registry.example.com/:@team-a:_authToken=TEAM_A_TOKEN
//registry.example.com/:@team-b:_authToken=TEAM_B_TOKEN
//registry.example.com/:_authToken=FALLBACK_TOKEN
```

### Structured registry credentials for CI (11.10-11.17)

pnpm reads `_auth` only from the global `config.yaml` or the `pnpm_config__auth` environment variable, which takes JSON. Key the mapping by registry URL, then use `@` for registry-wide credentials or a scope such as `@org` for scope-specific credentials.

```sh
export pnpm_config__auth='{"https://registry.npmjs.org":{"@":{"authToken":"ci-token"},"@org":{"authToken":"org-token"}}}'
```

### Web authentication in non-interactive clients (11.10-11.17)

When a registry requires an OTP in a non-interactive terminal, the JSON error output exposes the web authentication `authUrl` and `doneUrl`.

### Registry login scope and credential storage (2026-08-2; 2026-10-pnpm-release-notes-3)

**2026-08-2:**

pnpm ignores a `scope` in `pnpm-workspace.yaml` and warns. Set the login scope with `pnpm login --scope acme`, `PNPM_CONFIG_SCOPE`, or global configuration.

In 12.1, `pnpm login` and `pnpm adduser` save tokens under `_auth` in global `config.yaml` and record scoped routes under `registries`. Existing `auth.ini` tokens still work, and `pnpm logout` removes credentials from both locations. Explicit `registry` or `registries` settings take precedence over routes inferred from stored global credentials. The `pnpm_config__auth` environment variable can still override repository routing.

**2026-10-pnpm-release-notes-3:**

In 12.16.0, `pnpm login` writes the token to `auth.ini` in the pnpm configuration directory and removes any earlier token for the same registry or scope from global `config.yaml`'s `_auth`. An unscoped login leaves the default registry as configured, and `--scope` still adds a route under global `registries`.

### Quoted registry tokens in .npmrc (github-releases)

pnpm 12.3 strips surrounding quotes from `.npmrc` values, including tokens expanded from the environment.

```ini
//registry.example.com/:_authToken="${TOKEN}"
```

### Two-factor authentication for unpublishing (2026-09-pnpm-release-notes-1)

In 11.26, `pnpm unpublish` handles registry two-factor challenges through web authentication or a one-time password prompt.

### Optional environment values in .npmrc (2026-09-pnpm-release-notes-2)

In 11.28, `${VAR?}` in `.npmrc` expands to the environment value or silently to an empty string when the variable is unset.

### Environment variables in structured registry tokens (2026-09-pnpm-release-notes-3)

In 12.7.0, a registry's `authToken` under `_auth` can use an environment placeholder such as `${NPM_TOKEN}` in global `config.yaml` or `pnpm_config__auth`.

### Credentials for HTTP tarball downloads (2026-11-pnpm-release-notes-2)

In 12.24.0, tarball downloads can send credentials over HTTP when the user's global settings explicitly declare the HTTP registry URL.

## Network, TLS, and download settings

### Slow-network warning thresholds (2025-10)

In pnpm 10.18, `fetchWarnTimeoutMs` sets the request duration threshold in milliseconds, and `fetchMinSpeedKiBps` sets the minimum transfer speed in KiB/s. pnpm can warn about slow metadata fetches and tarball downloads.

```yaml
fetchWarnTimeoutMs: 10000
fetchMinSpeedKiBps: 100
```

### Network concurrency defaults (2025-11; 11.6-11.9)

**2025-11:**

In pnpm 10.24, the default network concurrency is three times the number of pnpm workers, with a minimum of 16 and a maximum of 64.

**11.6-11.9:**

The default is now three times the CPU core count, with a minimum of 64 and a maximum of 96. Set `networkConcurrency` to cap requests at a different value.

### Inline certificates for individual registries (2025-12)

In pnpm 10.25, `.npmrc` accepts inline `cert`, `ca`, and `key` values scoped to a registry URL. For example, the registry-specific CA entry takes the form `//registry.example.com/:ca=-----BEGIN CERTIFICATE-----...`.

### Resolve relative CA paths from their config file (11.1-11.3)

A relative `cafile` path resolves from the directory of the `.npmrc` that defines it, including when you invoke `pnpm --dir <project> install` from elsewhere.

### Project proxy settings use literal values (11.10-11.17)

pnpm leaves `${...}` placeholders literal in project `pnpm-workspace.yaml` settings `httpProxy`, `httpsProxy`, `noProxy`, `proxy`, and `noproxy`.

### Authenticated Node.js mirrors (2026-09)

Requests to `nodeDownloadMirrors` can use URL-scoped registry credentials, including bearer tokens, basic authentication, and `tokenHelper`.

### Registry DNS on Linux (github-releases)

pnpm 12.3 uses the system resolver for registry hostnames on Linux. It honors the system's nameserver configuration when `/etc/resolv.conf` includes options such as `no_tld_query`.

### Redaction in download errors (github-releases)

In 12.3, fetch and tarball errors redact inline URL credentials and strip query strings and fragments, including those on signed download URLs.

### Empty proxy settings (release-blog)

As of pnpm 11.20, an empty proxy setting no longer causes `pnpm install` to fail.

### Download timeout measures inactivity (2026-09-pnpm-release-notes-1)

In 12.4, `fetch-timeout` limits how long a request can go without progress, allowing a slow download to continue while data arrives.

### Literal workspace user agents (2026-09-pnpm-release-notes-3)

In 12.7.0, set `userAgent` in `pnpm-workspace.yaml` to a literal value. pnpm ignores a workspace `userAgent` containing an environment-variable placeholder.

### Extra CA certificates on minimal Linux systems (2026-09-pnpm-release-notes-4)

In 12.8.2, `NODE_EXTRA_CA_CERTS` extends the bundled CA roots on Linux systems without system CA certificates. This allows installs to use the extra CA on minimal images that previously failed with `UnknownIssuer`.

### Configure strict SSL and the local network address (2026-10-pnpm-release-notes-3)

In 12.16.0, `strictSsl` and `localAddress` also work in workspace YAML for network requests, including downloads of pinned pnpm versions. In 12.17.0, pass `--strict-ssl` or `--local-address <ip>` directly.

### Require literal repository registry URLs (2026-11-pnpm-release-notes-1)

In 12.19.0 and 11.28.12, a registry URL containing `${VAR}` in `pnpm-workspace.yaml` or the project `.npmrc` fails the command. In workspace YAML, placeholders in proxy, `pnprServer`, or `userAgent` settings are skipped with a warning.

### Use multiple certificate authorities from .npmrc (2026-11-pnpm-release-notes-2)

In 12.25.0, install requests trust CAs from `ca[]=` entries in `.npmrc`. `pnpm config get ca` and `pnpm config list` report every CA from `ca=` and `ca[]=` as a JSON array when multiple are set and as a string when one is set.

## Minimum release age and trust policy

### Set a minimum release age for dependencies (2025-09)

In pnpm 10.16, `minimumReleaseAge` sets how many minutes must pass after a version is published before pnpm can install it, and `minimumReleaseAgeExclude` exempts named packages. From pnpm 10.17, that list also accepts patterns such as `@eslint/*`.

```yaml
minimumReleaseAge: 1440
minimumReleaseAgeExclude:
  - webpack
  - "@eslint/*"
```

### Release-age checks for exact versions and dist-tags (2025-09)

In pnpm 10.17, `minimumReleaseAge` also applies to exact-version requests resolved from cached registry metadata. If a dist-tag points to a stable version that is too recent, pnpm limits fallback candidates to older stable versions.

### Release-age filtering in outdated reports (2025-10)

In pnpm 10.18, `pnpm outdated` respects `minimumReleaseAge` when reporting available versions.

### Version-specific release-age exceptions (2025-10)

In pnpm 10.19, `minimumReleaseAgeExclude` can exempt individual versions from the configured waiting period. Use `name@version` for a single exact version or `||` for multiple exact versions of the same package.

```yaml
minimumReleaseAge: 1440
minimumReleaseAgeExclude:
  - nx@21.6.5
  - webpack@4.47.0 || 5.102.1
```

### Release-age fallback across major versions (2025-10)

In pnpm 10.20, if the `latest` version is too recent under `minimumReleaseAge`, pnpm selects the highest version old enough to qualify, even if it is in a different major series.

### Reject package trust downgrades (2025-11)

In pnpm 10.21, set `trustPolicy: no-downgrade` in `pnpm-workspace.yaml` to reject versions with weaker trust evidence than previous releases. For example, a package that used a trusted publisher and now only has provenance fails this check.

From pnpm 10.23, a trust-policy failure on an optional dependency fails the whole installation. From pnpm 10.24, the policy ignores trust evidence from prereleases when checking a stable release.

### Exempt packages from the trust policy (2025-11)

In pnpm 10.22, `trustPolicyExclude` in `pnpm-workspace.yaml` accepts package names or version-qualified entries. Use `||` between versions to exempt several versions of the same package.

```yaml
trustPolicy: no-downgrade
trustPolicyExclude:
  - chokidar@4.0.3
  - webpack@4.47.0 || 5.102.1
```

### Missing timestamps for trust-policy exclusions (2025-12)

In pnpm 10.25, packages excluded from trust-policy checks can omit the registry metadata `time` field without triggering `ERR_PNPM_MISSING_TIME`.

### Restrict exotic sources to direct dependencies (2025-12)

In pnpm 10.26, set `blockExoticSubdeps: true` in `pnpm-workspace.yaml` to block Git URLs and direct HTTPS tarballs in transitive dependencies. Direct dependencies can still use those sources.

### Skip trust-policy checks by release age (2025-12)

In pnpm 10.27, `trustPolicyIgnoreAfter` exempts package versions from trust-policy checks once the time since publication exceeds the configured threshold.

### Release-age exceptions in pnpm dlx (2026-01-02)

From pnpm 10.29, `pnpm dlx` honors `minimumReleaseAgeExclude` when applying the minimum release age.

### Trust an existing lockfile (11.1-11.3)

Set `trustLockfile: true` in `pnpm-workspace.yaml` to skip rechecking entries in the loaded lockfile against `minimumReleaseAge` and `trustPolicy: 'no-downgrade'`. The default is `false`.

```yaml
trustLockfile: true
```

### Release age checks refresh abbreviated cached metadata (10.34.0)

With `minimumReleaseAge` enabled, cached metadata missing per-version timestamps now triggers a fetch for full registry metadata, even in strict mode. pnpm saves the full response in its on-disk cache.

### Trusted-publisher evidence requires provenance (11.4-11.5)

Under `trustPolicy: no-downgrade`, trusted-publisher metadata qualifies for the trusted-publisher trust level only when provenance is also present.

### Staged releases get the highest trust rank (11.4-11.5)

A registry version with an `approver` field is treated as a staged publish and ranks above trusted-publisher and provenance evidence in trust downgrade checks.

### Combine exact-version policy exclusions (11.6-11.9)

Multiple exact-version entries for one package in `minimumReleaseAgeExclude` or `trustPolicyExclude` now work like a single `||` entry. `pnpm audit --fix` merges existing per-version `minimumReleaseAgeExclude` entries and writes one combined entry per package.

### Prune release-age exemptions (2026-08)

Enable `minimumReleaseAgeExcludePrune` in `pnpm-workspace.yaml` so `pnpm add`, `pnpm update`, and `pnpm remove` drop package and exact-version exemptions missing from the freshly written lockfile. Cleanup requires a shared workspace lockfile and preserves name patterns such as `@scope/*`.

```yaml
minimumReleaseAgeExcludePrune: true
```

### Release age respects the resolution mode (2026-08)

With `minimumReleaseAge` active, `resolutionMode: lowest-direct` and `resolutionMode: time-based` select the lowest eligible version that satisfies a direct dependency's range.

### Release-age fallback for custom tags (2026-08)

If a custom dist-tag points to a version blocked by `minimumReleaseAge`, pnpm caps fallback candidates at the version the registry assigned to that tag.

### Offline lockfile verification (2026-08)

`pnpm install --offline` uses cached registry metadata to verify the lockfile against configured policies. Missing metadata produces `ERR_PNPM_NO_OFFLINE_META`.

### Missing release timestamps (2026-09)

`minimumReleaseAgeIgnoreMissingTime` also allows `trustPolicy: no-downgrade` to skip its check with a warning on registries that lack per-version publish times. A locked version missing from a registry's dated version list still fails release-age verification.

### Strict release age for explicit cutoffs (2026-09)

In 12.3, setting `minimumReleaseAge` explicitly through a config file, environment variable, or CLI flag makes `minimumReleaseAgeStrict` default to `true`. The built-in 1440-minute cutoff uses non-strict mode.

### Trust flags for remove and update (2026-09)

In 12.3, `pnpm remove` and `pnpm update` accept `--trust-lockfile`, `--no-trust-lockfile`, `--trust-policy`, `--trust-policy-exclude`, and `--trust-policy-ignore-after`. `pnpm remove` verifies the lockfile against the active policies, and `--trust-lockfile` skips verification for every entry.

### Global release-age exceptions (github-releases)

From 12.2, `pnpm install` keeps global `minimumReleaseAgeExclude` entries out of the project's `pnpm-workspace.yaml`.

### Prune trust-policy exemptions (2026-09-pnpm-release-notes-1)

In 12.4, enable `trustPolicyExcludePrune: true` in `pnpm-workspace.yaml` to drop package and version exemptions absent from the updated shared lockfile during `add`, `update`, or `remove`. Wildcard package entries are retained, and from 12.4.1 `install` and `dedupe` also run the enabled trust-policy and release-age exemption cleanups.

### Prefer versions that satisfy trust policy (2026-09-pnpm-release-notes-2)

In 11.28, with `trustPolicy: no-downgrade`, dependency resolution and `pnpm self-update` choose the newest matching version that passes the trust check. An exact request for a version that downgrades trust still fails.

### Release-age policy for GitHub Actions (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm outdated` and `pnpm update` apply `minimumReleaseAge` to GitHub Actions. Use action names such as `actions/checkout` in `minimumReleaseAgeExclude`.

### Prune policy exceptions with separate lockfiles (2026-09-pnpm-release-notes-2)

In 11.28, `minimumReleaseAgeExcludePrune` and `trustPolicyExcludePrune` work with `sharedWorkspaceLockfile: false`. Once all projects have been installed, an entry is dropped only when it is absent from every project lockfile, and the same rule applies to undecided `allowBuilds` entries.

### Store package-manager release-age approvals with the project (2026-09-pnpm-release-notes-3)

In 12.7.0, approving the release age of a project-pinned pnpm version during a version switch adds it to `minimumReleaseAgeExclude` in the project's `pnpm-workspace.yaml`, creating the file if needed. Global commands skip these project writes.

### Release-age filtering with time-based resolution (2026-09-pnpm-release-notes-3)

In 11.28.1, if `resolutionMode: time-based` finds no transitive version before its cutoff, it selects the lowest matching version allowed by `minimumReleaseAge`. The time-based cutoff alone no longer triggers a release-age error or an exemption.

### Same-major prereleases as release-age fallbacks (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, when `minimumReleaseAge` blocks the version tagged `latest`, pnpm prefers an eligible stable release of that major, then an eligible prerelease of that major, then an older stable major. If `1.0.0` is too new, an eligible `1.0.0-beta.4` takes precedence over `0.0.1`.

### Trust policy for project-pinned pnpm (2026-10-pnpm-release-notes-2)

In 11.28.7, `trustPolicy` checks the version pinned in `packageManager` or `devEngines.packageManager`. A trust downgrade rejects the command before pnpm switches versions or records the pin in the lockfile.

### Pruning policy exemptions for config dependencies (2026-10-pnpm-release-notes-2)

In 11.28.7, `minimumReleaseAgeExcludePrune` and `trustPolicyExcludePrune` retain entries used by resolved config dependencies and their transitive dependencies.

### Release age on pnpr registries (2026-11-pnpm-release-notes-1)

In 12.18.0, a registry declared with `serverType: pnpr` rejects a `minimumReleaseAge` longer than 30 days with `ERR_PNPM_UNSUPPORTED_MINIMUM_RELEASE_AGE`.

### Registry changes trigger lockfile verification (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, changing the default or a scoped registry makes install recheck locked resolutions against release-age and trust policy. With a pnpr registry in 12.22.0, verification also checks locked revisions when no cached result applies.

## Archive integrity and input validation

### Integrity hashes for HTTP tarballs (2025-12)

In pnpm 10.26, pnpm hashes HTTP tarball dependencies when it fetches them and records their integrity in `pnpm-lock.yaml`. Subsequent installs can detect if the archive served at the same URL has changed.

### Tarball integrity mismatches fail by default (10.34.0)

A tarball integrity mismatch against `pnpm-lock.yaml` now stops even a non-frozen install with `ERR_PNPM_TARBALL_INTEGRITY`, and the check also applies to `--force`, `--fix-lockfile`, and `pnpm update`. Use the following command to refresh locked integrity values from the registry, with a warning when pnpm accepts a mismatch.

```sh
pnpm install --update-checksums
```

### Git resolutions require full commit SHAs (10.34.0)

The `commit` field of a Git resolution must be a 40-character hexadecimal SHA. pnpm rejects other values before invoking Git.

### Dependency aliases cannot traverse directories (10.34.0)

pnpm rejects aliases containing path-traversal segments when reading package manifests or linking dependencies into `node_modules`.

### Tarball resolutions require an integrity hash (11.4-11.5)

When reading `pnpm-lock.yaml`, pnpm rejects tarball resolutions without `integrity` with `ERR_PNPM_MISSING_TARBALL_INTEGRITY`. Exemptions cover `file:` tarballs and Git-hosted tarballs identified by `gitHosted: true` or by a URL on `codeload.github.com`, `bitbucket.org`, or `gitlab.com`.

### Reject reserved aliases and malformed config dependencies in lockfiles (11.6-11.9)

pnpm rejects reserved aliases such as `.bin`, `.pnpm`, and `node_modules` in lockfile importers and snapshots before fetching, regardless of the linker or supply-chain policy settings. Config dependencies in the environment lockfile must use valid npm package names and exact SemVer versions.

### Integrity for registry-generated tarballs (11.6-11.9)

When registry metadata omits the checksum for a generated tarball, pnpm downloads the tarball and records its computed integrity in the lockfile. This download also happens with `pnpm install --lockfile-only`.

### Registry package name validation (2026-10-pnpm-release-notes-2)

In 11.28.7, registry metadata whose package name differs from the requested name fails with `ERR_PNPM_REGISTRY_NAME_MISMATCH`.

### Unpacked tarball size limit (2026-10-pnpm-release-notes-2)

In 11.28.7, `maxTarballUnpackedSize` sets the per-package unpacked size limit in bytes and defaults to 4 GiB (`4294967296`). An install that exceeds the limit fails with `ERR_PNPM_TARBALL_TOO_LARGE`.

### Tarball acceptance and dependency names (2026-11-pnpm-release-notes-2)

From 12.24.0, pnpm reads tarballs using npm's interpretation or rejects the archive. From 12.25.0, an invalid manifest name in a tarball, Git, or local-directory dependency fails with `ERR_PNPM_INVALID_DEPENDENCY_NAME`, and `jsr:` rejects underscores in scope and package names.

## Audit vulnerabilities, signatures, and compatibility

### Audit output omits dependency paths (2025-03)

In pnpm 10.7, `pnpm audit` no longer includes dependency paths in its output.

### Audit exclusions (2025-05-06)

Use `pnpm audit --ignore-unfixable` to omit vulnerabilities with no available fix. Repeat `--ignore` to omit specific CVEs, including ones with available fixes.

```sh
pnpm audit --ignore=CVE-2021-1234 --ignore=CVE-2021-5678
```

### Set the workspace audit severity threshold (2026-01-02)

In pnpm 10.29, set `auditLevel` in `pnpm-workspace.yaml` to configure the minimum severity for `pnpm audit`. In JSON mode, the threshold controls both which advisories appear in the report and the exit status for those advisories.

```yaml
auditLevel: high
```

### Audit fixes preserve override references (2026-01-02)

In pnpm 10.29, `pnpm audit --fix` preserves reference overrides such as `$foo`.

### Audit exclusions use GHSA identifiers (11.0.0)

The bulk advisory endpoint returns GHSA identifiers for filtering, so move exclusions from `auditConfig.ignoreCves` to `auditConfig.ignoreGhsas` and replace each CVE with the GHSA shown in the audit report. `pnpm audit --ignore <id>` accepts GHSAs and `--ignore-unfixable` records them.

### Audit fixes can update the lockfile (11.0.0)

Use `pnpm audit --fix=update --interactive` to choose advisories and update affected packages in the lockfile. Audit fixes also add the minimum patched versions to `minimumReleaseAgeExclude` in `pnpm-workspace.yaml`.

### Verify registry signatures (11.1-11.3)

Run `pnpm audit signatures` to verify ECDSA registry signatures for installed packages. It honors scoped registries and uses the keys at `/-/npm/v1/keys` for each registry that publishes them.

### Release-age exemptions from audit fixes (2026-08)

`pnpm audit --fix`, including update mode, adds `minimumReleaseAgeExclude` entries only for minimum patched versions young enough to be blocked by the age cutoff.

### Prune obsolete audit ignores (2026-08-2)

In 11.25, set the following in `pnpm-workspace.yaml` to have `pnpm audit --fix` remove ignored GHSAs absent from the audit report.

```yaml
audit:
  ignorePrune: true
```

### Audit fixes use available versions (2026-09)

`pnpm audit` checks the inferred patched range against published, non-deprecated versions and returns `patched_versions: null` in JSON if none qualify. In 12.3.2, `pnpm audit --fix update` updates the packages it can within their declared ranges and lists any vulnerabilities that remain.

### Version ranges in audit overrides (github-releases)

In 12.2, `pnpm audit --fix=override` respects `saveExact` and `savePrefix` when writing vulnerability overrides.

### Audit summaries exclude ignored advisories (2026-09-pnpm-release-notes-1)

In 11.26 and 12.4, ignored advisories are reported separately and excluded from vulnerability totals and severity counts.

### Filter an audit to selected projects (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm audit` and `pnpm audit signatures` honor `--filter`, `--filter-prod`, and `--workspace-root` and check dependencies of the selected projects only.

### Audit fixes with an update ignore list (2026-09-pnpm-release-notes-4)

In 11.28.3, `pnpm audit --fix` can update vulnerable packages in a single project with `updateConfig.ignoreDependencies` configured.

### Verify signatures against locked integrity (2026-10-pnpm-release-notes-1)

In 11.28.5 and 12.10.0, `pnpm audit signatures` verifies signatures against `pnpm-lock.yaml` integrity values, and packages with no recorded integrity fail verification.

### Audits skip managed runtimes (2026-10-pnpm-release-notes-2)

In 12.13.0, `pnpm audit` and `pnpm audit signatures` exclude runtimes installed through `devEngines.runtime` from npm advisory and registry signature checks.

### Audit ignore flags and exit status (2026-10-pnpm-release-notes-2)

In 11.28.9, `pnpm audit --ignore` and `--ignore-unfixable` exit nonzero if vulnerabilities at or above the audit level remain. With `--fix` or `--interactive`, those flags fail with `ERR_PNPM_AUDIT_FIX_WITH_IGNORE`.

### Audit deprecations and platform compatibility (2026-11-pnpm-release-notes-2)

In 12.24.0, `pnpm audit deprecations` reports deprecated installed packages and who brings them in, and exits 1 if any are deprecated. `pnpm audit engines` reports packages incompatible with the current Node.js version or platform, their requirements and dependents, and exits 1 on incompatibility.

### Audits include string advisory IDs (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, `pnpm audit` reports advisories with string IDs as well as numeric IDs, so registries that use string IDs can change the audit result after upgrading.

## Software bills of materials

### Generate an SBOM (11.0.0)

`pnpm sbom` generates a software bill of materials in CycloneDX 1.7 or SPDX 2.3 JSON.

### Select a CycloneDX version (11.1-11.3)

With `--sbom-format cyclonedx`, `pnpm sbom --sbom-spec-version` accepts `1.5`, `1.6`, or `1.7` and defaults to `1.7`.

```sh
pnpm sbom --sbom-format cyclonedx --sbom-spec-version 1.6
```

### Write or split SBOM output (11.6-11.9)

Use `--out <path>` to write the SBOM to a file and `--split` to generate one SBOM per selected workspace package. When `--filter` selects a single package, pnpm uses that package's metadata for the root component.

```sh
pnpm sbom --out ./sbom.json
pnpm --filter './packages/*' sbom --split
```

### CycloneDX component metadata (11.6-11.9)

CycloneDX output labels components reachable only through development dependencies with `scope: "excluded"` and the `cdx:npm:package:development` property. A component with a `bugs` URL in its manifest gets an `issue-tracker` external reference.

### Exclude peer-only dependency trees from an SBOM (11.6-11.9)

`pnpm sbom --exclude-peers` omits peers and any transitive dependencies reachable only through them, including peers added to the lockfile by `autoInstallPeers`.

### Platform filtering in SBOMs (2026-08)

`pnpm sbom` omits optional packages that cannot install on the current platform. Use `pnpm sbom --lockfile-only` for the platform-independent lockfile graph.

### Git and runtime archive checksums (2026-08)

Rewriting the lockfile drops `integrity` from `type: git` resolutions, whose content is pinned by the commit. CycloneDX and SPDX output omit those Git checksums and include verified checksums for `type: binary` runtime archives.

## Pack archives and transform published manifests

### Pack workspace packages (2025-05-06)

In pnpm 10.11, run `pnpm -r pack` to pack all packages in the workspace.

### Publish `.tar.gz` archives (2025-09)

pnpm 10.16 accepts `.tar.gz` archives directly, for example `pnpm publish ./package.tar.gz`.

### Override engine requirements on publish (2025-11)

In pnpm 10.22, `publishConfig.engines` replaces the published manifest's `engines` field. This lets a project use stricter engine requirements during development than it publishes for consumers.

```json
{
  "engines": { "node": ">=24" },
  "publishConfig": {
    "engines": { "node": ">=22" }
  }
}
```

### Transform the manifest before packing or publishing (2026-01-02)

In pnpm 10.28, define `hooks.beforePacking` in `.pnpmfile.cjs` to transform the package manifest just before `pnpm pack` or `pnpm publish` creates the tarball. The returned manifest goes into the tarball.

```js
module.exports = {
  hooks: {
    beforePacking(pkg) {
      delete pkg.devDependencies
      return pkg
    },
  },
}
```

### Package standalone executables (11.0.0)

`pnpm pack-app` packages a CommonJS entry point as a Node.js single executable for one or more target platforms.

### Preserve manifest fields when packing or publishing (11.1-11.3)

Pass `--skip-manifest-obfuscation` to `pnpm pack` or `pnpm publish` to keep the original `packageManager` field and publish lifecycle scripts. Packing strips the `pnpm` field even with this option enabled.

### Changelogs and notices in package archives (github-releases)

In 12.1, `pnpm pack` applies the manifest's `files` allowlist to root-level changelog, history, and notice files. List those files if they need to ship in the tarball.

### Override the published package name (release-blog)

By pnpm 11.19, `publishConfig.name` in `package.json` sets the name used when publishing a package with a different local `name`.

```json
{
  "name": "internal-widget",
  "publishConfig": {
    "name": "@acme/widget"
  }
}
```

### JSON output from packing failures (2026-09-pnpm-release-notes-1)

In 12.4, `pnpm pack --json` emits JSON for failures as well as successes. Lifecycle script output can precede the final JSON output.

### Pack bundled dependencies with the isolated linker (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm pack` and `pnpm publish` include bundled dependencies with the isolated linker, including workspace bundles and their dependencies. Bundles are also included when `publishConfig.directory` points at a build directory.

### Publish workspace dependencies without installing first (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm publish` resolves `workspace:` dependencies from workspace manifests if `node_modules` is absent.

### README files in registry metadata (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, `pnpm publish` includes extensionless `README` files and Markdown variants such as `readme.markdown` in registry metadata.

### Select files for package tarballs (2026-10-pnpm-release-notes-1)

In 12.11.0, `pnpm pack` and `pnpm publish` honor ignore-file negations such as `!lib/**` even after `*`, and among readme and license names, only root `README`, `LICENSE`, `LICENCE`, and `COPYING` basenames with optional extensions bypass `files` and `.npmignore`. From 12.11.1, `.npmignore` and `.gitignore` ship only when explicitly named in `files`.

### Tarball contents and ignore files (2026-10-pnpm-release-notes-2)

In 12.13.0, `pnpm pack` and `pnpm publish` with `"files": []` include only `package.json`, the README, the license, and files named by `main` and `bin`. In 12.14.0, packing includes a gitignored directory targeted by `main`, `browser`, or `bin`, and a `files` allowlist honors ignore files inside subdirectories while skipping the package-root and workspace ignore files.

### Include explicit files and configuration in tarballs (2026-10-pnpm-release-notes-3)

In 12.16.1, explicit paths in `files` take precedence over glob and directory rules, so `["!dist/index.js", "dist/**"]` excludes `dist/index.js`. In 12.16.0, pack and publish retain `pnpm.config` in the published manifest and include its target file. In 11.28.10 they also include the target of a string `bin` field regardless of `files` or `.npmignore`.

### Pack without hooks or lifecycle scripts (2026-11-pnpm-release-notes-2)

In 11.28.13, `pnpm pack --ignore-pnpmfile --ignore-scripts` skips the project's pnpmfile and lifecycle scripts. `pnpm publish` also accepts `--ignore-pnpmfile`.

### Pack a package specifier (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm pack foo@1.0.0` packs a registry package and checks its download against registry integrity metadata. You can also pack a Git repository such as `github:user/repo`, a tarball URL, a local directory, or a local archive.

## Publish, stage, and approve releases

### Force publishing in recursive mode (2025-12)

In pnpm 10.25, `pnpm publish -r --force` attempts publication even when a package version already exists in the registry.

### Stage a package release (11.1-11.3)

`pnpm stage publish` creates a staged version that becomes available to ordinary installs after approval with `pnpm stage approve`. The other `pnpm stage` subcommands are `list`, `view`, `download`, and `reject`.

### Publish a workspace batch atomically (11.6-11.9)

`pnpm publish --recursive --batch` publishes all selected packages in one all-or-nothing request. The registry must implement `PUT /-/pnpm/v1/publish`, or pnpm reports `ERR_PNPM_BATCH_PUBLISH_UNSUPPORTED`.

### Approve several staged releases together (2026-08-2)

In 11.25, run `pnpm stage approve` with no IDs for interactive selection, or pass several IDs as in `pnpm stage approve id1 id2`. pnpm reuses the one-time password while the registry accepts it, approves workspace dependencies first, and skips selected packages whose prerequisites failed approval.

### Batch publishing across registries (release-blog)

In pnpm 11.24, `pnpm publish --recursive --batch` groups packages by their target registry. A credential mismatch is caught before any group is published.

### Pick a scoped registry for publishing (2026-09-pnpm-release-notes-2)

In 11.28, a scoped package can set its publish registry with `publishConfig["@scope:registry"]`. This takes precedence over both the scoped `.npmrc` route and `publishConfig.registry`.

```json
{
  "name": "@acme/widget",
  "publishConfig": {
    "@acme:registry": "https://registry.example.com/"
  }
}
```

### Confirm registry availability after publishing (2026-09-pnpm-release-notes-3)

In 12.7.0, `--publish-wait-timeout` makes `pnpm publish` wait for the registry to serve published versions and tarballs, failing on timeout and confirming availability before publishing any dependents in a recursive run. Set `publishWaitTimeout` in `pnpm-workspace.yaml` for a default in milliseconds, with `0` disabling the check.

```sh
pnpm publish -r --publish-wait-timeout 60000
```

### Manage dist-tags with OIDC (2026-10-pnpm-release-notes-1)

In 12.12.1, `pnpm dist-tag add`, `rm`, and `ls` support OIDC in CI. Enable **Allow npm dist-tag** in the package's trusted publishing settings to use them without a stored token.

### Match OIDC publishing tokens to the registry (2026-10-pnpm-release-notes-1)

In 12.12.1, `pnpm publish` uses `NPM_ID_TOKEN` only if its `aud` claim matches the selected registry, such as `npm:registry.npmjs.org`. A mismatch warns and falls back to configured credentials.

### Disable provenance for trusted publishing (2026-10-pnpm-release-notes-1)

In 12.11.0, `pnpm publish --no-provenance` and `--provenance=false` disable provenance even with trusted publishing, allowing publication from a self-hosted runner. Set `provenance: false` in `pnpm-workspace.yaml` for the same behavior on each publish.

### Configure the allowed publishing branch (2026-10-pnpm-release-notes-3)

In 12.17.0, `pnpm publish` reads `publishBranch` from `pnpm-workspace.yaml` or `PNPM_CONFIG_PUBLISH_BRANCH`. `--publish-branch` overrides the setting.

### Pack and publish platform variants (2026-11-pnpm-release-notes-1)

In 12.18.0, `publishConfig.variants` defines separate archives for a package version on registries with `serverType: pnpr`. `pnpm pack` writes `<name>-<version>~<tag>.tgz` for platform variants, `pnpm pack --variant linux-x64-manylinux_2_28` selects one target, and `pnpm pack --json` reports each archive's `integrity` and `size`. To publish to another registry, pass `pnpm publish --no-variants` to publish only the `any` archive.

### Publish platform archives from separate jobs (2026-11-pnpm-release-notes-1)

In 12.18.0, run `pnpm publish --upload-variant <target>` in each build job to stage an archive and get `<target>=<integrity>`, then pass those pairs with `pnpm publish --variant-integrity <target>=<integrity>`. Recursive publishing takes `<name>~<target>=<integrity>`, and a batch that references more than 256 archives with variants on one registry fails with `ERR_PNPM_BATCH_PUBLISH_TOO_MANY_ARCHIVES`.

### Provenance and retries for publishing (2026-11-pnpm-release-notes-1)

In 12.18.0, `pnpm publish --provenance` signs one statement covering every archive of a variant release. Retrying a published version succeeds if the archives, dist-tag, and provenance when signing again match, and differences raise `ERR_PNPM_PUBLISHED_RELEASE_DIFFERS`.

### Publish and read release notes on pnpr (2026-11-pnpm-release-notes-1)

In 12.18.0, `pnpm publish` sends notes for the published version from `CHANGELOG.md` or from change intents composed by `pnpm version -r`. Use `--release-notes <file>` or `--no-release-notes` on publish, `--publication-name` with `--batch`, or `pnpm version -r --release-notes <file>` to prepend a release summary. Read the notes with `pnpm view <pkg>@<version> releaseNotes`, `pnpm outdated --notes`, or `pnpm update --interactive`.

## Registry commands and account management

### Open package bug trackers (11.1-11.3)

`pnpm bugs` reads the current manifest when called without arguments and looks up registry metadata when given package names. It falls back to the repository's `/issues` URL if the package has no `bugs` field.

### Manage registry package owners (11.1-11.3)

Use `pnpm owner ls <package>` to list owners, `pnpm owner add <package> <user>` to grant ownership, and `pnpm owner rm <package> <user>` to remove it.

### See package publication age and publisher (11.1-11.3)

`pnpm view <package>` reports the publisher and how long ago the version was published. Use that age to check a package against `minimumReleaseAge`.

### Edit manifests and open package repositories (11.1-11.3)

pnpm 11.3 restores `pnpm pkg` for getting, setting, and deleting `package.json` fields and `pnpm repo` for opening a package's repository in the browser. `pnpm set-script` (alias `ss`) adds or updates scripts in `package.json`, `package.json5`, or `package.yaml`.

### View the current project on the registry (11.6-11.9)

With no package argument, `pnpm view` searches upward for the nearest project manifest and uses its `name` for the registry lookup.

### Manage package access (11.10-11.17)

`pnpm access` can list packages and collaborators, inspect and set package visibility and MFA requirements, and grant or revoke team access.

### Manage registry teams (11.10-11.17)

`pnpm team` supports `create`, `destroy`, `add`, `rm`, and `ls`, along with `--otp`, `--parseable`, and `--json`. To create a team on a particular registry, run `pnpm team create @org:team --registry https://registry.example.com/`.

### Registry query errors in JSON mode (2026-08-2)

In 12.1, `pnpm view --json` and its aliases `info`, `show`, and `v` emit errors as JSON on stdout.

### Registry account commands (2026-10-pnpm-release-notes-2)

In 12.13.0, `pnpm profile` views and updates registry account settings, and `pnpm token` lists, creates, and revokes registry authentication tokens.

## Registry artifact revisions and endpoints

### Registry revisions and protocol endpoints (2026-08-2; github-releases; 2026-10-pnpm-release-notes-2; 2026-10-pnpm-release-notes-3)

**2026-08-2:**

pnpm 11.25 accepts `<version>+rN` to select an explicit registry artifact revision, for example `pnpm add native-addon@1.2.3+r2`. With a configured pnpr server, `pnpm update --patches` refreshes revision artifacts while retaining locked package versions. Registry-backed lockfile policy checks recognize historical revisions.

**github-releases:**

pnpr can proxy immutable upstream revision tarballs and preserve upstream revision history with pnpm 11.25. Replacement tarballs use non-redirecting, integrity-addressed URLs, standard integrity values, and explicit revision fields with canonical safe-integer revision numbers.

**2026-10-pnpm-release-notes-2:**

In 11.28.7, `pnpm update --patches` is removed. Registry metadata selecting a revision, a `+rN` version specifier, or a `revision` field in the lockfile now triggers `ERR_PNPM_REGISTRY_REVISIONS_UNSUPPORTED`.

**2026-10-pnpm-release-notes-3:**

In 12.16.0, recursive batch publish sends `PUT /-/pnpr/v0/publish` and registry revision requests use `<registry>/<name>@<version>+r<revision>`.
