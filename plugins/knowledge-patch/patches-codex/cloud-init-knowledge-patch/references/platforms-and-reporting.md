# Platforms and Reporting

## Platform detection and support

### LXD platform detection on s390x (26.1)

Cloud-init can now detect LXD on s390x guests.

### Tilaa platform detection (26.1)

Cloud-init now detects the Tilaa cloud platform.

### Azure Linux 4.0 (26.2)

Cloud-init now supports Azure Linux 4.0.

## Root device detection

### Oracle iSCSI root detection with dracut (26.2)

On Oracle images using dracut, cloud-init can now detect an iSCSI root through the iSCSI Boot Firmware Table (iBFT).

## Reporting and boot analysis

### Duration on reporting finish events (26.1)

Cloud-init reporting now includes the elapsed duration on finish events.

### Analyze boot exit status (26.2)

The `analyze_boot` handler for `cloud-init analyze boot` now returns an integer exit code.
