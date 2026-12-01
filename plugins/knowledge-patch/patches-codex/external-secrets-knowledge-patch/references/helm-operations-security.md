# Helm, operations, and security

## Upgrade policy and support

### Current-minor support and upgrade cadence

*Attribution: operations-and-security.*

External Secrets Operator supports only its current minor release, with OS image rebuilds and Go dependency updates during that window, and guarantees Kubernetes support only for versions exercised by its test suite. Upgrade one minor at a time and check the tested Kubernetes version for each step.

### Kubernetes versions tested by operator release

*Attribution: stability-support.*

The support matrix lists Kubernetes 1.36 for ESO 2.9, 1.35–1.36 for 2.8, 1.35 for 2.7, and 1.34–1.35 for 2.0 through 2.6. For earlier upgrade steps, it lists 1.34 for 0.20.x through 1.3, 1.33 for 0.17.x through 0.19.x, 1.32 for 0.14.x through 0.16.x, and 1.19–1.31 for 0.10.x through 0.13.x. [Supported versions](https://external-secrets.io/latest/introduction/stability-support/#supported-versions)

### Compatibility guarantees

*Attribution: deprecation-policy.*

External Secrets Operator applies the nine Kubernetes deprecation rules to API objects and fields (including `.spec`, `.status`, and `.status.conditions[]`), enums and constants, controller CLI flags and environment variables, metrics, and `ExternalSecret` update mechanics. See the [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) and its [rules for metrics](https://kubernetes.io/docs/reference/using-api/deprecation-policy/#deprecating-a-metric).

### Helm, imports, and release artifacts

*Attribution: deprecation-policy.*

Breaking changes can occur at any time in Helm charts, source-code imports, the release process, container images (including multi-architecture builds), image signatures (including provenance, signing providers, and keys), OLM-specific builds, and other features or behavior outside the listed scope. These changes still follow the project's [deprecation process](https://github.com/external-secrets/external-secrets/blob/main/DEPRECATING.md).

### Deprecation notices and removal releases

*Attribution: operations-and-security.*

The component policy calls for announcing deprecations in the next release, using a minor bump in 0.x and a major bump from 1.x onward. The release notes give the expected removal timeline when applicable, and the release that removes the feature records its removal.

### Technical support channels

*Attribution: stability-support.*

The project offers deployment and upgrade assistance on a best-effort basis and provides security and bug fixes for supported versions. [Kubernetes Slack #external-secrets](https://kubernetes.slack.com/messages/external-secrets) · [GitHub Issues](https://github.com/external-secrets/external-secrets/issues) · [GitHub Discussions](https://github.com/external-secrets/external-secrets/discussions)

## Image registries, chart delivery, and release artifacts

### Helm image registry migration

*Attribution: 1.1.0.*

The Helm chart now pulls the operator image from `ghcr.io/external-secrets/external-secrets` by default. Update image overrides and registry allowlists that reference `oci.external-secrets.io/external-secrets/external-secrets`.

### Helm image registry

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

Set `global.imageRegistry` in the External Secrets chart values to configure a shared container registry.

```yaml
global:
  imageRegistry: registry.example.com
```

### Helm image registry compatibility

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

The v2.12.0 chart reverts the v2.11.0 change to image registry handling, restoring the earlier behavior for registry overrides. [Image registry revert](https://github.com/external-secrets/external-secrets/pull/6996)

### Flux OCI chart layer selection

*Attribution: 2.2.0.*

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

*Attribution: github-releases.*

The v2.10.0 release publishes `ghcr.io/external-secrets/external-secrets:v2.10.0-ubi` and `ghcr.io/external-secrets/external-secrets:v2.10.0-ubi-boringssl` for deployments that need the UBI or UBI with BoringSSL image.

### Native Apple Silicon releases

*Attribution: 1.1.0.*

Use the `darwin_arm64` release artifacts to run natively on Apple Silicon Macs.

## Pod configuration and component naming

### Global Helm deployment values

*Attribution: 1.2.0.*

The Helm chart supports global values for deployment settings shared by its components.

### Helm init containers

*Attribution: 0.19.0.*

The Helm chart supports adding init containers to the operator pod.

### Helm user namespace control

*Attribution: 1.3.0.*

The Helm chart exposes Kubernetes' `hostUsers` setting. Set it to `false` to run a pod in a separate user namespace.

### Helm host aliases

*Attribution: 2.0.0.*

The Helm chart supports `hostAliases` for adding custom hostname-to-IP mappings to pod `/etc/hosts` files.

### Helm pod scheduler and runtime class

*Attribution: 2.9.0-update-2.*

The Helm chart supports optional `schedulerName` and `runtimeClassName` settings for its pods, so you can select a custom scheduler or a Kubernetes RuntimeClass.

### Helm component names

*Attribution: 2.7.0.*

The chart truncates component names to fit the 63-character DNS label limit. Long component names can render differently after an upgrade.

### Certificate controller revision history

*Attribution: 0.15.0.*

The schema for the certificate controller’s `revisionHistoryLimit` setting was corrected.

### Restricted pod defaults and chart support

*Attribution: operations-and-security.*

The chart has targeted the restricted Pod Security profile since v0.8.2, with non-root containers, all capabilities dropped, and the `RuntimeDefault` seccomp profile. The chart is provided as-is, and the support policy excludes misconfiguration, including misconfiguration that causes a security incident.

### OpenShift security context

*Attribution: helm-values.*

`compatibility.openshift.adaptSecurityContext` defaults to `auto`, which applies OpenShift-compatible security context settings when the chart detects the platform. Use `force` to apply them unconditionally or `disabled` to preserve the configured settings.

## CRD installation, caches, and controller processing

### Per-kind CRD installation

*Attribution: helm-values.*

When disabling a `crds.create…` value, also disable the matching top-level `process…` value. The ClusterSecretStore processing switch is named `processClusterStore`.

```yaml
crds:
  createClusterSecretStore: false
processClusterStore: false
```

### SecretStore reconciliation and controller flags

*Attribution: 1.2.0; operations-and-security.*

A controller flag enables or disables SecretStore reconciliation.

For deployments that configure the core controller directly, pass the flags for the resource types you want it to ignore.

```text
--enable-cluster-external-secret-reconciler=false
--enable-cluster-store-reconciler=false
--enable-secret-store-reconciler=false
--enable-push-secret-reconciler=false
```

### ClusterGenerator processing in Helm

*Attribution: 0.20.0.*

Set the Helm value `processClusterGenerator` to control whether the controller processes ClusterGenerators.

```yaml
processClusterGenerator: false
```

### SecretStore requeue interval in Helm

*Attribution: 2.7.0.*

Set the Helm value `storeRequeueInterval` to control how often the controller requeues secret stores.

### Helm caching with separately managed CRDs

*Attribution: 2.9.0-update-2.*

The Helm chart preserves the controller's cache setting when CRD installation is disabled.

### Certificate controller with externally installed CRDs

*Attribution: helm-values.*

The certificate controller defaults to watching CRDs and validating webhook configurations carrying the `external-secrets.io/component` label. Set `certController.enablePartialCache: false` if its CRDs were installed without that label.

## Scoped RBAC, role aggregation, and target permissions

### Namespace-scoped controller permissions

*Attribution: operations-and-security.*

Use `scopedNamespace` to select the reconciliation namespace and `scopedRBAC: true` to grant namespace-scoped permissions. Enabling scoped RBAC also disables cluster-scoped controllers, including ClusterSecretStore and ClusterExternalSecret.

```yaml
scopedRBAC: true
scopedNamespace: payments
```

### Default namespace for scoped Helm RBAC

*Attribution: 2.5.0.*

With `scopedRBAC: true`, an omitted `scopedNamespace` defaults to the Helm release namespace.

```yaml
scopedRBAC: true
```

### ExternalSecret write permissions for ClusterExternalSecret

*Attribution: 2.5.0.*

The Helm chart grants write permissions on `externalsecrets` only when `processClusterExternalSecret` is enabled. Disabling ClusterExternalSecret processing also removes those write permissions from the chart's RBAC.

```yaml
processClusterExternalSecret: false
```

### Namespace cleanup permissions

*Attribution: helm-values.*

`processClusterExternalSecret: true` grants the controller `update` and `patch` on namespaces so it can manage finalizers during namespace deletion.

### UUID generator access

*Attribution: 0.19.0.*

The operator's edit and view ClusterRoles now include permissions for UUID generator resources.

### Helm admin role aggregation

*Attribution: 2.8.0.*

Set the Helm value `aggregateToAdmin` to `false` to disable aggregation of the chart’s permissions into the built-in Kubernetes `admin` ClusterRole.

### Built-in role aggregation and optional grants

*Attribution: operations-and-security.*

The Helm chart aggregates its permissions into the built-in `view` and `edit` roles by default, controlled by `rbac.aggregateToView` and `rbac.aggregateToEdit`. It also creates a ServiceBinding reader ClusterRole by default through `rbac.servicebindings.create`, while the `system:auth-delegator` grant is opt-in through `systemAuthDelegator`.

### Certificate controller RBAC

*Attribution: 2.7.0.*

The Helm chart restricts the certificate controller's CRD and Secret permissions to the managed CRDs and the webhook Secret.

### Generic target permissions

*Attribution: helm-values.*

`genericTargets.enabled: true` grants the controller permission to create, update, and delete ConfigMaps. Add RBAC rules under `genericTargets.resources` for custom resource types.

```yaml
genericTargets:
  enabled: true
  resources:
    - apiGroup: argoproj.io
      resources: [applications]
      verbs: [get, list, watch, create, update, patch, delete]
```

## Service account TokenRequest permissions

### Conditional service account token permissions

*Attribution: 2.5.0.*

The Helm chart now renders the `create` permission on `serviceaccounts/token` conditionally. If your stores or generators rely on Kubernetes TokenRequests, check that the rendered RBAC grants this permission to the controller.

### TokenRequests for selected service accounts

*Attribution: helm-values.*

To restrict TokenRequests, set `rbac.serviceAccountTokenCreate: false`. Use a Role and RoleBinding to grant the controller `create` on `serviceaccounts/token` for each service account referenced by a SecretStore, using the account name in `resourceNames`.

## Admission webhooks and certificate management

### Validating webhook annotations

*Attribution: 0.16.0.*

You can add custom annotations to the operator’s `ValidatingWebhookConfiguration` resources.

### Dynamic SecretStore webhook failure policy

*Attribution: 2.0.0.*

The SecretStore validating webhook now gets its `failurePolicy` dynamically. Check the live `ValidatingWebhookConfiguration` for the effective policy.

### ClusterSecretStore webhook failure policy

*Attribution: 2.4.0.*

The Helm chart now sets `failurePolicy` on the validating webhook for `ClusterSecretStore`. This policy controls how the API server handles requests when the webhook call fails.

### Disabling the webhook

*Attribution: helm-values.*

When setting `webhook.create: false`, keep `crds.conversion.enabled: false` (the default) to avoid API server requests to the absent conversion endpoint.

### Helm certificate algorithm selection

*Attribution: 1.3.0.*

The Helm chart lets you choose the algorithm used for generated certificates.

### Webhook certificate management with cert-manager

*Attribution: helm-values.*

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

## Probes and availability

### Controller liveness probe

*Attribution: 0.20.0.*

The operator controller supports a Kubernetes liveness probe so the kubelet can restart an unresponsive controller.

### Helm controller readiness probe

*Attribution: 2.2.0.*

The Helm chart supports a readiness probe for the main operator Deployment.

### Controller readiness without liveness

*Attribution: helm-values.*

`readinessProbe.enabled: true` starts the main controller's health server even if liveness is disabled. Set its bind address and port through `livenessProbe.spec.address` and `livenessProbe.spec.port` in either case.

### Named ports for Helm probes

*Attribution: 1.3.0.*

The Helm chart's probes reference named container ports. Preserve the names referenced by the probes when overriding container ports.

### Certificate controller and webhook liveness probes

*Attribution: 2.4.0.*

In 2.4.1, the Helm chart supports liveness probes for the certificate controller and the webhook.

### Helm webhook startup probe

*Attribution: 2.8.0.*

Configure `startupProbe` for the Helm chart’s webhook Deployment to give the webhook time to initialize before its liveness and readiness probes run.

### Webhook availability

*Attribution: operations-and-security.*

The chart defaults to one replica per component and disables PodDisruptionBudgets. With the default `webhook.failurePolicy: Fail`, an unavailable validating webhook can block writes subject to that webhook, so use multiple webhook replicas and a disruption budget when maintaining admission availability.

```yaml
webhook:
  replicaCount: 2
  podDisruptionBudget:
    enabled: true
    minAvailable: 1
```

### Percentage values for PodDisruptionBudgets

*Attribution: 0.18.0.*

The Helm chart accepts percentage strings such as `"50%"` in its PodDisruptionBudget settings.

### Zero values in Helm PodDisruptionBudgets

*Attribution: 2.6.0.*

The Helm chart now renders the PodDisruptionBudget spec when `minAvailable` or `maxUnavailable` is explicitly set to `0`.

## Leader election

### Leader election ID

*Attribution: 2.4.0.*

Pass `--leader-election-id=eso-team-a` to set the election ID for an HA deployment. Use the same ID across replicas that should elect a single leader and distinct IDs for independent elections in the same namespace.

### Leader election lease timing and Helm settings

*Attribution: 2.8.0; helm-values.*

With `leaderElect: true`, `leaderElectionID` selects the lease name and defaults to `external-secrets-controller`. The controller defaults for `leaderElectionLeaseDuration`, `leaderElectionRenewDeadline`, and `leaderElectionRetryPeriod` are `15s`, `10s`, and `2s` respectively, and the renewal deadline must be shorter than the lease duration.

Leader election lease timings are configurable, allowing deployments to tune how quickly another replica can take over.

### Certificate controller leader election

*Attribution: 2.1.0.*

The Helm chart exposes a flag to enable leader election for the certificate controller, so multiple replicas can elect a single active controller.

### Helm leader election RBAC

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Set `rbac.leaderElection.create` to `false` in the v2.12.0 chart to omit chart-managed leader election RBAC. If leader election is enabled, grant the controller the lease permissions separately. [Leader election RBAC toggle](https://github.com/external-secrets/external-secrets/pull/6950)

```yaml
leaderElect: true
rbac:
  leaderElection:
    create: false
```

### Helm warning for multiple replicas

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.12.0, the Helm chart warns when configured with more than one controller replica and leader election disabled. [Helm replica warning](https://github.com/external-secrets/external-secrets/pull/7036)

## Metrics and Grafana dashboards

### Secure metrics serving

*Attribution: 0.20.0.*

The metrics endpoint supports HTTPS. Configure scrapers to use HTTPS when secure serving is enabled.

### Metrics endpoint access control

*Attribution: 2.5.0.*

The metrics endpoint supports authentication and authorization. Configure the scraper with credentials that have permission to read the endpoint when access control is enabled.

### Metrics authentication settings

*Attribution: helm-values.*

Enable both flags under `metrics.listen` for RBAC-authenticated metrics, or use the same structure under `webhook.metrics.listen` or `certController.metrics.listen` for those deployments. Secure serving falls back to self-signed certificates if its certificate settings are missing or invalid.

```yaml
metrics:
  listen:
    secure:
      enabled: true
    auth:
      enabled: true
```

### Missing Prometheus CRDs and ServiceMonitor rendering

*Attribution: 0.20.0; helm-values.*

The Helm chart can control how it handles missing Prometheus CRDs when rendering monitoring resources.

With `serviceMonitor.enabled: true`, `serviceMonitor.renderMode: skipIfMissing` is the default and omits the ServiceMonitor when its CRD is absent. Use `failIfMissing` to make Helm fail when the ServiceMonitor CRD is absent, or `alwaysRender` to render the manifest without checking for the CRD.

### Certificate controller metrics Service annotations

*Attribution: 2.1.0.*

Annotations configured through Helm for the certificate controller's metrics Service now appear on that Service.

### Grafana secret readiness count

*Attribution: 0.19.0.*

The Helm chart's Grafana dashboard displays the total number of secrets that are not ready.

### Grafana dashboard labels

*Attribution: 0.20.0.*

Add extra labels to the chart's dashboard resources so multiple Grafana instances can discover the same dashboard.

### Grafana dashboard ConfigMap namespace

*Attribution: 2026-09-external-secrets-external-secrets-release-notes.*

The Helm chart can place the Grafana dashboard ConfigMap in a chosen namespace. Select a namespace watched by the Grafana dashboard sidecar. [Dashboard namespace change](https://github.com/external-secrets/external-secrets/pull/6920)

## TLS, HTTP serving, and network policies

### Controller TLS security profile

*Attribution: github-releases.*

The TLS security profile now applies to the main External Secrets Operator deployment.

### TLS profile inheritance

*Attribution: helm-values.*

Set shared `tls.minVersion`, `tls.ciphers`, and `tls.curvePreferences` at the top level. Empty fields under `webhook.tls` and `certController.tls` inherit the corresponding shared values. Supply the minimum version as a string such as `"1.3"`, cipher suite names for TLS versions below 1.3 as a comma-separated string, and curves as an ordered YAML list.

### Configurable HTTP/2

*Attribution: 0.20.0.*

HTTP/2 serving can be enabled or disabled.

### Component-specific NetworkPolicy resources

*Attribution: 2.8.0; operations-and-security.*

The Helm chart can render optional Kubernetes `NetworkPolicy` resources for the controller, webhook, and certificate controller under `networkPolicy`, `webhook.networkPolicy`, and `certController.networkPolicy` respectively. Populate their empty-by-default `egress` lists for DNS and the Kubernetes API server, and allow the core controller to reach the configured providers.

### Webhook, probe, and metrics ingress

*Attribution: operations-and-security.*

With restrictive ingress, allow the API server to reach the webhook on TCP 10250. For enabled endpoints, allow monitoring on TCP 8080 for each component and health probes on TCP 8082 for the core controller or TCP 8081 for the webhook and certificate controller.

## Image signatures, provenance, and SBOMs

### Keyless image verification

*Attribution: operations-and-security.*

Verify the image by digest and match both the issuer and workflow subject. This uses the Cosign interface and signing identity documented for the `v0.8.1` image.

```sh
repository=ghcr.io/external-secrets/external-secrets
digest=$(crane digest "$repository:v0.8.1")
image="$repository@$digest"
issuer=https://token.actions.githubusercontent.com
subject=https://github.com/external-secrets/external-secrets/.github/workflows/release.yml@refs/heads/main

COSIGN_EXPERIMENTAL=1 cosign verify "$image" |
  jq -e --arg issuer "$issuer" --arg subject "$subject"     'any(.[]; .optional.Issuer == $issuer and .optional.Subject == $subject)'
```

### SLSA provenance attestation

*Attribution: operations-and-security.*

For the same image digest, verify the `slsaprovenance` attestation, check its reported signer against the release identity, and decode the payload to inspect the build inputs and image digest.

```sh
COSIGN_EXPERIMENTAL=1 cosign verify-attestation --type slsaprovenance "$image" |
  jq '.payload | @base64d | fromjson'
```

### SPDX image SBOM

*Attribution: operations-and-security.*

The image SBOM is published as an `spdx` attestation. After verification and checking the signer, decode the attestation payload and parse its `predicate.Data` string as SPDX JSON.

```sh
COSIGN_EXPERIMENTAL=1 cosign verify-attestation --type spdx "$image" |
  jq '.payload | @base64d | fromjson | .predicate.Data | fromjson'
```
