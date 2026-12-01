# AKS and containers

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## AKS clusters and node pools

### AKS ACNS performance configuration

*Attribution: `2.85.0`.*

ACNS performance can be configured through `az aks create` and `az aks update`.

### AKS Advanced Container Networking Services

*Attribution: `2.68.0`.*

Enable ACNS with `--enable-acns` on `az aks create` or `az aks update`. Pair it with `--disable-acns-observability` or `--disable-acns-security` to opt out of those features, or use `az aks update --disable-acns` to turn off ACNS on an existing cluster.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-acns --disable-acns-observability
```

### AKS advanced network policy modes

*Attribution: `2.79.0`.*

Set `--acns-advanced-networkpolicies` on `az aks create` or `az aks update` to select `None`, `L7`, or `FQDN` for Advanced Container Networking Services.

```sh
az aks update -g "$resource_group" -n "$cluster" --acns-advanced-networkpolicies FQDN
```

### AKS API server VNet integration

*Attribution: `2.73.0`.*

`az aks create` and `az aks update` support API server VNet integration, including enabling it on an existing cluster through the update command.

### AKS App Routing and DNS zones

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, pass `--enable-app-routing` to `az aks create` to enable the add-on at provisioning. Use `az aks approuting` to manage the add-on on an existing cluster and `az aks approuting zone` to manage its DNS zone associations.

```sh
az aks approuting zone list --resource-group "$resource_group" --name "$cluster"
```

### AKS App Routing with Istio

*Attribution: `2.86.0`.*

Use `--enable-app-routing-istio` or `--disable-app-routing-istio` on `az aks create` or `az aks update` to control the App Routing Istio gateway.

### AKS Application Gateway add-on role

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.67.0, enabling the Application Gateway Ingress Controller add-on with `az aks enable-addon` uses the Network Contributor role in place of Contributor.

### AKS application monitoring

*Attribution: `2.86.0`.*

Use `az aks update --enable-azure-monitor-app-monitoring` to enable Azure Monitor Application Monitoring auto-instrumentation on an existing cluster.

### AKS application security groups and host ports

*Attribution: `2.70.0`.*

On `az aks create` and `az aks nodepool add`, supply `--allowed-host-ports` when you use `--asg-ids`. Passing `--asg-ids` alone now returns an error.

### AKS arguments removed in 2.67.0

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Remove `--uptime-sla` and `--no-uptime-sla` from `az aks create` and `az aks update` calls. Cluster creation also drops `--aad-client-app-id`, `--aad-server-app-id`, and `--aad-server-app-secret`, and `az aks trustedaccess rolebinding create` drops the deprecated `-r` argument.

### AKS artifact streaming

*Attribution: `2.87.0`.*

Control image artifact streaming on an existing AKS cluster with `--enable-artifact-streaming` or `--disable-artifact-streaming`.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-artifact-streaming
```

### AKS Automatic managed system pool networking

*Attribution: `2.86.0`.*

To use your own virtual network with an AKS Automatic cluster that has a managed system pool, enable the hosted system pool and specify the subnet IDs at creation.

```sh
az aks create -g "$resource_group" -n "$cluster" --sku automatic \
  --enable-hosted-system --system-node-subnet-id "$system_subnet_id" \
  --node-subnet-id "$node_subnet_id"
```

### AKS Automatic monitoring readiness

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az aks create --sku automatic` waits for the long-running operations that provision Azure Monitor metrics resources before it returns.

### AKS Automatic SKU

*Attribution: `2.77.0`.*

Use `--sku` with `az aks create` or `az aks update` to select the Automatic SKU.

```sh
az aks create -g "$resource_group" -n "$cluster" --sku automatic --generate-ssh-keys
```

### AKS Automatic SSH keys

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.90.0, `az aks create --sku automatic` skips SSH key configuration. Scripts can omit `--generate-ssh-keys` for Automatic clusters.

### AKS autoscaler profile booleans

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az aks update` serializes boolean values in the autoscaler profile as booleans.

### AKS bootstrap artifacts

*Attribution: `2.71.0`.*

`az aks create` and `az aks update` accept `--bootstrap-artifact-source` to select the source of cluster bootstrap artifacts and `--bootstrap-container-registry-resource-id` to identify the container registry by resource ID.

### AKS CLI installation in Cloud Shell

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.30 fixes an SSL certificate verification failure when running `az aks install-cli` in Cloud Shell.

### AKS connector Helm chart

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.28, `az aks install-connector` defaults to the `virtual-kubelet-for-aks` Helm chart. It also accepts `--aci-container-group`, `--location`, and `--image-tag` to configure the connector.

### AKS connector permissions with an omitted resource group

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

In 2.0.32, `az aks install-connector` fixes the permission error that could occur when `--aci-resource-group` was omitted.

### AKS Container Insights onboarding

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Pass `--enable-azure-monitor-logs` to `az aks create` or `az aks update` to onboard Container Insights through the Azure Monitor profile with managed identity authentication. Use `az aks update --disable-azure-monitor-logs` to offboard it. The new onboarding option supersedes `--enable-msi-auth-for-monitoring`, which is deprecated on `create`, `update`, and `enable-addons`.

### AKS Container Insights syslog and Prometheus scraping

*Attribution: `2026-10-microsoft-azure-release-notes`.*

On `az aks create` or `az aks update`, set `--syslog-port` to configure the syslog port. Toggle Prometheus scraping for Container Insights with `--enable-prometheus-metrics-scraping` or `--disable-prometheus-metrics-scraping`.

### AKS container log schema

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, `az aks create` defaults to Container Log V2 without the previous region restriction. Check Container Insights queries that assume new clusters use the `ContainerLog` table.

### AKS container network logs

*Attribution: `2.84.0`.*

Pass `--enable-container-network-logs` on `az aks create` or `az aks update` to enable container network logs. Disable them on an existing cluster with `az aks update --disable-container-network-logs`.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-container-network-logs
```

### AKS control plane metrics

*Attribution: `2.88.0`.*

On `az aks create` or `az aks update`, set `--enable-control-plane-metrics` (alias `--enable-cp-metrics`) to enable Azure Monitor managed Prometheus metrics for the control plane. On an existing cluster, use `az aks update --disable-control-plane-metrics` (alias `--disable-cp-metrics`) to disable them.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-control-plane-metrics
```

