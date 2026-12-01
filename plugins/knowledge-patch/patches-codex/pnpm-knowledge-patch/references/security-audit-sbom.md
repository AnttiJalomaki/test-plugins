# Dependency Security, Audit, Trust, and SBOMs

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Release-age settings, strictness, and missing timestamps

*Source batch: `2025-09`.*

In pnpm 10.16, `minimumReleaseAge` sets how many minutes must pass after a version is published before pnpm can install it, and `minimumReleaseAgeExclude` exempts named packages. From pnpm 10.17, that list also accepts patterns such as `@eslint/*`.

```yaml
minimumReleaseAge: 1440
minimumReleaseAgeExclude:
  - webpack
  - "@eslint/*"
```

*Source batch: `2026-09`.*

In 12.3, setting `minimumReleaseAge` explicitly through a config file, environment variable, or CLI flag makes `minimumReleaseAgeStrict` default to `true`. The built-in 1440-minute cutoff uses non-strict mode.

*Source batch: `10.34.0`.*

With `minimumReleaseAge` enabled, cached metadata missing per-version timestamps now triggers a fetch for full registry metadata, even in strict mode. pnpm saves the full response in its on-disk cache.

*Source batch: `2026-09`.*

`minimumReleaseAgeIgnoreMissingTime` also allows `trustPolicy: no-downgrade` to skip its check with a warning on registries that lack per-version publish times. A locked version missing from a registry's dated version list still fails release-age verification.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, a registry declared with `serverType: pnpr` rejects a `minimumReleaseAge` longer than 30 days with `ERR_PNPM_UNSUPPORTED_MINIMUM_RELEASE_AGE`.

## Release-age selection and fallback policies

*Source batch: `2025-09`.*

In pnpm 10.17, `minimumReleaseAge` also applies to exact-version requests resolved from cached registry metadata. If a dist-tag points to a stable version that is too recent, pnpm limits fallback candidates to older stable versions.

*Source batch: `2025-10`.*

In pnpm 10.18, `pnpm outdated` respects `minimumReleaseAge` when reporting available versions.

*Source batch: `2025-10`.*

In pnpm 10.20, if the `latest` version is too recent under `minimumReleaseAge`, pnpm selects the highest version old enough to qualify, even if it is in a different major series.

*Source batch: `2026-08`.*

With `minimumReleaseAge` active, `resolutionMode: lowest-direct` and `resolutionMode: time-based` select the lowest eligible version that satisfies a direct dependency's range.

*Source batch: `2026-08`.*

If a custom dist-tag points to a version blocked by `minimumReleaseAge`, pnpm caps fallback candidates at the version the registry assigned to that tag.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, if `resolutionMode: time-based` finds no transitive version before its cutoff, it selects the lowest matching version allowed by `minimumReleaseAge`. The time-based cutoff alone no longer triggers a release-age error or an exemption.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, when `minimumReleaseAge` blocks the version tagged `latest`, pnpm prefers an eligible stable release of that major, then an eligible prerelease of that major, then an older stable major. If `1.0.0` is too new, an eligible `1.0.0-beta.4` takes precedence over `0.0.1`.

## Release-age exemptions and exact-version combinations

*Source batch: `2025-10`.*

In pnpm 10.19, `minimumReleaseAgeExclude` can exempt individual versions from the configured waiting period. Use `name@version` for a single exact version or `||` for multiple exact versions of the same package.

```yaml
minimumReleaseAge: 1440
minimumReleaseAgeExclude:
  - nx@21.6.5
  - webpack@4.47.0 || 5.102.1
```

*Source batch: `2026-01-02`.*

From pnpm 10.29, `pnpm dlx` honors `minimumReleaseAgeExclude` when applying the minimum release age.

*Source batch: `11.6-11.9`.*

Multiple exact-version entries for one package in `minimumReleaseAgeExclude` or `trustPolicyExclude` now work like a single `||` entry. `pnpm audit --fix` merges existing per-version `minimumReleaseAgeExclude` entries and writes one combined entry per package.

