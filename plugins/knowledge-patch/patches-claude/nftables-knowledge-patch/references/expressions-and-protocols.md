# Expressions, Protocols, and Tunnels

## Bitwise assignments and comparisons

### Compound bitwise assignments (1.1.2)

Assignments can combine values from multiple packet expressions in bitwise operations. This requires Linux 6.13 or newer.

```nft
ct mark set ct mark & 0xffff0000 | meta mark & 0xffff
meta mark set meta mark & 0xffff0000 | meta cpu << 8 | iif
```

### Bitwise updates to header bitfields (1.1.2)

A payload assignment can apply a binary operation to a header bitfield. For example, `ip dscp set ip dscp | 0x1` sets the low DSCP bit.

### XOR requires a constant right-hand operand (1.1.5)

The evaluator rejects a nonconstant right-hand operand for `^`. For example, `meta mark set meta mark ^ 0x1` flips the low bit of the packet mark.

### Binary operation chain limit (1.0.6.1)

A single expression can chain at most 16 binary operations.

### Shift counts beyond operand width (1.0.6.1)

A shift count may exceed the bit width of its left operand.

### Masked bitmask comparisons (nftables-reference-manual-current)

`expression value / mask` tests whether the masked expression equals the given value. This rule matches when both SYN and ACK are set and both FIN and RST are clear.

```nft
tcp flags syn,ack / syn,ack,fin,rst counter
```

## Protocol guards and raw payload

### Named sets can establish protocol dependencies (1.1.2)

A named set matched against `meta l4proto` can satisfy the transport protocol dependency of a statement such as `tproxy`.

```nft
table inet test {
    set protos {
        typeof meta l4proto
        elements = { tcp, udp }
    }
    chain prerouting {
        type filter hook prerouting priority mangle; policy accept;
        meta l4proto @protos tproxy to :1088
    }
}
```

### Raw payload after the transport header (1.1.6-guide)

`@ih,offset,length` reads bits after the transport header. Supply an explicit transport protocol guard for raw payload matches and for the `th dport` shorthand.

```nft
meta l4proto udp @ih,0,8 0x80 counter
meta l4proto { tcp, udp } th dport { 53, 80 } counter
```

## Transport and header fields

### Symbolic MPTCP subtypes (1.1.2)

`tcp option mptcp subtype` accepts the symbols `mp-capable`, `mp-join`, `dss`, `add-addr`, `remove-addr`, `mp-prio`, `mp-fail`, `mp-fastclose`, and `mp-tcprst` for values 0 through 8 in that order. The selector also works in a set declaration such as `typeof tcp option mptcp subtype` with `elements = { mp-join, dss }`.

### IPv4 option address datatype (1.1.2)

Address fields in IP options use the IPv4 address datatype (`ipv4_addr`).

### IP option type matches are boolean (1.1.2-update-2)

Matching the `type` field of a named IP option is treated as a boolean presence test.

### VLAN priority updates (1.1.3)

Rules can set the VLAN priority code point (PCP) with `vlan pcp set 3`.

### SCTP chunk matching (nftables-reference-manual-current)

`sctp chunk init exists` tests for an INIT chunk. To match a field from that chunk, use a comparison such as `sctp chunk init num-inbound-streams 4 counter`.

### Raw TCP option fields (nftables-reference-manual-current)

Use `tcp option @number,offset,length` to read bits from a TCP option by number. The offset is measured from the start of the option. For example, `tcp option @254,8,8 4 counter` matches a length byte of 4 on option 254.

### Removing TCP options (nftables-reference-manual-current)

Use `reset tcp option` in a packet rule to remove an option. For example, `tcp flags syn reset tcp option sack-perm` removes SACK Permitted from packets with SYN set.

### SYNPROXY window-scale validation (1.1.7)

The native ruleset parser rejects out-of-range values for the SYNPROXY `wscale` parameter.

## Time, boolean, and cgroup expressions

### Midnight-spanning hour ranges (1.1.4)

`meta hour "21:00"-"02:00"` matches across midnight again. This range behavior regressed in 1.1.3.

### Boolean datatype on big-endian systems (1.1.6-update-2)

The boolean datatype now works correctly on big-endian systems.

### Numeric cgroup v2 IDs (1.1.7)

A `socket cgroupv2` match accepts a numeric ID, as in `socket cgroupv2 level 2 12345 counter`. On cgroup-v2-only hosts, `meta cgroup` returns zero.

## Tunnel objects and overlay headers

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

### Ingress bridge hardware address (1.1.6)

`meta ibrhwaddr` matches the ingress bridge's MAC address, as in `meta ibrhwaddr 02:00:00:00:00:01 counter`.
