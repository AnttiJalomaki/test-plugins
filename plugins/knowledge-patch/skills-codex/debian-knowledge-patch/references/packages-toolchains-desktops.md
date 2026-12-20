# Packages, toolchains, and desktops

## Package availability and Multi-Arch

### util-linux-extra command changes
Version boundary: Changed in Debian 13 (trixie)

The `util-linux-extra` package drops `mesg` and `write` and adds `exch` and `waitpid`.

Source: debian-13-trixie-wiki.md

### Guix removed from stable
Version boundary: Removed in Debian 13.1

Debian removed the `guix` package from stable because of supportability and security issues.

Source: <https://www.debian.org/News/2025/20250906>

### rust-profiling-procmacros availability
Version boundary: Removed in Debian 13.2

Debian removed `rust-profiling-procmacros` from stable.

Source: <https://www.debian.org/News/2025/20251115>

### Ubuntu 26.10 in distro-info-data
Version boundary: Added in Debian 13.5

`distro-info-data` now includes Ubuntu 26.10, Stonking Stingray.

Source: <https://www.debian.org/News/2026/20260516>

### Multi-Arch co-installation
Version boundary: Changed in Debian 13.5

`nautilus-wipe` and `python-mapbox-earcut` drop `Multi-Arch: same`, so different architecture builds of each package are no longer co-installable.

Source: <https://www.debian.org/News/2026/20260516>

### GNUstep SQL client co-installation
Version boundary: Changed in Debian 13.6

`gnustep-sqlclient` drops `Multi-Arch: same`, removing support for co-installing builds of the same package for different architectures.

Source: <https://www.debian.org/News/2026/20260711>

### dav4tbsync removed from stable
Version boundary: Removed in Debian 13.5

Debian removed `dav4tbsync` from stable because Thunderbird 140 supersedes it.

Source: <https://www.debian.org/News/2026/20260516>

## Build and packaging tools

### LLVM and Clang version selection
Version boundary: Changed in Debian 13 (trixie)

LLVM and Clang default to version 19, with versions 17 and 18 also available.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Reproducible-build checks
Version boundary: Added in Debian 13 (trixie)

Use the `debian-repro-status` package to check the reproducibility status of installed packages. You can install `rebuilderd` to run your own verifier.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Numeric owners in subordinate ID mappings
Version boundary: Added in Debian 13.1

Both `mmdebstrap` and `sbuild` accept a numeric UID as the owner in `/etc/subuid` and `/etc/subgid`. This example entry assigns 65,536 subordinate IDs starting at 100,000 to UID 1000.

```text
1000:100000:65536
```

Source: <https://www.debian.org/News/2025/20250906>

### Empty sbuild build paths
Version boundary: Changed in Debian 13.1

`sbuild` now accepts an empty `BUILD_PATH` value when set on the command line.

Source: <https://www.debian.org/News/2025/20250906>

### sbuild temporary directories for tests
Version boundary: Changed in Debian 13.3

`sbuild` preserves `TMPDIR` when running autopkgtest and piuparts. It also honors `TMPDIR` when creating the temporary directory for the autopkgtest `.dsc`.

Source: <https://www.debian.org/News/2026/20260110>

### debos requires systemd-resolved
Version boundary: Changed in Debian 13.3

`debos` moves `systemd-resolved` from `Recommends` to `Depends`, making it a required package dependency.

Source: <https://www.debian.org/News/2026/20260110>

### yorick-gy build dependency
Version boundary: Changed in Debian 13.3

The `yorick-gy` source package now build-depends on the Multi-Arch-friendly `libgirepository-1.0-dev`.

Source: <https://www.debian.org/News/2026/20260110>

### Debusine upload permissions and metadata validation
Version boundary: Changed in Debian 13.6

Debusine enforces file upload permissions and restricts who can create or delete artifact relations. It rejects unsafe paths in the checksum lists of `.dsc` and `.changes` files.

Source: <https://www.debian.org/News/2026/20260711>

## Language runtimes and libraries

### R gh response objects and pagination
Version boundary: Changed in Debian 13.3

The `gh` R package no longer exposes request headers in returned response objects. Pagination now carries the authentication context to subsequent requests.

Source: <https://www.debian.org/News/2026/20260110>

### policyd-rate-limit Python compatibility
Version boundary: Changed in Debian 13.4

`policyd-rate-limit` now works with Python 3.12 and later.

Source: <https://www.debian.org/News/2026/20260314>

### Python runtime compatibility
Version boundary: Changed in Debian 13.5

`feed2toot` and `python3-lxc` now work with Python 3.13. `python-bottle-sqlite` now works with Python 3.11 and later.

Source: <https://www.debian.org/News/2026/20260516>

### Composer GitHub token compatibility
Version boundary: Changed in Debian 13.6

Composer now accepts the new GitHub token format.

Source: <https://www.debian.org/News/2026/20260711>

### glibc word expansion on error
Version boundary: Changed in Debian 13.8

When called with `WRDE_APPEND`, `wordexp()` preserves the existing word expansion state if it returns an error other than `WRDE_NOSPACE`.

Source: <https://www.debian.org/News/2026/20261121>

## Desktop environments and applications

### Plasma 6 profile upgrades and application compatibility
Version boundary: Changed in Debian 13 (trixie)

In-place Plasma profile upgrades are generally supported, with workarounds for some issues tracked on the Plasma 6 Upgrade Quirks page. Debian still ships Qt 5 and KDE Frameworks 5 for applications that need them, including Krita.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Hunspell dictionaries for Qt WebEngine
Version boundary: Added in Debian 13 (trixie)

Each Hunspell language package now ships a `.bdic` dictionary for spell-checking in Qt WebEngine browsers with upstream support, including Falkon and Privacy Browser.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Console keyboard layout names
Version boundary: Changed in Debian 13.2

