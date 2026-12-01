# RP2350 Boot and Security

## Architecture selection

### Boot architecture auto-detection (rp2350-a2)

The boot ROM can detect the architecture of a second-stage binary and reboot
into the matching mode. The chosen mode enables either the Cortex-M33 pair
or the Hazard3 RISC-V pair.

### RISC-V feature limits (rp2350-a2)

Target Cortex-M33 for firmware that relies on the hardware double-precision
floating-point accelerator or Arm TrustZone.

## Signed boot and TrustZone

### Signed boot key provisioning (rp2350-a2)

Store the public key's hash in the chip's 8 KB of antifuse OTP and sign the
boot binary with the matching private key. With signed boot enabled, the
device boots only binaries whose signature verifies against a provisioned key.

### Trusted Firmware-M support (rp2350-a2)

RP2350 is the reference hardware platform for Trusted Firmware-M 2.1.0 LTS,
a starting point for Cortex-M33 firmware that uses TrustZone.

### Boot ROM security mitigations (rp2350-a4)

A4 includes A3's fault-injection mitigations for signed boot and OTP
confidentiality, plus an additional A4 mitigation for signed boot
(errata 20, 21, and 24). The boot ROM disables RCP random delays to mitigate
a side channel (erratum 26).

## Flash installation and boot image validation

### UF2 with flash partition tables (rp2350-a4)

A4 supports drag-and-drop UF2 installation on chips configured with partition
tables, inheriting the A3 fix (erratum 10).

### Boot image validation (rp2350-a4)

A4 rejects `LOAD_MAP` entries whose sizes are not word-aligned (erratum 25).
It also inherits the A3 fixes that allow a valid `IMAGE_DEF` following an
explicitly invalid one to boot and make the parser fail cleanly on a
malformed lollipop block loop (errata 13 and 22).

### Flash partition slot ECC (rp2350-a4)

A4 fixes the permanent boot failure triggered by an invalid ECC bit pattern
in `FLASH_PARTITION_SLOT_SIZE` (erratum 18).

### Boot ROM flash CS1 selection (rp2350-a4)

On A3 and A4, `connect_internal_flash()` uses the CS1 pin configured in
`FLASH_DEVINFO` (erratum 14).

## OTP access and reboot behavior

### Boot ROM OTP permissions (rp2350-a4)

A4 inherits the corrected access checks for OTP pages 62 and 63 in
`otp_access()` (erratum 15).

### Reboot with forced-off blocks (rp2350-a4)

A4 inherits the A3 fix for reboots that halt with certain `FRCE_OFF` bits
set (erratum 19).
