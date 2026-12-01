# RP2350 Silicon and Clocks

## Production parts and firmware requirements

### A4 production transition (rp2350-a4)

RP2350A and RP2350B moved to A4 mass production in July 2025, and the earlier
steppings reached end of life. Identify A4 by the suffix on the part number
printed on the chip.

### Pico SDK minimum (rp2350-a4)

Use Pico SDK 2.1 or later for firmware targeting A4.

## GPIO pad behavior

### GPIO pad security mapping (rp2350-a4)

On QFN-60 parts, A4 inherits the A3 fix that makes `GPIO_NSMASK` control the
intended PADS registers (erratum 3).

### Bank 0 GPIO leakage (rp2350-a4)

A4 inherits the A3 fix for increased leakage current when a Bank 0 pad has
its input enabled. Review any external circuit added to work around that
leakage (erratum 9).

## Package reporting and USB/OTP reliability

### PICOBOOT package identification (rp2350-a4)

On A3 and A4, `PICOBOOT GET_INFO` reports the actual `PACKAGE_SEL` value
(erratum 23).

### USB status and OTP read reliability (rp2350-a4)

A4 inherits the A3 mitigations for USB status synchronization and OTP
row-read corruption during `USB_OTP_VDD` disruption (errata 12 and 16).

## Clock initialization

### Clock reset defaults (rp2350-a4)

`ROSC.FREQA.DS0_RANDOM` and `ROSC.FREQA.DS1_RANDOM` reset to 1, enabling
randomization of the first two drive stages.
`CLOCKS.CLK_SYS_CTRL.SRC` resets to 1 (AUX), and
`CLOCKS.CLK_SYS_CTRL.AUXSRC` resets to 2 (ROSC).

### Early boot clock settings (rp2350-a4)

Early boot changes the `clk_ref` divider from 1 to 5 and the ROSC divider
from 8 to 2. With the new reset defaults, these settings bring boot `clk_sys`
to about 48 MHz across all boot outcomes, including watchdog and POWMAN
vector boot.
