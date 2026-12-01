# Networking, Routing, and Services

## Services, Serve, and Funnel

### Service identities, hosting, and availability

Services were in beta (1.90.1), giving applications a tailnet service identity independent of the devices hosting them. Services are generally available as of January 27 (1.94.1); embedded `tsnet` nodes can host them.

### Service virtual IPs (1.94.1)

Clients on all platforms automatically accept Service virtual IPs even when `--accept-routes` is disabled.

### Remote destinations for Services (1.92.1)

A Service can forward traffic to a remote destination, so its backend can run on a different host from the device serving it.

### Service traffic filtering (1.98.1)

Starting in v1.98.9, nodes advertising Services reject packets from Service IPs on ports the node has not advertised.

### PROXY protocol for Serve and Funnel (1.92.1)

Serve and Funnel support sending a PROXY protocol header to the backend before forwarding traffic. A backend that understands the header can read the original client's source IP address and port.

### Funnel incoming connection checks (1.80.0)

Funnel rejects connections and displays a configuration error when the device disallows incoming connections.

### Incoming Funnel connections (1.102.2)

Client v1.102.2 restores incoming Funnel connections after a regression.

### Funnel certificate renewal (1.102.2)

Funnel domains use the TLS-ALPN-01 challenge to renew HTTPS certificates in v1.102.1 and later.

### TLS renewal on idle servers (1.102.2)

Starting in v1.102.1, servers proactively renew TLS certificates even when idle and warn when they lack a valid cached certificate.

### Serve Unix sockets and path handling (1.98.1)

Version 1.98.9 restricts Serve Unix socket proxy targets to `root`. Serve and Funnel stop walking non-absolute paths.

### Serve TCP forwarding to Unix sockets (2026-10-tailscale-release-notes)

