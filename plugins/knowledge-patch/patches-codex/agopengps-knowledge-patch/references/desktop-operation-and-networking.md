# Desktop Operation and Networking

## Installation and operator setup

### Portable Windows installation

If Windows blocks the release ZIP, unblock it in the file's Properties dialog before extracting the full archive to a writable directory. Run `AgOpenGPS.exe` from the extracted directory. [Installation guide](https://docs.agopengps.com/software/02.-Install-AgOpenGPS-and-AgIO/)

### Vehicle and implement measurements

Enter the measured wheelbase, hitch length, and antenna offsets in the vehicle setup, and match the positioning and heading settings to the antenna arrangement. Match the implement hitch geometry, width, and section order to the attachment, since incorrect measurements can shift guidance or coverage even with an RTK-fixed position. [AgOpenGPS orientation](https://docs.agopengps.com/software/04.-AgOpenGPS-Orientation/)

### Operator hotkeys

Source batch: `6.7.0-6.8.5`.

6.8.0 provides hotkeys for operator actions.

## Communications diagnostics

### Standalone AgIO diagnostics

Launch AgIO on its own to isolate communications problems. First verify incoming NMEA and live position and fix indicators, then check for an active NTRIP connection and incoming correction bytes if using RTK, and finally verify the selected serial or UDP output and target module status. [Installation guide](https://docs.agopengps.com/software/02.-Install-AgOpenGPS-and-AgIO/) · [AgIO orientation](https://docs.agopengps.com/software/03.-AgIO-Orientation/)

### AgDiag

Source batch: `6.7.0-6.8.5`.

6.8.0 provides AgDiag for diagnostics.

### AgIO serial monitor and baud rates

Use the serial monitor to display or log NMEA and module traffic. Match the port to the module firmware, which commonly uses `115200` baud on Teensy modules and `38400` on older Arduino modules. [Serial monitor](https://docs.agopengps.com/software/08.-Serial-Monitor/)

### AgIO UDP monitor filters

Use the UDP monitor to filter or log NTRIP, NMEA, and UDP traffic. Compare incoming traffic with the expected module traffic to narrow down where communication stops. [UDP monitor](https://docs.agopengps.com/software/07.-UDP-Monitor/)

## Module networking

### Dedicated Ethernet subnet for modules

On the wired module network, assign the Windows Ethernet adapter an unused address on the conventional `192.168.5.0/24` subnet (mask `255.255.255.0`), give each module a unique address on the same subnet, and enable UDP in AgIO. Keep other PC adapters off that subnet, and use an Ethernet switch if several modules need connections. [Ethernet setup](https://docs.agopengps.com/software/05.-Ethernet-Setup/)
