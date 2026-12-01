# PAC register widths, layouts, and field semantics

All guidance in this file is from PAC batch `0.16.0-pacs`.

## Register access widths

### 16-bit register definitions

Affected IWDG, WWDG, USART/UART, SPI, and I2C registers now use 16-bit definitions. SPI also exposes the byte-width `DR8` view of the data register.

### QUADSPI data register access widths

Choose `dr8()`, `dr16()`, or `dr()` on the QUADSPI register block for an 8-, 16-, or 32-bit data access, respectively.

```rust
let byte: u8 = qspi.dr8().read().bits();
```

### G0B1 and G0C1 timer register widths

G0B1 models TIM4 as a 16-bit timer and limits the `ARR` field to 16 bits on its 16-bit timers. TIM3 capture/compare registers are 16-bit on both G0B1 and G0C1.

## Arrays, clusters, and field layouts

### Indexed register fields

Affected ADC, GPIO, CAN, DSI, EXTI, SAI, DMA, and TIM fields are grouped into indexed field arrays. This includes ADC field arrays on C0, G0, and WL.

### Indexed peripheral registers

DAC channels, RTC alarms, and DMAMUX registers now use arrays, as do the SDIO response registers on F4. H5 GPIO and H5/U5 GTZC also gain register arrays.

### USB endpoint register arrays

On C0, G0, H5, and U0, access `CHEP0R` through `CHEP7R` through the USB endpoint register array by endpoint index.

### DMA channel clusters

HPDMA groups channel registers into `CH` and `CH2D` clusters. GPDMA on H5 and U5 also groups registers into per-channel clusters.

### G4 USART, DAC, and comparator definitions

G4 adds the USART v2C and DAC definitions and groups COMP registers into an array. The USART baud-rate register `BRR` now has a merged field.

### G0 ADC channel selection

`ADC.CHSELR1` exposes separate one-bit channel fields in place of the combined `CHSEL` field.

## Typed values and flag writes

### Typed register field values

USART and TIM gain field enums, as do ADC on L4/L5/G0/H5/WB, SPI on G4/U5/H7+, and RCC and SYSCFG on G0/WB. The release also adds enums for AES, CRC, DAC, DCMI, DFSDM, RNG, OCTOSPI, TAMP, LTDC, TSC, FMC/FSMC, CRS, and PSSI.

### G0 DMA flag clearing

DMA `IFCR` is write-only. Use a write to clear flags.

### G0 USB interrupt and endpoint flags

The interrupt flags in `ISTR` are write-zero-to-clear. Endpoint flags in `CHEPR` use write-zero-to-clear or write-one-to-toggle semantics, depending on the flag.
