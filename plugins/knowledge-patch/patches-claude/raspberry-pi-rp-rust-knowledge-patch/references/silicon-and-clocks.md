# RP2350 silicon identification, reliability, and clocks

## A4 production and part identification

RP2350A and RP2350B moved to A4 mass production in July 2025, and the earlier
steppings reached end of life. Identify A4 by the suffix on the part number
printed on the chip (`rp2350-a4`).

## Pico SDK requirement

Use Pico SDK 2.1 or later for firmware targeting A4 (`rp2350-a4`).

## PICOBOOT package identification

On A3 and A4, `PICOBOOT GET_INFO` reports the actual `PACKAGE_SEL` value
(erratum 23; `rp2350-a4`).

## USB status and OTP read reliability

A4 inherits the A3 mitigations for USB status synchronization and OTP
row-read corruption during `USB_OTP_VDD` disruption
(errata 12 and 16; `rp2350-a4`).

## Clock reset defaults

In the A4 clock guidance (`rp2350-a4`):

- `ROSC.FREQA.DS0_RANDOM` and `ROSC.FREQA.DS1_RANDOM` reset to 1, enabling
  randomization of the first two drive stages.
- `CLOCKS.CLK_SYS_CTRL.SRC` resets to 1 (AUX).
- `CLOCKS.CLK_SYS_CTRL.AUXSRC` resets to 2 (ROSC).

## Early boot clock settings

Early boot changes the `clk_ref` divider from 1 to 5 and the ROSC divider
from 8 to 2. With the new reset defaults, these settings bring boot `clk_sys`
to about 48 MHz across all boot outcomes, including watchdog and POWMAN
vector boot (`rp2350-a4`).
