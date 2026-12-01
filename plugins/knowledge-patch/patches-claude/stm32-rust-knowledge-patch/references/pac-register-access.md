# PAC Register Access

The PAC guidance in this reference is from `0.16.0-pacs`.

## Data access widths

### QUADSPI data register

Choose `dr8()`, `dr16()`, or `dr()` on the QUADSPI register block for an
8-, 16-, or 32-bit data access, respectively.

```rust
let byte: u8 = qspi.dr8().read().bits();
```

### 16-bit register definitions

Affected IWDG, WWDG, USART/UART, SPI, and I2C registers use 16-bit
definitions. SPI also exposes the byte-width `DR8` data-register view.

### G0B1 and G0C1 timer widths

G0B1 models TIM4 as a 16-bit timer and limits `ARR` to 16 bits on its 16-bit
timers. TIM3 capture/compare registers are 16-bit on both G0B1 and G0C1.

## Indexed fields, registers, and channel clusters

### Register field arrays

Affected ADC, GPIO, CAN, DSI, EXTI, SAI, DMA, and TIM fields are grouped into
indexed field arrays. This includes ADC field arrays on C0, G0, and WL.

### Peripheral register arrays

DAC channels, RTC alarms, and DMAMUX registers use arrays, as do F4 SDIO
response registers. H5 GPIO and H5/U5 GTZC also gain register arrays.

### USB endpoint array

On C0, G0, H5, and U0, access `CHEP0R` through `CHEP7R` through the USB
endpoint register array by endpoint index.

### DMA channel clusters

HPDMA groups channel registers into `CH` and `CH2D` clusters. GPDMA on H5
and U5 also groups registers into per-channel clusters.

## Typed register field values

USART and TIM gain field enums, as do ADC on L4/L5/G0/H5/WB, SPI on
G4/U5/H7+, and RCC and SYSCFG on G0/WB.

Enums are also added for AES, CRC, DAC, DCMI, DFSDM, RNG, OCTOSPI, TAMP,
LTDC, TSC, FMC/FSMC, CRS, and PSSI.

## Clearing flags and selecting channels on G0

### DMA flag clearing

DMA `IFCR` is write-only. Use a write to clear flags.

### USB interrupt and endpoint flags

Interrupt flags in `ISTR` are write-zero-to-clear. Endpoint flags in
`CHEPR` use write-zero-to-clear or write-one-to-toggle semantics, depending
on the flag.

### ADC channel selection

`ADC.CHSELR1` exposes separate one-bit channel fields in place of the
combined `CHSEL` field.

## FLASH option-control registers

F2, F4, and F7 FLASH definitions add `OPTCR`, `OPTCR1`, and `OPTCR2`.

## F1, F2, and F4 UART prescaler

UART register definitions add `PSC` in `GPTR` and share identical register
definitions with USART1.

## G4 USART, DAC, and comparator definitions

G4 adds the USART v2C and DAC definitions and groups COMP registers into an
array. The USART baud-rate register `BRR` has a merged field.

## U5 peripheral and register layout

U5 adds ADC, DMA2D, EXTI, FMC, GPIO, I2C, OCTOSPI, PWR, and RCC definitions.
U5 also strips prefixes from generated register names and groups MDF
registers into clusters.
