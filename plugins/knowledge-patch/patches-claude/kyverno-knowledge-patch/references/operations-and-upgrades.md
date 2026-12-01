# Operations and Upgrades

## Legacy policy enforcement ends

(2026-11-kyverno-kyverno-release-notes)

Kyverno 1.20 stops running legacy `kyverno.io` policies, including `ClusterPolicy` and legacy cleanup policies, in admission, background processing, and reporting. Creates and spec updates are blocked, the legacy CRD schemas are retained and frozen, and old report results can remain after upgrading.

## Helm migration gate

(2026-11-kyverno-kyverno-release-notes)

Helm gates installs and upgrades by default when legacy policy resources remain and preserves their CRDs during pruning. Check for remaining legacy policies and orphaned webhook configurations before a GitOps or manifest-based upgrade.

## Legacy Go policy API removal

(2026-11-kyverno-kyverno-release-notes)

The legacy `kyverno.io` policy types and their generated clients have been removed from the Go API.

## Earlier legacy API deprecation plan

(1.17.0)

In 1.17.0, `ClusterPolicy` and `CleanupPolicy` were deprecated but remained functional. The release plan called for critical fixes only in 1.18 and 1.19, with removal planned for 1.20.

## Deprecation warnings for legacy APIs

(2026-09-kyverno-kyverno-release-notes)

Kyverno now emits deprecation warnings for legacy CRD versions and supports enforcing deprecation warnings in the CLI. Update legacy `v2beta1` manifests to a supported API version for the resource kind.

## Helm chart and Kyverno upgrade pairings

(1.16.0)

Use Helm chart `3.6.0` for Kyverno 1.16.0.

```bash
helm repo update
helm upgrade --install kyverno kyverno/kyverno -n kyverno --version 3.6.0
```

(1.17.0)

Use Helm chart `3.7.0` for Kyverno 1.17.0.

```bash
helm repo update
helm upgrade --install kyverno kyverno/kyverno -n kyverno --version 3.7.0
```

(2026-10-kyverno-kyverno-release-notes)

Use Helm chart `3.9.2` to upgrade to Kyverno `v1.19.2` and pick up its security fixes.

## Community patch support window

(1.18.0)

Community patches cover the current and immediately preceding minor releases, for roughly three months of support. Patches are limited to high and critical severity CVEs and other critical fixes.

## Admission controller autoscaling

(1.18.0)

The admission controller supports memory-based scaling through a Horizontal Pod Autoscaler.

## Initialization without report CRDs

(2026-09-kyverno-kyverno-release-notes)

When report CRDs are absent, `kyverno-init` skips the report-related step and continues initialization.

## Controller lifecycle hooks

(2026-11-kyverno-kyverno-release-notes)

The Helm chart supports configurable container lifecycle hooks for all controllers.

## Policies Helm chart customization

(1.18.0)

The policies Helm chart supports exclusions for `ValidatingPolicy` by namespace, subject, resource rule, or match condition. It also supports `auditAnnotation` configuration and per-policy annotation overrides.

## Pod Security Standards chart behavior

(2026-10-kyverno-kyverno-release-notes)

The policies Helm chart and the legacy `validate.podSecurity` rule now account for Pods that use user namespaces when applying Pod Security Standards.

(2026-11-kyverno-kyverno-release-notes)

The policies chart can select the Pod Security Admission version and includes the Baseline `disallow-host-probes` policy. Its Restricted CEL policies require dropping capability `ALL` and reject Pod-level `runAsNonRoot: false`.

## Legacy generation authorization and ownership

(2026-10-kyverno-kyverno-release-notes)

Legacy generate rules enforce authorization checks and namespace scope for cloning. Kyverno also protects the controller-owned labels that track generated resources.

## Generation label protection settings

(2026-11-kyverno-kyverno-release-notes)

Generation label protection is configurable, and its webhook honors `failurePolicy: Ignore`.

## UpdateRequest cleanup TTL

(2026-11-kyverno-kyverno-release-notes)

Configure a cleanup TTL for `UpdateRequest` resources to control how long Kyverno retains them.
