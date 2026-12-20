# Backups, Installation, and System Operations

- [Backup scheduling and retention](#backup-scheduling-and-retention)
- [Backup destinations and encryption](#backup-destinations-and-encryption)
- [Backup restore and monitoring](#backup-restore-and-monitoring)
- [Installation, apps, and updates](#installation-apps-and-updates)
- [Storage, access, and troubleshooting](#storage-access-and-troubleshooting)
- [Installation, updates, and access](breaking-changes.md#installation-updates-and-access)

## Backup scheduling and retention

### Automatic backup scheduling
Version boundary: Added in 2025.1

The backup setup wizard configures frequency and retention and runs the first backup immediately. Scheduled backups run at 4:45 a.m. and report failures through Repairs, while you can run a backup from the backup page at any time using the same settings.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Automatic backup retention
Version boundary: Added in 2025.1

Set how many backups to keep in backup settings. Cleanup runs after each backup and leaves manually created backups alone.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Scheduled backup start-time jitter
Version boundary: Added in 2025.1.2

Scheduled backups now vary their start time around the scheduled time.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### SSL folder in backups
Version boundary: Changed in 2025.1.3

Backups now always include the SSL folder.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Automatic backup times and days
Version boundary: Added in 2025.2

Backup settings let you choose the time of day for automatic backups and which days they run on a weekly schedule.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Automatic backups from automations
Version boundary: Added in 2025.2

Use `backup.create_automatic` to run a backup with your configured backup settings from an automation. This lets you pick a custom trigger or wait for network storage before starting the backup.

```yaml
actions:
  - action: backup.create_automatic
```

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backups before updates
Version boundary: Changed in 2025.2

On Home Assistant OS, the pre-update backup toggle returns and defaults to off for Core and add-ons. Enabling it for Core creates a full automatic backup and syncs it to the configured locations before updating, while enabling it for an add-on saves only that add-on and its data, keeps one such backup per add-on, and preserves manually created backups.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backup retention per location
Version boundary: Changed in 2025.2.2

When applying the retention policy, Home Assistant preserves at least one existing backup per backup location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Minimum backup retention
Version boundary: Changed in 2025.2.5

Backup retention settings no longer accept zero days or zero copies.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backup creation requires a running instance
Version boundary: Changed in 2025.3.2

Home Assistant must be running for backup creation to be allowed.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Spaces in WebDAV backup paths
Version boundary: Changed in 2025.3.2

WebDAV now escapes spaces correctly in backup paths.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Configurable backup retention by location
Version boundary: Added in 2025.5

Set a separate backup retention policy for each configured storage location, such as three backups in Google Drive and 25 on a local NAS.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Backup before a Home Assistant OS upgrade
Version boundary: Added in 2025.5

The operating system update dialog can create and upload a backup to all enabled backup locations before starting the upgrade. It uses your automatic backup settings when configured and otherwise backs up settings, history, and add-ons.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Default for the pre-upgrade backup toggle
Version boundary: Added in 2025.5

In backup settings, **Backup before upgrade** makes the upgrade toggle default to enabled. Otherwise it defaults to disabled, and add-ons have their own preference.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Restart waits for an active backup
Version boundary: Changed in 2025.5

When you request a Home Assistant restart during a backup, the restart waits for the backup to finish.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Unrecognized files in backup archives
Version boundary: Changed in 2025.5.1

Home Assistant leaves unrecognized files in backup archives unchanged when encrypting or decrypting a backup.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Backups created by automatic add-on updates
Version boundary: Changed in 2025.6

An automatic add-on update now creates its backup as an add-on backup.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Backup progress during Core and app updates
Version boundary: Added in 2026.2.3

Home Assistant Core and app updates show a progress indicator during the backup stage.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

## Backup destinations and encryption

### Backup encryption and restore
Version boundary: Changed in 2025.1

The new backup system replaces the optional password with a mandatory AES-128 encryption key. Download the emergency kit during setup or from backup settings and keep the key for restores, which are now supported on all installation methods, including Home Assistant Container.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Cloud and integration backup locations
Version boundary: Added in 2025.1

Home Assistant Cloud subscribers can store their latest encrypted backup within a 5 GB allowance and download it from Home Assistant or their Cloud account page. The backup system can accept storage locations from integrations, though none provide additional locations in 2025.1.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Backup encryption by location
Version boundary: Changed in 2025.2

You can turn off encryption separately for each backup location except Home Assistant Cloud, where it is always enabled. Backups downloaded through the Home Assistant interface are always delivered unencrypted, even if they are encrypted at the storage location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Integration-provided backup locations
Version boundary: Added in 2025.2

Google Drive and OneDrive can store backups through their new integrations, and the existing Synology DSM integration can now provide a backup location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Google Drive setup redirect URL
Version boundary: Changed in 2025.2.2

If My Home Assistant is disabled, Google Drive setup instructions use the external URL from **Settings** → **System** → **Network** as the redirect URL.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backup filenames on storage locations
Version boundary: Changed in 2025.2

Filenames at backup storage locations now include the date and time the backup was created, so you can identify a backup from its filename outside Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Resumable Google Drive backup uploads
Version boundary: Changed in 2025.2.2

The Google Drive integration uses resumable uploads for backups.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Azure Storage and WebDAV backup locations
Version boundary: Added in 2025.3

Configure the Azure Storage or WebDAV integration to use Azure Storage or a WebDAV-compatible service as a backup location.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### WebDAV backup metadata filenames
Version boundary: Changed in 2025.4.2

The WebDAV backup integration loads metadata only from files whose names end in `.metadata.json`.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Amazon S3 backup location
Version boundary: Added in 2025.5

Use the AWS S3 integration to store Home Assistant backups in an Amazon S3 bucket.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### SFTP backup storage
Version boundary: Added in 2025.10

The SFTP Storage integration can provide a remote backup location over SFTP.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Backblaze B2 backups
Version boundary: Added in 2025.12

A Backblaze B2 cloud storage bucket can be used as a Home Assistant backup location.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Cloudflare R2 backups
Version boundary: Added in 2026.2

The Cloudflare R2 integration provides a storage location for Home Assistant backups.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Backblaze B2 backup metadata timeout
Version boundary: Changed in 2026.2.2

Backblaze B2 metadata downloads time out to prevent a stalled download from hanging a backup.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### IDrive e2 and OneDrive for Business backups
Version boundary: Added in 2026.3

Use an IDrive e2 bucket or OneDrive for Business as a Home Assistant backup location through its corresponding integration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Per-location backup upload progress
Version boundary: Added in 2026.4

The backup page shows whether a backup is being created or uploaded, with an upload percentage for each location that supports reporting. This includes Home Assistant Cloud, WebDAV, Google Drive, both OneDrive integrations, the S3-compatible integrations, and the built-in Supervisor backup.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### WebDAV timeout
Version boundary: Changed in 2026.5.2

The WebDAV client timeout increases from 10 seconds to 30 seconds.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### WebDAV setup retry
Version boundary: Changed in 2026.6.4

WebDAV retries setup after a connection error.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Dropbox backup destination
Version boundary: Added in 2026.7

Link Dropbox through Home Assistant Cloud Account Linking to make it available as a backup location. Setup requires neither a Home Assistant Cloud subscription nor your own application credentials.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### SFTP backup storage setup retries
Version boundary: Changed in 2026.9.2

SFTP Storage retries setup when the SSH connection fails.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Supervisor archive encryption in backup rewrites
Version boundary: Changed in 2026.9.3

When a backup rewrite applies or removes encryption, it now applies that change to `supervisor.tar` as well.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### Seafile backup destination
Version boundary: Added in 2026.11

The Seafile integration can store Home Assistant backups on your own Seafile server and monitor the libraries you select.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#new-integrations>

## Backup restore and monitoring

### Cloud backup restore during onboarding
Version boundary: Added in 2025.4

During onboarding on a new installation, you can restore a Home Assistant Cloud backup directly from the cloud.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Backup status sensors
Version boundary: Added in 2025.4

The Backup integration exposes sensors for backup monitoring, including when the last backup ran.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Incomplete backup repair
Version boundary: Added in 2025.6

Home Assistant raises a repair issue if a backup fails to include all intended add-ons or folders.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Automatic backup event entity
Version boundary: Added in 2025.6

The Backup integration provides an event entity for tracking automatic backups made by Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

## Installation, apps, and updates

- [Core and Supervised installations and 32-bit architectures](breaking-changes.md#core-and-supervised-installations-and-32-bit-architectures)
- [Python dependency installation for standalone Core](breaking-changes.md#python-dependency-installation-for-standalone-core)

### Container networking repair
Version boundary: Added in 2025.5

Home Assistant Container raises a Repairs issue if it detects that it is running outside host networking mode.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Add-on switch entities
Version boundary: Added in 2025.10

Home Assistant exposes switch entities that can control add-ons from dashboards and automations.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Complex add-on configuration in the UI
Version boundary: Added in 2025.10

The add-on configuration UI can edit more complex options, including lists and user accounts.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Supervisor-managed update progress
Version boundary: Added in 2025.11

Supervisor-managed Home Assistant and add-on updates report progress through download and unpacking.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Recorder database schema 51 migration
Version boundary: Changed in 2025.11.2

This patch corrects the Recorder database migration to schema 51.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Duplicate Core log on Home Assistant OS
Version boundary: Added in 2026.1

A configuration option can re-enable the duplicate Core log and requires version 9.22.0 or later when used with the official Terminal & SSH add-on. Support in Advanced SSH & Web Terminal was still pending at release.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Grouped updates
Version boundary: Added in 2026.7

In **Settings** > **Updates**, **Update all** starts updates for the selected integration or app group without a confirmation dialog. Apply Core, Operating System, and Supervisor updates individually, and use **Show skipped updates** to find skipped updates, which are excluded from **Update all**.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Raspberry Pi bootloader updates
Version boundary: Added in 2026.7

On supported boards with Home Assistant Operating System 18 or newer, apply the bootloader EEPROM update in **Settings** > **Updates** and reboot when prompted. A Raspberry Pi 4 must boot from an SD card for the entity to appear, and Home Assistant Yellow with a Compute Module 4 is unsupported.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Package index fallback
Version boundary: Changed in 2026.7.1

Package installation falls back to PyPI when the extra package index is down.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Home Assistant OS reboot status
Version boundary: Added in 2026.8

The system update entity indicates when a Home Assistant OS update needs a reboot to finish.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Running jobs in the restart dialog
Version boundary: Changed in 2026.9

The restart confirmation lists running automations and scripts and updates the list live as they start or stop.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### App removal in repair flows
Version boundary: Changed in 2026.9.1

Repair flows now warn that removing a Home Assistant app deletes its data.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

## Storage, access, and troubleshooting

### Storage usage metrics
Version boundary: Added in 2025.9

Open **Settings** → **System** → **Storage** to see disk usage and identify what is taking up space.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Authorization server URL preference
Version boundary: Changed in 2025.9.4

The authorization server prefers absolute URLs.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Refresh tokens for deactivated users
Version boundary: Changed in 2025.12.4

Deactivating a Home Assistant user now removes their refresh tokens.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Trusted proxy networks in recovery
Version boundary: Changed in 2026.7.2

The stored recovery HTTP configuration preserves the full trusted proxy network.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Home Assistant Cloud guided setup
Version boundary: Added in 2026.8

Home Assistant Cloud offers a guided setup you can defer and resume later. Open the individual feature pages from the Cloud overview to manage settings for remote access, backups, or voice assistants.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Remote login source IPs
Version boundary: Changed in 2026.9

Home Assistant Cloud passes the originating IP address through for remote login attempts. Invalid login reports can identify the remote IP, and IP banning can apply to Cloud connections.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Cloud signup after email confirmation
Version boundary: Changed in 2026.9

Confirming the email address after signing up for Home Assistant Cloud now signs you in automatically. You can proceed directly to remote access, voice, or backup setup.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Network storage capacity
Version boundary: Added in 2026.9

In **Settings** → **System** → **Storage**, each reachable network mount shows used and total space, with amber above 85% and red above 95% used. Unreachable mounts show no usage bar.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Refresh tokens for removed users
Version boundary: Changed in 2026.10.2

Removing a Home Assistant user revokes that user's refresh tokens.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Time zone validation for Core configuration changes
Version boundary: Changed in 2026.11.3

Home Assistant validates the time zone before applying other Core configuration changes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Live integration logs
Version boundary: Added in 2026.11

With debug logging enabled for an integration, select **Show logs** on its page to view and download its logs and those of its libraries, including entries since startup and new entries as they arrive. **Settings** > **System** > **Logs** can also filter errors and raw logs by one or more integrations.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#live-logs-for-each-integration>

### Local disk storage for backups, media, and shares
Version boundary: Added in 2026.11

In Home Assistant OS, use **Settings** > **System** > **Storage** > **Add storage** > **Local disk** to add an already-formatted internal or USB drive. Home Assistant tracks the filesystem identifier and raises a repair if the disk is disconnected.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>