### AKS control-plane upgrade confirmation

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

In 2.80.0, the confirmation text for `az aks upgrade --control-plane-only` changed. Interactive scripts that match the old text must account for the change.

### AKS cost analysis

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, pass `--enable-cost-analysis` on `az aks create` or `az aks update` to export Kubernetes namespace and deployment details to Cost Analysis.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-cost-analysis
```

### AKS creation defaults

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.75, `az aks create` defaults to `--load-balancer-sku standard` and `--vm-set-type virtualmachinescalesets` when the Kubernetes version supports them. In 2.7.0 the default node VM SKU changes to `Standard_D2s_v3`.

### AKS creation without SSH keys

*Attribution: `2.80.0`.*

`az aks create` now defaults to `--no-ssh-key`. Scripts that need node SSH access must opt in to SSH key setup.

### AKS custom CA trust certificates

*Attribution: `2.72.0`.*

Supply custom CA trust certificates with `--custom-ca-trust-certificates` on `az aks create` or `az aks nodepool add`.

### AKS default maintenance window

*Attribution: `2.88.0`.*

`az aks maintenanceconfiguration add` and `update` support the `maintenanceWindow` format for the `default` maintenance configuration.

### AKS deployment safeguards

*Attribution: `2.76.0`.*

Use the `az aks safeguards` command group to manage deployment safeguards on an AKS cluster.

### AKS detection of existing Container Storage settings

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az aks update` recognizes Azure Container Storage extension settings expressed in lowercase or as Boolean values.

### AKS device-code kubeconfigs

*Attribution: `2.78.0`.*

`az aks get-credentials` converts device-code kubeconfigs to Azure CLI token format so Kubernetes authentication can use the Azure CLI session.

### AKS GPU driver installation

*Attribution: `2.72.0`.*

On `az aks nodepool add`, use `--gpu-driver install` to install the GPU driver or `--gpu-driver none` to skip installation.

### AKS High Log Scale Mode

*Attribution: `2.74.0`.*

`--enable-high-log-scale-mode` is now a regular CLI option on `az aks create` and `az aks enable-addons`.

### AKS HTTP proxy controls

*Attribution: `2.85.0`.*

Use `az aks update --enable-http-proxy` or `az aks update --disable-http-proxy` to control the HTTP proxy on an existing cluster.

### AKS identity bindings

*Attribution: `2.89.0`.*

Use the `az aks identity-binding` command group to manage trust domain bindings for a managed cluster.

### AKS identity selection at creation

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az aks create` rejects combining `--enable-managed-identity` with service principal credentials. If you omit the service principal ID and secret, the CLI still enables managed identity.

### AKS IP families on existing clusters

*Attribution: `2.68.0`.*

`az aks update` now accepts `--ip-families` to change the IP families configured on an existing cluster.

### AKS Istio CNI

*Attribution: `2.86.0`.*

Configure Istio CNI when enabling the mesh with `az aks mesh enable`. Use the `az aks mesh proxy-redirection-mechanism` command group to manage proxy redirection.

### AKS KAITO add-on

*Attribution: `2.76.0`.*

Pass `--enable-ai-toolchain-operator` to `az aks create` or `az aks update` to enable the KAITO add-on.

### AKS kubeconfig formatting

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-005`.*

In Azure CLI 2.0.29, AKS writes kubeconfig files in YAML block style. Scripts that inspect generated kubeconfigs should parse the YAML so they work with either layout.

### AKS kubeconfig loading

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.27 fixes Unicode error handling in `az aks get-credentials` when it loads Kubernetes configuration files.

### AKS kubeconfig paths

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

In 2.0.22, `az aks get-credentials -f` accepts a relative path, so scripts can write the kubeconfig to the working directory.

```sh
az aks get-credentials -g "$resource_group" -n "$cluster" -f ./kubeconfig
```

### AKS Kubernetes version discovery

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.27, use `az aks get-upgrades` for upgrade targets on an existing cluster and `az aks get-versions` for versions available at creation. When `az aks create` omits the Kubernetes version, the service chooses it.

### AKS Kubernetes version when turning off auto-upgrade

*Attribution: `2.72.0`.*

When turning off auto-upgrade with `az aks update`, keep any specified Kubernetes version equal to the cluster's current version.

### AKS load balancer SKU migration

*Attribution: `2.76.0`.*

Use `az aks update` to migrate an existing cluster's load balancer from Basic to Standard.

### AKS machine availability zones

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

In 2.76.0, `az aks machine list` and `az aks machine show` include availability zones in table output.

### AKS machine inventory

*Attribution: `2.70.0`.*

Use `az aks machine list` to list machines in a node pool and `az aks machine show` to inspect one of those machines.

### AKS Managed DRANET on node pools

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Use `--enable-managed-dranet` on `az aks nodepool add` or `az aks nodepool update` to enable Managed DRANET for that pool.

### AKS Managed Gateway API

*Attribution: `2.86.0`.*

Use `--enable-gateway-api` or `--disable-gateway-api` on `az aks create` or `az aks update` to control Managed Gateway API installation.

### AKS managed namespaces

*Attribution: `2.80.0`.*

Use `az aks namespace add`, `update`, `show`, `list`, and `delete` to manage AKS managed namespaces. Use `az aks namespace get-credentials` to retrieve credentials for a namespace.

### AKS managed node resource group restrictions

*Attribution: `2.68.0`.*

Set `--nrg-lockdown-restriction-level` on `az aks create` or `az aks update` to configure the restriction level on the managed node resource group.

### AKS managed outbound IPv4 defaults

*Attribution: `2026-10-microsoft-azure-release-notes`.*

On `az aks create` and `az aks update`, setting only the managed outbound IPv6 count preserves the default managed outbound IPv4 count.

### AKS management API version

*Attribution: `2.89.0`.*

The AKS CLI module moves to management API version `2026-05-01`.

### AKS metrics with an existing Grafana role assignment

*Attribution: `2.86.0`.*

`az aks update --enable-azure-monitor-metrics` can proceed when the Grafana role assignment already exists.

### AKS monitoring add-on lookup

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

Starting in 2.85.0, `az aks enable-addons` recognizes the monitoring add-on when the AKS API returns either `omsagent` or `omsAgent` as its key.

### AKS network plugin selection

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, `az aks create` leaves the network plugin unset when `--network-plugin` is omitted, dropping the previous Python SDK default. Pass `--network-plugin` explicitly when the cluster requires a specific plugin.

