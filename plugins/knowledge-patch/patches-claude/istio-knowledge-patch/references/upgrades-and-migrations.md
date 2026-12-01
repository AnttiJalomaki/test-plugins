# Upgrades and migrations

## Removed APIs, providers, annotations, and flags

### Tracing provider migration

The Istio 1.25 upgrade guide records the removal of OpenCensus tracing support after Envoy removed its OpenCensus tracing extension (upgrade-1.25). The 1.26 upgrade guide schedules removal of the Lightstep and OpenCensus telemetry providers (upgrade-1.26). The 1.27 upgrade guide confirms removal of both providers (upgrade-1.27). Migrate configurations using either to the OpenTelemetry provider before upgrading.

### InferencePool API and endpoint picker migration

(1.28.0) Switch `InferencePool` resources to v1 when upgrading. Istio 1.28 drops support for the alpha and release candidate versions.

(upgrade-1.28) When migrating from `v1.0.0-rc.1`, replace `spec.endpointPickerRef.portNumber` with `spec.endpointPickerRef.port.number`. Set the port explicitly when the reference kind is `Service` or omitted, including when relying on the previously inferred port `9002`.

```yaml
spec:
  endpointPickerRef:
    port:
      number: 9002
```

### BackendTLSPolicy alpha removal

(upgrade-1.28) Convert `v1alpha3` `BackendTLSPolicy` resources to `v1` before upgrading. Istiod now processes `BackendTLSPolicy` independently of `PILOT_ENABLE_ALPHA_GATEWAY_API`.

### Automatic SNI flag removal

(1.26.0) The deprecated `ENABLE_AUTO_SNI` flag has been removed.

### Removed istioctl flags

(1.25.0) Omit `--recursive` from `istioctl analyze` because analysis now always recurses. The experimental `--xds-via-agents` flag was removed from `istioctl proxy-status`.

### Metric expiry and eviction migration

(1.28.0) Replace metric-expiry settings with `StatsEviction` in the proxy bootstrap configuration.

(upgrade-1.28) Istio 1.28 removes the Pilot environment variables `METRIC_ROTATION_INTERVAL` and `METRIC_GRACEFUL_DELETION_INTERVAL`. Use the `sidecar.istio.io/statsEvictionInterval` pod annotation in their place.

### Stats compression migration

Istio 1.29 removes `sidecar.istio.io/statsCompression` (upgrade-1.29). Move its settings to `ProxyConfig.statsCompression`, using `proxy.istio.io/config` for per-pod overrides. HTTP compression of the Envoy metrics endpoint is enabled by default and offers Brotli, gzip, and Zstandard based on the encodings the client accepts (1.29.0).

To disable compression for one pod, set this annotation on the pod (upgrade-1.29):

```yaml
metadata:
  annotations:
    proxy.istio.io/config: |
      statsCompression: false
```

### GOMAXPROCS removed from Helm charts

(2026-11-istio-release-notes) Istio 1.32.0 removes `GOMAXPROCS` from all Helm charts. The Go runtime derives it from CPU limits.

## Data-plane and controller upgrade compatibility

### Gateway API CRD upgrade prerequisite

(upgrade-1.30) Install Gateway API `v1.5.x` CRDs before upgrading to Istio 1.30, which reads `TLSRoute` and `ReferenceGrant` as `gateway.networking.k8s.io/v1`. With older CRDs, Istiod stops seeing those resources, and existing TLS passthrough listeners can report `status.listeners[].attachedRoutes: 0` without a corresponding Envoy listener.

```bash
kubectl apply -k 'github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.5.1'
```

For the Experimental channel, replace `config/crd?` with `config/crd/experimental?`.

### Upgrade order for ambient dry-run authorization

(upgrade-1.29) Upgrade every ztunnel connected to an Istiod instance to 1.29 or later before setting `AMBIENT_ENABLE_DRY_RUN_AUTHORIZATION_POLICY=true` on that Istiod. Older ztunnels fully enforce any dry-run `AuthorizationPolicy` they receive.

### Ambient ServiceEntry behavior during ztunnel upgrades

(upgrade-1.28) Older ztunnel versions can NACK xDS updates carrying the new `PASSTHROUGH` service type for `ServiceEntry` resources with `resolution: NONE`. Until ztunnel is upgraded, a rejected update can leave the previous configuration in place or cause traffic for a newly added entry to pass through without waypoint selection.

### Native sidecars and webhook compatibility

(1.27.0) Eligible pods now get native sidecars by default. Set `ENABLE_NATIVE_SIDECARS=false` on Istiod to opt out. The 1.24, 1.25, and 1.26 compatibility profiles also expose this setting.

(upgrade-1.27) Native sidecar injection moves `istio-proxy` from `spec.containers` to `spec.initContainers`. Test workloads with mutating webhooks or controllers that expect to modify `istio-proxy` in `spec.containers`.

## Helm resource names and ownership

### ztunnel resource names and control-plane alignment

In 1.25.0, the ztunnel chart names resources from `.Release.Name`. Account for resource renames when upgrading a release installed under a name other than `ztunnel`. For a custom release name, pass `--set resourceName=ztunnel` when upgrading to 1.25 to keep the existing resource names and avoid downtime (upgrade-1.25).

In 1.26.0, the chart again defaults resource names to `ztunnel` regardless of the Helm release name. If you override it with `--set resourceName=my-custom-name`, configure the istiod Helm chart to use the same ztunnel resource name (upgrade-1.26).

### Base Helm chart RBAC and service-account removals

(upgrade-1.29) The `base` Helm chart removes the following duplicate resources in 1.29, so update references to the names provided by the `istiod` chart. For suffixed names, the old chart used `-<global.istioNamespace>` and the `istiod` chart adds `-<revision>` when set, then appends `-<release namespace>` for cluster-scoped resources.

| Kind | Base chart name | Istiod chart name |
| --- | --- | --- |
| `ClusterRole` | `istiod` | `istiod-clusterrole` |
| `ClusterRole` | `istiod-reader` | `istio-reader-clusterrole` |
| `ClusterRoleBinding` | `istiod` | `istiod-clusterrole` |
| `Role` | `istiod` | `istiod` |
| `RoleBinding` | `istiod` | `istiod` |
| `ServiceAccount` | `istiod-service-account` | `istiod` |

### Webhook field ownership with server-side apply

(1.30.0) Helm 4 upgrades omit `failurePolicy` from the rendered `ValidatingWebhookConfiguration` so the webhook controller retains ownership. For workflows that apply `helm template` output server-side, set `base.validationFailurePolicy: Fail` to avoid a field ownership conflict.

(2026-09-istio-release-notes) In 1.31.1, the `default` Helm chart stops hardcoding `failurePolicy: Ignore` in its `ValidatingWebhookConfiguration`. This fixes a field ownership conflict during server-side `helm upgrade`.

## Dashboard compatibility

### Grafana dashboard minimum version

(upgrade-1.25) The dashboards bundled with Istio 1.25 require Grafana 7.2 or later.

### Regenerate bundled Grafana dashboards

(upgrade-1.27) Regenerate Istio's bundled Grafana dashboards after upgrading to 1.27 to pick up the explicit dashboard UIDs that keep links between dashboards stable.
