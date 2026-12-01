# Identity and Operations

## Cloud identities and ServiceAccounts

### Object-level workload identity

(2.6.0)

Enable the opt-in `ObjectLevelWorkloadIdentity` feature gate on the relevant controllers to use per-object cloud identities. Kustomization can use them for SOPS decryption through KMS, and OCIRepository and ImageRepository can use them for registry access.

### Object identity and token permissions

(2026-10-fluxcd-flux2-release-notes)

Flux 2.10 always enables object identity and retires the `ObjectLevelWorkloadIdentity` feature gate. If a controller relies on the default Flux RBAC to create ServiceAccount tokens, bind a ClusterRole granting `create` on `serviceaccounts/token` to that controller's ServiceAccount before upgrading. [Required RBAC](https://github.com/fluxcd/flux2/pull/6139)

### Workload identity for additional sources and providers

(2.7.0)

Set `Bucket.spec.serviceAccountName` for per-object authentication to S3, Azure Blob Storage, or Google Cloud Storage, or `GitRepository.spec.serviceAccountName` for Azure DevOps. Image automation can also authenticate to Azure DevOps with workload identity, and `Provider.spec.serviceAccountName` selects the per-object identity for Azure DevOps, Azure Event Hubs, and Google Pub/Sub notifications.

### Workload identity for Event Hubs notifications

(2.6.0)

Notification controller can use Azure Workload Identity to authenticate when sending notifications to Event Hubs.

### CodeCommit workload identity

(2.9.0)

Flux can use workload identity for CodeCommit GitRepository authentication and can bootstrap directly onto CodeCommit.

### Credential annotation changes on reconciliation

(2026-11-fluxcd-flux2-release-notes)

In Flux 2.10.1, controller reconciliation picks up changes to the ServiceAccount annotations `credential.auth.fluxcd.io/username` and `gcp.auth.fluxcd.io/workload-identity-provider` on the next reconcile.

### Default ServiceAccounts for providers

(2026-11-fluxcd-flux2-release-notes)

Source-controller, image-reflector-controller, and image-automation-controller look up the default ServiceAccount only for authentication providers that use one.

## Remote cluster authentication

### Workload identity for remote clusters

(2.7.0)

Set `spec.kubeConfig.configMapRef.name` on a Kustomization or HelmRelease to reference the authentication configuration for a remote EKS, AKS, or GKE cluster. Flux can authenticate to the remote cluster using a workload identity on the hub cluster.

### Remote cluster token audiences

(2026-10-fluxcd-flux2-release-notes)

Remote cluster authentication via `spec.kubeConfig.configMapRef` uses object identity. In the referenced ConfigMap's `data`, rename `audiences` to `credential.auth.fluxcd.io/audiences` and keep the configured audience value.

## GitHub App authentication

### GitHub App installation authentication

(2.5.0)

Source and image automation can authenticate to GitHub through an app installation. Select `--provider=github` when creating the Git source with `flux create source git` and set the GitRepository's `spec.secretRef.name` to the generated Secret.

```sh
flux create secret githubapp github-auth   --app-id=1   --app-installation-id=2   --app-private-key=/path/to/private-key.pem
```

### GitHub App installation lookup

(2.8.0)

Flux can discover the GitHub App installation ID from the Git repository's owner.

### Mutual TLS for GitHub App authentication

(2.7.0)

GitRepository supports mutual TLS when authenticating with a GitHub App.

### GitHub App client ID in generated Secrets

(2026-10-fluxcd-flux2-release-notes)

Pass `--app-client-id` to `flux create secret githubapp` to include the app's client ID in the generated Secret.

## Controller transport and generated credentials

### SPIFFE mTLS between controllers

(2026-10-fluxcd-flux2-release-notes)

