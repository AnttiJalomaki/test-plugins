# Networking

## Basic SKU migrations

### Application Gateway v1 exception

Basic public IPs attached to Application Gateway v1 are exempt from the public IP retirement until Application Gateway v1 itself retires. Use the v1-to-v2 migration script to move those deployments to Standard public IPs. [Application Gateway migration script](https://learn.microsoft.com/en-us/azure/application-gateway/migrate-v1-v2)

### Basic Load Balancer retirement and CSES exception

Basic Load Balancer retired on September 30, 2025, and existing resources remain operational without support or SLA guarantees. Cloud Services Extended Support (CSES) deployments can still create and use Basic Load Balancers.

### Continued operation and the Cloud Services exception

Existing Basic public IPs remain operational after the September 30, 2025 retirement, without support or SLA coverage. New and existing Cloud Services Extended Support deployments can still use Basic public IPs, and administrators can create them through the CLI or PowerShell.

### Databricks compute rollover

Ephemeral Databricks workloads pick up Standard public IPs as their VMs are replaced. Restart long-running compute to replace its Basic public IPs with Standard ones. [Restart compute](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage#restart)

### ExpressRoute Gateway migration

Migrate the ExpressRoute Gateway itself to move its Basic public IPs to Standard. [ExpressRoute Gateway migration](https://learn.microsoft.com/en-us/azure/expressroute/gateway-migration)

### Manual frontend cutover

Stage the Standard Load Balancer with a temporary frontend and a new public IP if it is public, then check the recreated pools, probes, and rules before deleting the Basic Load Balancer. During cutover, recreate the original frontends on Standard with their previous public or private IPs, repoint the load-balancing and NAT rules, and test live inbound and outbound traffic before removing the temporary frontend.

### PowerShell migration and recovery

For supported configurations, run the validation command in the `AzureBasicLoadBalancerUpgrade` PowerShell module and resolve reported blockers before the maintenance window. Migration requires downtime and is one-way, so if the module fails, correct the issue and retry from its saved state.

### Public IP preservation in a manual rebuild

Set all public IPs on the Basic Load Balancer and its backend VMs to static before disassociating any of them or removing all backend VMs. After deleting the Basic Load Balancer, upgrade those public IPs to Standard before reusing them, since the load balancer and its frontend and backend public IPs must use matching SKUs.

### Traffic rules on Standard

Allow inbound traffic explicitly in a network security group for a public Standard frontend. For backend internet access, configure outbound rules on a public Standard Load Balancer or, for an internal load balancer, attach a NAT Gateway to the backend subnet or give each backend instance a Standard public IP.

### Uniform scale set instance addresses

Uniform VM scale set instance public IPs come from the scale set's per-instance public IP configuration. Specify the Standard SKU on that configuration to replace the Basic instance addresses with new ones. [Per-instance public IPv4 configuration](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-networking#public-ipv4-per-virtual-machine)

### VM public IP migration scripts

Use the upgrade script for the VM's deployment type, or detach the Basic public IP before upgrading it to Standard and reattaching it. [Standalone VM script](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-upgrade-vm) · [Availability set script](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-upgrade-availability-set)

### VM scale set instance updates

Remove the Basic Load Balancer association from the scale set and update its instances before deleting the load balancer. For instance-level public IPs, remove the old IP configuration and update the instances, then add a Standard public IP configuration and update the instances again.

### Zone redundancy and load balancer tier

If the migration requires zone redundancy, create a new zone-redundant Standard public IP in a region with availability zones. For a Standard Load Balancer, use a public IP with the same tier as the load balancer, either Regional or Global.

## Network configuration and CLI

### Application Gateway advanced routing

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 adds the `az network application-gateway advanced-routing-set` and `advanced-routing-map` command groups. Use `--advanced-routing-map` and `--auth-configs` on `az network application-gateway rule create` or `update` to configure a rule.

### Application Gateway backend authentication certificates

Starting in 2.0.31, use `--auth-certs` on `az network application-gateway http-settings create` or `update` to attach backend authentication certificates.

```sh
az network application-gateway http-settings update -g "$rg" --gateway-name "$gateway"   -n "$settings" --auth-certs "$cert"
```

### Application Gateway backend HTTP settings

*Azure CLI 2.80.0.*

The `az network application-gateway http-settings` command group supports dedicated backend connections and backend certificate validation.

In 2.0.12, `az network application-gateway http-settings create` and `update` accept `--host-name-from-backend-pool` to use the backend pool hostname. The same commands add `--affinity-cookie-name`, `--enable-probe`, and `--path` to configure the affinity cookie, probe, and backend path.

```sh
az network application-gateway http-settings update -g "$resource_group" \
  --gateway-name "$gateway" -n "$settings" --host-name-from-backend-pool true
```

### Application Gateway certificates with dedicated backend connections

*Azure CLI 2.84.0.*

The `az network application-gateway ssl-cert` command group supports gateways that use dedicated backend connections.

### Application Gateway child resource defaults

In 2.0.12, `az network application-gateway http-listener create` can use the sole frontend IP configuration automatically. `az network application-gateway rule create` can likewise use the sole backend address pool, HTTP settings, and listener, so supply explicit references when there are multiple choices.

### Application Gateway default WAF ruleset

*Azure CLI 2.72.0.*

The `az network application-gateway waf-policy managed-rule rule-set` commands support `Microsoft_DefaultRuleSet` as a rule-set type.

### Application Gateway FIPS configuration

*Azure CLI 2.79.0.*

Set `--enable-fips` on `az network application-gateway create` or `az network application-gateway update` to configure FIPS mode.

```sh
az network application-gateway update -g "$resource_group" -n "$gateway" --enable-fips true
```

### Application Gateway header rewrite arguments

In 2.62.0, the `az network application-gateway rewrite-rule` command group accepts `--request-header-configurations` and `--response-header-configurations` for configuring header rewrites in each direction.

### Application Gateway IDs for new scale sets

Version 2.0.18 fixes `az vmss create` failing when `--app-gateway` is given an Application Gateway resource ID. Pass `--app-gateway "$gateway_id"` to reference the existing gateway.

### Application Gateway layer 4 settings and probes

*Azure CLI 2.82.0.*

In the `az network application-gateway settings` command group, use `--enable-l4-client-ip` to preserve the client IP for layer 4 traffic. In the `az network application-gateway probe` group, use `--enable-proxy-header` to send a Proxy Protocol header with probes.

### Application Gateway managed rule sensitivity

Starting in 2.66.0, set sensitivity as part of the `--rule` argument on `az network application-gateway waf-policy managed-rule rule-set add` or `update`.

### Application Gateway mTLS verification mode

*2026-10-microsoft-azure-release-notes.*

Set `verify-client-auth-mode` to `Passthrough` or `Strict` under `--auth-configuration` when adding or updating an Application Gateway SSL profile.

```bash
az network application-gateway ssl-profile update \
  --resource-group "$group" --gateway-name "$gateway" --name "$profile" \
  --auth-configuration verify-client-auth-mode=Strict
```

### Application Gateway probe matching

In 2.0.12, `az network application-gateway probe create` and `update` add `--match-body` and `--match-status-codes` for response matching. Use `--host-name-from-http-settings` to inherit the hostname and `--min-servers` to set the minimum number of backends marked healthy.

```sh
az network application-gateway probe update -g "$resource_group" \
  --gateway-name "$gateway" -n "$probe" --match-status-codes 200-299
```

### Application Gateway redirect references

Starting in 2.0.12, manage redirects under `az network application-gateway redirect-config`. On URL path map creation or update, use `--default-redirect-config "$redirect"` for the default route or `--redirect-config "$redirect"` for a path rule. The latter also works on `az network application-gateway url-path-map rule create` and `az network application-gateway rule create` or `update`.

### Application Gateway reserved capacity

*2026-11-microsoft-azure-release-notes.*

Set `--reserved-capacity` on `az network application-gateway update` in 2.92.0.

### Application Gateway rules disabled by default

In 2.82.0, the `az network application-gateway waf-policy managed-rule rule-set` command group adds support for managed rules that are disabled by default.

### Application Gateway TLS policies

In 2.0.12, `az network application-gateway ssl-policy` adds `list-options`, `predefined list`, and `predefined show` for policy discovery. The `set` command accepts `--name` to select a policy and `--cipher-suites` and `--min-protocol-version` to configure the TLS settings.

### Application Gateway WAF challenge cookie expiry

Azure CLI 2.62.0 adds `--js-cookie-exp-time` to `az network application-gateway waf-policy custom-rule update` to configure the JavaScript challenge cookie expiry.

```sh
az network application-gateway waf-policy custom-rule update \
  --resource-group "$resource_group" --policy-name "$policy" --name "$rule" \
  --js-cookie-exp-time "$expiry"
```

### Application Gateway WAF computed disabled rules

*Azure CLI 2.76.0.*

Read `computedDisabledRules` from Application Gateway WAF policy output to inspect the effective disabled rules. The property is read-only.

### Application Gateway WAF default ruleset

Azure CLI 2.59.0 changes the default ruleset for `az network application-gateway waf-policy` from CRS 3.0 to DRS 2.1. Pin the ruleset explicitly in scripts that depend on the previous default.

### Application Gateway WAF grouping by forwarded client

*Azure CLI 2.76.0.*

With `az network application-gateway waf-policy custom-rule create`, `groupByVariables` accepts `GeoLocationXffHeader` and `ClientAddrXffHeader` to group by forwarded client location or address.

### Application Gateway WAF HTTP DDoS rules

*Azure CLI 2.80.0.*

`az network application-gateway waf-policy managed-rule` supports the `Microsoft_HTTPDDoSRuleSet` managed rule set.

### Application Gateway WAF managed rule exceptions

*Azure CLI 2.75.0.*

Configure managed rule exceptions through the `az network application-gateway waf-policy managed-rule exception` command group.

### Application Gateway WAF policy creation

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.93.0 applies `--managed-rules` on `az network application-gateway waf-policy create`, where the option was previously ignored.

### Application Gateway WAF policy migration

In 2.0.77, `az network application-gateway waf-config` is deprecated, and `az network application-gateway waf-policy` renames its `rule` subgroup to `custom-rule`. Use the `managed-rules` and `policy-setting` subgroups for managed rules and global policy configuration, and `--firewall-policy` to attach a policy when creating a listener or URL path-map rule.

### Application Gateway WAF rule groups

In 2.90.0, `az network application-gateway waf-policy managed-rule rule-set update` accepts a rule group update with rule IDs omitted.

### Application Gateway WAF rule sensitivity

*Azure CLI 2.80.0.*

`az network application-gateway waf-policy` no longer accepts `None` as a rule sensitivity value.

### Application security group address prefix sets

*2026-10-microsoft-azure-release-notes.*

Manage address prefix sets with the `az network asg address-prefix-set` command group.

### Application security group arguments

In 2.0.18, use `--application-security-groups` on `az network nic create` and `az network nic ip-config create` or `update`. On `az vm create` the flag is `--asgs`, and `az network nsg rule create` and `update` take `--source-asgs` and `--destination-asgs` for rule matching.

```sh
az network nic ip-config update -g "$resource_group" --nic-name "$nic" \
  -n "$ip_config" --application-security-groups "$asg"
```

### Asynchronous Application Gateway child resource deletion

Starting in 2.0.13, Application Gateway child resource delete commands honor `--no-wait`.

### Asynchronous Application Gateway redirect updates

Version 2.0.12 fixes `--no-wait` on `az network application-gateway redirect-config update`, allowing the command to return before the update completes.

### BGP route propagation on route tables

Azure CLI 2.0.23 adds `--disable-bgp-route-propagation` to `az network route-table create` and `update`. Version 2.0.31 fixes the handling of the flag on both commands.

```sh
az network route-table update -g "$resource_group" -n "$route_table" \
  --disable-bgp-route-propagation true
```

### CAA records in Azure DNS

Azure CLI 2.0.21 adds support for Certificate Authority Authorization (CAA) records in Azure DNS zones. These records specify which certificate authorities may issue certificates for a domain.

### CDN CLI extension

*Azure CLI 2.88.0.*

The `az cdn` command group moves to a CLI extension. Include the CDN extension when provisioning CLI environments that install extensions explicitly.

### Certificate-authenticated VPN connections

*Azure CLI 2.88.0.*

When creating a connection with `az network vpn-connection create --auth-type Certificate`, omit `--shared-key`. The CLI no longer requires a shared key for certificate authentication.

### Classic CDN profile migration commands

Version 2.63.0 adds the `az cdn portal-migration` command group for migrating classic CDN profiles.

### Cross-region load balancer backend pool state

Starting in 2.62.0, the `az network cross-region-lb address-pool` command group accepts `--admin-state` to set the backend pool's administrative state.

### Custom DDoS policies

*Azure CLI 2.83.0.*

Use `az network ddos-custom-policy` to manage custom DDoS policies.

### Custom DDoS policy associations

*Azure CLI 2.88.0.*

`az network ddos-custom-policy` supports specifying frontend IP configuration associations.

### DDoS protection plans for virtual networks

In 2.0.31, `az network vnet create` and `az network vnet update` accept `--ddos-protection-plan` to associate a virtual network with a plan managed under `az network ddos-protection`.

```sh
az network vnet update -g "$resource_group" -n "$vnet" --ddos-protection-plan "$plan_id"
```

### Defaults on network updates

In 2.0.26, `az network application-gateway update` stops applying a default SKU when `--sku` is omitted. In 2.0.29, the CLI removes unintended defaults from updates to ExpressRoute circuits, NSG rules, public IPs, Traffic Manager profiles, and virtual network gateways.

### Detaching network resources

Starting in 2.49.0, pass the literal `null` to detach a reference on affected `az network` update commands. This replaces the empty-string convention on `nic`, `nic ip-config`, `nsg rule`, `vnet`, `vnet subnet`, and Application Gateway `http-settings`, `settings`, and `url-path-map` updates.

### Disabling Application Gateway connection draining

Starting in 2.0.13, `az network application-gateway http-settings update` can turn off connection draining through `--connection-draining-timeout`.

### DNS TXT record escaping

In 2.0.31, `az network dns zone import`, `az network dns zone export`, and `az network dns record-set txt add-record` support RFC 1035 escape sequences in TXT records.

### DNS zone file export and import

In 2.0.26, `az network dns zone export` accepts `--file-name` or `-f` for the output file. The release also fixes export of long TXT records and quoted TXT values, and fixes duplicate records produced by import.

```sh
az network dns zone export -g "$resource_group" -n "$zone" -f "$zone_file"
```

### Early virtual network protection options

In 2.0.18, `az network vnet create` and `az network vnet update` accept `--ddos-protection` and `--vm-protection`.

### Empty Application Gateway backend pools

Starting in 2.0.19, `az network application-gateway address-pool create` can create a pool before backend servers are available. Omit the server argument when creating the empty pool.

### Equal-cost multipath routes

*2026-10-microsoft-azure-release-notes.*

The `az network route-table route` command group supports equal-cost multipath routing in Azure route tables.

### Event Hubs and Service Bus network rules

In 2.49.0, both namespace command groups replace `network-rule` with `network-rule-set`. Use `network-rule-set ip-rule add` or `remove` for IP rules and `network-rule-set virtual-network-rule add` or `remove` for subnet rules.

### Event Hubs network security perimeter configuration

*Azure CLI 2.76.0.*

Use `az eventhubs namespace nsp-configuration show` or `az eventhubs namespace nsp-configuration list` to inspect a namespace's network security perimeter configurations.

### ExpressRoute peerings without route filters

Version 2.0.12 fixes `az network express-route peering create` when a route filter is omitted.

### ExpressRoute provider and bandwidth updates

Version 2.0.12 fixes the handling of `--provider` and `--bandwidth` on `az network express-route update` so the supplied values take effect.

### First-party service tags

*2026-10-microsoft-azure-release-notes.*

Use the `az network first-party-service-tag` command group to work with first-party service tags.

### Front Door origin-group health probes

Starting in 2.58.0, set `--enable-health-probe` in `az afd origin-group` to control health probes for an origin group.

### Front Door origin-group session affinity

Starting in 2.62.0, `az afd origin-group create` lets you configure session affinity when creating the origin group.

### Front Door profile identity

Starting in 2.59.0, the `az afd profile` command group supports the `--identity` parameter for configuring a managed identity on the profile.

### Front Door route compression settings

Starting in 2.58.0, `az afd route create` allows `--content-types-to-compress` to be omitted.

### Front Door rules without conditions

Starting in 2.58.0, `az afd rule create` can create an unconditional rule with the condition omitted.

### High-bandwidth VPN gateways

*Azure CLI 2.71.0.*

`az network vnet-gateway create` accepts `--enable-high-bandwith-vpn-gateway` to enable high-bandwidth VPN.

### IPAM-backed virtual network prefixes

*Azure CLI 2.68.0.*

Use `--ipam-pool-prefix-allocations` on `az network vnet create` or `az network vnet update` to allocate the virtual network's address prefixes from IPAM pools.

### IPv6 Microsoft peering for ExpressRoute

Starting in 2.0.18, `az network express-route` supports IPv6 for Microsoft peering.

### IPv6 NAT Gateway configuration

*Azure CLI 2.77.0.*

`az network nat gateway` supports IPv6 public IP addresses and prefixes on Standard V2 gateways. `az network vnet show` and `az network vnet list` can return `defaultPublicNatGateway` for a Standard V2 NAT gateway.

### IPv6 private endpoints

*Azure CLI 2.85.0.*

Use `--ip-version-type` on `az network private-endpoint create` or `az network private-endpoint update` to configure IPv6.

### Legacy DNS zone arguments

Azure CLI 2.61.0 deprecates `--zone-type`, `--registration-vnets`, and `--resolution-vnets` in the `az network dns zone` command group.

### Load balancer and route filter arguments removed

Azure CLI 2.0.29 removes `--tags` from `az network route-filter rule create`. Version 2.0.31 removes `--public-ip-address-type` and `--subnet-type` from `az network lb create` and `az network lb update`.

### Load balancer backend address input

Starting in 2.45.0 for `az network cross-region-lb address-pool create` and 2.46.0 for `az network lb address-pool create` and `update`, use `--backend-addresses` in place of `--backend-addresses-config-file` and `--config-file`. The new argument accepts JSON, a file, or shorthand syntax.

### Load balancer child resource defaults

In 2.0.12, `az network lb rule create` can infer the sole frontend IP configuration and backend pool. `az network lb inbound-nat-rule create` can also infer the frontend IP configuration when there is only one.

### Load balancer frontend zones

*Azure CLI 2.69.0.*

`az network lb create` accepts multiple values for `--frontend-ip-zone`, for example `--frontend-ip-zone 1 2 3`.

### Load balancers for early zonal scale sets

In 2.0.15, `az vmss create` adds `--lb-sku`. In 2.0.25, new single-zone scale sets default to a Standard Load Balancer, and scale sets spanning multiple zones become available in preview.

### Local network gateway prefixes

Starting in 2.0.12, `az network local-gateway create` applies the remote address ranges passed through `--local-address-prefixes`. Earlier releases could ignore the supplied prefixes.

### Moving virtual network IP configurations

*2026-10-microsoft-azure-release-notes.*

Use `az network vnet move-ip-configurations` to move IP configurations.

### Multiple address and port ranges in NSG rules

In 2.0.15, `az network nsg rule create` and `update` can take multiple IP and port ranges in one rule. For example, pass `--destination-port-ranges 443 8000-8090` to match both destinations.

### Named Network Watcher flow logs

In 2.2.0, `az network watcher flow-log configure` is deprecated in favor of `create`, `update`, `list`, and `delete`. Supply `--location` and `--name` to `show` for the named flow log's ARM-formatted response.

```sh
az network watcher flow-log show --location "$region" --name "$flow_log"
```

### NAT64 on Standard V2 gateways

*Azure CLI 2.89.0.*

Use `--nat64` under `az network nat gateway` to enable or disable NAT64 on a `StandardV2` NAT gateway.

### Network profiles and ingress IPs for virtual appliances

Starting in 2.59.0, the `az network virtual-appliance` command group accepts `--network-profile` and `--internet-ingress-ips` to configure the appliance's network profile and internet ingress IPs.

### Network virtual appliance boot logs

*Azure CLI 2.71.0.*

Use `az network virtual-appliance get-boot-diagnostic-log` to retrieve boot diagnostic logs for a network virtual appliance.

### Network virtual appliance connections

In 2.58.0, `az network virtual-appliance connection` adds `show` and `list` for inspecting connections. In 2.59.0, the same group adds `update` for changing an existing connection.

### Network virtual appliance inbound security rules

The `az network virtual-appliance inbound-security-rule` group supports permanent inbound security rules starting in 2.60.0. Version 2.62.0 adds support for retrieving those rules.

### Network virtual appliance interface configuration

*Azure CLI 2.82.0.*

Use `--nva-interface-configurations` in the `az network virtual-appliance` command group to configure the appliance's network interfaces.

### Network virtual appliance private IP version

*Azure CLI 2.87.0.*

Select the private IP address version with `--private-ip-address-version` on `az network virtual-network-appliance create` or `az network virtual-network-appliance update`.

### Network virtual appliance VM reimage

*Azure CLI 2.69.0.*

`az network virtual-appliance reimage` can reimage VMs associated with a network virtual appliance.

### Network Watcher flow log record types

*Azure CLI 2.82.0.*

Use `--record-types` in the `az network watcher flow-log` command group to select which record types the flow log captures.

### Network Watcher packet capture filters

Starting in 2.0.6, use `--filters` with `az network watcher packet-capture create` to limit which traffic the session captures.

### Network Watcher packet capture ring buffer

*Azure CLI 2.74.0.*

Use a ring buffer for Network Watcher packet capture to keep recent packets as older packets are overwritten.

### Network Watcher topology filters

Starting in 2.0.29, `az network watcher show-topology` accepts `--vnet` and `--subnet` to scope the topology to a virtual network or subnet.

```sh
az network watcher show-topology --resource-group "$resource_group" \
  --vnet "$vnet" --subnet "$subnet"
```

### NIC internal DNS suffix argument

In 2.0.12, remove `--internal-dns-name-suffix` from `az network nic create` calls. `--dns-servers` becomes available on both `az network nic create` and `az network nic update`.

### NIC private IP prefix length

*Azure CLI 2.70.0.*

Set `--private-ip-address-prefix-length` on `az network nic ip-config create` or `az network nic ip-config update` to configure the private IP prefix length.

### Parent custom IP prefixes

Starting in 2.63.0, pass `--is-parent` to `az network custom-ip prefix create` to create a parent prefix.

### Private DNS virtual network link resolution

Starting in 2.66.0, `az network private-dns link vnet` supports configuring the resolution policy on a virtual network link.

### Private endpoint approval inheritance

*2026-11-microsoft-azure-release-notes.*

The `az network private-endpoint` command group in 2.93.0 accepts `--approval-reference-id` to inherit approval from an already approved private endpoint.

### Private endpoint billing SKU

*2026-10-microsoft-azure-release-notes.*

Set `--billing-sku` on `az network private-endpoint create` or `az network private-endpoint update` to choose the private endpoint's billing SKU.

### Private endpoint group IDs

In 2.6.0, `az network private-endpoint create` deprecates `--group-ids` in favor of `--group-id`. The same release adds Cosmos DB, MySQL, PostgreSQL, and MariaDB support to `az network private-endpoint-connection`.

### Private endpoint policies at virtual network scope

In 2.66.0, the `az network vnet` command group adds `--private-endpoint-vnet-policies` for setting private endpoint policies at virtual network scope.

### Private Link service destination IP address

In 2.66.0, the `az network private-link-service` command group adds `--destination-ip-address` for specifying the destination IP.

### Private Link service IP configurations

*Azure CLI 2.76.0.*

`az network private-link-service create` accepts multiple IP configurations in a single create operation.

### Public IP custom DDoS policy attachment

In 2.90.0, attach a custom DDoS policy directly with `--ddos-custom-policy` on `az network public-ip create` or `update`.

### Public IP tags

Azure CLI 2.0.23 adds `--ip-tags` to `az network public-ip create` and `az network public-ip update` for setting tags specific to the public IP address.

### Relative names in DNS zone imports

Version 2.0.21 fixes how `az network dns zone import` interprets relative record names in zone files.

### Removed public IP DDoS command spelling

Azure CLI 2.67.0 removes the misspelled `az network public-ip ddos-protection-statu` command group. Update any scripts that still use that spelling.

### Restarting network virtual appliance VMs

Starting in 2.62.0, use `az network virtual-appliance restart` to restart virtual machines associated with a network virtual appliance.

### Route Server autoscale settings

*Azure CLI 2.69.0.*

`az network routeserver create` and `az network routeserver update` accept `--auto-scale-config` to configure autoscaling.

### Route table peering routes

*Azure CLI 2.86.0.*

Use `--disable-peering-route` on `az network route-table create` or `az network route-table update` to disable peering routes.

### Security association data size for VPN IPsec policies

Upgrade to 2.0.13 if `az network vpn-connection ipsec-policy add` fails with an unexpected keyword argument error for `sa_data_size_kilobyes`.

### Standard V2 networking

*Azure CLI 2.75.0.*

The `az network nat gateway`, `az network public-ip`, and `az network public-ip prefix` command groups support the Standard V2 SKU.

### Subnet IPAM allocation

*Azure CLI 2.75.0.*

`az network vnet subnet create` and `az network vnet subnet update` can allocate subnet address prefixes from an IPAM pool.

### Subnet peering

Starting in 2.63.0, `az network vnet peering` supports subnet peering.

### Subnet service endpoint arguments

In 2.0.15, replace `az network vnet list-private-access-services` with `az network vnet list-endpoint-services`. Use `--service-endpoints` in place of `--private-access-services` on `az network vnet subnet create` and `update`.

### Subnet sharing scope

In 2.61.0, the `az network vnet subnet` command group adds `--sharing-scope` to configure the subnet's sharing scope.

### Subscription-wide virtual network listings

Starting in 2.88.0, `az network vnet list` again lists VNets across the selected subscription when `--resource-group` is omitted.

### Tags on network resources at creation

In 2.0.27, the CLI fixes `--tags` on the `az network` create commands for public IPs, load balancers, local network gateways, NICs, virtual network gateways, and VPN connections. Version 2.0.31 fixes tagging on `az network application-gateway create`.

### Traffic controls on virtual network gateways

In 2.58.0, `az network vnet-gateway` adds `--allow-remote-vnet-traffic` and `--allow-vwan-traffic`. The `az network express-route gateway` group adds `--allow-non-vwan-traffic`.

### Traffic Manager profiles on DNS records

In 2.59.0, the `az network dns record-set` command group adds `--traffic-management-profile` to link a record set to a Traffic Manager profile.

### Traffic Manager record type filtering

*Azure CLI 2.88.0.*

Set `--record-type` on `az network traffic-manager profile create` or `update` to filter by DNS record type.

### Updating virtual network DNS servers

Version 2.0.12 adds `--dns-servers` to `az network vnet update`. Version 2.0.21 fixes cases where the option failed depending on how the virtual network was created.

### Virtual appliance migration to an internal load balancer

*Azure CLI 2.89.0.*

Use the `az network virtual-appliance migration` command group to migrate a network virtual appliance to an internal load balancer architecture.

### Virtual network appliance capacity provider

*2026-11-microsoft-azure-release-notes.*

In 2.93.0, the `az network virtual-network-appliance` command group supports `--capacity-provider`.

### Virtual Network Appliance support

*Azure CLI 2.83.0.*

The Virtual Network Appliance feature is available through `az network virtual-network-appliance`.

### Virtual network encryption

Starting in 2.31.0, `az network vnet create` and `update` accept `--enable-encryption`. Set `--encryption-enforcement-policy` to control whether VMs without encryption can join the encrypted VNet.

### Virtual network gateway creation without a public IP argument

*Azure CLI 2.78.0.*

The CLI no longer requires a public IP argument for `az network vnet-gateway create`.

### Virtual network gateway failover

*Azure CLI 2.77.0.*

The `az network vnet-gateway` command group supports Virtual Network Gateway failover.

### Virtual network gateway identities

*Azure CLI 2.83.0.*

Use the identity options and subgroup under `az network vnet-gateway` to manage gateway identities.

### Virtual network gateway insights

*Azure CLI 2.77.0.*

The `az network vnet-gateway` command group supports Virtual Network Gateway insights.

### Virtual network gateway prefix summaries

*Azure CLI 2.87.0.*

Set summarized gateway prefixes with `--summarized-gateway-prefixes` on `az network vnet create` or `az network vnet update`.

### Virtual network gateway resiliency model

*Azure CLI 2.68.0.*

Set `--resiliency-model` on `az network vnet-gateway create` or `az network vnet-gateway update` to configure the gateway's resiliency model.

### Virtual network gateway standby mode

Starting in 2.0.25, `az network vnet-gateway update` can switch an existing gateway to or from active-standby mode.

### Virtual WAN ExpressRoute gateway resiliency

*Azure CLI 2.86.0.*

The `az network express-route gateway` command group supports the Virtual WAN gateway resiliency APIs.

### VPN connection authentication

*Azure CLI 2.83.0.*

The `az network vpn-connection` command group adds `--auth-type` to select an authentication type and `--cert-auth` to configure certificate authentication.

### VPN connection fields with null values

In 2.0.6, `az network vpn-connection list` and `show` omit fields with null values. Allow those keys to be absent in scripts that read the response.

### VPN connection gateway properties

*Azure CLI 2.74.0.*

`az network vpn-connection show` returns additional virtual network gateway properties. Scripts that validate the response schema can allow the added gateway fields.

### VPN connection key length

Azure CLI 2.0.6 fixes parsing of `--key-length` on `az network vpn-connection create`.

### VPN connection preflight and asynchronous creation

Version 2.0.6 fixes `--validate` and `--no-wait` on `az network vpn-connection create`. Scripts can validate the deployment or start creation without waiting for it to finish.

### VPN gateway certificate commands

Azure CLI 2.0.26 restores the `az network vnet-gateway root-cert` and `az network vnet-gateway revoked-cert` command groups used to manage point-to-site VPN certificates.

### VPN gateway migration

*Azure CLI 2.74.0.*

Use the `az network vnet-gateway migration` command group to manage VPN gateway migrations.

Migrate the VPN Gateway to move its Basic public IPs to Standard. The migration moves non-AZ gateway SKUs to AZ SKUs. [VPN Gateway migration](https://learn.microsoft.com/en-us/azure/vpn-gateway/basic-public-ip-migrate-howto)

### WAF custom rules on policies with computed disabled rules

Azure CLI 2.77.0 fixes deserialization of `computedDisabledRules` in `az network application-gateway waf-policy custom-rule` operations. Custom-rule commands can work with policies that return this property.

## Outbound connectivity and load balancer behavior

### Applying subnet privacy changes to existing VMs

Configure explicit egress for VMs that need public connectivity, then set the subnet's `defaultOutboundAccess` to `false`. Stop and deallocate affected VMs so their NICs pick up the change, including when converting a private subnet back to nonprivate.

```sh
az network vnet subnet update --resource-group rgname --vnet-name vnetname \
  --name subnetname --default-outbound false
```

### Default outbound IP alerts track allocation

A NIC on a nonprivate subnet can retain its default outbound IP while traffic uses a NAT gateway or a user-defined route through a firewall. The portal and Advisor use the NIC's `defaultOutboundConnectivityEnabled` property to flag the allocation, which clears after making the subnet private and stopping and deallocating the VM.

To find affected NICs, open **Operational Excellence** in Advisor and select **Add explicit outbound method to disable default outbound** or **Add explicit outbound method to disable default outbound for Virtual Machine Scale Sets**.

### Default outbound IP behavior

Default outbound access lacks ICMP ping support. A VM with multiple NICs can use inconsistent outbound IPs, and scale set egress IPs can change during scaling and be noncontiguous across instances.

### Established TCP connections when all probes fail

On Standard Load Balancer, established TCP connections survive even when every backend fails its health probe. On Basic Load Balancer, failure of all probes ends those connections.

### Flexible scale set egress

VMs created by a scale set in Flexible orchestration mode require explicit outbound connectivity even in a nonprivate subnet. Azure does not assign those instances a default outbound IP.

### Fragmented packets on default outbound IPs

Default outbound IPs lack support for fragmented packets.

### Internet next-hop routes in private subnets

User-defined routes with next hop `Internet` need explicit egress from the source VM. This includes service-tag routes that send selected traffic directly to the internet when a default route sends other traffic through a network virtual appliance or firewall. Service endpoints use the `VirtualNetworkServiceEndpoint` next hop and continue to work.

### IP-address-based load balancer backend pools

Load balancer backend pools configured by IP address currently rely on default outbound access. Attach a NAT gateway to the backend VMs' subnet to give them explicit egress.

### Load balancer backend pool scope

A Standard Load Balancer backend pool can include VMs or VM scale sets throughout a single virtual network. A Basic Load Balancer limits pool membership to VMs in one availability set or scale set.

### Outbound access for delegated or managed PaaS subnets

The private-subnet setting excludes delegated or managed subnets that host PaaS services. Each service manages its own outbound connectivity.

### Private subnets default for new virtual networks

The virtual network API version released after March 31, 2026 defaults `defaultOutboundAccess` to `false` for subnets in new virtual networks. VMs in those subnets need explicit egress to reach the internet and public Azure endpoints, including those used by Windows Activation and Windows Update. The portal already defaults to private subnets, while older API versions leave an omitted setting `null`, which permits default outbound access.

VMs in existing nonprivate subnets, including newly added VMs, remain eligible for default outbound IPs. New deployments can explicitly select nonprivate subnets.

### Same-region Storage egress

VMs in private subnets can reach Storage accounts in the same region without explicit egress. Use network security groups to restrict that traffic when needed.

## Private endpoint target resources

### Cloud HSM private endpoint connections

*Azure CLI 2.89.0.*

For Cloud HSM clusters, use the resource type `Microsoft.HardwareSecurityModules/cloudHsmClusters` with `az network private-endpoint-connection`.

### De-identification private endpoint connections

*Azure CLI 2.69.0.*

The `az network private-endpoint-connection` command group supports `Microsoft.HealthDataAiservices/deidservices` as a private endpoint connection target type.

### HorizonDB private endpoint connections

*Azure CLI 2.88.0.*

`az network private-endpoint-connection` supports the resource type `Microsoft.HorizonDB/clusters`.

### Maps private endpoint connections

*Azure CLI 2.82.0.*

`az network private-endpoint-connection` accepts `Microsoft.Maps/accounts` as a target resource type.

### Payment HSM private endpoint connections

In 2.90.0, `az network private-endpoint-connection` accepts `Microsoft.HardwareSecurityModules/paymentHsmClusters` as a target resource type.

### Private endpoint connection target types

*Azure CLI 2.74.0.*

`az network private-endpoint-connection` supports `Microsoft.FluidRelay/fluidRelayServers` and `Microsoft.VideoIndexer/accounts` as target resource types.

### Private endpoint connections for Container Apps environments

Starting in 2.61.0, `az network private-endpoint-connection` supports Container Apps environments as targets.

```sh
az network private-endpoint-connection list --id "$environment_id"
```

### Private endpoint connections for Durable Task schedulers

*Azure CLI 2.85.0.*

`az network private-endpoint-connection` accepts `Microsoft.DurableTask/schedulers` as a target resource type.

### Private endpoint connections for security private links

*Azure CLI 2.80.0.*

`az network private-endpoint-connection` supports `Microsoft.Security/privateLinks` as a target resource type.
