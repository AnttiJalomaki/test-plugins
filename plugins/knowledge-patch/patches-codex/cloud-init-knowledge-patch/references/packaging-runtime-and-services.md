# Packaging, Runtime, and Service Integration

## Runtime and build compatibility

### Python 3.8 support removed (26.1)

Cloud-init 26.1 drops support for Python 3.8. Move deployments and build environments still on 3.8 to a supported Python version before upgrading.

### BSD builds (26.1)

The Meson build supports BSD.

### OpenBSD Meson builds (26.2)

The Meson build now supports OpenBSD.

## Template and mount handling

### Sandboxed Jinja templates (26.2)

Cloud-init now renders Jinja templates in a sandbox, which can reject operations that existing custom templates rely on.

### Special characters in fstab mount paths (26.2)

The `mounts` module now escapes special characters in mount paths when writing `/etc/fstab`, so paths containing spaces can be represented correctly.

## Provisioning modules and package sources

### openEuler subscription module support (26.1)

The `cc_rh_subscription` module no longer supports openEuler.

### Rocky Linux CA certificates (26.1)

The `ca_certs` cloud-config module can now manage CA certificates on Rocky Linux.

### Amazon Linux repositories and CA certificates (26.2)

Amazon Linux now supports the `yum_add_repo` and `ca_certs` cloud-config modules for configuring repositories and trusted CA certificates during provisioning.

### Alpine APK mirror (26.2)

Cloud-init now uses the Alpine CDN as its default APK mirror.

### Debian Bullseye backports (26.2)

Cloud-init changes the backports suite it selects when configuring APT sources on Debian Bullseye.

## Service and device integration

### Existing LXD snap installations (26.1)

On Ubuntu Plucky and newer, cloud-init uses `snap list lxd` to check for an existing LXD snap and installs it only when the check reports it is absent.

### RHEL SSH key-generation configuration (26.1)

Cloud-init preserves local changes to `disable-sshd-keygen-if-cloud-init-active.conf` on RHEL.

### Raspberry Pi provisioning (26.1)

Raspberry Pi support adds keymap settings, USB gadget support, and a systemd network service template. Fallback network configuration is disabled and the Raspberry Pi APT mirror configuration was removed.
