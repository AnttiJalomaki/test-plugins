# Autosteer Hardware Compatibility

Release-source attribution: `6.7.0-6.8.5`.

## Controller and actuator selection

### Hardware for guidance and control

A Windows tablet with a GNSS receiver and antenna can run lightbar guidance on its own. Standard autosteer adds the controller, actuator, feedback, switches, and the matching power or CAN interface, while the quickstart adds implement section or rate control through a separate machine-control module and firmware. [Hardware quickstart](https://docs.agopengps.com/hardware/hardware-quickstart-guide/)

### AIO board revision and form factor

The hardware guide recommends AIO v4.5 as the PCB baseline. Use the repo for the corresponding Standard or Micro v4 board artifacts and record the exact revision, population options, and artifact commit for the build. [Hardware quickstart](https://docs.agopengps.com/hardware/hardware-quickstart-guide/) · [Standard v4 PCB](https://github.com/AgOpenGPS-Official/Board_Teensy_AiO-Standard-v4) · [Micro v4 PCB](https://github.com/AgOpenGPS-Official/Board_Teensy_AiO-Micro-v4)

### AIO controller compatibility

Use a Teensy 4.1 for current AIO boards, which depend on its Ethernet hardware and pins. The controller reads the GNSS, IMU, and wheel-angle inputs and translates the requested steering angle into PWM or CAN output for the installed actuator. [Teensy 4.1 guide](https://docs.agopengps.com/hardware/Other-components/teensy-4.1/)

### Steer-ready CAN and PWM hardware

Use the dedicated vehicle-specific CAN board and message set for a steer-ready CAN installation. DIY electric steering-wheel motors and add-on PWM hydraulic valves commonly use an AIO 4.x, a Cytron driver, a wheel-angle sensor, and a BNO085. [Steering options](https://docs.agopengps.com/hardware/steering-options/) · [Hardware quickstart](https://docs.agopengps.com/hardware/hardware-quickstart-guide/)

### Motorized wheel and integrated valve options

The steering options also include a Keya motorized wheel and a Danfoss integrated steering valve. The Keya wheel can run without a separate Cytron driver. [Steering options](https://docs.agopengps.com/hardware/steering-options/) · [Hardware quickstart](https://docs.agopengps.com/hardware/hardware-quickstart-guide/)

## Firmware selection and configuration

### Boards firmware paths

Find current AIO firmware and layouts in `TeensyModules`, older Nano steering and machine-control firmware in `ArduinoModules`, and CAN and receiver projects in `CANBUS` and `Ublox F9P`. Identify installed firmware by its path and commit in `Boards`, which has no GitHub release series. [Boards repository](https://github.com/AgOpenGPS-Official/Boards)

### Config-O-Matic and manual firmware setup

Use Config-O-Matic for guided Teensy configuration and retain the generated options with the source commit. For manual setup, select the latest applicable code from the support folder, since the filenames and versions in the guide's screenshots can lag. [Teensy 4.1 guide](https://docs.agopengps.com/hardware/Other-components/teensy-4.1/)

## Receivers, antennas, and attitude sensors

### GNSS module and footprint selection

Choose the ZED-F9P variant of SimpleRTK2B when following the F9P setup, or use the documented UM982 option. Match the receiver's Standard or Micro interface to the PCB footprint. [GNSS module guide](https://docs.agopengps.com/hardware/Other-components/gps-modules-standard-or-micro/)

### Dual-antenna spacing and roles

The dual-antenna setup derives heading and attitude from the antennas and can operate without a separate IMU. The guide recommends at least 150 cm of separation and requires the physical antenna positions and receiver roles to agree with the receiver profile and software settings. [GNSS module guide](https://docs.agopengps.com/hardware/Other-components/gps-modules-standard-or-micro/) · [IMU guide](https://docs.agopengps.com/hardware/Other-components/imu-inertial-measurement-unit/)

### ANN-MB antenna mounting

Mount an ANN-MB-style antenna on a metal ground plane. [Antenna guide](https://docs.agopengps.com/hardware/Other-components/Choosing-an-Antenna/)

### Single-antenna IMU orientation

The guide recommends the BNO085 for single-antenna setups and lists the TM171 as under test. Mount the BNO085 upright with X or Y aligned to vehicle travel, then match the software rotation (0°, 90°, 180°, or 270°) and inversion to the installation. [IMU guide](https://docs.agopengps.com/hardware/Other-components/imu-inertial-measurement-unit/)

## Wiring, power, and steering checks

### AIO pins 18 and 19

On AIO v2, pins 18 and 19 carry a second CAN channel. On v4, pin 18 is the Cytron supply input and pin 19 is unconnected. [AIO pinout](https://docs.agopengps.com/hardware/boards/all-in-one-boards/AIO-Board-Pinout/)

### AIO electrical limits

Fuse the 12 V battery input and limit the 12 V auxiliary output to 1 A. Direct Teensy `A12`–`A14` connections are unprotected, so check the voltage domain and protection before connecting vehicle circuits. [AIO pinout](https://docs.agopengps.com/hardware/boards/all-in-one-boards/AIO-Board-Pinout/)

### Independent steering disengagement

AgOpenGPS automatic control has no built-in safety limits, so provide an independent physical disengagement path. Verify steering direction and limits at low energy with the actuator unloaded or the wheels safely clear. [Software warning](https://docs.agopengps.com/software/01.-What-is-AgOpenGPS/)

### Smart WAS zero calibration

Use Smart WAS to zero the wheel-angle sensor from 6.8.2 onward. 6.8.3 corrects its behavior with an inverted sensor.
