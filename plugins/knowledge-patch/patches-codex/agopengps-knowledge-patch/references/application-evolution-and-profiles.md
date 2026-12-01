# Application Evolution and Profiles

## Windows deployment

### Windows build architecture

Source batch: `6.7.0-6.8.5`.

AgOpenGPS dropped x86 builds in 6.7.0. The 6.8.x releases require 64-bit Windows.

### WinForms release selection

Source batch: `6.7.0-6.8.5`.

The WinForms line entered maintenance in 6.8.2 and continued to receive stability and critical fixes. Select an official release tag for deployment, using 6.7.1 as the 6.7 baseline or 6.8.5 for the `6.7.0-6.8.5` batch's 6.8 maintenance fixes.

### Updater rollback

Source batch: `6.7.0-6.8.5`.

The updater introduced in 6.8.2 includes rollback handling.

## Profiles and environment settings

### Vehicle, tool, and environment settings

Source batch: `6.7.0-6.8.5`.

From 6.8.2 onward, select vehicle and implement profiles independently and keep display preferences in the environment settings.

- `VehicleProfiles/{name}.xml` holds steering, IMU, GPS, and hardware-brand settings.
- `ToolProfiles/{name}.xml` holds section, tramline, relay, and Arduino Machine settings.
- `Environment/environment.xml` holds display, sound, and window-position settings.

Use the included converter to migrate legacy profiles from `Vehicles/`. A tool profile is optional during conversion.

### Profile switching

Source batch: `6.7.0-6.8.5`.

From 6.8.3 onward, switching profiles saves the current profile first.

### Per-tool nudge increment

Source batch: `6.7.0-6.8.5`.

From 6.8.3 onward, set the nudge increment on the tool profile so each implement can use its own step size.

### Profile recovery at startup

Source batch: `2026-08-agopengps-release-notes`.

When an AgIO, vehicle, or tool profile is missing or unreadable at startup, 6.8.6 loads the last known good backup.

## Field geometry and data loading

### Tracks, boundaries, and headlands

Source batch: `6.7.0-6.8.5`.

6.8.0 supports track import, boundary creation from tracks, and headland detection. 6.8.2 improves track import, and 6.8.4 redesigns track copying for touch input.

### ISOXML field workflows

Source batch: `6.7.0-6.8.5`.

6.8.0 includes ISOXML support for field workflows. Use 6.8.3 or later for the corrected ISOXML guidance-pattern IDs.

### AgShare cloud field loading

Source batch: `6.7.0-6.8.5`.

6.8.3 adds cloud field loading. From 6.8.5 onward, AgShare downloads preserve local `Sections.txt`, Flags, Headland, and Contour data.

### AgShare cloud field coordinates

Source batch: `2026-08-agopengps-release-notes`.

AgOpenGPS 6.8.6 corrects an east–west coordinate shear that could skew field geometry downloaded through AgShare Cloud Load. [6.8.6 release notes](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/tag/6.8.6)

### Loading malformed section data

Source batch: `2026-08-agopengps-release-notes`.

6.8.6 handles malformed `Sections.txt` data during field loading without crashing.

## Guidance operations

### Easy Drive

Source batch: `6.7.0-6.8.5`.

6.8.4 introduces Easy Drive for temporary guidance without opening a field, using a rigid single-section tool with field-dependent features disabled. It saves no session data to disk and restores the original vehicle and tool settings on exit.

### Cancelling a triggered U-turn

Source batch: `6.7.0-6.8.5`.

In 6.8.5, cancelling a U-turn after it has triggered restores the original guidance path.

### Drive In distance with decimal commas

Source batch: `6.7.0-6.8.5`.

In 6.8.5, Drive In accepts distance values in locales that use a comma as the decimal separator.

### Simulator handoff to live GPS

Source batch: `2026-08-agopengps-release-notes`.

Once a live GPS fix arrives, 6.8.6 ignores stray simulator coordinates that could otherwise overwrite the live position, cause jumps, and disengage autosteer.
