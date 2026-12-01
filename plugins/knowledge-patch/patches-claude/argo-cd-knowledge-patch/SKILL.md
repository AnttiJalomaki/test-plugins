---
name: argo-cd-knowledge-patch
description: Argo CD
version: "3.6.3"
license: MIT
metadata:
  author: Nevaberry
---


# Argo CD Knowledge Patch

Load this skill when upgrading Argo CD or working with Applications,
ApplicationSets, manifest rendering, authentication, resource health, or
operational integrations. Use the references for complete guidance, examples,
and release-specific attribution.

## Reference index

| Reference | Topics |
| --- | --- |
| [Applications, Projects, and Sync](references/applications-projects-and-sync.md) | Diff, resource selection, apply and replace, sync windows, retries, rollback, hooks, project destinations, status, and Application views |
| [ApplicationSets and Generators](references/applicationsets-and-generators.md) | Templates, repository and pull request selection, OCI generation, Progressive Sync, teardown, namespaces, status, UI, and controller options |
| [CLI, API, and Extensions](references/cli-api-and-extensions.md) | CLI migrations, plugins, resource inspection, authentication, proxies, API responses, extensions, and web UI integration |
| [Operations and Observability](references/operations-and-observability.md) | Upgrade issues, Redis, WebSockets, health probes, profiling, tracing, metrics, and health transitions |
| [Repositories, Rendering, and Hydration](references/repositories-rendering-and-hydration.md) | Helm, OCI, Kustomize, directory sources, plugins, Git, webhooks, and Source Hydrator |
| [Resource Health and Actions](references/resource-health-and-actions.md) | Built-in checks, readiness and generation handling, workload lifecycle, and resource actions |
| [Security, Identity, and RBAC](references/security-identity-and-rbac.md) | Permission changes, integrity verification, TLS, Azure, Entra ID, OIDC, Dex, SSO, and security fixes |

## Breaking changes and upgrade-sensitive behavior

### Application permissions

Argo CD enforces log RBAC by default. Grant roles that need Application logs
the `logs, get` permission for the relevant Applications.

```csv
p, role:team-a, logs, get, team-a/*, allow
```

Application-level `update` and `delete` grants apply to the Application object
itself by default. Grant actions on managed resources explicitly.

```csv
p, role:team-a, applications, update/apps/Deployment/team-a/storefront, team-a/*, allow
```

In 3.4.15, 3.5.9, and 3.6.3, a repository create request that uses upsert to
overwrite an existing repository requires `update` permission on that repository.
The ApplicationSet delete API also enforces configured allowed ApplicationSet
namespaces in those releases.

### Helm rendering and release names

Argo CD 3.5.0 moves the bundled renderer from Helm 3 to Helm 4, changing the
Helm major version used to render Application charts.

Argo CD 3.4.15, 3.5.9, and 3.6.3 pass `spec.source.helm.releaseName` to Helm
literally, including values set through `.argocd-source.yaml`. To avoid manifest
generation failures, replace template expressions with valid Helm release names
of at most 53 characters, using lowercase letters, digits, hyphens, or dots and
starting and ending with a letter or digit.

Argo CD 3.3.15, 3.4.10, and 3.5.4 ignore `helmGlobals.configHome` when Kustomize
renders Helm charts. If a build relies on a Helm plugin registered through that
directory, move the chart to a standard `http`, `https`, or `oci` repository
before upgrading. Those releases also reject OCI manifests larger than 4 MiB.

### Comparison and resource visibility

Argo CD 3.0 changes the built-in comparison defaults. Check diff output after
upgrading installations that rely on implicit `resource.compareoptions` settings.
Known interim resources are excluded by default; check effective
`resource.exclusions` rules if a previously tracked resource disappears.

Argo CD 3.6.0 defaults to Server-Side Diff for Applications using Server-Side
Apply and removes Structured Merge Diff. Server-Side Diff honors configured
impersonation. Argo CD 3.5.7 excludes `metadata.generation` from server-side
diff comparisons.

The application controller stores managed resource health in Redis by default.
Integrations that read per-resource health from Application status can get it
from the application resource tree.

### CLI, API, and UI compatibility

`argocd proj list` shows `SOURCE-INTEGRITY` in place of `SIGNATURE-KEYS`.
Using `--signature-keys` emits a deprecation warning.

Event-listing APIs return Argo CD's typed `EventList`; generated clients need
to account for the response type change. The web UI moves to React 19, changing
the runtime that Argo CD UI extensions load into.

The Application `toggle-auto-sync` resource action is available on the
Application details page. The top-bar auto-sync toggle has moved to this action.

### ApplicationSet inputs and deletion

Argo CD 3.3.19, 3.4.13, and 3.5.7 exclude reserved cluster annotations from
ApplicationSet generator parameters. Use non-reserved annotations for values
consumed by ApplicationSet templates.

A repository-not-found response can yield zero generated Applications for that
repository. An ApplicationSet that allows deletions can then remove its
previously generated Applications for that repository.

## Rendering and source hydration

### OCI sources and Helm values

Applications can pull manifest bundles from OCI registries using beta OCI source
support. Set the artifact tag in `targetRevision` and use `path: .` for manifests
at the artifact root.

