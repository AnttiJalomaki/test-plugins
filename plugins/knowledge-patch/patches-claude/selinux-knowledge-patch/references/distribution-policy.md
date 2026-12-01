# Distribution Policy and Activation

## Tumbleweed installation and upgrade behavior

### SELinux default for new Tumbleweed installations

Starting with snapshot `20250211`, the Tumbleweed ISO installer defaults to
SELinux in enforcing mode for new installations and offers AppArmor as a
manual choice. The Tumbleweed minimalVM image also ships with SELinux
enabled by default.

### LSM selection on upgrades and Leap 15.x

On an existing Tumbleweed installation, the configured LSM determines what
runs after an upgrade to this snapshot. Leap 15.x uses its own installation defaults.

## SLE Micro policy and relabeling

### SLE Micro 6.0 ships a supported targeted policy

YaST installations and prebuilt images include SELinux by default.
SLE Micro 6.0 ships and supports the `targeted` policy.

### Relabel on boot after re-enabling SELinux on SLE Micro

Create `/etc/selinux/.autorelabel` before rebooting to relabel files that
changed while SELinux was disabled. The boot process replaces the marker
with `/etc/selinux/.relabelled` so the relabel runs once.

```sh
touch /etc/selinux/.autorelabel
reboot
```

### SLE Micro container policy defaults

The supplied policy denies containers access to files outside their
container data by default and permits network access. To allow host bind
mounts or restrict ports, generate a policy with the supplied Udica tool
from the container inspection JSON, load the generated modules, and start
the container with its new SELinux type selected via `--security-opt`.

## SLES policy provisioning and boot activation

### SLES 15 SP7 requires a site-specific policy

SLES 15 SP7 ships and supports the SELinux framework and tools. Build your
own policy for production and use policies from the openSUSE
`security:/SELinux_legacy` repository only for testing.

### Select SELinux at boot on SLES 15 SP7

With a policy installed, add `lsm=selinux,bpf selinux=1` to
`GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` to select and enable
SELinux. Rebuild the GRUB 2 configuration and reboot, using the initial
`SELINUX=permissive` setting in `/etc/selinux/config`.

```sh
grub2-mkconfig -o /boot/grub2/grub.cfg
reboot
```
