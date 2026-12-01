# RP2350 boot architecture, validation, and security

## Architecture auto-detection

The boot ROM can detect the architecture of a second-stage binary and reboot
into the matching mode. The chosen mode enables either the Cortex-M33 pair
or the Hazard3 RISC-V pair (`rp2350-a2`).

## Firmware requiring the accelerator or TrustZone

Target Cortex-M33 for firmware that relies on the hardware double-precision
floating-point accelerator or Arm TrustZone (`rp2350-a2`).

## Signed boot key provisioning

Store the public key's hash in the chip's 8 KB of antifuse OTP and sign the
boot binary with the matching private key. With signed boot enabled, the
device boots only binaries whose signature verifies against a provisioned
key (`rp2350-a2`).

## Trusted Firmware-M support

RP2350 is the reference hardware platform for Trusted Firmware-M 2.1.0 LTS,
a starting point for Cortex-M33 firmware that uses TrustZone (`rp2350-a2`).

## UF2 installation with flash partition tables

A4 supports drag-and-drop UF2 installation on chips configured with
partition tables, inheriting the A3 fix (erratum 10; `rp2350-a4`).

## Boot image validation

A4 rejects `LOAD_MAP` entries whose sizes are not word-aligned
(erratum 25; `rp2350-a4`).

A4 inherits the A3 fixes that allow a valid `IMAGE_DEF` following an
explicitly invalid one to boot and make the parser fail cleanly on a
malformed lollipop block loop (errata 13 and 22; `rp2350-a4`).

## Flash partition slot ECC

A4 fixes the permanent boot failure triggered by an invalid ECC bit pattern
in `FLASH_PARTITION_SLOT_SIZE` (erratum 18; `rp2350-a4`).

## Boot ROM flash CS1 selection

On A3 and A4, `connect_internal_flash()` uses the CS1 pin configured in
`FLASH_DEVINFO` (erratum 14; `rp2350-a4`).

## Boot ROM OTP permissions

A4 inherits the corrected access checks for OTP pages 62 and 63 in
`otp_access()` (erratum 15; `rp2350-a4`).

## Reboot with forced-off blocks

A4 inherits the A3 fix for reboots that halt with certain `FRCE_OFF` bits set
(erratum 19; `rp2350-a4`).

## Boot ROM security mitigations

A4 includes A3's fault-injection mitigations for signed boot and OTP
confidentiality, plus an additional A4 mitigation for signed boot
(errata 20, 21, and 24; `rp2350-a4`).

The boot ROM disables RCP random delays to mitigate a side channel
(erratum 26; `rp2350-a4`).
