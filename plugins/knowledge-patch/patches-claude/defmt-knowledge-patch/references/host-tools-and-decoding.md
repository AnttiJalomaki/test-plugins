# Host tools and decoding

Source batches: `defmt-workspace-changelog-current`, `host-decoding-tools`,
and `2026-10-knurling-rs-defmt-release-notes`.
Changes described below as release-note updates come from the last batch.

## Output formatting

The decoder changes shipped with `defmt` 0.3.9 add optional one-line output
and render `defmt::println!` records without the log format.
`defmt-print` 1.1.0 adds the named options `--log-format=default` and
`--log-format=online`.

## Serial input and DTR

`defmt-print` 1.1.0 supports reading log data from a serial port and can assert
DTR when connecting.

## Explicit RTT address

Use `defmt-print` 1.1.0's `--set-addr` option to set the `_SEGGER_RTT` address
explicitly.

## Reload an ELF while printing

`defmt-print` 0.3.13 adds the `watch_elf` flag to reload the ELF file while
the process continues running.

## Finish a finite input stream

The release-note `defmt-print` update exits when its input reaches EOF, so a
script feeding it a finite stream can wait for the process to finish after
closing the input.

## Wire format compatibility

`defmt-print` 0.3.7 adds decoding support for wire format version 3. Use a
decoder with support for that wire format when reading firmware logs
encoded with it.

## Version-mismatch diagnostic

`defmt-decoder` 1.1.0 removes the `probe-run` reference from its version-mismatch
error. Check the decoder version used by your host tool when diagnosing the
error.

## Metadata from unmerged ELF sections

The decoder update accompanying `defmt` 1.2.0 can gather log metadata from
multiple unmerged defmt sections in a firmware ELF.

## Frame fragments and tables

`defmt-decoder` 1.1.0 exposes frame fragments through `Frame::fragments()` and
`Frame::display_fragments()`. `Table` and related types implement `Clone`,
`serde::Serialize`, and `serde::Deserialize`.

## Thread-safe stream decoders

With `defmt-decoder` 1.1.0, returned `StreamDecoder` objects have `Send + Sync`
bounds.
