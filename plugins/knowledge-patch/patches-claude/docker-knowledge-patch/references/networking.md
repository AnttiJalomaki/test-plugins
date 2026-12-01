# Networking, DNS, IPAM, and Firewalls

## Network validation, naming, and address allocation

### Unique network names and API validation (Engine/CLI 25.0.0 notes)

Network creation enforces unique names, so provisioning scripts need distinct names for the networks they create (Engine 25.0.0).
`CheckDuplicate` is deprecated because duplicate names always fail on daemons supporting API v1.44, even for requests made with an older API version. Container creation and network connect also report the full set of validation errors up front, including errors previously deferred to container start.

### Reserved network names (2026-09-docker-release-notes)

Engine 29.8.0 rejects `container` and `container:` as network names. Use different names when provisioning networks.

### IPAM validation and repair (Engine/CLI 25.0.0 notes)

Network creation validates IPAM settings, including that `--ip-range` fits within `--subnet`. The daemon automatically repairs older networks whose IP range is larger than the subnet.

### Validation of existing Swarm networks (Engine/CLI 26.0.0 notes)

Existing Swarm networks are exempt from the newer network validation rules.

### IPv6 enablement from a subnet (Engine/CLI 25.0.0 notes)

Specifying an IPv6 `--subnet` on network creation automatically enables IPv6 for that network.

### Automatic IPv6 subnets (Engine/CLI 27.0.1 notes)

`docker network create --ipv6` can allocate a subnet from an automatically added, host-derived Unique Local Address (ULA) pool when neither the command nor `default-address-pools` supplies an IPv6 prefix. Manually configured IPv6 pools can now use any size.

### IPv6-only networks (Engine/CLI 28.0.0 notes)

Create a user-defined IPv6-only bridge with `docker network create --ipv6 --ipv4=false v6net`. API v1.48 accepts `EnableIPv4: false` on network creation and reports `EnableIPv4` on inspection. A user-defined bridge needs at least one address family, and the default bridge, Windows networks, and Swarm networks require IPv4. `macvlan` and `ipvlan` can disable address assignment for both families.

### IPv6 addressing on the default bridge (Engine/CLI 28.0.0 notes)

The daemon can enable IPv6 on its default bridge with `{"ipv6":true}` and no `fixed-cidr-v6`. Default-bridge IPv6 addresses are assigned by IPAM, and IPAM now supports prefixes shorter than `/64`. Automatically assigned MAC addresses on bridge and macvlan interfaces are random.

### IPv6 by default on custom bridges (Engine/CLI 27.0.1 notes)

To enable IPv6 on new custom bridge networks, pass `dockerd --default-network-opt=bridge=com.docker.network.enable_ipv6=true` or set `{"default-network-opts":{"bridge":{"com.docker.network.enable_ipv6":"true"}}}` in `daemon.json`.

### IPv6 bridge link-local addresses (Engine/CLI 27.0.1 notes)

IPv6-enabled bridges keep the kernel-assigned link-local address in place of `fe80::1`.

### Gateway IP reservations (Engine/CLI 28.0.0 notes)

The daemon skips automatic gateway IP reservation for internal bridges using `com.docker.network.bridge.inhibit_ipv4`, parentless macvlan or ipvlan networks, and L3 ipvlan networks. A custom network driver can advertise `GwAllocChecker` and respond to `GwAllocCheckerRequest` to decline a gateway allocation for its network.

### Explicit gateways for macvlan and IPvlan L2

Engine 29.0 requires an explicit `--gateway` in the network's IPAM configuration to install a default gateway on macvlan and IPvlan L2 attachments.

### Prefix sizes from the default address pools

In Engine 29.0, use an unspecified address with a prefix length to let IPAM choose the network address at that size, for example `docker network create --subnet 0.0.0.0/24 app-net` (or `--ipv6 --subnet ::/96` for IPv6). A downgrade to an Engine without this feature requires recreating networks created this way.

### Static addresses on automatically allocated subnets

Engine 29.0.4 and 29.1.3 allow `docker run --ip` on a network whose subnet was selected automatically. Choose the address from the subnet reported by `docker network inspect NETWORK`.

