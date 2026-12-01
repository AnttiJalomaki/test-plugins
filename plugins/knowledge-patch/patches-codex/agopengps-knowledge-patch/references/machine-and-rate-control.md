# Machine and Rate Control

## Sections and machine messages

### Switch-based section control

Source batch: `6.7.0-6.8.5`.

6.7.0 changed section control to a switch-based design. From 6.8.1 onward, sections are processed at a fixed 10 Hz cadence, which is the rate to use when diagnosing switching delays.

### Machine nudge command

Source batch: `6.7.0-6.8.5`.

6.7.0 adds custom AgOpenGPS PGN `222` for the machine nudge command.

### Machine-control UDP messages

Decode these custom PGNs using the AgOpenGPS UDP protocol and the matching firmware for framing, field offsets, scaling, byte order, and checksums. [AgOpenGPS 6.8.3 PGN protocol](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.3/docs/pgn-protocol.md)

- `239` exchanges normal machine and section commands.
- `238` carries machine configuration.
- `236` carries relay configuration.
- `235` carries machine or tool dimensions.
- `229` carries extended section control with a 64-bit section state and tool-speed values.
- `228` handles rate-control exchange.

AgOpenGPS 6.8.x can represent up to 64 equal-width sections. Check the installed controller’s physical output count when mapping sections to relays.

## Machine and rate-controller boards

### Arduino Nano machine board

The Nano machine board can connect over Ethernet or USB. For Ethernet, use the sketch and ENC28J60/EtherCard support files in `ArduinoModules/UDP/Machine_UDP_v5`, and record their source commit alongside the board revision and wiring because the folder tracks `main` without its own release. [Machine Board documentation](https://docs.agopengps.com/hardware/boards/Implement-Boards/Machine-Board/) · [Machine_UDP_v5 source](https://github.com/AgOpenGPS-Official/Boards/tree/main/ArduinoModules/UDP/Machine_UDP_v5)

### Nano RC12-3

`Nano/RC12-3` is a through-hole, self-assembled Arduino Nano design with an ENC28J60 Ethernet shield and an onboard Cytron interface. It supports one or two rate channels, connects to an external relay module, and has work- and pressure-switch inputs. [Rate_Control board repository](https://github.com/AgOpenGPS-Official/Rate_Control)

### Teensy 4.1 RC11-2

`Teensy/RC11-2` uses Teensy Ethernet and an onboard Cytron interface, with two rate channels and eight sections on 12 V SPDT relay outputs. The surface-mount board has one filtered analog pressure input, two optically isolated pulse inputs, a work-switch input, CAN, and 3.3 V I2C/Qwiic expansion that supports RelayDriver5. [Rate_Control board repository](https://github.com/AgOpenGPS-Official/Rate_Control)

### ESP32 RC15

`ESP32/RC15` has two rate channels, 7–14 section outputs, reversible motor drivers, four 5 V analog inputs or two differential inputs, two optically isolated pulse inputs, RS-485, and 3.3 V I2C expansion. Record whether and how the optional W5500 Ethernet interface is populated. [Rate_Control board repository](https://github.com/AgOpenGPS-Official/Rate_Control)

### Rate-controller firmware

Use the `SK21/AOG_RC` firmware linked from `Rate_Control` and record the compatible firmware commit with the PCB revision. Match connector assignments and configuration constants to the specific RC11, RC12, or RC15 board. [Rate_Control board repository](https://github.com/AgOpenGPS-Official/Rate_Control)

## ISOBUS Task Controller

### ISOBUS Task Controller

Source batch: `6.7.0-6.8.5`.

From 6.8.2 onward, launch the Task Controller through AgIO. It exchanges data with AgOpenGPS over the existing UDP channel using custom PGNs. [PGN protocol](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.3/docs/pgn-protocol.md)

### ISOBUS section control and implement status

Assign each physical output to a single controller when using Task Controller-managed sections. The Task Controller supports multiple CAN adapter drivers, field-name exchange, process-data variables, and file logging, and it can report zero sections when no implement is connected. [AgOpenGPS 6.8.2 release notes](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/tag/6.8.2)

### ISOBUS section coverage

Source batch: `2026-08-agopengps-release-notes`.

6.8.6 corrects section coverage painting while the ISOBUS Task Controller is active.
