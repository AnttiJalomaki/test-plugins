# Kustomizations and Helm releases

## Helm defaults and release operations

### Helm 4 apply and health check defaults

Source batch: `2.8.0`.

Flux ships Helm 4 with server-side apply for new HelmReleases, explicit opt-in to server-side apply for existing releases, and kstatus health checks by default for all releases. Enable the helm-controller `UseHelm3Defaults` feature gate to restore the previous defaults.

### Helm post-render strategy default

Source batch: `2.9.0`.

HelmReleases now default to `combined`, which includes chart hooks in post-rendering. Explicitly select `nohooks` before upgrading if hooks must remain outside post-rendering.

### Helm release retry strategy

Source batch: `2.7.0`.

HelmRelease supports the `RetryOnFailure` strategy for retrying failed release operations.

### Helm force replacement with server-side apply

Source batch: `2.9.4`.

Since Flux 2.8.6, helm-controller ignores force replacement when server-side apply is enabled for the release.

### Helm CRDs under the Create policy

Source batch: `2026-10-fluxcd-flux2-release-notes`.

In Flux 2.9.6, HelmRelease upgrades using server-side apply stop reapplying chart CRDs under the `Create` policy.

### Non-CRD objects in Helm chart CRD directories

Source batch: `2.9.4`.

Since Flux 2.8.8, helm-controller applies non-CRD objects in a chart's `crds/` directory without forcing the apply.

### Disable OCI Helm chart digest tracking

Source batch: `2.6.0`.

Enable the helm-controller `DisableChartDigestTracking` feature gate to stop appending OCI chart digests to chart versions. This keeps the original chart version available to charts that use it in resource labels.

### Literal Helm values references

Source batch: `2.9.0`.

Use literal mode in HelmRelease `spec.valuesFrom` to pass an entire ConfigMap or Secret key as a string, with the semantics of `helm install --set-literal`. This preserves content such as an `application.properties` file as a single chart value.

### HelmRelease resource inventory

Source batch: `2.8.0`.

Inspect `.status.inventory` on a HelmRelease to see the Kubernetes resources it manages.

### Helm artifact download timeout

Source batch: `2.9.4`.

Flux 2.8.8 made the helm-controller HTTP timeout for fetching artifacts configurable so a stalled download can time out.

## Health checks and dependency readiness

### CEL health checks for custom resources

Source batch: `2.5.0`.

With `wait: true`, a Flux Kustomization can use `spec.healthCheckExprs` to check the readiness of custom resources by API version and kind. This example gates dependent Kustomizations on the Ready condition of Cluster API clusters.

```yaml
spec:
  wait: true
  healthCheckExprs:
    - apiVersion: cluster.x-k8s.io/v1beta1
      kind: Cluster
      current: "status.conditions.exists(c, c.type == 'Ready' && c.status == 'True')"
```

### CEL health checks for Helm resources

Source batch: `2.8.0`.

A HelmRelease can use CEL health check expressions to define readiness for resources deployed by its chart.

### CEL health checks across resource kinds

Source batch: `2.9.0`.

Leave the health check entry's `kind` empty (`kind: ""`) to apply the expression across kinds in the specified API group. This works for Kustomizations and HelmReleases.

### CEL dependency readiness

Source batch: `2.7.0`.

Kustomization and HelmRelease can evaluate whether their Flux dependencies are ready using CEL expressions.

### Cancel outdated Kustomization health checks

Source batch: `2.7.0`.

Set `--feature-gates=CancelHealthCheckOnNewRevision=true` on kustomize-controller to cancel an ongoing health check when a new source revision arrives.

### Cancel active health checks when reconciliation inputs change

Source batch: `2.8.0`.

The opt-in `CancelHealthCheckOnNewRevision` gate now supports helm-controller, and both controllers can cancel active checks and immediately reconcile after a spec edit, a change to a referenced ConfigMap or Secret, or a request from `flux reconcile` or a Receiver. Flux records `HealthCheckCanceled` as the `Ready` condition reason.

On helm-controller, also enable `DefaultToRetryOnFailure` to allow canceled release operations to retry.

```text
--feature-gates=CancelHealthCheckOnNewRevision=true,DefaultToRetryOnFailure=true
```

