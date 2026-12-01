# Userspace Tools and Relabeling

## Relabeling files and resolving contexts

### Restore the SELinux user and role (3.9)

Use `setfiles -U` to update the SELinux user and role fields of a file's context along with its type.

```console
setfiles -U /etc/selinux/targeted/contexts/files/file_contexts /srv/app
```

### Count files relabeled by `restorecon` (3.10)

`restorecon` can report the number of files it relabeled.

### Disable file-context associations in `setfiles` (3.10)

Use `setfiles -A` to disable `SELINUX_RESTORECON_ADD_ASSOC` during relabeling.

```console
setfiles -A /etc/selinux/targeted/contexts/files/file_contexts /srv/app
```

### Skip relabeling files with multiple hard links (3.11)

Pass `SELINUX_RESTORECON_SKIP_MULTILINK` to `selinux_restorecon(3)` to skip files with multiple hard links. `restorecond` always enables this flag, including when watching home directories or `/tmp`.

```c
selinux_restorecon("/srv/app/data", SELINUX_RESTORECON_SKIP_MULTILINK);
```

### Relabel across read-only filesystems (3.11)

`restorecon` logs relabeling errors on read-only filesystems and continues, so a recursive relabel can proceed past read-only Btrfs subvolumes.

### Intermediate symlinks in relabel paths (3.11)

With `SELINUX_RESTORECON_REALPATH`, `selinux_restorecon(3)` resolves intermediate symlinks in the initial path, as `restorecon` does. Use paths with real directory components in `setfiles` and `seunshare` arguments and in `restorecond` configuration because intermediate symlinks can now prevent these tools from reaching the target.

### Relabeling in chroots (3.11)

File-descriptor-based relabeling in `selinux_restorecon(3)` requires `/proc`. The library falls back to full paths in chroots and other environments where `/proc` is unavailable.

### Local literal file-context precedence (3.9)

libselinux corrects the precedence of literal entries in `file_contexts.local`. This can change the context selected for a path when a local literal entry overlaps another file-context definition.

### File-context path substitution order (3.9)

libselinux corrects the order of path substitutions during file-context lookup. The resulting context can change for paths affected by overlapping substitutions.

### Run `restorecond` in the foreground (3.11)

Use `restorecond -F` to keep the daemon in the foreground under a service supervisor. The supplied `restorecond.service` uses this option.

```console
restorecond -F
```

## Managing policy stores, modules, and booleans

### Policy store relabeling (3.9)

Use the `relabel_store` option in `semanage.conf` to control relabeling of the policy store.

### Alternate semanage configuration for semodule (3.9)

Use `semodule -g PATH` or `semodule --config=PATH` to select an alternate semanage configuration file for the invocation.

```console
semodule --config=/path/to/semanage.conf -l
```

### Reset active boolean values when deleting customizations (3.10)

Deleting SELinux boolean customizations with `semanage` now also resets the active boolean values to their policy defaults.

## Policy capabilities and labeling

### Wildcard network interface names (3.9)

Enable the `netif_wildcard` policy capability to use wildcard interface names in `netifcon` rules compiled by `checkpolicy`.

```text
policycap netif_wildcard;
```

### Multiple policy capability statements (3.9)

libsepol accepts multiple `policycap` statements in a policy.

### Wildcard genfs file contexts (3.9)

libsepol recognizes the `genfs_seclabel_wildcard` policy capability, which enables wildcard matching of `genfscon` paths.

```text
policycap genfs_seclabel_wildcard;
```

### FunctionFS labeling (3.10)

libsepol supports the `functionfs_seclabel` policy capability for labeling FunctionFS.

```text
policycap functionfs_seclabel;
```

### Dedicated SELinux class for memfd files (3.10)

libsepol supports `memfd_class`, the policy capability for using a dedicated SELinux object class for memfd files.

```text
policycap memfd_class;
```

### BPF token permissions (3.10)