### Link-local address validation (2026-10-docker-release-notes)

Engine 29.9.1 rejects invalid `--link-local-ip` values during container creation or network connection. Use an address from `169.254.0.0/16` for IPv4 or `fe80::/10` for IPv6.

## Attachments, addresses, interfaces, and default gateways

### Multiple network attachments with per-network addresses (Engine/CLI 25.0.0 notes)

Repeat `--network` on `docker run` or `docker container create`. The long form accepts `mac-address` and `link-local-ip` for a specific attachment. This example uses existing `frontend` and `backend` networks.

```sh
docker run --network name=frontend,mac-address=02:42:ac:11:00:42,link-local-ip=169.254.100.10 --network backend alpine true
```

### MAC addresses across container restarts (Engine/CLI 26.0.0 notes)

On restart, the daemon can regenerate automatically assigned MAC addresses and preserves explicitly configured addresses. Recreate containers made with 25.0.0 because they may have duplicate MAC addresses, and recreate containers made with 25.0.0 or 25.0.1 whose custom MAC addresses were replaced when started under 25.0.2.

### Container default gateway priority (Engine/CLI 28.0.0 notes)

The highest-priority endpoint supplies the default gateway, with ties broken by lexicographic network name. Use `--network name=uplink,gw-priority=1` on `docker run` or `docker container create`, or `--gw-priority 1` on `docker network connect`. API clients set `GwPriority` in the endpoint settings.

### Interface names on network attachments (Engine/CLI 28.0.0 notes)

With a built-in Linux driver, `docker network connect --driver-opt=com.docker.network.endpoint.ifname=lan0 backend app` names the attachment interface `lan0`. Choose a name outside the automatic `ethN` sequence to avoid collisions when attaching several networks.

### Interface naming by remote network drivers (2026-09-docker-release-notes)

On Engine 29.8.0, remote network-driver plugins can set the container-side interface name through `DstName` in the `Join` response.

### Per-interface sysctls on network attachments (Engine/CLI 27.0.1 notes)

Set interface-specific sysctls when creating a container or connecting it to a network with the `com.docker.network.endpoint.sysctls` driver option. Use `IFNAME` for the interface name so the daemon can substitute the assigned name, and migrate per-interface settings from `--sysctl` before a future release rejects them.

```sh
docker run --network name=mynet,driver-opt=com.docker.network.endpoint.sysctls=net.ipv4.conf.IFNAME.log_martians=1 alpine true
```

In Engine 28.0.0, a container on a custom network rejects `--sysctl net.ipv4.conf.eth0.log_martians=1`. Set the sysctl on the attachment with `com.docker.network.endpoint.sysctls`.

### Shared macvlan parent interfaces (Engine/CLI 27.0.1 notes)

Multiple macvlan networks can use the same parent interface.

### Driver options on stack network attachments (Engine/CLI 27.0.1 notes)

`docker stack deploy` accepts `driver_opts` under a service's individual network attachment.

```yaml
services:
  app:
    image: alpine
    networks:
      appnet:
        driver_opts:
          com.docker.network.endpoint.sysctls: net.ipv4.conf.IFNAME.log_martians=1
networks:
  appnet:
    driver: overlay
```

### Dual-stack `host-gateway` (Engine/CLI 28.0.0 notes)

`--add-host host.example:host-gateway` adds IPv4 and IPv6 entries when the default bridge has both addresses. Override them by passing `--host-gateway-ip` once per family or setting `{"host-gateway-ips":["192.0.2.1","2001:db8::1111"]}` in `daemon.json`.

### Host mappings in stack deployments (Engine/CLI 26.0.0 notes)

In files passed to `docker stack deploy`, `extra_hosts` accepts `=` between the hostname and address and accepts bracketed IPv6 addresses.

```yaml
services:
  app:
    image: alpine
    extra_hosts:
      - "gateway=[2001:db8::1]"
```

## Bridge gateway modes and port reachability

### Bridge port access (Engine/CLI 28.0.0 notes)

