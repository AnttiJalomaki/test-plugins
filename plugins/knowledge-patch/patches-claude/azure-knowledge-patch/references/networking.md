# Networking

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## Application Gateway and WAF

### Application Gateway advanced routing

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 adds the `az network application-gateway advanced-routing-set` and `advanced-routing-map` command groups. Use `--advanced-routing-map` and `--auth-configs` on `az network application-gateway rule create` or `update` to configure a rule.

### Application Gateway backend authentication certificates

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.31, use `--auth-certs` on `az network application-gateway http-settings create` or `update` to attach backend authentication certificates.

```sh
az network application-gateway http-settings update -g "$rg" --gateway-name "$gateway"   -n "$settings" --auth-certs "$cert"
```

### Application Gateway backend HTTP settings

*Attribution: `2.80.0`.*

The `az network application-gateway http-settings` command group supports dedicated backend connections and backend certificate validation.

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az network application-gateway http-settings create` and `update` accept `--host-name-from-backend-pool` to use the backend pool hostname. The same commands add `--affinity-cookie-name`, `--enable-probe`, and `--path` to configure the affinity cookie, probe, and backend path.

```sh
az network application-gateway http-settings update -g "$resource_group" \
  --gateway-name "$gateway" -n "$settings" --host-name-from-backend-pool true
```

### Application Gateway certificates with dedicated backend connections

*Attribution: `2.84.0`.*

The `az network application-gateway ssl-cert` command group supports gateways that use dedicated backend connections.

### Application Gateway child resource defaults

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az network application-gateway http-listener create` can use the sole frontend IP configuration automatically. `az network application-gateway rule create` can likewise use the sole backend address pool, HTTP settings, and listener, so supply explicit references when there are multiple choices.

### Application Gateway default WAF ruleset

*Attribution: `2.72.0`.*

The `az network application-gateway waf-policy managed-rule rule-set` commands support `Microsoft_DefaultRuleSet` as a rule-set type.

### Application Gateway FIPS configuration

*Attribution: `2.79.0`.*

Set `--enable-fips` on `az network application-gateway create` or `az network application-gateway update` to configure FIPS mode.

```sh
az network application-gateway update -g "$resource_group" -n "$gateway" --enable-fips true
```

### Application Gateway header rewrite arguments

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.62.0, the `az network application-gateway rewrite-rule` command group accepts `--request-header-configurations` and `--response-header-configurations` for configuring header rewrites in each direction.

### Application Gateway layer 4 settings and probes

*Attribution: `2.82.0`.*

In the `az network application-gateway settings` command group, use `--enable-l4-client-ip` to preserve the client IP for layer 4 traffic. In the `az network application-gateway probe` group, use `--enable-proxy-header` to send a Proxy Protocol header with probes.

### Application Gateway managed rule sensitivity

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, set sensitivity as part of the `--rule` argument on `az network application-gateway waf-policy managed-rule rule-set add` or `update`.

### Application Gateway mTLS verification mode

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Set `verify-client-auth-mode` to `Passthrough` or `Strict` under `--auth-configuration` when adding or updating an Application Gateway SSL profile.

```bash
az network application-gateway ssl-profile update \
  --resource-group "$group" --gateway-name "$gateway" --name "$profile" \
  --auth-configuration verify-client-auth-mode=Strict
```

### Application Gateway probe matching

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az network application-gateway probe create` and `update` add `--match-body` and `--match-status-codes` for response matching. Use `--host-name-from-http-settings` to inherit the hostname and `--min-servers` to set the minimum number of backends marked healthy.

```sh
az network application-gateway probe update -g "$resource_group" \
  --gateway-name "$gateway" -n "$probe" --match-status-codes 200-299
```

### Application Gateway redirect references

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, manage redirects under `az network application-gateway redirect-config`. On URL path map creation or update, use `--default-redirect-config "$redirect"` for the default route or `--redirect-config "$redirect"` for a path rule. The latter also works on `az network application-gateway url-path-map rule create` and `az network application-gateway rule create` or `update`.

### Application Gateway reserved capacity

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Set `--reserved-capacity` on `az network application-gateway update` in 2.92.0.

### Application Gateway rules disabled by default

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

In 2.82.0, the `az network application-gateway waf-policy managed-rule rule-set` command group adds support for managed rules that are disabled by default.

### Application Gateway TLS policies

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az network application-gateway ssl-policy` adds `list-options`, `predefined list`, and `predefined show` for policy discovery. The `set` command accepts `--name` to select a policy and `--cipher-suites` and `--min-protocol-version` to configure the TLS settings.

