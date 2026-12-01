# JSON, Monitoring, and Embedding

## JSON shapes and expressions

### Single flags and array-valued fields

(1.1.4) For sets, FIB expressions, and SYNPROXY, JSON output emits a single flag as a string and multiple flags as an array. A set with only the `interval` flag now has `"flags": "interval"`.

(1.1.5) Array-valued fields retain their array shape when they contain one item. For example, an interval-only flag list can appear as `"flags": ["interval"]`.

### JSON concatenation arity (1.1.2)

A JSON `concat` expression must contain at least two expressions.

### Multiple operands in JSON binary expressions (1.0.6.1)

JSON bitwise expressions can supply more than two operands, for example `{"|":[{"meta":{"key":"mark"}},1,2]}`.

### Zero offsets in JSON raw payload expressions (1.0.6.1-update-2)

A JSON raw payload expression accepts `"offset": 0` again, so it can read from the start of the selected header.

```json
{"payload":{"base":"nh","offset":0,"len":8}}
```

### Relational FIB expressions serialize to JSON (1.1.5)

`nft -j` again serializes comparisons that use a FIB lookup.

### JSON interface-name validation (1.1.4-update-2)

The JSON parser rejects overlong interface names and handles empty interface names without an assertion failure.

## JSON containers and stateful objects

### Concatenated map values in JSON (1.0.6.1)

JSON maps support concatenated values. Use an array of datatypes in the value declaration, for example `"map": ["ipv4_addr", "inet_service"]`.

### Dynamic set flag in JSON (1.0.6.1)

A JSON set declaration can specify `"flags": ["dynamic"]` for a set that rules update on the packet path.

### Set auto-merge in JSON (1.0.6.1)

Use `"auto-merge": true` in a JSON set declaration to enable automatic interval merging for an eligible set.

### Table and chain comments in JSON (1.0.6.1)

JSON table and chain declarations accept a `comment` string, for example `"comment": "Public ingress"`.

### SYNPROXY objects in JSON (1.0.6.1)

JSON supports named `synproxy` objects with `mss` and `wscale` attributes.

### Omitted meter size in JSON (1.0.6.1)

A JSON meter with no `size` property defaults to a size of zero.

### Multiple statements on JSON set elements (1.1.7)

A single set element can carry multiple stateful statements in JSON.

### Set and map counts in JSON listings (1.1.7)

JSON listings now report the current element count for sets and maps.

## JSON rule placement and flowtables

### JSON rule positioning by handle (1.1.7)

In a JSON rule command, `handle` can identify the existing rule used as the insertion point. `insert` places the new rule before that handle and `add` places it after. This command inserts a counter rule before handle 42 in an existing chain.

```json
{"nftables":[{"insert":{"rule":{"family":"inet","table":"filter","chain":"input","handle":42,"expr":[{"counter":null}]}}}]}
```

### Flowtable priority in JSON input (1.0.6.1-update-2)

The JSON parser honors the `prio` value when loading a flowtable declaration.

### Optional flowtable hook data in JSON (1.1.4)

A flowtable's JSON output omits the hook specification when the flowtable has none.

## Monitoring and tracing

### Conntrack data in trace output (1.1.4)

`nft monitor trace` can emit a `conntrack:` line with the connection direction, state, ID, and any reported status flags. The conntrack ID lets you correlate the connection across hooks.

```text
trace id 32 t INPUT conntrack: ct direction original ct state new ct status dnat-done ct id 2641368242
```

### Flowtable additions, deletions, and updates

(1.1.2) `nft monitor` reports flowtable additions and deletions.

(1.1.4-update-2) `nft monitor` correctly displays updates to existing flowtables.

### Object deletions in JSON monitor output (1.1.6)

`nft -j monitor` identifies object deletions as delete events.

### Monitoring concatenated set ranges (1.0.6.1)

`nft monitor` can display element events for ranges in sets with concatenated keys.

## Text listing fidelity

### Protocol guards in rule listings (1.1.2)

Listings retain needed `meta nfproto` guards for conntrack matches and `meta l4proto` guards for raw transport matches, as in `meta l4proto 91 @th,0,16 0x0 accept`.

### Multiword set element formatting

(1.1.2) Listings keep each multiword element on its own line, including map entries and elements with timeouts, comments, or state such as counters, quotas, and limits.

(1.0.6.1-update-2) The stable branch reverts the dedicated-line formatting for set elements with multiword descriptions, so an element with a description can share a line with other entries.

### Set element counts in listings (1.1.4)

Set listings show the current element count in a `# count N` comment. For example, `size 65535 # count 1` shows a set with one element and a configured size of 65535.

### Value types in interval map listings (1.0.6.1-update-2)

Listings preserve the declared value datatype of interval-valued maps defined with `typeof`.

### Quoted hook device names (1.1.4)

Listings and monitor output quote device names in base chain and flowtable declarations, for example `devices = { "eth0", "lo" }`.

### Zero durations in listings (1.0.6.1)

A time value of zero is printed as `0s`.

### Fragment offset formatting (1.0.6.1)

Listings print the IPv4 `ip frag-off` field in hexadecimal.

### Comments on xtables compatibility matches (1.1.7)

Rule listings show the comment text carried by an xtables compatibility comment match.

## Embedding and netlink processing

### Removed libnftables symbol (1.1.7)

Libnftables removed the `nft_bison_have_extended_errors` symbol.

### Check-mode ruleset cache (1.0.6.1-update-2)

Libnftables discards its cached ruleset in check mode (`-c` or `--check`). This keeps a dry run from leaving cached changes in a reused context.

### Netlink state reads tolerate individual failures (1.1.4)

When reading netlink state, `nft` can continue past individual set elements it cannot parse or objects it cannot deserialize.

### Netlink batch processing continues after ENOBUFS (1.1.5)

When netlink reports `ENOBUFS` during a batch, nftables continues processing the batch.

### Open-file limits above FD_SETSIZE (1.1.7)

Netlink operations support an `RLIMIT_NOFILE` soft limit greater than `FD_SETSIZE`.

## Debug output and errors

### Chains, flowtables, and stateful objects in netlink debug output

(1.1.2-update-2) `nft --debug=netlink` includes chain information again.

(1.1.7) `nft --debug=netlink` includes flowtables and stateful objects in its output.

### Extended errors for large set elements (1.1.2-update-2)

Extended netlink errors can point to the offending part of a large set element.

### Expected tokens in syntax errors (1.1.7)

Native ruleset syntax errors can report the tokens the parser expected at the point of failure.