## Referenced configuration and deletion

### Reconciliation on referenced ConfigMap and Secret changes

Source batch: `2.7.0`.

Label a referenced ConfigMap or Secret `reconcile.fluxcd.io/watch: Enabled` to trigger immediate reconciliation of the referencing object when it changes. Set `--watch-configs-label-selector=owner!=helm` on the relevant controller to watch references without adding that label.

- Kustomization watches `spec.postBuild.substituteFrom`, `spec.decryption.secretRef`, and both `spec.kubeConfig.secretRef` and `spec.kubeConfig.configMapRef`.
- HelmRelease watches `spec.valuesFrom` and both `spec.kubeConfig.secretRef` and `spec.kubeConfig.configMapRef`.
- Receiver watches `spec.secretRef`.

### Kustomization deletion policy

Source batch: `2.5.0-update-2`.

Flux 2.5 adds `Kustomization.spec.deletionPolicy` to control garbage collection of managed resources when the Kustomization is deleted.

### Wait for Kustomization resource deletion

Source batch: `2.6.0`.

Set `spec.deletionPolicy: WaitForTermination` to have the controller wait for all managed resources to be deleted before completing deletion of the Kustomization.

## Kustomization apply and build configuration

### Kustomization field ignore rules

Source batch: `2.9.0`.

Use `spec.ignore` to leave selected fields under another controller's ownership during server-side apply and drift detection.

```yaml
spec:
  ignore:
    - target:
        kind: Deployment
      paths:
        - /spec/replicas
```

### Custom apply stages in Kustomizations

Source batch: `2.8.0`.

Kustomize-controller supports custom server-side apply stages to control the order in which it applies resources.

### Field-manager overrides before dry runs

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Kustomize-controller adds `--override-manager-before-dry-run` to apply field-manager overrides before the server-side dry run.

### Optional Kustomize components

Source batch: `2.7.0`.

Set `Kustomization.spec.ignoreMissingComponents: true` to allow reconciliation when a listed Kustomize component is absent from the source.

### Partial Kustomization image overrides

Source batch: `2.9.4`.

Since Flux 2.9.3, a `spec.images` entry preserves fields already declared for the same image in the underlying `kustomization.yaml`. For example, an entry that sets only `newName` keeps the existing tag. The controller and `flux build kustomization` and `flux diff kustomization` use this behavior.

### Remote OpenAPI schemas

Source batch: `2.9.4`.

A Kustomization can point `spec.openapi.path` at a URL. Flux 2.9.2 restores this behavior after 2.9.1 failed to load schemas from URLs.

### Post-build substitution on Flux CRDs

Source batch: `2.9.4`.

Since Flux 2.9.1, the Flux CRDs carry `kustomize.toolkit.fluxcd.io/substitute: disabled`. This preserves literal `${...}` sequences in their schemas when a Kustomization applies the CRDs with post-build substitution enabled.

## SOPS decryption and redaction

### SOPS decryption for Kustomize components

Source batch: `2.5.0`.

Kustomization SOPS decryption also covers Kubernetes Secrets generated by Kustomize components.

### Global Age keys for SOPS

Source batch: `2.7.0`.

Kustomize-controller supports centrally managed Age keys for SOPS decryption across Kustomizations.

### Post-quantum Age decryption

Source batch: `2.9.0`.

Kustomize-controller can decrypt SOPS secrets encrypted with Age's post-quantum cipher.

### OpenBao and Vault workload identity

Source batch: `2.9.0`.

Kustomize-controller can exchange its own Kubernetes ServiceAccount token for OpenBao or Vault credentials for SOPS decryption.

### SOPS decryption with comment regexes

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Kustomizations can decrypt SOPS files encrypted using comment-based regular expressions.

### Default ServiceAccount for SOPS decryption

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Kustomize-controller resolves the default decryption ServiceAccount only when SOPS uses a cloud KMS or Vault backend. Kustomizations using only Age or PGP keys can decrypt with their keys alone.

### Redaction of substituted Secrets

Source batch: `2026-10-fluxcd-flux2-release-notes`.

In Flux 2.9.6, kustomize-controller extends SOPS error redaction to Secret values from `spec.postBuild.substituteFrom`. It masks values echoed by API validation errors in status conditions and events.