### Application Gateway WAF challenge cookie expiry

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.62.0 adds `--js-cookie-exp-time` to `az network application-gateway waf-policy custom-rule update` to configure the JavaScript challenge cookie expiry.

```sh
az network application-gateway waf-policy custom-rule update \
  --resource-group "$resource_group" --policy-name "$policy" --name "$rule" \
  --js-cookie-exp-time "$expiry"
```

### Application Gateway WAF default ruleset

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.59.0 changes the default ruleset for `az network application-gateway waf-policy` from CRS 3.0 to DRS 2.1. Pin the ruleset explicitly in scripts that depend on the previous default.

### Application Gateway WAF grouping by forwarded client

*Attribution: `2.76.0`.*

With `az network application-gateway waf-policy custom-rule create`, `groupByVariables` accepts `GeoLocationXffHeader` and `ClientAddrXffHeader` to group by forwarded client location or address.

### Application Gateway WAF HTTP DDoS rules

*Attribution: `2.80.0`.*

`az network application-gateway waf-policy managed-rule` supports the `Microsoft_HTTPDDoSRuleSet` managed rule set.

### Application Gateway WAF managed rule exceptions

*Attribution: `2.75.0`.*

Configure managed rule exceptions through the `az network application-gateway waf-policy managed-rule exception` command group.

### Application Gateway WAF policy creation

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 applies `--managed-rules` on `az network application-gateway waf-policy create`, where the option was previously ignored.

### Application Gateway WAF policy migration

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.77, `az network application-gateway waf-config` is deprecated, and `az network application-gateway waf-policy` renames its `rule` subgroup to `custom-rule`. Use the `managed-rules` and `policy-setting` subgroups for managed rules and global policy configuration, and `--firewall-policy` to attach a policy when creating a listener or URL path-map rule.

