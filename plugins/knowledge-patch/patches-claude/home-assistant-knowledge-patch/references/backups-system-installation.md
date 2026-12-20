# Backups, System Operations, and Installation

- [Backup scheduling and restore](#backup-scheduling-and-restore)
- [Backup storage and retention](#backup-storage-and-retention)
- [Installation and updates](#installation-and-updates)
- [Apps and Marketplace](#apps-and-marketplace)
- [Network and access](#network-and-access)
- [Storage logs and maintenance](#storage-logs-and-maintenance)
- [Settings and navigation](#settings-and-navigation)
- [Backup setup and pre-update backups](../SKILL.md#backups-and-updates)
- [Installation deprecations and web server migration](../SKILL.md#breaking-changes-and-deprecations)
- [Marketplace setup and HACS migration](../SKILL.md#marketplace-and-hacs-migration)
- [Installation and system upgrades](migrations-breaking-changes.md#installation-and-system-upgrades)

## Backup scheduling and restore

### SSL folder in backups
Version boundary: Changed in 2025.1.3

Backups now always include the SSL folder.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Backup creation requires a running instance
Version boundary: Changed in 2025.3.2

Home Assistant must be running for backup creation to be allowed.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Cloud backup restore during onboarding
Version boundary: Added in 2025.4

During onboarding on a new installation, you can restore a Home Assistant Cloud backup directly from the cloud.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Backup status sensors
Version boundary: Added in 2025.4

The Backup integration exposes sensors for backup monitoring, including when the last backup ran.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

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

### Incomplete backup repair
Version boundary: Added in 2025.6

Home Assistant raises a repair issue if a backup fails to include all intended add-ons or folders.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Backups created by automatic add-on updates
Version boundary: Changed in 2025.6

An automatic add-on update now creates its backup as an add-on backup.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Automatic backup event entity
Version boundary: Added in 2025.6

The Backup integration provides an event entity for tracking automatic backups made by Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Supervisor archive encryption in backup rewrites
Version boundary: Changed in 2026.9.3

When a backup rewrite applies or removes encryption, it now applies that change to `supervisor.tar` as well.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

## Backup storage and retention

### Cloud and integration backup locations
Version boundary: Added in 2025.1

Home Assistant Cloud subscribers can store their latest encrypted backup within a 5 GB allowance and download it from Home Assistant or their Cloud account page. The backup system can accept storage locations from integrations, though none provide additional locations in 2025.1.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Integration-provided backup locations
Version boundary: Added in 2025.2

Google Drive and OneDrive can store backups through their new integrations, and the existing Synology DSM integration can now provide a backup location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backup retention per location
Version boundary: Changed in 2025.2.2

When applying the retention policy, Home Assistant preserves at least one existing backup per backup location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Google Drive setup redirect URL
Version boundary: Changed in 2025.2.2

If My Home Assistant is disabled, Google Drive setup instructions use the external URL from **Settings** → **System** → **Network** as the redirect URL.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Minimum backup retention
Version boundary: Changed in 2025.2.5

Backup retention settings no longer accept zero days or zero copies.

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

### Spaces in WebDAV backup paths
Version boundary: Changed in 2025.3.2

WebDAV now escapes spaces correctly in backup paths.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### WebDAV backup metadata filenames
Version boundary: Changed in 2025.4.2

The WebDAV backup integration loads metadata only from files whose names end in `.metadata.json`.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Configurable backup retention by location
Version boundary: Added in 2025.5

Set a separate backup retention policy for each configured storage location, such as three backups in Google Drive and 25 on a local NAS.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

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

### Backup progress during Core and app updates
Version boundary: Added in 2026.2.3

Home Assistant Core and app updates show a progress indicator during the backup stage.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### IDrive e2 and OneDrive for Business backups
Version boundary: Added in 2026.3

Use an IDrive e2 bucket or OneDrive for Business as a Home Assistant backup location through its corresponding integration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Per-location backup upload progress
Version boundary: Added in 2026.4

The backup page shows whether a backup is being created or uploaded, with an upload percentage for each location that supports reporting. This includes Home Assistant Cloud, WebDAV, Google Drive, both OneDrive integrations, the S3-compatible integrations, and the built-in Supervisor backup.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Dropbox backup destination
Version boundary: Added in 2026.7

Link Dropbox through Home Assistant Cloud Account Linking to make it available as a backup location. Setup requires neither a Home Assistant Cloud subscription nor your own application credentials.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Network storage capacity
Version boundary: Added in 2026.9

In **Settings** → **System** → **Storage**, each reachable network mount shows used and total space, with amber above 85% and red above 95% used. Unreachable mounts show no usage bar.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### SFTP backup storage setup retries
Version boundary: Changed in 2026.9.2

SFTP Storage retries setup when the SSH connection fails.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Local disk storage for backups, media, and shares
Version boundary: Added in 2026.11

In Home Assistant OS, use **Settings** > **System** > **Storage** > **Add storage** > **Local disk** to add an already-formatted internal or USB drive. Home Assistant tracks the filesystem identifier and raises a repair if the disk is disconnected.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Seafile backup destination
Version boundary: Added in 2026.11

The Seafile integration can store Home Assistant backups on your own Seafile server and monitor the libraries you select.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#new-integrations>

## Installation and updates

### Container server host setting
Version boundary: Changed in 2026.1.3

The deprecation of `server_host` was reverted for Container installations.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Supervisor app endpoint access
Version boundary: Changed in Supervisor 2026.03.2

This Supervisor release fixes unintended local-network exposure of unauthenticated app (add-on) endpoints under host networking (CVE-2026-34205).

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Supervisor action failures
Version boundary: Changed in 2026.5

Supervisor integration actions now raise on failure, stopping the calling script or automation. Set `continue_on_error: true` on an action step if the sequence should continue after that action fails.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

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

### Default web address on new Home Assistant OS installations
Version boundary: Changed in 2026.8

New Home Assistant OS installations use a default web address that omits `:8123`.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Home Assistant OS reboot status
Version boundary: Added in 2026.8

The system update entity indicates when a Home Assistant OS update needs a reboot to finish.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Administrator access for update actions
Version boundary: Changed in 2026.9

Installing, skipping, or clearing a skipped update now requires an administrator account. Automations run without a user context and are unaffected, while scripts inherit the initiating user's context, so start a script that performs these actions as an administrator or trigger it from an automation.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Running jobs in the restart dialog
Version boundary: Changed in 2026.9

The restart confirmation lists running automations and scripts and updates the list live as they start or stop.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

## Apps and Marketplace

### Add-on switch entities
Version boundary: Added in 2025.10

Home Assistant exposes switch entities that can control add-ons from dashboards and automations.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Complex add-on configuration in the UI
Version boundary: Added in 2025.10

The add-on configuration UI can edit more complex options, including lists and user accounts.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Home Assistant Labs
Version boundary: Added in 2025.12

**Settings** > **System** > **Labs** offers opt-in previews that may change or disappear. You can take a backup before enabling a preview and disable it without restarting.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Apps in Settings
Version boundary: Changed in 2026.2

Home Assistant OS add-ons are now called **Apps** and are managed under **Settings** > **Apps**.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### App removal in repair flows
Version boundary: Changed in 2026.9.1

Repair flows now warn that removing a Home Assistant app deletes its data.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### Marketplace catalog installation fallback
Version boundary: Changed in 2026.11.3

Marketplace keeps the content already resolved when a catalog installation falls back.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Marketplace card gzip permissions
Version boundary: Changed in 2026.11.3

The gzipped copy of a Marketplace card uses the same file mode as the card.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

## Network and access

### Network discovery browsers
Version boundary: Added in 2025.5

Open **Settings > System > Network** and scroll to the bottom to browse what Home Assistant has discovered via DHCP, mDNS/ZeroConf, or UPnP/SSDP.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Container networking repair
Version boundary: Added in 2025.5

Home Assistant Container raises a Repairs issue if it detects that it is running outside host networking mode.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Expired Home Assistant Cloud subscriptions
Version boundary: Added in 2025.6

The Home Assistant Cloud integration raises a repair issue when your subscription expires.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Authorization server URL preference
Version boundary: Changed in 2025.9.4

The authorization server prefers absolute URLs.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### go2rtc debug UI credentials
Version boundary: Changed in 2025.12

You must set both `username` and `password` when you enable the go2rtc debug UI.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Refresh tokens for deactivated users
Version boundary: Changed in 2025.12.4

Deactivating a Home Assistant user now removes their refresh tokens.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Local-only user access
Version boundary: Changed in 2026.4.4

Home Assistant validates the `local_only` user restriction during WebSocket authentication and for signed requests.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Network visualization search
Version boundary: Added in 2026.4

Use the search box in the ZHA, Z-Wave, or Bluetooth network graph to find a specific device.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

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

### Connectivity settings
Version boundary: Added in 2026.9

Open **Settings** → **Connectivity** to find Matter, Zigbee, Z-Wave, KNX, MQTT, Thread, Bluetooth, Serial, Infrared, Radio frequency, Insteon, and Tags. Existing links still work.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Serial port diagnostics
Version boundary: Added in 2026.9

Under **Settings** → **Connectivity** → **Serial**, check which ports are in use by integrations or apps, which are connected but unused, and which expected ports are missing.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Stream source TLS verification
Version boundary: Changed in 2026.10.1

Stream sources return to unverified TLS by default. The stream integration adds a `verify_ssl` option to enable verification.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Dynamic ports for OAuth loopback redirects
Version boundary: Changed in 2026.10.1

OAuth clients can use dynamic ports with registered loopback redirect URIs.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Refresh tokens for removed users
Version boundary: Changed in 2026.10.2

Removing a Home Assistant user revokes that user's refresh tokens.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### IndieAuth client ID response headers
Version boundary: Changed in 2026.11.3

Home Assistant accepts large response headers when fetching the IndieAuth `client_id`.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### HTTP TLS profile defaults
Version boundary: Changed in 2026.11

The HTTP integration defaults to **Intermediate v6**. Choose **Modern v6** to accept TLS 1.3 only. A repair offers the current profile when the instance uses an older one.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Sign-in at non-local IP addresses
Version boundary: Changed in 2026.11

When signing in through a non-local IP address, including public IPs, global IPv6, and Tailscale addresses, the browser URL's scheme, host, and port must match the request as Home Assistant sees it or sign-in fails with **Invalid client id**. Home Assistant uses the forwarded scheme and host when the reverse proxy is configured as trusted in the HTTP integration.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Storage logs and maintenance

### Recorder statistics action
Version boundary: Added in 2025.6

Use `recorder.get_statistics` to query statistics directly from Recorder in an automation or script.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Device analytics download
Version boundary: Added in 2025.8

You can download a device analytics dump from system diagnostics.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Storage usage metrics
Version boundary: Added in 2025.9

Open **Settings** → **System** → **Storage** to see disk usage and identify what is taking up space.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Duplicate Core log on Home Assistant OS
Version boundary: Added in 2026.1

A configuration option can re-enable the duplicate Core log and requires version 9.22.0 or later when used with the official Terminal & SSH add-on. Support in Advanced SSH & Web Terminal was still pending at release.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Device analytics sharing
Version boundary: Added in 2026.2

Opt in from **Settings** > **System** > **Labs** to share aggregated, anonymized device information with the Open Home Foundation device database. Enabling the Labs feature reveals **Device analytics** in Home Assistant Analytics, where you can use **Preview device analytics** to inspect what is sent and opt out at any time.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Credentials in go2rtc logs
Version boundary: Changed in 2026.9.2

Home Assistant redacts credentials from go2rtc server log output.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Configuration values in schema logs
Version boundary: Changed in 2026.11.2

`empty_config_schema` omits configuration values from its log output.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Time zone validation for Core configuration changes
Version boundary: Changed in 2026.11.3

Home Assistant validates the time zone before applying other Core configuration changes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Credentials in go2rtc stream URLs
Version boundary: Changed in 2026.11.3

Home Assistant skips re-adding go2rtc streams whose URLs contain credentials.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Live integration logs
Version boundary: Added in 2026.11

With debug logging enabled for an integration, select **Show logs** on its page to view and download its logs and those of its libraries, including entries since startup and new entries as they arrive. **Settings** > **System** > **Logs** can also filter errors and raw logs by one or more integrations.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#live-logs-for-each-integration>

### Delete statistics for a time range
Version boundary: Added in 2026.11

In **Settings** > **Tools** > **Statistics**, choose a statistic's delete option, select a date range, and preview the readings before deleting them. Use this to remove bad measurements while retaining the rest of the statistic's history.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#remove-bad-readings-from-your-history>

## Settings and navigation

### Entity picker context and entity IDs
Version boundary: Changed in 2025.5

Entity pickers show device and area names, use them in search, and hide entity IDs by default. To show the IDs, enable **Display entity IDs in picker** in your user settings.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Area, device, and other picker search
Version boundary: Changed in 2025.6

The improved entity search now applies to area, category, floor, label, user, and device pickers. The device picker also shows the device's area and integration.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Sidebar preferences across devices
Version boundary: Changed in 2025.6

Sidebar item order and visibility are saved to your user profile and follow you across devices. The customization dialog lets you drag items into order and toggle visibility with the eye icon.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Search across data table columns
Version boundary: Changed in 2025.11

A single search in a data table can match across multiple columns.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Floor and area ordering
Version boundary: Added in 2025.12

Use **Reorder floors and areas** under **Settings** > **Areas, labels & zones** to drag floors and areas into the desired order. The order applies immediately across built-in dashboards that show them.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Android Companion widgets and Android Auto favorites
Version boundary: Added in 2025.11

Starting with Android Companion app 2025.11, use **Add to** in the entity's more-info dialog to add it to a home screen widget or Android Auto favorites. The options depend on the entity type.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Protocol dashboards in Settings
Version boundary: Changed in 2026.1

Find protocol dashboards in the protocols section immediately after core settings on the **Settings** page. Each entry appears only when its corresponding integration is set up.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Quick search
Version boundary: Changed in 2026.2

Open Quick search with `⌘+K` on macOS or `Ctrl+K` on Windows and Linux, or assign it to a gesture on mobile. Search across Navigate, Commands, Entities, Devices, and Areas, or open directly with the Entities, Devices, or Commands filter selected using `e`, `d`, or `c`, respectively.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Developer tools location
Version boundary: Changed in 2026.2

Open **Developer tools** from **Settings**.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Integration detail search
Version boundary: Added in 2026.5

Use the search field at the top of an integration's detail page to find entries and devices by entry title, device name, manufacturer, model, or area.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Device firmware column
Version boundary: Added in 2026.6

Enable the **Firmware** column from the Devices table options to see installed firmware versions. The column is hidden by default.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Label filters in configuration tables
Version boundary: Added in 2026.6

Filter the Helpers, Automations, Scenes, and Scripts tables by label.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Device, area, and label navigation
Version boundary: Changed in 2026.6

Device pages group related automations, scripts, and scenes in a **Related** card. Area pages link to tables and dashboards filtered to that area, and label navigation now includes scripts and scenes alongside automations.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Tools menu label
Version boundary: Changed in 2026.8

**Developer Tools** is now labeled **Tools**.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Entity ID ordering
Version boundary: Added in 2026.8

When renaming an entity ID in the UI, you can choose the order of its parts.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Entity filters for device details
Version boundary: Added in 2026.8

Filter entities by their device’s manufacturer, model, or model ID.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Related items in search
Version boundary: Changed in 2026.8.0

A device or entity search can surface related groups, people associated with a person entity, and items that share a label or area.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>
