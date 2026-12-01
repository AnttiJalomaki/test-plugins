# Helm, Operations, and Security

## RBAC and ServiceAccounts

### Helm removes controller self-token RBAC

*Attribution: 1.21.*

The Helm chart removes the default `tokenrequest` Role and RoleBinding that let the controller mint tokens for its own ServiceAccount. If `serviceAccountRef.name` points to that account, supply a Role and RoleBinding granting the controller `create` on `serviceaccounts/token` for that account, or use a dedicated ServiceAccount with its own RBAC. [Chart change](https://github.com/cert-manager/cert-manager/pull/8931)

### TokenRequest RoleBinding name in the Helm chart

*Attribution: 1.19-update-2.*

The v1.19 chart changes the naming template for the `tokenrequest` RoleBinding. If automation refers to the binding by name, check the name in the rendered v1.19 manifests. [Helm change](https://github.com/cert-manager/cert-manager/pull/7761)

### Direct ACME automation permissions

*Attribution: 1.19; 1.20; 1.20.3.*

Starting in v1.19.6 on the 1.19 branch and v1.20.3 on the 1.20 branch,
the aggregate `cert-manager-edit` ClusterRole drops Challenge `create` and
Order `create`, `patch`, and `update`. Automation that uses these verbs directly
needs explicit RBAC grants. Challenge `patch` and `update` remain available for
operations such as removing stuck finalizers. Use v1.20.3 or later on the 1.20
branch for this security fix.
[RBAC change](https://github.com/cert-manager/cert-manager/pull/8941) ·
[Security advisory](https://github.com/cert-manager/cert-manager/security/advisories/GHSA-8rvj-mm4h-c258) ·
[v1.20.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.3)

### HTTP-01 RBAC option removed in v1.18.2

*Attribution: 1.18.*

v1.18.0 and v1.18.1 exposed `global.rbac.disableHTTPChallengesRole` to drop the controller's HTTP-01 permissions. Remove this Helm value when upgrading to v1.18.2 or a later v1.18 patch.

### OpenShift upgrade RBAC

*Attribution: 1.20.*

Use v1.20.1 or later on OpenShift. It adds the issuer-finalizer permission missing from the order controller in v1.20.0. [RBAC fix](https://github.com/cert-manager/cert-manager/pull/8655)

### ServiceAccount annotation rendering

*Attribution: 1.17.*

The chart evaluates both keys and values of ServiceAccount annotations with Helm’s `tpl` function.

```yaml
serviceAccount:
  annotations:
    'platform.example.com/{{ .Release.Name }}': '{{ .Release.Namespace }}'
```

*Attribution: 1.18-update-2.*

The v1.18 Helm chart accepts boolean values in `serviceAccount.annotations` and renders them as strings in the ServiceAccount. [Chart fix](https://github.com/cert-manager/cert-manager/pull/7698)

```yaml
serviceAccount:
  annotations:
    example.com/enabled: true
```

## Pod identity, placement, and networking

### Container UID and GID defaults

*Attribution: 1.20.*

The default container UID and GID are both `65532`, replacing UID `1000` and GID `0`. Check volume permissions that depend on the previous IDs. [Default change](https://github.com/cert-manager/cert-manager/pull/8408)

### Experimental Pod user namespaces

*Attribution: 1.19.*

On Kubernetes 1.33 or later, opt in to user namespaces for Pods managed by the Helm chart with `global.hostUsers: false`. The chart leaves the field unset by default. [Helm change](https://github.com/cert-manager/cert-manager/pull/7973)

```yaml
global:
  hostUsers: false
```

### RuntimeClass for cert-manager and HTTP-01 solver Pods

*Attribution: 1.21.*

The chart supports `runtimeClassName` for cert-manager components. Set `acmesolver.runtimeClassName` to the name of an existing RuntimeClass to select it for HTTP-01 solver Pods. [Component support](https://github.com/cert-manager/cert-manager/pull/8791) · [Solver Helm value](https://github.com/cert-manager/cert-manager/pull/8976)

### Helm node selector values render as strings

*Attribution: 1.18-update-2.*

The v1.18 Helm chart quotes `nodeSelector` values in rendered manifests, so a numeric-looking node label value renders as a Kubernetes string. [Chart change](https://github.com/cert-manager/cert-manager/pull/7579)

```yaml
nodeSelector:
  example.com/pool: '01'
```

### Global Helm node selector

*Attribution: 1.19.*

Use `global.nodeSelector` to set node labels for all chart components. v1.19.2 fixes how this value merges with component-specific node selectors. [Merge fix](https://github.com/cert-manager/cert-manager/pull/8233)

```yaml
global:
  nodeSelector:
    example.com/pool: system
```

### IPv6 in the default NetworkPolicy

*Attribution: 1.19.*

The default NetworkPolicy includes IPv6 rules for dual-stack and IPv6 clusters. [Policy change](https://github.com/cert-manager/cert-manager/pull/7726)

### Helm NetworkPolicies

*Attribution: 1.20.*

The Helm chart can create NetworkPolicies for every cert-manager Deployment. [Chart change](https://github.com/cert-manager/cert-manager/pull/8370)

## Environment, sidecars, and volumes

### Extra environment variables for Helm components

*Attribution: 1.17.*

`webhook.extraEnv`, `cainjector.extraEnv`, and `startupapicheck.extraEnv` accept Kubernetes environment variable entries for their respective Pods.

```yaml
webhook:
  extraEnv:
    - name: EXAMPLE_SETTING
      value: example
```

### Helm proxy environment values

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

The v1.21.3 Helm chart quotes `http_proxy`, `https_proxy`, and `no_proxy` when rendering the controller Deployment, so a value such as `*.example.com` produces valid YAML. [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)

### Controller sidecars

*Attribution: 1.20.*

Set the Helm value `extraContainers` to a list of Kubernetes container specs to run sidecars in the controller Pod, such as a credential helper for Route 53 DNS-01. [Chart change](https://github.com/cert-manager/cert-manager/pull/8355)

### Webhook configuration with extra volumes

*Attribution: 1.20.*

Use v1.20.2 or later if Helm values set both `webhook.config` and `webhook.volumes`. The combination produces invalid YAML in v1.20.0 and v1.20.1. [Chart fix](https://github.com/cert-manager/cert-manager/pull/8665)

## Availability and startup jobs

### Percentages in Helm PodDisruptionBudgets

*Attribution: 1.17.*

The chart accepts percentage strings for PodDisruptionBudget availability.

```yaml
podDisruptionBudget:
  enabled: true
  minAvailable: '50%'
```

### PodDisruptionBudget eviction policy

*Attribution: 1.20.*

The Helm chart supports `unhealthyPodEvictionPolicy` on its PodDisruptionBudgets. Use `AlwaysAllow` to let a node drain evict unhealthy Pods even when the budget would otherwise block eviction. [Chart change](https://github.com/cert-manager/cert-manager/pull/7728)

### Private registry pulls for the startup API check

*Attribution: 1.20.*

The Helm chart's startup API check Job supports `imagePullSecrets`, so the hook can pull its image from a private registry. [Chart change](https://github.com/cert-manager/cert-manager/pull/8186)

### Automatic cleanup of the startup API check Job

*Attribution: 1.21.*

Set `startupapicheck.ttlSecondsAfterFinished` in Helm to the number of seconds Kubernetes should retain the startup API check Job after it finishes. [Chart change](https://github.com/cert-manager/cert-manager/pull/8523)

## Chart dependencies, images, and labels

### Helm dependency toggle

*Attribution: 1.17.*

The chart accepts an `enabled` value for use as a Helm dependency condition. For a dependency named `cert-manager` with condition `cert-manager.enabled`, these parent chart values disable it.

```yaml
cert-manager:
  enabled: false
```

### Helm image helper in umbrella charts

*Attribution: 1.21-update-2.*

The v1.21.0 Helm chart renames its image helper to avoid template name collisions when cert-manager is used as a subchart. [Chart fix](https://github.com/cert-manager/cert-manager/pull/8753)

### Pull secrets with existing ServiceAccounts

*Attribution: 1.17.*

The Helm chart applies configured image pull secrets to Deployments even when ServiceAccount creation is disabled.

### Labels on dynamically created HTTP-01 resources

*Attribution: 1.21.*

The controller flag `--acme-http01-solver-extra-labels` lets the chart propagate `global.commonLabels` to solver Pods, Services, Ingresses, and Gateway API HTTPRoutes. [Label propagation](https://github.com/cert-manager/cert-manager/pull/8761)

## Controller scope and API requests

### Namespace-scoped controllers

*Attribution: 1.18.*

Running the controller with `--namespace=<namespace>` limits it to that namespace and disables cluster-scoped controllers.

### API rate limiting with Priority and Fairness

*Attribution: 1.21.*

Cert-manager disables client-side API rate limiting when Kubernetes API Priority and Fairness is enabled. [Rate-limiting change](https://github.com/cert-manager/cert-manager/pull/8757)

## CA injection and feature gates

### CA bundle merging

*Attribution: 1.17.*

Set `CAInjectorMerging=true` on cainjector to merge new CA certificates into the existing injected bundle. This lets both CAs remain trusted during issuer rotation.

*Attribution: 1.19.*

`CAInjectorMerging` graduates to beta, so cainjector merges new CA certificates into the existing injected bundle by default. To restore replacement behavior, pass `--feature-gates=CAInjectorMerging=false` to cainjector. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8017)

*Attribution: 1.21.*

`CAInjectorMerging` graduates to GA. Remove `CAInjectorMerging=false` from cainjector’s feature-gate settings. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8583)

### Cainjector always uses server-side apply

*Attribution: 1.21.*

Cainjector uses server-side apply unconditionally and deprecates the `ServerSideApply` feature gate. [Cainjector change](https://github.com/cert-manager/cert-manager/pull/8692)

### Namespaces excluded from cainjector’s Secret watch

*Attribution: 1.21.*

Pass `--ignore-namespaces=example` to cainjector to exclude a namespace when it watches Secrets used as injection sources. [Cainjector flag](https://github.com/cert-manager/cert-manager/pull/8614)

### ValidateCAA deprecation and compatibility behavior

*Attribution: 1.17.*

Enabling `ValidateCAA` in v1.17 logs a warning. Removal is scheduled for v1.18.0.

*Attribution: 1.18.*

You can remove `ValidateCAA` from feature-gate settings on v1.18. The controller accepts the setting for compatibility and ignores its value.

## Base image trust

### CA trust changes in v1.20.5 and v1.21.3

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

Both releases remove `emSign ECC Root CA - G3` from the base image trust store and use Go 1.26.10, whose `crypto/x509` rejects chains through the compromised intermediates. v1.20.5 moves its base images to Debian 13 and also drops the `AAA Certificate Services` root. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5) · [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)
