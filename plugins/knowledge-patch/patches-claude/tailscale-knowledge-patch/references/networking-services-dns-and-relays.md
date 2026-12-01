# Networking, Services, DNS, and Relays

## Serve and Service security boundaries

### Serve Unix sockets and path handling (1.98.1)

Version 1.98.9 restricts Serve Unix socket proxy targets to `root`. Serve and Funnel stop walking non-absolute paths.


### Serve TCP forwarding to Unix sockets (2026-10-tailscale-release-notes; client v1.104.4)

Serve restricts which Unix socket backends TCP forwards can reach and revalidates each backend path on every connection to block access to privileged sockets. [TS-2026-016](https://tailscale.com/security-bulletins#ts-2026-016)


### Serve capabilities on HTTP/2 (2026-10-tailscale-release-notes; client v1.104.4)

Serve computes `Tailscale-App-Capabilities` per request so that requests to one mount cannot receive capabilities from another mount on the same HTTP/2 connection. [TS-2026-017](https://tailscale.com/security-bulletins#ts-2026-017)


### Service traffic filtering (1.98.1)

Starting in v1.98.9, nodes advertising Services reject packets from Service IPs on ports the node has not advertised.


## Services, remote backends, and virtual IPs

### Service identity, availability, and hosting with `tsnet`

(1.90.1) Services were in beta in v1.90.1. Use Services to give applications a tailnet service identity independent of the devices hosting them.

(1.94.1) Services are generally available as of January 27. Embedded `tsnet` nodes can host them.


### Remote destinations for Services (1.92.1)

A Service can forward traffic to a remote destination, so its backend can run on a different host from the device serving it.


### Service virtual IPs (1.94.1)

Clients on all platforms automatically accept Service virtual IPs even when `--accept-routes` is disabled.


## Serve, Funnel, and certificate renewal

### Funnel incoming connection checks (1.80.0)

Funnel rejects connections and displays a configuration error when the device disallows incoming connections.


### Incoming Funnel connections (1.102.2)

Client v1.102.2 restores incoming Funnel connections after a regression.


### PROXY protocol for Serve and Funnel (1.92.1)

Serve and Funnel support sending a PROXY protocol header to the backend before forwarding traffic. A backend that understands the header can read the original client's source IP address and port.


### Funnel certificate renewal (1.102.2)

Funnel domains use the TLS-ALPN-01 challenge to renew HTTPS certificates in v1.102.1 and later.


### TLS renewal on idle servers (1.102.2)

Starting in v1.102.1, servers proactively renew TLS certificates even when idle and warn when they lack a valid cached certificate.


## DNS and 4via6 destinations

### Deprecated 4via6 MagicDNS names (1.102.2)

Client v1.102.1 removes deprecated 4via6 MagicDNS name formats. Update references to those names before upgrading.


### 4via6 destination validation (changelog, 2026-12-01)

Clients reject host-scoped IPv4 destinations when processing an unmapped 4via6 address. [TS-2026-011](https://tailscale.com/security-bulletins#ts-2026-011)


### DNS forwarding with MagicDNS disabled (changelog, 2026-12-01)

When MagicDNS is disabled, unqualified hostnames are forwarded to the configured nameservers. [MagicDNS](https://tailscale.com/docs/features/magicdns)


### MagicDNS without a DNS manager (1.94.1)

MagicDNS resolves on Linux hosts using `resolv.conf` without a DNS manager.


### Tailnet-reachable DNS-over-TCP fallback (1.84.0)

On Linux, Windows, and macOS, DNS queries can fall back to TCP with upstream resolvers reachable only through the tailnet.


### DNS while using an exit node (1.90.1)

Use the nameserver settings on the admin console's DNS page to have clients use configured resolvers for all domains even while connected to an exit node.


### Dual-stack DNS through an IPv4-only exit node (1.102.2)

Client v1.102.1 fixes address selection when a userspace `tailscaled` dials a dual-stack DNS name through an IPv4-only exit node.


## Exit nodes, subnet routing, and Linux firewall behavior

### Automatic recommended exit nodes (1.86.0)

On Linux, Windows, and macOS, pass `--exit-node=auto:any` to `tailscale set` or `tailscale up` to track the recommended exit node and switch automatically as availability or network conditions change. On Windows, macOS, iOS, and tvOS, choose **Recommended** in the exit node picker for the same behavior.

```console
tailscale set --exit-node=auto:any
```


### Profile changes while using an exit node (1.84.0)

Version 1.84.0 fixes connectivity loss when creating or switching profiles while using an exit node.


### Linux stateful filtering (changelog, 2026-12-01)

Stateful filtering is off by default on Linux subnet routers and exit nodes and can be enabled with `tailscale set --stateful-filtering=true`. Site-to-site setups that forward connections into the tailnet use `--stateful-filtering=false` together with `--snat-subnet-routes=false`. [Site-to-site networking](https://tailscale.com/kb/1214/site-to-site)


### Linux reverse-path filtering (1.96.2)

Version 1.96.2 restores connectivity on Linux hosts where reverse-path filtering dropped traffic because of incorrect firewall marks.


### Linux forwarding health and reverse-path filtering (1.98.1)

The client reports misconfigured IP forwarding for subnet routers and exit nodes as a health check. It sets `src_valid_mark` alongside `connmark` firewall rules so reverse-path filtering can account for packet marks.


### Linux netfilter mode changes (1.98.1)

Starting in v1.98.3, the client applies connmark and CGNAT rules only after successfully switching netfilter modes.


## DERP and Peer Relay connectivity

### DERP certificate pinning (1.82.0)

Clients can pin self-signed certificates for DERP servers addressed by IP when publicly trusted certificates are unavailable.


### Certificate Manager for custom DERP (1.94.1)

Custom DERP servers on Linux can use Google Cloud Certificate Manager.


### DERP fallback routing (1.82.0)

When no other route information is available, the client can fall back to the DERP connection on which it received the packet. This can preserve connectivity when a server is slow or misbehaving.


### Peer Relays beta (1.90.1)

Use Peer Relays to connect tailnet clients when a direct connection is unavailable.


### Static Peer Relay endpoints (1.92.1)

Configure a Peer Relay with a fixed IP address and port using `--relay-server-static-endpoints`.

```console
tailscale set --relay-server-static-endpoints=192.0.2.10:40000
```


### Peer Relay endpoint discovery on EC2 (1.96.2)

Peer Relays advertise addresses they discover through the Amazon EC2 Instance Metadata Service.


### Reachability after login or profile switch (1.102.2)

Client v1.102.1 reports its home DERP region after login or a profile switch so peers can connect right away.


### Peer Relay connectivity after client restart (1.102.2)

Client v1.102.1 restores connectivity through Peer Relays after a client restart.


## Coordination servers and firewall allowlists

### HTTP custom coordination servers (1.80.0)

Clients can connect to custom coordination servers over HTTP with an explicit port, for example `http://coord.example.com:8080`.


### Singapore DERP address rotation (1.88.1)

The Singapore DERP servers changed IPv4 and IPv6 addresses. Update firewall rules pinned to those addresses using the DERP map.


### Static IP ranges for firewall allowlists (changelog, 2026-12-01)

For IP-based firewall rules, `login.tailscale.com`, `controlplane.tailscale.com`, and `api.tailscale.com` use `192.200.0.0/24` and `2606:B740:49::/48`. For `log.tailscale.com`, use `199.165.136.0/24` and `2606:B740:1::/48`. [Firewall ports](https://tailscale.com/kb/1082/firewall-ports)


## App connectors and presets

### App connectors (1.84.0)

App connectors are generally available for routing SaaS application traffic through the tailnet.


### App connector presets

(1.88.1) App connector presets are available for AWS services including CloudFront, EC2, and S3, as well as Salesforce Hyperforce and Microsoft 365.

(1.98.1) OCI presets cover regional compute, networking, and Object Storage, plus the global Oracle Services Network.


### App connector route updates (1.90.1)

Version 1.90.6 fixes stalled app connector route updates when routes change repeatedly in a short period. The fix is also in container image v1.90.6.


## Lossy networks and dormant connections

### Connections on lossy networks (2026-11-tailscale-release-notes)

Version 1.104.5 fixes connection stalls affecting Tailscale SSH, Serve, and `tsnet` on lossy networks. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)


### Dormant connections (2026-11-tailscale-release-notes)

Version 1.104.6 fixes a rare connectivity issue affecting dormant connections on all platforms. [Client release notes](https://tailscale.com/changelog/#2026-11-10-client)
