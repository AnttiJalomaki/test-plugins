# Operations, builds, and releases

## Removed support and restoration constraints

### DECnet support removed (1.0.6.1)

Remove DECnet rules from rulesets loaded with this release.

### Removed libnftables symbol (1.1.7)

Libnftables removed the `nft_bison_have_extended_errors` symbol.

### Restoring xtables compatibility rules (nftables-reference-manual-current)

Rules shown with `xt match`, `xt target`, or `xt watcher` require xtables compatibility tools for management and restoration. Treat those entries as placeholders when preparing a native ruleset restore.

## Ruleset files, includes, and variables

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

### Variables supplied on the command line (nftables-reference-manual-current)

`-D name=value` works only with `-f`. For a ruleset that references `$uplink`, run `nft -c -D uplink=eth0 -f ruleset.nft` to validate it with that value.

### Scoped variable updates (1.1.6-guide)

A definition is visible in the current block and its nested blocks. After `define uplink = "eth0"`, use `redefine uplink = "wlan0"` to change the value or `undefine uplink` to remove the binding.

## Table ownership and activation

### Process-owned tables (1.1.6-guide)

A table created with `flags owner;` is writable only by the creating process and is removed when that process exits. Use `flags owner,persist;` to keep it after exit so a restarting daemon can take ownership.

### Temporarily disable a table (1.1.6-guide)

The `dormant` flag unregisters the table's base chains. Reissue `add table` to activate the table again.

```nft
add table inet mytable { flags dormant; }
add table inet mytable
```

## Ruleset scope, deletion, and rule placement

### Family-scoped ruleset commands (1.1.6-guide)

A trailing family scopes ruleset operations. `nft list ruleset inet` lists the `inet` ruleset, and `nft flush ruleset inet` removes its tables and their contents.

### Idempotent removal with destroy (1.1.6-guide)

Use `destroy` to remove a rule or object even when the target may already be absent, for example `nft destroy rule inet filter input handle 5`. An existing chain must still be empty and unreferenced for `destroy chain`.

### Rule placement by index (1.1.6-guide)

`add rule` places the new rule after the specified location and `insert rule` places it before, as in `nft insert rule inet filter input index 0 counter`. Nftables resolves the zero-based index to a handle before submission, so concurrent edits can change the target's position or cause the command to fail if the target is deleted.

### Table-scoped chain listings (1.1.7)

`nft list chains inet filter` lists the chains in the `filter` table in the `inet` family.

### Table-scoped set listing (1.1.2)

`nft list sets inet foo` lists the sets in table `foo` in the `inet` family. The form `nft list sets table inet foo` remains valid.

### Map deletion by handle (1.1.4)

A map can be deleted by its handle within the table.

```sh
nft delete map ip t handle 4000
```

## Object listing and state resets

### Reset targets use names (1.1.4)

Use the object name when resetting an individual stateful object with native syntax, as in `nft reset counter inet filter hits`.

### Listing individual conntrack timeout and expectation objects (1.0.6.1-update-2)

The singular listing commands use the supplied object name to select one timeout or expectation from the table.

```sh
nft list ct timeout ip filter tcp_idle
nft list ct expectation ip filter ftp_data
```

### Bulk state resets (1.1.6-guide)

`reset rules [family] [table [chain]]` resets rule-local state in the selected scope, for example `nft reset rules inet filter input`. Use `reset set` or `reset map` to reset counters and quotas attached to all elements of the named container.

## Building and installing

### Release archives and library requirements

**1.1.2:** Release tarballs now use `.tar.xz`. Building requires libnftnl 1.2.9 or newer and libmnl 1.0.4 or newer.

**1.1.4:** Building nftables 1.1.4 requires libnftnl 1.3.0 or newer.

### Separate Python binding installation (1.0.6.1)

The Python bindings use setuptools with a PEP 517 build and are installed separately from the Autotools build. From the source tree, run `python3 -m pip install ./py`.

### Opt-in systemd installation and ancillary files

**1.1.5:** The build supplies a systemd unit for static rulesets. Unit installation is disabled by default. Enable it at configure time with `--with-unitdir=/usr/lib/systemd/system`, using the unit directory for your distribution.

**1.1.6:** Ancillary systemd files are installed only when the systemd service file is installed.

### Build and distribution checks (1.1.6)

Use `make check` to run the test suite. `make distcheck` works again, and build commands honor `CFLAGS` overrides supplied to `make`.

### Reproducible build timestamps (1.1.7)

Set `SOURCE_DATE_EPOCH` when running `./configure` to supply the build timestamp.

### Profiling builds (1.1.7)

Run `./configure --enable-profiling` to enable profiling in the build.

## Release selection and download verification

### Newest and stable-labelled releases (release-index)

The release index lists `1.1.7` first and marks `1.0.6.1` as `stable`. The stable-labelled entry appears between `1.0.7` and `1.0.6`, even though it was published after `1.1.5`.

### Archive names for historical downloads (release-index)

The index starts using `.tar.xz` at `1.0.6`. Use `nftables-1.0.5.tar.bz2` for `1.0.5` and the `.tar.bz2` suffix for earlier releases.

### Detached signature keys (release-index)

Use the key linked next to the release's `.sig` file. The index links `D70D1A666ACF2B21` for `1.1.2` through `1.1.7` and for `1.0.6.1`, `D55D978A8A1420E4` for the other releases from `0.9.7` through `1.1.1`, `26D292E4` for `0.6` through `0.9.6`, and `BB5F58CC` through `0.5`.

### Published checksums (release-index)

The release index publishes SHA-256 starting at `0.8.4` and SHA-1 through `0.8.3`. Put the line for each downloaded tarball in a file named `SHA256SUMS` and run `sha256sum -c SHA256SUMS` in the download directory.

```text
a6fbf060d8d4fff001517a2b94f356bb4366bfbf0ba366366f9d27cc38caa58f  nftables-1.1.7.tar.xz
bef0c9cfdca5f8b988957046c2cb33ef9869730593da0eacae4748201acf1116  nftables-1.0.6.1.tar.xz
```
