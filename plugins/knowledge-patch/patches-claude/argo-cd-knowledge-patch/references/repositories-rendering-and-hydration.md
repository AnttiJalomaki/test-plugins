# Repositories, Rendering, and Hydration

## Helm rendering and repository configuration

### Helm 4 for manifest generation

*Attribution: `3.5.0`.*

Argo CD moves its bundled Helm renderer from Helm 3 to Helm 4. An Argo CD upgrade now changes the Helm major version used to render Application charts. [Change #28076](https://github.com/argoproj/argo-cd/pull/28076)

### Literal Helm release names

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 pass `spec.source.helm.releaseName` to Helm literally, including values set through `.argocd-source.yaml`. To avoid manifest generation failures, replace template expressions with valid Helm release names of at most 53 characters that use lowercase letters, digits, hyphens, or dots and start and end with a letter or digit. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-v2hj-322q-6cg4)

```yaml
spec:
  source:
    helm:
      releaseName: storefront-prod
```

### Helm values file globs

*Attribution: `3.5.0`.*

A `valueFiles` entry can use a wildcard glob to load matching values files. [Change #26768](https://github.com/argoproj/argo-cd/pull/26768)

```yaml
spec:
  source:
    helm:
      valueFiles:
        - 'values/*.yaml'
```

### Helm config home in Kustomize builds

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.15, 3.4.10, and 3.5.4 ignore `helmGlobals.configHome` when Kustomize renders Helm charts. If a build relies on a Helm plugin registered through that directory, move the chart to a standard `http`, `https`, or `oci` repository before upgrading. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Helm registry login passwords

*Attribution: `3.3.13`.*

Repo-server passes Helm registry login passwords through standard input, keeping the password out of the Helm process arguments.

### OCI toggle in repository setup

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

The web UI in 3.4.11 and 3.5.5 shows `enableOCI` only for Helm repositories. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.5)

### IP addresses with ports in Helm OCI repository URLs

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 accept an IP address with a port in a Helm OCI repository URL, such as `192.0.2.10:5000/charts`. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

## OCI artifact sources and connection checks

### OCI artifact sources

*Attribution: `3.1.0`.*

Applications can pull manifest bundles from OCI registries using beta OCI source support. Set the artifact tag in `targetRevision` and use `path: .` for manifests at the artifact root.

```yaml
spec:
  source:
    repoURL: oci://registry.example.com/platform/storefront
    targetRevision: "1.2.3"
    path: .
```

### OCI manifest size limit

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.15, 3.4.10, and 3.5.4 reject OCI manifests larger than 4 MiB. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### OCI registry connection checks

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

In 3.6.3, Argo CD falls back to a repository-scoped request when an OCI registry ping fails. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

## Kustomize, directory sources, and plugins

### Kustomize labels on pod templates

*Attribution: `3.0.0`.*

Argo CD supports Kustomize's `--include-templates` label behavior. This lets you add common labels to pod templates while preserving selectors.

```yaml
spec:
  source:
    kustomize:
      commonLabels:
        team: platform
      labelWithoutSelector: true
      labelIncludeTemplates: true
```

### Optional Kustomize components

*Attribution: `3.0.0`.*

Argo CD can skip missing Kustomize components during manifest generation. Set `ignoreMissingComponents: true` under `spec.source.kustomize` when a shared Application template lists a component that is absent from some source paths.

### Rendering existing Kustomize components

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.6.2 fixes incomplete Kustomize renders with `ignoreMissingComponents: true` by including every listed component that exists. [3.6.2 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.2)

### Directory source file extensions

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Repo-server supports custom file extensions for Application directory sources. [Change #28571](https://github.com/argoproj/argo-cd/pull/28571)

### Empty plugin environment values

*Attribution: `3.0.0`.*

Config Management Plugins now receive variables configured with an empty value. Plugin scripts can distinguish an explicitly empty setting from an unset variable.

```yaml
spec:
  source:
    plugin:
      env:
        - name: EXTRA_FLAGS
          value: ""
```

### Manifest generation after a plugin failure

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.4.11 and 3.5.5 fix stale manifest results after a Config Management Plugin failure. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.5)

### Application project in the build environment

*Attribution: `3.0.0`.*

Manifest generators can read the Application's project name from `ARGOCD_APP_PROJECT_NAME`.

## Git fetches and repository connections

### Git depth for referenced sources

*Attribution: `3.3.13`.*

When a multi-source Application references another Git source, repo-server fetches that source using its own configured depth.

### Git tag path prefixes

*Attribution: `3.5.0`.*

Argo CD adds basic support for Git tag path prefixes, which repositories can use to distinguish tags for different components. [Change #27290](https://github.com/argoproj/argo-cd/pull/27290)

### Git checkout cleanup on revision changes

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) Argo CD cleans the local Git checkout when switching revisions, clearing leftover files before manifest generation.

### SSH Git fetches through SOCKS5

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD restores SSH Git repository fetches through a SOCKS5 proxy in 3.3.17, 3.4.12, and 3.5.6. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.6)

