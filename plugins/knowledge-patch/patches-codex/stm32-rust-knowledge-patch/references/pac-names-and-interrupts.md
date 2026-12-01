# PAC name migrations and interrupt definitions

All guidance in this file is from PAC batch `0.16.0-pacs`.

## Timer, watchdog, and HRTIM names

### Timer and watchdog field names

Timer `TS` and `SMS` field names are corrected, and C0, G0, and H5 have corrected field names in `CCMR1_Output`. The `KEY` variants in `IWDG_KR` have new names.

### HRTIM register and field names

HRTIM drops timer-block suffixes from register and field names, defines timer events per block, and adds enums for H7 and G4. H7 drops the `DLL` definition.

## F1 CAN names and G0 core peripheral access

### F1 CAN peripheral names

F101 and F102 drop CAN from the PAC. F103 drops `CAN2` and renames `CAN1` to `CAN`.

### G0 Cortex-M0+ core peripherals

Use the `cortex-m` crate to access Cortex-M0+ core peripherals on G0. G0 PACs have removed their own core peripheral definitions.

## G0 field, peripheral, and interrupt migrations

### G0 clock divider and EXTI enums

Use `Div4` in place of `Div3` for the corrected `HSIDIV` variant. `EXTICR2` through `EXTICR4` also gain value enums.

### G030, G031, and G041 peripheral and interrupt names

`DMA` becomes `DMA1`, and its `DMA1_Channel_4_5_DMAMUX` interrupt replaces `DMA_Channel4_5_6_7` from DMAMUX. The `PVD` interrupt moves from EXTI to PWR, and `ITLINE` registers move from `SYSCFG_ITLINE` to `SYSCFG`.

### G050, G051, and G061 register and interrupt names

USART `CR1` uses `RXNEIE` and `TXEIE` in place of `RXFNEIE` and `TXFNEIE`, and G051/G061 drop register-name prefixes in LPTIM1 and LPTIM2. Use DMA1's `DMA1_Channel_4_5_6_7_DMAMUX` in place of DMAMUX's `DMA1_Channel4_5_6_7_DMAMUX_DMA2_Channel1_2_3_4_5`.

### G070, G071, and G081 peripheral and interrupt names

`DMA` becomes `DMA1`, and its `DMA1_Channel_4_5_6_7_DMAMUX` interrupt replaces `DMA_Channel4_5_6_7` from DMAMUX. G071/G081 split `SYSCFG_VREFBUF` into `SYSCFG` and `VREFBUF`, and the three devices drop nonexistent `HWCFG*`, `VERR`, `IPIDR`, and `SIDR` registers from ADC, RTC, and TAMP.

### G0B0 interrupt names

DMA1's `DMA1_Channel_4_5_6_7_DMAMUX_DMA2_Channel1_2_3_4_5` replaces DMAMUX's `DMA_Channel4_5_6_7`. The interrupt names `I2C2` and `TIM3` change to `I2C2_I2C3` and `TIM3_TIM4`, respectively.

### G0B1 and G0C1 peripheral and interrupt definitions

Both devices gain SYSCFG and DMA interrupt entries and drop the `TIM6_DAC` interrupt.

## G4 interrupt mapping and reset values

### G4 interrupt mapping and SPI reset state

The FDCAN interrupt numbers are corrected after being swapped. The SPI4 `CR1` and `CR2` reset values are also corrected after being swapped.

## H7 and MP1 naming

### H7 RCC and FLASH names

The USB OTG field names in RCC are unified and invalid fields are removed. FLASH definitions on dual-core H7 parts use the same naming as single-core parts.

### MP1 peripheral names

MP1 removes prefixes from generated peripheral names.
