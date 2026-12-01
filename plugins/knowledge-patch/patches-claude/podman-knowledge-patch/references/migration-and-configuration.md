# Migration and configuration

Attributions identify the source batch; explicit patch-release and design qualifiers in the guidance apply.

## Platform and build requirements

### Removed platforms and networking backends (6.0.0)

Podman 6 drops Intel Macs, Windows 10, cgroups v1, iptables, CNI, and slirp4netns. Use cgroups v2, nftables, Netavark, and Pasta on supported hosts. Remove the slirp4netns-specific global `--network-cmd-path` option from scripts.

### Linux kernel requirement (5.2.0)

Podman requires Linux 5.2 or later for the kernel mount API.

### Build requirements and companion tools

(5.3.0)

Building Podman requires Go 1.22 or later.

(5.5.0)

Building Podman now requires Go 1.23 or later.

(5.7.0)

Building Podman now requires Go 1.24 or later.

(6.0.0)

Use Buildah 1.44.0, Skopeo 1.23, Netavark and Aardvark 2.0.0, and configuration files from `container-libs` `common/v0.68.0` with Podman 6.0.0. Building Podman requires Go 1.25 or later.

[^november-notes]

Building Podman 6.2.0 requires Go 1.26 or later.

### Package build origin (5.4.0)

Packagers can set `BUILD_ORIGIN` when building Podman with the Makefile. The value appears in `podman version` and `podman info`.

### SQLite linking for packagers (5.6.0)

The Makefile tries to link SQLite dynamically when the `sqlite3` library and header are installed. For builds outside the Makefile, use the `libsqlite3` build tag to select dynamic linking.

## Database migration and service coordination

### BoltDB notices and SQLite migration

(5.6.0)

Installations that still use BoltDB get a warning that is hidden at the default log level in 5.6. BoltDB support is scheduled for removal in 6.0.

(5.7.0)

The BoltDB warning now appears at the default log level. Set `SUPPRESS_BOLTDB_WARNING=true` to suppress it.

(5.8.0)

Podman now attempts to migrate legacy BoltDB state to SQLite after a reboot. If automatic migration is unavailable, run `podman system migrate --migrate-db` to migrate manually before upgrading to 6.0.

(6.0.0)

Podman 6 requires SQLite and attempts to migrate an in-use BoltDB database to SQLite at startup.

### BoltDB migration with active services (system-migration)

If Podman refuses to run and reports that the database needs migration, prefer rebooting to reduce races with other Podman processes, or stop all other Podman commands and manually stop the systemd-activated Podman API service (`podman system service`) and any Quadlets before migrating manually. The migration retains the legacy BoltDB database even if it fails.

### Partial database migration with Quadlets (5.8.0)

Podman 5.8.1 fixes a 5.8.0 reboot migration bug that could leave some Quadlet-managed containers in BoltDB and others in SQLite. If that happened and you have no persistent containers, pods, or volumes, rename `db.sql` in Podman's storage directory to `db.sql.bak` and reboot with 5.8.1 to retry migration.

## Configuration discovery and overrides

### Main configuration file precedence (6.0-guide)

The Podman 6.0 design selects the first existing main file for each of `containers.conf`, `storage.conf`, and `registries.conf` on Linux and macOS, checking `${XDG_CONFIG_HOME:-$HOME/.config}/containers`, `/etc/containers`, then `/usr/share/containers`. This applies to root as well, so even an empty user main file suppresses the system and vendor main files while drop-ins still load.

### Drop-in search and precedence (6.0-guide)

The design searches `<name>.conf.d/` at each location in vendor, system, then user order. At each vendor and system location it follows that directory with `<name>.rootful.conf.d/` for UID 0, or with `<name>.rootless.conf.d/` and then `<name>.rootless.conf.d/<UID>/` for the matching nonzero UID.

A later directory wins for identical `.conf` filenames, so an empty user drop-in can mask a vendor drop-in of the same name. The surviving files load in a single lexicographic order, so a vendor `99-defaults.conf` can override values from a user `33-local.conf`.

