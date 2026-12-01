# CLI, Reports, Events, and Metrics

## Legacy CLI policy removal

(2026-11-kyverno-kyverno-release-notes)

The CLI removes legacy policy execution and authoring. Migrate legacy policy manifests to CEL policies before passing them to `kyverno apply` or `kyverno test`.

## JSON scan removal

(2026-11-kyverno-kyverno-release-notes)

The `json scan` command and test API support for `kyverno-json` are removed.

## CLI policy evaluation

(1.14.0)

The CLI supports `ValidatingPolicy` and `ImageValidatingPolicy`. A `ValidatingPolicy` can evaluate arbitrary JSON as `object`, such as the stages and commands of a parsed Dockerfile in CI.

## CLI policy coverage

(1.18.0)

`kyverno apply` and `kyverno test` now cover cleanup policies, HTTP and Envoy authorization policies, and `mutateExisting` rules in `MutatingPolicy`. The CLI also adds `--exceptions-with-policies` for supplying exceptions alongside policies.

## Namespaced validation in the CLI

(2026-10-kyverno-kyverno-release-notes)

The CLI now resolves the match constraints of `NamespacedValidatingPolicy` when evaluating policies locally.

## Live namespace lookup in the CLI

(2026-11-kyverno-kyverno-release-notes)

With `--cluster`, the CLI's CEL engines resolve Namespace objects from the live cluster.

## Skipped generation in CLI tests

(2026-10-kyverno-kyverno-release-notes)

`kyverno test` now retains `skip` results from `GeneratingPolicy` evaluations, so test expectations can assert them.

## OCI policy bundles

(2026-11-kyverno-kyverno-release-notes)

Package CEL policies in OCI bundles for `kyverno apply` and `kyverno test`. Use `kyverno oci validate` for CEL-aware bundle validation, `kyverno oci inspect` to examine a bundle, and `kyverno oci resolve` to resolve its policy sets, which are named in the bundle descriptor.

## JSON document mutation

(2026-11-kyverno-kyverno-release-notes)

Use `MutatingPolicy` in JSON mode to patch arbitrary JSON documents.

## Apply output destinations

(2026-11-kyverno-kyverno-release-notes)

Use `--output-file` or `--output-dir` to choose where `kyverno apply` writes mutated manifests.

```bash
kyverno apply mutate.yaml --resource deployment.yaml --output-file patched.yaml
```

## Machine-readable version output

(2026-11-kyverno-kyverno-release-notes)

`kyverno version` supports JSON and YAML output for scripts.

## Decision traces

(2026-11-kyverno-kyverno-release-notes)

Use the CLI's `--explain` flag to inspect policy decisions. The admission controller can log decision traces when tracing is enabled.

## Reports for validation, image validation, and mutation

(1.14.0)

`ValidatingPolicy` and `ImageValidatingPolicy` emit `PolicyReport` results. For image validation, filter on `results[].source: KyvernoImageValidatingPolicy` and use the report's `scope` or owner references to identify the evaluated resource.

(1.15.0-update-2)

`MutatingPolicy` supports reporting through the Policy WG Reports API.

## OpenReports consumers and CLI output

(1.15.0)

Policy reporting supports the `openreports.io` API group, including in Reports Server and Policy Reporter. Point report consumers at the new group when adopting it, since `wgpolicyk8s.io` is slated for deprecation.

(2026-11-kyverno-kyverno-release-notes)

The CLI emits namespaced OpenReports resources with `kind: Report`. Update scripts that filter the CLI's report output by kind.

## Report result filtering

(1.17.0)

Use the `--allowedResults` flag to select which outcomes Kyverno stores in policy reports, such as storing only failures.

## Per-policy report suppression

(1.16.0)

Add the `reports.kyverno.io/disabled` label to a `ClusterPolicy`, CEL policy, `ValidatingAdmissionPolicy`, or `MutatingAdmissionPolicy` to suppress ephemeral reports and PolicyReports independently of enforcement. Any label value works, and removing the label resumes reporting.

```yaml
metadata:
  labels:
    reports.kyverno.io/disabled: "true"
```

## Circuit breaker for background-scan reports

(2026-09-kyverno-kyverno-release-notes)

The ephemeral reports circuit breaker now monitors reports produced by background scans.

## Policy Events and success-action filtering

(1.16.0)

CEL policies emit Kubernetes Events for passes, violations, evaluation errors, and compile or load issues. Use `kubectl get events` to inspect the policy and resource context.

(1.18.0)

Set `successEventActions` in the ConfigMap to select which policy success actions emit Kubernetes Events.

## Execution metrics and result filters

(1.16.0)

Collect Prometheus histogram series ending in `_bucket`, `_sum`, and `_count` for these policy execution metrics:

- `kyverno_validating_policy_execution_duration_seconds`
- `kyverno_mutating_policy_execution_duration_seconds`
- `kyverno_generating_policy_execution_duration_seconds`
- `kyverno_image_validating_policy_execution_duration_seconds`

Filter by labels including `policy_name`, `policy_background_mode`, `resource_kind`, `resource_namespace`, `resource_request_operation`, and `result`, and use `execution_cause` to distinguish `admission_request` from `background_scan`. The validating-policy histogram also has `policy_validation_mode` (`enforce` or `audit`).

(1.16.0-update-2)

The validating-policy execution histogram uses uppercase `PASS` and `FAIL` for its `result` label. Query the histogram's `_count` series to measure failed policy evaluations per second over the last five minutes.

```promql
rate(kyverno_validating_policy_execution_duration_seconds_count{result="FAIL"}[5m])
```

## TLS for metrics

(1.18.0)

The `/metrics` endpoint supports TLS for HTTPS scraping.
