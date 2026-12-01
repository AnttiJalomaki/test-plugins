# Operations and istioctl

## Analysis and authorization inspection

### CUSTOM authorization policy inspection

(1.25.0) `istioctl x authz check` now reports policies with `action: CUSTOM`.

### Selective configuration analysis

(1.26.0) `istioctl analyze` can now run specific analyzer checks.

### Istiod configuration diagnostics

(1.30.0) Istiod now logs configuration analysis warnings and errors for all Istio resource types, including `DestinationRule`, `EnvoyFilter`, and `Sidecar`.

## Proxy status, configuration, and dashboards

### Dynamic proxy-status columns

(1.27.0) `istioctl proxy-status` now adds table columns dynamically for the xDS and CRD types it reports.

### Structured proxy status

(1.30.0) `istioctl proxy-status -n default -o yaml` reports proxy status for the `default` namespace. Use `-o json` for JSON output.

### Headers in combined proxy configuration output

(1.29.0) `istioctl ztunnel-config all` and `istioctl proxy-config all` now print headers in their combined output.

### Ztunnel configuration inspection

(1.30.0) `istioctl ztunnel-config workload` and `istioctl ztunnel-config connections` support filtering by pod name. Structured output from `istioctl ztunnel-config service` now includes `canonical` and `cidrVips`.

### Revision selection for Istiod dashboards

(1.27.0) `istioctl dashboard controlz` and `istioctl dashboard istiod-debug` now accept `--revision` to select the control plane revision.

### Automatic default revision in istioctl

(1.28.0) Commands that accept `--revision` now use the revision configured by `istioctl tag set default --revision <rev>` when the flag is omitted.

### Proxy admin port override

(1.28.0) Use `--proxy-admin-port` with `istioctl experimental authz`, `istioctl proxy-status`, `istioctl bug-report`, or `istioctl experimental describe` to connect to a proxy configured with a custom admin port.

### ztunnel-config admin port override

(1.29.0) Use `--proxy-admin-port` with `istioctl ztunnel-config` to inspect a ztunnel listening on a custom admin port.

### Combined admin logging flags

(1.28.0) `istioctl admin log` now accepts `--level` and `--stack-trace-level` together.

## Workload groups and cluster credentials

### Workload-group network and locality

(1.25.0) Pass `--network` to `istioctl experimental workload group create` to set the workload group’s network.

(1.26.0) Use `--locality` with `istioctl experimental workload group create` to set the new workload group's locality.

### Cluster alias validation

(1.27.0) `istioctl` now validates that `--clusterAliases` specifies at most one alias per cluster.

### TLS server name in remote-secret kubeconfigs

(1.26.0) Pass `--tls-server-name=api.example.com` to `istioctl create-remote-secret` to set the generated kubeconfig's `tls-server-name`. Use the name expected by the certificate when `server` points to a gateway proxy hostname.

## Waypoint management

### Waypoint deletion scope

`istioctl waypoint delete` can target waypoints for a specified revision. With `--all`, it deletes only waypoint gateways (1.25.0). Deletion by name is also restricted to waypoint Gateways (1.26.0).

### Waypoint traffic type and revision labels

(1.26.0) Waypoint generation with `istioctl` now supports specifying `istio.io/waypoint-for` and `istio.io/rev` together.

### Waypoint status controls

(1.29.0) `istioctl waypoint status` waits for readiness by default. Run `istioctl waypoint status --all-namespaces --wait=false` to see the current status across namespaces immediately.

## Timeouts and bug reports

### Kubernetes client timeout

(1.27.0) Use a root flag such as `istioctl --kubeclient-timeout=30s proxy-status` to override the 15-second Kubernetes client timeout. Other command timeouts, including installation timeouts, are independent.

### Kubernetes API request deadlines

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, Istio components cancel stalled Kubernetes API requests using `ISTIO_KUBE_HEADER_TIMEOUT` (default `90s`) and `ISTIO_KUBE_REQUEST_TIMEOUT` (default `15m`). Set either value to `0` to disable its deadline, and monitor `kube_client_deadline_fired_total` for cancellations.

### Smaller istioctl bug reports

(1.30.0) `istioctl bug-report --tail=500` limits logs to 500 lines per container. Use `--skip-cluster-dump`, `--skip-analyze`, `--skip-proxy-debug`, `--skip-netstat`, or `--skip-coredumps` to omit the corresponding sections.

### Standalone bug-report log duration

(2026-10-istio-release-notes) In 1.30.7, `istioctl bug-report --duration=30m` filters logs to a 30-minute window when `--end-time` is omitted.
