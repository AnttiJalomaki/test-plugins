# Platform, installation, and upgrades

## Upgrade paths and hardware requirements

### In-place upgrade to RHEL 10.2

*RHEL 10.2.*

The supported Leapp source is RHEL 9.8 on x86-64-v3, ARMv8.0-A, POWER10 or later, or Z z15 or LinuxONE III or later. Upgrade RHEL 8 through RHEL 9 first, and use the `analysis`, `remediate`, and `upgrade` Ansible roles to automate the phases.

### In-place upgrade to RHEL 9.8

*RHEL 9.8.*

Leapp supports an in-place upgrade from RHEL 8.10 on x86-64-v2, ARMv8.0-A, POWER9 or later, and Z z14 or LinuxONE II or later, including SAP HANA systems. Upgrade RHEL 7 through RHEL 8 first.

### Power and Z processor minimums

*CentOS Stream 10.*

The Power build requires POWER9 or newer, and the Z build requires z14 or newer.

## Installer defaults and partitioning

### Installer user and repository defaults

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Graphical Anaconda preselects administrative privileges when creating a user. Add supplemental repositories through Kickstart or the `inst.addrepo` boot option, since the installer GUI no longer offers the setting.

### Anaconda Flatpak defaults

*RHEL 10.2.*

Anaconda now defaults to Firefox and Thunderbird Flatpaks in applicable installation environments, including installs from Satellite and offline media. Use the supported AppStream RPMs by excluding the corresponding Flatpak preinstall package in Kickstart.

```kickstart
%packages
@^graphical-server-environment
-redhat-flatpak-preinstall-firefox
firefox
%end
```

### Installer boot partition

*RHEL 10.2.*

Anaconda defaults to 2 GiB for `/boot`, up from 1 GiB, and can reuse a smaller existing partition. A UEFI boot-container installation requires both an EFI System Partition and a separate `/boot` in addition to the root filesystem.

## Remote installation and Kickstart migration

### Installer boot options

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `inst.rdp` with optional `inst.rdp.username` and `inst.rdp.password` for remote graphical installation, and replace `inst.gpt` with `inst.disklabel=gpt`. Remove `inst.nompath`, `dmraid`, `nodmraid`, `inst.xdriver`, and `inst.usefbx` from RHEL 10 boot entries.

### RDP in Kickstart

*RHEL 10.2.*

Add `rdp` to a Kickstart file to enable remote graphical installation, with optional `--username` and `--password` arguments.

```kickstart
rdp
```

### Kickstart syntax migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `authselect` in place of `auth` or `authconfig`, `timezone --utc` in place of `--isUtc`, and `timesource --ntp-server ntp.example.org` or `timesource --ntp-disable` in place of the old NTP options. In `%packages` use `--exclude-weakdeps` and `--inst-langs`, switch `network` teaming options to `--bondslaves` and `--bondopts`, and remove `pwpolicy`, `%anaconda`, and `logging --level`.

### CA certificates in Kickstart

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `%certificate --dir=/etc/pki/ca-trust/source/anchors --filename=resolver-ca.pem` with an inline Base64 ASCII CA certificate and close it with `%end`. The installer and the installed system both receive the certificate, so encrypted DNS can use the CA during installation.

### Installer hardening

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes the Anaconda Security Policy spoke and the `%addon com_redhat_oscap` Kickstart section. Use Kickstart hardening or Image Builder for hardened installations.

## Secure Boot installation and migration

### Secure Boot support

*CentOS Stream 10.*

The July 7, 2025 update restored Secure Boot support after launch. Use installation media that includes this update or a later one when Secure Boot is enabled.

### Secure Boot on CentOS Stream 9

*CentOS project news (`project-news`).*

Secure Boot was available on CentOS Stream 9 by the September 2025 Board recap.

### Secure Boot shim prerequisites

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Before a Secure Boot migration, use `shim-15.8-6` or newer on RHEL 8.10 and `shim-15.8-3` or newer on RHEL 9 so the boot loader trusts both CA 5 and CA 8 for newer GRUB and kernel signatures. For RHEL 10.2, verify that firmware trusts at least one certificate that signed the new shim.

## Automation control nodes

### System-role control node support

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 control nodes ship `ansible-core` 2.16 and generally support managing RHEL 9 and 10 nodes. The SQL Server role temporarily targets RHEL 7, 8, and 9 nodes from a RHEL 10 controller.
