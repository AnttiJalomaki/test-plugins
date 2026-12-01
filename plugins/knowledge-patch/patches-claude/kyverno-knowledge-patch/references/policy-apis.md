# Policy APIs and Exceptions

## Stable CEL policy APIs

(1.17.0)

Set `apiVersion: policies.kyverno.io/v1` for `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`, `DeletingPolicy`, their namespaced variants, and CEL `PolicyException`. `policies.kyverno.io/v1beta1` remains supported during the transition.

## Beta API compatibility

(1.16.0)

In 1.16.0, use `apiVersion: policies.kyverno.io/v1beta1` for `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `DeletingPolicy`, `ImageValidatingPolicy`, and the CEL `PolicyException`. In that release, these beta kinds can run alongside existing `ClusterPolicy` resources.

## Namespaced mutation and generation

(1.17.0)

Set `metadata.namespace` on a `NamespacedMutatingPolicy` or `NamespacedGeneratingPolicy` to let namespace owners define mutation or generation scoped to that namespace.

## Namespaced policy scope in 1.16.0

(1.16.0)

Use `NamespacedValidatingPolicy`, `NamespacedDeletingPolicy`, or `NamespacedImageValidatingPolicy` with `apiVersion: policies.kyverno.io/v1beta1` and set `metadata.namespace` to the namespace you want the policy to govern. In 1.16, use the cluster-scoped kinds for mutation and generation.

## Mutation and cleanup namespace confinement

(2026-10-kyverno-kyverno-release-notes)

Namespaced mutation and cleanup policies can only target resources in their own namespace.

## ValidatingPolicy matching, evaluation, and background scans

(1.14.0)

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

(1.14.0-update-2)

Creating or updating a `ValidatingPolicy` triggers a background scan of existing matching resources in addition to the periodic scans.

## Runtime errors in validating policies

(2026-11-kyverno-kyverno-release-notes)

The `ValidatingPolicy` admission handler honors `failurePolicy: Ignore` when evaluation raises a runtime error.

## MutatingPolicy patches, autogeneration, and background scans

(1.15.0)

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

(1.15.0-update-2)

`MutatingPolicy` can autogenerate rules for Pod controllers from rules that match Pods.

(1.15.0-update-2)

Background scans for a `MutatingPolicy` can run when the policy is created or updated as well as on a periodic schedule.

## Background mutation match conditions

(2026-10-kyverno-kyverno-release-notes)

Background `mutateExisting` evaluation now checks the `MutatingPolicy`'s `matchConditions` and skips mutation when those conditions fail.

## Mutation reinvocation

(2026-10-kyverno-kyverno-release-notes)

Kyverno now preserves a `MutatingPolicy`'s configured reinvocation policy.

## Subresource matching

(2026-11-kyverno-kyverno-release-notes)

`MutatingPolicy` resolves subresource triggers declared in `matchConstraints`. The CLI passes the resolved subresource to CEL policy evaluation.

## GeneratingPolicy resources and loops

(1.15.0)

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

(1.15.0-update-2)

Use CEL loops in `spec.generate[].expression` to generate resources for multiple items or target namespaces from a single policy.

## Generation synchronization and trigger associations

(2026-09-kyverno-kyverno-release-notes)

The `GeneratingPolicy` synchronization setting now carries through to its `UpdateRequest` resources. When synchronization is enabled, generated resources are recreated after repeated deletions.

(2026-11-kyverno-kyverno-release-notes)

`GeneratingPolicy` synchronization now handles custom resources and multiple triggers, so downstream resources stay associated with the trigger that generated them.

## Existing-resource generation exclusions

(2026-11-kyverno-kyverno-release-notes)

`GeneratingPolicy` honors wildcard entries in `excludeResourceRules` when `generateExisting` evaluates existing triggers.

## DeletingPolicy schedules and reusable conditions

(1.15.0)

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

(1.15.0-update-2)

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

## Cleanup across paginated results

(2026-10-kyverno-kyverno-release-notes)

Deletion policies now process all pages when listing namespaced resources for cleanup.

## Resource filters for scheduled deletion

(2026-11-kyverno-kyverno-release-notes)

The cleanup and deleting controllers honor the configured `resourceFilters` when selecting resources.

## Custom workload autogeneration and its toggle

(2026-09-kyverno-kyverno-release-notes)

CEL policy autogeneration can now extend Pod rules to custom workload CRDs such as JobSet by extracting embedded Pod templates from the resource structure.

(2026-11-kyverno-kyverno-release-notes)

Pod-controller autogeneration can now be explicitly enabled or disabled in policy configuration.

## Autogenerated admission rules for `NamespacedValidatingPolicy`

(2026-09-kyverno-kyverno-release-notes)

The admission webhook now covers workloads matched by autogenerated `NamespacedValidatingPolicy` rules as well as the resources matched by the original rules.

## CEL `PolicyException`

(1.14.0)

Use `policies.kyverno.io/v1alpha1` `PolicyException` to exempt resources from a `ValidatingPolicy` or `ImageValidatingPolicy`. Identify the policy by `kind` and `name` in `spec.policyRefs` and scope the exception with CEL in `spec.matchConditions`.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: PolicyException
metadata:
  name: exempt-approved-pod
spec:
  policyRefs:
    - kind: ImageValidatingPolicy
      name: verify-ghcr-images
  matchConditions:
    - name: pod-name
      expression: "object.metadata.name == 'approved-pod'"
```

