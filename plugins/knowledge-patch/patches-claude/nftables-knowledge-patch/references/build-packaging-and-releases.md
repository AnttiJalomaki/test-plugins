# Build, Packaging, and Releases

## Compatibility and dependencies

### DECnet support removed (1.0.6.1)

Remove DECnet rules from rulesets loaded with this release.

### Library build requirements and release tarballs

(1.1.2) Release tarballs now use `.tar.xz`. Building requires libnftnl 1.2.9 or newer and libmnl 1.0.4 or newer.

(1.1.4) Building nftables 1.1.4 requires libnftnl 1.3.0 or newer.

## Installing bindings and service files

### Separate Python binding installation (1.0.6.1)

The Python bindings use setuptools with a PEP 517 build and are installed separately from the Autotools build. From the source tree, run `python3 -m pip install ./py`.

### Static-ruleset systemd unit and ancillary files

(1.1.5) The build supplies a systemd unit for static rulesets. Unit installation is disabled by default. Enable it at configure time with `--with-unitdir=/usr/lib/systemd/system`, using the unit directory for your distribution.

(1.1.6) Ancillary systemd files are installed only when the systemd service file is installed.

## Testing and configuring builds

### Build and distribution checks (1.1.6)

Use `make check` to run the test suite. `make distcheck` works again, and build commands honor `CFLAGS` overrides supplied to `make`.

### Reproducible build timestamps (1.1.7)

Set `SOURCE_DATE_EPOCH` when running `./configure` to supply the build timestamp.

### Profiling builds (1.1.7)

Run `./configure --enable-profiling` to enable profiling in the build.

## Choosing and verifying release downloads

### Newest and stable-labelled releases (release-index)

The release index lists `1.1.7` first and marks `1.0.6.1` as `stable`. The stable-labelled entry appears between `1.0.7` and `1.0.6`, even though it was published after `1.1.5`.

### Archive names for historical downloads (release-index)

The index starts using `.tar.xz` at `1.0.6`. Use `nftables-1.0.5.tar.bz2` for `1.0.5` and the `.tar.bz2` suffix for earlier releases.

### Detached signature keys (release-index)

Use the key linked next to the release's `.sig` file. The index links `D70D1A666ACF2B21` for `1.1.2` through `1.1.7` and for `1.0.6.1`, `D55D978A8A1420E4` for the other releases from `0.9.7` through `1.1.1`, `26D292E4` for `0.6` through `0.9.6`, and `BB5F58CC` through `0.5`.

### Published checksums (release-index)

The release index publishes SHA-256 starting at `0.8.4` and SHA-1 through `0.8.3`. Put the line for each downloaded tarball in a file named `SHA256SUMS` and run `sha256sum -c SHA256SUMS` in the download directory.

```text
a6fbf060d8d4fff001517a2b94f356bb4366bfbf0ba366366f9d27cc38caa58f  nftables-1.1.7.tar.xz
bef0c9cfdca5f8b988957046c2cb33ef9869730593da0eacae4748201acf1116  nftables-1.0.6.1.tar.xz
```
