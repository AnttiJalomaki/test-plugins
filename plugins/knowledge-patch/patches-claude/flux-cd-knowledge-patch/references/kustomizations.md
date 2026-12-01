# Kustomizations and Reconciliation

## Field ownership, apply stages, and image overrides

### Kustomization field ignore rules

(2.9.0)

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

(2.8.0)

Kustomize-controller supports custom server-side apply stages to control the order in which it applies resources.

### Field-manager overrides before dry runs

(2026-10-fluxcd-flux2-release-notes)

Kustomize-controller adds `--override-manager-before-dry-run` to apply field-manager overrides before the server-side dry run.

### Managed-fields API version migration

(2.9.4)

Flux 2.8.6 introduced the kustomize-controller flag `--feature-gates=MigrateAPIVersion=true` to migrate API versions recorded in resources' managed fields.

### Partial Kustomization image overrides

(2.9.4)

Since Flux 2.9.3, a `spec.images` entry preserves fields already declared for the same image in the underlying `kustomization.yaml`. For example, an entry that sets only `newName` keeps the existing tag. The controller and `flux build kustomization` and `flux diff kustomization` use this behavior.

## Readiness and canceling active health checks

### CEL health checks for custom resources

(2.5.0)

With `wait: true`, a Flux Kustomization can use `spec.healthCheckExprs` to check the readiness of custom resources by API version and kind. This example gates dependent Kustomizations on the Ready condition of Cluster API clusters.

```yaml
spec:
  wait: true
  healthCheckExprs:
    - apiVersion: cluster.x-k8s.io/v1beta1
      kind: Cluster
      current: "status.conditions.exists(c, c.type == 'Ready' && c.status == 'True')"
```

### CEL health checks across resource kinds

(2.9.0)

Leave the health check entry's `kind` empty (`kind: ""`) to apply the expression across kinds in the specified API group. This works for Kustomizations and HelmReleases.

### CEL dependency readiness

(2.7.0)

Kustomization and HelmRelease can evaluate whether their Flux dependencies are ready using CEL expressions.

### Cancel outdated Kustomization health checks

(2.7.0)

Set `--feature-gates=CancelHealthCheckOnNewRevision=true` on kustomize-controller to cancel an ongoing health check when a new source revision arrives.

### Cancel active health checks when reconciliation inputs change

(2.8.0)

The opt-in `CancelHealthCheckOnNewRevision` gate now supports helm-controller, and both controllers can cancel active checks and immediately reconcile after a spec edit, a change to a referenced ConfigMap or Secret, or a request from `flux reconcile` or a Receiver. Flux records `HealthCheckCanceled` as the `Ready` condition reason.

On helm-controller, also enable `DefaultToRetryOnFailure` to allow canceled release operations to retry.

```text
--feature-gates=CancelHealthCheckOnNewRevision=true,DefaultToRetryOnFailure=true
```

## Reconciliation from referenced configuration

### Reconciliation on referenced ConfigMap and Secret changes

(2.7.0)

Label a referenced ConfigMap or Secret `reconcile.fluxcd.io/watch: Enabled` to trigger immediate reconciliation of the referencing object when it changes. Set `--watch-configs-label-selector=owner!=helm` on the relevant controller to watch references without adding that label.

- Kustomization watches `spec.postBuild.substituteFrom`, `spec.decryption.secretRef`, and both `spec.kubeConfig.secretRef` and `spec.kubeConfig.configMapRef`.
- HelmRelease watches `spec.valuesFrom` and both `spec.kubeConfig.secretRef` and `spec.kubeConfig.configMapRef`.
- Receiver watches `spec.secretRef`.

## Deletion and reconciliation metrics

### Kustomization deletion policy

(2.5.0-update-2)

Flux 2.5 adds `Kustomization.spec.deletionPolicy` to control garbage collection of managed resources when the Kustomization is deleted.

### Wait for Kustomization resource deletion

(2.6.0)

Set `spec.deletionPolicy: WaitForTermination` to have the controller wait for all managed resources to be deleted before completing deletion of the Kustomization.

### Reconcile duration metrics for deleted objects

(2026-11-fluxcd-flux2-release-notes)

Kustomize-controller removes reconcile duration time series for objects that have been deleted.

## Components, schemas, and substitution

### Optional Kustomize components

(2.7.0)

Set `Kustomization.spec.ignoreMissingComponents: true` to allow reconciliation when a listed Kustomize component is absent from the source.

### Remote OpenAPI schemas

(2.9.4)

A Kustomization can point `spec.openapi.path` at a URL. Flux 2.9.2 restores this behavior after 2.9.1 failed to load schemas from URLs.

### Post-build substitution on Flux CRDs

(2.9.4)

Since Flux 2.9.1, the Flux CRDs carry `kustomize.toolkit.fluxcd.io/substitute: disabled`. This preserves literal `${...}` sequences in their schemas when a Kustomization applies the CRDs with post-build substitution enabled.

## SOPS keys, credentials, and redaction

### SOPS decryption for Kustomize components

(2.5.0)

Kustomization SOPS decryption also covers Kubernetes Secrets generated by Kustomize components.

### Global Age keys for SOPS

(2.7.0)

Kustomize-controller supports centrally managed Age keys for SOPS decryption across Kustomizations.

### Post-quantum Age decryption

(2.9.0)

Kustomize-controller can decrypt SOPS secrets encrypted with Age's post-quantum cipher.

### OpenBao and Vault workload identity

(2.9.0)

Kustomize-controller can exchange its own Kubernetes ServiceAccount token for OpenBao or Vault credentials for SOPS decryption.

### Default ServiceAccount for SOPS decryption

(2026-11-fluxcd-flux2-release-notes)

Kustomize-controller resolves the default decryption ServiceAccount only when SOPS uses a cloud KMS or Vault backend. Kustomizations using only Age or PGP keys can decrypt with their keys alone.

### SOPS decryption with comment regexes

(2026-10-fluxcd-flux2-release-notes)

Kustomizations can decrypt SOPS files encrypted using comment-based regular expressions.

### Redaction of substituted Secrets

(2026-10-fluxcd-flux2-release-notes)

In Flux 2.9.6, kustomize-controller extends SOPS error redaction to Secret values from `spec.postBuild.substituteFrom`. It masks values echoed by API validation errors in status conditions and events.

## Local builds and diffs

### In-memory Kustomization builds

(2.9.4)

Use `--in-memory-build` with `flux build kustomization` or `flux diff kustomization`. For example, run `flux diff kustomization apps --path ./apps --in-memory-build`.

### Diffing new Kustomizations

(2.9.4)

Use `flux diff kustomization apps --path ./apps --ignore-not-found` when the Kustomization has yet to be created on the cluster.

### Force annotations in CLI diffs

(2.7.0)

`flux diff` handles the `kustomize.toolkit.fluxcd.io/force: Enabled` annotation.

### Kustomization diff pruning exclusions

(2026-10-fluxcd-flux2-release-notes)

`flux diff kustomization` honors pruning exclusions when reporting deletions and stops processing after an error.
