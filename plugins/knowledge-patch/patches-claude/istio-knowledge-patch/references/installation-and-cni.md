# Installation, Helm, and CNI

## Installation prerequisites and platform profiles

### Minimum supported Kubernetes version

(1.30.0) Istio 1.30 raises the minimum supported Kubernetes version to `1.32.x`.

### Default image registry

(1.30.0) Istio images now use `registry.istio.io` by default.

### Helm platform and profile overrides

(1.25.0) Charts now accept both `--set platform=gke` and `--set global.platform=gke` for the same platform override. The same equivalence applies to `profile` and `global.profile`.

### GKE platform selection and automation

(1.25.0) When installing ambient mode on GKE, use `--set global.platform=gke` with Helm or `--set values.global.platform=gke` with `istioctl install`. The CNI chart previously detected GKE from the Kubernetes version.

(1.26.0) The `global.platform=gke` profile now deploys the required `ResourceQuota` resources and configures `cniBinDir` for GKE. `istioctl` automatically selects the profile when it detects GKE.

### Helm installation scope

(1.28.0) Set `global.resourceScope` to `namespace` or `cluster` to install only namespace-scoped or cluster-scoped resources. Use the top-level `resourceScope` value for ztunnel and leave the setting unset to install both scopes.

## CNI startup, upgrade, and cleanup

### Existing ambient pods and startup reconciliation

(1.25.0) Existing ambient pods acquire the new DNS capture rules when they restart. To update their in-pod iptables rules in place during an `istio-cni` upgrade, enable `--set cni.ambient.reconcileIptablesOnStartup=true`.

(upgrade-1.25) Startup reconciliation is off by default in 1.25.0 and updates any in-pod iptables rules that differ from the current configuration for previously enrolled ambient pods. Enable it with `--set ambient.reconcileIptablesOnStartup=true` on the standalone CNI Helm chart or `--set values.cni.ambient.reconcileIptablesOnStartup=true` with `istioctl install`.

(1.29.0) `cni.ambient.reconcileIptablesOnStartup` now defaults to `true`, so upgrading the `istio-cni` DaemonSet updates the iptables or nftables rules of existing ambient pods in place. Set the value to `false` or use `compatibilityVersion=1.28` to opt out.

### Safe in-place CNI upgrades

(1.25.0) The `istio-cni` node agent blocks new pods from starting on a node while the agent restarts or upgrades in place. Set `AMBIENT_DISABLE_SAFE_UPGRADE=true` on `istio-cni` to disable this default behavior.

### Retry ambient enrollment detection

(1.29.0) Set `--set ambient.enableAmbientDetectionRetry=true` on the `istio-cni` Helm chart to retry transient failures when checking whether a pod is enrolled in ambient mode.

### CNI namespace exclusions and existing enrollment

(1.30.0) The `istio-cni` agent now honors `excludeNamespaces` along with the CNI plugin.

(upgrade-1.30) Upgrading `istio-cni` unenrolls already-enrolled ambient pods in namespaces listed in `excludeNamespaces`.

### CNI cleanup after node-affinity changes

(1.29.0) Changing the `istio-cni` DaemonSet's `nodeAffinity` now cleans up the CNI configuration on nodes that stop matching.

### CNI Helm uninstall cleanup

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, uninstalling the `istio-cni` Helm chart removes the CNI configuration it owns and removes the Istio plugin entry when it was added to the primary CNI configuration.

### Istio-owned ambient CNI configuration

(1.27.0) With ambient mode and chained CNI enabled, set `cni.istioOwnedCNIConfig=true` in the istio-cni Helm values to generate a configuration that combines the primary CNI configuration and the Istio plugin, helping preserve traffic capture across node restarts. The file defaults to `02-istio-cni.conflist`. If needed, use `cni.istioOwnedCNIConfigFilename` to choose a name that sorts before the primary CNI configuration.

### istio-cni shutdown grace period

(1.29.0) The `istio-cni` pod now defaults to a 30-second termination grace period, up from 5 seconds, and supports configuring `terminationGracePeriodSeconds`.

## CNI network namespaces and traffic redirection

### CNI host networking

(1.26.0) The CNI agent now enters the host network namespace when needed. To temporarily restore `hostNetwork` on the agent, pass `--set ambient.shareHostNetworkNamespace=true` to the `istio-cni` Helm chart.

### iptables backend selection

(1.26.0) Istio checks baseline kernel support when detecting iptables binaries. If both legacy and nft backends are available and neither has existing rules, it prefers nft.

### Override iptables binary detection

(1.28.0) Set `FORCE_IPTABLES_BINARY` to select a specific iptables binary and bypass automatic backend detection.

### Native nftables traffic redirection

Install with `istioctl install --set values.global.nativeNftables=true` to use native nftables for sidecar traffic redirection (1.27.0). Add `--set values.global.nativeNftables=true` to the ambient `istioctl install` command to use native nftables for ambient traffic redirection (1.28.0).

### Kubernetes user namespaces with Istio CNI

(1.30.0) Istio CNI supports pods with `spec.hostUsers: false` on nodes that provide the `nsenter` binary.

### Ambient health probes on EKS branch ENIs

(1.30.0) Istio CNI now routes kubelet probes over the veth pair for ambient pods using Security Groups for Pods on EKS. Set `AMBIENT_ENABLE_AWS_BRANCH_ENI_PROBE=false` on `istio-cni` to disable this default behavior.

## CNI security and node readiness

### CNI capabilities and AppArmor configuration

