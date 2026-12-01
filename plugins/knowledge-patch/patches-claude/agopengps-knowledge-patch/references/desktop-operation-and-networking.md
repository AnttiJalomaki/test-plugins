# Desktop Operation and Networking

Release-source attribution: `6.7.0-6.8.5`; `2026-08-agopengps-release-notes`.

## Installation and vehicle geometry

### Portable Windows installation

If Windows blocks the release ZIP, unblock it in the file's Properties dialog before extracting the full archive to a writable directory. Run `AgOpenGPS.exe` from the extracted directory. [Installation guide](https://docs.agopengps.com/software/02.-Install-AgOpenGPS-and-AgIO/)

### Vehicle and implement measurements

Enter the measured wheelbase, hitch length, and antenna offsets in the vehicle setup, and match the positioning and heading settings to the antenna arrangement. Match the implement hitch geometry, width, and section order to the attachment, since incorrect measurements can shift guidance or coverage even with an RTK-fixed position. [AgOpenGPS orientation](https://docs.agopengps.com/software/04.-AgOpenGPS-Orientation/)

## Guidance and operator workflows

### Easy Drive

6.8.4 introduces Easy Drive for temporary guidance without opening a field, using a rigid single-section tool with field-dependent features disabled. It saves no session data to disk and restores the original vehicle and tool settings on exit.

### Tracks, boundaries, and headlands

6.8.0 supports track import, boundary creation from tracks, and headland detection. 6.8.2 improves track import, and 6.8.4 redesigns track copying for touch input.

### ISOXML field workflows

6.8.0 includes ISOXML support for field workflows. Use 6.8.3 or later for the corrected ISOXML guidance-pattern IDs.

### Operator hotkeys

6.8.0 provides hotkeys for operator actions.

### Cancelling a triggered U-turn

In 6.8.5, cancelling a U-turn after it has triggered restores the original guidance path.

### Drive In distance with decimal commas

In 6.8.5, Drive In accepts distance values in locales that use a comma as the decimal separator.

## Cloud fields and field loading

### AgShare cloud field loading

6.8.3 adds cloud field loading. From 6.8.5 onward, AgShare downloads preserve local `Sections.txt`, Flags, Headland, and Contour data.

### AgShare cloud field coordinates

AgOpenGPS 6.8.6 corrects an east–west coordinate shear that could skew field geometry downloaded through AgShare Cloud Load. [6.8.6 release notes](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/tag/6.8.6)

### Loading malformed section data

6.8.6 handles malformed `Sections.txt` data during field loading without crashing.

## Diagnostics and module networking

### AgDiag

6.8.0 provides AgDiag for diagnostics.

### Standalone AgIO diagnostics

Launch AgIO on its own to isolate communications problems. First verify incoming NMEA and live position and fix indicators, then check for an active NTRIP connection and incoming correction bytes if using RTK, and finally verify the selected serial or UDP output and target module status. [Installation guide](https://docs.agopengps.com/software/02.-Install-AgOpenGPS-and-AgIO/) · [AgIO orientation](https://docs.agopengps.com/software/03.-AgIO-Orientation/)

### AgIO serial monitor and baud rates

Use the serial monitor to display or log NMEA and module traffic. Match the port to the module firmware, which commonly uses `115200` baud on Teensy modules and `38400` on older Arduino modules. [Serial monitor](https://docs.agopengps.com/software/08.-Serial-Monitor/)

### AgIO UDP monitor filters

Use the UDP monitor to filter or log NTRIP, NMEA, and UDP traffic. Compare incoming traffic with the expected module traffic to narrow down where communication stops. [UDP monitor](https://docs.agopengps.com/software/07.-UDP-Monitor/)

### Dedicated Ethernet subnet for modules

On the wired module network, assign the Windows Ethernet adapter an unused address on the conventional `192.168.5.0/24` subnet (mask `255.255.255.0`), give each module a unique address on the same subnet, and enable UDP in AgIO. Keep other PC adapters off that subnet, and use an Ethernet switch if several modules need connections. [Ethernet setup](https://docs.agopengps.com/software/05.-Ethernet-Setup/)

### Simulator handoff to live GPS

Once a live GPS fix arrives, 6.8.6 ignores stray simulator coordinates that could otherwise overwrite the live position, cause jumps, and disengage autosteer.
