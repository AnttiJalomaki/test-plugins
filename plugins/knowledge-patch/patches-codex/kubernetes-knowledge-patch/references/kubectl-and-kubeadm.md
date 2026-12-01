# Kubectl and Kubeadm

## Kubectl preferences and credential plugins

### Kuberc aliases and flag defaults

*Attribution: 1.33-guide.*

Set `KUBECTL_KUBERC=true` to opt in to alpha aliases and flag defaults stored in `~/.kube/kuberc`. To use another file, run `KUBECTL_KUBERC=true kubectl --kuberc /var/kube/rc get pods`.

*Attribution: 1.34-guide.*

Kubectl v1.34 enables the beta preferences file by default, so an existing kuberc can affect commands without setting `KUBECTL_KUBERC=true`.

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

The `preferences` field in kubeconfig is deprecated. Put kubectl aliases and flag defaults in `kuberc`.

### Kuberc credential policy, allowlists, and bypass

*Attribution: 1.35-guide.*

Use `credentialPluginPolicy` in `kuberc` to set the policy for credential plugins invoked by kubectl. Use `credentialPluginAllowlist` to restrict the permitted plugins to an explicit list.

*Attribution: 1.36.0.*

Rename `name` to `command` in `credentialPluginAllowlist` entries, for example `credentialPluginAllowlist: [{command: example-credential-plugin}]`.

*Attribution: 1.36.*

Set `KUBERC=off` or `KUBECTL_KUBERC=false` to bypass the preferences file and its credential plugin policy for that invocation.

```sh
KUBERC=off kubectl get pods
```

## Kubectl output, manifests, and plugins

### KYAML output and enablement

*Attribution: 1.34-guide.*

Use `KUBECTL_KYAML=true kubectl get pods -o kyaml` with kubectl v1.34. KYAML manifests also work as YAML input with older kubectl clients.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

`kubectl get -o kyaml` is available by default in v1.35. Set `KUBECTL_KYAML=false` to turn it off.

### Null metadata values in kubectl apply

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

`kubectl apply` converts YAML null values in labels and annotations to empty strings. Remove the key from a previously applied manifest when you intend to delete that label or annotation.

### Secret values in kubectl diff

*Attribution: changelog-1.36-part-001.*

Use `kubectl diff --show-secret -f secret.yaml` to display Secret values explicitly in the diff.

### Kubectl explain links to external schema documentation

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`kubectl explain` displays the OpenAPI `externalDocs` description and URL for a resource or field when the schema provides them. Short output omits this block.

### Kubectl describes node ResourceSlices

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`kubectl describe node` lists ResourceSlice names, drivers, and pools when the ResourceSlice API is available.

### Events in kubectl describe output

*Attribution: 1.36.0.*

`kubectl describe` shows related events by default when describing a single object. Pass `--show-events` explicitly when describing multiple objects or matching by name prefix, for example `kubectl describe pods --show-events`.

### Kubeconfig server prefixes with raw kubectl requests

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

`kubectl create`, `delete`, `get`, and `replace` honor the kubeconfig server's URL path when used with `--raw`. For example, with `server: https://api.example.com/k8s`, `kubectl get --raw /version` requests `/k8s/version`.

### Namespace in kubectl delete output

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Human-readable `kubectl delete` output now includes the namespace for namespaced resources. Update scripts that match the old confirmation line.

### Kubectl execution tracing

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Use `kubectl --profile=trace get pods` to capture a trace of a kubectl invocation.

### Removed kubectl patch override

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Remove `KUBECTL_OPENAPIV3_PATCH` from client environments and scripts. Kubectl no longer uses this variable to control OpenAPI v3 patching.

### Removed kubectl beta PDB support

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Kubectl drops support for `policy/v1beta1` PodDisruptionBudgets. Use `apiVersion: policy/v1` for PodDisruptionBudgets managed with kubectl.

### RBAC reconciliation retries conflicts

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

`kubectl auth reconcile` retries reconciliation when it receives a conflict error.

### ServiceAccount counts in kubectl output

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Human-readable `kubectl get` and `kubectl describe` output for ServiceAccounts omits counts of referenced tokens and Secrets.

### Kubectl plugin executable path

*Attribution: 2026-08-kubernetes-release-notes-1.*

When kubectl runs a plugin, it sets `KUBECTL_PATH` to its own executable path. Use that path when the plugin needs to invoke the same kubectl binary.

## Kubectl observation, autoscaling, and interactive sessions

### Wait for multiple kubectl conditions

*Attribution: 1.36.0.*

Repeat `--for` to wait for multiple conditions in one command, for example `kubectl wait --for=condition=PodScheduled --for=condition=Ready pod/my-pod`.

