# Networking, DNS, IPAM, and Firewalls

## Network attachments and addresses

### Multiple networks and per-network addresses on container creation
Version boundary: Added in 25.0.0

Repeat `--network` on `docker run` or `docker container create` to attach multiple networks at creation. The long form takes `mac-address` and `link-local-ip` for an individual attachment. With `frontend` and `backend` already created, run the following command.

```sh
docker run --network frontend --network name=backend,mac-address=02:42:ac:11:00:02,link-local-ip=169.254.10.20 alpine
```

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### MAC addresses on restart and upgrade
Version boundary: Changed in 26.0.0

On restart, Docker restores only explicitly configured MAC addresses. You must recreate containers created with 25.0.0 because they may have duplicate MACs, and those created with a configured MAC on 25.0.1 and started on 25.0.2 because that release assigned them generated addresses.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Shared macvlan parent interfaces
Version boundary: Changed in 27.0.1

Multiple macvlan networks can use the same parent interface.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Per-interface sysctls on network attachments
Version boundary: Added in 27.0.1

Set per-interface sysctls through the `com.docker.network.endpoint.sysctls` driver option when creating a container or connecting it to a network. Use `IFNAME` in place of the interface name. The driver option will become mandatory for per-interface sysctls in a future release.

```sh
docker run --network name=mynet,driver-opt=com.docker.network.endpoint.sysctls=net.ipv4.conf.IFNAME.log_martians=1 alpine
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Generated MAC addresses and default-bridge IPv6
Version boundary: Changed in 28.0.0

Docker now generates random MAC addresses for container interfaces on bridge and macvlan networks. On the default bridge, IPAM now assigns IPv6 addresses independently of those MAC addresses.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Default gateway priority for network attachments
Version boundary: Added in 28.0.0

The network with the highest `gw-priority` supplies the default gateway. Ties go to the network whose name sorts first lexicographically. With `docker run` or `docker container create`, use the long form of `--network`. With `docker network connect`, use `--gw-priority`. The Engine API exposes this setting per endpoint as `GwPriority`.

```sh
docker run --rm --network name=egress,gw-priority=1 --network appnet alpine ip route
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Custom container interface names
Version boundary: Added in 28.0.0

All built-in Linux network drivers accept `com.docker.network.endpoint.ifname` as an endpoint driver option. When creating a container on multiple networks, attachment order is unspecified and collisions with generated names can prevent startup. Use a distinct prefix such as `en` or a suffix high enough to avoid collisions, such as `eth100`.

```sh
docker run --rm --network name=bridge,driver-opt=com.docker.network.endpoint.ifname=en0 alpine ip link show en0
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Per-interface sysctls must use endpoint options
Version boundary: Changed in 28.0.0

Docker rejects per-interface settings such as `--sysctl net.ipv4.conf.eth0.log_martians=1` that it previously migrated to the endpoint. Set them through the `com.docker.network.endpoint.sysctls` driver option on the network attachment.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Interface names from remote network drivers
Version boundary: Added in 29.8.0

A remote network-driver plugin can set the container-side interface name with the `DstName` field in its `Join` response.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Network attachment after live restore
Version boundary: Changed in 29.9.0

A live-restored container with an implicit `host-gateway` mapping can be connected to additional networks.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Link-local address validation
Version boundary: Changed in 29.9.1

When creating a container or connecting it to a network, `--link-local-ip` must specify an address in `169.254.0.0/16` or `fe80::/10`.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Static container addresses on automatically allocated subnets
Version boundary: Changed in 29.0.4

Container creation can request a specific IP address even when the network was created without an explicit subnet. The 29.1 branch receives the same change in 29.1.3.

Source: <https://docs.docker.com/engine/release-notes/#2904>

### Default gateways on macvlan and IPvlan L2
Version boundary: Changed in 29.0.0

Docker configures a default gateway for macvlan and IPvlan L2 networks only when IPAM configuration explicitly includes `--gateway`.

Source: <https://docs.docker.com/engine/release-notes/#2900>

## Network names, subnets, and IPv6 enablement

### Implicit IPv6 enablement from a subnet
Version boundary: Changed in 25.0.0

With `--ipv6` omitted, specifying an IPv6 subnet automatically enables IPv6 on the new network.

```sh
docker network create --subnet fd00:25::/64 appnet
```

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### IPAM validation and repair of oversized IP ranges
Version boundary: Changed in 25.0.0

Docker validates IPAM configuration when creating a network. It also automatically repairs networks created before 25.0.0 whose `--ip-range` is larger than their `--subnet`.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Automatic IPv6 subnets for bridge networks
Version boundary: Changed in 27.0.1

Docker adds a Unique Local Address (ULA) prefix derived from the Engine host ID when `default-address-pools` is unset or contains no IPv6 prefix. `docker network create --ipv6 mynet` can then allocate an IPv6 subnet without an explicit `--subnet`. Explicit IPv6 entries in `default-address-pools` can now be of any size.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Default IPv6 enablement on custom bridge networks
Version boundary: Added in 27.0.1

Enable IPv6 by default on custom bridge networks through `daemon.json` or with `dockerd --default-network-opt=bridge=com.docker.network.enable_ipv6=true`.

```json
{
  "default-network-opts": {
    "bridge": {
      "com.docker.network.enable_ipv6": "true"
    }
  }
}
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### IPv6 startup workaround environment variable
Version boundary: Removed in 27.0.1

