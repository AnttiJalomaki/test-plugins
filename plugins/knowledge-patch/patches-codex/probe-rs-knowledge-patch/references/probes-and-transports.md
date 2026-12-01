# Probe selection, transports, and drivers

## Selecting and enumerating probes

### Selecting probes without serial numbers

(0.26.0) Use `VID:PID:` to select a debug probe that has no serial number. Keep the trailing colon, as in `1234:5678:`.

### Probe selector string serialization and deserialization

(0.28.0) `DebugProbeSelector` can deserialize directly from a string such as `"0483:374b"`.

(probe-rs-changelog-current) Starting in 0.30.0, `DebugProbeSelector` serializes as a selector string such as `"0483:374b"`. Decode serialized probe options using that string representation.

### Probe selectors and FTDI channels

(0.32.0) Use `FromStr` for string-to-`DebugprobeSelector` conversions affected by the removed conversion traits. FTDI selectors use the interface suffix in `--probe VID:PID-INTERFACE` as the channel index, so `--probe 0403:6010-1` selects channel B, with indices 0 through 3 corresponding to A through D.

### Filtered probe enumeration

(0.28.0) Pass a device selector to `ProbeLister::list` or `Lister::list`. Probe factories can override `ProbeFactory::list_probes_filtered`, which defaults to `list_probes`, and can test a selector with `DebugProbeSelector::matches_probe`.

### Probe selection for target tests

(0.29.0) Add `--probe <selector>` to your `target-gen test` invocation to choose the debug probe.

### Probes with multiple interfaces

(0.31.0) probe-rs can connect through probes that expose multiple interfaces.

### Autodetection on SWD connections

(0.32.0) During chip autodetection, RISC-V and Xtensa detection errors are treated as a miss for that architecture. This lets detection proceed on SWD connections, including those using a probe that also supports JTAG.

## Implementing probe access and scan chains

### JTAG probe access

(0.28.0) Obtain the JTAG interface with `Probe::try_as_jtag_probe`. JTAG-specific operations were removed from `Probe` and `DebugProbe`.

### JTAG sequences and trait migration

(0.28.0) Rename `JTAGAccess` to `JtagAccess` and call `select_target` on that trait, where it moved from `RawJtagIo`. Use `JtagAccess::raw_sequence` with `probe_rs::probe::JtagSequence` for raw sequences, and replace `JtagChainItem` with `ScanChainElement`.

(0.30.0) `JtagSequence` fields are now public, so library callers can construct and inspect raw JTAG sequences directly.

### Manual JTAG scan chains

(0.32.0) Pass `--scan-chain` to `probe-rs info` for a manual override, or set `force_scan_chain: true` in the target YAML JTAG configuration to use its specified chain without auto-detection. Library callers use `JtagAccess::set_expected_scan_chain()` to supply an expected chain, while `set_scan_chain()` sets the actual chain.

### SWD probe interface

(0.28.0) Custom SWD implementations now receive a single stream of enum values in place of separate bit streams.

### Concrete probe conversion

(0.28.0) Replace `Probe::try_into_jlink` with `try_into()` and specify the desired concrete type. `DebugProbe` now implements `Any` and its J-Link-specific conversion method was removed.

## CMSIS-DAP

### CMSIS-DAP v1 Cargo feature

(0.30.0) Enable the `cmsisdap_v1` feature when building probe-rs with CMSIS-DAP v1 support. This feature gates the `hidapi` dependency.

### CMSIS-DAP

(0.28.0) CMSIS-DAP probes can connect to RISC-V and Xtensa targets. For JTAG they also support the nTRST pin and deassert it during initialization.

### CMSIS-DAP transfers on JTAG chains

(0.31.0) CMSIS-DAP now passes the selected JTAG TAP index to `DAP_Transfer` and `DAP_TransferBlock` requests, so memory and register transfers can address the selected TAP.

### CMSIS-DAP transfer faults during reset

(probe-rs-changelog-current) probe-rs 0.30.0 removed automatic retries for CMSIS-DAP transfer faults, fixing reset behavior on i.MX RT6xx targets.

## Black Magic probes

### Black Magic Probe reinitialization

(0.27.0) The Black Magic Probe connection can be reinitialized. Reinitialization reruns the full initialization with the original debug sequence.

### Black Magic Probe

(0.28.0) Black Magic Probe connections support DPv3 and multidrop.

### Black Magic Probe target power

(0.30.0) Reset through a Black Magic Probe preserves the target power setting.

### Black Magic Debug ADIv6

(0.32.0) Black Magic Debug probes now support ADIv6 targets.

## Other probe drivers and firmware

### SiFli UART debug probes

(0.28.0) probe-rs can connect through SiFli UART debug probes.

### Glasgow Interface Explorer

(0.30.0) probe-rs supports Glasgow Interface Explorer over SWD. Use interface firmware implementing protocol version `probe-rs,v01`.

### CH347 debug probes and variants

(0.30.0) probe-rs can connect through CH347 probes.

(0.31.0) Both CH347T and CH347F probes can be opened.

### Digilent HS1 and tunneled JTAG

(0.31.0) probe-rs can use onboard Digilent HS1 probes. The RISC-V tunneled JTAG transport works with affected probes, including the HS1.

### Raspberry Pi Debug Probe firmware

(0.30.0) Older Raspberry Pi Debug Probe firmware now causes an explicit outdated-firmware error. Update the probe firmware if that error appears.

### ESP-PROG-2 recognition

(0.32.0) probe-rs now recognizes ESP-PROG-2 probes.

### J-Link pin control and Infineon BootROM attachment

(0.32.0) J-Link probes can drive SWCLK/TCK and SWDIO/TMS through `swj_pins`. The Infineon TLE98xx/TLE99xx BootROM debug-entry sequence enables attachment and flashing for supported TLE987x and TLE988x/TLE989x targets.

## Linux access and connection diagnostics

### Linux SWD drivers and probe permissions

(0.32.0) The `probe-rs-linux` plugin provides `linuxgpiod` for GPIO bit-banged SWD and `linuxspidevswd` for spidev SWD with PICO and POCI connected through a resistor. Linux probe listings now mark detected probes that cannot be opened because of permissions as inaccessible.

### Linux USB power cycling

(probe-rs-changelog-current) probe-rs 0.32.0 can cycle USB power on Linux.

### ST-Link USB configuration errors

(0.31.0) When a probe's USB configurations are inaccessible, ST-Link initialization returns an error.

### Unresponsive debug ports

(probe-rs-changelog-current) A debug-port read with a disconnected or unpowered target now reports `no target responded`. The error points to the connection, target power, or wiring.

### APv2 target selected on a DPv1 connection

(probe-rs-changelog-current) Selecting a target that uses APv2 addresses, such as the RP2350, returns an error when the connected target only supports DPv1.
