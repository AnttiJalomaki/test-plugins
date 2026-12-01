---
name: argo-cd-knowledge-patch
description: Argo CD
version: "3.6.3"
license: MIT
metadata:
  author: Nevaberry
---


# Argo CD compatibility guidance

Load this skill when upgrading Argo CD, configuring Applications and
ApplicationSets, changing repository rendering or hydration, integrating the
CLI or API, or diagnosing authorization, sync, and resource health behavior.
Use the quick reference below for common changes and the topic references for
the complete guidance, examples, and release-specific qualifications.

## Reference index

| Reference | Topics |
| --- | --- |
| [Applications, Projects, and Sync](references/applications-projects-and-sync.md) | Diff, apply, exclusions, sync windows, retries, rollback, destinations, hooks, and Application UI |
| [ApplicationSets and Generators](references/applicationsets-and-generators.md) | Generator inputs, Go templates, repository and pull request selection, OCI, Progressive Sync, namespaces, and controller settings |
| [CLI, API, and Extensions](references/cli-api-and-extensions.md) | Commands, authentication, proxies, API responses, extensions, and web endpoints |
| [Operations and Observability](references/operations-and-observability.md) | Support lifecycle, repo-server availability, Redis, health probes, profiling, tracing, and metrics |
| [Repositories, Rendering, and Hydration](references/repositories-rendering-and-hydration.md) | Helm, Kustomize, plugins, Git, OCI sources, integrity verification, Source Hydrator, and webhooks |
| [Resource Health and Actions](references/resource-health-and-actions.md) | Built-in checks, readiness and generation handling, operator resources, and workload actions |
| [Security, Identity, and RBAC](references/security-identity-and-rbac.md) | Permissions, Azure credentials, OIDC, Dex, TLS, and endpoint protections |

## Breaking changes and deprecations

### Application logs and managed-resource permissions

Argo CD enforces log RBAC by default. Grant roles that need Application logs
the `logs, get` permission for the relevant applications. Application-level
`update` and `delete` grants apply to the Application object itself by default;
grant actions on managed resources explicitly.

```csv
p, role:team-a, logs, get, team-a/*, allow
p, role:team-a, applications, update/apps/Deployment/team-a/storefront, team-a/*, allow
```

Application rollback has a dedicated RBAC permission, allowing rollback
access to be granted separately from sync access. In 3.4.15, 3.5.9, and 3.6.3,
a repository create request using upsert to overwrite an existing repository
requires `update` permission on that repository.

### Helm renderer and literal release names

Argo CD 3.5.0 moves the bundled renderer from Helm 3 to Helm 4, changing the
Helm major version used to render Application charts.

Argo CD 3.4.15, 3.5.9, and 3.6.3 pass `spec.source.helm.releaseName` to Helm
literally, including values from `.argocd-source.yaml`. To avoid manifest
generation failures, replace template expressions with valid Helm release
names of at most 53 characters, using lowercase letters, digits, hyphens, or
dots and starting and ending with a letter or digit.

```yaml
spec:
  source:
    helm:
      releaseName: storefront-prod
```

Argo CD 3.3.15, 3.4.10, and 3.5.4 ignore `helmGlobals.configHome` when
Kustomize renders Helm charts. If a build relies on a Helm plugin registered
through that directory, move the chart to a standard `http`, `https`, or `oci`
repository before upgrading.

### Comparison defaults and project destinations

Argo CD 3.6.0 defaults to Server-Side Diff for Applications using Server-Side
Apply and removes Structured Merge Diff. Server-Side Diff honors configured
impersonation. Argo CD 3.0 changes the built-in comparison defaults; check diff
output after upgrading installations that rely on implicit
`resource.compareoptions` settings.

Known interim resources are excluded by default. Check effective
`resource.exclusions` rules if a previously tracked resource disappears from
the Application view after upgrading. Managed resources can also be excluded
using a label selector.

In 3.4.14 and 3.5.8, a matching negated AppProject destination name or server
vetoes an allow rule. The reference includes destination rules that allow all
clusters except a specified sandbox API endpoint.

### CLI, API, and template compatibility

`argocd proj list` shows `SOURCE-INTEGRITY` in place of `SIGNATURE-KEYS`.
Using `--signature-keys` emits a deprecation warning.

Event-listing APIs return Argo CD's typed `EventList`; generated clients need
to account for the response type change. The web UI moves to React 19,
changing the runtime into which UI extensions load.

Argo CD 3.3.19, 3.4.13, and 3.5.7 exclude reserved cluster annotations from
ApplicationSet generator parameters. Use non-reserved annotations for values
consumed by ApplicationSet templates.

## Repository rendering quick reference

### OCI manifest bundles

Applications can pull manifest bundles using beta OCI source support. Put
the artifact tag in `targetRevision`; use `path: .` for manifests at its root.
Argo CD 3.3.15, 3.4.10, and 3.5.4 reject OCI manifests larger than 4 MiB.

```yaml
spec:
  source:
    repoURL: oci://registry.example.com/platform/storefront
    targetRevision: "1.2.3"
    path: .
```

### Helm values and Kustomize components

A Helm `valueFiles` entry can use a wildcard glob to load matching files.

```yaml
spec:
  source:
    helm:
      valueFiles:
        - 'values/*.yaml'
```

Set `ignoreMissingComponents: true` under `spec.source.kustomize` when a
shared Application template lists a component absent from some source paths.
Argo CD 3.6.2 fixes incomplete renders with that setting by including every
listed component that exists.