Bridge firewall rules now block direct routed access to unpublished ports even with a `FORWARD` policy of `ACCEPT`. The host itself can still reach them by container IP. Neighboring hosts can no longer reach port mappings on the host’s loopback addresses. Published ports on a `routed` bridge are now directly reachable from other bridges on the same host. Set `com.docker.network.bridge.gateway_mode_ipv4` or its `ipv6` counterpart to `nat-unprotected` if the network deliberately needs direct routed access to unpublished ports.

### Routed bridge gateway modes (Engine/CLI 27.0.1 notes)

With IPv6 firewalling enabled, `routed` opens published container ports for direct access over a route to the container subnet and skips NAT and masquerading. For a mapping that applies only to `routed`, use `0.0.0.0` or `::` to select the address family and omit the host port.

```sh
docker network create --ipv6 -o com.docker.network.bridge.gateway_mode_ipv6=routed v6net
```

The equivalent IPv4 option is `com.docker.network.bridge.gateway_mode_ipv4`.

### Published ports through a secondary routed network

In Engine 29.0, a published port on an attachment in `routed` gateway mode remains reachable through that attachment even if another network supplies the container's default gateway.

### Isolated internal bridges (Engine/CLI 28.0.0 notes)

`docker network create --internal -o com.docker.network.bridge.gateway_mode_ipv4=isolated app-internal` creates a bridge without a host-side IPv4 address. Containers lose access to host services through that bridge address.

### Host access to internal bridge networks (Engine/CLI 26.0.0 notes)

IP connectivity between the host and containers on an internal bridge network is restored.

### Reachability between bridge networks

Engine 29.0 removes the `DOCKER-ISOLATION-STAGE-1` and `DOCKER-ISOLATION-STAGE-2` iptables chains. Containers can reach other bridges' host-published ports with the userland proxy disabled and can reach container addresses on other bridges that use `nat-unprotected`.

### Published ports with inter-container communication disabled (2026-10-docker-release-notes)

In Engine 29.9.0, containers on a bridge with inter-container communication disabled can use IPv6 Neighbor Discovery and reach published ports from the same network. This includes Swarm ports published through the routing mesh.

### Routed ports in container listings (2026-10-docker-release-notes)

Engine 29.9.0 shows published ports for networks in `routed` gateway mode in both `docker ps` and `GET /containers/json`.

### Shared IPv4 and IPv6 host ports (Engine/CLI 27.0.1 notes)

Publishing a port with an ephemeral host port or a host port range allocates the same host port on IPv4 and IPv6, including bindings to specific addresses. Container creation fails if no port is available on every requested address.

### Managed bridges and default address pools (2026-11-docker-release-notes)

Engine 29.10.0 preserves `docker0` on daemon restart when a user-managed bridge and `default-address-pools` are both configured.

## iptables, nftables, firewalld, and forwarding

### IPv6 firewalling by default (Engine/CLI 27.0.1 notes)

Linux bridge networks enable `ip6tables` by default without requiring experimental mode, restricting outside access to published ports and masquerading outbound traffic in the default `nat` mode. Set `"ip6tables": false` in `daemon.json` or pass `dockerd --ip6tables=false` to opt out. If the enabled firewall cannot function on the host, the daemon starts but IPv6 network creation fails.

### Bridge firewall requirements and downgrades (Engine/CLI 28.0.0 notes)

The Linux kernel must support `ipset`. Before starting an older daemon after a downgrade, reboot to clear the runtime firewall rules or remove the v28 forwarding rules below. To restore direct access to unpublished ports on a host that previously used a `FORWARD` policy of `ACCEPT`, also remove the corresponding per-bridge `DROP` rules in the `DOCKER` chain.

```sh
iptables -D FORWARD -m set --match-set docker-ext-bridges-v4 dst -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
ip6tables -D FORWARD -m set --match-set docker-ext-bridges-v6 dst -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -D FORWARD -m set --match-set docker-ext-bridges-v4 dst -j DOCKER
ip6tables -D FORWARD -m set --match-set docker-ext-bridges-v6 dst -j DOCKER
```

