# Compatibility, Upgrades, and Installation

## Upgrade checks and removed configuration

### Removed 9.3 settings and plugins

Attribution: `9.2-9.3`.

Remove `innodb_undo_tablespaces`, `innodb_log_file_size`, and `innodb_log_files_in_group` from server configs and `--restore-privilege-tables` from `ndb_restore` invocations. The `version_tokens` plugin, its functions, `VERSION_TOKEN_ADMIN`, and `version_tokens_session` and `version_tokens_session_number` were deprecated in 9.2 and removed in 9.3.

### Removed settings and replication plugins

Attribution: `9.4-9.6`.

Remove `temptable_use_mmap` from 9.4 configurations. For 9.5, remove `group_replication_allow_local_lower_version_join` and `replica_parallel_type`, and replace `semisync_master` and `semisync_slave` with `semisync_source` and `semisync_replica`.

### Upgrade checks for stored expressions

Attribution: `9.2-9.3`.

In 9.3, upgrades check whether tables using constraints, default expressions, partitioning expressions, or virtual columns can still open. The default `--check-table-functions=ABORT` logs failures and stops the upgrade so you can repair them on the old version, while `--check-table-functions=WARN` logs failures and continues.

### Innovation release downgrade restriction

Attribution: `9.2-9.3`.

Starting with 9.3, the server blocks downgrades between Innovation releases, including patch releases within the same series.

### Spatial index rebuild on upgrade

Attribution: `9.2-9.3`.

When upgrading to 9.2, drop spatial indexes before upgrading and recreate them afterward, or rebuild them immediately after upgrading before using the affected tables. In 9.3, `CHECK TABLE places EXTENDED;` also verifies that the spatial index bounding rectangles match those in the clustered records.

## Installation and platform support

### Enterprise Linux 10 support

Attribution: `9.2-9.3`.

9.3 adds support for Enterprise Linux 10.

### Installation changes

Attribution: `9.4-9.6`.

9.4 allows rootless installation with Debian packages, supports RPM and Yum repository installation on Enterprise Linux 10, and requires Visual C++ Redistributable 14.42 or later to run the Windows MSI installer. 9.5 supports side-by-side installation of different Innovation and LTS releases.

### Enterprise Linux 7 support removal

Attribution: `9.7.2`.

Support for Enterprise Linux 7 and the associated generic glibc 2.17 build has ended.

### OpenSSL compatibility

Attribution: `2026-10-mysql-release-notes`.

Build and packaging checks enforce OpenSSL 1.1.1 as the minimum supported version. Source builds also support OpenSSL 4.0.

## Windows configuration

### Windows Configurator CLI

Attribution: `9.2-9.3`.

The CLI added in 9.2 supports only `--action=configure` in that release. In 9.3, other actions run, `--install-sample-database` takes effect, and upgrading a non-default instance port no longer requires `--old-instance-protocol`.

Attribution: `9.4-9.6`.

In 9.4, `MYSQL_PWD` can name a password file, and the root password requirement and four-character minimum apply only to new configurations. In 9.6, the CLI strips surrounding quotes or backticks from passwords, rejects `--general-log-file` when the general log is disabled, and requires TCP/IP for `--open-win-firewall`.

### Windows named-pipe group validation

Attribution: `9.7.0`.

Windows Configurator now returns an error when the group named by `--named-pipe-full-access-group` does not exist.

## Release identity

### Four-part release identity

Attribution: `2026-10-mysql-release-notes`.

Read `MAJOR.MINOR.PATCH.UPDATE` with `SELECT VERSION_WITH_UPDATE(), @@GLOBAL.version_with_update;` or `mysqld --version-with-update`, and use `mysql_get_client_info_with_version_update()` and `mysql_get_server_info_with_version_update()` for the library and connected server versions in C. An unspecified update is `0`, `mysql_upgrade_history` records exact update transitions, and `VERSION()`, `@@version`, the Classic handshake, and numeric version IDs use the three-part identity.