### Application Gateway WAF rule groups

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az network application-gateway waf-policy managed-rule rule-set update` accepts a rule group update with rule IDs omitted.

### Application Gateway WAF rule sensitivity

*Attribution: `2.80.0`.*

`az network application-gateway waf-policy` no longer accepts `None` as a rule sensitivity value.

### Asynchronous Application Gateway redirect updates

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.12 fixes `--no-wait` on `az network application-gateway redirect-config update`, allowing the command to return before the update completes.

### Defaults on network updates

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.26, `az network application-gateway update` stops applying a default SKU when `--sku` is omitted. In 2.0.29, the CLI removes unintended defaults from updates to ExpressRoute circuits, NSG rules, public IPs, Traffic Manager profiles, and virtual network gateways.

### Disabling Application Gateway connection draining

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.13, `az network application-gateway http-settings update` can turn off connection draining through `--connection-draining-timeout`.

### Empty Application Gateway backend pools

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.19, `az network application-gateway address-pool create` can create a pool before backend servers are available. Omit the server argument when creating the empty pool.

### Managed HSM for Application Gateway certificates

*Attribution: `2.87.0`.*

`az network application-gateway ssl-cert create` and `az network application-gateway ssl-cert update` accept `--hsm` for Managed HSM support.

### Tags on network resources at creation

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

In 2.0.27, the CLI fixes `--tags` on the `az network` create commands for public IPs, load balancers, local network gateways, NICs, virtual network gateways, and VPN connections. Version 2.0.31 fixes tagging on `az network application-gateway create`.

### WAF custom rules on policies with computed disabled rules

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.77.0 fixes deserialization of `computedDisabledRules` in `az network application-gateway waf-policy custom-rule` operations. Custom-rule commands can work with policies that return this property.

## Basic Load Balancer migration

### Basic Load Balancer retirement and CSES exception

*Attribution: `network-basic-load-balancer-upgrade`.*

Basic Load Balancer retired on September 30, 2025, and existing resources remain operational without support or SLA guarantees. Cloud Services Extended Support (CSES) deployments can still create and use Basic Load Balancers.

### Manual frontend cutover

*Attribution: `network-basic-load-balancer-upgrade`.*

Stage the Standard Load Balancer with a temporary frontend and a new public IP if it is public, then check the recreated pools, probes, and rules before deleting the Basic Load Balancer. During cutover, recreate the original frontends on Standard with their previous public or private IPs, repoint the load-balancing and NAT rules, and test live inbound and outbound traffic before removing the temporary frontend.

### PowerShell migration and recovery

*Attribution: `network-basic-load-balancer-upgrade`.*

For supported configurations, run the validation command in the `AzureBasicLoadBalancerUpgrade` PowerShell module and resolve reported blockers before the maintenance window. Migration requires downtime and is one-way, so if the module fails, correct the issue and retry from its saved state.

### Public IP preservation in a manual rebuild

*Attribution: `network-basic-load-balancer-upgrade`.*

Set all public IPs on the Basic Load Balancer and its backend VMs to static before disassociating any of them or removing all backend VMs. After deleting the Basic Load Balancer, upgrade those public IPs to Standard before reusing them, since the load balancer and its frontend and backend public IPs must use matching SKUs.

### Traffic rules on Standard

*Attribution: `network-basic-load-balancer-upgrade`.*

Allow inbound traffic explicitly in a network security group for a public Standard frontend. For backend internet access, configure outbound rules on a public Standard Load Balancer or, for an internal load balancer, attach a NAT Gateway to the backend subnet or give each backend instance a Standard public IP.

### VM scale set instance updates

*Attribution: `network-basic-load-balancer-upgrade`.*

Remove the Basic Load Balancer association from the scale set and update its instances before deleting the load balancer. For instance-level public IPs, remove the old IP configuration and update the instances, then add a Standard public IP configuration and update the instances again.

## Basic public IP migration

### Application Gateway v1 exception

*Attribution: `network-basic-public-ip-upgrade`.*

Basic public IPs attached to Application Gateway v1 are exempt from the public IP retirement until Application Gateway v1 itself retires. Use the v1-to-v2 migration script to move those deployments to Standard public IPs. [Application Gateway migration script](https://learn.microsoft.com/en-us/azure/application-gateway/migrate-v1-v2)

### Continued operation and the Cloud Services exception

*Attribution: `network-basic-public-ip-upgrade`.*

Existing Basic public IPs remain operational after the September 30, 2025 retirement, without support or SLA coverage. New and existing Cloud Services Extended Support deployments can still use Basic public IPs, and administrators can create them through the CLI or PowerShell.

### Databricks compute rollover

*Attribution: `network-basic-public-ip-upgrade`.*

Ephemeral Databricks workloads pick up Standard public IPs as their VMs are replaced. Restart long-running compute to replace its Basic public IPs with Standard ones. [Restart compute](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage#restart)

### ExpressRoute Gateway migration

*Attribution: `network-basic-public-ip-upgrade`.*

Migrate the ExpressRoute Gateway itself to move its Basic public IPs to Standard. [ExpressRoute Gateway migration](https://learn.microsoft.com/en-us/azure/expressroute/gateway-migration)

### Uniform scale set instance addresses

*Attribution: `network-basic-public-ip-upgrade`.*

Uniform VM scale set instance public IPs come from the scale set's per-instance public IP configuration. Specify the Standard SKU on that configuration to replace the Basic instance addresses with new ones. [Per-instance public IPv4 configuration](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-networking#public-ipv4-per-virtual-machine)

### VM public IP migration scripts

*Attribution: `network-basic-public-ip-upgrade`.*

Use the upgrade script for the VM's deployment type, or detach the Basic public IP before upgrading it to Standard and reattaching it. [Standalone VM script](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-upgrade-vm) · [Availability set script](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-upgrade-availability-set)

### VPN Gateway migration

*Attribution: `network-basic-public-ip-upgrade`.*

Migrate the VPN Gateway to move its Basic public IPs to Standard. The migration moves non-AZ gateway SKUs to AZ SKUs. [VPN Gateway migration](https://learn.microsoft.com/en-us/azure/vpn-gateway/basic-public-ip-migrate-howto)

### Zone redundancy and load balancer tier

*Attribution: `network-basic-public-ip-upgrade`.*

If the migration requires zone redundancy, create a new zone-redundant Standard public IP in a region with availability zones. For a Standard Load Balancer, use a public IP with the same tier as the load balancer, either Regional or Global.

## CDN and Front Door

### CDN CLI extension

*Attribution: `2.88.0`.*

The `az cdn` command group moves to a CLI extension. Include the CDN extension when provisioning CLI environments that install extensions explicitly.

### Classic CDN profile migration commands

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Version 2.63.0 adds the `az cdn portal-migration` command group for migrating classic CDN profiles.

### Front Door origin-group health probes

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, set `--enable-health-probe` in `az afd origin-group` to control health probes for an origin group.

### Front Door origin-group session affinity

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az afd origin-group create` lets you configure session affinity when creating the origin group.

### Front Door profile identity

*Attribution: `microsoft-azure-2.87.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, the `az afd profile` command group supports the `--identity` parameter for configuring a managed identity on the profile.

### Front Door route compression settings

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az afd route create` allows `--content-types-to-compress` to be omitted.

### Front Door rules without conditions

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az afd rule create` can create an unconditional rule with the condition omitted.

## DNS

### DNS TXT record escaping

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az network dns zone import`, `az network dns zone export`, and `az network dns record-set txt add-record` support RFC 1035 escape sequences in TXT records.

