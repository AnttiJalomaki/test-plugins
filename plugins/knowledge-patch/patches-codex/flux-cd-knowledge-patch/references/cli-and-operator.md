# CLI and Flux Operator

## Plugins and CI integration

### CLI plugin management

Source batch: `2.9.0`.

Install catalog plugins with `flux plugin` and invoke them as `flux <plugin>`. Flux stores binaries in `~/fluxcd/plugins` and installs the latest version by default.

```sh
flux plugin search
flux plugin install schema@0.5.0
flux plugin list
flux plugin update schema
flux plugin uninstall schema
```

Pin an immutable binary with `flux plugin install schema@sha256:<digest>`.

### Plugin catalog

Source batch: `2.9.0`.

Mirror declaratively copies Helm charts, OCI artifacts, and multi-architecture images between registries, with HTTP/S-to-OCI chart conversion, regex and semver filters, signature verification, and workload identity authentication. Schema validates manifests against JSON Schema and CEL using built-in Kubernetes, OpenShift, Gateway API, and Flux schemas or custom catalogs. The Operator plugin manages Flux Operator resources, traces GitOps objects, debugs ResourceSets, and installs agent skills.

### Schema validation in CI

Source batch: `2.9.0-update-2`.

Run the Schema plugin in CI through its workflow action or container image to validate Kubernetes manifests. [Schema plugin](https://github.com/fluxcd/flux-schema)

### Plugin binary digests

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Run `flux plugin search --digests` to see the SHA digests for each operating system and architecture in the catalog.

### Version file for the Flux CLI action

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Set the Flux CLI action input `version-file: .flux-version` to select the CLI version from a file in the repository.

## Resource inspection and commands

### Inspecting merged variables and values

Source batch: `2.5.0-update-2`.

Use `flux debug` to inspect the effective substitution variables for a Kustomization or the merged values for a HelmRelease. Both commands combine inline settings with values from referenced ConfigMaps and Secrets, and the output includes values read from Secrets.

```sh
flux debug kustomization my-app --show-vars
flux debug helmrelease my-app --show-values
```

### Reconciliation history in the CLI

Source batch: `2.7.0`.

Pass `--show-history` to `flux debug` to see reconciliation history.

### Showing reconciliation sources

Source batch: `2.9.4`.

Add `--show-source` to `flux get kustomizations` or `flux get helmreleases` to display the source in the listing.

### Negated status selectors

Source batch: `2.9.4`.

The `--status-selector` flag accepts `!=`. Run `flux get kustomizations --status-selector='ready!=true'` to exclude Kustomizations with `Ready=True`.

### Using the kubeconfig context namespace

Source batch: `2.9.4`.

The global `--ns-follows-kube-context` flag makes the CLI use the active kubeconfig context's namespace. For example, run `flux get kustomizations --ns-follows-kube-context`.

### Kubectl-style Flux resource arguments

Source batch: `2026-10-fluxcd-flux2-release-notes`.

The CLI accepts `TYPE/NAME` for Flux resource commands. For example, run `flux get kustomization/apps` or `flux reconcile kustomization/apps`.

### Helm release storage namespace in the CLI

Source batch: `2.7.0`.

Pass `--storage-namespace` to `flux create hr` to choose where Helm stores the release records.

### ArtifactGenerator lifecycle commands

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Use `flux suspend artifact generator apps`, `flux resume artifact generator apps`, or `flux reconcile artifact generator apps` to manage reconciliation of the `apps` ArtifactGenerator.

### Trigger Receivers from the CLI

Source batch: `2.9.0`.

Use `flux trigger receiver` to invoke a Receiver webhook from the CLI or CI.

## Local builds and diffs

### In-memory Kustomization builds

Source batch: `2.9.4`.

Use `--in-memory-build` with `flux build kustomization` or `flux diff kustomization`. For example, run `flux diff kustomization apps --path ./apps --in-memory-build`.

### Diffing new Kustomizations

Source batch: `2.9.4`.

Use `flux diff kustomization apps --path ./apps --ignore-not-found` when the Kustomization has yet to be created on the cluster.

### Force annotations in CLI diffs

Source batch: `2.7.0`.

`flux diff` handles the `kustomize.toolkit.fluxcd.io/force: Enabled` annotation.

### Kustomization diff pruning exclusions

Source batch: `2026-10-fluxcd-flux2-release-notes`.

`flux diff kustomization` honors pruning exclusions when reporting deletions and stops processing after an error.

## Artifact packaging and CLI credentials

### Resolving symlinks in artifacts

Source batch: `2.9.4`.

Pass `--resolve-symlinks` to `flux build artifact` or `flux push artifact` to include symlink targets when packaging the artifact.

### Artifact symlink resolution in read-only directories

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Artifact packaging with `--resolve-symlinks` now works with read-only directories.

### Extra artifact ignore paths

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Pass `--add-ignore-paths='*.tmp'` to an artifact packaging command to exclude additional paths from the artifact.

### Credentials in artifact source URLs

Source batch: `2026-11-fluxcd-flux2-release-notes`.

`flux push artifact` strips embedded credentials from the source URL recorded for the artifact.

### Basic authentication in generated Secrets

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Supply both `--username` and `--password` when configuring basic authentication with `flux create secret`. The CLI rejects either flag on its own.

### Colons in registry passwords

Source batch: `2026-11-fluxcd-flux2-release-notes`.

`--registry-creds='user:pass:word'` accepts `pass:word` as the password.

## Flux Operator application automation

### Ephemeral pull and merge request environments

Source batch: `2.5.0`.

Flux Operator v0.14 can create, update, and delete application instances from ResourceSet definitions as GitHub pull requests or GitLab merge requests change state.

### In-cluster image updates with Flux Operator

Source batch: `2.7.0-update-2`.

Flux Operator ResourceSets support in-cluster image update automation for Gitless GitOps workflows. [Flux Operator documentation](https://fluxcd.control-plane.io/operator/resourcesets/image-automation/)

## Flux Operator web UI

### Flux Operator web UI

Source batch: `2.8.0`.

Flux Operator includes a web UI for inspecting GitOps resources and workload health and triggering GitOps actions governed by Kubernetes RBAC. It supports OIDC single sign-on for multi-tenant clusters.

### Flux Operator delivery graphs

Source batch: `2.8.0-update-2`.

Use GitOps Graphs in the Flux Operator web UI to trace the delivery pipeline. The cluster dashboard shows sync statistics, and ResourceSets have a dedicated detail view.

### Flux web UI workload dashboard

Source batch: `2.9.0`.

Inspect Deployments, StatefulSets, DaemonSets, and CronJobs from their GitOps source through to their pods. The dashboard exposes reconciliation, rollout, and suspend or resume controls subject to Kubernetes RBAC through user impersonation.

### Pod rollout and image details

Source batch: `2.9.0-update-2`.

Use the workload dashboard's Pods tab to check rollout status and see which image each container is running.

### Flux web UI pod logs

Source batch: `2.9.0`.

Follow or snapshot logs across pods and containers in chronological order. The viewer supports negated filters and downloads, with access governed by Kubernetes RBAC through user impersonation.

### Structured pod logs

Source batch: `2.9.0-update-2`.

The Flux web UI log viewer pretty-prints JSON, detects and highlights log levels, and groups Go, Python, Node.js, and Java stack traces into collapsible entries.
