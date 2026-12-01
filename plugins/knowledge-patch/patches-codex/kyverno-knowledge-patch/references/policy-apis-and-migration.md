# Policy APIs and Migration

## Legacy migration and removed interfaces

### Legacy policy enforcement ends (2026-11-kyverno-kyverno-release-notes)

Kyverno 1.20 stops running legacy `kyverno.io` policies, including `ClusterPolicy` and legacy cleanup policies, in admission, background processing, and reporting. Creates and spec updates are blocked, the legacy CRD schemas are retained and frozen, and old report results can remain after upgrading.

### Helm migration gate (2026-11-kyverno-kyverno-release-notes)

Helm gates installs and upgrades by default when legacy policy resources remain and preserves their CRDs during pruning. Check for remaining legacy policies and orphaned webhook configurations before a GitOps or manifest-based upgrade.

### Legacy Go policy API removal (2026-11-kyverno-kyverno-release-notes)

The legacy `kyverno.io` policy types and their generated clients have been removed from the Go API.

### Legacy CLI policy removal (2026-11-kyverno-kyverno-release-notes)

The CLI removes legacy policy execution and authoring. Migrate legacy policy manifests to CEL policies before passing them to `kyverno apply` or `kyverno test`.

### JSON scan removal (2026-11-kyverno-kyverno-release-notes)

The `json scan` command and test API support for `kyverno-json` are removed.

### Deprecation warnings for legacy APIs (2026-09-kyverno-kyverno-release-notes)

Kyverno now emits deprecation warnings for legacy CRD versions and supports enforcing deprecation warnings in the CLI. Update legacy `v2beta1` manifests to a supported API version for the resource kind.

### Earlier legacy policy deprecation plan (1.17.0)

`ClusterPolicy` and `CleanupPolicy` were deprecated in 1.17 and remained functional. That release plan called for critical fixes only in 1.18 and 1.19, with removal planned for 1.20.

## API versions and namespace scope

### Stable CEL policy APIs (1.17.0)

Set `apiVersion: policies.kyverno.io/v1` for `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`, `DeletingPolicy`, their namespaced variants, and CEL `PolicyException`. `policies.kyverno.io/v1beta1` remains supported during the transition.

### Beta CEL policy APIs (1.16.0)

In 1.16.0, use `apiVersion: policies.kyverno.io/v1beta1` for `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `DeletingPolicy`, `ImageValidatingPolicy`, and the CEL `PolicyException`. These beta kinds can run alongside existing `ClusterPolicy` resources.

### Namespaced CEL policies (1.16.0)

In 1.16.0, use `NamespacedValidatingPolicy`, `NamespacedDeletingPolicy`, or `NamespacedImageValidatingPolicy` with `apiVersion: policies.kyverno.io/v1beta1` and set `metadata.namespace` to the namespace you want the policy to govern. In 1.16, use the cluster-scoped kinds for mutation and generation.

### Namespaced mutation and generation (1.17.0)

Set `metadata.namespace` on a `NamespacedMutatingPolicy` or `NamespacedGeneratingPolicy` to let namespace owners define mutation or generation scoped to that namespace.

### Mutation and cleanup namespace confinement (2026-10-kyverno-kyverno-release-notes)

Namespaced mutation and cleanup policies can only target resources in their own namespace.

## Validation and admission failure handling

### CEL `ValidatingPolicy` (1.14.0)

The `policies.kyverno.io/v1alpha1` `ValidatingPolicy` selects resources with `spec.matchConstraints` and evaluates CEL in `spec.validations` during admission and background scans. It can autogenerate rules for Pod controllers and generate a Kubernetes `ValidatingAdmissionPolicy` for enforcement by the API server.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: ValidatingPolicy
metadata:
  name: limit-deployment-replicas
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: [apps]
        apiVersions: [v1]
        operations: [CREATE]
        resources: [deployments]
  validations:
    - expression: object.spec.replicas <= 5
      message: Deployments may have at most five replicas
```

### Background scan triggers (1.14.0-update-2)

Creating or updating a `ValidatingPolicy` triggers a background scan of existing matching resources in addition to the periodic scans.

### Runtime errors in validating policies (2026-11-kyverno-kyverno-release-notes)

The `ValidatingPolicy` admission handler honors `failurePolicy: Ignore` when evaluation raises a runtime error.

## Mutation and background evaluation

### CEL `MutatingPolicy` (1.15.0)

Return an apply-configuration patch from CEL in `spec.mutations`. The policy can mutate existing resources in the background, run offline through the CLI, or generate a Kubernetes `MutatingAdmissionPolicy` with automatic bindings for API server enforcement.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: MutatingPolicy
metadata:
  name: label-deployments
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: [apps]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [deployments]
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >-
          Object{metadata: Object.metadata{labels: Object.metadata.labels{environment: "production"}}}
