# Build and Operations

## Deprecations and removal schedules

### Scheduled removals

*OTP 29.0.*

Migrate away from the newly deprecated `odbc` application and `ftp` and `ct_ftp` modules. Old guard type tests such as `integer/1` and `atom/1` are also scheduled for removal, so switch to `is_integer/1` and `is_atom/1` in guards.

*OTP 28.4.*

The `slave` module is scheduled for removal in OTP 31. The planned partial removal of archive functionality moves to OTP 30.

## Coordinating application patches

### Dependencies for application-only upgrades

*OTP 28.2.*

The PKICMP update depends on the OpenSSL-backed `crypto` version introduced in OTP 28.1. When applying individual application patches, check the declared runtime dependencies for `public_key` and use the `crypto` and `public_key` versions required by `ssl`.

### Coupled SSL and public-key upgrades

*OTP 29.0.1.*

When applying individual application patches, install `public_key-1.21.1` with `ssl-11.7.1` to satisfy the SSL patch's runtime dependency.

### HTTP and TLS backports to OTP 27 and 28

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 27.3.4.17 (`inets-9.3.2.7`, `ssl-11.2.12.12`) and OTP 28.5.0.6 (`inets-9.6.2.3`, `ssl-11.6.0.5`) backport the HTTP and TLS hardening documented under OTP 29.0.6. Application-only SSL upgrades require `public_key-1.17.1.3` on OTP 27 or `crypto-5.8` and `public_key-1.20.3.1` on OTP 28.

### Application-only upgrade requirements on OTP 28

*Source batch: 2026-10-erlang-otp-release-notes.*

When patching applications individually, `public_key-1.20.3.6` requires `crypto-5.8` from OTP 28.3, and `ssh-5.5.2.7` requires `crypto-5.7` from OTP 28.1.

## Installing and building for a platform

### Building Erlang/OTP with mise

*Source batch: downloads.*

Mise supports compiling Erlang/OTP from source and helps handle differences across OTP versions and operating systems. [Erlang source installation](https://www.erlang.org/downloads#source)

### MacPorts and FreeBSD package names

*Source batch: downloads.*

Install the pre-built Erlang package with `port install erlang` on macOS with MacPorts or `pkg install erlang` on FreeBSD. [Erlang binary packages](https://www.erlang.org/downloads#prebuilt)

### Windows builds and source-tree loading

*OTP 29.0.*

OTP 29 drops the 32-bit Windows build.

*OTP 28.1.*

On Windows, an Erlang runtime started from its source tree can load NIFs and linked-in drivers.

### Cross-compiling wx

*Source batch: 2026-09-erlang-otp-release-notes.*

With `wx-2.7` in OTP 29.1, the configure checks that blocked cross-compilation are gone. Cross-builds may require manual configuration.

## Configuring runtime components

### Selecting alternatives to embedded third-party code

*OTP 28.5.*

Use `--enable-use-embedded-3pp-alternatives` to require alternatives for the runtime components listed below, or `--disable-use-embedded-3pp-alternatives` to use all embedded copies. By default, OTP uses the embedded copies and prefers the operating system's `zlib` when available.

```sh
./configure --enable-use-embedded-3pp-alternatives
```

- `zstd` requires a static library and headers at version 1.5.6 or later.
- `zlib` requires a library and headers at version 1.2.5 or later.
- The STL alternative to `ryu` requires a C++17 compiler.
- The alternative to embedded OpenSSL code uses OTP's own MD5 implementation.
- The `tcl` alternative requires `strerrorname_np()`, introduced in glibc 2.32.

### Querying embedded third-party components

*OTP 28.5.*

Call `erlang:system_info(embedded_3pps)` to get a map describing the runtime's use of embedded third-party components.

```erlang
erlang:system_info(embedded_3pps).
```

### Encrypted crash dumps

*OTP 29.0.*

Build OTP with `./configure --enable-encrypted-crash-dumps` to add support for generating encrypted runtime crash dumps.

### Selecting `MADV_DONTNEED`

*OTP 28.1.*

Set `+Mumadtn` to `true` to switch the emulator from `MADV_FREE` to `MADV_DONTNEED`.

```sh
erl +Mumadtn true
```

## Producing releases and inspecting advisories

### Separate runtime, documentation, and test releases

*OTP 28.4.*

`make release` now puts only runtime application code in the release directory. Run `make release_docs` and `make release_tests` to build the documentation and tests in separate directories.

### OpenVEX statements and source SBOMs

*OTP 28.3.*

Erlang/OTP publishes OpenVEX statements for supported release series, which at the time of this release were OTP 26, 27, and 28. The files cover OTP advisories and include `not_affected` assessments for dependency CVEs.

Source SBOMs now use SPDX 2.3 and link to the corresponding OpenVEX file through a security external reference. [OpenVEX directory](https://erlang.org/download/vex/) · [OTP 28 OpenVEX file](https://erlang.org/download/vex/otp-28.openvex.json)

### OTP version comparisons

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 29.1 adds the `versions` module to `runtime_tools` for operations such as comparing versions that follow the OTP version scheme. [Module reference](https://erlang.org/doc/man/versions) · [OTP version scheme](https://erlang.org/doc/system/versions.html#version-scheme)

## Operating epmd

### epmd mitigation and localhost binding

*OTP 29.0.4.*

The release flags the `epmd` denial-of-service mitigation in ERTS 17.0.4 as potentially incompatible. ERTS 17.0.4 can be applied independently to a full OTP 29 installation.

*OTP 29.0.5.*

`erts-17.0.5` restores `epmd`'s ability to bind to localhost after a regression in 29.0.4. You can apply this ERTS patch independently on a full OTP 29 installation.

## Extracting archives

### Tar extraction limits and symlinks

*OTP 29.0.*

`erl_tar:extract/2` takes `{max_size, Size}` to cap the total extracted data and `{chunks, ChunkSize}` to set the chunk size for disk extraction, which defaults to 64 KB. Safe relative symlinks such as `dir/link -> ../file` can now be extracted.

```erlang
erl_tar:extract("backup.tar", [{max_size, 10485760}, {chunks, 65536}]).
```

### GNU sparse tar extraction

*Source batch: 2026-10-erlang-otp-release-notes.*

In OTP 29.1.2, `erl_tar` can extract valid GNU sparse members that previously raised `badarg`.

### ZIP extraction path confinement

*OTP 29.0.4.*

`zip:unzip/1,2` and `zip:extract/1,2` now prevent relative archive entry paths from writing outside the intended extraction directory.

### ZIP extraction result

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `zip:zip_get/2` returns the filename in its success result when a file is extracted to disk. Adjust callers that expect the map returned by earlier OTP 29 builds.
