# Migration and configuration

## Move from BoltDB to SQLite

### BoltDB deprecation warning
Version boundary: Added in 5.6.0

Podman adds a warning for installations still using BoltDB ahead of its planned removal in 6.0. The warning is hidden by default in 5.6.0, with default visibility planned for 5.7.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### BoltDB warning visibility
Version boundary: Changed in 5.7.0

The warning for installations using BoltDB is now visible by default. Set `SUPPRESS_BOLTDB_WARNING=true` to suppress it.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### BoltDB migration on reboot
Version boundary: Changed in 5.8.0

Podman automatically attempts to migrate legacy BoltDB databases to SQLite on reboot. If automatic migration is unavailable, use `podman system migrate --migrate-db` to force the migration.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Recovery from partial BoltDB migration
Version boundary: Changed in 5.8.1

This release fixes a reboot migration bug that could leave some containers in BoltDB and others in SQLite when Quadlets were in use. Automatic recovery is unavailable for affected 5.8.0 installations. If all containers use Quadlets and there are no persistent containers, pods, or volumes, rename `db.sql` in Podman's storage directory to `db.sql.bak`, then reboot with 5.8.1 to retry migration.

Source: <https://github.com/containers/podman/releases/tag/v5.8.1>

### BoltDB state backend
Version boundary: Removed in 6.0.0

Podman drops BoltDB as a state backend. Starting Podman 6 with BoltDB in use triggers an automatic attempt to migrate its state to SQLite.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Preparing for manual BoltDB migration
Version boundary: unversioned, documented as of 2026-12-20

A reboot is generally preferred for BoltDB migration because it reduces the chance of races with other Podman processes. Before running `podman system migrate --migrate-db`, all other Podman commands should be shut down, including manually stopping systemd-activated services such as `podman system service` and Quadlets.

Source: <https://docs.podman.io/en/latest/markdown/podman-system-migrate.1.html>

### Required BoltDB migration and database retention
Version boundary: unversioned, documented as of 2026-12-20

If database migration is required, Podman fails to run and tells you to use `podman system migrate --migrate-db` or reboot. Migration leaves the legacy BoltDB database in place, so no data loss should occur even if migration fails.

Source: <https://docs.podman.io/en/latest/markdown/podman-system-migrate.1.html>

## 6.0 configuration design target

### Shared configuration locations
Version boundary: Changed in 6.0 (design target)

On Linux and macOS, the design puts `containers.conf`, `storage.conf`, and `registries.conf` under `/usr/share/containers`, `/etc/containers`, and `$XDG_CONFIG_HOME/containers`. The user lookup also applies to UID 0 and falls back to `$HOME/.config/containers` when `XDG_CONFIG_HOME` is empty. FreeBSD uses `/usr/local/share/containers` and `/usr/local/etc/containers` for the system paths. Windows uses `%ProgramData%/containers` and `%APPDATA%/containers` for the system and user paths, respectively.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Main-file and drop-in precedence
Version boundary: Changed in 6.0 (design target)

The design reads only the first existing main file in user, administrator, then vendor order. An empty user main file therefore masks both system main files. Drop-ins are still read and use vendor, administrator, then user directory precedence. Within each vendor or administrator location, `<name>.conf.d/` comes first, then `<name>.rootful.conf.d/` for UID 0 or `<name>.rootless.conf.d/` followed by the matching `<name>.rootless.conf.d/<UID>/` for nonzero UIDs. The user location supplies `<name>.conf.d/`.

For each `.conf` basename, only the file from the last matching directory is read. The loader then reads the surviving files in lexicographic filename order, with later files overriding earlier settings. An empty user `10-vendor.conf` masks the vendor file of the same name, while a distinct vendor `99-important.conf` sorts after a user `33-local.conf`.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Configuration environment overrides
Version boundary: Changed in 6.0 (design target)

The design uses `CONTAINERS_STORAGE_CONF` and `CONTAINERS_REGISTRIES_CONF` to select the only file to read. Their `_OVERRIDE` counterparts load the specified file last after the normal search. For `containers.conf`, the names are `CONTAINERS_CONF` and `CONTAINERS_CONF_OVERRIDE`. The registry variables would also be available to other users of the image library.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Appending TOML string arrays
Version boundary: Added in 6.0 (design target)

The design extends the existing `containers.conf` append syntax to the other TOML configuration files. Use the inline `append` attribute on a string array to extend the previously loaded values. An array assignment normally replaces them.

