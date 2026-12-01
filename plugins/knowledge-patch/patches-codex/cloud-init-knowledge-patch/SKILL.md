---
name: cloud-init-knowledge-patch
description: cloud-init
version: "26.1"
license: MIT
metadata:
  author: Nevaberry
---


# Cloud-init Knowledge Patch

Load this skill for cloud-init compatibility work involving network configuration,
datasources, provisioning modules, packaging, platform support, or reporting.

## Reference index

| Reference | Topics |
| --- | --- |
| [Networking and Datasources](references/networking-and-datasources.md) | Interface names, network rendering, router advertisements, route metrics, OpenNebula configuration, Scaleway metadata, Azure provisioning and ready reports, CloudStack passwords and leases |
| [Packaging, Runtime, and Service Integration](references/packaging-runtime-and-services.md) | Python support, Meson builds, Jinja sandboxing, provisioning modules, repositories, certificates, mounts, Raspberry Pi, LXD snap checks, RHEL SSH configuration |
| [Platforms and Reporting](references/platforms-and-reporting.md) | LXD and Tilaa detection, Azure Linux, Oracle iSCSI root detection, reporting durations, boot analysis exit status |

## Breaking changes and compatibility checks

### Python runtime support

Python 3.8 support has been removed. Move deployments and build environments
still on 3.8 to a supported Python version before upgrading.

### openEuler subscription support

The `cc_rh_subscription` module no longer supports openEuler.

### OpenStack bond names

Cloud-init uses the bond name supplied in `network_data.json` instead of generated
names such as `bond0` and `bond1`. Update scripts and network configuration that
assume the generated interface names.

### Scaleway metadata and private addresses

The Scaleway datasource exposes the instance region and availability zone and
drops its `private_ip` handling. Check provisioning that relied on the datasource
to handle the private address.

### Sandboxed Jinja templates

Cloud-init renders Jinja templates in a sandbox, which can reject operations that
existing custom templates rely on.

### Raspberry Pi provisioning

Raspberry Pi support adds keymap settings, USB gadget support, and a systemd
network service template. Fallback network configuration is disabled and the
Raspberry Pi APT mirror configuration was removed.

### Missing Azure custom data

The Azure datasource reports a provisioning failure when expected custom data
is missing.

### Debian Bullseye backports

Cloud-init changes the backports suite it selects when configuring APT sources
on Debian Bullseye.

## Network configuration and datasource quick reference

### Version 1 network rendering

Cloud-init renders bonds, bridges, and VLANs from version 1 network configuration.

### IPv6 router advertisements

Network configuration can set `allow_accept_ra` for bonds, bridges, and VLANs
to control IPv6 router advertisement acceptance on those interfaces.

### NetworkManager route metrics

The NetworkManager renderer carries `route-metric` into generated connection
profiles, so NetworkManager can use the configured metric when choosing a route.

### Azure interface naming

Set `apply_network_config_set_name` to `false` to disable application of network
configuration's `set-name` directives on Azure.

### Experimental Azure ready reporting

Enable the experimental `skip_ready_report` option to suppress the Azure ready
report.

### OpenNebula DNS search domain

Set `SEARCH_DOMAIN` in OpenNebula network configuration to apply a DNS search
domain to all interfaces.

### OpenNebula static routes

OpenNebula accepts static routes per interface through `ETHx_ROUTES`, such as
`ETH0_ROUTES` for interface 0.

### CloudStack password retrieval

The CloudStack datasource can fetch the VM password without `wget`, so images
can omit `wget` for this operation.

### CloudStack virtual router information

The CloudStack datasource can obtain virtual router information from
NetworkManager lease files.

## Provisioning, packaging, and service quick reference

### Amazon Linux repositories and certificates

Amazon Linux supports the `yum_add_repo` and `ca_certs` cloud-config modules
for configuring repositories and trusted CA certificates during provisioning.

### Rocky Linux CA certificates

The `ca_certs` cloud-config module can manage CA certificates on Rocky Linux.

### Existing LXD snap installations

On Ubuntu Plucky and newer, cloud-init uses `snap list lxd` to check for an existing
LXD snap and installs it only when the check reports it is absent.

### RHEL SSH key-generation configuration

Cloud-init preserves local changes to
`disable-sshd-keygen-if-cloud-init-active.conf` on RHEL.

### Mount paths with special characters

The `mounts` module escapes special characters in mount paths when writing
`/etc/fstab`, so paths containing spaces can be represented correctly.

### Alpine APK mirror

Cloud-init uses the Alpine CDN as its default APK mirror.

### BSD builds

The Meson build supports BSD.

### OpenBSD builds

The Meson build supports OpenBSD.

## Platform and reporting quick reference

### LXD on s390x

Cloud-init can detect LXD on s390x guests.

### Tilaa platform detection

Cloud-init detects the Tilaa cloud platform.

### Azure Linux support

Cloud-init supports Azure Linux 4.0.

### Oracle iSCSI root detection

On Oracle images using dracut, cloud-init can detect an iSCSI root through the
iSCSI Boot Firmware Table (iBFT).

### Reporting finish events

Cloud-init reporting includes the elapsed duration on finish events.

### Boot analysis exit status

The `analyze_boot` handler for `cloud-init analyze boot` returns an integer
exit code.