### AKS node message of the day

*Attribution: `2.70.0`.*

Use `--message-of-the-day` on `az aks create` or `az aks nodepool add` to set the message of the day on the nodes.

### AKS node pool deletion and disruption budgets

*Attribution: `2.70.0`.*

Pass `--ignore-pod-disruption-budget` to `az aks nodepool delete` to delete a pool without enforcing its pods' disruption budgets.

### AKS node pool LocalDNS

*Attribution: `2.80.0`.*

Pass `--localdns-config` to `az aks nodepool add` or `az aks nodepool update` to configure the pool's LocalDNS profile.

### AKS node pool resizing

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, use `az aks nodepool update --node-vm-size` to resize a VirtualMachineScaleSets node pool.

### AKS node pool rollback

*Attribution: `2.88.0`.*

Use `az aks nodepool get-rollback-versions` to discover rollback versions and `az aks nodepool rollback` to restore the most recently used node pool configuration.

### AKS node pool rollback warnings

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.89.0 suppresses the false `az aks nodepool rollback` auto-upgrade warning when upgrade channels are disabled. Version 2.90.0 corrects the warning for clusters with only the node OS upgrade channel enabled.

### AKS node pool snapshots

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.35.0, `create`, `delete`, `list`, and `show` move from `az aks snapshot` to `az aks nodepool snapshot`. Use `--snapshot-id` with `az aks create`, `az aks nodepool add`, or `az aks nodepool upgrade` to use a snapshot for a pool.

### AKS node pool upgrade availability

*Attribution: `2.74.0`.*

`az aks nodepool add`, `update`, and `upgrade` accept `--max-unavailable` to cap the number of nodes simultaneously unavailable during an upgrade. Pass a node count or a percentage.

```sh
az aks nodepool update -g "$resource_group" --cluster-name "$cluster" -n "$pool" \
  --max-unavailable 10%
```

### AKS node provisioning

*Attribution: `2.76.0`.*

Set `--node-provisioning-mode` and `--node-provisioning-default-pools` on `az aks create` or `az aks update` to configure the cluster's provisioning mode and default pools.

### AKS node SSH access

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 accepts `--ssh-access localuser`, `--ssh-access disabled`, or `--ssh-access entraid` on `az aks create` and `az aks nodepool add` or `update`.

```sh
az aks nodepool update -g "$group" --cluster-name "$cluster" -n "$pool" --ssh-access entraid
```

### AKS node upgrade soak time

*Attribution: `2.70.0`.*

Set `--node-soak-duration 0` on `az aks nodepool upgrade` to skip the soak interval.

```sh
az aks nodepool upgrade -g "$resource_group" --cluster-name "$cluster" -n "$pool" \
  --kubernetes-version "$target_version" --node-soak-duration 0
```

### AKS node VM size default

*Attribution: `2.73.0`.*

`az aks create` and `az aks nodepool add` now leave `--node-vm-size` empty by default. Pass an explicit size when scripts depend on a particular SKU.

### AKS OpenTelemetry receivers

*Attribution: `2026-10-microsoft-azure-release-notes`.*

On `az aks create` or `az aks update`, toggle the metrics receiver with `--enable-opentelemetry-metrics` or `--disable-opentelemetry-metrics` and set its ports with `--opentelemetry-metrics-port-http` and `--opentelemetry-metrics-port-grpc`. For the logs and traces receiver, use `--enable-opentelemetry-logs-traces` or `--disable-opentelemetry-logs-traces` and set `--opentelemetry-logs-traces-port-http` and `--opentelemetry-logs-traces-port-grpc`.

### AKS OS SKU values

*Attribution: `2.86.0`.*

Use `--os-sku AzureContainerLinux` on `az aks create`, `az aks nodepool add`, or `az aks nodepool update`. For a Windows Server 2025 node pool, use `az aks nodepool add --os-sku Windows2025`.

### AKS outbound routing on existing VNets

*Attribution: `2.89.0`.*

On a cluster that uses its own VNet, omit `--vnet-subnet-id` when setting `--outbound-type` to `userDefinedRouting` or `userAssignedNATGateway` with `az aks update`. The CLI rejects these values on clusters with managed VNets.

```sh
az aks update -g "$resource_group" -n "$cluster" --outbound-type userDefinedRouting
```

### AKS outbound type

*Attribution: `2.71.0`.*

`az aks create` and `az aks update` accept `--outbound-type none` for clusters that need no AKS-configured outbound connectivity.

```sh
az aks update -g "$resource_group" -n "$cluster" --outbound-type none
```

### AKS platform-managed encryption keys

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Use `--kms-infrastructure-encryption` on `az aks create` or `az aks update` in 2.92.0 to configure KMS infrastructure encryption with platform-managed keys.

### AKS pod CIDR validation

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.49.0, `az aks create` rejects `--pod-cidr` with Azure CNI outside overlay mode. Remove the flag from scripts targeting non-overlay Azure CNI.

### AKS Pod Security Standards level

*Attribution: `2.81.0`.*

Use `--pss-level` in the `az aks safeguards` command group to choose the Pod Security Standards level for deployment safeguards.

### AKS pod-to-pod transit encryption

*Attribution: `2.85.0`.*

Set `--acns-transit-encryption-type WireGuard` on `az aks create` or `az aks update` to enable WireGuard encryption for pod-to-pod traffic. Set the value to `None` to disable it.

```sh
az aks update -g "$resource_group" -n "$cluster" --acns-transit-encryption-type WireGuard
```

### AKS registry attachment principal type

*Attribution: `2.75.0`.*

Use `--assignee-principal-type` with `az aks update --attach-acr` to specify the principal type for the registry role assignment.

### AKS registry checks in sovereign clouds

*Attribution: `2.88.0`.*

`az aks check-acr` supports sovereign-cloud clusters whose nodes report `cloud=AzureStackCloud`.

### AKS role assignment replication delays

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.88.0, `az aks create` and `az aks update` set `principalType` when creating role assignments. This avoids `PrincipalNotFound` errors caused by directory replication delays.

### AKS Run Command controls

*Attribution: `2.76.0`.*

Pass `--disable-run-command` to `az aks create` to disable Run Command at creation. On an existing cluster, use `az aks update` with `--disable-run-command` or `--enable-run-command`.

