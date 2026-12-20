# Migration and configuration

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Database migration and active services

### SQLite-only state

*Source batch: 6.0.0.*

Podman 6 requires SQLite and attempts to migrate an in-use BoltDB database to SQLite at startup.

### BoltDB-to-SQLite migration

*Source batch: 5.8.0.*

Podman now attempts to migrate legacy BoltDB state to SQLite after a reboot. If automatic migration is unavailable, run `podman system migrate --migrate-db` to migrate manually before upgrading to 6.0.

### BoltDB migration with active services

*Source batch: system-migration.*

If Podman refuses to run and reports that the database needs migration, prefer rebooting to reduce races with other Podman processes, or stop all other Podman commands and manually stop the systemd-activated Podman API service (`podman system service`) and any Quadlets before migrating manually. The migration retains the legacy BoltDB database even if it fails.

### Partial database migration with Quadlets

*Source batch: 5.8.0.*

Podman 5.8.1 fixes a 5.8.0 reboot migration bug that could leave some Quadlet-managed containers in BoltDB and others in SQLite. If that happened and you have no persistent containers, pods, or volumes, rename `db.sql` in Podman's storage directory to `db.sql.bak` and reboot with 5.8.1 to retry migration.

### BoltDB upgrade warnings

*Source batch: 5.6.0.*

Installations that still use BoltDB get a warning that is hidden at the default log level in 5.6. BoltDB support is scheduled for removal in 6.0.

*Source batch: 5.7.0.*

The BoltDB warning now appears at the default log level. Set `SUPPRESS_BOLTDB_WARNING=true` to suppress it.

## Platform and build requirements

### Removed platforms and networking backends

*Source batch: 6.0.0.*

Podman 6 drops Intel Macs, Windows 10, cgroups v1, iptables, CNI, and slirp4netns. Use cgroups v2, nftables, Netavark, and Pasta on supported hosts. Remove the slirp4netns-specific global `--network-cmd-path` option from scripts.

### Remote clients on Linux cgroups v1

*Source batch: 5.8.6-6.1.0.*

The Podman 6.0.2 remote client can connect to a Podman service from a Linux client host using cgroups v1.

### Linux kernel requirement

*Source batch: 5.2.0.*

Podman requires Linux 5.2 or later for the kernel mount API.

### Build dependencies and Go requirements

Use Buildah 1.44.0, Skopeo 1.23, Netavark and Aardvark 2.0.0, and configuration files from `container-libs` `common/v0.68.0` with Podman 6.0.0.

| Podman requirement attribution | Minimum Go version |
| --- | --- |
| 5.3.0 | 1.22 |
| 5.5.0 | 1.23 |
| 5.7.0 | 1.24 |
| 6.0.0 | 1.25 |
| 6.2.0 (2026-11-podman-container-tools-podman-release-notes) | 1.26 |

### Package build origin

*Source batch: 5.4.0.*

Packagers can set `BUILD_ORIGIN` when building Podman with the Makefile. The value appears in `podman version` and `podman info`.

### SQLite linking for packagers

*Source batch: 5.6.0.*

The Makefile tries to link SQLite dynamically when the `sqlite3` library and header are installed. For builds outside the Makefile, use the `libsqlite3` build tag to select dynamic linking.

## Main configuration, drop-ins, and environment overrides

### Main configuration file precedence

*Source batch: 6.0-guide.*

The Podman 6.0 design selects the first existing main file for each of `containers.conf`, `storage.conf`, and `registries.conf` on Linux and macOS, checking `${XDG_CONFIG_HOME:-$HOME/.config}/containers`, `/etc/containers`, then `/usr/share/containers`. This applies to root as well, so even an empty user main file suppresses the system and vendor main files while drop-ins still load.

### Drop-in search and precedence

*Source batch: 6.0-guide.*

The design searches `<name>.conf.d/` at each location in vendor, system, then user order. At each vendor and system location it follows that directory with `<name>.rootful.conf.d/` for UID 0, or with `<name>.rootless.conf.d/` and then `<name>.rootless.conf.d/<UID>/` for the matching nonzero UID.

A later directory wins for identical `.conf` filenames, so an empty user drop-in can mask a vendor drop-in of the same name. The surviving files load in a single lexicographic order, so a vendor `99-defaults.conf` can override values from a user `33-local.conf`.

