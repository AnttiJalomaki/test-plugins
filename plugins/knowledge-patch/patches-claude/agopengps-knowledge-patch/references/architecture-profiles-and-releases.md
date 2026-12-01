# Architecture, Profiles, and Classic Release Behavior

Release-source attribution: `6.7.0-6.8.5`; `2026-08-agopengps-release-notes`.

## Windows releases and updating

### Windows build architecture

AgOpenGPS dropped x86 builds in 6.7.0. The 6.8.x releases require 64-bit Windows.

### WinForms release selection

The WinForms line entered maintenance in 6.8.2 and continued to receive stability and critical fixes. Select an official release tag for deployment, using 6.7.1 as the 6.7 baseline or 6.8.5 for the `6.7.0-6.8.5` batch's 6.8 maintenance fixes.

### Updater rollback

The updater introduced in 6.8.2 includes rollback handling.

## Profile storage and recovery

### Vehicle, tool, and environment settings

From 6.8.2 onward, select vehicle and implement profiles independently and keep display preferences in the environment settings.

- `VehicleProfiles/{name}.xml` holds steering, IMU, GPS, and hardware-brand settings.
- `ToolProfiles/{name}.xml` holds section, tramline, relay, and Arduino Machine settings.
- `Environment/environment.xml` holds display, sound, and window-position settings.

Use the included converter to migrate legacy profiles from `Vehicles/`. A tool profile is optional during conversion.

### Profile switching

From 6.8.3 onward, switching profiles saves the current profile first.

### Profile recovery at startup

When an AgIO, vehicle, or tool profile is missing or unreadable at startup, 6.8.6 loads the last known good backup.

### Per-tool nudge increment

From 6.8.3 onward, set the nudge increment on the tool profile so each implement can use its own step size.
