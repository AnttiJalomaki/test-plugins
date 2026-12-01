# Installation and Upgrades

## Upgrade prerequisites and resource naming

### Minimum supported Kubernetes version (1.30.0)

Istio 1.30 raises the minimum supported Kubernetes version to `1.32.x`.

### Gateway API CRD upgrade prerequisite (upgrade-1.30)

Install Gateway API `v1.5.x` CRDs before upgrading to Istio 1.30, which reads `TLSRoute` and `ReferenceGrant` as `gateway.networking.k8s.io/v1`. With older CRDs, Istiod stops seeing those resources, and existing TLS passthrough listeners can report `status.listeners[].attachedRoutes: 0` without a corresponding Envoy listener.

```bash
kubectl apply -k 'github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.5.1'
```

For the Experimental channel, replace `config/crd?` with `config/crd/experimental?`.

### Ztunnel resource names and upgrade continuity

(1.25.0; upgrade-1.25) The ztunnel chart names resources from `.Release.Name`. Account for resource renames when upgrading a release installed under a name other than `ztunnel`. For a custom release name, pass `--set resourceName=ztunnel` when upgrading to 1.25 to keep the existing resource names and avoid downtime.

(1.26.0) The ztunnel chart again defaults its resource names to `ztunnel` regardless of the Helm release name.

(upgrade-1.26) If you override the ztunnel Helm chart with `--set resourceName=my-custom-name`, configure the istiod Helm chart to use the same ztunnel resource name.

### Base Helm chart RBAC and service-account removals (upgrade-1.29)

The `base` Helm chart removes the following duplicate resources in 1.29, so update references to the names provided by the `istiod` chart. For suffixed names, the old chart used `-<global.istioNamespace>` and the `istiod` chart adds `-<revision>` when set, then appends `-<release namespace>` for cluster-scoped resources.

| Kind | Base chart name | Istiod chart name |
| --- | --- | --- |
| `ClusterRole` | `istiod` | `istiod-clusterrole` |
| `ClusterRole` | `istiod-reader` | `istio-reader-clusterrole` |
| `ClusterRoleBinding` | `istiod` | `istiod-clusterrole` |
| `Role` | `istiod` | `istiod` |
| `RoleBinding` | `istiod` | `istiod` |
| `ServiceAccount` | `istiod-service-account` | `istiod` |

### Optional multicluster reader RBAC (1.30.0)

`global.enableReaderRBAC` defaults to `true`. To omit the multicluster reader resources, set `--set global.enableReaderRBAC=false` on both Helm releases, since `base` renders the ServiceAccount and `istiod` renders the ClusterRole and ClusterRoleBinding.

## Platforms, profiles, and control planes

### Helm platform and profile overrides (1.25.0)

Charts now accept both `--set platform=gke` and `--set global.platform=gke` for the same platform override. The same equivalence applies to `profile` and `global.profile`.

### GKE platform selection and automation

(1.25.0) When installing ambient mode on GKE, use `--set global.platform=gke` with Helm or `--set values.global.platform=gke` with `istioctl install`. The CNI chart previously detected GKE from the Kubernetes version.

(1.26.0) The `global.platform=gke` profile now deploys the required `ResourceQuota` resources and configures `cniBinDir` for GKE. `istioctl` automatically selects the profile when it detects GKE.

### Local sidecar injection in remote clusters (1.27.0)

With the remote profile, a worker cluster can run its own Istiod for sidecar injection while the primary cluster still serves xDS. Use these Helm values for the worker and set `remotePilotAddress` to the primary discovery address.

```yaml
profile: remote
istiodRemote:
  enabledLocalInjectorIstiod: true
global:
  remotePilotAddress: "192.0.2.10"
```

### EndpointSlices for remote Istiod (1.28.0)

The istiod Helm chart now creates `EndpointSlice` resources for remote Istiod installations in place of `Endpoints`.

### Referenced istiod environment variables (1.26.0)

The istiod Helm chart supports `envVarFrom` for environment variables whose values come from Kubernetes references.

### Inspect istiod Helm values (1.26.0)

The istiod chart creates a values `ConfigMap` containing both the values supplied by the user and the merged values after applying profiles.

### Helm installation scope (1.28.0)

Set `global.resourceScope` to `namespace` or `cluster` to install only namespace-scoped or cluster-scoped resources. Use the top-level `resourceScope` value for ztunnel and leave the setting unset to install both scopes.

### Default image registry (1.30.0)

Istio images now use `registry.istio.io` by default.

### Istiod memory-limit headroom (1.29.0)

Istiod now defaults `GOMEMLIMIT` to 90% of the memory limit, down from 100%. Set `GOMEMLIMIT` directly to override it or set a ratio such as `AUTOMEMLIMIT=0.85`.

### GOMAXPROCS removed from Helm charts (2026-11-istio-release-notes)

Istio 1.32.0 removes `GOMAXPROCS` from all Helm charts. The Go runtime derives it from CPU limits.

## Injection and installation security

### Native sidecars and webhook compatibility

