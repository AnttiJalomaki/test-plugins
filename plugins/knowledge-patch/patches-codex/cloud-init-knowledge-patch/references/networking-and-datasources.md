# Networking and Datasources

## Interface naming and network rendering

### OpenStack bond interface names (26.1)

Cloud-init now uses the bond name supplied in `network_data.json` in place of generated names such as `bond0` and `bond1`. Update scripts and network configuration that assume the generated interface names.

### Version 1 network rendering (26.1)

Cloud-init now renders bonds, bridges, and VLANs from version 1 network configuration.

### Router advertisements on bonds, bridges, and VLANs (26.1)

Network configuration can set `allow_accept_ra` for bonds, bridges, and VLANs to control IPv6 router advertisement acceptance on those interfaces.

### NetworkManager route metrics (26.2)

The NetworkManager renderer now carries `route-metric` into generated connection profiles, so NetworkManager can use the configured metric when choosing a route.

### Azure interface naming (26.2)

Set `apply_network_config_set_name` to `false` to disable application of network configuration's `set-name` directives on Azure.

## OpenNebula DNS and static routes

### OpenNebula global DNS search domain (26.2)

Set `SEARCH_DOMAIN` in OpenNebula network configuration to apply a DNS search domain to all interfaces.

### OpenNebula static routes (26.2)

OpenNebula accepts static routes per interface through `ETHx_ROUTES`, such as `ETH0_ROUTES` for interface 0.

## Datasource metadata and provisioning reports

### Scaleway datasource metadata (26.1)

The datasource now exposes the instance region and availability zone and drops its `private_ip` handling. Check provisioning that relied on the datasource to handle the private address.

### Azure provisioning failures for missing custom data (26.2)

The Azure datasource now reports a provisioning failure when expected custom data is missing.

### Azure ready reporting (26.2)

Enable the experimental `skip_ready_report` option to suppress the Azure ready report.

## CloudStack password and virtual router retrieval

### CloudStack password retrieval (26.1)

The CloudStack datasource can fetch the VM password without `wget`, so images can omit `wget` for this operation.

### CloudStack on NetworkManager (26.2)

The CloudStack datasource can now obtain virtual router information from NetworkManager lease files.
