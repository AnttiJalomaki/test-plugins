# RTT, embedded tests, and semihosting

## RTT output and input

### Target output redirection

(0.28.0) `probe-rs run` and `probe-rs attach` accept `--target-output-file` for a file or named pipe. For example, `probe-rs run --target-output-file target.log firmware.elf` writes target output to `target.log`.

### RTT in the debug CLI

(0.32.0) `probe-rs debug` reads RTT output by default. Pass `--no-rtt` to disable reads or use the debugger command `rtt write 0 status` to send `status` to down channel 0.

### defmt output format

(0.28.0) Decoded defmt messages now use a single line by default. Select the `twoline` log format for the previous layout.

### defmt messages larger than the RTT buffer

(0.28.0) The defmt decoder can now read messages that exceed the size of the RTT buffer.

### RTT timestamps

(0.30.0) Use `probe-rs run --no-timestamps firmware.elf` to suppress timestamps for String and defmt output. The flag also works with `probe-rs attach`, and the per-channel `show_timestamps` setting now applies to String channels in the DAP server and `cargo embed`.

## RTT channels and control blocks

### RTT channel names and modes

(0.28.0) The CLI prints RTT channel names when multiple channels are present. Embedded test runs now preserve the configured channel modes.

### RTT fields on 64-bit targets

(0.31.0) RTT flag and offset fields stay 32 bits wide on 64-bit targets. Account for these widths when reading channel metadata.

### RTT control block validation

(0.26.0) RTT integrity checks now reject more partially corrupted control blocks.

### RTT pointer validation

(0.27.0) Corrected RTT pointer validation prevents false corrupted-control-block errors for valid pointers.

### RTT polling with a known control-block location

(0.29.0) When the RTT control block location is known in advance, probe-rs now polls RTT on the associated core.

### RTT across embedded test resets

(probe-rs-changelog-current) In 0.32.0, target resets between `embedded-test` cases preserve RTT control block integrity.

## Embedded test discovery and execution

### Ignored embedded tests

(0.26.0) The embedded test runner now accepts the libtest flags `--ignored` to run only ignored tests and `--include-ignored` to run both ignored and regular tests.

### Embedded test discovery from ELF

(0.30.0) probe-rs can read `embedded_test` test cases directly from the ELF file.

### Embedded tests from the debug console

(0.31.0) Use `test` in the debug console to run tests when debugging firmware built with `embedded-test`.

## Semihosting commands and files

### Semihosting ERRNO

(0.28.0) probe-rs accepts the semihosting `ERRNO` command and ignores it.

### Semihosting file option

(0.30.0) The CLI accepts `--semihosting-file`. The debugger now handles some semihosting calls during a debug session.

### Semihosting file truncation

(0.32.0) Semihosting file opens that do not require write access preserve the existing contents.