### AKS security patch channel for node operating systems

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, use `--node-os-upgrade-channel SecurityPatch` on `az aks create` or `az aks update` to select the node OS security patch channel.

```sh
az aks update -g "$resource_group" -n "$cluster" --node-os-upgrade-channel SecurityPatch
```

### AKS service mesh egress gateway

*Attribution: `2.80.0`.*

Use `az aks mesh enable-egress-gateway` and `az aks mesh disable-egress-gateway` to control the service mesh egress gateway.

### AKS SSH-key default warning

*Attribution: `2.78.0`.*

This release announces a future change to the default SSH-key behavior of `az aks create`. Pass `--no-ssh-key` explicitly when creating a cluster without SSH keys.

### AKS static egress gateways

*Attribution: `2.75.0`.*

Enable the feature with `--enable-static-egress-gateway` on `az aks create` or `az aks update`. Create a gateway node pool with `--mode Gateway` and set its egress prefix size with `--gateway-prefix-size`.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-static-egress-gateway
az aks nodepool add -g "$resource_group" --cluster-name "$cluster" -n gateway   --mode Gateway --gateway-prefix-size "$prefix_size"
```

### AKS Trusted Launch controls

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.66.0 adds `--enable-vtpm` and `--enable-secure-boot` to `az aks create` and to `az aks nodepool add` and `update`.

### AKS Ubuntu 22.04 node pools

*Attribution: `2.72.0`.*

`az aks nodepool add` and `az aks nodepool update` accept `--os-sku Ubuntu2204`.

### AKS undrainable nodes during upgrades

*Attribution: `2.74.0`.*

Set `--undrainable-node-behavior` on `az aks nodepool add`, `update`, or `upgrade` to control whether nodes that cannot be drained can be cordoned during an upgrade.

### AKS upgrade disruption limit

*Attribution: `2.88.0`.*

`az aks nodepool upgrade` now applies the supplied `--max-unavailable` value, which the command previously ignored.

### AKS upgrades and Machines mode pools

*Attribution: `2.89.0`.*

`az aks upgrade` skips Machines mode agent pools during both node image and Kubernetes version upgrades.

### AKS user-defined scheduler configuration

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 adds switches to enable and disable user-defined scheduler configuration for AKS.

### AKS version support plans

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az aks get-versions` includes a `supportPlan` column in its table output.

```sh
az aks get-versions --location "$region" -o table
```

### AKS Virtual Machines node pools

*Attribution: `2.76.0`.*

AKS commands support Virtual Machines node pools. Use `az aks update` to migrate a Virtual Machine Availability Set agent pool to the Virtual Machines pool type.

### AKS VirtualMachines pool autoscaling

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, use `--enable-cluster-autoscaler` on `az aks create` or `az aks nodepool add` to create a VirtualMachines pool in autoscale mode. On `az aks nodepool update`, `--enable-cluster-autoscaler` and `--disable-cluster-autoscaler` convert between manual and autoscale profiles, and the `az aks nodepool auto-scale add`, `update`, and `delete` commands manage individual profiles in place of `--update-cluster-autoscaler`.

### AKS Windows Server 2025 node pools

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In Azure CLI 2.92.0, upgrade a `Windows2022` pool in place with `az aks nodepool update --os-sku Windows2025`. New pools added with the `Windows2025` SKU automatically use FIPS images.

### AKS without a network policy

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.63.0, `az aks create` and `az aks update` accept `--network-policy none` to request no network policy.

### AKS workspace creation retries

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

In 2.85.0, `az aks disable-addons` retries Log Analytics workspace creation conflicts with exponential backoff.

### AKS-generated service principal lifetime

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.31, AKS-generated service principals have a five-year validity period.

### App Configuration extension for AKS connections

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.66.0, pass `--use-appconfig-extension` on `az aks connection create appconfig` to use the App Configuration extension for the connection.

### Authenticated kubelogin downloads

*Attribution: `2.82.0`.*

Pass `--gh-token` to `az aks install-cli` to authenticate the kubelogin download, for example `az aks install-cli --gh-token "$GH_TOKEN"`.

### Azure CNI static block allocation

*Attribution: `2.75.0`.*

`az aks create` and `az aks nodepool add` accept `--pod-ip-allocation-mode` to select Azure CNI Static Block Allocation.

### Azure Container Storage v1 VM SKU validation

*Attribution: `2.78.0`.*

`az aks create` now fails when enabling Azure Container Storage v1 without a VM SKU. Specify the node VM SKU when provisioning with v1.

### Azure Container Storage versions on AKS

*Attribution: `2.77.0`.*

On `az aks create` or `az aks update`, pass `--enable-azure-container-storage` to install the latest version, or add `--container-storage-version` to select a version. Use `az aks update --disable-azure-container-storage` to uninstall any installed version.

```sh
az aks update -g "$resource_group" -n "$cluster" \
  --enable-azure-container-storage --container-storage-version "$storage_version"
```

### Azure Linux 3 node pools

*Attribution: `2.78.0`.*

`az aks nodepool add` and `az aks nodepool update` accept `AzureLinux3` as an `--os-sku` value.

```sh
az aks nodepool add -g "$resource_group" --cluster-name "$cluster" -n "$pool" --os-sku AzureLinux3
```

### Azure Monitor Private Link Scope for AKS

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.61.0, pass `--ampls-resource-id` to `az aks create` or `az aks enable-addons` to configure the Azure Monitor Private Link Scope for the monitoring add-on.

### Conditional AKS operations

*Attribution: `2.69.0`.*

`az aks create`, `update`, and `delete` accept `--if-match` and `--if-none-match` for ETag preconditions. Pass the ETag you read with `--if-match` to prevent an update from overwriting a concurrent change, or use `--if-none-match '*'` to make creation conditional on the cluster being absent.

```sh
az aks update -g "$resource_group" -n "$cluster" --tags environment=prod --if-match "$etag"
```

### Container Storage v2 options on AKS

*Attribution: `2.83.0`.*

On `az aks create`, pass `--enable-azure-container-storage` without a value to enable Container Storage v2 without selecting a storage option. On an existing cluster, specify `ephemeralDisk` to enable that option or `elasticSan` to disable that option as shown below.

```sh
az aks update -g "$resource_group" -n "$cluster" --enable-azure-container-storage ephemeralDisk
az aks update -g "$resource_group" -n "$cluster" --disable-azure-container-storage elasticSan
```