### DNS zone file export and import

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

In 2.0.26, `az network dns zone export` accepts `--file-name` or `-f` for the output file. The release also fixes export of long TXT records and quoted TXT values, and fixes duplicate records produced by import.

```sh
az network dns zone export -g "$resource_group" -n "$zone" -f "$zone_file"
```

### Legacy DNS zone arguments

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.61.0 deprecates `--zone-type`, `--registration-vnets`, and `--resolution-vnets` in the `az network dns zone` command group.

### Relative names in DNS zone imports

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Version 2.0.21 fixes how `az network dns zone import` interprets relative record names in zone files.

### Traffic Manager profiles on DNS records

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.59.0, the `az network dns record-set` command group adds `--traffic-management-profile` to link a record set to a Traffic Manager profile.

## Load balancers

### Load balancer and route filter arguments removed

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.29 removes `--tags` from `az network route-filter rule create`. Version 2.0.31 removes `--public-ip-address-type` and `--subnet-type` from `az network lb create` and `az network lb update`.

### Load balancer backend address input

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.45.0 for `az network cross-region-lb address-pool create` and 2.46.0 for `az network lb address-pool create` and `update`, use `--backend-addresses` in place of `--backend-addresses-config-file` and `--config-file`. The new argument accepts JSON, a file, or shorthand syntax.

### Load balancer child resource defaults

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az network lb rule create` can infer the sole frontend IP configuration and backend pool. `az network lb inbound-nat-rule create` can also infer the frontend IP configuration when there is only one.

### Load balancer frontend zones

*Attribution: `2.69.0`.*

`az network lb create` accepts multiple values for `--frontend-ip-zone`, for example `--frontend-ip-zone 1 2 3`.

## Network configuration

### Asynchronous Application Gateway child resource deletion

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.13, Application Gateway child resource delete commands honor `--no-wait`.

### BGP route propagation on route tables

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.23 adds `--disable-bgp-route-propagation` to `az network route-table create` and `update`. Version 2.0.31 fixes the handling of the flag on both commands.

```sh
az network route-table update -g "$resource_group" -n "$route_table" \
  --disable-bgp-route-propagation true
```

### CAA records in Azure DNS

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.21 adds support for Certificate Authority Authorization (CAA) records in Azure DNS zones. These records specify which certificate authorities may issue certificates for a domain.

### Cross-region load balancer backend pool state

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, the `az network cross-region-lb address-pool` command group accepts `--admin-state` to set the backend pool's administrative state.

### Custom DDoS policies

*Attribution: `2.83.0`.*

Use `az network ddos-custom-policy` to manage custom DDoS policies.

### Custom DDoS policy associations

*Attribution: `2.88.0`.*

`az network ddos-custom-policy` supports specifying frontend IP configuration associations.

### Detaching network resources

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.49.0, pass the literal `null` to detach a reference on affected `az network` update commands. This replaces the empty-string convention on `nic`, `nic ip-config`, `nsg rule`, `vnet`, `vnet subnet`, and Application Gateway `http-settings`, `settings`, and `url-path-map` updates.

### Download source for network isolation

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.83.0 replaces GitHub URLs used for network-isolated requirements with AME Storage URLs.

### Equal-cost multipath routes

*Attribution: `2026-10-microsoft-azure-release-notes`.*

The `az network route-table route` command group supports equal-cost multipath routing in Azure route tables.

### Event Hubs and Service Bus network rules

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.49.0, both namespace command groups replace `network-rule` with `network-rule-set`. Use `network-rule-set ip-rule add` or `remove` for IP rules and `network-rule-set virtual-network-rule add` or `remove` for subnet rules.

### ExpressRoute route filter rule tags

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.29, remove `--tags` from calls to `az network route-filter rule create`.

### First-party service tags

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Use the `az network first-party-service-tag` command group to work with first-party service tags.

### Local network gateway prefixes

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, `az network local-gateway create` applies the remote address ranges passed through `--local-address-prefixes`. Earlier releases could ignore the supplied prefixes.

### Named Network Watcher flow logs

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.2.0, `az network watcher flow-log configure` is deprecated in favor of `create`, `update`, `list`, and `delete`. Supply `--location` and `--name` to `show` for the named flow log's ARM-formatted response.

```sh
az network watcher flow-log show --location "$region" --name "$flow_log"
```

### NAT64 on Standard V2 gateways

*Attribution: `2.89.0`.*

Use `--nat64` under `az network nat gateway` to enable or disable NAT64 on a `StandardV2` NAT gateway.

### Network profiles and ingress IPs for virtual appliances

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, the `az network virtual-appliance` command group accepts `--network-profile` and `--internet-ingress-ips` to configure the appliance's network profile and internet ingress IPs.

### Network virtual appliance boot logs

*Attribution: `2.71.0`.*

Use `az network virtual-appliance get-boot-diagnostic-log` to retrieve boot diagnostic logs for a network virtual appliance.

### Network virtual appliance connections

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az network virtual-appliance connection` adds `show` and `list` for inspecting connections. In 2.59.0, the same group adds `update` for changing an existing connection.

