# Hooks, routing, NAT, and tunnels

## Hook ordering and priorities

### Netdev hooks and ingress redirects (1.1.6-guide)

Netdev ingress runs after packet taps and `tc ingress`, and netdev egress runs before `tc egress`. A packet redirected from ingress to another device's egress reaches the netfilter egress hook only if it already passed through netfilter ingress.

### Named priority offsets (1.1.6-guide)

Base chains and ingress flowtables accept arithmetic such as `priority filter + 5`, which resolves to 5 in a flowtable and to -195 in a `bridge` chain. The other `bridge` names are `dstnat` (-300 at prerouting), `out` (100 at output), and `srcnat` (300 at postrouting).

### Named NAT priorities at local hooks (1.0.6.1)

The `input` and `output` hooks accept the named NAT priorities. For example, an output base chain can use `type nat hook output priority dstnat;`.

### Reject at prerouting (1.0.6.1)

Rules can use `reject` at the `prerouting` hook.

## Flowtable creation and device bindings

### Hook and priority required for new flowtables (1.0.6.1-update-2)

Creating a flowtable requires both a hook and a priority.

```nft
flowtable fast {
    hook ingress priority 0;
    devices = { "eth0", "eth1" };
}
```

### Device prefix wildcards (1.1.6)

A trailing `*` matches device names with the given prefix in netdev hooks. Flowtable device lists also accept wildcard members, as in `devices = { eth* };`.

```nft
table netdev ingress_filter {
    chain input_eth {
        type filter hook ingress device eth* priority 0;
    }
}
```

### Device updates on existing inet ingress chains (1.1.6)

The device bindings of an existing `inet` ingress base chain can be updated in place.

## Inspecting registered hooks

### Flowtables in hook listings (1.1.4-update-2)

`nft list hooks` can show nftables flowtable hooks when the kernel reports them.

### Netdev hook listing across devices (1.0.6.1)

`nft list hooks netdev` lists hooks for all devices when the command omits a device name.

### Kernel hook registrations (nftables-reference-manual-current)

`nft list hooks ip` includes implicitly registered kernel hooks such as conntrack, in processing order. It requires `CONFIG_NETFILTER_NETLINK_HOOK`, built in or available as the `nfnetlink_hook` module.

## FIB result types and hook requirements

### FIB interface name datatype (1.1.2)

The `oifname` result of a FIB lookup uses the `ifname` datatype for comparisons and set keys.

### Route-existence checks and big-endian behavior

**1.1.4:** The FIB result selector `check` returns `exists` or `missing`. It works in rule matches, as a map key, and in an expression assigned by a `set` statement.

```nft
fib daddr . iif check missing drop
fib daddr check vmap { missing : drop, exists : accept }
meta mark set fib daddr check . ct mark map { exists . 0x0 : 0xa, missing . 0x1 : 0xb }
```

**1.1.6:** The `check` result of a FIB lookup now reports route existence correctly on big-endian systems.

### FIB lookup hook requirements (nftables-reference-manual-current)

The `oif` and `oifname` results are available in prerouting, input, and forward. For a `type` result, adding `. iif` limits the lookup to those same hooks, while `. oif` limits it to forward, output, and postrouting. An input-chain example is `fib daddr . iif type local counter`.

## NAT mappings and address pools

### NAT maps reject a separate protocol operand (1.1.2-update-2)

A NAT statement using a map rejects a separately specified NAT protocol operand.

### Address family inference for NAT maps (1.0.6.1)

An `inet` NAT rule can infer the address family from the mapping value type. For example, with `backends` declared as `type ipv4_addr : ipv4_addr`, use `dnat to ip daddr map @backends`. Interval-valued mappings can supply a NAT range.

### Prefix-preserving NAT (nftables-reference-manual-current)

Use `snat ip prefix to` to translate between prefixes while preserving the host bits. This example maps `10.141.11.5` to `192.168.2.5` in an existing NAT postrouting chain.

```nft
add rule ip nat postrouting snat ip prefix to ip saddr map { 10.141.11.0/24 : 192.168.2.0/24 }
```

### Named maps for DNAT address and port pools (nftables-reference-manual-current)

Declare `interval` on the value side of `typeof` when a named map returns both an address range and a port range. Each range includes both endpoints.

```nft
table ip nat {
    map backends {
        typeof ip saddr : interval ip daddr . tcp dport
        flags interval
        elements = { 192.0.2.0/24 : 10.0.0.2-10.0.0.5 . 8888-8899 }
    }
    chain prerouting {
        type nat hook prerouting priority dstnat;
        ip protocol tcp dnat ip to ip saddr map @backends
    }
}
```

## Routing, forwarding, and IPsec placement

### Routing IPv4 loopback addresses (1.1.5)

The documentation now warns about `route_localnet`. Enabling this sysctl allows IPv4 loopback addresses (`127.0.0.0/8`) to be routed on non-loopback interfaces.

### Outbound IPsec matches on XFRM interfaces (nftables-reference-manual-current)

Place outbound policy matches such as `ipsec out reqid 42 counter` in postrouting when using an XFRM interface. The packet gets its IPsec metadata after the output hook in this setup.

### Bridge routing (nftables-reference-manual-current)

Use `meta broute set 1` to send matching traffic to routing from a bridge prerouting chain. For example, `ether type ip meta broute set 1` selects IPv4 frames.

### Forwarding through an explicit next hop (nftables-reference-manual-current)

In a netdev ingress or egress chain, `fwd ip to 192.0.2.1 device "eth1"` forwards through that neighbor on the named interface without a FIB lookup. This form updates the link-layer addresses and decrements TTL.

## Tunnel objects and overlay inspection

### Tunnel templates and objects (1.1.6)

Nftables can define tunnel templates for VXLAN, ERSPAN, and Geneve and use tunnel statements and expressions in rules. Tunnel objects support listing and deletion, and the JSON interface supports tunnel objects and statements.

### Tunnel address and section validation (1.1.6)

Tunnel source and destination addresses must be symbolic expressions, and the source address may be omitted. Specify each of `ip saddr` and `ip daddr` at most once and use a single tunnel section per definition.

### Overlay header expressions (1.1.6-guide)

Use `gre` for GRE fields (`flags`, `version`, `protocol`) or inner `ip` and `ip6` fields, and use `gretap`, `geneve`, or `vxlan` with `ether`, `vlan`, `ip`, `ip6`, `tcp`, or `udp` to inspect an encapsulated Ethernet frame. Match outer UDP before a Geneve or VXLAN expression, typically on destination port 6081 or 4789, respectively.

```nft
gre ip daddr 9.9.9.9 counter
gretap tcp dport 80 counter
udp dport 6081 geneve vni 42 counter
udp dport 4789 vxlan tcp dport 80 counter
```