### Default AKS add-on workspaces in Bleu and Delos

*Attribution: `2.84.0`.*

`az aks enable-addons` can create the default workspace in the Bleu and Delos clouds.

### Default configuration for AKS App Routing

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.73.0, `az aks create` and `az aks approuting` add a default NIC configuration for the App Routing add-on.

### Deleting specific AKS node pool machines

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, use `az aks nodepool delete-machines` to select which machines to remove from an agent pool.

### Disabling Managed DRANET

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 accepts explicit `true` or `false` values for `--enable-managed-dranet` on `az aks nodepool add` and `update`. Pass `--enable-managed-dranet false` to disable it.

### Duplicate AKS safeguards creation

*Attribution: `2.81.0`.*

`az aks safeguards create` now checks for an existing safeguards resource before creating one, preventing duplicate creation.

### Early AKS node size defaults

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.21, the default VM size for `az aks create` is `Standard_D1_v2`. In 2.0.27 it changes to `Standard_DS1_v2`, so specify `--node-vm-size` when provisioning scripts depend on a particular SKU.

### FIPS images on existing AKS node pools

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az aks nodepool update` can change FIPS image selection on an existing pool with `--enable-fips-image` or `--disable-fips-image`.

### GPU driver selection on existing AKS node pools

*Attribution: `2.82.0`.*

`az aks nodepool update` accepts `--gpu-driver install` and `--gpu-driver none` to select whether the pool installs GPU drivers.

### High Log Scale Mode on existing AKS clusters

*Attribution: `2.85.0`.*

Use `--enable-high-log-scale-mode` on `az aks update` to turn High Log Scale Mode for Container Logs on or off.

### In-place AKS managed Prometheus settings

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, `az aks update` can change managed Prometheus parameters in place on an existing cluster.

### Kata VM isolation for AKS workloads

*Attribution: `2.80.0`.*

Set `--workload-runtime KataVmIsolation` on `az aks create` or `az aks nodepool add` to select the Kata VM isolation runtime.

### kubelogin version lookup when rate-limited

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az aks install-cli` falls back to the kubelogin version file when GitHub rate-limits its API lookup.

### Managed Grafana for AKS in `usnat`

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az aks create` and `az aks update` support linking Azure Managed Grafana to the managed Prometheus add-on in the `usnat` cloud.

### Managed Prometheus in sovereign AKS clouds

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.59.0 enables the managed Prometheus add-on in the Mooncake cloud through `az aks create` and `az aks update`. Those commands block linking Azure Managed Grafana to the add-on in air-gapped clouds.

### Registry attachment for managed-identity AKS clusters

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.3.0, creating a managed-identity AKS cluster skips service principal creation. Managed-identity clusters also support registry attachment through `--attach-acr`.

### Removing AKS custom CA certificates

*Attribution: `2.79.0`.*

To clear the custom CA trust certificates on an existing cluster, pass an empty file to `az aks update --custom-ca-trust-certificates`.

```sh
empty_certificates=$(mktemp)
az aks update -g "$resource_group" -n "$cluster" --custom-ca-trust-certificates "$empty_certificates"
rm -- "$empty_certificates"
```

### Service mesh revision at AKS creation

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, pass `--revision` to `az aks create` to select the service mesh add-on revision at cluster creation.

### Ubuntu 24.04 AKS node pools

*Attribution: `2.82.0`.*

Select Ubuntu 24.04 with `--os-sku Ubuntu2404` on `az aks nodepool add` or `az aks nodepool update`.

### Unattended AKS mesh upgrade completion and rollback

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az aks mesh upgrade complete` and `az aks mesh upgrade rollback` accept `--yes` to skip confirmation.

```sh
az aks mesh upgrade complete -g "$resource_group" -n "$cluster" --yes
```

### User-assigned identity for AKS Grafana linking

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

In 2.64.0, `az aks create` and `az aks update` support a user-assigned managed identity for linking Grafana when configuring managed Prometheus.

### Windows outbound NAT on AKS node pools

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.60.0, pass `--disable-windows-outbound-nat` to `az aks nodepool add` to provision a Windows pool with Windows outbound NAT disabled.

### Zero values for AKS outbound settings

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az aks update` accepts `0` for the load balancer's outbound port and outbound IP counts and for the NAT gateway's outbound IP count.

## Azure Container Service

### Asynchronous Azure Container Service creation

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, use `az acs create --no-wait` to submit cluster creation and `az acs wait` to check for completion separately.

### Azure Container Service creation validation

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-005`.*

Starting in Azure CLI 2.0.6, use `az acs create --validate` to validate a cluster deployment without creating it.

```sh
az acs create --resource-group "$resource_group" --name "$cluster" --validate
```

### Azure Container Service orchestrator release option

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.18 adds `--orchestrator-release` to `az acs create` for preview regions. Azure CLI 2.0.21 deprecates the option.

### Default role for Azure Container Service

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

In 2.0.2, Azure Container Service provisioning changes the assigned role from Owner to Contributor.

## Azure Red Hat OpenShift

### ARO credential refresh with an invalid subnet

*Attribution: `2.72.0`.*

`az aro update` can refresh the cluster's service principal credentials when the cluster resource definition has an invalid or missing subnet.

### ARO credential refresh with invalid machine sets

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.75.0, `az aro update` can refresh cluster credentials even when the cluster has invalid machine sets.

### ARO managed identity setup

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az aro create --enable-mi` can generate the managed identities needed by the cluster. Use `az aro identity get-required` to print the commands for manual setup, or `az aro identity create-required` to provision the identities before creating the cluster.

### Multiple public IPs on ARO load balancers

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.64.0, `az aro create` can configure multiple public IPs on the cluster load balancer. Use `az aro update` to add or remove public IPs on an existing cluster.

## Container Apps

### Asynchronous Container Apps job updates

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az containerapp job update --no-wait` can submit an update without waiting for completion. Earlier CLI versions could crash when using this option.