Docker ignores `DOCKER_ALLOW_IPV6_ON_IPV4_INTERFACE`. It previously let containers start when a read-only `/proc/sys/net` prevented Docker from disabling IPv6 on an interface. To explicitly allow IPv6, create the network with `--ipv6`. The release notes also list configuring the OS to disable IPv6 by default on new interfaces, mounting `/proc/sys/net` read-write, or using a kernel without IPv6 support.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Networks without IPv4 address assignment
Version boundary: Added in 28.0.0

Use `--ipv4=false` to disable IPv4 IPAM. User-defined bridges require at least one address family. Macvlan and ipvlan can disable both. IPv4 cannot be disabled on the default bridge or on Windows or Swarm networks. The API accepts `EnableIPv4` in `POST /networks/create` and reports it in `GET /networks/{id}`.

```sh
docker network create --ipv6 --ipv4=false app-v6
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### IPv6 on the default bridge without a fixed subnet
Version boundary: Changed in 28.0.0

The daemon can enable IPv6 on the default bridge using `--ipv6` or `"ipv6": true` in `daemon.json` without setting `fixed-cidr-v6`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Reserved network names
Version boundary: Changed in 29.8.0

New networks cannot be named `container` or `container:`.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Prefix lengths for automatically allocated subnets
Version boundary: Added in 29.0.0

Pass an unspecified address with a prefix length to request a subnet of that size from the default address pools. If you downgrade to a release without this support, you must delete and recreate the affected network.

```sh
docker network create --subnet 0.0.0.0/24 --subnet ::/96 app-net
```

Source: <https://docs.docker.com/engine/release-notes/#2900>

## DNS, host mappings, and loopback

### Host mappings for stack deployments
Version boundary: Added in 26.0.0

In a Compose file for `docker stack deploy`, `extra_hosts` entries accept `=` between the hostname and address and support bracketed IPv6 addresses.

```yaml
version: "3.8"
services:
  web:
    image: nginx:alpine
    extra_hosts:
      - "gateway=[2001:db8::1]"
```

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Host loopback in rootless mode
Version boundary: Added in 26.0.0

Set `DOCKERD_ROOTLESS_ROOTLESSKIT_DISABLE_HOST_LOOPBACK=false` in the rootless daemon's environment to let containers reach the host at `10.0.2.2`. The variable defaults to `true`.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### External DNS on internal networks
Version boundary: Changed in 26.0.0

Docker blocks DNS forwarding to external servers for a container connected only to an internal network, including when the host's DNS server listens on a loopback address such as `127.0.0.53`.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### IPv6 on container loopback interfaces
Version boundary: Changed in 26.0.0

Docker attempts to enable `::1` on container loopback interfaces even on IPv4-only networks, and includes IPv6 entries in `/etc/hosts` only when IPv6 is available. To disable IPv6, use the sysctl below with `docker run` or `docker create`, or set it in a Compose service's `sysctls`.

```sh
docker run --rm --sysctl net.ipv6.conf.all.disable_ipv6=1 alpine ip addr show lo
```

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Upstream IPv6 nameservers
Version boundary: Changed in 26.0.0

The embedded DNS resolver uses IPv6 nameservers from the host's `resolv.conf` as upstream resolvers and omits those nameservers from the container's `resolv.conf`.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### External DNS forwarding for Windows containers
Version boundary: Changed in 27.0.1

The internal resolver for Windows containers on Windows forwards to external DNS servers by default, allowing `nslookup` to resolve external names. You can disable forwarding through the following `daemon.json` setting, which will be removed in a future release.

```json
{
  "features": {
    "windows-dns-proxy": false
  }
}
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Host DNS namespace and fallback
Version boundary: Changed in 28.0.0

Docker reaches nameservers read from the host's `/etc/resolv.conf` through the host network namespace. If that file lists no nameservers and there are no `--dns` overrides, only the default bridge network and build containers still fall back to Google's DNS servers.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Dual-stack host-gateway entries
Version boundary: Changed in 28.0.0

