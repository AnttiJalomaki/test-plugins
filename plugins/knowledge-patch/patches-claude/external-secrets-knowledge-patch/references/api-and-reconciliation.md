# API Resources and Reconciliation

## API transitions and validation

### Stable API version in provider examples

Source batch: `0.17.0`.

Use `apiVersion: external-secrets.io/v1` for the External Secrets resources shown in the updated provider examples.

### Legacy beta API serving

Source batch: `1.3.0`.

External Secrets Operator can turn serving of the legacy beta API on or off during the transition to the stable API.

### Legacy Secret template targets

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

v2.13.0 restricts which targets Secret templates can use through the `external-secrets.io/v1beta1` API. [Beta template target restriction](https://github.com/external-secrets/external-secrets/pull/7067)

### ExternalSecret rewrite validation

Source batch: `0.19.0`.

ExternalSecret rewrite rules are subject to additional validation, so previously accepted rules may be rejected when reapplied.

### Namespace validation for secret references

Source batch: `0.20.0`.

The operator validates the namespace in `secretRef`, so references with invalid namespaces can be rejected.

### Generator reference type validation

Source batch: `1.0.0`.

ExternalSecret validation now checks the generator type in `generatorRef`. Use a supported generator type in the reference.

### Secret validation before writes

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

The v2.12.0 controller validates candidate Secrets before writing them. v2.13.0 also validates Secret candidates rendered as manifests. [Secret write validation](https://github.com/external-secrets/external-secrets/pull/7065) · [Manifest validation](https://github.com/external-secrets/external-secrets/pull/7066)

## Targets, creation, and source values

### Dynamic ExternalSecret targets

Source batch: `1.0.0`.

An ExternalSecret can synchronize data to a dynamic resource target in addition to supporting Kubernetes Secret targets.

### Metadata on dynamic targets

Source batch: `2.3.0`.

The operator now propagates object metadata and owner references to the resources an `ExternalSecret` targets.

### Create or merge the target Secret

Source batch: `2.8.0`.

`CreateOrMerge` creates the target Secret if it is missing. If the Secret exists, the ExternalSecret merges its managed keys into it and preserves unrelated keys.

```yaml
spec:
  target:
    creationPolicy: CreateOrMerge
```

### Optional ExternalSecret strategy fields

Source batch: `2.9.0-update-2`.

The API leaves optional `ExternalSecret` strategy fields unset when you omit them. Set a strategy explicitly if clients need it to appear in the stored spec.

### Preserve a generated Secret when recreating its ExternalSecret

Source batch: `api-v1`.

With `CreatedOnce`, the first reconcile of each new ExternalSecret can overwrite an existing target Secret, so deleting and recreating the ExternalSecret can regenerate credentials. Use `creationPolicy: Orphan` to keep the target Secret when its ExternalSecret is deleted and `immutable: true` to preserve the existing data on recreation.

```yaml
spec:
  refreshPolicy: CreatedOnce
  target:
    creationPolicy: Orphan
    immutable: true
```

### Null bytes in source values

Source batch: `2.3.0`.

An `ExternalSecret` can apply a policy to source values containing null bytes during synchronization.

## Store selection and namespace scope

### Per-key store references

Source batch: `api-v1`.

Use `spec.data[].sourceRef.storeRef` to select a store for an individual key. Supply a store reference for each entry when omitting the top-level `spec.secretStoreRef`.

```yaml
spec:
  data:
    - secretKey: password
      remoteRef:
        key: app-password
      sourceRef:
        storeRef:
          name: app-store
          kind: ClusterSecretStore
```

### ClusterSecretStore namespace restrictions

Source batch: `api-v1`.

Restrict where an ExternalSecret can use a ClusterSecretStore with `spec.conditions`. A namespace is eligible if any condition matches by labels, exact name, or regular expression.

```yaml
spec:
  conditions:
    - namespaceSelector:
        matchLabels:
          team: payments
    - namespaces:
        - finance
    - namespaceRegexes:
        - '^preview-.*'
```

### Namespace checks with ClusterSecretStore disabled

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

v2.15.0 corrects namespace checks for store resolution when ClusterSecretStore processing is disabled. [Namespace check fix](https://github.com/external-secrets/external-secrets/pull/7206)

### ClusterExternalSecret namespace selectors

Source batch: `api-v1`.

Replace the deprecated `spec.namespaceSelector` and `spec.namespaces` fields with `spec.namespaceSelectors`. The operator deploys a child ExternalSecret to a namespace if any selector matches.

```yaml
spec:
  namespaceSelectors:
    - matchLabels:
        team: payments
    - matchLabels:
        shared-credentials: "true"
```

### Fan-out from one upstream reader

Source batch: `api-v1`.

Use one ExternalSecret to sync the upstream credential into a source namespace so the children of a ClusterExternalSecret can read the resulting Kubernetes Secret. Set the Kubernetes provider's `spec.provider.kubernetes.remoteNamespace` on the ClusterSecretStore to the source namespace, give its service account read access there, and set each child's `dataFrom[].extract.key` to the source Secret's name via `spec.externalSecretSpec`.

### ClusterExternalSecret provisioning status

Source batch: `api-v1`.

Check `status.failedNamespaces` for child provisioning failures such as a conflicting name and `status.provisionedNamespaces` for successful deployments. For Secret synchronization errors, inspect the child ExternalSecret's `Ready` condition.

### ClusterExternalSecret namespace finalizers

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

v2.14.0 keeps generated namespace finalizer names within the Kubernetes length limit when a ClusterExternalSecret has a long name. [Namespace finalizer change](https://github.com/external-secrets/external-secrets/pull/7040)

## Refreshes and controller classes

### Failed reconciliation retries

Source batch: `0.14.0`.

The controller retries failed reconciliations less aggressively, so a failed reconciliation can take longer to retry.

### Sync windows, refresh policies, and polling cadence

Source batches: `2.7.0`, `api-v1`, `external-secret-api`.

With `kind: allow`, refreshes can run only during an active window, and with `kind: deny`, any active window blocks refreshes. Each window uses a five-field UTC cron schedule and a duration, an invalid schedule counts as inactive, and the controller checks on its usual `refreshInterval`, which should be shorter than the shortest window to avoid missing it.

```yaml
spec:
  refreshInterval: 30m
  syncWindows:
    kind: allow
    windows:
      - schedule: "0 9 * * 1-5"
        duration: 8h
```

A configured `spec.syncWindows` applies when `spec.refreshPolicy` is omitted because the default policy is `Periodic`. The `OnChange` and `CreatedOnce` policies ignore sync windows.

### Manual refresh annotations

Source batch: `api-v1`.

Adding, updating, or removing `external-secrets.io/force-sync` on a ClusterExternalSecret propagates the change to every child ExternalSecret. To refresh a single ExternalSecret, update its `force-sync` annotation when the refresh policy supports manual refresh.

```sh
kubectl annotate ces my-ces external-secrets.io/force-sync="$(date +%s)" --overwrite
kubectl annotate es my-es force-sync="$(date +%s)" --overwrite
```

### Force-sync annotation constant

Source batch: `0.20.0`.

Go clients can use `esv1.AnnotationForceSync` when setting the force-sync annotation on an ExternalSecret or ClusterExternalSecret.

### Reconciliation after controller-class updates

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

The operator requeues affected resources when their controller class changes. [Controller-class requeue](https://github.com/external-secrets/external-secrets/pull/7211)

### Generator controller-class checks

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

The ExternalSecret controller rechecks the generator's controller class before generating values. [Generator class check](https://github.com/external-secrets/external-secrets/pull/7209)

## Store readiness and retries

### Unknown SecretStore status

Source batch: `0.20.0`.

A SecretStore can report an unknown status. Allow for this state when checking store readiness.

### Store deprecation

Source batch: `1.2.0`.

Secret stores can be marked as deprecated to flag them for replacement.

### Duration strings for SecretStore refresh intervals

Source batch: `2.8.0`.

`SecretStore.spec.refreshInterval` accepts duration strings such as `5m`.

```yaml
spec:
  refreshInterval: 5m
```

### SecretStore HTTP retry settings

Source batch: `api-v1`.

The AWS, Vault, IBM, and Doppler providers support setting an HTTP retry limit and delay through `spec.retrySettings`.

```yaml
spec:
  retrySettings:
    maxRetries: 5
    retryInterval: "10s"
```

## Listings, logs, and error conditions

### Store type column

Source batch: `0.14.0`.

Use the `storeType` column in Kubernetes resource listings to see the kind of secret store a resource references.

### Selectable CRD fields

Source batch: `0.20.0`.

The operator's CRDs expose selectable fields for server-side filtering. Use `kubectl get --field-selector` with fields declared selectable by the resource's CRD.

### Last sync in Kubernetes listings

Source batch: `2.2.0`.

`kubectl get externalsecrets,pushsecrets` displays a `Last Sync` column for both resource kinds.

### Secret deletion and data-key logs

Source batch: `2.7.0`.

The controller now logs Secret deletions and changes to Secret data keys.

### Reconciliation errors in status conditions

Source batch: `github-releases`.

The controller now surfaces reconciliation error details that are safe to expose in resource status conditions. Check those conditions when diagnosing a failed reconciliation.

### Controller error messages

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

v2.12.0 handles strings used in errors as literal text. v2.14.0 sanitizes error text before publishing it in resource status and Kubernetes Events. [Literal error strings](https://github.com/external-secrets/external-secrets/pull/7021) · [Status and Event sanitization](https://github.com/external-secrets/external-secrets/pull/7149)