### Network virtual appliance inbound security rules

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

The `az network virtual-appliance inbound-security-rule` group supports permanent inbound security rules starting in 2.60.0. Version 2.62.0 adds support for retrieving those rules.

### Network virtual appliance interface configuration

*Attribution: `2.82.0`.*

Use `--nva-interface-configurations` in the `az network virtual-appliance` command group to configure the appliance's network interfaces.

### Network virtual appliance private IP version

*Attribution: `2.87.0`.*

Select the private IP address version with `--private-ip-address-version` on `az network virtual-network-appliance create` or `az network virtual-network-appliance update`.

### Network virtual appliance VM reimage

*Attribution: `2.69.0`.*

`az network virtual-appliance reimage` can reimage VMs associated with a network virtual appliance.

### Network Watcher flow log record types

*Attribution: `2.82.0`.*

Use `--record-types` in the `az network watcher flow-log` command group to select which record types the flow log captures.

### Network Watcher packet capture filters

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, use `--filters` with `az network watcher packet-capture create` to limit which traffic the session captures.

### Network Watcher packet capture ring buffer

*Attribution: `2.74.0`.*

Use a ring buffer for Network Watcher packet capture to keep recent packets as older packets are overwritten.

### Network Watcher topology filters

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.29, `az network watcher show-topology` accepts `--vnet` and `--subnet` to scope the topology to a virtual network or subnet.

```sh
az network watcher show-topology --resource-group "$resource_group" \
  --vnet "$vnet" --subnet "$subnet"
```

### Parent custom IP prefixes

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, pass `--is-parent` to `az network custom-ip prefix create` to create a parent prefix.

### Private DNS virtual network link resolution

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, `az network private-dns link vnet` supports configuring the resolution policy on a virtual network link.

### Public IP custom DDoS policy attachment

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, attach a custom DDoS policy directly with `--ddos-custom-policy` on `az network public-ip create` or `update`.

### Public IP tags

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.23 adds `--ip-tags` to `az network public-ip create` and `az network public-ip update` for setting tags specific to the public IP address.

### Removed public IP DDoS command spelling

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.67.0 removes the misspelled `az network public-ip ddos-protection-statu` command group. Update any scripts that still use that spelling.

### Restarting network virtual appliance VMs

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, use `az network virtual-appliance restart` to restart virtual machines associated with a network virtual appliance.

### Route Server autoscale settings

*Attribution: `2.69.0`.*

`az network routeserver create` and `az network routeserver update` accept `--auto-scale-config` to configure autoscaling.

### Route table peering routes

*Attribution: `2.86.0`.*

Use `--disable-peering-route` on `az network route-table create` or `az network route-table update` to disable peering routes.

### Standard V2 networking

*Attribution: `2.75.0`.*

The `az network nat gateway`, `az network public-ip`, and `az network public-ip prefix` command groups support the Standard V2 SKU.

### Virtual appliance migration to an internal load balancer

*Attribution: `2.89.0`.*

Use the `az network virtual-appliance migration` command group to migrate a network virtual appliance to an internal load balancer architecture.

### Virtual network appliance capacity provider

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, the `az network virtual-network-appliance` command group supports `--capacity-provider`.

### Virtual Network Appliance support

*Attribution: `2.83.0`.*

The Virtual Network Appliance feature is available through `az network virtual-network-appliance`.

## Network interfaces

### Application security group arguments

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

In 2.0.18, use `--application-security-groups` on `az network nic create` and `az network nic ip-config create` or `update`. On `az vm create` the flag is `--asgs`, and `az network nsg rule create` and `update` take `--source-asgs` and `--destination-asgs` for rule matching.

```sh
az network nic ip-config update -g "$resource_group" --nic-name "$nic" \
  -n "$ip_config" --application-security-groups "$asg"
```

### NIC internal DNS suffix argument

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.12, remove `--internal-dns-name-suffix` from `az network nic create` calls. `--dns-servers` becomes available on both `az network nic create` and `az network nic update`.

### NIC private IP prefix length

*Attribution: `2.70.0`.*

