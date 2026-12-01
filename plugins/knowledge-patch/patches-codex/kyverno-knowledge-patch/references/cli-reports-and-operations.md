# CLI, Reports, and Operations

## Local policy evaluation, bundles, and output

### CLI policy evaluation (1.14.0)

The CLI supports `ValidatingPolicy` and `ImageValidatingPolicy`. A `ValidatingPolicy` can evaluate arbitrary JSON as `object`, such as the stages and commands of a parsed Dockerfile in CI.

### CLI policy coverage (1.18.0)

`kyverno apply` and `kyverno test` now cover cleanup policies, HTTP and Envoy authorization policies, and `mutateExisting` rules in `MutatingPolicy`. The CLI also adds `--exceptions-with-policies` for supplying exceptions alongside policies.

### OCI policy bundles (2026-11-kyverno-kyverno-release-notes)

Package CEL policies in OCI bundles for `kyverno apply` and `kyverno test`. Use `kyverno oci validate` for CEL-aware bundle validation, `kyverno oci inspect` to examine a bundle, and `kyverno oci resolve` to resolve its policy sets, which are named in the bundle descriptor.

### JSON document mutation (2026-11-kyverno-kyverno-release-notes)

Use `MutatingPolicy` in JSON mode to patch arbitrary JSON documents.

### Namespaced validation in the CLI (2026-10-kyverno-kyverno-release-notes)

The CLI now resolves the match constraints of `NamespacedValidatingPolicy` when evaluating policies locally.

### Skipped generation in CLI tests (2026-10-kyverno-kyverno-release-notes)

`kyverno test` now retains `skip` results from `GeneratingPolicy` evaluations, so test expectations can assert them.

### Live namespace lookup in the CLI (2026-11-kyverno-kyverno-release-notes)

With `--cluster`, the CLI's CEL engines resolve Namespace objects from the live cluster.

### Apply output destinations (2026-11-kyverno-kyverno-release-notes)

Use `--output-file` or `--output-dir` to choose where `kyverno apply` writes mutated manifests.

```bash
kyverno apply mutate.yaml --resource deployment.yaml --output-file patched.yaml
```

### Machine-readable version output (2026-11-kyverno-kyverno-release-notes)

`kyverno version` supports JSON and YAML output for scripts.

### Decision traces (2026-11-kyverno-kyverno-release-notes)

Use the CLI's `--explain` flag to inspect policy decisions. The admission controller can log decision traces when tracing is enabled.

## Report APIs, filtering, and initialization

### Policy reports for CEL policies (1.14.0)

`ValidatingPolicy` and `ImageValidatingPolicy` emit `PolicyReport` results. For image validation, filter on `results[].source: KyvernoImageValidatingPolicy` and use the report's `scope` or owner references to identify the evaluated resource.

### OpenReports API group (1.15.0)

Policy reporting supports the `openreports.io` API group, including in Reports Server and Policy Reporter. Point report consumers at the new group when adopting it, since `wgpolicyk8s.io` is slated for deprecation.

### `MutatingPolicy` reports (1.15.0-update-2)

`MutatingPolicy` supports reporting through the Policy WG Reports API.

### Namespaced OpenReports output (2026-11-kyverno-kyverno-release-notes)

The CLI emits namespaced OpenReports resources with `kind: Report`. Update scripts that filter the CLI's report output by kind.

### Per-policy report suppression (1.16.0)

Add the `reports.kyverno.io/disabled` label to a `ClusterPolicy`, CEL policy, `ValidatingAdmissionPolicy`, or `MutatingAdmissionPolicy` to suppress ephemeral reports and PolicyReports independently of enforcement. Any label value works, and removing the label resumes reporting.

```yaml
metadata:
  labels:
    reports.kyverno.io/disabled: "true"
```

### Report result filtering (1.17.0)

Use the `--allowedResults` flag to select which outcomes Kyverno stores in policy reports, such as storing only failures.

