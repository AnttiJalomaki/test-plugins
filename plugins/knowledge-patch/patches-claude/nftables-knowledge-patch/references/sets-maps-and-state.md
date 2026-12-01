# Sets, Maps, and Stateful Data

## Declaration and type validation

### Selectors in `typeof` declarations (1.1.2)

The parser requires `typeof` to use selectors that can be serialized. JSON set and map type declarations now support `typeof` selectors as well.

### Stateful statements in set and map definitions (1.1.2)

Only stateful statements are accepted in set and map definitions. The JSON parser also enforces this for set elements.

### Interval flags must agree when merging sets or maps (1.1.2-update-2)

The evaluator rejects a merge between an interval set or map and a non-interval one. The declarations must agree on `flags interval`.

### Set and map redeclaration checks (1.1.4)

Redeclarations under the same name must agree on the container kind and declared types. For example, `set z` against an existing data map named `z` reports `Cannot merge set with existing datamap of same name`.

### Set and map element type checks (1.1.4-update-2)

`nft` checks element keys against the set or map's declared key type and map values against the map's declared value type.

## Intervals, aggregation, and lookups

### Auto-merge eligibility and timeouts

(1.1.2) `auto-merge` requires a non-concatenated interval set. In 1.1.2 it skips elements with a timeout or expiration.

(1.1.3) With `auto-merge` enabled, intervals with different timeouts can merge again.

### Concatenated set ranges during netlink overruns (1.1.3)

This release fixes incorrect ranges in sets with concatenated keys when a netlink message overruns.

### Concatenated set range aggregation preserves key types (1.1.5)

When aggregating ranges in a set with concatenated keys, nftables uses the declared key type for the resulting ranges.

### Interval element lookup and reset

(1.1.2) `get element` returns the interval containing the lookup key, including its value for a map. `reset element` also accepts a key inside an interval to reset element state.

```sh
nft 'get element x y { 1.1.1.2 }'
nft 'reset element inet filter intervalset { 1.2.3.4 }'
```

(1.1.7) `get element` now correctly resolves keys in open intervals.

## Packet-path capacity and element lifetime

### Capacity for packet-path sets (1.1.6-guide)

Declare a `size` for set updates from rules using `add` or `update`. The `dynamic` and `interval` flags are mutually exclusive, and expired elements can occupy set capacity until garbage collection reclaims them.

```nft
set recent {
    type ipv4_addr
    flags dynamic,timeout
    size 65535
    timeout 1m
    gc-interval 10s
}
```

### Timeout support for packet-path updates (nftables-reference-manual-current)

`update @recent { ip saddr }` requires timeout support on `recent`, which a declaration such as `timeout 1m` enables. Include `flags dynamic` if the update expression carries state, such as a per-element rate limit.

### Garbage collection intervals for maps (1.0.6.1)

Maps accept `gc-interval` to control how often expired entries are collected. A map with expiring entries can declare `timeout 10m; gc-interval 30s;`.

### Restore remaining element lifetime (1.1.6-guide)

When restoring a set or map with timeout support, use `expires` for the time remaining on an element and `timeout` for its configured lifetime.

```sh
nft 'add element inet filter blocked { 198.51.100.7 timeout 1h expires 12m }'
```

### Strict element creation and large batches

(1.1.6-guide) `create element` requires every supplied key to be new. For example, `nft 'create element inet filter blocked { 198.51.100.7, 198.51.100.8 }'` fails if either key is already present.

(1.1.7) `create element` works again in large netlink batches, including batches for large interval sets.

### Set flushes in batches that add elements (1.1.6-update-2)

When a batch flushes and repopulates a set, nftables skips any element update that the flush leaves empty.

## Map values, lookup keys, and element state

### Queue numbers as map values (1.1.2)

Use `queue` as the value selector in a `typeof` declaration, then pass the map lookup to the `queue` statement.

```nft
table inet t {
    map get_queue_id {
        typeof ip saddr . ip daddr . tcp dport : queue
        elements = { 127.0.0.1 . 127.0.0.1 . 22 : 1 }
    }
    chain test {
        queue flags bypass to ip saddr . ip daddr . tcp dport map @get_queue_id
    }
}
```

### Conntrack object maps (1.0.6.1)

Maps can return named `ct helper`, `ct timeout`, and `ct expectation` objects. Object maps also accept `typeof` key selectors, as in `typeof tcp dport : ct helper`, with entries such as `21 : "ftp_helper"`.

### Constants in set lookup keys (1.0.6.1)

A packet expression can be concatenated with a constant in a lookup key, including a host-endian constant. For a set `pairs` of type `mark . mark`, use `meta mark . 0x1 @pairs`.

### Variables in map expressions (1.0.6.1)

A map expression can reference a ruleset variable holding its entries.

```nft
define marks = { 22 : 0x1, 443 : 0x2 }
meta mark set tcp dport map $marks
```

### Stateful statements in anonymous verdict maps (1.0.6.1)

Elements in anonymous verdict maps can carry stateful statements such as counters. The optimizer preserves those counters.

### Quotas in sets (1.0.6.1)

Set declarations can include quota statements to maintain a quota for each element.

## Meters, conntrack objects, and limits

### Meter reuse and stable-branch behavior

(1.1.2) A meter can use an existing metered set.

(1.0.6.1) This release reverts reuse of an existing metered set. Use a meter declaration that creates its own state when targeting 1.0.6.1.

### Duration literals in conntrack timeout policies (1.0.6.1)

Conntrack timeout policies accept time units. For example, a TCP timeout object can use `policy = { established : 5m }`.

### Conntrack ports use the service datatype (1.0.6.1)

Conntrack `proto-src` and `proto-dst` fields use `inet_service`, so a rule can match a service name with `ct original proto-dst https`.

### Connection limit objects (1.1.7)

Connection limits can be defined as named stateful objects.

### Conntrack state guard for connection counts (1.1.7)

Place `ct state new` before `ct count` to evaluate the limit only on packets in the new conntrack state.

### Conntrack expectation declarations (nftables-reference-manual-current)

Declare `protocol`, `dport`, `timeout`, and `size` on a named expectation object. `l3proto` defaults to the table's family. Assign the object on the control connection with `ct expectation set`.

```nft
table ip filter {
    ct expectation related_data {
        protocol udp;
        dport 9876;
        timeout 2m;
        size 8;
    }
    chain input {
        type filter hook input priority filter;
        udp dport 9875 ct expectation set "related_data"
    }
}
```

### Conntrack event masks (nftables-reference-manual-current)

Use `ct event set new,related,destroy` to restrict the events reported for the connection via ctnetlink to those event bits.

### Zero burst for byte-rate limits (1.0.6.1)

Byte-rate limits accept an explicit zero burst, as in `limit rate 1 mbytes/second burst 0 bytes`. Ruleset listings show the default burst when it applies.