In `console-setup`, the Algerian entries `dz(la)` and `dz(azerty-oss/deadkeys)` become `dz(azerty-oss)` and `dz`, respectively. The Canadian variant previously listed as `ca/multi` is now `ca/multix`.

Source: <https://www.debian.org/News/2025/20251115>

### StarDict network dictionary packaging
Version boundary: Changed in Debian 13.2

StarDict ships the network dictionary plugin separately in `stardict-plugin-network-dictionary`. It disables the `stardict_dictdotcn.so` plugin.

Source: <https://www.debian.org/News/2025/20251115>

### Oversized PDF page sizes in pdftoraster
Version boundary: Changed in Debian 13.3

`pdftoraster` now clamps oversized page dimensions derived from the PDF `MediaBox`.

Source: <https://www.debian.org/News/2026/20260110>

### MATLAB bundled library filenames
Version boundary: Changed in Debian 13.3

`matlab-support` no longer renames MATLAB’s bundled Vulkan and FreeType libraries.

Source: <https://www.debian.org/News/2026/20260110>

### qiv uses the X11 backend
Version boundary: Changed in Debian 13.3

`qiv` forces GDK to use the X11 backend to avoid a crash on startup under Wayland.

Source: <https://www.debian.org/News/2026/20260110>

### Qt fallback logical DPI on X11
Version boundary: Changed in Debian 13.4

The Qt 5 base package uses 96 as the fallback logical DPI on X11.

Source: <https://www.debian.org/News/2026/20260314>

### GVfs passive FTP connections and paths
Version boundary: Changed in Debian 13.5

GVfs uses the FTP control connection's address for passive-mode data connections and rejects FTP paths containing carriage returns or line feeds.

Source: <https://www.debian.org/News/2026/20260516>

### TexMaths rendering dependencies
Version boundary: Changed in Debian 13.5

The `libreoffice-texmaths` package now declares a dependency on the `dvipng`/`dvisvgm` rendering tools.

Source: <https://www.debian.org/News/2026/20260516>

### Remmina phone-home functionality
Version boundary: Changed in Debian 13.5

Debian disables Remmina's phone-home functionality.

Source: <https://www.debian.org/News/2026/20260516>

### Xwayland environment under Lomiri
Version boundary: Changed in Debian 13.6

`qtmir` ensures Xwayland applications launched under Lomiri inherit `DISPLAY`.

Source: <https://www.debian.org/News/2026/20260711>

### Lomiri global interface scaling
Version boundary: Changed in Debian 13.8

`lomiri-schemas` provides a global UI scaling setting. `lomiri-session` disables Qt 6's native HiDPI scaling and applies the scaling factor from GSettings.

Source: <https://www.debian.org/News/2026/20261121>

### Packaged extensions for Thunderbird 153
Version boundary: Changed in Debian 13.8

`allow-html-temp`, `mailmindr`, and `xnote` are compatible with Thunderbird 153.

Source: <https://www.debian.org/News/2026/20261121>

## Audio and media

### RTMP commands supplied by rtmpdump
Version boundary: Removed in Debian 13.1

`flvstreamer` no longer installs `rtmpsrv` or `rtmpsuck`. Both commands are supplied by `rtmpdump`.

Source: <https://www.debian.org/News/2025/20250906>

### FluidSynth service audio defaults
Version boundary: Changed in Debian 13.2

The packaged FluidSynth service defaults to a sample rate of 48,000 Hz and a buffer size of 512.

Source: <https://www.debian.org/News/2025/20251115>

### OSD Lyrics runtime dependency
Version boundary: Changed in Debian 13.5

`osdlyrics` now depends on `python3-pycurl` at runtime.

Source: <https://www.debian.org/News/2026/20260516>

## Locale, currency, and time zones

### Legacy timezone names in application data
Version boundary: Changed in Debian 13 (trixie)

The upgrade replaces the system’s legacy timezone name, such as a `US/*` name, with an equivalent. Install `tzdata-legacy` if an application such as PostgreSQL still needs the old name in its configuration or stored data.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### LibreOffice euro support for Bulgaria
Version boundary: Added in Debian 13.1

LibreOffice adds euro (EUR) support for Bulgaria.

Source: <https://www.debian.org/News/2025/20250906>

### LibreOffice currency default for Bulgaria
Version boundary: Changed in Debian 13.3

The Bulgarian locale in LibreOffice now defaults to `EUR`.

Source: <https://www.debian.org/News/2026/20260110>

### glibc currency symbol for Bulgaria
Version boundary: Changed in Debian 13.4

The glibc locale `bg_BG` now uses the euro sign (€) as its currency symbol.

Source: <https://www.debian.org/News/2026/20260314>

### Moldova time zone transitions
Version boundary: Changed in Debian 13.4

`tzdata` reflects Moldova's use of EU clock transition times since 2022.

Source: <https://www.debian.org/News/2026/20260314>

### GLib timezone symlinks
Version boundary: Changed in Debian 13.5

GLib now handles the timezone symlinks used by Debian and Ubuntu.

Source: <https://www.debian.org/News/2026/20260516>

### Fldigi numeric locale
Version boundary: Changed in Debian 13.6

Fldigi forces `LC_NUMERIC=C.UTF-8` so that its API and ADIF logs use a decimal point regardless of the user's locale.

Source: <https://www.debian.org/News/2026/20260711>

### Time zone data for Cuba and Canada
Version boundary: Changed in Debian 13.8

`tzdata` records year-round daylight saving time for Cuba and updates time zone data for Manitoba and the Northwest Territories. `libdatetime-timezone-perl` incorporates the Manitoba update and uses Olson database `2026f`.

Source: <https://www.debian.org/News/2026/20261121>