### Default SSH known hosts for Bitbucket

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 include `ssh.bitbucket.org` in their default SSH known hosts. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### GitHub App installation discovery timeout

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 use a configurable timeout when discovering GitHub App installations. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

## Webhook refreshes and manifest paths

### Webhooks for hydrated applications

*Attribution: `3.0.0`.*

Git webhook processing now considers `sourceHydrator` fields when matching repository changes to applications that use source hydration.

### Bitbucket monorepo webhook paths

*Attribution: `3.1.0`.*

Bitbucket webhook processing now honors `argocd.argoproj.io/manifest-generate-paths`. Use the annotation to limit refreshes to relevant changes in a shared repository.

### Manifest paths in Bitbucket Server webhooks

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Bitbucket Server webhooks now honor `argocd.argoproj.io/manifest-generate-paths` when determining which Applications to refresh. [Change #27552](https://github.com/argoproj/argo-cd/pull/27552)

### Manifest generation paths on a cache miss

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.5.4 treats manifests as unchanged on a cache miss when the paths listed in `argocd.argoproj.io/manifest-generate-paths` have no updates. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Webhook refresh jitter

*Attribution: `3.5.0`.*

Configure jitter to spread Application refreshes triggered by webhooks across a time interval. [Change #25433](https://github.com/argoproj/argo-cd/pull/25433)

### GitHub Container Registry webhooks

*Attribution: `3.5.0`.*

Argo CD can receive GitHub Container Registry webhooks to trigger Application refreshes for registry changes. [Change #26462](https://github.com/argoproj/argo-cd/pull/26462)

### Registry refresh webhooks

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Harbor and Docker Hub can send webhooks that trigger Application refreshes. Helm OCI Applications are matched to registry events using both `repoURL` and `chart`. [Harbor #27884](https://github.com/argoproj/argo-cd/pull/27884) · [Docker Hub #28022](https://github.com/argoproj/argo-cd/pull/28022) · [Helm OCI matching #27954](https://github.com/argoproj/argo-cd/pull/27954)

## Source Hydrator repositories and generated files

### Separate repository for hydrated manifests

*Attribution: `3.5.0`.*

Set `spec.sourceHydrator.syncSource.repoURL` to use a separate repository for hydrated manifests. The UI also supports the input repository field at `spec.sourceHydrator.drySource.repoURL`. [Destination repository #27011](https://github.com/argoproj/argo-cd/pull/27011)

### Source Hydrator credential templates

*Attribution: `3.2.0`.*

Repository credential templates can supply Git credentials to the Source Hydrator, allowing matching repositories to share a credential setup. [Change #23999](https://github.com/argoproj/argo-cd/pull/23999)

### Preserving files during hydration

*Attribution: `3.2.0`.*

Hydration can preserve files in the destination checkout that it did not generate. This allows hand-maintained files to coexist with rendered manifests. [Change #24129](https://github.com/argoproj/argo-cd/pull/24129)

### Git attributes in hydrated repositories

*Attribution: `3.2.0`.*

The Source Hydrator adds a `.gitattributes` file at the root of the hydrated repository. [Change #23725](https://github.com/argoproj/argo-cd/pull/23725)

### Hydrated repository README template

*Attribution: `3.5.0`.*

Manage the README template used by Source Hydrator through the `argocd-cm` ConfigMap. [Change #24309](https://github.com/argoproj/argo-cd/pull/24309)

### Hydration branch in the web UI

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) The web UI uses the Source Hydrator's `hydrateTo` branch name when that branch is set.

## Source Hydrator commits, concurrency, and retries

### Source hydrator commit tracing

*Attribution: `3.1.0`.*

Source hydration records commit provenance so operators can trace generated manifest commits back to their source commits. [Change #23361](https://github.com/argoproj/argo-cd/pull/23361)

### Source Hydrator commit messages

*Attribution: `3.2.0`.*

The Source Hydrator supports templates for the Git commit messages it writes to the hydrated repository. [Change #24204](https://github.com/argoproj/argo-cd/pull/24204)

### Signing hydrated commits

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Source Hydrator can sign the Git commits it generates. Commit signing is an alpha feature in 3.6. [Change #28271](https://github.com/argoproj/argo-cd/pull/28271)

### Manifest hydration concurrency

*Attribution: `3.5.0`.*

Operators can configure the concurrency of the manifest hydration queue to control how many hydration jobs run in parallel. [Change #27948](https://github.com/argoproj/argo-cd/pull/27948)

### Source Hydrator Git notes retries

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

The Source Hydrator retries Git notes pushes that fail with `cannot lock ref` in 3.3.15, 3.4.11, and 3.5.5. In 3.3.16, its error reporting distinguishes a permanent notes-push failure from exhausted retries. [Retries](https://github.com/argoproj/argo-cd/releases/tag/v3.3.15), [Error reporting](https://github.com/argoproj/argo-cd/releases/tag/v3.3.16)

### Source Hydrator revision after a no-op

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

The Source Hydrator updates the Application's `status.sync.revision` even when hydration is a no-op in 3.5.9 and 3.6.3. [3.5.9 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.9)