Set `--private-ip-address-prefix-length` on `az network nic ip-config create` or `az network nic ip-config update` to configure the private IP prefix length.

## Network security groups and service tags

### Application security group address prefix sets

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Manage address prefix sets with the `az network asg address-prefix-set` command group.

### Multiple address and port ranges in NSG rules

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.15, `az network nsg rule create` and `update` can take multiple IP and port ranges in one rule. For example, pass `--destination-port-ranges 443 8000-8090` to match both destinations.

## Private endpoints and private links

### Cloud HSM private endpoint connections

*Attribution: `2.89.0`.*

For Cloud HSM clusters, use the resource type `Microsoft.HardwareSecurityModules/cloudHsmClusters` with `az network private-endpoint-connection`.

### De-identification private endpoint connections

*Attribution: `2.69.0`.*

The `az network private-endpoint-connection` command group supports `Microsoft.HealthDataAiservices/deidservices` as a private endpoint connection target type.

### HorizonDB private endpoint connections

*Attribution: `2.88.0`.*

`az network private-endpoint-connection` supports the resource type `Microsoft.HorizonDB/clusters`.

### IPv6 private endpoints

*Attribution: `2.85.0`.*

Use `--ip-version-type` on `az network private-endpoint create` or `az network private-endpoint update` to configure IPv6.

### Maps private endpoint connections

*Attribution: `2.82.0`.*

`az network private-endpoint-connection` accepts `Microsoft.Maps/accounts` as a target resource type.

### Payment HSM private endpoint connections

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az network private-endpoint-connection` accepts `Microsoft.HardwareSecurityModules/paymentHsmClusters` as a target resource type.

### Private endpoint approval inheritance

*Attribution: `2026-11-microsoft-azure-release-notes`.*

The `az network private-endpoint` command group in 2.93.0 accepts `--approval-reference-id` to inherit approval from an already approved private endpoint.

### Private endpoint billing SKU

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Set `--billing-sku` on `az network private-endpoint create` or `az network private-endpoint update` to choose the private endpoint's billing SKU.

### Private endpoint connection target types

*Attribution: `2.74.0`.*

`az network private-endpoint-connection` supports `Microsoft.FluidRelay/fluidRelayServers` and `Microsoft.VideoIndexer/accounts` as target resource types.

### Private endpoint connections for Container Apps environments

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az network private-endpoint-connection` supports Container Apps environments as targets.

```sh
az network private-endpoint-connection list --id "$environment_id"
```

### Private endpoint connections for Durable Task schedulers

*Attribution: `2.85.0`.*

`az network private-endpoint-connection` accepts `Microsoft.DurableTask/schedulers` as a target resource type.

### Private endpoint connections for security private links

*Attribution: `2.80.0`.*

`az network private-endpoint-connection` supports `Microsoft.Security/privateLinks` as a target resource type.

### Private endpoint group IDs

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.6.0, `az network private-endpoint create` deprecates `--group-ids` in favor of `--group-id`. The same release adds Cosmos DB, MySQL, PostgreSQL, and MariaDB support to `az network private-endpoint-connection`.

### Private Link service destination IP address

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.66.0, the `az network private-link-service` command group adds `--destination-ip-address` for specifying the destination IP.

### Private Link service IP configurations

*Attribution: `2.76.0`.*

`az network private-link-service create` accepts multiple IP configurations in a single create operation.

## Subnet egress and load balancer behavior

### Applying subnet privacy changes to existing VMs

*Attribution: `network-default-outbound-access`.*

Configure explicit egress for VMs that need public connectivity, then set the subnet's `defaultOutboundAccess` to `false`. Stop and deallocate affected VMs so their NICs pick up the change, including when converting a private subnet back to nonprivate.

```sh
az network vnet subnet update --resource-group rgname --vnet-name vnetname \
  --name subnetname --default-outbound false
```

### Default outbound IP alerts track allocation

*Attribution: `network-default-outbound-access`.*

A NIC on a nonprivate subnet can retain its default outbound IP while traffic uses a NAT gateway or a user-defined route through a firewall. The portal and Advisor use the NIC's `defaultOutboundConnectivityEnabled` property to flag the allocation, which clears after making the subnet private and stopping and deallocating the VM.

To find affected NICs, open **Operational Excellence** in Advisor and select **Add explicit outbound method to disable default outbound** or **Add explicit outbound method to disable default outbound for Virtual Machine Scale Sets**.

### Default outbound IP behavior

*Attribution: `network-defaults-and-sku-retirements`.*

Default outbound access lacks ICMP ping support. A VM with multiple NICs can use inconsistent outbound IPs, and scale set egress IPs can change during scaling and be noncontiguous across instances.