(1.27.0) Eligible pods now get native sidecars by default. Set `ENABLE_NATIVE_SIDECARS=false` on Istiod to opt out. The 1.24, 1.25, and 1.26 compatibility profiles also expose this setting.

(upgrade-1.27) Native sidecar injection moves `istio-proxy` from `spec.containers` to `spec.initContainers`. Test workloads with mutating webhooks or controllers that expect to modify `istio-proxy` in `spec.containers`.

### Seccomp for injected containers

(1.28.0; upgrade-1.28) The sidecar injection template supports setting `seccompProfile.type: RuntimeDefault` for the injected `istio-validation` and `istio-proxy` containers. Set the profile under `global.proxy` in the Istio Helm values.

```yaml
global:
  proxy:
    seccompProfile:
      type: RuntimeDefault
```

### OpenShift sidecar UID and GID resolution (2026-10-istio-release-notes)

In 1.29.9, 1.30.6, and 1.31.2, sidecar injection resolves the proxy UID and GID for workloads bound to a custom OpenShift `SecurityContextConstraint`, including workloads using narrow or explicit UID ranges.

### Annotation validation for pod templates (1.29.0)

Istio now rejects newlines and control characters in annotations it validates for pod-template rendering.

### Default installation NetworkPolicies

(1.28.0) Set the Helm value `global.networkPolicy.enabled=true` to deploy default NetworkPolicies for Istiod and gateways.

(1.29.0) `global.networkPolicy.enabled=true` now also deploys the default `NetworkPolicy` for `istio-cni`.

## Gateway and DaemonSet deployment configuration

### Automated Gateway deployment customization (1.26.0)

Gateway API automated deployments can customize their generated `Service`, `Deployment`, `ServiceAccount`, `HorizontalPodAutoscaler`, and `PodDisruptionBudget`. This applies to Istio ingress and egress gateways and to ambient waypoints.

### Gateway API metadata inheritance (1.27.0)

The `EnableGatewayAPICopyLabelsAnnotations` feature flag controls whether generated deployment resources inherit labels and annotations from the parent Gateway API resource. It defaults to enabled.

### Gateway deployment template validation (1.29.0)

The Gateway deployment controller now validates the kinds, names, and namespaces of Kubernetes objects rendered by deployment templates.

### Attachment to existing gateway deployments (1.26.0)

Set `ENABLE_GATEWAY_API_MANUAL_DEPLOYMENT=false` on istiod to disable automatic attachment of Gateway API resources to existing gateway deployments. The variable defaults to `true`.

### Gateway load balancer class (1.26.0)

The Gateway Helm chart exposes `loadBalancerClass` for its LoadBalancer Service.

### Gateway scale to zero (1.26.0)

Set `replicaCount=0` in the `istio/gateway` Helm chart to render an explicit `replicas: 0`.

### DaemonSet update strategies (1.26.0)

Use `updateStrategy` in the `ztunnel` or `istio-cni` Helm chart to configure the DaemonSet rollout strategy.

### Waypoint termination grace period (1.28.0)

Generated waypoint Deployments now use the Kubernetes default termination grace period of 30 seconds. The previous hard-coded value was 2 seconds.

### istio-cni shutdown grace period (1.29.0)

The `istio-cni` pod now defaults to a 30-second termination grace period, up from 5 seconds, and supports configuring `terminationGracePeriodSeconds`.

### Clear gateway resource defaults (1.28.0)

Pass `--set resources.limits=null` or `--set resources.requests=null` to the gateway Helm chart to clear the corresponding resource settings.

### Gateway chart enabled value (1.29.0)

The `istio-gateway` Helm values schema now accepts a top-level `enabled` field.

### Network gateway service ports (1.30.0)

Set the Helm value `networkGatewayPorts` to override the network gateway Service ports. Rendering fails if `service.ports` is empty and `networkGateway` is unset.

### Gateway injection bootstrap overrides (1.27.0)

The `gateway-injection-template` now supports bootstrap overrides for injected gateway proxies.

## Revisions, webhooks, and server-side apply

### Revision-tag webhook reinvocation (1.26.0)

You can now set the revision-tag webhook's `reinvocationPolicy` when installing with Helm or `istioctl`.

### Service-backed revision tags (1.28.0)

Both `istioctl tag set <tag> --revision <rev>` and the Helm `revisionTags` value now create a ClusterIP Service carrying the `istio.io/tag` label alongside the mutating webhook.

### Helm 4 server-side apply (1.30.0)

Helm 4 upgrades omit `failurePolicy` from the rendered `ValidatingWebhookConfiguration` so the webhook controller retains ownership. For workflows that apply `helm template` output server-side, set `base.validationFailurePolicy: Fail` to avoid a field ownership conflict.

### Server-side upgrades of the default chart (2026-09-istio-release-notes)

In 1.31.1, the `default` Helm chart stops hardcoding `failurePolicy: Ignore` in its `ValidatingWebhookConfiguration`. This fixes a field ownership conflict during server-side `helm upgrade`.
