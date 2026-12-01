# USB descriptors and device classes

Version numbers below refer to `embassy-usb` unless another crate or dependency is named explicitly.

## Descriptors and composite defaults

### Composite USB defaults

`embassy-usb` 0.4.0 defaults `composite_with_iads` to `true`, `device_class` to `0xEF`, `device_sub_class` to `0x02`, and `device_protocol` to `0x01`. Set the fields explicitly if the host expects different descriptor values.

### USB version, qualifier, and BOS descriptors

`embassy-usb` 0.4.0 makes the advertised USB version configurable and supports device qualifier descriptors. Pass a zero-length `bos_descriptor_buf` when the device uses no BOS descriptors.

## Audio, debug, serial, HID, and firmware update classes

### USB audio and isochronous endpoints

`embassy-usb` 0.4.0 adds USB Audio Class 1 and isochronous endpoint support. In 0.5.0, UAC1 starts unmuted.

### CMSIS-DAP v2 USB class

`embassy-usb` 0.5.0 provides a CMSIS-DAP v2 USB class for debug probe firmware.

### CDC ACM async I/O and receive cancellation

`embassy-usb` 0.5.0 adds `embedded-io-async` trait implementations for CDC ACM. In 0.6.0, dropping a pending `BufferedReceiver` future and starting another read no longer replays data.

### USB HID boot protocol

`embassy-usb` 0.6.0 supports HID Boot Protocol Mode for hosts that request boot keyboard or mouse reports. This release uses `usbd-hid` 0.9.0, which matters when passing HID types from a direct dependency.

### Standalone USB DFU and failure reporting

`embassy-usb` 0.6.0 provides a standalone DFU class and a way to signal firmware errors. Implement `dfu_mode::Handler::start` with a `Result` so it can report a failed start.
