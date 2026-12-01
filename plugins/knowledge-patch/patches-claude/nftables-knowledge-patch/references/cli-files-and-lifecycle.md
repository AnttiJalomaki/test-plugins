# CLI, Files, and Ruleset Lifecycle

## Loading files and resolving includes

### Rule input file types (1.0.6.1)

`nft -f` accepts regular files and named pipes, and `/dev/stdin` bypasses the file-type check. The ruleset `include` directive requires regular files.

### Ruleset file include precedence (nftables-reference-manual-current)

When loading a named file with `nft -f`, nftables puts the file's directory first on the include search path. A bare `include "site.nft"` therefore searches beside the loaded file before directories added with `-I`.

### Optional include globs and working-directory paths (1.1.6-guide)

A wildcard include with zero matches succeeds, and globbing skips dotfiles. A path starting with `./` resolves from the working directory and bypasses the include search path.

```nft
include "./conf.d/*.nft"
```

### Include glob ordering (1.1.6)

Wildcard `include` directives load matching files in C-locale collation order. For example, `include "/etc/nftables.d/*.nft"` loads `10-base.nft` before `20-site.nft`.

### Include path deduplication (1.1.2-update-2)

Libnftables uses canonical paths when checking for duplicate include paths.

### Default include directory in libnftables (1.1.6)

Libnftables no longer re-adds the default include directory to its search path. An application that clears the search path must explicitly add that directory if it still needs it.

## Variables and token parsing

### Variables supplied on the command line (nftables-reference-manual-current)

`-D name=value` works only with `-f`. For a ruleset that references `$uplink`, run `nft -c -D uplink=eth0 -f ruleset.nft` to validate it with that value.

### Scoped variable updates (1.1.6-guide)

A definition is visible in the current block and its nested blocks. After `define uplink = "eth0"`, use `redefine uplink = "wlan0"` to change the value or `undefine uplink` to remove the binding.

### Invalid octal tokens (1.0.6.1)

Tokens that look octal but contain an invalid digit, such as `08`, are read as strings.

## Managing tables, chains, and rule placement

### Process-owned tables (1.1.6-guide)

A table created with `flags owner;` is writable only by the creating process and is removed when that process exits. Use `flags owner,persist;` to keep it after exit so a restarting daemon can take ownership.

### Temporarily disable a table (1.1.6-guide)

The `dormant` flag unregisters the table's base chains. Reissue `add table` to activate the table again.

```nft
add table inet mytable { flags dormant; }
add table inet mytable
```

### Anonymous regular chains (nftables-reference-manual-current)

Use a block of rules as the target of `jump` or `goto`. The chain belongs to the rule that defines it and is removed with that rule.

```nft
iifname "eth0" jump { tcp dport 443 counter; udp dport 53 counter; }
```

### Family-scoped ruleset commands (1.1.6-guide)

A trailing family scopes ruleset operations. `nft list ruleset inet` lists the `inet` ruleset, and `nft flush ruleset inet` removes its tables and their contents.

### Idempotent removal with destroy (1.1.6-guide)

Use `destroy` to remove a rule or object even when the target may already be absent, for example `nft destroy rule inet filter input handle 5`. An existing chain must still be empty and unreferenced for `destroy chain`.

### Rule placement by index (1.1.6-guide)

`add rule` places the new rule after the specified location and `insert rule` places it before, as in `nft insert rule inet filter input index 0 counter`. Nftables resolves the zero-based index to a handle before submission, so concurrent edits can change the target's position or cause the command to fail if the target is deleted.

### Map deletion by handle (1.1.4)

A map can be deleted by its handle within the table.

```sh
nft delete map ip t handle 4000
```

### Restoring xtables compatibility rules (nftables-reference-manual-current)

Rules shown with `xt match`, `xt target`, or `xt watcher` require xtables compatibility tools for management and restoration. Treat those entries as placeholders when preparing a native ruleset restore.

## Listing containers and resetting state

### Table-scoped set listing (1.1.2)

`nft list sets inet foo` lists the sets in table `foo` in the `inet` family. The form `nft list sets table inet foo` remains valid.

### Table-scoped chain listings (1.1.7)

`nft list chains inet filter` lists the chains in the `filter` table in the `inet` family.

### Listing individual conntrack timeout and expectation objects (1.0.6.1-update-2)

The singular listing commands use the supplied object name to select one timeout or expectation from the table.

```sh
nft list ct timeout ip filter tcp_idle
nft list ct expectation ip filter ftp_data
```

### Reset targets use names (1.1.4)

Use the object name when resetting an individual stateful object with native syntax, as in `nft reset counter inet filter hits`.

### Bulk state resets (1.1.6-guide)

`reset rules [family] [table [chain]]` resets rule-local state in the selected scope, for example `nft reset rules inet filter input`. Use `reset set` or `reset map` to reset counters and quotas attached to all elements of the named container.

### Reset commands in check mode (1.1.7)

A reset issued with `-c` or `--check` is a dry run.

## Optimizing rules

### Optimization of masked matches (1.1.2)

`nft -c -o -f ruleset.nft` previews optimizer merges. Compatible rules comparing the same masked expression can be merged into a set or map, for example `tcp flags & (fin | syn | rst | ack | urg) == { fin | ack, syn | ack }`.

### Duplicate keys prevent optimizer merges (1.1.2-update-2)

The optimizer skips a set or map merge if the resulting set or map would contain a duplicate key.

### Optimization of redirect and masquerade rules (1.0.6.1)

Rules that use `redirect` or `masquerade` are eligible for merging with `nft -o` when their matches and NAT actions are compatible.

### NAT map and variable handling in the optimizer (1.0.6.1-update-2)

When merging NAT rules, `nft -o` skips statements that already use a map or reference a ruleset variable.