### Kubectl debug defaults to the general profile

*Attribution: 1.36.0.*

`kubectl debug` now uses `general` by default. Pass `--profile=legacy` explicitly if you depend on its behavior. Removal of the legacy profile is planned for v1.39.

### Kubectl attach and run can detach without stopping the container

*Attribution: changelog-1.36-part-001.*

Set `--detach-keys` on `kubectl attach` or `kubectl run` to choose the key sequence for leaving an attached session.

```sh
kubectl attach -it pod/demo --detach-keys=ctrl-x,ctrl-y
```

### Kubectl logs can wait for container startup

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`kubectl logs -f` waits when a Pod is in `ContainerCreating` or `PodInitializing`. Log-following scripts can invoke it while startup is still in progress.

### Autoscale API selection and resource targets

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

`kubectl autoscale` tries `autoscaling/v2` first and falls back to `autoscaling/v1` if v2 is unavailable or the request fails.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Use kubectl's `--cpu` and `--memory` flags to specify resource targets, for example `kubectl autoscale deployment web --min=2 --max=5 --cpu=500m --memory=256Mi`. The `--cpu-percent` flag is deprecated.

### Swap reporting with kubectl top

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Run `kubectl top node --show-swap` or `kubectl top pod --show-swap` to include swap usage in the output.

### Ignore missing resources when starting a kubectl watch

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

`kubectl get pod example --watch --ignore-not-found` now suppresses the not-found error if the named Pod is missing when the watch starts.

### Node run requests through kubectl proxy

*Attribution: 2026-11-kubernetes-release-notes.*

The default `kubectl proxy` filter now rejects requests to the node `run` API path.

## Kubeadm configuration APIs, flags, and manifest customization

### Kubeadm honors the v1beta3 control-plane timeout

*Attribution: 1.33.0.*

Kubeadm v1.33.5 honors `apiServer.timeoutForControlPlane` in an existing v1beta3 `ClusterConfiguration` even though v1beta4 is the default configuration API.

### Kubeadm preserves the order of extra arguments

*Attribution: 1.33.0.*

Kubeadm v1.33.8 preserves the order of configured `extraArgs` overrides in the generated manifests. List repeated order-sensitive flags such as `--service-account-issuer` in the sequence you want kubeadm to emit.

```yaml
apiServer:
  extraArgs:
    - name: service-account-issuer
      value: https://issuer.example.com
    - name: service-account-issuer
      value: https://old-issuer.example.com
```

### Kubeadm validates and migrates upgrade configurations

*Attribution: changelog-1.36-part-001.*

`kubeadm config validate` and `kubeadm config migrate` now accept `v1beta4` `UpgradeConfiguration` documents. Pass `--allow-deprecated-api` to `config validate` to suppress deprecated API warnings.

### Kubeadm v1beta3 configuration removal

*Attribution: 2026-08-kubernetes-release-notes-2.*

Kubeadm removes the `kubeadm.k8s.io/v1beta3` API and the `PublicKeysECDSA` gate. Use the v1.35 kubeadm binary to migrate existing files to `v1beta4`, which selects ECDSA through `ClusterConfiguration.encryptionAlgorithm`.

```sh
kubeadm config migrate --old-config kubeadm-v1beta3.yaml --new-config kubeadm-v1beta4.yaml
```

