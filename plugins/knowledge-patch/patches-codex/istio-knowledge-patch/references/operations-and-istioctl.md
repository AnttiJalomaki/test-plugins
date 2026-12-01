# Operations and istioctl

## CLI compatibility and configuration analysis

### Removed istioctl flags (1.25.0)

Omit `--recursive` from `istioctl analyze` because analysis now always recurses. The experimental `--xds-via-agents` flag was removed from `istioctl proxy-status`.

### CUSTOM authorization policy inspection (1.25.0)

`istioctl x authz check` now reports policies with `action: CUSTOM`.

### Selective configuration analysis (1.26.0)

`istioctl analyze` can now run specific analyzer checks.

### Istiod configuration diagnostics (1.30.0)

Istiod now logs configuration analysis warnings and errors for all Istio resource types, including `DestinationRule`, `EnvoyFilter`, and `Sidecar`.

### Kubernetes client timeout (1.27.0)

Use a root flag such as `istioctl --kubeclient-timeout=30s proxy-status` to override the 15-second Kubernetes client timeout. Other command timeouts, including installation timeouts, are independent.

### Kubernetes API request deadlines (2026-10-istio-release-notes)

In 1.29.9, 1.30.6, and 1.31.2, Istio components cancel stalled Kubernetes API requests using `ISTIO_KUBE_HEADER_TIMEOUT` (default `90s`) and `ISTIO_KUBE_REQUEST_TIMEOUT` (default `15m`). Set either value to `0` to disable its deadline, and monitor `kube_client_deadline_fired_total` for cancellations.

## Proxy inspection, logs, and bug reports

### Dynamic proxy-status columns (1.27.0)

`istioctl proxy-status` now adds table columns dynamically for the xDS and CRD types it reports.

### Structured proxy status (1.30.0)

`istioctl proxy-status -n default -o yaml` reports proxy status for the `default` namespace. Use `-o json` for JSON output.

### Headers in combined proxy configuration output (1.29.0)

`istioctl ztunnel-config all` and `istioctl proxy-config all` now print headers in their combined output.

### Ztunnel configuration inspection (1.30.0)

`istioctl ztunnel-config workload` and `istioctl ztunnel-config connections` support filtering by pod name. Structured output from `istioctl ztunnel-config service` now includes `canonical` and `cidrVips`.

### Proxy admin port override (1.28.0)

Use `--proxy-admin-port` with `istioctl experimental authz`, `istioctl proxy-status`, `istioctl bug-report`, or `istioctl experimental describe` to connect to a proxy configured with a custom admin port.

### ztunnel-config admin port override (1.29.0)

Use `--proxy-admin-port` with `istioctl ztunnel-config` to inspect a ztunnel listening on a custom admin port.

### Smaller istioctl bug reports (1.30.0)

`istioctl bug-report --tail=500` limits logs to 500 lines per container. Use `--skip-cluster-dump`, `--skip-analyze`, `--skip-proxy-debug`, `--skip-netstat`, or `--skip-coredumps` to omit the corresponding sections.

### Standalone bug-report log duration (2026-10-istio-release-notes)

In 1.30.7, `istioctl bug-report --duration=30m` filters logs to a 30-minute window when `--end-time` is omitted.

### Combined admin logging flags (1.28.0)

`istioctl admin log` now accepts `--level` and `--stack-trace-level` together.

## Revisions, waypoints, and workload groups

### Revision selection for Istiod dashboards (1.27.0)

`istioctl dashboard controlz` and `istioctl dashboard istiod-debug` now accept `--revision` to select the control plane revision.

### Automatic default revision in istioctl (1.28.0)

Commands that accept `--revision` now use the revision configured by `istioctl tag set default --revision <rev>` when the flag is omitted.

### Waypoint deletion scope

(1.25.0) `istioctl waypoint delete` can target waypoints for a specified revision. With `--all`, it deletes only waypoint gateways.

(1.26.0) Deletion by name is also restricted to waypoint Gateways.

### Waypoint traffic type and revision labels (1.26.0)

Waypoint generation with `istioctl` now supports specifying `istio.io/waypoint-for` and `istio.io/rev` together.

### Waypoint status controls (1.29.0)

`istioctl waypoint status` waits for readiness by default. Run `istioctl waypoint status --all-namespaces --wait=false` to see the current status across namespaces immediately.

### Workload-group network and locality

(1.25.0) Pass `--network` to `istioctl experimental workload group create` to set the workload group’s network.

(1.26.0) Use `--locality` with `istioctl experimental workload group create` to set the new workload group's locality.

### Cluster alias validation (1.27.0)

`istioctl` now validates that `--clusterAliases` specifies at most one alias per cluster.

### TLS server name in remote-secret kubeconfigs (1.26.0)

Pass `--tls-server-name=api.example.com` to `istioctl create-remote-secret` to set the generated kubeconfig's `tls-server-name`. Use the name expected by the certificate when `server` points to a gateway proxy hostname.

### IstioOperator gateway tags (1.26.0)

`istioctl` now honors the image `tag` set in `IstioOperator` ingress and egress gateway configuration.

## Control-plane discovery and debug requests

### Proxy-to-pod lookup by IP (1.27.0)

Set `ENABLE_PROXY_FIND_POD_BY_IP=true` on Istiod to fall back to matching a proxy to its pod by IP when the name-and-namespace lookup fails.

### Filter watched resources (1.29.0)

Set `PILOT_IGNORE_RESOURCES` on Istiod to a comma-separated list of resource names and prefixes to exclude from the watcher. Use `PILOT_INCLUDE_RESOURCES` to retain specific resources matched by that list, for example when running a Gateway API-only controller.

### WDS push debounce control (2026-10-istio-release-notes)

In 1.31.2, `PILOT_ENABLE_WDS_DEBOUNCE` defaults to `true`. Set it to `false` on Istiod to let workload discovery pushes skip debouncing independently of endpoint discovery pushes.

### Exact proxy IDs for Istiod debug requests (2026-10-istio-release-notes)

In 1.29.9, 1.30.6, and 1.31.2, use `proxyID=<pod>.<namespace>` or the full connection ID with `/debug/config_dump`, `/debug/edsz`, and the xDS `istio.io/debug/config_dump` type.