### Clearing the Container Apps logs destination

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az containerapp env update --logs-destination none` correctly removes the existing environment's logs destination.

```sh
az containerapp env update -g "$resource_group" -n "$environment" --logs-destination none
```

### Compose environment files in Container Apps

*Attribution: `2.82.0`.*

`az containerapp compose create` accepts services that declare `env_file` with the `environment` field omitted.

### Connections between Container Apps

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, use `az containerapp connection create containerapp` to configure another Container App as the Service Connector target.

### Container App job stops

*Attribution: `2.71.0`.*

`az containerapp job stop` can run with `--job-execution-name` omitted.

### Container App registry usernames

*Attribution: `2.70.0`.*

`az containerapp create` now handles DNS-1123 compliance when processing the value supplied with `--registry-username`.

### Container App revision copy errors

*Attribution: `2.75.0`.*

`az containerapp revision copy` returns `containerapp does not exist` only for an HTTP 404 response.

### Container Apps authentication Token Store

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az containerapp auth` adds Token Store configuration through `--token-store`. Configure its SAS URL secret with `--sas-url-secret` or refer to a named secret with `--sas-url-secret-name`.

### Container Apps Compose environment location

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.61.0 fixes `az containerapp compose create` so it uses the supplied `--location` when resolving the environment's location.

### Container Apps Compose file paths

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az containerapp compose create` requires relative paths for secret files and environment files. Keep both types of files under the Compose file's directory and use paths like `./app.env` and `./secrets/db-password.txt`.

### Container Apps custom domain verification ID

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, use `az containerapp show-custom-domain-verification-id` to retrieve the verification ID for binding a custom domain.

### Container Apps Docker bridge option

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.64.0, `az containerapp env create` deprecates the unused `--docker-bridge-cidr` argument. Remove it from environment creation scripts.

### Container Apps environment HTTP routing

*Attribution: `2.79.0`.*

Use the `az containerapp env http-route-config` command group to manage HTTP routing at the environment level.

### Container Apps environment logs destination

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In Azure CLI 2.92.0, `log-analytics` is the default for `az containerapp env create`, with a switch to `azure-monitor` announced for a future release. Set `--logs-destination log-analytics` explicitly when provisioning scripts depend on that destination.

### Container Apps environment peer encryption

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az containerapp env create` and `az containerapp env update` accept `--enable-peer-to-peer-encryption` for traffic between apps in the environment.

### Container Apps environment premium ingress

*Attribution: `2.79.0`.*

Use the `az containerapp env premium-ingress` command group to configure premium ingress for an environment.

### Container Apps infrastructure resource group

*Attribution: `2.82.0`.*

Pass `--infrastructure-resource-group` to `az containerapp env create` to name the resource group that will hold the environment's infrastructure resources.

### Container Apps ingress labels

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.68.0, `az containerapp ingress enable` preserves existing labels. Scripts that worked around label deletion can keep their existing revision labels when enabling ingress.

### Container Apps job execution bounds

*Attribution: `2.77.0`.*

`az containerapp job update` accepts `0` for both `--min-executions` and `--max-executions`.

### Container Apps job execution defaults

*Attribution: `2.84.0`.*

`az containerapp job create` supplies defaults when `--parallelism` or `--replica-completion-count` is omitted.

### Container Apps job execution pagination

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, `az containerapp job execution list` follows ARM pagination to return all executions.

### Container Apps job listing

*Attribution: `2.77.0`.*

`az containerapp job list` can return more than 20 jobs.

### Container Apps job registries

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, use the `az containerapp job registry` command group to change the registries configured for a job.

### Container Apps log JSON escaping

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

In 2.64.0, `az containerapp logs show` correctly escapes JSON in its default output and when called with `--format json`.

### Container Apps management API version

*Attribution: `2.79.0`.*

The `az containerapp` command group moves to management API version `2025-07-01`.

### Container Apps premium ingress replica arguments

*Attribution: `2.80.0`.*

Remove `--min-replicas` and `--max-replicas` from premium ingress configuration in `az containerapp env` scripts.

### Container Apps registry inspection

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Version 2.79.0 fixes the `NoneType` error from `az containerapp registry show` when the app has no registry server configured.

### Container Apps registry support in other clouds

*Attribution: `2.86.0`.*

`az containerapp create` supports ACR image sources in Azure clouds outside the public cloud.

### Container Apps secret name validation

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.62.0 removes the CLI-side secret name length check from `az containerapp secret set`.

### Container Apps target port

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az containerapp create` and `az containerapp up` accept an omitted `--target-port`.

### Container Apps TCP scaling threshold

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.61.0 fixes `--scale-rule-tcp-concurrency` on `az containerapp create` and `az containerapp update`. For a TCP scale rule, set the threshold explicitly with a value such as `--scale-rule-tcp-concurrency 50`.

### Container Apps workload profiles

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.54.0, `az containerapp env create` defaults `--enable-workload-profiles` to `true`. `az containerapp env workload-profile update` drops `--workload-profile-type`.

### Container Apps YAML managed identities

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 preserves `identity.userAssignedIdentities` when applying `az containerapp update --yaml`, avoiding `IdentityDoesNotExist` errors caused by dropping those assignments.

### Container Apps YAML updates

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

In 2.75.0, `az containerapp update --yaml` fixes the `runningStatus` error when applying a YAML template.

### Dapr instrumentation key in CLI help

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az containerapp env create` hides `--dapr-instrumentation-key` from command help.

### Dapr telemetry in Container Apps environments

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.60.0, `az containerapp env create` accepts `--dapr-connection-string` to send Dapr service-to-service telemetry to Application Insights. In 2.66.0, `az containerapp env update` can set that connection string on an existing environment.

```sh
az containerapp env update -g "$resource_group" -n "$environment" \
  --dapr-connection-string "$connection_string"
```

### Default Container Apps workload profile name

*Attribution: `2.85.0`.*

`az containerapp env workload-profile add` can use a default profile name when you omit the name.

### Equals signs in Compose environment values

*Attribution: `2.69.0`.*

`az containerapp compose create` splits environment entries at the first equals sign, so an entry like `API_TOKEN=abc==` keeps `abc==` as its value.

### Managed certificates for Container Apps environments

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, the `az containerapp env certificate` command group supports managed certificates.

### Scaling rules when copying a Container Apps revision

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az containerapp revision copy --from-revision` can copy a selected revision that has scaling rules and inherit those rules in the new revision.

### Stopping selected Container Apps job executions

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Version 2.64.0 deprecates passing a list of selected executions to `az containerapp job stop`. To stop multiple selected executions, call the command once per execution with `--job-execution-name`.

### Subscription usage for Container Apps

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, query Container Apps usage for the subscription with `az containerapp list-usages`.

### Switching Container Apps ingress from HTTP to TCP

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az containerapp ingress update --transport tcp` can change an existing app's ingress from HTTP to TCP.

