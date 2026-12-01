# Helm and Platform Operations

## RBAC and controller scope

### Helm removes controller self-token RBAC

*Source batches: `1.21`.*

The Helm chart removes the default `tokenrequest` Role and RoleBinding that let the controller mint tokens for its own ServiceAccount. If `serviceAccountRef.name` points to that account, supply a Role and RoleBinding granting the controller `create` on `serviceaccounts/token` for that account, or use a dedicated ServiceAccount with its own RBAC. [Chart change](https://github.com/cert-manager/cert-manager/pull/8931)

### TokenRequest RoleBinding name in the Helm chart

*Source batches: `1.19-update-2`.*

The v1.19 chart changes the naming template for the `tokenrequest` RoleBinding. If automation refers to the binding by name, check the name in the rendered v1.19 manifests. [Helm change](https://github.com/cert-manager/cert-manager/pull/7761)

### HTTP-01 RBAC option removed in v1.18.2

*Source batches: `1.18`.*

v1.18.0 and v1.18.1 exposed `global.rbac.disableHTTPChallengesRole` to drop the controller's HTTP-01 permissions. Remove this Helm value when upgrading to v1.18.2 or a later v1.18 patch.

### OpenShift upgrade RBAC

*Source batches: `1.20`.*

Use v1.20.1 or later on OpenShift. It adds the issuer-finalizer permission missing from the order controller in v1.20.0. [RBAC fix](https://github.com/cert-manager/cert-manager/pull/8655)

### Namespace-scoped controllers

*Source batches: `1.18`.*

Running the controller with `--namespace=<namespace>` limits it to that namespace and disables cluster-scoped controllers.

### API rate limiting with Priority and Fairness

*Source batches: `1.21`.*

Cert-manager disables client-side API rate limiting when Kubernetes API Priority and Fairness is enabled. [Rate-limiting change](https://github.com/cert-manager/cert-manager/pull/8757)

## Pod placement, identity, and networking

### Container UID and GID defaults

*Source batches: `1.20`.*

The default container UID and GID are both `65532`, replacing UID `1000` and GID `0`. Check volume permissions that depend on the previous IDs. [Default change](https://github.com/cert-manager/cert-manager/pull/8408)

### Experimental Pod user namespaces

*Source batches: `1.19`.*

On Kubernetes 1.33 or later, opt in to user namespaces for Pods managed by the Helm chart with `global.hostUsers: false`. The chart leaves the field unset by default. [Helm change](https://github.com/cert-manager/cert-manager/pull/7973)

```yaml
global:
  hostUsers: false
```

### Helm node selector values render as strings

*Source batches: `1.18-update-2`.*

The v1.18 Helm chart quotes `nodeSelector` values in rendered manifests, so a numeric-looking node label value renders as a Kubernetes string. [Chart change](https://github.com/cert-manager/cert-manager/pull/7579)

```yaml
nodeSelector:
  example.com/pool: '01'
```

### Global Helm node selector

*Source batches: `1.19`.*

Use `global.nodeSelector` to set node labels for all chart components. v1.19.2 fixes how this value merges with component-specific node selectors. [Merge fix](https://github.com/cert-manager/cert-manager/pull/8233)

```yaml
global:
  nodeSelector:
    example.com/pool: system
```

### IPv6 in the default NetworkPolicy

*Source batches: `1.19`.*

The default NetworkPolicy includes IPv6 rules for dual-stack and IPv6 clusters. [Policy change](https://github.com/cert-manager/cert-manager/pull/7726)

### Helm NetworkPolicies

*Source batches: `1.20`.*

The Helm chart can create NetworkPolicies for every cert-manager Deployment. [Chart change](https://github.com/cert-manager/cert-manager/pull/8370)

### RuntimeClass for cert-manager and HTTP-01 solver Pods

*Source batches: `1.21`.*

The chart supports `runtimeClassName` for cert-manager components. Set `acmesolver.runtimeClassName` to the name of an existing RuntimeClass to select it for HTTP-01 solver Pods. [Component support](https://github.com/cert-manager/cert-manager/pull/8791) · [Solver Helm value](https://github.com/cert-manager/cert-manager/pull/8976)

## Environment, containers, and image pulls

### Extra environment variables for Helm components

*Source batches: `1.17`.*

`webhook.extraEnv`, `cainjector.extraEnv`, and `startupapicheck.extraEnv` accept Kubernetes environment variable entries for their respective Pods.

```yaml
webhook:
  extraEnv:
    - name: EXAMPLE_SETTING
      value: example
```

### Helm proxy environment values

*Source batches: `2026-10-cert-manager-cert-manager-release-notes`.*

The v1.21.3 Helm chart quotes `http_proxy`, `https_proxy`, and `no_proxy` when rendering the controller Deployment, so a value such as `*.example.com` produces valid YAML. [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)

### Controller sidecars

*Source batches: `1.20`.*

Set the Helm value `extraContainers` to a list of Kubernetes container specs to run sidecars in the controller Pod, such as a credential helper for Route 53 DNS-01. [Chart change](https://github.com/cert-manager/cert-manager/pull/8355)

### Pull secrets with existing ServiceAccounts

*Source batches: `1.17`.*

The Helm chart applies configured image pull secrets to Deployments even when ServiceAccount creation is disabled.

### Private registry pulls for the startup API check

*Source batches: `1.20`.*

The Helm chart's startup API check Job supports `imagePullSecrets`, so the hook can pull its image from a private registry. [Chart change](https://github.com/cert-manager/cert-manager/pull/8186)

## Templates and chart composition

### Helm templates ServiceAccount annotations

*Source batches: `1.17`.*

The chart evaluates both keys and values of ServiceAccount annotations with Helm’s `tpl` function.

```yaml
serviceAccount:
  annotations:
    'platform.example.com/{{ .Release.Name }}': '{{ .Release.Namespace }}'
```

### Boolean values in Helm ServiceAccount annotations

*Source batches: `1.18-update-2`.*

The v1.18 Helm chart accepts boolean values in `serviceAccount.annotations` and renders them as strings in the ServiceAccount. [Chart fix](https://github.com/cert-manager/cert-manager/pull/7698)

```yaml
serviceAccount:
  annotations:
    example.com/enabled: true
```

### Helm dependency toggle

*Source batches: `1.17`.*

The chart accepts an `enabled` value for use as a Helm dependency condition. For a dependency named `cert-manager` with condition `cert-manager.enabled`, these parent chart values disable it.

```yaml
cert-manager:
  enabled: false
```

### Helm image helper in umbrella charts

*Source batches: `1.21-update-2`.*

The v1.21.0 Helm chart renames its image helper to avoid template name collisions when cert-manager is used as a subchart. [Chart fix](https://github.com/cert-manager/cert-manager/pull/8753)

### Webhook configuration with extra volumes

*Source batches: `1.20`.*

Use v1.20.2 or later if Helm values set both `webhook.config` and `webhook.volumes`. The combination produces invalid YAML in v1.20.0 and v1.20.1. [Chart fix](https://github.com/cert-manager/cert-manager/pull/8665)

## Availability, cleanup, and labels

### Percentages in Helm PodDisruptionBudgets

*Source batches: `1.17`.*

The chart accepts percentage strings for PodDisruptionBudget availability.

```yaml
podDisruptionBudget:
  enabled: true
  minAvailable: '50%'
```

### PodDisruptionBudget eviction policy

*Source batches: `1.20`.*

The Helm chart supports `unhealthyPodEvictionPolicy` on its PodDisruptionBudgets. Use `AlwaysAllow` to let a node drain evict unhealthy Pods even when the budget would otherwise block eviction. [Chart change](https://github.com/cert-manager/cert-manager/pull/7728)

### Automatic cleanup of the startup API check Job

*Source batches: `1.21`.*

Set `startupapicheck.ttlSecondsAfterFinished` in Helm to the number of seconds Kubernetes should retain the startup API check Job after it finishes. [Chart change](https://github.com/cert-manager/cert-manager/pull/8523)

### Labels on dynamically created HTTP-01 resources

*Source batches: `1.21`.*

The controller flag `--acme-http01-solver-extra-labels` lets the chart propagate `global.commonLabels` to solver Pods, Services, Ingresses, and Gateway API HTTPRoutes. [Label propagation](https://github.com/cert-manager/cert-manager/pull/8761)

## Webhook recovery and validation

### Serving certificate recovery after host resume

*Source batches: `1.21`.*

The webhook recovers missed serving certificate renewals within one minute of resuming after system suspend or VM live migration. [Webhook fix](https://github.com/cert-manager/cert-manager/pull/8464)

### AdmissionReview resource validation

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

The v1.21.2 validating webhook selects validation using `request.resource` and `request.subResource` and rejects requests with an unset or mismatched resource. Validation also applies to requests converted from equivalent non-v1 API versions. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)