### FreeBSD and Windows configuration paths (6.0-guide)

The design substitutes `/usr/local/share/containers` and `/usr/local/etc/containers` on FreeBSD. On Windows, it uses `%ProgramData%\containers` for system configuration and `%APPDATA%\containers` for user configuration.

### Rootless configuration migration (6.0-guide)

The design drops `/etc/containers/containers.rootless.conf`, so move those settings into a `.conf` drop-in under `/etc/containers/containers.rootless.conf.d/`. It deprecates `rootless_storage_path` in favor of `graphroot` in a `storage.rootless.conf.d/` drop-in.

### Configuration file environment variables (6.0-guide)

The design uses `CONTAINERS_CONF`, `CONTAINERS_STORAGE_CONF`, and `CONTAINERS_REGISTRIES_CONF` to select a single file in place of normal discovery. Use the corresponding name ending in `_OVERRIDE` to load a final file after normal discovery and override individual settings.

```sh
CONTAINERS_STORAGE_CONF_OVERRIDE=/tmp/storage-test.conf podman info
```

### Appending string arrays (6.0-guide)

The design extends the `containers.conf` append syntax to string arrays in `storage.conf` and `registries.conf`. Arrays replace earlier values by default, so use the inline table to append to the existing array.

```toml
field = ["val", {append = true}]
```

### Podman service configuration and storage reporting (6.0-guide)

The design removes live configuration reload, so restart `podman system service` to apply configuration changes while containers are running. It also removes the single storage configuration path from `podman info` output.

## Registries, certificates, and signature policy

### Registry configuration migration (6.0-guide)

The design requires V2 syntax in the main `registries.conf` and replaces `REGISTRIES_CONFIG_PATH` with `CONTAINERS_REGISTRIES_CONF`. The latter moves into the image library so its callers can use the variable directly.

### Image library registry lookup (6.0-guide)

The design has `SystemContext.SystemRegistriesConfPath` and `SystemContext.SystemRegistriesConfDirPath` load the specified file or directory directly, bypassing default discovery and registry environment variables. It also checks both vendor and system paths under `RootForImplicitAbsolutePaths` and deprecates the public `V2RegistriesConf` type.

### Registry configuration and certificate directories (6.0-guide)

The design extends directory lookup for the separate `registries.d` configuration and the per-registry certificate directories under `certs.d` across vendor, system, and user locations. User certificate lookup honors `$XDG_CONFIG_HOME`.

### Signature policy lookup (6.0-guide)

The design resolves a single `policy.json`, with XDG user configuration and `/usr/share/containers/policy.json` as the vendor fallback when the system file is absent.

## Storage library configuration

### Storage library configuration API (6.0-guide)

For Go callers, the design uses `storage.DefaultStoreOptions()` to load the combined configuration and proposes removing `ReloadConfigurationFile()`, `UpdateStoreOptions()`, and `Save()`.

## Container defaults in configuration

### Default container log location (5.7.0)

Set `log_path = "/var/log/podman"` under `[containers]` in `containers.conf` to choose the default location for `k8s-file` logs.

### Default OCI runtime flags (5.7.0)

Set `runtimes_flags` in `containers.conf` to pass default flags to the OCI runtime.

## Security fixes across operations

### Security updates in 5.8.10 and 6.2.0 [^november-notes]

Upgrade to 5.8.10 or 6.2.0 on the corresponding release line for fixes to automatic systemd restarts (CVE-2026-121885), image digest and signature verification (CVE-2026-111361), and enforcement of the default seccomp socket rule (CVE-2026-123876).

### Tar extraction boundaries [^september-notes]

Podman 6.1.1 fixes CVE-2026-17106, which could let tar extraction write files outside the destination directory.

[^september-notes]: Source batch: 2026-09-podman-container-tools-podman-release-notes.

[^november-notes]: Source batch: 2026-11-podman-container-tools-podman-release-notes.