```yaml
spec:
  source:
    repoURL: oci://registry.example.com/platform/storefront
    targetRevision: "1.2.3"
    path: .
```

A Helm `valueFiles` entry can use a wildcard glob such as `values/*.yaml`
to load matching values files.

### Kustomize and manifest environments

Set `ignoreMissingComponents: true` under `spec.source.kustomize` when a shared
Application template lists a component absent from some source paths. Argo CD
3.6.2 fixes incomplete renders with that setting by including every listed
component that exists.

Use `labelWithoutSelector: true` and `labelIncludeTemplates: true` with
`commonLabels` to add common labels to pod templates while preserving selectors.
Manifest generators can read the project name from `ARGOCD_APP_PROJECT_NAME`.
Config Management Plugins receive explicitly empty environment values and can
distinguish them from unset variables.

### Hydrated repositories and integrity

Set `spec.sourceHydrator.syncSource.repoURL` to use a separate repository for
hydrated manifests. The UI supports the input repository field at
`spec.sourceHydrator.drySource.repoURL`.

Repository credential templates can supply Git credentials to Source Hydrator.
Hydration can preserve destination files it did not generate. Source Hydrator
supports templates for generated Git commit messages. Manage its README template
through `argocd-cm`. Manifest hydration queue concurrency is configurable.

Argo CD can verify source integrity, and the CLI supports configuring it.
Source Hydrator dry-source verification is an alpha feature requiring opt-in.
Source Hydrator commit signing is alpha in 3.6.

## ApplicationSets and synchronization

### Generator selection and templating

ApplicationSets can generate Applications from an OCI registry; the generator
supports GitHub Container Registry webhooks. Git file generators can exclude
matching files with `exclude: true`, and SCM provider generators can filter by
archive status.

Pull request generators can provide custom `values` and filter by title.
With Go templating enabled, use `{{ .values.channel }}` for the custom `channel`
value, `{{ .repository_id }}` for an exposed repository ID, and
`{{ .target_branch }}` for a Bitbucket Cloud pull request's destination branch.
With Go templating enabled, the `tpl` function evaluates a string as a Go template.

ApplicationSets outside the Argo CD namespace are stable. Use
`--appset-namespace` with `argocd appset` to select the namespace.

```sh
argocd appset get storefront --appset-namespace team-a
```

Read `status.resourcesCount` for the total resource count when the status
resource list is capped. Use **Preview Apps** to inspect generated Applications.

### Progressive Sync, windows, and retry behavior

Progressive Sync can delete generated Applications in order; use ordered
deletion when Applications have teardown dependencies. It annotates Applications
to request reconciliation before proceeding, and ApplicationSet condition
reasons and messages surface why a progressive sync is in its current state.
The ApplicationSet controller keeps the parent finalizer while child Applications
are still terminating.

Sync windows can opt into AND matching across selector types and control whether
a running sync may continue past the permitted window. A failed sync can pick up
a newer revision on retry, allowing a corrective commit during the retry cycle.
The rollback dialog's prune option removes resources absent from the target revision.

## Identity, CLI access, and operations

### Access and identity controls

Application rollback has a dedicated RBAC permission, allowing access separate
from sync. `argocd admin settings rbac can` accepts `write-repositories`.
Impersonation is beta and covers API server operations such as reading logs and
deleting resources; strict enforcement can be disabled.

Argo CD can use Azure Workload Identity to authenticate to Git and OCI repositories.
Entra SSO can use it for OIDC client authentication. Argo CD can authenticate to
Azure DevOps repositories using an Azure service principal. It can retrieve group
memberships through Microsoft Graph when Entra ID signals group claim overflow
in the token. Argo CD can renew an expired OIDC session when it has a refresh
token from the identity provider.

### CLI inspection and connectivity

`argocd app diff` supports server-side diff, and `argocd app get-resource`
retrieves a single managed resource. Run `argocd account bcrypt` without
`--password` for an interactive password prompt.

Use `--sso-host` on `argocd login --sso` for the local OAuth2 callback host.
Use `--server-proxy-url` on `argocd cluster add` for a managed cluster's API proxy.
The CLI honors `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` for gRPC-Web connections.
For gzip cache compression, use
`argocd --core --redis-compress gzip app resources storefront`.

### Operational visibility and resource actions

Proxies used for Kubernetes port forwarding and pod exec need to pass WebSocket
upgrades. Configure Redis Sentinel with `REDIS_SENTINEL` and `REDIS_SENTINELMASTER`;
Redis keys can use a configurable prefix for distinct key spaces on shared Redis.

Argo CD honors standard OTLP TLS and header environment settings and
supports certificates from `argocd-tls-certs-cm`. Repo-server also honors
`ARGOCD_REPO_SERVER_OTLP_HEADERS`; span sampling is configurable.
The `argocd_app_info` metric exposes the Application operation phase, and Argo CD
reports which resources caused an Application's health to change.

Workload scaling actions accept a desired replica count. Argo Rollouts supports
`pause` and `skip-current-step`; Job actions can suspend, resume, or terminate.
CloudNativePG `Cluster` actions can hibernate and rehydrate. Consult the resource
health reference for readiness, generation, provisioning, and lifecycle behavior.