*Source batch: `github-releases`.*

From 12.2, `pnpm install` keeps global `minimumReleaseAgeExclude` entries out of the project's `pnpm-workspace.yaml`.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, approving the release age of a project-pinned pnpm version during a version switch adds it to `minimumReleaseAgeExclude` in the project's `pnpm-workspace.yaml`, creating the file if needed. Global commands skip these project writes.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.4, if the running pnpm satisfies `devEngines.packageManager` but is too new under `minimumReleaseAge`, pnpm records the newest eligible version in the range in `pnpm-lock.yaml`. If there is no eligible version, it records the running version.

## Trust downgrades, provenance, and staged-release rank

*Source batch: `2025-11`.*

In pnpm 10.21, set `trustPolicy: no-downgrade` in `pnpm-workspace.yaml` to reject versions with weaker trust evidence than previous releases. For example, a package that used a trusted publisher and now only has provenance fails this check.

From pnpm 10.23, a trust-policy failure on an optional dependency fails the whole installation. From pnpm 10.24, the policy ignores trust evidence from prereleases when checking a stable release.

*Source batch: `11.4-11.5`.*

Under `trustPolicy: no-downgrade`, trusted-publisher metadata qualifies for the trusted-publisher trust level only when provenance is also present.

*Source batch: `11.4-11.5`.*

A registry version with an `approver` field is treated as a staged publish and ranks above trusted-publisher and provenance evidence in trust downgrade checks.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, with `trustPolicy: no-downgrade`, dependency resolution and `pnpm self-update` choose the newest matching version that passes the trust check. An exact request for a version that downgrades trust still fails.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `trustPolicy` checks the version pinned in `packageManager` or `devEngines.packageManager`. A trust downgrade rejects the command before pnpm switches versions or records the pin in the lockfile.

## Trust exceptions and policy cleanup

*Source batch: `2025-11`.*

In pnpm 10.22, `trustPolicyExclude` in `pnpm-workspace.yaml` accepts package names or version-qualified entries. Use `||` between versions to exempt several versions of the same package.

```yaml
trustPolicy: no-downgrade
trustPolicyExclude:
  - chokidar@4.0.3
  - webpack@4.47.0 || 5.102.1
```

*Source batch: `2025-12`.*

In pnpm 10.25, packages excluded from trust-policy checks can omit the registry metadata `time` field without triggering `ERR_PNPM_MISSING_TIME`.

*Source batch: `2025-12`.*

In pnpm 10.27, `trustPolicyIgnoreAfter` exempts package versions from trust-policy checks once the time since publication exceeds the configured threshold.

*Source batch: `2026-08`.*

Enable `minimumReleaseAgeExcludePrune` in `pnpm-workspace.yaml` so `pnpm add`, `pnpm update`, and `pnpm remove` drop package and exact-version exemptions missing from the freshly written lockfile. Cleanup requires a shared workspace lockfile and preserves name patterns such as `@scope/*`.

