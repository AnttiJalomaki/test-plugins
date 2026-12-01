# Discovery, Networking, and Service Mesh

## Network addressing and traffic redirection

### IPv6 deployment support (1.22.0)

Consul supports IPv4 and IPv6 addresses in agent and service configurations on VMs and Kubernetes. Use one address family per datacenter, and use IPv4 on OpenShift, Nomad, and ECS.

### IPv6 loopback defaults (1.22.0)

`consul connect envoy` bootstrap uses `127.0.0.1` in IPv4-only environments and `::1` in IPv6 or dual-stack environments. With an IPv6 agent bind address, `upstream.local_bind_address` and `proxy.local_service_address` also default to `::1`.

### Traffic redirection backends and migration

(1.22.0-update-2) Consul supports `ip6tables` for IPv6 and dual-stack traffic redirection.

(2026-10-hashicorp-consul-release-notes) `consul connect redirect-traffic`, the Consul container images, and the `sdk/nftables` package now use `nft` with stateful NAT in `inet` chains for IPv4 and IPv6, which requires Linux 5.2 or a kernel with the feature backported. Before running the command during an in-place host or VM upgrade, remove the old Consul-managed `iptables` and `ip6tables` rules, update image scripts to use `nft`, and specify exclusions as numeric UIDs and outbound IP addresses or CIDRs.

### DNS SRV auto-join (2026-10-hashicorp-consul-release-notes)

The `srv` cloud auto-join provider discovers join targets through DNS SRV records.

## Service registration, discovery, and health

### Multi-port service discovery (1.22.0)

Use the optional `ports` field in a service definition to register multiple ports for catalog discovery. Kubernetes Service sync also registers multi-port Services, and Consul DNS lets clients select a specific service port using its `port` field.

### External Service Monitor deployment (1.21.0)

Consul External Service Monitor (ESM) can run without a colocated Consul agent. ESM connects directly to the Consul servers over a single outbound TCP connection and no longer participates in cluster gossip.

### Session-driven health check updates (1.21.0)

A Consul session can update a health check's status directly.

### Catalog deregistration for peered objects (2026-09-hashicorp-consul-release-notes)

`Catalog.Deregister` now rejects requests with a non-default `PeerName`. Peer-imported catalog objects are removed through Consul's peering subsystem.

### Enterprise catalog health check updates (2026-10-hashicorp-consul-release-notes)

Updating an existing health check via `Catalog.Register` requires write permission on the node or service that owns the check.

## Named-port routing and upstreams

### Named-port service mesh routing (2.0.0)

In Enterprise, sidecar proxies advertise the local service's named ports with `proxy.local_service_ports`, and upstreams select one with `proxy.upstreams[].destination_port`. Applications in direct mode dial `localhost:<bind-port>`, while transparent proxy mode can dial `<port-name>.<service>.virtual.consul`, for example `grpc.payments.virtual.consul`.

### Enterprise discovery chains for named ports (2026-09-hashicorp-consul-release-notes)

When a multiport service has a `service-router`, `service-splitter`, or `service-resolver`, upstreams targeting the default port or omitting the port follow the configured discovery chain. Upstreams that select another named port connect directly to that port on the root service.

### Enterprise named ports across peers (2026-10-hashicorp-consul-release-notes)

Upstreams can select a named port on a peered multiport service with `destination_port`.

### Passive upstream health checks (2.0.0)

Enterprise upstream defaults can set `Consecutive5xx`, `ConsecutiveGatewayFailure`, and `EnforcingConsecutiveGatewayFailure` in `PassiveHealthCheck` to tune Envoy outlier detection for 5xx responses and gateway failures (502, 503, and 504).

### Proxy-local DNS listeners (2026-10-hashicorp-consul-release-notes)

The proxy serves DNS for virtual IPs on UDP `127.0.0.1:8653` for explicit, intention-allowed transparent, and peered upstreams it can reach. When the agent has DNS recursors configured, the proxy also forwards DNS queries to them via UDP `127.0.0.1:8654`.

## Federation and mesh gateways

### Central mesh configuration in WAN federation (rolling-upgrade-procedures)

Enable central service configuration on the client agents to centrally configure sidecars and mesh gateways in a WAN-federated mesh.

```hcl
enable_central_service_config = true
```

### Remote mesh gateways with DNS hostnames (2.0.0-update-2)

For non-peered targets on EKS, remote-mode mesh gateways can use the DNS hostname assigned by a Network Load Balancer.

## Mesh certificates and intention policy

### Mesh leaf rotation without draining connections (2026-10-hashicorp-consul-release-notes)

Connect sidecars and terminating gateways now receive their downstream Connect leaf certificates and CA roots over SDS. Established connections stay open during leaf rotation.

### Default intention policy on servers (2026-10-hashicorp-consul-release-notes)

The intention check CLI and API, service topology, and transparent proxy upstream discovery now honor a configured `default_intention_policy` when it differs from `acl.default_policy`. This lets the check and topology reflect the mesh policy and lets transparent proxies discover upstreams allowed by that policy.

### Enterprise intention creation in admin partitions (2026-10-hashicorp-consul-release-notes)

`consul intention create -partition team-a` creates or replaces intentions through the config-entry API. `-meta` still uses the legacy API and fails in non-default partitions, where metadata can instead be set in the entry-level `Meta` of a `service-intentions` entry via `consul config write`.