When IPv6 is enabled on the default bridge, `--add-host host.docker.internal:host-gateway` adds the default bridge's IPv4 and IPv6 addresses to the container's `/etc/hosts`. To override the addresses, provide one `--host-gateway-ip` per address family or set `host-gateway-ips` in `daemon.json`.

```json
{
  "host-gateway-ips": ["192.0.2.1", "2001:db8::1111"]
}
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Windows DNS proxy feature flag
Version boundary: Removed in 28.0.0

The daemon removes the `windows-dns-proxy` feature flag that controlled external DNS forwarding for Windows containers.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Rootless host-loopback isolation with pasta
Version boundary: Changed in 29.8.0

The `pasta` network driver now enforces `--disable-host-loopback` in rootless mode.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Environment variables from legacy links
Version boundary: Deprecated in Docker Engine v28.4

Docker Engine v29.0 stops injecting legacy link environment variables by default on the default bridge. Set `DOCKER_KEEP_DEPRECATED_LEGACY_LINKS_ENV_VARS=1` in the daemon's environment to keep them until v30.0, when both the variables and the opt-in will be removed.

Source: <https://docs.docker.com/engine/deprecated/>

### Preserve container DNS file edits on restart
Version boundary: Changed in 29.1.0

Docker preserves user changes to a container's `/etc/resolv.conf` across container restarts.

Source: <https://docs.docker.com/engine/release-notes/#2910>

## Bridge firewalls, gateway modes, and published ports

### Startup validation of the userland proxy path
Version boundary: Changed in 25.0.0

The daemon validates `userland-proxy-path` at startup. An invalid configured path can now prevent the daemon from starting.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Userland proxy search directories
Version boundary: Changed in 27.0.1

When looking up a userland proxy binary by a name beginning with `docker-`, the daemon also searches `/usr/local/libexec` and `/usr/libexec`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### IPv6 firewall rules on Linux bridges
Version boundary: Changed in 27.0.1

Docker enables `ip6tables` by default on Linux bridge networks and supports it outside experimental mode. On IPv6 bridge networks that previously ran without it, only published ports are accessible from outside the bridge and outgoing connections masquerade as the host. If `ip6tables` is enabled and fails to work on the host, the daemon still starts but creation of IPv6-enabled networks fails. To restore the earlier behavior without IPv6 firewall rules, set `"ip6tables": false` in `daemon.json` or pass `--ip6tables=false` to `dockerd`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Routed gateway mode for bridge networks
Version boundary: Added in 27.0.1

With `ip6tables` enabled, `com.docker.network.bridge.gateway_mode_ipv6=routed` opens published ports by firewall rule without NAT or masquerading. Clients need a route for the container address via the host. A mapping that applies only to `routed` mode must omit the host port and can specify only `0.0.0.0` or `::` as the host address. The default mode is `nat`, and `com.docker.network.bridge.gateway_mode_ipv4` provides the same choice for IPv4. In either mode, published ports are reachable from any remote address with a route unless the host firewall imposes additional restrictions. On hosts running firewalld, Docker creates a `docker-forwarding` policy allowing forwarding from any zone to the `docker` zone.

```sh
docker network create --ipv6 -o com.docker.network.bridge.gateway_mode_ipv6=routed mynet
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Shared IPv4 and IPv6 host port allocation
Version boundary: Changed in 27.0.1

When a host port is unspecified or given as a range, Docker allocates the same host port on IPv4 and IPv6. This also applies to explicitly bound addresses, such as `-p 127.0.0.1::80 -p '[::1]::80'`. Container creation fails if no port is available on all required addresses.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Userland proxy compatibility on upgrade
Version boundary: Changed in 28.0.0

Older `docker-proxy` binaries are incompatible with the new `dockerd`. Docker also stopped using and distributing `rootlesskit-docker-proxy`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Linux kernel ipset and downgrade cleanup
Version boundary: Changed in 28.0.0

`dockerd` now requires kernel support for `ipset`. Downgrading requires cleanup of the new firewall rules before starting the older daemon. The release notes give a host reboot as the simplest cleanup.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Unprotected NAT and isolated bridge gateway modes
Version boundary: Added in 28.0.0

By default, Docker blocks direct routed access to unpublished ports from remote hosts. The bridge options `com.docker.network.bridge.gateway_mode_ipv4` and `com.docker.network.bridge.gateway_mode_ipv6` accept `nat-unprotected`, which omits per-port and per-protocol filtering and allows direct routed access to any container port. Both options also accept `isolated` on an internal network, which leaves the bridge device without an address on the host for that address family.