### ECDSA P-384 for kubeadm certificates

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Set `encryptionAlgorithm` in the v1beta4 `ClusterConfiguration` to select ECDSA P-384 for newly generated keys.

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
encryptionAlgorithm: ECDSA-P384
```

### Kubeadm logging flags

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Kubeadm exposes only `--v` and `--vmodule` for klog configuration. Remove deprecated klog flags from kubeadm invocations.

### Kubeadm static Pod probe ports

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Kubeadm-generated control-plane probes use the named port `probe-port`. If a kubeadm patch changes a probe port, patch the corresponding named entry under the container's `ports` as well.

### Kubeadm kube-proxy patches

*Attribution: 2026-08-kubernetes-release-notes-1.*

Use the `kubeproxydaemonset` patch target to customize the kube-proxy DaemonSet during `kubeadm init` or `kubeadm upgrade`.

### Kubeadm upgrades accept empty kubelet arguments

*Attribution: 1.35.0.*

Starting with v1.35.1, `kubeadm upgrade` can read a `kubeadm-flags.env` file whose contents are `KUBELET_KUBEADM_ARGS=""`. On affected earlier versions, this file content could cause an upgrade to fail.

### Kubeadm upgrade dry-run files

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Set `KUBEADM_UPGRADE_DRYRUN_DIR` to choose where an upgrade dry run writes kubelet configuration files. The upgrade phase now honors the variable for those writes.

### Removed kubeadm rootless feature gate

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Remove `RootlessControlPlane` from kubeadm feature-gate settings.

## Kubeadm local endpoints, CRI sockets, and health checks

### Kubeadm checks the local API server directly

*Attribution: 1.33.0.*

Kubeadm v1.33.6 uses the local API server endpoint when waiting for the API server. In an HA setup, the check applies to the API server on the node being configured.

### Kubeadm init with a delayed load balancer

*Attribution: 1.36.0.*

Starting in v1.36.1, `kubeadm init` uses `InitConfiguration.localAPIEndpoint` for in-memory clients built from the default `admin.conf` and `super-admin.conf` paths. Initialization can proceed while the load balancer at `ClusterConfiguration.controlPlaneEndpoint` is still being provisioned.

### Local control-plane endpoints and kubeadm gate lifecycle

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

The default-enabled beta `ControlPlaneKubeletLocalMode` makes `kubeadm init` and control-plane joins configure the kubelet to use its local API server. For `kubeadm init phase kubeconfig kubelet`, use `--apiserver-advertise-address` to set that kubeconfig's server address.

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

`ControlPlaneKubeletLocalMode` is stable and locked on. To point a control-plane kubelet at another API endpoint, edit the cluster's `server` field in `/etc/kubernetes/kubelet.conf`.

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Drop the removed `ControlPlaneKubeletLocalMode` gate from kubeadm configurations. `NodeLocalCRISocket` is stable and locked to enabled.

*Attribution: 2026-08-kubernetes-release-notes-1.*

Remove `NodeLocalCRISocket` from kubeadm's v1.37 feature-gate settings.

### Per-node CRI endpoint migration

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

On upgrade with `NodeLocalCRISocket` enabled, kubeadm removes the Node annotation `kubeadm.alpha.kubernetes.io/cri-socket` and the `--container-runtime-endpoint` entry from `/var/lib/kubelet/kubeadm-flags.env`. Read the CRI endpoint from the node-local kubelet configuration after migration.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

`NodeLocalCRISocket` is enabled by default in v1.34. Read `containerRuntimeEndpoint` from `/var/lib/kubelet/instance-config.yaml` on each kubeadm-managed node.

### Control-plane health checks and gate removal

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

With beta `WaitForAllControlPlaneComponents`, kubeadm checks each control-plane component at the address and port taken from the arguments in its static Pod manifest.

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

`WaitForAllControlPlaneComponents` is locked on. Remove any `false` override and ensure all local control-plane components can pass their health checks during kubeadm initialization.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Drop `WaitForAllControlPlaneComponents` from kubeadm feature-gate settings because the gate was removed.

### Kubeadm upgrades with custom node names

*Attribution: 1.34.0.*

With v1.34.2, `kubeadm upgrade node` retrieves the Node's registered name even when it differs from the host name.

### Kubeadm retries Node patches

*Attribution: 1.34.0.*

When kubeadm v1.34.4 gets or patches a Node, it retries API errors within the polling deadline, including errors outside the previous retry allowlist.

### Dedicated kubelet client role in kubeadm

*Attribution: changelog-1.36-part-001.*

Starting in v1.36.1, kubeadm uses the `system:kubelet-api-admin` ClusterRole for the API server's kubelet client.

### Kubeadm shared kubelet DNS configuration

*Attribution: 2026-09-kubernetes-release-notes.*

Starting in v1.37.1, `kubeadm init` excludes the node-specific `systemd-resolved` path from the `resolvConf` configuration it writes to the cluster-wide `kubelet-config` ConfigMap.

## Kubeadm preflight, upgrades, and reset

### Kubeadm preflight on cgroup v2 hosts

*Attribution: 1.33.0.*

Kubeadm v1.33.6 drops version-specific cgroup kernel configuration checks, so a cgroup v2 host can pass preflight without v1-only kernel options.

### Kubeadm reset tolerates a mount error

*Attribution: 1.34.0.*

Starting in v1.34.6, `kubeadm reset` ignores `EINVAL` when unmounting peer mounts under `/var/lib/kubelet`.

### FlexVolume upgrades with kubeadm

*Attribution: 1.36.0.*

Kubeadm stops mounting the FlexVolume plugin directory in the controller-manager static Pod. If you still need FlexVolume, configure a custom controller-manager image with the tools your plugin needs, pass `--flex-volume-plugin-dir`, and mount `/usr/libexec/kubernetes/kubelet-plugins/volume/exec` through kubeadm's `controllerManager.extraVolumes` before upgrading.

### Kubeadm upgrade preflight timeout

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

The `CreateJob` preflight check in `kubeadm upgrade` now waits up to one minute. If pulling the pause image is slow, pre-pull the target images with `kubeadm config images pull --kubernetes-version v1.36.0-rc.0`.

### Kubeadm host tool checks

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Preflight now checks for `cp` and `losetup` on Linux and `xcopy` on Windows. The Linux checks for `nsenter`, `ip`, `iptables`, `ethtool`, `tc`, and `touch` have been removed, while kubelet and kube-proxy can still require `iptables` at runtime.

### Disabled kubeadm add-ons during upgrade

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Kubeadm skips an add-on during upgrade when it is disabled in the `ClusterConfiguration`.

### Kubeadm Linux kernel preflight

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

A Linux kernel version check that fails now produces a warning and lets kubeadm continue.

### Kubeadm override for cgroup v1 hosts

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

If you must upgrade a cgroup v1 host, ignore the `SystemVerification` preflight error and set `failCgroupV1: false` in the kubelet configuration stored in the `kube-system/kubelet-config` ConfigMap before upgrading. The preflight check reports an error for a v1.35 or newer kubelet and a warning for older kubelets.

### Kubeadm port preflight bind addresses

*Attribution: 2026-08-kubernetes-release-notes-1.*

The control-plane and etcd `Port-xx` checks test the component's configured bind address, including a `--bind-address` override. This lets kubeadm validate a port on the interface where the component will listen.

## Kubeadm etcd membership, configuration, and recovery

### Etcd join and bootstrap phases

*Attribution: 1.33.0.*

With `ControlPlaneLocalMode` disabled, kubeadm v1.33.7 exposes `kubeadm join phase etcd-join` for running the etcd join step on demand.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Use `kubeadm join phase control-plane-join etcd-join` in automation that invoked the now-hidden `etcd` subphase. The `kubelet-wait-bootstrap` phase now always runs during `kubeadm join`.

### Etcd learner startup and promotion

*Attribution: 1.33.0.*

Starting in v1.33.8, `kubeadm join` waits for the etcd learner to start before promoting it. In v1.33.10, kubeadm also leaves learners out of the etcd client endpoint list.

*Attribution: 1.34.10.*

`kubeadm join` can proceed if etcd successfully promotes a learner but the client gets a transient error. Kubeadm skips the promotion call when the member is already a voter.

### Kubeadm join timeout for kubeadm-config

*Attribution: 1.34.10.*

`kubeadm join` uses the `KubernetesAPICall` timeout, which defaults to one minute, to fetch the `kubeadm-config` ConfigMap. `kubeadm reset` still uses the short 350 ms retry window.

### Kubeadm assesses etcd quorum

*Attribution: 1.36.0.*

Starting in v1.36.1, kubeadm's etcd health check passes when enough voting members are healthy to form a quorum, even if some members are unavailable.

### Etcd minimum version and flag migration

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001, changelog-1.36-part-001.*

For kubeadm's local etcd, replace `--experimental-initial-corrupt-check` with `--feature-gates=InitialCorruptCheck=true`, and replace `--experimental-watch-progress-notify-interval` with `--watch-progress-notify-interval`. Kubeadm requires etcd 3.6 or later in v1.36.

### Kubeadm etcd upgrade planning

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Use `kubeadm upgrade plan --etcd-upgrade=false` to omit the etcd upgrade from the plan. The v1beta4 `UpgradeConfiguration` equivalent is `plan.etcdUpgrade: false`.

### Kubeadm etcd client timeout

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Kubeadm honors `timeouts.etcdAPICall` in v1beta4 configuration for etcd client operations. Clusters that set a custom value now use it in place of the previous fixed two-minute timeout.

### Kubeadm external etcd HTTP endpoints

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

In a v1beta4 `ClusterConfiguration`, set `etcd.external.httpEndpoints` to the etcd HTTP listeners for `/health` and `/metrics`. When omitted, `etcd.external.endpoints` handles both HTTP and gRPC traffic.

### Default etcd version

*Attribution: 2026-08-kubernetes-release-notes-1.*

The default etcd version is v3.7.0.

### Kubeadm etcd version for older control planes

*Attribution: 2026-08-kubernetes-release-notes-2.*

Kubeadm selects etcd v3.6.11 for supported v1.34, v1.35, and v1.36 control planes.

### etcd backups and rollback in kubeadm

*Attribution: 2026-11-kubernetes-release-notes.*

Before upgrading etcd, kubeadm retries failed backup copies for up to 30 seconds. The backup directory now contains the contents of the etcd member directory directly, and automatic rollback after a failed upgrade restores them to the member directory.

### etcd membership checks during join and reset

*Attribution: 2026-11-kubernetes-release-notes.*

Kubeadm now retries transient errors when listing etcd members during control-plane join and reset.