## Image-specific policy exceptions

(1.16.0)

Provide image references or patterns in `PolicyException.spec.images`. A `ValidatingPolicy` can use `exceptions.allowedImages` to exempt individual images from a check for an explicit `:latest` tag.

```yaml
spec:
  images:
    - ghcr.io/example/worker:latest
```

```yaml
spec:
  validations:
    - expression: >-
        object.spec.containers.all(c,
          !c.image.endsWith(':latest') ||
          string(c.image) in exceptions.allowedImages)
      message: An explicit latest tag requires an image exception
```

## Policy exceptions for specific values

(1.16.0)

A matching `PolicyException` supplies `spec.allowedValues` to the policy as `exceptions.allowedValues`. This Pod validation allows the container name `app` and any additional names from the exception.

```yaml
spec:
  allowedValues: [metrics-sidecar]
```

```yaml
spec:
  validations:
    - expression: >-
        object.spec.containers.all(c,
          c.name == 'app' || c.name in exceptions.allowedValues)
      message: Container name is outside the allowlist
```

## Policy exception report status

(1.16.0)

A matching exception defaults to `skip` in policy reports. Set `spec.reportResult` on the `PolicyException` to report it as a pass.

```yaml
spec:
  reportResult: pass
```

## CEL validation for policy exceptions

(2026-09-kyverno-kyverno-release-notes)

Kyverno now validates CEL expressions in `PolicyException.spec.matchConditions`.

## Exception namespace enforcement for CEL policies

(2026-10-kyverno-kyverno-release-notes)

The admission webhook now applies the configured `exceptionNamespace` restriction to CEL `PolicyException` resources. Keep exceptions in the configured namespace when that restriction is set.

## Exceptions in generated admission policies

(2026-10-kyverno-kyverno-release-notes)

Generated Kubernetes `ValidatingAdmissionPolicy` resources now honor the same `PolicyException` eligibility checks as Kyverno's runtime.

## Compensating controls in policy exceptions

(2026-11-kyverno-kyverno-release-notes)

A CEL `PolicyException` can specify compensating controls for the resources it exempts.

## Kubernetes resource lookups in exceptions

(2026-11-kyverno-kyverno-release-notes)

CEL expressions in `PolicyException` can use the `resource` library to look up Kubernetes objects when deciding whether the exception applies.

## Exceptions on autogenerated rules

(2026-11-kyverno-kyverno-release-notes)

Pod-controller autogeneration rewrites Pod field paths in `PolicyException` match conditions so the exception can match the embedded Pod template. Conditions targeting controller metadata keep their original paths.
