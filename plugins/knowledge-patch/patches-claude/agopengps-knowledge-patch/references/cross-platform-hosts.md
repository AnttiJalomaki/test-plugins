# Cross-Platform Hosts and Migration

Release-source attribution: `6.7.0-6.8.5`.

## Product lineage and release identity

### AgOpenWeb succeeds the archived AgValoniaGPS

The WinForms 6.8 transition moved feature development to AgValoniaGPS in April 2026. AgValoniaGPS became a read-only archive on 2026-06-27 and now points to its independent fork AgOpenWeb for ongoing development. [WinForms transition notice](https://github.com/AgOpenGPS-Official/AgOpenGPS/releases/tag/6.8.3) · [AgValoniaGPS archive](https://github.com/AgOpenGPS-Official/AgValoniaGPS) · [AgOpenWeb repository](https://github.com/AgOpenGPS-Official/AgOpenWeb)

### Separate release numbering

AgValoniaGPS and AgOpenWeb each have their own release numbering. Compare versions within the product you intend to deploy.

## Historical AgValoniaGPS builds

### Building historical AgValoniaGPS

AgValoniaGPS uses .NET 10, Avalonia 12, and ReactiveUI. Its targets include Windows x64, macOS x64 and ARM64, Linux x64, Android, and iOS. Use the desktop project from the repository root. [AgValoniaGPS README](https://github.com/AgOpenGPS-Official/AgValoniaGPS#readme)

```bash
dotnet build Platforms/AgValoniaGPS.Desktop
dotnet run --project Platforms/AgValoniaGPS.Desktop
dotnet test
```

### Identifying an AgValoniaGPS nightly

AgValoniaGPS published self-contained nightly prereleases for Windows, macOS, Linux, Android, and the iOS simulator. The last listed nightly is dated 2026-06-25 and reports internal version `26.5.50`. Record the exact `nightly-*` tag and commit because artifacts can share an internal version. [AgValoniaGPS releases](https://github.com/AgOpenGPS-Official/AgValoniaGPS/releases)

## AgOpenWeb deployment and migration

### AgOpenWeb host and execution modes

A .NET 10 host serves the HTML/JavaScript guidance UI at `http://<host>:5174` on the local network in every mode. AgOpenWeb retains Avalonia 12 and uses CommunityToolkit.Mvvm in place of ReactiveUI. [AgOpenWeb repository](https://github.com/AgOpenGPS-Official/AgOpenWeb)

- Desktop runs the host in the application process on Windows x64, Apple-silicon macOS, and Linux x64 or ARM64.
- Headless runs as a Linux systemd service or a Windows service, with the UI opened in a browser on another device. Record the host and browser client platforms when diagnosing an installation.
- Android runs the host and UI on the device. iOS is listed as a sideload target.

### AgOpenWeb release channel and package selection

As of the 2026-07-28 source snapshot, `v26.6.74` (2026-07-04) was the latest stable release and the newer 2026-07-19 nightly was an unversioned prerelease. Record the exact stable tag or nightly artifact because a nightly can report the same internal version as a stable release. Choose a bundle for the intended execution mode and CPU architecture. Bundles include the .NET runtime. Windows desktop requires WebView2, and Linux launcher builds require system WebKitGTK. Check the README in the selected bundle for platform prerequisites. [AgOpenWeb releases](https://github.com/AgOpenGPS-Official/AgOpenWeb/releases) · [v26.6.74 release notes](https://github.com/AgOpenGPS-Official/AgOpenWeb/releases/tag/v26.6.74)

### Compatibility across codebases

When moving between WinForms, AgValoniaGPS, and AgOpenWeb, revalidate profile conversion, field files, custom PGNs, network ports, GNSS sentences, and board firmware. Check any WinForms extensions or UI automation against the destination codebase. After opening the AgOpenWeb UI, independently verify GNSS input, NTRIP corrections, hardware UDP traffic, and control outputs. [AgValoniaGPS README](https://github.com/AgOpenGPS-Official/AgValoniaGPS#readme) · [AgOpenWeb repository](https://github.com/AgOpenGPS-Official/AgOpenWeb)