```sh
az containerapp ingress update --resource-group "$resource_group" --name "$app" --transport tcp
```

### System-assigned identity for Container App Redis connections

*Attribution: `2.70.0`.*

Use `--system-identity` on `az containerapp connection create redis` to configure the connection with the container app's system-assigned managed identity.

### Tagged registry images in Container Apps Compose files

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, `az containerapp compose create` accepts tagged image references and can infer the ACR registry from the Compose service's image, such as `myregistry.azurecr.io/worker:v2`.

### Updating a named Container Apps job scale rule

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az containerapp job update` can update an existing scale rule identified by `--scale-rule-name`.

### Variables in multi-service Container Apps Compose files

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.61.0 fixes `az containerapp compose create` mixing variables between services defined in the same `--compose-file-path`.

## Container Instances

### Attaching to container output

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.27, `az container attach` attaches the local standard output and error streams to a container in a container group.

### Container commands in early CLI versions

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

The CLI distribution drops the Container module in 2.0.6 and adds the Container commands in 2.0.12.

### Container execution without a terminal

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.68.0 fixes the exception from `az container exec` when standard input is piped or otherwise supplied without a TTY.

### Container group defaults and standby pools

*Attribution: `2.76.0`.*

`az container create` leaves container group defaults unset to support standby pool reuse. Set any values your automation depends on explicitly.

### Container instance group profiles

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.67.0, use the `az container container-group-profile` command group to manage Container Instance group profiles.

### Container instance network profiles

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.29.0, `az container create` drops `--network-profile`. Use subnet or VNet arguments for network placement.

### Container instance registry inference

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.32, `az container create` can infer the registry server from a fully qualified image name. For example, use `--image "$registry/team/app:v1"` and omit `--registry-server`.

### Equals signs in container environment values

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.13, `az container create` accepts an equals sign within an environment variable's value, as in `--environment-variables "SETTING=key=value"`.

### Executing a command in a selected container

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, `az container exec` works when `--container-name` selects a container in the group. Earlier affected versions could fail when given that option.

### Git repository mounts in container groups

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, `az container create` can mount a Git repository as a volume. Use `--gitrepo-revision` to select a revision and `--gitrepo-dir` to choose the directory within the volume.

```sh
az container create -g "$rg" -n "$group" --image "$image" \
  --gitrepo-url "$repo_url" --gitrepo-mount-path /src
```

### Secret volumes for container groups

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.28, use `--secrets` to supply the entries for a container group's secret volume and `--secrets-mount-path` to choose where to mount it.

```sh
az container create -g "$resource_group" -n "$group" --image "$image"   --secrets "api-key=$api_key" --secrets-mount-path /mnt/secrets
```

### Streaming container instance logs

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-005`.*

Starting in Azure CLI 2.0.27, pass `--follow` to `az container logs` to keep streaming logs as the container writes them.

```sh
az container logs --resource-group "$resource_group" --name "$container_group" --follow
```

## Container Registry

### ACR content trust and Notary client warnings

*Attribution: `2.83.0`.*

`az acr config content-trust update` announces that it will stop accepting the `enabled` status. `az acr check-health` announces that it will drop the Notary client check.

### ACR Content Trust and Notary removals

*Attribution: `2.87.0`.*

`az acr config content-trust update` no longer accepts the `enabled` status. `az acr check-health` no longer checks for a Notary client.

### ACR content trust deprecation

*Attribution: `2.79.0`.*

The `az acr config content-trust` command group and its `show` and `update` commands carry a deprecation notice.

### ACR domain name label hash scope

*Attribution: `2.72.0`.*

`az acr create` and `az acr check-name` accept `--dnl-scope` to set the scope of the registry's domain name label hash. Use the same scope in the availability check and the creation request.

### ACR endpoint protocol

*Attribution: `2.87.0`.*

Set the registry's endpoint protocol with `az acr update --endpoint-protocol`.

### ACR login failure status

*Attribution: `2.75.0`.*

`az acr login` now reports a failure status when login fails, so scripts can detect the failure from the command status.

### ACR login response fields

*Attribution: `2.74.0`.*

`az acr login --expose-token` now returns `refreshToken` and `username`. Scripts can read both fields directly from the login response.

### ACR login token audience

*Attribution: `2.82.0`.*

`az acr login` now requires the ACR audience when it acquires a Microsoft Entra token.

### ACR login token audience customization

*Attribution: `2.87.0`.*

`az acr login` can customize the registry audience used when acquiring an Entra token.

### ACR login with Podman

*Attribution: `2.86.0`.*

`az acr login --name` supports Podman as the container client.