```

### `MutatingPolicy` background scan triggers (1.15.0-update-2)

Background scans for a `MutatingPolicy` can run when the policy is created or updated as well as on a periodic schedule.

### Background mutation match conditions (2026-10-kyverno-kyverno-release-notes)

Background `mutateExisting` evaluation now checks the `MutatingPolicy`'s `matchConditions` and skips mutation when those conditions fail.

### Mutation reinvocation (2026-10-kyverno-kyverno-release-notes)

Kyverno now preserves a `MutatingPolicy`'s configured reinvocation policy.

### Subresource matching (2026-11-kyverno-kyverno-release-notes)

`MutatingPolicy` resolves subresource triggers declared in `matchConstraints`. The CLI passes the resolved subresource to CEL policy evaluation.

## Generation, synchronization, and ownership

### CEL `GeneratingPolicy` (1.15.0)

Use `generator.Apply(namespace, resources)` in `spec.generate[].expression` to apply a list of Kubernetes objects to a target namespace. This policy copies the existing `default/regcred` Secret into each newly created namespace.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: GeneratingPolicy
metadata:
  name: clone-image-pull-secret
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: [v1]
        operations: [CREATE]
        resources: [namespaces]
  variables:
    - name: sourceSecret
      expression: resource.Get("v1", "secrets", "default", "regcred")
  generate:
    - expression: generator.Apply(object.metadata.name, [variables.sourceSecret])
```

### `GeneratingPolicy` loops (1.15.0-update-2)

Use CEL loops in `spec.generate[].expression` to generate resources for multiple items or target namespaces from a single policy.

### Synchronization for generated resources (2026-09-kyverno-kyverno-release-notes)

The `GeneratingPolicy` synchronization setting now carries through to its `UpdateRequest` resources. When synchronization is enabled, generated resources are recreated after repeated deletions.

### Existing-resource generation exclusions (2026-11-kyverno-kyverno-release-notes)

`GeneratingPolicy` honors wildcard entries in `excludeResourceRules` when `generateExisting` evaluates existing triggers.

### Generation synchronization for custom resources (2026-11-kyverno-kyverno-release-notes)

`GeneratingPolicy` synchronization now handles custom resources and multiple triggers, so downstream resources stay associated with the trigger that generated them.

### Legacy generation authorization and ownership (2026-10-kyverno-kyverno-release-notes)

Legacy generate rules enforce authorization checks and namespace scope for cloning. Kyverno also protects the controller-owned labels that track generated resources.

### Generation label protection settings (2026-11-kyverno-kyverno-release-notes)

Generation label protection is configurable, and its webhook honors `failurePolicy: Ignore`.

## Scheduled deletion and resource selection

### Scheduled CEL cleanup with `DeletingPolicy` (1.15.0)

Set a cron schedule in `spec.schedule` and use CEL conditions to select which existing resources to delete. This policy runs daily at 01:00 and deletes Pods older than 72 hours in namespaces labeled `environment: test`.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: DeletingPolicy
metadata:
  name: cleanup-old-test-pods
spec:
  schedule: '0 1 * * *'
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: [v1]
        operations: ['*']
        resources: [pods]
        scope: Namespaced
    namespaceSelector:
      matchLabels:
        environment: test
  conditions:
    - name: isOld
      expression: now() - object.metadata.creationTimestamp > duration('72h')
```

### `DeletingPolicy` variables (1.15.0-update-2)

Define reusable CEL expressions in `spec.variables` and reference them as `variables.<name>` in `spec.conditions`. This condition selects resources labeled `ephemeral: "true"`.

```yaml
spec:
  variables:
    - name: isEphemeral
      expression: >-
        has(object.metadata.labels) &&
        has(object.metadata.labels.ephemeral) &&
        object.metadata.labels.ephemeral == 'true'
  conditions:
    - name: ephemeral-only
      expression: variables.isEphemeral
```

### Cleanup across paginated results (2026-10-kyverno-kyverno-release-notes)

Deletion policies now process all pages when listing namespaced resources for cleanup.

### Resource filters for scheduled deletion (2026-11-kyverno-kyverno-release-notes)

The cleanup and deleting controllers honor the configured `resourceFilters` when selecting resources.

## Pod-controller and custom-workload autogeneration

### `MutatingPolicy` Pod controller autogeneration (1.15.0-update-2)

`MutatingPolicy` can autogenerate rules for Pod controllers from rules that match Pods.

### CEL autogeneration for custom workloads (2026-09-kyverno-kyverno-release-notes)

CEL policy autogeneration can now extend Pod rules to custom workload CRDs such as JobSet by extracting embedded Pod templates from the resource structure.

### Autogenerated admission rules for `NamespacedValidatingPolicy` (2026-09-kyverno-kyverno-release-notes)

The admission webhook now covers workloads matched by autogenerated `NamespacedValidatingPolicy` rules as well as the resources matched by the original rules.

### Pod-controller autogeneration toggle (2026-11-kyverno-kyverno-release-notes)

Pod-controller autogeneration can now be explicitly enabled or disabled in policy configuration.
