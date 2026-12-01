# Userspace Tools and Relabeling

## Building and maintaining userspace

### Static-only userspace builds

Since 3.9, set `DISABLE_SHARED=y` when building SELinux userspace to build
without shared libraries.

```console
make DISABLE_SHARED=y
```

### Python builds and dependencies

Since 3.10, the libselinux Makefile builds its Python module with isolation
disabled. The Python build dependencies must be available in the build environment.

Since 3.11, `audit2why` requires Python 3. The libselinux and Python builds
use the system Python 3 `build` module, as do the updated `pywrap` targets.
The `sepolicy` Python build disables isolation, so install its build
dependencies in the build environment.

### Extra linker flags for libselinux

Since 3.11, use the `EXTRA_LD_FLAGS` make variable when building libselinux to
pass `--undefined-version` to `lld` in musl/LLVM builds.

### Check patch formatting

Since 3.11, new patches must follow the tree's `.clang-format` rules.
Run `make check-format` to check formatting or `make format` to apply it.

## File contexts and relabeling

### Restore the SELinux user and role

Since 3.9, use `setfiles -U` to update the SELinux user and role fields of a
file's context along with its type.

```console
setfiles -U /etc/selinux/targeted/contexts/files/file_contexts /srv/app
```

### Disable file-context associations in setfiles

Since 3.10, use `setfiles -A` to disable `SELINUX_RESTORECON_ADD_ASSOC`
during relabeling.

```console
setfiles -A /etc/selinux/targeted/contexts/files/file_contexts /srv/app
```

### Count files relabeled by restorecon

Since 3.10, `restorecon` can report the number of files it relabeled.

### Local literal file-context precedence

In 3.9, libselinux corrects the precedence of literal entries in
`file_contexts.local`. This can change the context selected for a path when a
local literal entry overlaps another file-context definition.

### File-context path substitution order

In 3.9, libselinux corrects the order of path substitutions during
file-context lookup. The resulting context can change for paths affected by
overlapping substitutions.

### Skip relabeling files with multiple hard links

Since 3.11, pass `SELINUX_RESTORECON_SKIP_MULTILINK` to
`selinux_restorecon(3)` to skip files with multiple hard links.
`restorecond` always enables this flag, including when watching home
directories or `/tmp`.

```c
selinux_restorecon("/srv/app/data", SELINUX_RESTORECON_SKIP_MULTILINK);
```

### Relabel across read-only filesystems

Since 3.11, `restorecon` logs relabeling errors on read-only filesystems and
continues, so a recursive relabel can proceed past read-only Btrfs subvolumes.

### Intermediate symlinks in relabel paths

Since 3.11, with `SELINUX_RESTORECON_REALPATH`, `selinux_restorecon(3)`
resolves intermediate symlinks in the initial path, as `restorecon` does.
Use paths with real directory components in `setfiles` and `seunshare`
arguments and in `restorecond` configuration because intermediate symlinks
can now prevent these tools from reaching the target.

### Relabeling in chroots

In 3.11, file-descriptor-based relabeling in `selinux_restorecon(3)` requires
`/proc`. The library falls back to full paths in chroots and other
environments where `/proc` is unavailable.

### Run restorecond in the foreground

Since 3.11, use `restorecond -F` to keep the daemon in the foreground under a
service supervisor. The supplied `restorecond.service` uses this option.

```console
restorecond -F
```

## Policy-store configuration and booleans

### Policy store relabeling

Since 3.9, use the `relabel_store` option in `semanage.conf` to control
relabeling of the policy store.

### Alternate semanage configuration for semodule

Since 3.9, use `semodule -g PATH` or `semodule --config=PATH` to select an
alternate semanage configuration file for the invocation.

```console
semodule --config=/path/to/semanage.conf -l
```

### Reset active boolean values when deleting customizations

Since 3.10, deleting SELinux boolean customizations with `semanage` also
resets active boolean values to their policy defaults.