### Established TCP connections when all probes fail

*Attribution: `network-defaults-and-sku-retirements`.*

On Standard Load Balancer, established TCP connections survive even when every backend fails its health probe. On Basic Load Balancer, failure of all probes ends those connections.

### Flexible scale set egress

*Attribution: `network-defaults-and-sku-retirements`.*

VMs created by a scale set in Flexible orchestration mode require explicit outbound connectivity even in a nonprivate subnet. Azure does not assign those instances a default outbound IP.

### Fragmented packets on default outbound IPs

*Attribution: `network-default-outbound-access`.*

Default outbound IPs lack support for fragmented packets.

### Internet next-hop routes in private subnets

*Attribution: `network-default-outbound-access`.*

User-defined routes with next hop `Internet` need explicit egress from the source VM. This includes service-tag routes that send selected traffic directly to the internet when a default route sends other traffic through a network virtual appliance or firewall. Service endpoints use the `VirtualNetworkServiceEndpoint` next hop and continue to work.

### IP-address-based load balancer backend pools

*Attribution: `network-default-outbound-access`.*

Load balancer backend pools configured by IP address currently rely on default outbound access. Attach a NAT gateway to the backend VMs' subnet to give them explicit egress.

### Load balancer backend pool scope

*Attribution: `network-defaults-and-sku-retirements`.*

A Standard Load Balancer backend pool can include VMs or VM scale sets throughout a single virtual network. A Basic Load Balancer limits pool membership to VMs in one availability set or scale set.

### Outbound access for delegated or managed PaaS subnets

*Attribution: `network-default-outbound-access`.*

The private-subnet setting excludes delegated or managed subnets that host PaaS services. Each service manages its own outbound connectivity.

### Private subnets default for new virtual networks

*Attribution: `network-default-outbound-access`.*

The virtual network API version released after March 31, 2026 defaults `defaultOutboundAccess` to `false` for subnets in new virtual networks. VMs in those subnets need explicit egress to reach the internet and public Azure endpoints, including those used by Windows Activation and Windows Update. The portal already defaults to private subnets, while older API versions leave an omitted setting `null`, which permits default outbound access.

VMs in existing nonprivate subnets, including newly added VMs, remain eligible for default outbound IPs. New deployments can explicitly select nonprivate subnets.

### Same-region Storage egress

*Attribution: `network-default-outbound-access`.*

VMs in private subnets can reach Storage accounts in the same region without explicit egress. Use network security groups to restrict that traffic when needed.

## Traffic Manager

### Traffic Manager record type filtering

*Attribution: `2.88.0`.*

Set `--record-type` on `az network traffic-manager profile create` or `update` to filter by DNS record type.

## VPN and ExpressRoute gateways

### Auxiliary authorization for VPN connections and gallery images

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.71.0, `az network vpn-connection create` sends an auxiliary authorization header for referenced resource IDs. `az sig image-version create` also supplies previously missing auxiliary tokens.

### Certificate-authenticated VPN connections

*Attribution: `2.88.0`.*

When creating a connection with `az network vpn-connection create --auth-type Certificate`, omit `--shared-key`. The CLI no longer requires a shared key for certificate authentication.

### ExpressRoute peerings without route filters

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.12 fixes `az network express-route peering create` when a route filter is omitted.

### ExpressRoute provider and bandwidth updates

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.12 fixes the handling of `--provider` and `--bandwidth` on `az network express-route update` so the supplied values take effect.

### High-bandwidth VPN gateways

*Attribution: `2.71.0`.*

`az network vnet-gateway create` accepts `--enable-high-bandwith-vpn-gateway` to enable high-bandwidth VPN.

### IPv6 Microsoft peering for ExpressRoute

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.18, `az network express-route` supports IPv6 for Microsoft peering.

### Security association data size for VPN IPsec policies

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Upgrade to 2.0.13 if `az network vpn-connection ipsec-policy add` fails with an unexpected keyword argument error for `sa_data_size_kilobyes`.

### Traffic controls on virtual network gateways

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.58.0, `az network vnet-gateway` adds `--allow-remote-vnet-traffic` and `--allow-vwan-traffic`. The `az network express-route gateway` group adds `--allow-non-vwan-traffic`.

### Virtual network gateway creation without a public IP argument

*Attribution: `2.78.0`.*

The CLI no longer requires a public IP argument for `az network vnet-gateway create`.

### Virtual network gateway failover

*Attribution: `2.77.0`.*

The `az network vnet-gateway` command group supports Virtual Network Gateway failover.

### Virtual network gateway identities