(1.25.0) The `istio-cni-node` DaemonSet requests `DAC_OVERRIDE` for access to files owned by non-root users and sets its AppArmor profile to `unconfined` through a pod annotation.

(1.30.0) Set `useAppArmorAnnotation: false` in the `istio-cni` Helm values to configure AppArmor through `securityContext.appArmorProfile`. The default `true` uses the deprecated Kubernetes AppArmor annotation.

### CNI configuration file permissions

(1.30.0) The CNI configuration file now defaults to mode `0600`. Set `values.cni.env.CNI_CONF_GROUP_READ=true` to give the file group read access with mode `0640`.

### Helm-managed node untaint controller

(upgrade-1.30) Setting `--set taint.enabled=true` on the `istiod` Helm chart now configures `PILOT_ENABLE_NODE_UNTAINT_CONTROLLERS` automatically.

### Ambient node readiness before removing taints

(2026-10-istio-release-notes) In 1.30.7 and 1.31.3, set `PILOT_NODE_UNTAINT_CHECK_ZTUNNEL=true` on Istiod to make the ambient node-untaint controller wait for both istio-cni and ztunnel to be ready before removing `cni.istio.io/not-ready`. The setting defaults to `false`.

### Istiod toleration for custom CNI taints

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, the `istiod` Helm deployment tolerates the CNI taint configured by `taint.name`, allowing it to schedule on nodes that still carry that taint.

## Helm security and injection settings

### Default installation NetworkPolicies

(1.28.0) Set the Helm value `global.networkPolicy.enabled=true` to deploy default NetworkPolicies for Istiod and gateways.

(1.29.0) `global.networkPolicy.enabled=true` now also deploys the default `NetworkPolicy` for `istio-cni`.

### Seccomp for injected containers

The sidecar injection template supports setting `seccompProfile.type: RuntimeDefault` for the injected `istio-validation` and `istio-proxy` containers (1.28.0). Set the sidecar seccomp profile under `global.proxy` in the Istio Helm values (upgrade-1.28):

```yaml
global:
  proxy:
    seccompProfile:
      type: RuntimeDefault
```

### Optional multicluster reader RBAC

(1.30.0) `global.enableReaderRBAC` defaults to `true`. To omit the multicluster reader resources, set `--set global.enableReaderRBAC=false` on both Helm releases, since `base` renders the ServiceAccount and `istiod` renders the ClusterRole and ClusterRoleBinding.

### Revision-tag webhook reinvocation

(1.26.0) You can now set the revision-tag webhook's `reinvocationPolicy` when installing with Helm or `istioctl`.

### Service-backed revision tags

(1.28.0) Both `istioctl tag set <tag> --revision <rev>` and the Helm `revisionTags` value now create a ClusterIP Service carrying the `istio.io/tag` label alongside the mutating webhook.

### OpenShift sidecar UID and GID resolution

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, sidecar injection resolves the proxy UID and GID for workloads bound to a custom OpenShift `SecurityContextConstraint`, including workloads using narrow or explicit UID ranges.

## Gateway and ztunnel chart settings

### Gateway load balancer class

(1.26.0) The Gateway Helm chart exposes `loadBalancerClass` for its LoadBalancer Service.

### Gateway scale to zero

(1.26.0) Set `replicaCount=0` in the `istio/gateway` Helm chart to render an explicit `replicas: 0`.

### Clear gateway resource defaults

(1.28.0) Pass `--set resources.limits=null` or `--set resources.requests=null` to the gateway Helm chart to clear the corresponding resource settings.

### Gateway chart enabled value

(1.29.0) The `istio-gateway` Helm values schema now accepts a top-level `enabled` field.

### Network gateway service ports

(1.30.0) Set the Helm value `networkGatewayPorts` to override the network gateway Service ports. Rendering fails if `service.ports` is empty and `networkGateway` is unset.

### Gateway injection bootstrap overrides

(1.27.0) The `gateway-injection-template` now supports bootstrap overrides for injected gateway proxies.

### PROXY protocol on the status port

(1.27.0) Gateway proxies can now accept PROXY protocol on the status port.

### DaemonSet update strategies

(1.26.0) Use `updateStrategy` in the `ztunnel` or `istio-cni` Helm chart to configure the DaemonSet rollout strategy.

### Custom ztunnel DNS settings

(1.30.0) Set `dnsPolicy` and `dnsConfig` in the ztunnel Helm values to customize its pod DNS settings.

## Control-plane configuration

### Inspect istiod Helm values

(1.26.0) The istiod chart creates a values `ConfigMap` containing both the values supplied by the user and the merged values after applying profiles.

### Referenced istiod environment variables

(1.26.0) The istiod Helm chart supports `envVarFrom` for environment variables whose values come from Kubernetes references.

### IstioOperator gateway tags

(1.26.0) `istioctl` now honors the image `tag` set in `IstioOperator` ingress and egress gateway configuration.

### EndpointSlices for remote Istiod

(1.28.0) The istiod Helm chart now creates `EndpointSlice` resources for remote Istiod installations in place of `Endpoints`.

### Istiod memory-limit headroom

(1.29.0) Istiod now defaults `GOMEMLIMIT` to 90% of the memory limit, down from 100%. Set `GOMEMLIMIT` directly to override it or set a ratio such as `AUTOMEMLIMIT=0.85`.

### Filter watched resources

(1.29.0) Set `PILOT_IGNORE_RESOURCES` on Istiod to a comma-separated list of resource names and prefixes to exclude from the watcher. Use `PILOT_INCLUDE_RESOURCES` to retain specific resources matched by that list, for example when running a Gateway API-only controller.