### Initialization without report CRDs (2026-09-kyverno-kyverno-release-notes)

When report CRDs are absent, `kyverno-init` skips the report-related step and continues initialization.

### Circuit breaker for background-scan reports (2026-09-kyverno-kyverno-release-notes)

The ephemeral reports circuit breaker now monitors reports produced by background scans.

## Metrics and Kubernetes Events

### CEL policy execution metrics (1.16.0)

Collect Prometheus histogram series ending in `_bucket`, `_sum`, and `_count` for these policy execution metrics:

- `kyverno_validating_policy_execution_duration_seconds`
- `kyverno_mutating_policy_execution_duration_seconds`
- `kyverno_generating_policy_execution_duration_seconds`
- `kyverno_image_validating_policy_execution_duration_seconds`

Filter by labels including `policy_name`, `policy_background_mode`, `resource_kind`, `resource_namespace`, `resource_request_operation`, and `result`, and use `execution_cause` to distinguish `admission_request` from `background_scan`. The validating-policy histogram also has `policy_validation_mode` (`enforce` or `audit`).

### Prometheus filters for validation outcomes (1.16.0-update-2)

The validating-policy execution histogram uses uppercase `PASS` and `FAIL` for its `result` label. Query the histogram's `_count` series to measure failed policy evaluations per second over the last five minutes.

```promql
rate(kyverno_validating_policy_execution_duration_seconds_count{result="FAIL"}[5m])
```

### Kubernetes Events for CEL policies (1.16.0)

CEL policies emit Kubernetes Events for passes, violations, evaluation errors, and compile or load issues. Use `kubectl get events` to inspect the policy and resource context.

### Success event filtering (1.18.0)

Set `successEventActions` in the ConfigMap to select which policy success actions emit Kubernetes Events.

### TLS for metrics (1.18.0)

The `/metrics` endpoint supports TLS for HTTPS scraping.

## Helm deployment, policy charts, and controller operations

### Helm upgrade (1.16.0)

Use Helm chart `3.6.0` for Kyverno 1.16.0.

```bash
helm repo update
helm upgrade --install kyverno kyverno/kyverno -n kyverno --version 3.6.0
```

### Helm upgrade (1.17.0)

Use Helm chart `3.7.0` for Kyverno 1.17.0.

```bash
helm repo update
helm upgrade --install kyverno kyverno/kyverno -n kyverno --version 3.7.0
```

### Helm upgrade (2026-10-kyverno-kyverno-release-notes)

Use Helm chart `3.9.2` to upgrade to Kyverno `v1.19.2` and pick up its security fixes.

### Policies Helm chart customization (1.18.0)

The policies Helm chart supports exclusions for `ValidatingPolicy` by namespace, subject, resource rule, or match condition. It also supports `auditAnnotation` configuration and per-policy annotation overrides.

### Pod Security Standards and user namespaces (2026-10-kyverno-kyverno-release-notes)

The policies Helm chart and the legacy `validate.podSecurity` rule now account for Pods that use user namespaces when applying Pod Security Standards.

### Pod Security Standards chart (2026-11-kyverno-kyverno-release-notes)

The policies chart can select the Pod Security Admission version and includes the Baseline `disallow-host-probes` policy. Its Restricted CEL policies require dropping capability `ALL` and reject Pod-level `runAsNonRoot: false`.

### Controller lifecycle hooks (2026-11-kyverno-kyverno-release-notes)

The Helm chart supports configurable container lifecycle hooks for all controllers.

### Admission controller autoscaling (1.18.0)

The admission controller supports memory-based scaling through a Horizontal Pod Autoscaler.

### UpdateRequest cleanup TTL (2026-11-kyverno-kyverno-release-notes)

Configure a cleanup TTL for `UpdateRequest` resources to control how long Kyverno retains them.

## Community patch support

### Community patch support window (1.18.0)

Community patches cover the current and immediately preceding minor releases, for roughly three months of support. Patches are limited to high and critical severity CVEs and other critical fixes.