```sh
docker network create --internal -o com.docker.network.bridge.gateway_mode_ipv4=isolated app-private
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Port access and mapping validation in routed mode
Version boundary: Changed in 28.0.0

Published ports in `routed` mode are now reachable from other bridge networks on the same host. Docker accepts port mappings containing a host address or port it cannot use because NAT is disabled, and logs which fields are unused.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### IPv6 forwarding policy
Version boundary: Changed in 28.0.0

Docker sets the `ip6tables` `FORWARD` chain policy in the filter table to `DROP` only if Docker itself enables IPv6 forwarding. Hosts that already enable forwarding and rely on Docker to set the policy may need to configure it separately.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### SCTP checksum firewall rule
Version boundary: Changed in 28.0.0

Docker stops adding the `iptables` mangle rule for SCTP checksums. Set `DOCKER_IPTABLES_SCTP_CHECKSUM=1` in the daemon's environment to re-enable the rule. The override will be removed in a future release.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Rootless port forwarding with pesto
Version boundary: Added in 29.8.0

RootlessKit 3.1.0 adds the `pesto` port driver. It requires the `pasta` network driver and supports IPv4 only.

```sh
export DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=pesto
```

Source: <https://docs.docker.com/engine/release-notes/29/>

### Published ports and IPv6 discovery with inter-container communication disabled
Version boundary: Changed in 29.9.0

Bridge networks with inter-container communication disabled allow IPv6 Neighbor Discovery between containers. Containers on the same network can also reach published ports, including Swarm service ports published through the routing mesh.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Published ports in routed-mode listings
Version boundary: Changed in 29.9.0

`docker ps` and the Engine API's `GET /containers/json` now include published ports on networks that use routed gateway mode.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Bridge networks and firewalld zones
Version boundary: Changed in 29.9.1

If both `iptables` and `ip6tables` are disabled, Docker leaves bridge interfaces out of firewalld's `docker` zone. The daemon can also restore a bridge network on startup when its bridge is bound to another firewalld zone.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Host forwarding with the experimental nftables backend
Version boundary: Added in 29.0.0

With the experimental nftables backend, Docker leaves host IP forwarding to the administrator, and daemon startup or network creation fails if a bridge needs forwarding and forwarding is disabled. You must enable forwarding and use firewall rules to prevent unwanted forwarding between non-Docker interfaces, or set `--ip-forward=false` to skip the check, which may leave some bridge features, including port forwarding, unavailable.

```json
{ "firewall-backend": "nftables" }
```

Source: <https://docs.docker.com/engine/release-notes/#2900>

## Swarm networking and encrypted overlays

### IPv6 transport for overlay networks
Version boundary: Added in 25.0.0

Overlay networks can use IPv6 for transport between hosts.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Firewall rules for encrypted overlays
Version boundary: Changed in 25.0.0

The daemon no longer appends `ACCEPT` rules for encrypted overlay networks to the iptables `INPUT` chain. Depending on your firewall configuration, you may need a rule to permit incoming encrypted overlay traffic.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Service network driver options in stack deployments
Version boundary: Added in 27.0.1

`docker stack deploy` accepts `driver_opts` on an individual service network attachment.

```yaml
version: "3.8"
services:
  web:
    image: nginx:alpine
    networks:
      appnet:
        driver_opts:
          com.docker.network.endpoint.sysctls: "net.ipv4.conf.IFNAME.log_martians=1"
networks:
  appnet: {}
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Encrypted overlays during mixed-version upgrades
Version boundary: Changed in 29.2.1

Encrypted overlay traffic to containers on v28 and older Engines is restored, with specific peer-version exclusions. Encrypted overlay networks will no longer pass traffic to containers on v29.0.0 through v29.2.0, v28.2.2, v25.0.14, or v25.0.13.

Source: <https://docs.docker.com/engine/release-notes/#2921>

### Traffic protection on encrypted overlays
Version boundary: Changed in 29.9.0

If Docker fails to configure overlay encryption in the kernel, it no longer sends the affected traffic in cleartext. When the last container leaves an encrypted overlay on a node, Docker releases that node's IPsec security associations and policies for the network.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Swarm published ports on host IPv6 addresses
Version boundary: Changed in 29.9.0

With the userland proxy enabled, published Swarm service ports are reachable at the host's IPv6 addresses. This became possible incidentally in 29.8.0 and is tested and supported as of 29.9.0.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Swarm overlay protections after firewalld flushes rules
Version boundary: Changed in 29.9.3

Docker restores Swarm overlay encryption and spoofing protections after firewalld flushes Docker's iptables rules (CVE-2026-115538).

Source: <https://docs.docker.com/engine/release-notes/29/>

### Experimental Swarm support with nftables
Version boundary: Added in 29.10.0

Engines using the nftables firewall backend can join a Swarm. This support is experimental.

Source: <https://docs.docker.com/engine/release-notes/29/>
