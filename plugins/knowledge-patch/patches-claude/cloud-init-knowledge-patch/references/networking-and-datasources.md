# Networking and Datasources

## OpenStack bond interface names

Since 26.1, cloud-init uses the bond name supplied in `network_data.json`
in place of generated names such as `bond0` and `bond1`. Update scripts and
network configuration that assume the generated interface names.

## Version 1 network rendering

Since 26.1, cloud-init renders bonds, bridges, and VLANs from version 1
network configuration.

## Router advertisements on bonds, bridges, and VLANs

Since 26.1, network configuration can set `allow_accept_ra` for bonds, bridges,
and VLANs to control IPv6 router advertisement acceptance on those interfaces.

## NetworkManager route metrics

Since 26.2, the NetworkManager renderer carries `route-metric` into generated
connection profiles, so NetworkManager can use the configured metric when
choosing a route.

## Scaleway metadata and private addresses

Since 26.1, the Scaleway datasource exposes the instance region and availability
zone and drops its `private_ip` handling. Check provisioning that relied on
the datasource to handle the private address.

## Azure interface naming

Since 26.2, set `apply_network_config_set_name` to `false` to disable application
of network configuration's `set-name` directives on Azure.

## Azure provisioning failures

Since 26.2, the Azure datasource reports a provisioning failure when expected
custom data is missing.

## Azure ready reporting

Since 26.2, enable the experimental `skip_ready_report` option to suppress
the Azure ready report.

## OpenNebula DNS search domain

Since 26.2, set `SEARCH_DOMAIN` in OpenNebula network configuration to apply
a DNS search domain to all interfaces.

## OpenNebula static routes

Since 26.2, OpenNebula accepts static routes per interface through `ETHx_ROUTES`,
such as `ETH0_ROUTES` for interface 0.

## CloudStack password retrieval

Since 26.1, the CloudStack datasource can fetch the VM password without `wget`,
so images can omit `wget` for this operation.

## CloudStack virtual router information

Since 26.2, the CloudStack datasource can obtain virtual router information
from NetworkManager lease files.