### ACR network rule output

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az acr network-rule list`, `add`, and `remove` expose `virtualNetworkSubnetResourceId` on entries in `virtualNetworkRules`. Use that field to read the subnet ID.

### ACR options graduate from preview

*Attribution: `2.79.0`.*

The CLI drops the preview labels for `--role-assignment-mode` on `az acr create` and `update`, `--repository` on `az acr check-health`, and `--source-acr-auth-id` on `az acr task create`, `az acr task update`, `az acr build`, and `az acr run`.

### ACR regional endpoint operations

*Attribution: `2.86.0`.*

`az acr show-endpoints` lists regional hostnames when regional endpoints are enabled. Target a regional endpoint with `az acr login --endpoint` or use a regional endpoint URI as the image source for `az acr import`.

### ACR replica routing flag removal

*Attribution: `2.87.0`.*

The deprecated `--region-endpoint-enabled` alias for `--global-endpoint-routing` has been removed from `az acr replication create` and `az acr replication update`.

### ACR replica routing through the global endpoint

*Attribution: `2.85.0`.*

Use `--global-endpoint-routing` on `az acr replication create` or `az acr replication update` to control whether the global endpoint routes traffic to the replica. The former `--region-endpoint-enabled` option now redirects to it. Use the registry-level `--regional-endpoints` option to configure regional endpoints.

### App Service registry credentials in command output

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, App Service commands mask Docker registry passwords in their output. Scripts that need the password must get it from their credential source.

### Configuring ACR regional endpoints

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Starting in Azure CLI 2.86.0, `az acr create` and `az acr update` accept `--regional-endpoints` to enable or disable regional endpoints. Use `update` to change the setting on an existing registry.

### Connected registry creation with a disabled data endpoint

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, `az acr connected-registry create` prompts to enable the data endpoint when it is disabled. Pre-enable the endpoint for unattended creation.

### Connected registry dedicated endpoint

*Attribution: `2.75.0`.*

Confirming the dedicated endpoint prompt during `az acr connected-registry create` enables that endpoint on the parent container registry.

### Connected registry garbage collection

*Attribution: `2.73.0`.*

Use `--gc-enabled` on `az acr connected-registry create` or `update` to control garbage collection. Set a cron schedule with `--gc-schedule`, for example `--gc-schedule '0 2 * * *'` for a daily run at 02:00.

### Connected Registry managed identity authentication

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Azure CLI 2.91.0 lets `az acr connected-registry create` configure a user-assigned managed identity and `az acr connected-registry update` migrate an existing registry from SyncToken authentication to managed identity in one direction. For a managed-identity connection, `az acr connected-registry get-settings` returns the connection settings and `az acr connected-registry delete` skips sync-token cleanup.

### Connected registry mode default

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.60.0, `az acr connected-registry create` defaults to `ReadOnly`. Select `ReadWrite` explicitly for deployments that need writes.

### Connected registry resynchronization

*Attribution: `2.87.0`.*

Use `az acr connected-registry resync` to manually trigger synchronization from the parent registry.

### Connected registry setup and permissions

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.30.0, `az acr connected-registry get-settings` replaces the `install` group for setup information and sync-token password generation. Use `permissions update` in place of the old `repo` group and `--repository` in place of `-t`.

### Container registry build and task arguments

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.79, use `--platform` in place of `--os` for `az acr build`, `az acr task create` and `update`, `az acr run`, and `az acr pack`. Version 2.3.0 removes `--branch` from task creation and updates, and permits updating a task's context, Git token, and triggers independently.

### Container registry login lookup scope

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, supply the registry's resource group on `az acr login` to skip scanning the subscription for the registry.

```sh
az acr login --name "$registry" --resource-group "$resource_group"
```

### Container registry manifest metadata

*Attribution: `azure-cli-release-notes-part-003`.*

Azure CLI 2.34.0 deprecated `az acr repository show-manifests` in favor of `az acr manifest metadata list`. Starting in 2.35.0, use `az acr manifest list-metadata` and the corresponding `show-metadata` and `update-metadata` commands because the nested `metadata` group is also deprecated.

### Container registry metadata search

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az acr create` and `az acr update` accept `--allow-metadata-search` to enable registry metadata search.

### Encoded ACR tasks created from files

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Starting in 2.72.0, `az acr task show` omits the spurious extra version line in `encodedTask` for tasks created from a file.

### IPv6 addresses in ACR network rules

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

The 2.86.0 CLI help documents IPv6 support for `--ip-address` in `az acr network-rule`.

```sh
az acr network-rule add -n "$registry" --ip-address "$ipv6_address"
```

### Legacy container registry SKUs

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.20, Azure Container Registry calls the bring-your-own-storage SKU `Classic` and names the managed SKUs `Basic`, `Standard`, and `Premium`.

### Managed identity for ACR cache rules

*Attribution: `2.85.0`.*

Supply a user-assigned managed identity with `--identity` on `az acr cache create` or `az acr cache update` to use that identity for the cache rule.

### Regional ACR sign-in with a domain name label suffix

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Use Azure CLI 2.87.0 or later when targeting a regional endpoint with `az acr login --endpoint` on a registry with a domain name label suffix. Version 2.87.0 fixes endpoint matching for those registries.

### Regional registry imports in sovereign clouds

*Attribution: `2.89.0`.*

`az acr import` now resolves regional source endpoints with multi-label sovereign cloud suffixes.

### Regional source fallback during registry import

*Attribution: `2026-10-microsoft-azure-release-notes`.*

When a regional source endpoint falls back to the source registry's home region, `az acr import` emits a warning.

### Registry ABAC and repository permission checks

*Attribution: `2.73.0`.*

Use `--role-assignment-mode` on `az acr create` or `update` to select whether the registry uses attribute-based access control. Use `az acr check-health` with `--repository samples/app` to check read, write, and delete permissions on that repository.

### Registry buildpack command deprecation

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 deprecates the `az acr pack` command group.

### Registry cache rules without a credential set

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.71.0 fixes cache rule creation when no credential set is supplied with `az acr create`.

### Registry endpoint settings at creation

*Attribution: `2.88.0`.*

`az acr create` accepts `--data-endpoint-enabled` to enable a dedicated data endpoint for client firewall rules and `--endpoint-protocol` to set the registry protocol at creation.

### Registry endpoint validation

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az acr` validates the token endpoint before sending credentials. On `az aks check-acr`, `--acr` requires a valid host name and the check pod mounts host paths read-only.

### Registry health checks for missing registries

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.76.0 fixes a crash in `az acr check-health` when the named registry cannot be found.

### Registry hosts in Web App image names

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.86.0 warns when `--container-image-name` includes a registry host. Pass the image repository and tag through `--container-image-name` and the registry URL through `--container-registry-url`.

### Registry image deletion and tag removal

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.29, `az acr repository delete` deprecates `--manifest` and `--tag` in favor of `--image`. Use `az acr repository untag` if the intended operation is to remove a tag while keeping the manifest and layers.

### Registry sign-in on Windows and WSL

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.25 adds a fallback for Windows credential errors in `az acr login`. Version 2.0.32 improves sign-in in WSL and nonstandard consoles.

### Registry webhooks in replication regions

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.21, `az acr webhook create` can create a webhook in a registry's replication region.

### Source registry authentication for ACR tasks

*Attribution: `2.73.0`.*

Pass `--source-acr-auth-id` to choose the managed identity that authenticates to the source registry. The option is available on `az acr task create`, `az acr task update`, `az acr build`, and `az acr run`.

### TLS behavior for ACR log streaming

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.88.0, log streaming from `az acr task logs`, `az acr run`, and `az acr build` follows the same default TLS behavior as other Azure CLI commands.

### Writable registry cache repositories

*Attribution: `2.89.0`.*

Use `--writable-cache-repo` on `az acr create` or `az acr update` to make cache repositories in the registry writable.