Argo CD supports adding Kustomize common labels to pod templates while preserving
selectors with `labelWithoutSelector: true` and `labelIncludeTemplates: true`.
The rendering reference contains the complete example.

### Plugin and generator inputs

Config Management Plugins receive variables configured with an empty value,
so scripts can distinguish an explicitly empty setting from an unset variable.
Manifest generators can read the Application project from
`ARGOCD_APP_PROJECT_NAME`. Directory sources support custom file extensions.

## ApplicationSets and sync quick reference

Pull request generators can supply custom `values` to Application templates
and filter pull requests by title. Git file generators can exclude files
matching an include pattern with `exclude: true`. The SCM provider generator
can filter repositories by archive status.

With Go templating enabled, `tpl` evaluates a string as a Go template.
Generators can expose `repository_id`, referenced as `{{ .repository_id }}`.
The OCI generator can generate Applications from a registry and supports GitHub
Container Registry webhooks.

A repository-not-found response can yield zero generated Applications for
that repository. An ApplicationSet that allows deletions can then remove its
previously generated Applications for that repository.

Progressive Sync supports ordered deletion for Applications with teardown
dependencies. It requests reconciliation through Application annotations;
ApplicationSet condition reasons and messages explain its current state.
The parent finalizer remains while child Applications are still terminating.

Sync windows can opt into AND matching across selector types and control
whether a running sync may continue past the permitted window. A failed sync
can pick up a newer revision on retry. The rollback dialog's prune option
removes resources absent from the revision being restored.

Server-side apply field-manager migration options control how Argo CD takes
over field ownership. Syncs using `ServerSideApply=true` skip
`kubectl auth reconcile` for Kubernetes RBAC resources. With `Replace=true` and
`RespectIgnoreDifferences=true`, desired values outside ignore rules are kept.

Read `status.resourcesCount` for the total ApplicationSet resource count when
the status resource list is capped. Use **Preview Apps** to inspect generated
Applications. ApplicationSets outside the Argo CD namespace are stable.

## Hydration and integrity quick reference

Set `spec.sourceHydrator.syncSource.repoURL` to use a separate repository for
hydrated manifests. The UI supports the input repository field at
`spec.sourceHydrator.drySource.repoURL`. Repository credential templates can
supply Git credentials to Source Hydrator.

Source Hydrator supports commit-message templates, records commit provenance,
and can preserve destination files it did not generate. Its README template
is managed through `argocd-cm`; hydration queue concurrency is configurable.

Argo CD can verify source integrity, with CLI configuration support. Source
Hydrator dry-source verification is an alpha feature requiring opt-in.
Signing generated hydration commits is an alpha feature in 3.6.

Git webhooks consider `sourceHydrator` fields when matching repository changes.
Bitbucket Server webhooks honor `argocd.argoproj.io/manifest-generate-paths`.
Harbor and Docker Hub webhooks can trigger refreshes; Helm OCI Applications
are matched to registry events using both `repoURL` and `chart`.

## CLI and operations quick reference

| Task | Supported command or behavior |
| --- | --- |
| Compare using server-side dry runs | `argocd app diff` supports server-side diff |
| Retrieve one managed resource | `argocd app get-resource` |
| Prompt for a password to hash | Run `argocd account bcrypt` without `--password` |
| Select an ApplicationSet namespace | `argocd appset get storefront --appset-namespace team-a` |
| Configure the local OAuth2 callback host | `argocd login argocd.example.com --sso --sso-host localhost` |
| Register a cluster API proxy | `argocd cluster add staging --server-proxy-url http://proxy.example.com:3128` |
| Match gzip cache compression | `argocd --core --redis-compress gzip app resources storefront` |
| Run a CLI plugin | Put executable `argocd-report` on `PATH`, then run `argocd report` |
| Export without resource status | `argocd admin export` can omit resource `status` fields |

Kubernetes port forwarding and pod exec use WebSockets; proxies on those
paths need to pass WebSocket upgrades. The terminal WebSocket endpoint
accepts bearer-token authentication.

Configure Redis Sentinel with `REDIS_SENTINEL` and `REDIS_SENTINELMASTER`.
Redis keys can have a configurable prefix for distinct key spaces on a shared
instance. Managed resource health is stored in Redis by default; integrations
can read per-resource health from the Application resource tree.

Argo CD honors standard OTLP TLS and header environment settings and
supports certificates from `argocd-tls-certs-cm`. Repo-server also honors
`ARGOCD_REPO_SERVER_OTLP_HEADERS`; span sampling is configurable.
`argocd_app_info` exposes the Application operation phase for queries and alerts.

## Identity and health quick reference

Impersonation is beta and covers API server operations such as reading logs
and deleting resources. Strict enforcement can be disabled. Argo CD can use
Azure Workload Identity to authenticate to Git and OCI repositories. Entra
single sign-on can use it for OIDC client authentication.

Argo CD can renew an expired OIDC session when it has an identity-provider
refresh token. With `DEX_EXPAND_ENV` disabled, 3.3.19, 3.4.13, and 3.5.7
preserve literal dollar signs in Dex configuration. Redirecting sign-in to a
selected Dex connector is alpha in 3.6.

The resource-health reference lists built-in checks and workload actions,
including Job suspend, resume, and terminate actions. A Pod annotation can
make its health check ignore restart policy; this override is alpha in 3.6.
Argo CD reports which resources caused an Application's health to change.