```toml
field = ["val", {append = true}]
```

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Rootless containers configuration
Version boundary: Removed in 6.0 (design target)

The design drops the standalone `/etc/containers/containers.rootless.conf` introduced in 5.7. Put administrator defaults for rootless users in `/etc/containers/containers.rootless.conf.d/`, or in its numeric UID subdirectory for a single user.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Rootless storage path
Version boundary: Deprecated in 6.0 (design target)

The design deprecates `rootless_storage_path`. Administrators can set `graphroot` in a rootless storage drop-in such as `/etc/containers/storage.rootless.conf.d/50-graphroot.conf`.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Storage library configuration API
Version boundary: Changed in 6.0 (design target)

Storage library callers should use only `DefaultStoreOptions()` to parse the configuration and get the cached `StoreOptions`. The design calls for removing public APIs including `ReloadConfigurationFile()`, `UpdateStoreOptions()`, and `Save()`.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Legacy registry configuration
Version boundary: Removed in 6.0 (design target)

The design drops the V1 layout from the main `registries.conf`, so migrate V1 files to V2. It also proposes removing `REGISTRIES_CONFIG_PATH` in favor of `CONTAINERS_REGISTRIES_CONF`.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Registry library path overrides
Version boundary: Changed in 6.0 (design target)

In the image library's `SystemContext`, the design extends `RootForImplicitAbsolutePaths` to cover both `/usr` and `/etc` locations. Setting `SystemRegistriesConfPath` or `SystemRegistriesConfDirPath` would read the specified file or directory and bypass normal discovery and the registry environment overrides.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Registry library configuration type
Version boundary: Deprecated in 6.0 (design target)

The design proposes deprecating `V2RegistriesConf` while keeping compatibility for existing consumers. A separate type would carry the string-array append attributes.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Registry trust directories
Version boundary: Changed in 6.0 (design target)

The design proposes using the shared drop-in search locations for `registries.d` and extending the search locations for `certs.d`, including `XDG_CONFIG_HOME` support for certificates. Entries in `certs.d` are directories named for each registry.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Image policy lookup
Version boundary: Changed in 6.0 (design target)

The design calls for `XDG_CONFIG_HOME` support for `policy.json` and a fallback to `/usr/share/containers/policy.json` when `/etc/containers/policy.json` is absent. The 6.0 proposal limits policy lookup to a main file.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### System service configuration reload
Version boundary: Removed in 6.0 (design target)

The design removes configuration reloading from `podman system service`. To reread configuration, stop and start the service. Running containers can continue while the service restarts.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

### Storage configuration path in podman info
Version boundary: Removed in 6.0 (design target)

The design drops the single `storage.conf` path from `podman info` output because storage configuration can come from several files.

Source: <https://github.com/podman-container-tools/podman/blob/main/contrib/design-docs/config-file-parsing.md>

## System configuration and maintenance

### API socket after a system reset
Version boundary: Changed in 5.5.0

`podman system reset` preserves the user's `podman.sock` API socket.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Quick storage checks
Version boundary: Changed in 5.6.0

`podman system check --quick` skips checking layer digests.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Temporary directory cleanup on reboot
Version boundary: Changed in 5.6.1

The systemd tmpfiles script recursively removes Podman's temporary directories in `/tmp` so Podman works after reboot on hosts where `/tmp` is not a tmpfs.

Source: <https://github.com/containers/podman/releases/tag/v5.6.1>

### Log path and OCI runtime defaults
Version boundary: Added in 5.7.0

In `containers.conf`, `log_path` sets the default location of container logs for the `k8s-file` driver. Use `runtimes_flags` to set default flags for the OCI runtime.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

## Build and package Podman

### Go build requirement
Version boundary: Changed in 5.3.0

Building Podman requires Go 1.22 or newer.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Build origin in version and info output
Version boundary: Added in 5.4.0

Packagers can set `BUILD_ORIGIN` when building Podman with the Makefile, for example `BUILD_ORIGIN='Example distribution' make`. `podman version` and `podman info` report that value.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Go build requirement
Version boundary: Changed in 5.5.0

Building Podman requires Go 1.23 or later.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Dynamic SQLite linking for builds
Version boundary: Changed in 5.6.0

The Makefile attempts to link SQLite dynamically when the local library and header are installed. Packagers building without the Makefile can force dynamic linking with the `libsqlite3` build tag.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Go build requirement
Version boundary: Changed in 5.7.0

Building Podman requires Go 1.24.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Go build requirement
Version boundary: Changed in 6.2.0

Building Podman requires Go 1.26 or later.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>