### FreeBSD and Windows configuration paths

*Source batch: 6.0-guide.*

The design substitutes `/usr/local/share/containers` and `/usr/local/etc/containers` on FreeBSD. On Windows, it uses `%ProgramData%\containers` for system configuration and `%APPDATA%\containers` for user configuration.

### Rootless configuration migration

*Source batch: 6.0-guide.*

The design drops `/etc/containers/containers.rootless.conf`, so move those settings into a `.conf` drop-in under `/etc/containers/containers.rootless.conf.d/`. It deprecates `rootless_storage_path` in favor of `graphroot` in a `storage.rootless.conf.d/` drop-in.

### Configuration file environment variables

*Source batch: 6.0-guide.*

The design uses `CONTAINERS_CONF`, `CONTAINERS_STORAGE_CONF`, and `CONTAINERS_REGISTRIES_CONF` to select a single file in place of normal discovery. Use the corresponding name ending in `_OVERRIDE` to load a final file after normal discovery and override individual settings.

```sh
CONTAINERS_STORAGE_CONF_OVERRIDE=/tmp/storage-test.conf podman info
```

### Appending string arrays

*Source batch: 6.0-guide.*

The design extends the `containers.conf` append syntax to string arrays in `storage.conf` and `registries.conf`. Arrays replace earlier values by default, so use the inline table to append to the existing array.

```toml
field = ["val", {append = true}]
```

## Registries, certificates, and signature policy

### Registry configuration migration

*Source batch: 6.0-guide.*

The design requires V2 syntax in the main `registries.conf` and replaces `REGISTRIES_CONFIG_PATH` with `CONTAINERS_REGISTRIES_CONF`. The latter moves into the image library so its callers can use the variable directly.

### Image library registry lookup

*Source batch: 6.0-guide.*

The design has `SystemContext.SystemRegistriesConfPath` and `SystemContext.SystemRegistriesConfDirPath` load the specified file or directory directly, bypassing default discovery and registry environment variables. It also checks both vendor and system paths under `RootForImplicitAbsolutePaths` and deprecates the public `V2RegistriesConf` type.

### Registry configuration and certificate directories

*Source batch: 6.0-guide.*

The design extends directory lookup for the separate `registries.d` configuration and the per-registry certificate directories under `certs.d` across vendor, system, and user locations. User certificate lookup honors `$XDG_CONFIG_HOME`.

### Signature policy lookup

*Source batch: 6.0-guide.*

The design resolves a single `policy.json`, with XDG user configuration and `/usr/share/containers/policy.json` as the vendor fallback when the system file is absent.

## Configuration APIs and service changes

### Storage library configuration API

*Source batch: 6.0-guide.*

For Go callers, the design uses `storage.DefaultStoreOptions()` to load the combined configuration and proposes removing `ReloadConfigurationFile()`, `UpdateStoreOptions()`, and `Save()`.

### Podman service configuration and storage reporting

*Source batch: 6.0-guide.*

The design removes live configuration reload, so restart `podman system service` to apply configuration changes while containers are running. It also removes the single storage configuration path from `podman info` output.

## Storage integrity and reset behavior

### Local storage integrity

*Source batch: 5.2.0.*

Run `podman system check` to detect corruption in local container storage. The command also supports repairing corruption when possible.

### Quick storage checks

*Source batch: 5.6.0.*

`podman system check --quick` skips layer digest verification.

### Storage directory permissions

*Source batch: 5.2.0.*

Parent directories of Podman's storage root and runroot can lack world-execute permission.

### Image cache removal on system reset

*Source batch: 5.2.0.*

`podman system reset` now clears the `containers/image` blob cache as part of the reset.

### API socket after system reset

*Source batch: 5.5.0.*

`podman system reset` now preserves the user's `podman.sock` API socket.

## Security updates across subsystems

### Security updates in 5.8.10 and 6.2.0

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Upgrade to 5.8.10 or 6.2.0 on the corresponding release line for fixes to automatic systemd restarts (CVE-2026-121885), image digest and signature verification (CVE-2026-111361), and enforcement of the default seccomp socket rule (CVE-2026-123876).
