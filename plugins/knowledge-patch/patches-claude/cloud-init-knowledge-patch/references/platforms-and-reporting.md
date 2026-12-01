# Platforms and Reporting

## Raspberry Pi provisioning

In 26.1, Raspberry Pi support adds keymap settings, USB gadget support, and
a systemd network service template. Fallback network configuration is disabled
and the Raspberry Pi APT mirror configuration was removed.

## LXD detection on s390x

Since 26.1, cloud-init can detect LXD on s390x guests.

## Tilaa platform detection

Since 26.1, cloud-init detects the Tilaa cloud platform.

## Azure Linux support

Since 26.2, cloud-init supports Azure Linux 4.0.

## Oracle iSCSI root detection with dracut

Since 26.2, on Oracle images using dracut, cloud-init can detect an iSCSI root
through the iSCSI Boot Firmware Table (iBFT).

## Reporting finish events

Since 26.1, cloud-init reporting includes the elapsed duration on finish events.

## Boot analysis exit status

Since 26.2, the `analyze_boot` handler for `cloud-init analyze boot` returns
an integer exit code.
