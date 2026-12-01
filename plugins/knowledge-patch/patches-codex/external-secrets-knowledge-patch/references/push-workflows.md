# Push workflows

## Sources and template mappings

### Generator-backed PushSecret inputs

*Attribution: push-secret-api.*

Set `spec.selector.generatorRef` to push values produced by a generator. Set exactly one of `selector.generatorRef` and `selector.secret`.

```yaml
spec:
  selector:
    generatorRef:
      apiVersion: generators.external-secrets.io/v1alpha1
      kind: ECRAuthorizationToken
      name: prod-registry-credentials
```

### Explicit PushSecret mappings

*Attribution: push-secrets.*

Reference the output key from an inline template in `spec.data[].match.secretKey`. Use `index` to read source keys containing dashes, and set `conversionStrategy` alongside `match` if an explicit mapping needs `ReverseUnicode`.

```yaml
spec:
  template:
    data:
      account: '{{ index . "api-user" | toString | upper }}'
  data:
    - conversionStrategy: None
      match:
        secretKey: account
        remoteRef:
          remoteKey: application-credentials
          property: user
```

### ConfigMap templates for PushSecret

*Attribution: push-secret-api.*

Load a template from a ConfigMap with `spec.template.templateFrom`. Use the rendered item's key as `spec.data[].match.secretKey` to push its contents.

```yaml
spec:
  template:
    templateFrom:
      - configMap:
          name: application-config-tmpl
          items:
            - key: config.yml
  data:
    - match:
        secretKey: config.yml
        remoteRef:
          remoteKey: application-config
          property: config.yml
```

## Bulk key selection, conversion, and destinations

### Bulk pushes with `PushSecret.spec.dataTo`

*Attribution: 2.3-datato.*

The proposed `spec.dataTo` pushes keys from the Kubernetes Secret selected by the `PushSecret`. Omit `remoteKey` to write one provider secret per selected key, or set it to bundle the selected values into one JSON object under that remote name.

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: PushSecret
metadata:
  name: app-settings
spec:
  selector:
    secret:
      name: app-settings
  secretStoreRefs:
    - name: env-store
      kind: SecretStore
    - name: bundle-store
      kind: SecretStore
  dataTo:
    - storeRef:
        name: env-store
      rewrite:
        - regexp:
            source: '^(.+)$'
            target: 'APP_${1}'
    - storeRef:
        name: bundle-store
      remoteKey: app-settings
```

Each entry requires a `storeRef` with `name` or `labelSelector` that matches a store in `spec.secretStoreRefs`. Set `metadata` on each `dataTo` entry to supply provider-specific options for that destination.

`spec.template` runs before expansion. Key conversion runs before `match` filters keys by regular expression and before per-key rewrites. An empty or omitted pattern selects all keys. A filter that selects zero keys is allowed, and an invalid pattern puts the `PushSecret` in an error state.

Use either `regexp` (with `source` and `target`) or a Go-template `transform` in each per-key rewrite rule. Bundle entries use the converted key names as JSON properties, so omit `rewrite` when setting `remoteKey`.

An explicit `spec.data` mapping takes precedence for the same original, unconverted source key. Duplicate remote keys within or across `dataTo` entries fail reconciliation and report the conflicting sources.

`updatePolicy: IfNotExists` skips existing remote secrets. With `deletionPolicy: Delete`, the operator tracks expanded destinations in `status.syncedPushSecrets` and cleans them up when the source Secret is deleted.

### Bulk key naming

*Attribution: push-secret-api.*

`spec.dataTo[].conversionStrategy` defaults to `None`. Use `ReverseUnicode` to decode escapes introduced by ExternalSecret's `Unicode` strategy. Rewrite rules run in order, and a Go-template transform receives the current key name in `.value`.

```yaml
spec:
  dataTo:
    - storeRef:
        name: app-store
      conversionStrategy: ReverseUnicode
      match:
        regexp: '^db-'
      rewrite:
        - regexp: {source: '^db-', target: ''}
        - transform:
            template: 'secrets/{{ .value | upper }}'
```

### Bulk store kind

*Attribution: push-secret-api.*

`spec.dataTo[].storeRef.kind` defaults to `SecretStore`. Set it to `ClusterSecretStore` to target a cluster-scoped store.

### Empty bulk matches

*Attribution: push-secret-api.*

A `dataTo` entry that matches zero keys logs a warning while the `PushSecret` stays `Ready`.

## ClusterPushSecret configuration and status

### Namespace-wide secret pushes

*Attribution: 0.15.0.*

Use a `ClusterPushSecret` to push all Secrets from a namespace to a configured secret store.

### ClusterPushSecret child configuration

*Attribution: push-secrets.*

Put the child PushSecret's spec under `spec.pushSecretSpec`. The controller creates a child in each namespace that matches any entry in `spec.namespaceSelectors`. Use `pushSecretMetadata` for labels and annotations on the children, and set `pushSecretName` to override the default child name, which is the parent's name.

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: ClusterPushSecret
metadata:
  name: app-config-push
spec:
  pushSecretName: publish-app-config
  pushSecretMetadata:
    labels:
      app: example
  namespaceSelectors:
    - matchLabels:
        team: payments
    - matchLabels:
        team: billing
  refreshTime: 1m
  pushSecretSpec:
    refreshInterval: 1h
    secretStoreRefs:
      - name: app-store
        kind: SecretStore
    selector:
      secret:
        name: app-config
    data:
      - match:
          secretKey: config
          remoteRef:
            remoteKey: app-config
```

For this example, each selected namespace needs the `app-config` Secret and the `app-store` SecretStore.

### ClusterPushSecret reconciliation cadence

*Attribution: push-secrets.*

The parent's `spec.refreshTime` controls how often it checks that children exist in the selected namespaces. It uses the controller's default requeue interval when omitted. Each child's `spec.refreshInterval`, set in `spec.pushSecretSpec`, controls how often it reconciles the provider push.

### ClusterPushSecret provisioning status

*Attribution: push-secrets.*

The parent's `Ready` condition reports whether all matched namespaces were provisioned. Check `status.provisionedNamespaces` for successful deployments and `status.failedNamespaces` for failures such as an existing PushSecret with the same name. Inspect the child PushSecret's status for provider sync errors.

## ClusterSecretStore destinations

### Cross-namespace pushes with ClusterSecretStore

*Attribution: 2.1.0.*

A `PushSecret` can use a `ClusterSecretStore` to push a Secret to a different namespace.

### ClusterSecretStore destinations for PushSecret

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

The controller has an option to disable the use of ClusterSecretStore destinations when reconciling PushSecrets. [PushSecret store option](https://github.com/external-secrets/external-secrets/pull/7217)

## Deletion and store cleanup

### PushSecret key deletion

*Attribution: 1.3.0.*

When a `PushSecret` deletes an individual key, it now removes the mapped destination key.

### SecretStore finalizers for PushSecret cleanup

*Attribution: 0.20.0.*

A PushSecret with `deletionPolicy: Delete` causes the operator to add a finalizer to its referenced SecretStore. This keeps the store available for remote cleanup.

### PushSecret finalizers on skipped stores

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

A `PushSecret` adds cleanup finalizers only to stores it processes. A reference to a skipped store no longer adds a finalizer to that store. [Store finalizer change](https://github.com/external-secrets/external-secrets/pull/7207)

### PushSecret cleanup of remote keys

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

With `deletionPolicy: Delete`, PushSecret cleanup preserves remote keys that are still in use. [Remote key cleanup change](https://github.com/external-secrets/external-secrets/pull/7165)