```yaml
minimumReleaseAgeExcludePrune: true
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, enable `trustPolicyExcludePrune: true` in `pnpm-workspace.yaml` to drop package and version exemptions absent from the updated shared lockfile during `add`, `update`, or `remove`. Wildcard package entries are retained, and from 12.4.1 `install` and `dedupe` also run the enabled trust-policy and release-age exemption cleanups.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `minimumReleaseAgeExcludePrune` and `trustPolicyExcludePrune` work with `sharedWorkspaceLockfile: false`. Once all projects have been installed, an entry is dropped only when it is absent from every project lockfile, and the same rule applies to undecided `allowBuilds` entries.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `minimumReleaseAgeExcludePrune` and `trustPolicyExcludePrune` retain entries used by resolved config dependencies and their transitive dependencies.

## Lockfile trust, offline verification, and registry changes

*Source batch: `11.1-11.3`.*

Set `trustLockfile: true` in `pnpm-workspace.yaml` to skip rechecking entries in the loaded lockfile against `minimumReleaseAge` and `trustPolicy: 'no-downgrade'`. The default is `false`.

```yaml
trustLockfile: true
```

*Source batch: `2026-08`.*

`pnpm cache path` prints the metadata cache directory to persist in CI, including the log that lets pnpm reuse verification of an unchanged lockfile against the same policies. `pnpm store prune` now preserves the log.

*Source batch: `2026-08`.*

`pnpm install --offline` uses cached registry metadata to verify the lockfile against configured policies. Missing metadata produces `ERR_PNPM_NO_OFFLINE_META`.

*Source batch: `2026-09`.*

In 12.3, `pnpm remove` and `pnpm update` accept `--trust-lockfile`, `--no-trust-lockfile`, `--trust-policy`, `--trust-policy-exclude`, and `--trust-policy-ignore-after`. `pnpm remove` verifies the lockfile against the active policies, and `--trust-lockfile` skips verification for every entry.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, changing the default or a scoped registry makes install recheck locked resolutions against release-age and trust policy. With a pnpr registry in 12.22.0, verification also checks locked revisions when no cached result applies.

## Exotic dependency sources and error redaction

*Source batch: `2025-12`.*

In pnpm 10.26, set `blockExoticSubdeps: true` in `pnpm-workspace.yaml` to block Git URLs and direct HTTPS tarballs in transitive dependencies. Direct dependencies can still use those sources.

*Source batch: `github-releases`.*

In 12.3, fetch and tarball errors redact inline URL credentials and strip query strings and fragments, including those on signed download URLs.

## Auditing advisories, ignored results, and exit status

*Source batch: `2025-03`.*

In pnpm 10.7, `pnpm audit` no longer includes dependency paths in its output.

*Source batch: `2025-05-06`.*

Use `pnpm audit --ignore-unfixable` to omit vulnerabilities with no available fix. Repeat `--ignore` to omit specific CVEs, including ones with available fixes.

```sh
pnpm audit --ignore=CVE-2021-1234 --ignore=CVE-2021-5678
```

*Source batch: `2026-01-02`.*

In pnpm 10.29, set `auditLevel` in `pnpm-workspace.yaml` to configure the minimum severity for `pnpm audit`. In JSON mode, the threshold controls both which advisories appear in the report and the exit status for those advisories.

```yaml
auditLevel: high
```

*Source batch: `11.0.0`.*

The bulk advisory endpoint returns GHSA identifiers for filtering, so move exclusions from `auditConfig.ignoreCves` to `auditConfig.ignoreGhsas` and replace each CVE with the GHSA shown in the audit report. `pnpm audit --ignore <id>` accepts GHSAs and `--ignore-unfixable` records them.

*Source batch: `2026-08-2`.*

In 11.25, set the following in `pnpm-workspace.yaml` to have `pnpm audit --fix` remove ignored GHSAs absent from the audit report.

```yaml
audit:
  ignorePrune: true
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26 and 12.4, ignored advisories are reported separately and excluded from vulnerability totals and severity counts.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm audit` and `pnpm audit signatures` honor `--filter`, `--filter-prod`, and `--workspace-root` and check dependencies of the selected projects only.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.13.0, `pnpm audit` and `pnpm audit signatures` exclude runtimes installed through `devEngines.runtime` from npm advisory and registry signature checks.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, `pnpm audit --ignore` and `--ignore-unfixable` exit nonzero if vulnerabilities at or above the audit level remain. With `--fix` or `--interactive`, those flags fail with `ERR_PNPM_AUDIT_FIX_WITH_IGNORE`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, `pnpm audit` reports advisories with string IDs as well as numeric IDs, so registries that use string IDs can change the audit result after upgrading.

## Audit fixes, version overrides, and release-age exemptions

*Source batch: `2026-01-02`.*

In pnpm 10.29, `pnpm audit --fix` preserves reference overrides such as `$foo`.

*Source batch: `11.0.0`.*

Use `pnpm audit --fix=update --interactive` to choose advisories and update affected packages in the lockfile. Audit fixes also add the minimum patched versions to `minimumReleaseAgeExclude` in `pnpm-workspace.yaml`.

*Source batch: `2026-08`.*

`pnpm audit --fix`, including update mode, adds `minimumReleaseAgeExclude` entries only for minimum patched versions young enough to be blocked by the age cutoff.

*Source batch: `2026-09`.*

`pnpm audit` checks the inferred patched range against published, non-deprecated versions and returns `patched_versions: null` in JSON if none qualify. In 12.3.2, `pnpm audit --fix update` updates the packages it can within their declared ranges and lists any vulnerabilities that remain.

*Source batch: `github-releases`.*

In 12.2, `pnpm audit --fix=override` respects `saveExact` and `savePrefix` when writing vulnerability overrides.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3, `pnpm audit --fix` can update vulnerable packages in a single project with `updateConfig.ignoreDependencies` configured.

## Signature verification and package manager downloads

*Source batch: `11.1-11.3`.*

Run `pnpm audit signatures` to verify ECDSA registry signatures for installed packages. It honors scoped registries and uses the keys at `/-/npm/v1/keys` for each registry that publishes them.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.5 and 12.10.0, `pnpm audit signatures` verifies signatures against `pnpm-lock.yaml` integrity values, and packages with no recorded integrity fail verification.

*Source batch: `2026-08`.*

If a registry omits signatures during an automatic package-manager switch or `pnpm self-update`, pnpm checks for a signature at `registry.npmjs.org` and verifies it against the installed integrity. If neither source provides a signature, pnpm can proceed with a warning for a registry configured outside the project while still pinning the download by integrity, and invalid signatures fail verification.

## Deprecation and engine audits

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, `pnpm audit deprecations` reports deprecated installed packages and who brings them in, and exits 1 if any are deprecated. `pnpm audit engines` reports packages incompatible with the current Node.js version or platform, their requirements and dependents, and exits 1 on incompatibility.

## SBOM formats, metadata, filtering, and output

*Source batch: `11.0.0`.*

`pnpm sbom` generates a software bill of materials in CycloneDX 1.7 or SPDX 2.3 JSON.

*Source batch: `11.1-11.3`.*

With `--sbom-format cyclonedx`, `pnpm sbom --sbom-spec-version` accepts `1.5`, `1.6`, or `1.7` and defaults to `1.7`.

```sh
pnpm sbom --sbom-format cyclonedx --sbom-spec-version 1.6
```

*Source batch: `11.6-11.9`.*

Use `--out <path>` to write the SBOM to a file and `--split` to generate one SBOM per selected workspace package. When `--filter` selects a single package, pnpm uses that package's metadata for the root component.

```sh
pnpm sbom --out ./sbom.json
pnpm --filter './packages/*' sbom --split
```

*Source batch: `11.6-11.9`.*

CycloneDX output labels components reachable only through development dependencies with `scope: "excluded"` and the `cdx:npm:package:development` property. A component with a `bugs` URL in its manifest gets an `issue-tracker` external reference.

*Source batch: `11.6-11.9`.*

`pnpm sbom --exclude-peers` omits peers and any transitive dependencies reachable only through them, including peers added to the lockfile by `autoInstallPeers`.

*Source batch: `2026-08`.*

`pnpm sbom` omits optional packages that cannot install on the current platform. Use `pnpm sbom --lockfile-only` for the platform-independent lockfile graph.

*Source batch: `2026-08`.*

Rewriting the lockfile drops `integrity` from `type: git` resolutions, whose content is pinned by the commit. CycloneDX and SPDX output omit those Git checksums and include verified checksums for `type: binary` runtime archives.
