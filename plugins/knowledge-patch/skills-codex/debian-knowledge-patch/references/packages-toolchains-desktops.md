# Packages, toolchains, and desktops

## Removed packages and command migrations

### Removed packages and migration options (13-known-issues)

- Replace `libnss-gw-name` with `libnss-myhostname` and `pcregrep` with `pcre2grep` from `pcre2-utils` or `grep -P`.
- Keep Bookworm’s `request-tracker4` installed while following the data migration instructions in `request-tracker5`.
- Use `apt-mark minimize-manual` followed by `apt autoremove` to clean up unused dependencies after the removal of `deborphan`.
- Replace `tldr` with `tealdeer` or `tldr-py`, and `tpp` with `lookatme` or `patat`.
- Update provisioning that expects `git-daemon-run`, `git-daemon-sysvinit` or `nvidia-graphics-drivers-tesla-470`, all removed from Trixie.

### `util-linux-extra` command changes (13-whats-new)

`util-linux-extra` drops `mesg` and `write` and adds `exch` and `waitpid`.

### RTMP tools move out of flvstreamer (13.1)

`flvstreamer` no longer installs `rtmpsrv` or `rtmpsuck`. Install `rtmpdump` for those commands.

### Guix removed from stable (13.1)

The `guix` package was removed from Trixie stable for security and supportability reasons.

### rust-profiling-procmacros removal (13.2)

The `rust-profiling-procmacros` source package was removed from Trixie stable as unused.

### dav4tbsync removed from stable (13.5)

The point release removes `dav4tbsync` because Thunderbird 140 supersedes it.

## Package relationships and co-installation

### 7zip upgrades from Bookworm (13.5)

The `7zip` package relaxes the version constraints on its `Breaks` and `Replaces` relationships to ease upgrades from Bookworm.

### Multi-Arch co-installation (13.5)

The `nautilus-wipe` and `python-mapbox-earcut` updates drop `Multi-Arch: same`. APT can no longer co-install builds of the affected packages for different architectures.

### GNUstep SQL client co-installation (13.6-update-2)

The `gnustep-sqlclient` update drops `Multi-Arch: same`. Builds of the affected packages can no longer be co-installed across architectures.

## Package builds, toolchains, and reproducibility

### Native sbuild unshare mode (13-known-issues)

`sbuild-debian-developer-setup` is deprecated. Run the build directly with `sbuild --chroot-mode=unshare --dist=unstable hello`.

### Numeric owners in subordinate ID mappings (13.1)

`mmdebstrap` and `sbuild` now accept a numeric user ID in the owner field of both `/etc/subuid` and `/etc/subgid`. For example, each file can use this entry for a build user with UID 1001 and an available range starting at 100000.

```text
1001:100000:65536
```

### Empty sbuild build paths (13.1)

`sbuild` now accepts an explicitly empty `BUILD_PATH` in its command-line options.

```sh
sbuild --build-path= hello
```

### sbuild temporary directories for tests (13.3)

`sbuild` preserves `TMPDIR` when invoking autopkgtest and piuparts. It also honors `TMPDIR` when creating the temporary directory for the autopkgtest `.dsc` file.

### Reproducible-build checks (13-whats-new)

