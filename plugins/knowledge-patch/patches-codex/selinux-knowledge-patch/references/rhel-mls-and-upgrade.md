# RHEL MLS Administration

## Policy compatibility and active levels

### MLS policy compatibility

Use the RHEL 10 MLS policy on hosts without the X Window System. The policy omits the unconfined module, so processes running as `root` are subject to SELinux confinement too.

### Write equality at the active level

RHEL's MLS policy allows writes only at the current sensitivity, which is the lower bound of the process's active range. A process at `s1-s2` can read through `s1` and write at `s1`, subject to ordinary file permissions and type enforcement.

## Confined users and administrative roles

### SSH login as root in `sysadm_r`

The `ssh_sysadm_login` boolean controls SSH login in `sysadm_r`. To enable it after switching to MLS, log in as `root` in `staff_r`, run `newrole -r sysadm_r`, and then enable the boolean.

### User clearance and home labels

Create confined users with MLS active. For an existing `opsuser` login mapped to `staff_u`, set the SELinux user's default level and allowed range, regenerate home-directory contexts, and apply them to the affected home.

```sh
semanage user -m -L s1 -r s1-s15 staff_u
genhomedircon
restorecon -RFv /home/opsuser
```

To pin the login to `s1`, run `semanage login -m -r s1 opsuser` and `chcon -R -l s1 /home/opsuser`.

### Separate security and system administration

The enabled-by-default `sysadm_secadm` module grants `sysadm_r` security administration rights. Give a designated `staff_u` login a `sudoers` rule for `secadm_r` before disabling the module.

```sudoers
secops ALL=(ALL) TYPE=secadm_t ROLE=secadm_r ALL
```

Log in directly as `secops` and use `sudo -i`. Verify that the shell has `secadm_r:secadm_t` before running `semodule -d sysadm_secadm` from that shell.

## Changing clearance from secure terminals

### Change the active clearance

From a secure terminal, `newrole -l s1` in a shell at `s0-s2` opens a shell at `s1-s2`, retaining the upper bound. Use `exit` to return to the original range.

### Secure terminals for clearance changes

The console is trusted for MLS level changes by default. To allow changes from another terminal, inspect its SELinux type with `ls -Z "$(tty)"` and add that type on its own line in `/etc/selinux/mls/contexts/securetty_types` from a secure terminal or in permissive mode.

## File classification and relabeling on write

### Persist a file's classification

From `secadm_r`, or from `sysadm_r` with `sysadm_secadm` enabled, define the default range in the file-context rules and force a relabel to apply it.

```sh
semanage fcontext -a -r s2 /path/to/file
restorecon -Fv /path/to/file
```

### Relabel lower-level files on write

Add a domain to the `mlsfilewrite` attribute to let it modify lower-level files and raise their classification to the lower bound of its active range. Save the rule as `local_mlsfilewrite.cil` and install it with `semodule -i local_mlsfilewrite.cil`.

```cil
(typeattributeset mlsfilewrite (staff_t))
```

For example, a `staff_t` process at `s1-s2` can raise an `s0` file to `s1` with `touch /path/to/file`. A forced `restorecon` can reset the file to its configured default classification.