### IPv6 forwarding policy (Engine/CLI 28.0.0 notes)

The daemon sets the IPv6 filter `FORWARD` policy to `DROP` only when it enables IPv6 forwarding itself. Hosts that enable forwarding separately must set any required default forwarding policy in the host firewall.

### Firewalld bridge forwarding (Engine/CLI 27.0.1 notes)

On hosts running firewalld, the daemon creates the `docker-forwarding` policy, which allows forwarding from any zone to the `docker` zone.

### Bridge zones in firewalld (2026-10-docker-release-notes)

Engine 29.9.1 skips adding bridge interfaces to firewalld's `docker` zone when both `iptables` and `ip6tables` are disabled. The daemon can also restore bridges assigned to other firewalld zones at startup.

### iptables rules across firewalld service changes (2026-11-docker-release-notes)

Engine 29.10.0 restores its iptables rules when firewalld stops or when firewalld starts after the Docker daemon.

### IP forwarding with the nftables backend

Engine 29.0 adds the experimental daemon setting `{"firewall-backend":"nftables"}`. Enable IP forwarding on the host for bridges that need it, and enforce the desired forwarding policy in the host firewall. `--ip-forward=false` skips the daemon's check, which can leave bridge port forwarding unavailable.

### Experimental Swarm support with nftables (2026-11-docker-release-notes)

Engines using the nftables firewall backend can join a Swarm starting with 29.10.0. This support is experimental.

### Multiple host port bindings with nftables (2026-11-docker-release-notes)

With the nftables backend and `userland-proxy` disabled, Engine 29.10.0 supports publishing one container port on multiple host ports, for example `-p 8080:80 -p 8081:80`.

### iptables cleanup when switching to nftables (2026-11-docker-release-notes)

Engine 29.10.0 cleans up residual iptables rules and the empty `DOCKER` chain when switching to nftables after a release older than 28.0.1 used iptables.

### Firewall marks for bridge traffic

Set `--bridge-accept-fwmark=1` on the Engine 29.0 daemon to accept bridge packets carrying mark 1. This overrides the daemon's drop rules for both iptables and nftables.

### SCTP checksum rule and retired workaround (Engine/CLI 28.0.0 notes)

Engine 28.0.0 stops adding the SCTP checksum mangle rule. In that release, set `DOCKER_IPTABLES_SCTP_CHECKSUM=1` in the daemon environment if an existing setup still depends on the rule.

Engine 29.0 removes the iptables mangle rule for SCTP checksum completion. Setting `DOCKER_IPTABLES_SCTP_CHECKSUM=1` no longer adds it.

## DNS, loopback, and resolver files

### DNS isolation on internal networks (Engine/CLI 26.0.0 notes)

The embedded resolver keeps DNS queries from containers attached only to internal networks off external DNS servers, including when the host uses a local DNS stub.

### IPv6 DNS upstreams (Engine/CLI 26.0.0 notes)

The embedded DNS resolver uses IPv6 nameservers from the host's `resolv.conf` as upstreams. Those addresses are omitted from the container's `resolv.conf`.

### DNS upstreams on Linux (Engine/CLI 28.0.0 notes)

The embedded resolver contacts nameservers from the host’s `/etc/resolv.conf` through the host network namespace. If that file has no nameservers and there is no `--dns` override, only the default bridge network and build containers use the built-in public DNS fallback.

### DNS on user-defined networks without host nameservers (2026-11-docker-release-notes)

Engine 29.10.0 restores DNS resolution on user-defined networks when the host's `/etc/resolv.conf` is missing or contains no valid nameservers.

### Resolver edits survive container restarts

From Engine 29.1.0, the daemon preserves user edits to the container's `/etc/resolv.conf` across restarts.

### IPv6 on container loopback (Engine/CLI 26.0.0 notes)

The daemon attempts to enable `::1` on container loopback even on IPv4-only networks and omits IPv6 entries from `/etc/hosts` if IPv6 is unavailable. Set this sysctl to disable IPv6 explicitly.