libsepol supports the `bpf_token_perms` policy capability for BPF token permissions.

```text
policycap bpf_token_perms;
```

## Policy rules and validation

### Associate one type attribute with another (3.10)

Policies can now associate a type attribute with another type attribute.

### Type attributes in role-to-type rules (3.10)

libsepol now handles type attributes correctly in rules that assign types to roles.

### Bounds and user levels in optional policy blocks (3.10)

Policy processing now handles bounds statements and the levels in user rules correctly inside optional blocks.

### Stricter MLS policy validation (3.10)

libsepol applies stricter validation to MLS ranges and levels, so some policies accepted by earlier releases can fail validation.

### Extended permission rule handling (3.11)

`checkpolicy` corrects handling of out-of-range values and complements at range boundaries in extended permission rules. libsepol corrects how it links the permissions in those rules.

### Legacy `fscon` statements (3.11)

`checkpolicy` now rejects the legacy `fscon` statement.

## Checking, exporting, and converting CIL

### Check binary policy against CIL neverallows (3.11)

Use `secilcheck` to verify that an already compiled SELinux policy satisfies `neverallow` assertions supplied in CIL.

### Require permissions in CIL class-permission expressions (3.11)

libsepol requires at least one permission in a CIL class-permission expression.

### Export constraints from CIL (3.11)

When writing `policy.conf` from CIL, libsepol now correctly emits constraint expressions containing lists of names.

### Convert policy modules to CIL (3.11)

libsepol emits `mlsconstrain` or `mlsvalidatetrans` when a constraint tests an MLS level and uses `constrain` or `validatetrans` otherwise. It selects the appropriate `tunableif` or `booleanif` statement and omits empty conditional blocks.

### Corrected long option for `secilc -X` (3.10)

`secilc` corrects the long spelling of its attribute expansion size option. Build scripts can use the short form `-X`.

## Process helpers and translations

### Remove the sandbox kill option from scripts (3.11)

`sandbox` and `seunshare` dropped `-k` and `--kill`. Use `killall -Z` to select processes by SELinux context.

### Direct command execution in `sandbox` and `seunshare` (3.10)

The affected helper calls now pass arguments directly to the executable, so shell metacharacters in those arguments are treated literally.

### Translated `seunshare` output (3.10)

`seunshare` now consistently uses translations when printing.

### `mcstrans` resource limits (3.11)

`mcstrans` caps its cache size, client count, and `maxbit` and enforces a receive timeout.

## Policy initialization and kernel settings

### Kernel `enforcing=` parsing (3.10)

libselinux corrects how it reads the `enforcing=` setting from the kernel command line.

### Mount selinuxfs when mounting sysfs fails (3.11)

`selinux_init_policy_load()` attempts to mount selinuxfs at `/sys/fs/selinux` even if mounting sysfs at `/sys` fails, which can happen in a user namespace.

## Building userspace and Python tooling

### Static-only userspace builds (3.9)

Set `DISABLE_SHARED=y` when building SELinux userspace to build without shared libraries.

```console
make DISABLE_SHARED=y
```

### Python version for `audit2why` (3.11)

`audit2why` now requires Python 3.

### Build libselinux's Python module without isolation (3.10)

The libselinux Makefile now builds its Python module with isolation disabled. The Python build dependencies must be available in the build environment.

### Python build dependencies (3.11)

The libselinux and Python builds use the system Python 3 `build` module, as do the updated `pywrap` targets. The `sepolicy` Python build disables isolation, so install its build dependencies in the build environment.

### DNF5 support in `sepolicy` (3.10)

The Python `sepolicy` tooling now supports DNF5.

### Extra linker flags for libselinux (3.11)

Use the `EXTRA_LD_FLAGS` make variable when building libselinux to pass `--undefined-version` to `lld` in musl/LLVM builds.

### Check patch formatting (3.11)

New patches must follow the tree's `.clang-format` rules. Run `make check-format` to check formatting or `make format` to apply it.