## Policy capabilities and attributes

### Wildcard network interface names

Since 3.9, enable the `netif_wildcard` policy capability to use wildcard
interface names in `netifcon` rules compiled by `checkpolicy`.

```text
policycap netif_wildcard;
```

### Multiple policy capability statements

Since 3.9, libsepol accepts multiple `policycap` statements in a policy.

### Wildcard genfs file contexts

Since 3.9, libsepol recognizes the `genfs_seclabel_wildcard` policy
capability, which enables wildcard matching of `genfscon` paths.

```text
policycap genfs_seclabel_wildcard;
```

### FunctionFS labeling

Since 3.10, libsepol supports `functionfs_seclabel` for labeling FunctionFS.

```text
policycap functionfs_seclabel;
```

### Dedicated SELinux class for memfd files

Since 3.10, libsepol supports `memfd_class`, the policy capability for using
a dedicated SELinux object class for memfd files.

```text
policycap memfd_class;
```

### BPF token permissions

Since 3.10, libsepol supports the `bpf_token_perms` policy capability for BPF
token permissions.

```text
policycap bpf_token_perms;
```

### Associate one type attribute with another

Since 3.10, policies can associate a type attribute with another type attribute.

### Type attributes in role-to-type rules

In 3.10, libsepol handles type attributes correctly in rules that assign
types to roles.

### Bounds and user levels in optional policy blocks

In 3.10, policy processing handles bounds statements and the levels in user
rules correctly inside optional blocks.

## Policy validation and conversion

### Stricter MLS policy validation

Since 3.10, libsepol applies stricter validation to MLS ranges and levels,
so some policies accepted by earlier releases can fail validation.

### Corrected long option for secilc -X

In 3.10, `secilc` corrects the long spelling of its attribute expansion size
option. Build scripts can use the short form `-X`.

### Check binary policy against CIL neverallows

Since 3.11, use `secilcheck` to verify that an already compiled SELinux
policy satisfies `neverallow` assertions supplied in CIL.

### Require permissions in CIL class-permission expressions

Since 3.11, libsepol requires at least one permission in a CIL
class-permission expression.

### Export constraints from CIL

In 3.11, when writing `policy.conf` from CIL, libsepol correctly emits
constraint expressions containing lists of names.

### Convert policy modules to CIL

In 3.11, libsepol emits `mlsconstrain` or `mlsvalidatetrans` when a
constraint tests an MLS level and uses `constrain` or `validatetrans`
otherwise. It selects the appropriate `tunableif` or `booleanif` statement
and omits empty conditional blocks.

### Extended permission rule handling

In 3.11, `checkpolicy` corrects handling of out-of-range values and
complements at range boundaries in extended permission rules. libsepol
corrects how it links the permissions in those rules.

### Legacy fscon statements

Since 3.11, `checkpolicy` rejects the legacy `fscon` statement.

## Runtime helpers and initialization

### Remove the sandbox kill option from scripts

In 3.11, `sandbox` and `seunshare` dropped `-k` and `--kill`.
Use `killall -Z` to select processes by SELinux context.

### Direct command execution in sandbox and seunshare

Since 3.10, the affected helper calls pass arguments directly to the
executable, so shell metacharacters in those arguments are treated literally.

### Translated seunshare output

Since 3.10, `seunshare` consistently uses translations when printing.

### mcstrans resource limits

Since 3.11, `mcstrans` caps its cache size, client count, and `maxbit` and
enforces a receive timeout.

### Kernel enforcing= parsing

In 3.10, libselinux corrects how it reads the `enforcing=` setting from the
kernel command line.

### Mount selinuxfs when mounting sysfs fails

Since 3.11, `selinux_init_policy_load()` attempts to mount selinuxfs at
`/sys/fs/selinux` even if mounting sysfs at `/sys` fails, which can happen in
a user namespace.

### DNF5 support in sepolicy

Since 3.10, the Python `sepolicy` tooling supports DNF5.