Flux 2.10 adds SPIFFE-based mutual TLS for inter-controller traffic and an HTTPS port on controller Services. [Inter-controller mTLS](https://github.com/fluxcd/flux2/pull/6127)

### Basic authentication in generated Secrets

(2026-11-fluxcd-flux2-release-notes)

Supply both `--username` and `--password` when configuring basic authentication with `flux create secret`. The CLI rejects either flag on its own.

### Colons in registry passwords

(2026-11-fluxcd-flux2-release-notes)

`--registry-creds='user:pass:word'` accepts `pass:word` as the password.

## CLI inspection and resource selection

### Inspecting merged variables and values

(2.5.0-update-2)

Use `flux debug` to inspect the effective substitution variables for a Kustomization or the merged values for a HelmRelease. Both commands combine inline settings with values from referenced ConfigMaps and Secrets, and the output includes values read from Secrets.

```sh
flux debug kustomization my-app --show-vars
flux debug helmrelease my-app --show-values
```

### Reconciliation history in the CLI

(2.7.0)

Pass `--show-history` to `flux debug` to see reconciliation history.

### Showing reconciliation sources

(2.9.4)

Add `--show-source` to `flux get kustomizations` or `flux get helmreleases` to display the source in the listing.

### Using the kubeconfig context namespace

(2.9.4)

The global `--ns-follows-kube-context` flag makes the CLI use the active kubeconfig context's namespace. For example, run `flux get kustomizations --ns-follows-kube-context`.

### Negated status selectors

(2.9.4)

The `--status-selector` flag accepts `!=`. Run `flux get kustomizations --status-selector='ready!=true'` to exclude Kustomizations with `Ready=True`.

### Kubectl-style Flux resource arguments

(2026-10-fluxcd-flux2-release-notes)

The CLI accepts `TYPE/NAME` for Flux resource commands. For example, run `flux get kustomization/apps` or `flux reconcile kustomization/apps`.

## Plugins and CI

### CLI plugin management

(2.9.0)

Install catalog plugins with `flux plugin` and invoke them as `flux <plugin>`. Flux stores binaries in `~/fluxcd/plugins` and installs the latest version by default.

```sh
flux plugin search
flux plugin install schema@0.5.0
flux plugin list
flux plugin update schema
flux plugin uninstall schema
```

Pin an immutable binary with `flux plugin install schema@sha256:<digest>`.

### Plugin binary digests

(2026-10-fluxcd-flux2-release-notes)

Run `flux plugin search --digests` to see the SHA digests for each operating system and architecture in the catalog.

### Plugin catalog

(2.9.0)

Mirror declaratively copies Helm charts, OCI artifacts, and multi-architecture images between registries, with HTTP/S-to-OCI chart conversion, regex and semver filters, signature verification, and workload identity authentication. Schema validates manifests against JSON Schema and CEL using built-in Kubernetes, OpenShift, Gateway API, and Flux schemas or custom catalogs. The Operator plugin manages Flux Operator resources, traces GitOps objects, debugs ResourceSets, and installs agent skills.

### Schema validation in CI

(2.9.0-update-2)

Run the Schema plugin in CI through its workflow action or container image to validate Kubernetes manifests. [Schema plugin](https://github.com/fluxcd/flux-schema)

### Version file for the Flux CLI action

(2026-10-fluxcd-flux2-release-notes)

Set the Flux CLI action input `version-file: .flux-version` to select the CLI version from a file in the repository.

## Flux Operator environments and web UI

### Ephemeral pull and merge request environments

(2.5.0)

Flux Operator v0.14 can create, update, and delete application instances from ResourceSet definitions as GitHub pull requests or GitLab merge requests change state.

### Flux Operator web UI

(2.8.0)

Flux Operator includes a web UI for inspecting GitOps resources and workload health and triggering GitOps actions governed by Kubernetes RBAC. It supports OIDC single sign-on for multi-tenant clusters.

### Flux Operator delivery graphs

(2.8.0-update-2)

Use GitOps Graphs in the Flux Operator web UI to trace the delivery pipeline. The cluster dashboard shows sync statistics, and ResourceSets have a dedicated detail view.

### Flux web UI workload dashboard

(2.9.0)

Inspect Deployments, StatefulSets, DaemonSets, and CronJobs from their GitOps source through to their pods. The dashboard exposes reconciliation, rollout, and suspend or resume controls subject to Kubernetes RBAC through user impersonation.

### Pod rollout and image details

(2.9.0-update-2)

Use the workload dashboard's Pods tab to check rollout status and see which image each container is running.

### Flux web UI pod logs

(2.9.0)

Follow or snapshot logs across pods and containers in chronological order. The viewer supports negated filters and downloads, with access governed by Kubernetes RBAC through user impersonation.

### Structured pod logs

(2.9.0-update-2)

The Flux web UI log viewer pretty-prints JSON, detects and highlights log levels, and groups Go, Python, Node.js, and Java stack traces into collapsible entries.
