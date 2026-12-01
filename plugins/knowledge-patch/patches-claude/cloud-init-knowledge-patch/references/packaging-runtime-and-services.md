# Packaging, Runtime, and Service Integration

## Python runtime compatibility

Cloud-init 26.1 drops support for Python 3.8. Move deployments and build
environments still on 3.8 to a supported Python version before upgrading.

## Sandboxed Jinja templates

Since 26.2, cloud-init renders Jinja templates in a sandbox, which can reject
operations that existing custom templates rely on.

## Special characters in mount paths

Since 26.2, the `mounts` module escapes special characters in mount paths
when writing `/etc/fstab`, so paths containing spaces can be represented
correctly.

## Amazon Linux repositories and CA certificates

Since 26.2, Amazon Linux supports the `yum_add_repo` and `ca_certs` cloud-config
modules for configuring repositories and trusted CA certificates during
provisioning.

## Rocky Linux CA certificates

Since 26.1, the `ca_certs` cloud-config module can manage CA certificates
on Rocky Linux.

## openEuler subscription support

As of 26.1, the `cc_rh_subscription` module no longer supports openEuler.

## Alpine APK mirror

Since 26.2, cloud-init uses the Alpine CDN as its default APK mirror.

## Debian Bullseye backports

In 26.2, cloud-init changes the backports suite it selects when configuring
APT sources on Debian Bullseye.

## Existing LXD snap installations

Since 26.1, on Ubuntu Plucky and newer, cloud-init uses `snap list lxd` to check
for an existing LXD snap and installs it only when the check reports it is
absent.

## RHEL SSH key-generation configuration

Since 26.1, cloud-init preserves local changes to
`disable-sshd-keygen-if-cloud-init-active.conf` on RHEL.

## Meson builds on BSD

The Meson build supports BSD since 26.1 and OpenBSD since 26.2.