Serve restricts which Unix socket backends TCP forwards can reach and revalidates each backend path on every connection to block access to privileged sockets. [TS-2026-016](https://tailscale.com/security-bulletins#ts-2026-016)

### Serve capabilities on HTTP/2 (2026-10-tailscale-release-notes)

Serve computes `Tailscale-App-Capabilities` per request so that requests to one mount cannot receive capabilities from another mount on the same HTTP/2 connection. [TS-2026-017](https://tailscale.com/security-bulletins#ts-2026-017)

## Tailscale SSH compatibility and security

### Tailscale SSH by IP address (1.88.1)

With MagicDNS disabled, you can connect to a Tailscale SSH server using its tailnet IP address.

### Publickey-first Tailscale SSH clients (1.80.0)

On Linux, macOS, and FreeBSD, v1.80.2 restores support for SSH clients that skip the `none` authentication method and start with `publickey`.

### Peer owner names and Tailscale SSH (1.80.0)

Version 1.80.2 restores peer owner display names in cases where they went missing. Missing names in `tailscale status` could also prevent incoming Tailscale SSH connections from being accepted.

### Tailscale SSH account names and socket forwarding (1.98.1)

Version 1.98.9 rejects UIDs, numeric-only usernames, and usernames beginning with a dash for Tailscale SSH. Unix socket forwarding respects symlink permissions.

### Tailscale SSH security updates (1.102.2)

Version 1.102.1 fixes TS-2026-010 by passing Tailscale SSH environment variables to child processes through inherited file descriptors. Version 1.98.10 extends the account-name validation fixes for TS-2026-006 to additional cases.

### Tailscale SSH Unix socket forwarding permissions (2026-10-tailscale-release-notes)

Local and remote Unix socket forwards run with the authenticated user's permissions. The user must have permission to access the target socket. [TS-2026-014](https://tailscale.com/security-bulletins#ts-2026-014)

### Tailscale SSH session memory (2026-10-tailscale-release-notes)

Tailscale SSH bounds session memory usage and releases that memory when the peer disconnects, preventing session activity from exhausting `tailscaled` memory. [TS-2026-015](https://tailscale.com/security-bulletins#ts-2026-015)

### Tailscale SSH check mode approval expiry (2026-11-tailscale-release-notes)

Starting in v1.104.5, established Tailscale SSH sessions stay connected when a check mode approval expires. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)

### Tailscale SSH restarts and background tasks (2026-11-tailscale-release-notes)

Version 1.104.5 fixes an issue that could hang Tailscale SSH restarts or terminate background tasks. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)

## DNS resolution and 4via6

### Deprecated 4via6 MagicDNS names (1.102.2)

Client v1.102.1 removes deprecated 4via6 MagicDNS name formats. Update references to those names before upgrading.

### 4via6 destination validation (changelog, 2026-12-01)

Clients reject host-scoped IPv4 destinations when processing an unmapped 4via6 address. [TS-2026-011](https://tailscale.com/security-bulletins#ts-2026-011)

### DNS forwarding with MagicDNS disabled (changelog, 2026-12-01)

When MagicDNS is disabled, unqualified hostnames are forwarded to the configured nameservers. [MagicDNS](https://tailscale.com/docs/features/magicdns)

### DNS while using an exit node (1.90.1)

Use the nameserver settings on the admin console's DNS page to have clients use configured resolvers for all domains even while connected to an exit node.

### Tailnet-reachable DNS-over-TCP fallback (1.84.0)

On Linux, Windows, and macOS, DNS queries can fall back to TCP with upstream resolvers reachable only through the tailnet.

### MagicDNS without a DNS manager (1.94.1)

MagicDNS resolves on Linux hosts using `resolv.conf` without a DNS manager.

### Dual-stack DNS through an IPv4-only exit node (1.102.2)

Client v1.102.1 fixes address selection when a userspace `tailscaled` dials a dual-stack DNS name through an IPv4-only exit node.

### MagicDNS after waking on macOS and iOS (1.82.0)

Version 1.82.0 fixes intermittent failures to configure MagicDNS after waking from sleep on macOS and iOS.

### macOS loopback DNS servers (1.82.0)

Version 1.82.5 restores reachability to upstream DNS servers with loopback IP addresses on macOS.

### DNS after switching networks on macOS (1.84.0)

Version 1.84.1 fixes DNS interruptions when the macOS client switches networks.

### MagicDNS resolver selection on macOS (2026-11-tailscale-release-notes)

Version 1.104.6 fixes MagicDNS incorrectly selecting a suffix-scoped resolver during network transitions on macOS. [Client release notes](https://tailscale.com/changelog/#2026-11-10-client)

### macOS DNS cache control (1.80.0)

Use **Debug > Flush DNS Cache** in the macOS client to flush the DNS cache.

### Windows DNS compatibility (1.96.2)

On Windows, v1.96.3 fixes DNS resolution failures caused by malformed Name Resolution Policy Table (NRPT) rules.

### Stable release and Linux MagicDNS withdrawal (1.98.1)

Version 1.98.0 was a release candidate for testing. The Linux v1.98.1 release was withdrawn over a MagicDNS regression, and v1.98.2 restores tailnet hostname resolution after a network change. Windows clients were unaffected by the regression.

## Exit nodes, subnet routers, and app connectors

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

### App connectors (1.84.0)

App connectors are generally available for routing SaaS application traffic through the tailnet.

### App connector presets

(1.88.1) App connector presets are available for AWS services including CloudFront, EC2, and S3, as well as Salesforce Hyperforce and Microsoft 365.

(1.98.1) OCI presets cover regional compute, networking, and Object Storage, plus the global Oracle Services Network.

### App connector route updates (1.90.1)

Version 1.90.6 fixes stalled app connector route updates when routes change repeatedly in a short period. The fix is also in container image v1.90.6.

## Coordination, DERP, Peer Relays, and firewalls

### HTTP custom coordination servers (1.80.0)

Clients can connect to custom coordination servers over HTTP with an explicit port, for example `http://coord.example.com:8080`.

### Static IP ranges for firewall allowlists (changelog, 2026-12-01)

For IP-based firewall rules, `login.tailscale.com`, `controlplane.tailscale.com`, and `api.tailscale.com` use `192.200.0.0/24` and `2606:B740:49::/48`. For `log.tailscale.com`, use `199.165.136.0/24` and `2606:B740:1::/48`. [Firewall ports](https://tailscale.com/kb/1082/firewall-ports)

### Singapore DERP address rotation (1.88.1)

The Singapore DERP servers changed IPv4 and IPv6 addresses. Update firewall rules pinned to those addresses using the DERP map.

### DERP certificate pinning (1.82.0)

Clients can pin self-signed certificates for DERP servers addressed by IP when publicly trusted certificates are unavailable.

### Certificate Manager for custom DERP (1.94.1)

Custom DERP servers on Linux can use Google Cloud Certificate Manager.

### DERP fallback routing (1.82.0)

When no other route information is available, the client can fall back to the DERP connection on which it received the packet. This can preserve connectivity when a server is slow or misbehaving.

### Reachability after login or profile switch (1.102.2)

Client v1.102.1 reports its home DERP region after login or a profile switch so peers can connect right away.

### Peer Relays beta (1.90.1)

Use Peer Relays to connect tailnet clients when a direct connection is unavailable.

### Static Peer Relay endpoints (1.92.1)

Configure a Peer Relay with a fixed IP address and port using `--relay-server-static-endpoints`.

```console
tailscale set --relay-server-static-endpoints=192.0.2.10:40000
```

### Peer Relay endpoint discovery on EC2 (1.96.2)

Peer Relays advertise addresses they discover through the Amazon EC2 Instance Metadata Service.

### Peer Relay connectivity after client restart (1.102.2)

Client v1.102.1 restores connectivity through Peer Relays after a client restart.

## Connection reliability

### Release candidates and wake-from-sleep connectivity (1.98.1)

Versions 1.98.6 and 1.98.7 were release candidates for testing. Version 1.98.8 fixes connectivity disruptions when the operating system wakes from sleep.

### Connections on lossy networks (2026-11-tailscale-release-notes)

Version 1.104.5 fixes connection stalls affecting Tailscale SSH, Serve, and `tsnet` on lossy networks. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)

### Dormant connections (2026-11-tailscale-release-notes)

Version 1.104.6 fixes a rare connectivity issue affecting dormant connections on all platforms. [Client release notes](https://tailscale.com/changelog/#2026-11-10-client)
