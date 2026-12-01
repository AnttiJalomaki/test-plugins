# Discovery and Networking

## Service registration and catalog changes

### Multi-port service discovery (`1.22.0`)

Use the optional `ports` field in a service definition to register multiple ports for catalog discovery. Kubernetes Service sync also registers multi-port Services, and Consul DNS lets clients select a specific service port using its `port` field.

### Session-driven health check updates (`1.21.0`)

A Consul session can update a health check's status directly.

### Enterprise catalog health check updates (`2026-10-hashicorp-consul-release-notes`)

Updating an existing health check via `Catalog.Register` requires write permission on the node or service that owns the check.

### Catalog deregistration for peered objects (`2026-09-hashicorp-consul-release-notes`)

`Catalog.Deregister` now rejects requests with a non-default `PeerName`. Peer-imported catalog objects are removed through Consul's peering subsystem.

## Address families and loopback defaults

### IPv6 deployment support (`1.22.0`)

Consul supports IPv4 and IPv6 addresses in agent and service configurations on VMs and Kubernetes. Use one address family per datacenter, and use IPv4 on OpenShift, Nomad, and ECS.

### IPv6 loopback defaults (`1.22.0`)

`consul connect envoy` bootstrap uses `127.0.0.1` in IPv4-only environments and `::1` in IPv6 or dual-stack environments. With an IPv6 agent bind address, `upstream.local_bind_address` and `proxy.local_service_address` also default to `::1`.

## Traffic redirection and host migration

### IPv6 traffic redirection (`1.22.0-update-2`)

Consul supports `ip6tables` for IPv6 and dual-stack traffic redirection.

### Transparent proxy redirection with nftables (`2026-10-hashicorp-consul-release-notes`)

`consul connect redirect-traffic`, the Consul container images, and the `sdk/nftables` package now use `nft` with stateful NAT in `inet` chains for IPv4 and IPv6, which requires Linux 5.2 or a kernel with the feature backported. Before running the command during an in-place host or VM upgrade, remove the old Consul-managed `iptables` and `ip6tables` rules, update image scripts to use `nft`, and specify exclusions as numeric UIDs and outbound IP addresses or CIDRs.

## Service DNS and cluster discovery

### Proxy-local DNS listeners (`2026-10-hashicorp-consul-release-notes`)

The proxy serves DNS for virtual IPs on UDP `127.0.0.1:8653` for explicit, intention-allowed transparent, and peered upstreams it can reach. When the agent has DNS recursors configured, the proxy also forwards DNS queries to them via UDP `127.0.0.1:8654`.

### API Gateway service DNS (`2026-10-hashicorp-consul-release-notes`)

Services exposed through an API Gateway resolve as `<service>.api-gateway.consul` and are listed in the gateway-services catalog mapping. After all servers upgrade, Consul automatically backfills DNS registration for existing gateways.

### DNS SRV auto-join (`2026-10-hashicorp-consul-release-notes`)

The `srv` cloud auto-join provider discovers join targets through DNS SRV records.
