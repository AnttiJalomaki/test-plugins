---
name: selinux-knowledge-patch
description: SELinux
version: null
license: MIT
metadata:
  author: Nevaberry
---


# SELinux Knowledge Patch

Load this skill when working with SELinux userspace tools, relabeling,
policy compilation, container policy, distribution activation, or RHEL MLS
administration. Use the topic references for complete procedures and details.

## Reference index

| Reference | Topics |
| --- | --- |
| [Userspace Tools and Relabeling](references/userspace-tooling.md) | Relabeling, file-context lookup, policy stores, booleans, capabilities, CIL, validation, process helpers, builds, and Python tooling |
| [Container Policy](references/container-policy.md) | Runtime ptrace, storage labels, Incus, confined users, OpenShift templates, and SLE Micro container policy |
| [Distribution Policy and Activation](references/distribution-policy.md) | Tumbleweed installation and upgrade defaults, SLE Micro policy and relabeling, and SLES policy and boot activation |
| [RHEL MLS Administration](references/rhel-mls-and-upgrade.md) | MLS compatibility, active ranges, confined users, administrative roles, secure terminals, and file classification |

## Breaking changes and compatibility

### Removed helper options and direct execution

In SELinux userspace 3.11, `sandbox` and `seunshare` dropped `-k` and `--kill`.
Use `killall -Z` to select processes by SELinux context.

Since 3.10, the affected helper calls in `sandbox` and `seunshare` pass
arguments directly to the executable. Shell metacharacters in those
arguments are treated literally.

### Policy validation and compiler options

In 3.11, `checkpolicy` rejects the legacy `fscon` statement, and libsepol
requires at least one permission in a CIL class-permission expression.

In 3.10, libsepol applies stricter validation to MLS ranges and levels.
Some policies accepted by earlier releases can fail validation.

`secilc` corrects the long spelling of its attribute expansion size option
in 3.10. Build scripts can use the short form `-X`.

### Relabel paths and hard links

In 3.11, with `SELINUX_RESTORECON_REALPATH`, `selinux_restorecon(3)` resolves
intermediate symlinks in the initial path, as `restorecon` does.
Use paths with real directory components in `setfiles` and `seunshare`
arguments and in `restorecond` configuration: intermediate symlinks can
now prevent these tools from reaching the target.

Pass `SELINUX_RESTORECON_SKIP_MULTILINK` to `selinux_restorecon(3)` to skip
files with multiple hard links. `restorecond` always enables this flag,
including when watching home directories or `/tmp`.

### Boolean customizations and file-context lookup

In 3.10, deleting SELinux boolean customizations with `semanage` also resets
the active boolean values to their policy defaults.

In 3.9, libselinux corrects literal-entry precedence in `file_contexts.local`
and the order of path substitutions during file-context lookup. A selected
context can change when a local literal entry overlaps another file-context
definition, or when a path is affected by overlapping substitutions.

### Python build requirements

In 3.11, `audit2why` requires Python 3. The libselinux and Python builds use
the system Python 3 `build` module, as do the updated `pywrap` targets.

The libselinux Makefile builds its Python module with isolation disabled
since 3.10; its Python build dependencies must be available in the build
environment. In 3.11, the `sepolicy` Python build also disables isolation,
so install its build dependencies in the build environment.

## Relabeling and policy management

### Update user and role fields

Use `setfiles -U` to update a file context's SELinux user and role along
with its type.

```console
setfiles -U /etc/selinux/targeted/contexts/files/file_contexts /srv/app
```

Use `setfiles -A` to disable `SELINUX_RESTORECON_ADD_ASSOC` during relabeling.
`restorecon` can report the number of files it relabeled.

### Relabel across read-only filesystems and in chroots

`restorecon` logs relabeling errors on read-only filesystems and continues,
so recursive relabeling can proceed past read-only Btrfs subvolumes.
File-descriptor-based relabeling in `selinux_restorecon(3)` requires `/proc`;
the library falls back to full paths when `/proc` is unavailable, including
in chroots.

### Supervise restorecond and configure the policy store

Use `restorecond -F` to keep the daemon in the foreground under a service
supervisor. The supplied `restorecond.service` uses this option.

Use `relabel_store` in `semanage.conf` to control policy-store relabeling.
Select an alternate semanage configuration with `semodule -g PATH` or
`semodule --config=PATH`.

```console
semodule --config=/path/to/semanage.conf -l
```

## Policy checks and capabilities

Use `secilcheck` to verify that an already compiled SELinux policy satisfies
`neverallow` assertions supplied in CIL.

| Capability | Supported use |
| --- | --- |
| `netif_wildcard` | Wildcard interface names in `netifcon` rules compiled by `checkpolicy` |
| `genfs_seclabel_wildcard` | Wildcard matching of `genfscon` paths |
| `functionfs_seclabel` | Labeling FunctionFS |
| `memfd_class` | A dedicated SELinux object class for memfd files |
| `bpf_token_perms` | BPF token permissions |

libsepol accepts multiple `policycap` statements. Policies can associate
a type attribute with another type attribute. See the userspace reference
for role-to-type rules, optional blocks, CIL conversion, and extended
permission handling.

## Container policy

The policy's `ptrace` allow rule for `container_runtime_domain` applies only
when the `deny_ptrace` SELinux boolean is off.

New `overlay-containers` and `overlay2-containers` directories covered by
the policy's storage transitions receive `container_ro_file_t` at creation.
The container policy includes Incus file contexts and installs the
`container_u` user description on systems with confined SELinux users.

The container-selinux `udica-templates/` directory supplies templates for
deploying Udica-generated policies on OpenShift nodes without installing
Udica on every node. The container reference also covers SLE Micro's
container defaults and its Udica workflow.

## Distribution activation

Starting with snapshot `20250211`, new Tumbleweed ISO installations default
to SELinux enforcing and offer AppArmor as a manual choice. The minimalVM
image also enables SELinux by default. Existing Tumbleweed installations
use the configured LSM to determine what runs after an upgrade to this
snapshot. Leap 15.x uses its own installation defaults.

SLE Micro 6.0 includes SELinux by default in YaST installations and prebuilt
images and ships and supports the `targeted` policy. After re-enabling
SELinux, create `/etc/selinux/.autorelabel` before rebooting to relabel files
changed while it was disabled. Boot replaces it with
`/etc/selinux/.relabelled`, making the relabel run once.

SLES 15 SP7 supports the SELinux framework and tools. Build your own policy
for production; use openSUSE `security:/SELinux_legacy` policies only for
testing. With a policy installed, follow the distribution reference's boot
activation procedure using the initial `SELINUX=permissive` setting.

## RHEL MLS administration

Use the RHEL 10 MLS policy on hosts without the X Window System. It omits
the unconfined module, so processes running as `root` are also confined.

RHEL's MLS policy allows writes only at the current sensitivity, the lower
bound of the process's active range. A process at `s1-s2` can read through
`s1` and write at `s1`, subject to ordinary file permissions and type
enforcement.

Create confined users with MLS active. The MLS reference gives the
procedures for user clearance, home labels, SSH login in `sysadm_r`, secure
terminals, persistent classifications, and relabeling lower-level files
on write.

Before disabling the enabled-by-default `sysadm_secadm` module, give a
designated `staff_u` login a `sudoers` rule for `secadm_r`. Log in directly
as that user, use `sudo -i`, and verify `secadm_r:secadm_t` in the shell
before running `semodule -d sysadm_secadm` from that shell.
