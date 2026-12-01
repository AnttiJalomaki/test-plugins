# Helm and Operations

## Images, registries, and chart delivery

### Helm image registry migration

Source batch: `1.1.0`.

The Helm chart now pulls the operator image from `ghcr.io/external-secrets/external-secrets` by default. Update image overrides and registry allowlists that reference `oci.external-secrets.io/external-secrets/external-secrets`.

### Shared image registry and override compatibility

Source batches: `2026-09-external-secrets-external-secrets-release-notes`, `2026-10-external-secrets-external-secrets-release-notes`.

Set `global.imageRegistry` in the External Secrets chart values to configure a shared container registry.

```yaml
global:
  imageRegistry: registry.example.com
```

The v2.12.0 chart reverts the v2.11.0 change to image registry handling, restoring the earlier behavior for registry overrides. [Image registry revert](https://github.com/external-secrets/external-secrets/pull/6996)

### Flux OCI chart layer selection

Source batch: `2.2.0`.

When upgrading a Flux `OCIRepository` for the operator's Helm chart, configure it to extract the Helm chart content layer.

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: eso-oci
spec:
  interval: 1m0s
  provider: generic
  ref:
    tag: 2.2.0
  url: oci://ghcr.io/external-secrets/charts/external-secrets
  layerSelector:
    mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
    operation: extract
```

### UBI and BoringSSL images

Source batch: `github-releases`.

The v2.10.0 release publishes `ghcr.io/external-secrets/external-secrets:v2.10.0-ubi` and `ghcr.io/external-secrets/external-secrets:v2.10.0-ubi-boringssl` for deployments that need the UBI or UBI with BoringSSL image.

## Pod and deployment configuration

### Global Helm deployment values

Source batch: `1.2.0`.

The Helm chart supports global values for deployment settings shared by its components.

### Helm init containers

Source batch: `0.19.0`.

The Helm chart supports adding init containers to the operator pod.

### Helm user namespace control

Source batch: `1.3.0`.

The Helm chart exposes Kubernetes' `hostUsers` setting. Set it to `false` to run a pod in a separate user namespace.

### Helm host aliases

Source batch: `2.0.0`.

The Helm chart supports `hostAliases` for adding custom hostname-to-IP mappings to pod `/etc/hosts` files.

### Helm component names

Source batch: `2.7.0`.

The chart truncates component names to fit the 63-character DNS label limit. Long component names can render differently after an upgrade.

### Helm pod scheduler and runtime class

Source batch: `2.9.0-update-2`.

The Helm chart supports optional `schedulerName` and `runtimeClassName` settings for its pods, so you can select a custom scheduler or a Kubernetes RuntimeClass.

### OpenShift security context

Source batch: `helm-values`.

`compatibility.openshift.adaptSecurityContext` defaults to `auto`, which applies OpenShift-compatible security context settings when the chart detects the platform. Use `force` to apply them unconditionally or `disabled` to preserve the configured settings.

## CRD installation and controller processing

### ClusterGenerator processing in Helm

Source batch: `0.20.0`.

Set the Helm value `processClusterGenerator` to control whether the controller processes ClusterGenerators.

```yaml
processClusterGenerator: false
```

### Disabling resource reconcilers

Source batches: `1.2.0`, `operations-and-security`.

A controller flag enables or disables SecretStore reconciliation.

For deployments that configure the core controller directly, pass the flags for the resource types you want it to ignore.

```text
--enable-cluster-external-secret-reconciler=false
--enable-cluster-store-reconciler=false
--enable-secret-store-reconciler=false
--enable-push-secret-reconciler=false
```

### Per-kind CRD installation

Source batch: `helm-values`.

When disabling a `crds.create…` value, also disable the matching top-level `process…` value. The ClusterSecretStore processing switch is named `processClusterStore`.

```yaml
crds:
  createClusterSecretStore: false
processClusterStore: false
```

### ExternalSecret write permissions for ClusterExternalSecret

Source batch: `2.5.0`.

The Helm chart grants write permissions on `externalsecrets` only when `processClusterExternalSecret` is enabled. Disabling ClusterExternalSecret processing also removes those write permissions from the chart's RBAC.

```yaml
processClusterExternalSecret: false
```

### Namespace cleanup permissions

Source batch: `helm-values`.

`processClusterExternalSecret: true` grants the controller `update` and `patch` on namespaces so it can manage finalizers during namespace deletion.

### Helm caching with separately managed CRDs

Source batch: `2.9.0-update-2`.

The Helm chart preserves the controller's cache setting when CRD installation is disabled.

### SecretStore requeue interval in Helm

Source batch: `2.7.0`.

Set the Helm value `storeRequeueInterval` to control how often the controller requeues secret stores.

### Certificate controller with externally installed CRDs

Source batch: `helm-values`.

The certificate controller defaults to watching CRDs and validating webhook configurations carrying the `external-secrets.io/component` label. Set `certController.enablePartialCache: false` if its CRDs were installed without that label.

### Certificate controller RBAC

Source batch: `2.7.0`.

The Helm chart restricts the certificate controller's CRD and Secret permissions to the managed CRDs and the webhook Secret.

## Controller permissions and role aggregation

### Conditional service account token permissions

Source batch: `2.5.0`.

The Helm chart now renders the `create` permission on `serviceaccounts/token` conditionally. If your stores or generators rely on Kubernetes TokenRequests, check that the rendered RBAC grants this permission to the controller.

### TokenRequests for selected service accounts

Source batch: `helm-values`.

To restrict TokenRequests, set `rbac.serviceAccountTokenCreate: false`. Use a Role and RoleBinding to grant the controller `create` on `serviceaccounts/token` for each service account referenced by a SecretStore, using the account name in `resourceNames`.

### Namespace-scoped permissions and their default namespace

Source batches: `2.5.0`, `operations-and-security`.

With `scopedRBAC: true`, an omitted `scopedNamespace` defaults to the Helm release namespace.

```yaml
scopedRBAC: true
```

Use `scopedNamespace` to select the reconciliation namespace and `scopedRBAC: true` to grant namespace-scoped permissions. Enabling scoped RBAC also disables cluster-scoped controllers, including ClusterSecretStore and ClusterExternalSecret.

```yaml
scopedRBAC: true
scopedNamespace: payments
```

### Helm admin role aggregation

Source batch: `2.8.0`.

Set the Helm value `aggregateToAdmin` to `false` to disable aggregation of the chart’s permissions into the built-in Kubernetes `admin` ClusterRole.

### Built-in role aggregation and optional grants

Source batch: `operations-and-security`.

The Helm chart aggregates its permissions into the built-in `view` and `edit` roles by default, controlled by `rbac.aggregateToView` and `rbac.aggregateToEdit`. It also creates a ServiceBinding reader ClusterRole by default through `rbac.servicebindings.create`, while the `system:auth-delegator` grant is opt-in through `systemAuthDelegator`.

### UUID generator access

Source batch: `0.19.0`.

The operator's edit and view ClusterRoles now include permissions for UUID generator resources.

### Generic target permissions

Source batch: `helm-values`.

`genericTargets.enabled: true` grants the controller permission to create, update, and delete ConfigMaps. Add RBAC rules under `genericTargets.resources` for custom resource types.

```yaml
genericTargets:
  enabled: true
  resources:
    - apiGroup: argoproj.io
      resources: [applications]
      verbs: [get, list, watch, create, update, patch, delete]
```

## Webhook certificates and TLS

### Certificate controller revision history

Source batch: `0.15.0`.

The schema for the certificate controller’s `revisionHistoryLimit` setting was corrected.

### Validating webhook annotations

Source batch: `0.16.0`.

You can add custom annotations to the operator’s `ValidatingWebhookConfiguration` resources.

### Helm certificate algorithm selection

Source batch: `1.3.0`.

The Helm chart lets you choose the algorithm used for generated certificates.

### Dynamic SecretStore webhook failure policy

Source batch: `2.0.0`.

The SecretStore validating webhook now gets its `failurePolicy` dynamically. Check the live `ValidatingWebhookConfiguration` for the effective policy.

### ClusterSecretStore webhook failure policy

Source batch: `2.4.0`.

The Helm chart now sets `failurePolicy` on the validating webhook for `ClusterSecretStore`. This policy controls how the API server handles requests when the webhook call fails.

### Disabling the webhook

Source batch: `helm-values`.

When setting `webhook.create: false`, keep `crds.conversion.enabled: false` (the default) to avoid API server requests to the absent conversion endpoint.

### Webhook certificate management with cert-manager

Source batch: `helm-values`.

With `webhook.certManager.enabled: true`, a separately installed cert-manager issues and renews the webhook certificate, and `addInjectorAnnotations` defaults to `true` to annotate webhooks and CRDs for CA injection. If you set `webhook.certManager.cert.renewBefore`, make it longer than `webhook.lookaheadInterval`.

```yaml
webhook:
  certManager:
    enabled: true
    cert:
      issuerRef:
        kind: ClusterIssuer
        name: internal-ca
```

### Controller TLS security profile

Source batch: `github-releases`.

The TLS security profile now applies to the main External Secrets Operator deployment.

### TLS profile inheritance

Source batch: `helm-values`.

Set shared `tls.minVersion`, `tls.ciphers`, and `tls.curvePreferences` at the top level. Empty fields under `webhook.tls` and `certController.tls` inherit the corresponding shared values. Supply the minimum version as a string such as `"1.3"`, cipher suite names for TLS versions below 1.3 as a comma-separated string, and curves as an ordered YAML list.

### Configurable HTTP/2

Source batch: `0.20.0`.

HTTP/2 serving can be enabled or disabled.

## Health probes

### Main controller liveness and readiness

Source batches: `0.20.0`, `2.2.0`, `helm-values`.

The operator controller supports a Kubernetes liveness probe so the kubelet can restart an unresponsive controller.

The Helm chart supports a readiness probe for the main operator Deployment.

`readinessProbe.enabled: true` starts the main controller's health server even if liveness is disabled. Set its bind address and port through `livenessProbe.spec.address` and `livenessProbe.spec.port` in either case.

### Named ports for Helm probes

Source batch: `1.3.0`.

The Helm chart's probes reference named container ports. Preserve the names referenced by the probes when overriding container ports.

### Certificate controller and webhook liveness probes

Source batch: `2.4.0`.

In 2.4.1, the Helm chart supports liveness probes for the certificate controller and the webhook.

### Helm webhook startup probe

Source batch: `2.8.0`.

Configure `startupProbe` for the Helm chart’s webhook Deployment to give the webhook time to initialize before its liveness and readiness probes run.

## Leader election and admission availability

### Certificate controller leader election

Source batch: `2.1.0`.

The Helm chart exposes a flag to enable leader election for the certificate controller, so multiple replicas can elect a single active controller.

### Leader election ID

Source batch: `2.4.0`.

Pass `--leader-election-id=eso-team-a` to set the election ID for an HA deployment. Use the same ID across replicas that should elect a single leader and distinct IDs for independent elections in the same namespace.

### Leader election settings and lease timing

Source batches: `2.8.0`, `helm-values`.

Leader election lease timings are configurable, allowing deployments to tune how quickly another replica can take over.

With `leaderElect: true`, `leaderElectionID` selects the lease name and defaults to `external-secrets-controller`. The controller defaults for `leaderElectionLeaseDuration`, `leaderElectionRenewDeadline`, and `leaderElectionRetryPeriod` are `15s`, `10s`, and `2s` respectively, and the renewal deadline must be shorter than the lease duration.

### Helm leader election RBAC

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Set `rbac.leaderElection.create` to `false` in the v2.12.0 chart to omit chart-managed leader election RBAC. If leader election is enabled, grant the controller the lease permissions separately. [Leader election RBAC toggle](https://github.com/external-secrets/external-secrets/pull/6950)

```yaml
leaderElect: true
rbac:
  leaderElection:
    create: false
```

### Helm warning for multiple replicas

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.12.0, the Helm chart warns when configured with more than one controller replica and leader election disabled. [Helm replica warning](https://github.com/external-secrets/external-secrets/pull/7036)

### Webhook availability

Source batch: `operations-and-security`.

The chart defaults to one replica per component and disables PodDisruptionBudgets. With the default `webhook.failurePolicy: Fail`, an unavailable validating webhook can block writes subject to that webhook, so use multiple webhook replicas and a disruption budget when maintaining admission availability.

```yaml
webhook:
  replicaCount: 2
  podDisruptionBudget:
    enabled: true
    minAvailable: 1
```

### Percentage values for PodDisruptionBudgets

Source batch: `0.18.0`.

The Helm chart accepts percentage strings such as `"50%"` in its PodDisruptionBudget settings.

### Zero values in Helm PodDisruptionBudgets

Source batch: `2.6.0`.

The Helm chart now renders the PodDisruptionBudget spec when `minAvailable` or `maxUnavailable` is explicitly set to `0`.

## Monitoring and dashboards

### Missing Prometheus CRDs and ServiceMonitor rendering

Source batches: `0.20.0`, `helm-values`.

The Helm chart can control how it handles missing Prometheus CRDs when rendering monitoring resources.

With `serviceMonitor.enabled: true`, `serviceMonitor.renderMode: skipIfMissing` is the default and omits the ServiceMonitor when its CRD is absent. Use `failIfMissing` to make Helm fail when the ServiceMonitor CRD is absent, or `alwaysRender` to render the manifest without checking for the CRD.

### Secure metrics and access control

Source batches: `0.20.0`, `2.5.0`, `helm-values`.

The metrics endpoint supports HTTPS. Configure scrapers to use HTTPS when secure serving is enabled.

The metrics endpoint supports authentication and authorization. Configure the scraper with credentials that have permission to read the endpoint when access control is enabled.

Enable both flags under `metrics.listen` for RBAC-authenticated metrics, or use the same structure under `webhook.metrics.listen` or `certController.metrics.listen` for those deployments. Secure serving falls back to self-signed certificates if its certificate settings are missing or invalid.

```yaml
metrics:
  listen:
    secure:
      enabled: true
    auth:
      enabled: true
```

### Certificate controller metrics Service annotations

Source batch: `2.1.0`.

Annotations configured through Helm for the certificate controller's metrics Service now appear on that Service.

### Grafana secret readiness count

Source batch: `0.19.0`.

The Helm chart's Grafana dashboard displays the total number of secrets that are not ready.

### Grafana dashboard labels

Source batch: `0.20.0`.

Add extra labels to the chart's dashboard resources so multiple Grafana instances can discover the same dashboard.

### Grafana dashboard ConfigMap namespace

Source batch: `2026-09-external-secrets-external-secrets-release-notes`.

The Helm chart can place the Grafana dashboard ConfigMap in a chosen namespace. Select a namespace watched by the Grafana dashboard sidecar. [Dashboard namespace change](https://github.com/external-secrets/external-secrets/pull/6920)