Install `debian-repro-status` to check reproducibility for packages installed on the system. Use `rebuilderd` to run an independent rebuilder and verify published results. [Debian reproducibility results](https://reproduce.debian.net/)

### LLVM and Clang version selection (13-whats-new)

LLVM and Clang default to version 19, with versions 17 and 18 also packaged for builds that need them.

### Debusine upload permissions and metadata validation (13.6-update-2)

Debusine enforces file upload permissions and restricts who can create or delete artifact relations. It rejects unsafe paths in the checksum entries of `.dsc` and `.changes` files.

### Patch output confined to the target tree (2026-11-debian-release-notes)

A patch can no longer direct `patch` to create a file outside the target tree.

## Image builders, mirrors, and distribution metadata

### debos requires systemd-resolved (13.3)

`debos` now depends on `systemd-resolved`, so APT installs it even when configured to skip recommended packages.

### debvm console mode (13.4)

`debvm` now uses the console only in non-graphical mode.

### debvm resolver setup (13.4)

`debvm`'s `customize-resolved.sh` now explicitly installs `systemd-resolved` in the guest.

### Explicit APT proxy precedence (13.1)

`auto-apt-proxy` now checks explicitly configured proxies before probing the network gateway.

### debmirror HTTP user agent (13.5)

`debmirror` now sends its own `User-Agent` header. Update mirror rules that identify the client by that header if they rely on the previous value.

### Ubuntu 26.10 in distro-info-data (13.5)

The updated `distro-info-data` includes Ubuntu 26.10 (Stonking Stingray), making the release available to tools that read Debian’s distribution metadata.

## Composer and language runtime compatibility

### Composer GitHub token compatibility (13.6-update-2)

The packaged Composer now accepts the newer GitHub token format for GitHub authentication.

### Composer lock validation and verbose output (2026-11-debian-release-notes)

Composer validates resolved packages before writing the lockfile and sanitizes usernames and tokens embedded in URLs in verbose output.

### Python runtime compatibility (13.5)

The updated `feed2toot` and `python3-lxc` packages work with Python 3.13. The `python-bottle-sqlite` update fixes compatibility with Python 3.11 and later.

### Flask-SocketIO compatibility with patched Flask (2026-11-debian-release-notes)

The updated `flask-socketio` works with Flask builds that have the CVE-2026-27205 fix applied.

### glibc `wordexp()` append errors (2026-11-debian-release-notes)

With `WRDE_APPEND`, `wordexp()` now preserves the existing expansion state on errors other than `WRDE_NOSPACE`.

## Desktop profiles, scaling, and display backends

### Plasma 6 profile and application compatibility (13-whats-new)

Plasma 5 user profiles generally upgrade in place. Trixie retains Qt 5 and KDE Frameworks 5 for applications such as Krita, with KDE Frameworks 5 slated for removal during Forky development. [Plasma 6 upgrade quirks](https://wiki.debian.org/Plasma%206#Upgrade_Quirks)

### Qt fallback logical DPI on X11 (13.4)

Qt uses 96 as the fallback logical DPI on X11.

### qiv uses the X11 backend (13.3)

`qiv` forces the GDK X11 backend. On a Wayland session it needs X11 compatibility, such as Xwayland.

### Xwayland environment under Lomiri (13.6-update-2)

The `qtmir` update passes `DISPLAY` to Xwayland applications so they can find the X server.

### Lomiri global UI scaling (2026-11-debian-release-notes)

Lomiri now reads its global UI scale from GSettings. `lomiri-session` disables Qt 6’s native HiDPI scaling and applies the configured Lomiri scale.

### Btrfs Assistant runtime directory under Wayland (2026-11-debian-release-notes)

`btrfs-assistant` preserves the user’s `XDG_RUNTIME_DIR` when running under Wayland.

### SLiM under runit (13.4)

The packaged SLiM runit service now passes `-n` to keep the display manager in the foreground.

## Desktop application packaging and behavior

### Qt WebEngine spell-checking dictionaries (13-whats-new)

Install the Hunspell language package for the desired language to get its compiled `.bdic` dictionary. Qt WebEngine browsers with spell-checking support, including Falkon and Privacy Browser, can use these dictionaries.

### StarDict network dictionary packaging (13.2)

Install `stardict-plugin-network-dictionary` for the network dictionary plugin. The `stardict_dictdotcn.so` plugin is disabled.

### TexMaths rendering dependencies (13.5)

`libreoffice-texmaths` adds a package dependency for its DVI rendering tools, `dvipng` and `dvisvgm`.

### OSD Lyrics runtime dependency (13.5)

`osdlyrics` now depends on `python3-pycurl`, so APT installs it with the application.

### Remmina phone-home functionality (13.5)

The packaged Remmina client now disables its phone-home functionality.

### Thunderbird 153 extension compatibility (2026-11-debian-release-notes)

The updated `allow-html-temp`, `mailmindr`, and `xnote` packages work with Thunderbird 153.

### BRLTTY localhost connections (2026-11-debian-release-notes)

`brltty` now uses a short timeout for localhost connections and fixes localhost connections over IPv6.

### MATLAB bundled library filenames (13.3)

`matlab-support` leaves the filenames of MATLAB's bundled Vulkan and FreeType libraries intact.

### FluidSynth service audio defaults (13.2)

The packaged FluidSynth service now defaults to a 48,000 Hz sample rate and a 512-frame buffer.

### Unicode 17.0 emoji (13.2)

`fonts-noto-color-emoji` adds emoji coverage for Unicode 17.0.

## Locales and keyboard variants

### LibreOffice euro support for Bulgaria (13.1)

LibreOffice adds EUR support for Bulgarian locale settings.

### LibreOffice default currency for Bulgaria (13.3)

LibreOffice now defaults to EUR when formatting currency in the Bulgarian locale.

### Bulgarian locale currency symbol in glibc (13.4)

Programs using glibc's `bg_BG` locale for monetary formatting now get the euro currency symbol.

### Fldigi numeric locale (13.6-update-2)

`fldigi` forces `LC_NUMERIC=C.UTF-8` so its API and ADIF logs use a decimal point even when the desktop locale uses a decimal comma.

### Console keyboard variants (13.2)

`console-setup` replaces `dz(la)` with `dz(azerty-oss)`, maps the old `dz(azerty-oss/deadkeys)` entry to plain `dz`, and uses `ca(multix)` in place of `ca(multi)`.
