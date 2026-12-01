# Installation and Building

## Keep daemon, libraries, and clients on the same release

When switching from distro packages to a source build, remove the old GPSD daemon, client packages, and libraries first. On Debian derivatives, inventory them with `dpkg-query -l 'libgps*' 'gpsd*'` and use the distro packages or matching source build for the Python client, since the `gpsd` package on PyPI is an obsolete third-party client.

## Python for the build and installed clients

Building and running the regression suite require Python, while the daemon can run on a target without it. SCons selects its own interpreter separately from the one used by GPSD's scripts, so set `target_python=python3` if the system lacks a bare `python` command, and use the module directory reported by `scons install` in `PYTHONPATH` if the installed scripts cannot import `gps`.

## Dependencies for optional features

The `pps-tools` package supplies `timepps.h` for kernel PPS support, and `libQgpsmm` needs QtCore and QtNetwork (Qt 5.8 or later) and a compatible C++ compiler. The graphical clients `xgps` and `xgpsspeed` are installed when the Python GI and GI-Cairo bindings are present, `gpsplot` uses Matplotlib, and direct serial access in `ubxtool` and `zerk` requires pyserial.

## Wayland and Qt 6

GPSD 3.27 supports Qt 6 builds and allows the `xgps` and `xgpsspeed` graphical clients to run under Wayland.

## Source installs with udev and systemd

Run `scons install && scons udev-install` on Debian 12 or 13 to install the programs, udev rules, and systemd units, and use `scons udev-uninstall` to remove the hotplug integration. Supply `/etc/default/gpsd` from the template at `packaging/deb/etc_default_gpsd.in` to set `DEVICES`, `GPSD_OPTIONS`, and `USBAUTO`.

## Kernel GNSS hotplug rules

The 3.26 series adds a `gnss` subsystem rule to `gpsd.rules`. Update installed udev rules with the daemon when relying on automatic registration of kernel GNSS devices.

## SCons install paths and prerequisite lookup

The default `prefix` is `/usr/local`, and relative install directories such as `bindir` and `includedir` are resolved under it, with `DESTDIR` available for packaging. Use `CPPFLAGS` and `LDFLAGS` for prerequisite search paths, and pass the desired feature options to `scons install` because that target can rebuild the binaries.

GPSD 3.21 adds `rundir` for runtime paths and `python_shebang` for the interpreter line in installed Python scripts. It also adds `icondir` and `sharedir` for install paths.

```sh
scons rundir=/run python_shebang=/usr/bin/python3
```

## Minimal builds and libgps-only builds

`minimal=yes` defaults feature switches to off, so enable the exports you need explicitly. The NMEA 0183 driver is always built into the daemon, and library-only builds use `gpsd=False gpsdclients=False`, with `shared=True` selecting the shared library.

```sh
scons minimal=yes socket_export=yes
scons minimal=yes gpsd=False gpsdclients=False
scons minimal=yes shared=True gpsd=False gpsdclients=False
```

## SPARTN v2 build default

GPSD 3.27 introduces initial SPARTN v2 support with the feature disabled by default. Allow for that build choice when deploying a daemon that needs to read SPARTN v2 input.

## Cross-build toolchain and staging

Set `target` to the cross-toolchain prefix, with tools such as `arm-linux-gnueabi-gcc` on `PATH`, and point `sysroot` at the target headers and libraries. Set `prefix` separately to the intended install location and use `manbuild=no` to skip man-page generation if needed.

```sh
scons target=arm-linux-gnueabi sysroot=/opt/target-sysroot prefix=/opt/target-sysroot/usr
```

## Compile-time device identity

Use `gpsd_user` and `gpsd_group` to set the daemon's compiled identity for a custom installation. The installation guide lists `dialout` for Debian and Ubuntu and `uucp` for Gentoo, Fedora, and openSUSE.

## Regression-test pacing and cleanup

If `scons check` intermittently loses the last lines of a replay, try `scons slow=yes check`, then raise the `WRITE_PAD` environment variable above the value shown in the test output. Run `scons testclean` after an interrupted suite to remove generated test programs.

## Regenerating regression output

Verify that the suite passes on the baseline, apply the change that intentionally affects output, then run `scons gps-makeregress` and review the generated changes with the code change.

## Diagnosing build and linker failures

For a stale configuration error such as `ERROR: CC doesn’t work` or `DSO missing from command line`, run `scons -c` and remove `.sconsign.*dblite` before rebuilding. For unresolved math symbols try `scons implicit_link=no`, and for `FLT_EVAL_METHOD is 2, s/b 0` on i686 GCC try a clean rebuild with `CCFLAGS="-msse2 -mfpmath=sse"`.

## Generated RPM build prerequisites

The Fedora build recipe runs `scons` to generate `buildtmp/packaging/rpm/gpsd.spec`, then uses `dnf builddep -y buildtmp/packaging/rpm/gpsd.spec`. Clean and rebuild after installing those dependencies.

## Compiled leap-second fallback

`BUILD_LEAPSECONDS` is set at release time and supplies the fallback until a receiver reports the current offset. Standard NMEA 0183 sentences omit the offset, so a build with a stale fallback may continue using it with an NMEA-only receiver.

## Raspberry Pi HAT with separate GPIO PPS

For the Ultimate GPS HAT, free `/dev/ttyAMA0` from the serial console and add `dtoverlay=pps-gpio,gpiopin=4` to the Pi boot configuration. With the serial receiver and a separate PPS device registered, check `ntpshmmon` for serial time on `NTP0` and PPS on `NTP2`, which corresponds to `server 127.127.28.2` for ntpd SHM.

## Raspberry Pi USB startup lockup

If starting gpsd with a USB receiver locks up an affected Pi, try `dtoverlay=dwc2,dr_mode=host` in the boot configuration and reboot. The configuration file is `/boot/config.txt` or `/boot/firmware/config.txt` depending on the distribution.

## macOS shared-memory segment limit

If gpsd or `scons check` reports `shmat failed: Too many open files` on macOS, inspect the per-process shared-memory segment limit with `sysctl kern.sysv.shmseg` and raise it if needed.