```sh
docker run --rm --sysctl net.ipv6.conf.all.disable_ipv6=1 alpine cat /etc/hosts
```

### DNS names on Windows' default NAT network (Engine/CLI 26.0.0 notes)

Containers on the default Windows `nat` network have DNS names again.

### Windows DNS forwarding and retired toggle (Engine/CLI 27.0.1 notes)

In Engine 27.0.1, the embedded resolver for Windows containers forwards external DNS requests by default, including queries from `nslookup`. That release allows temporarily disabling forwarding with `{"features":{"windows-dns-proxy":false}}` in `daemon.json`.

Remove the retired `windows-dns-proxy` feature flag from Windows daemon configuration when upgrading to Engine 28.0.0.

## Swarm overlays and service port publishing

### IPv6 transport for overlay networks (Engine/CLI 25.0.0 notes)

Swarm overlay networks can carry traffic between hosts over IPv6.

### Firewall rules for encrypted overlay networks (Engine/CLI 25.0.0 notes)

The daemon no longer appends `ACCEPT` rules to the `INPUT` iptables chain for encrypted overlay networks. If the host firewall blocks incoming encrypted overlay traffic, add an explicit rule permitting it.

### Encrypted overlays during mixed-version upgrades

When upgrading to 29.2.1, account for encrypted overlay traffic failing to reach containers on peers running 29.0.0 through 29.2.0, 28.2.2, 25.0.13, or 25.0.14.

### Encrypted overlay traffic and IPsec cleanup (2026-10-docker-release-notes)

Engine 29.9.0 prevents encrypted-overlay traffic from being sent in cleartext when kernel encryption setup fails. A node also releases the overlay's IPsec state when its last container leaves the network.

### Overlay MTU on IPv6 Swarm data paths (2026-11-docker-release-notes)

Engine 29.10.0 reduces the overlay network interface MTU by 20 bytes when the Swarm data path uses IPv6.

### Swarm port publishing on host IPv6 addresses (2026-10-docker-release-notes)

Engine 29.9.0 supports reaching published Swarm service ports at the host's IPv6 addresses when `userland-proxy` is enabled.

## Rootless networking and userland proxy configuration

### Rootless access to host loopback (Engine/CLI 26.0.0 notes)

Set this variable in the rootless daemon's startup environment to let containers reach host loopback at `10.0.2.2`. The variable defaults to `true`, which disables host loopback access.

```sh
export DOCKERD_ROOTLESS_ROOTLESSKIT_DISABLE_HOST_LOOPBACK=false
```

### Rootless network fallback

In Engine 29.0, `dockerd-rootless.sh` tries `pasta` from the passt package when `slirp4netns` is unavailable.

### Rootless IPv4 port forwarding with pesto (2026-09-docker-release-notes)

Engine 29.8.0 supports RootlessKit's `pesto` port driver with the `pasta` network driver. It supports IPv4 only. Set this in the rootless daemon's startup environment.

```sh
export DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=pesto
```

### Rootless host-loopback isolation with pasta (2026-09-docker-release-notes)

Engine 29.8.0 enforces RootlessKit's `--disable-host-loopback` when using the `pasta` network driver.

### Retired IPv6 compatibility variable (Engine/CLI 27.0.1 notes)

`DOCKER_ALLOW_IPV6_ON_IPV4_INTERFACE` no longer takes effect. If a read-only `/proc/sys/net` prevents the daemon from disabling IPv6 on an interface, create the network with `--ipv6` to enable it explicitly.

### Userland proxy validation at startup (Engine/CLI 25.0.0 notes)

The daemon validates `userland-proxy-path` during startup. An invalid path can prevent the daemon from starting before any container publishes a port.

### Userland proxy discovery (Engine/CLI 27.0.1 notes)

The daemon also searches `/usr/local/libexec` and `/usr/libexec` when resolving a `docker-` prefixed userland proxy binary by name.

### Userland proxy compatibility (Engine/CLI 28.0.0 notes)

Use the `docker-proxy` binary shipped with the upgraded daemon when configuring a custom proxy path. The `rootlesskit-docker-proxy` executable is no longer used or shipped.