*Attribution: `2.83.0`.*

Use the identity options and subgroup under `az network vnet-gateway` to manage gateway identities.

### Virtual network gateway insights

*Attribution: `2.77.0`.*

The `az network vnet-gateway` command group supports Virtual Network Gateway insights.

### Virtual network gateway resiliency model

*Attribution: `2.68.0`.*

Set `--resiliency-model` on `az network vnet-gateway create` or `az network vnet-gateway update` to configure the gateway's resiliency model.

### Virtual network gateway standby mode

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.25, `az network vnet-gateway update` can switch an existing gateway to or from active-standby mode.

### Virtual WAN ExpressRoute gateway resiliency

*Attribution: `2.86.0`.*

The `az network express-route gateway` command group supports the Virtual WAN gateway resiliency APIs.

### VPN connection authentication

*Attribution: `2.83.0`.*

The `az network vpn-connection` command group adds `--auth-type` to select an authentication type and `--cert-auth` to configure certificate authentication.

### VPN connection fields with null values

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az network vpn-connection list` and `show` omit fields with null values. Allow those keys to be absent in scripts that read the response.

### VPN connection gateway properties

*Attribution: `2.74.0`.*

`az network vpn-connection show` returns additional virtual network gateway properties. Scripts that validate the response schema can allow the added gateway fields.

### VPN connection key length

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.6 fixes parsing of `--key-length` on `az network vpn-connection create`.

### VPN connection preflight and asynchronous creation

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-005`.*

Version 2.0.6 fixes `--validate` and `--no-wait` on `az network vpn-connection create`. Scripts can validate the deployment or start creation without waiting for it to finish.

### VPN gateway certificate commands

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.26 restores the `az network vnet-gateway root-cert` and `az network vnet-gateway revoked-cert` command groups used to manage point-to-site VPN certificates.

### VPN gateway migration

*Attribution: `2.74.0`.*

Use the `az network vnet-gateway migration` command group to manage VPN gateway migrations.

## Virtual networks and subnets

### DDoS protection plans for virtual networks

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In 2.0.31, `az network vnet create` and `az network vnet update` accept `--ddos-protection-plan` to associate a virtual network with a plan managed under `az network ddos-protection`.

```sh
az network vnet update -g "$resource_group" -n "$vnet" --ddos-protection-plan "$plan_id"
```

### Early virtual network protection options

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

In 2.0.18, `az network vnet create` and `az network vnet update` accept `--ddos-protection` and `--vm-protection`.

### IPAM-backed virtual network prefixes

*Attribution: `2.68.0`.*

Use `--ipam-pool-prefix-allocations` on `az network vnet create` or `az network vnet update` to allocate the virtual network's address prefixes from IPAM pools.

### IPv6 NAT Gateway configuration

*Attribution: `2.77.0`.*

`az network nat gateway` supports IPv6 public IP addresses and prefixes on Standard V2 gateways. `az network vnet show` and `az network vnet list` can return `defaultPublicNatGateway` for a Standard V2 NAT gateway.

### Moving virtual network IP configurations

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Use `az network vnet move-ip-configurations` to move IP configurations.

### Private endpoint policies at virtual network scope

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.66.0, the `az network vnet` command group adds `--private-endpoint-vnet-policies` for setting private endpoint policies at virtual network scope.

### Subnet IPAM allocation

*Attribution: `2.75.0`.*

`az network vnet subnet create` and `az network vnet subnet update` can allocate subnet address prefixes from an IPAM pool.

### Subnet peering

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, `az network vnet peering` supports subnet peering.

### Subnet service endpoint arguments

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.15, replace `az network vnet list-private-access-services` with `az network vnet list-endpoint-services`. Use `--service-endpoints` in place of `--private-access-services` on `az network vnet subnet create` and `update`.

### Subnet sharing scope

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.61.0, the `az network vnet subnet` command group adds `--sharing-scope` to configure the subnet's sharing scope.

### Subscription-wide virtual network listings

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.88.0, `az network vnet list` again lists VNets across the selected subscription when `--resource-group` is omitted.

### Updating virtual network DNS servers

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Version 2.0.12 adds `--dns-servers` to `az network vnet update`. Version 2.0.21 fixes cases where the option failed depending on how the virtual network was created.

### Virtual network encryption

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.31.0, `az network vnet create` and `update` accept `--enable-encryption`. Set `--encryption-enforcement-policy` to control whether VMs without encryption can join the encrypted VNet.

### Virtual network gateway prefix summaries

*Attribution: `2.87.0`.*

Set summarized gateway prefixes with `--summarized-gateway-prefixes` on `az network vnet create` or `az network vnet update`.
