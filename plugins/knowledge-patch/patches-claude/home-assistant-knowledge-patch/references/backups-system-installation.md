# Backups, System Operations, and Installation

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [Backups and restore](#backups-and-restore)

- [Installation, updates and system settings](#installation-updates-and-system-settings)

- [Logs, history and diagnostics](#logs-history-and-diagnostics)

- [Network, authentication and Cloud](#network-authentication-and-cloud)

- [Storage](#storage)

## Backups and restore

### Automatic backup event entity

(2025.6) Use the new automatic backup event entity to track scheduled or otherwise automatic backup runs in automations. [Backup changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Automatic backup setup and scheduling

(2025.1) The first visit to Backups after upgrading opens a wizard that generates an encryption key, configures backup frequency and retention, and starts the first backup. Scheduled backups run at 04:45, with variable start times introduced in 2025.1.2. Check Repairs if a scheduled backup fails.

### Azure Storage and WebDAV backups

(2025.3) Use the Azure Storage or WebDAV integration to add a backup destination.

### Backblaze B2 backup timeout

(2026.2) Starting in 2026.2.2, Backblaze B2 metadata downloads time out so an unresponsive download cannot indefinitely stall a backup. [B2 metadata timeout](https://github.com/home-assistant/core/pull/162562)

### Backblaze B2 backups

(2025.12) Configure a Backblaze B2 bucket as a backup location. [Backblaze B2](https://www.home-assistant.io/integrations/backblaze_b2)

### Backup archive files

(2025.5) Starting in 2025.5.1, the backup system leaves unrecognized files in backup archives untouched during encryption and decryption. [Backup archive handling](https://github.com/home-assistant/core/pull/144495)

### Backup before an OS upgrade

(2025.5) The Home Assistant OS update dialog can create a backup before upgrading. It uses the automatic backup settings and uploads to all enabled destinations before the upgrade begins. Without an automatic backup configuration, it backs up settings, history, and add-ons. [OS upgrade backups](https://www.home-assistant.io/blog/2025/05/07/release-20255/#backup-before-upgrading-the-home-assistant-operating-system)

### Backup creation availability

(2025.3) Starting in 2025.3.2, Home Assistant must be running to create a backup.

### Backup destinations and Google Drive setup

(2025.2) Google Drive, OneDrive, and Synology DSM can now serve as backup destinations. Starting with 2025.2.2, if My Home Assistant is disabled, Google Drive setup uses the external URL from **Settings > System > Network** for its OAuth redirect instructions.

### Backup encryption and restore

(2025.1) The redesigned backup system uses AES-128 encryption and replaces optional passwords with a required encryption key. Download the emergency kit during setup or from backup settings and keep the key for restores, which now work on all installation methods, including Container.

### Backup encryption by location

(2025.2) Turn off encryption individually for backup locations that should store readable archives. Home Assistant Cloud always stores encrypted backups, and every backup downloaded through the instance's interface arrives unencrypted, including downloads from Cloud storage.

### Backup filenames

(2025.2) Backups stored at configured destinations now include the creation date and time in their filenames, so you can identify the intended archive directly in storage.

### Backup progress during updates

(2026.2) Starting in 2026.2.3, Core and App updates show a progress indicator during the backup stage. [Update backup progress](https://github.com/home-assistant/core/pull/162683)

### Backup restore and size monitoring

(2026-11-home-assistant-documentation) Restoring a backup no longer requires free space for a full temporary copy. Monitor automatic backup size with the **Last successful automatic backup size** sensor. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

### Backup retention by location

(2025.5) Set a separate retention policy for each backup destination. For example, keep three backups in cloud storage and 25 on a local NAS. [Per-location retention](https://www.home-assistant.io/blog/2025/05/07/release-20255/#per-location-backup-retention-policy-settings)

### Backup retention safeguards

(2025.2) Starting with 2025.2.2, retention pruning preserves at least one existing backup per backup location. Starting with 2025.2.5, the retention setting requires at least one day or one copy, depending on the selected policy.

### Backup status sensors

(2025.4) Use the Backup integration's sensors to track backup activity, such as when a backup last ran. [Backup integration](https://www.home-assistant.io/integrations/backup)

### Backup storage locations

(2025.1) Automatic backups can go to local disk or Home Assistant Cloud, and integrations can provide additional destinations. Cloud subscribers get 5 GB for their latest encrypted backup, which they can download from their instance or their Cloud account page.

### Backup upload progress by location

(2026.4) The backup page shows whether it is creating or uploading a backup, with separate upload percentages for locations whose backup agents report progress. Supported locations include local Supervisor storage, Home Assistant Cloud, WebDAV, Google Drive, both OneDrive integrations, and S3-compatible storage. [Upload progress](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes) · [Backup agent API](https://developers.home-assistant.io/blog/2026/03/11/backup-upload-progress/)

### Backups before updates

(2025.2) On Home Assistant OS, the update backup toggle defaults to off for both Core and add-ons, and the Core update dialog shows the last backup time and offers to sync a full automated backup to the configured locations before updating. For add-on updates, the toggle backs up that add-on and its data, replacing the previous update-triggered backup for that add-on while preserving manually created backups.

### Backups from automatic add-on updates

(2025.6) An automatic add-on update now creates an add-on backup when the update takes a backup. [Backup changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Cloud backup restore during onboarding

(2025.4) During setup of a new Home Assistant installation, select the Home Assistant Cloud restore option to restore the backup directly. Keep the backup encryption key available for the restore.

### Cloudflare R2 backups

(2026.2) Add the Cloudflare R2 integration to use R2 as a backup destination. Home Assistant 2026.2.1 corrects multipart uploads for R2 and S3. [R2 backup destination](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-integrations) · [Multipart upload fix](https://github.com/home-assistant/core/pull/162278)

### Custom backup schedules

(2025.2) Set a backup time and choose which days to run weekly backups in the backup settings. Use `backup.create_automatic` in an automation to run a backup with the configured automatic backup settings after your own triggers and conditions.

### Dropbox backup location

(2026.7) Link Dropbox through Home Assistant Cloud Account Linking to make it available as a backup location. You can use account linking without a Home Assistant Cloud subscription or custom application credentials. [Dropbox backup setup](https://www.home-assistant.io/blog/2026/07/01/release-20267/#new-integrations)

### IDrive e2 and OneDrive for Business backups

(2026.3) Use the IDrive e2 integration to store backups in an IDrive e2 bucket or the OneDrive for Business integration to store them in a business OneDrive account. [IDrive e2](https://www.home-assistant.io/integrations/idrive_e2) · [OneDrive for Business](https://www.home-assistant.io/integrations/onedrive_for_business)

### On-demand backups and retention

(2025.1) Use Backup now to run an automatic backup immediately with the scheduled backup settings. The retention count is enforced after each backup, so use a manual backup when you want to choose the contents and keep it outside automatic cleanup.

### Repairs for incomplete backups

(2025.6) Check Repairs when an archive was created but one or more add-ons or folders failed to back up. Home Assistant now reports these partial failures. [Backup changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Restart during a backup

(2025.5) A Home Assistant restart requested during a backup waits for the backup to finish. [Restart behavior](https://www.home-assistant.io/blog/2025/05/07/release-20255/#waiting-for-the-backup-to-finish-on-restarts)

### S3 backup destination

(2025.5) Use the AWS S3 integration to add an Amazon S3 bucket as a backup location. [AWS S3](https://www.home-assistant.io/integrations/aws_s3)

### SFTP backup storage

(2025.10) Add the SFTP Storage integration to use a remote SFTP server as a Home Assistant backup destination. [SFTP Storage](https://www.home-assistant.io/integrations/sftp_storage)

### SFTP backup storage setup retry

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, SFTP Storage retries setup when the SSH connection fails. [SFTP setup retry](https://github.com/home-assistant/core/pull/181769)

### SSL files in backups

(2025.1) Starting in 2025.1.3, backups always include the SSL folder.

### Supervisor data in backup rewrites

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, backup rewrites encrypt or decrypt `supervisor.tar` along with the rest of the backup data being converted. [Backup rewrite handling](https://github.com/home-assistant/core/pull/182220)

### Synology DSM backup listing

(2025.5-update-2) 2025.5.3 fixes a listing limit that hid some archives stored at a Synology DSM backup location. [Synology DSM backup listing](https://github.com/home-assistant/core/pull/145342)

### Upgrade backup toggle defaults

(2025.5) In backup settings, set whether the backup toggle starts enabled in upgrade dialogs. Add-on upgrades have a separate default. [Upgrade backup preferences](https://www.home-assistant.io/blog/2025/05/07/release-20255/#set-the-default-backup-preference-for-upgrades)

### WebDAV backup metadata filenames

(2025.4-update-2) Starting in 2025.4.2, WebDAV only loads backup metadata from files ending in `.metadata.json`. Preserve this suffix when moving backup metadata into a WebDAV backup location. [WebDAV metadata loading](https://github.com/home-assistant/core/pull/142388)

### WebDAV setup retries

(2026.6-update-2) Starting in 2026.6.4, the WebDAV integration retries setup after a connection error. [WebDAV retry behavior](https://github.com/home-assistant/core/pull/174077)

### WebDAV timeout

(2026.5-update-2) The WebDAV client timeout increases from 10 to 30 seconds in 2026.5.2. [WebDAV timeout](https://github.com/home-assistant/core/pull/170476)

## Installation, updates and system settings

### Activity export and reset

(2026.8) The Activity panel can download a CSV or clear and reset activity. [Activity panel](https://www.home-assistant.io/changelogs/#and-a-few-more)

### Add-on control and configuration

(2025.10) Add-ons now have switch entities for controlling them from dashboards and automations. Their configuration UI also handles more complex options such as lists and user accounts. [Release notes](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes)

### Add-on WebSocket ping and pong payloads

(2025.9-update-2) Starting in 2025.9.1, the add-on WebSocket proxy forwards the data carried in ping and pong frames. [WebSocket proxy fix](https://github.com/home-assistant/core/pull/151654)

### Administrator permissions for update actions

(2026.9) Installing an update, skipping it, and clearing a skip now require an administrator when a user invokes the action, including through a script. An automation can call the actions without a user context. [Update permissions](https://github.com/home-assistant/core/pull/178232)

### Advanced mode removed

(2026.6) Features previously gated by the user profile's **Advanced mode** toggle are now available by default. Custom data entry flows that depend on advanced mode should account for its deprecation. [Advanced mode](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes) · [Data entry flows](https://developers.home-assistant.io/blog/2026/05/26/advanced-mode-config-flow-deprecation)

### App removal in Repairs

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, the repair flow warns that removing an app also deletes its data. [App removal warning](https://github.com/home-assistant/core/pull/181009)

### Apps replace Add-ons in Settings

(2026.2) Open **Settings > Apps** to manage the standalone software previously called add-ons on Home Assistant OS. [Apps rename](https://www.home-assistant.io/blog/2026/02/04/release-20262/#add-ons-are-now-called-apps)

### Blueprint WebSocket permissions

(2026.1) Starting in 2026.1.2, blueprint WebSocket commands require an administrator account. [Blueprint permissions](https://github.com/home-assistant/core/pull/161008)

### Connectivity settings

(2026.9) Open **Settings > Connectivity** to find protocol panels such as Matter, Zigbee, Z-Wave, KNX, MQTT, Thread, Bluetooth, Serial, Infrared, and Radio frequency. Insteon and Tags also appear there. [Connectivity settings](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### Container bind address

(2026.1) Home Assistant Container users can keep using `server_host` to set the HTTP bind address. Version 2026.1.3 reverses its deprecation for Container installations. [Container configuration](https://github.com/home-assistant/core/pull/161443)

### Container host networking repair

(2025.5) Home Assistant Container raises a Repairs issue when it detects the container is running without host networking. Check the container's network mode if this repair appears. [Container networking check](https://www.home-assistant.io/blog/2025/05/07/release-20255/#other-noteworthy-changes)

### Container image compression

(2026.3) Container images now use `zstd` compression, supported by Docker 23.0.0 and containerd 1.5.0 or later. Check `zstd` support before updating on older runtimes. [Container image change](https://github.com/home-assistant/core/pull/160665)

### Developer Tools and theme locations

(2026.2) Open **Developer Tools** from **Settings**, where the template editor now previews results inline as you type. Select a theme from **User profile** to apply it across devices signed in as that user. [Developer Tools and template previews](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes) · [Theme settings](https://www.home-assistant.io/blog/2026/02/04/release-20262/#ux-and-visual-upgrades)

### Developer tools States columns

(2026.7-update-2) Hide the **Device** and **Area** columns from the **States** tab in Developer tools. [States table columns](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Device and Assist shortcuts

(2025.1) Press `d` to open the device Quickbar or `a` to open Assist.

### Entity ID editing

(2026.8) Edit entity IDs directly in the UI and choose the order of their name components to fit your naming convention. [Entity ID editing](https://www.home-assistant.io/changelogs/#your-entity-ids-your-choice)

### Entity IDs on first addition

(2025.7-update-2) Starting in 2025.7.2, Home Assistant uses the supplied `object_id` as the basis for the initial `entity_id`. [Initial entity ID generation](https://github.com/home-assistant/core/pull/148484)

### Grouped updates

(2026.7) In **Settings > Updates**, select **Update all** to apply a single card's pending updates. Install Core, Operating System, and Supervisor updates individually and reveal skipped updates with **Show skipped updates**. [Grouped updates](https://www.home-assistant.io/blog/2026/07/01/release-20267/#update-all)

### Installation and architecture repair

(2025.6) Upgrading raises a Repairs issue on Core and Supervised installations and on `i386`, `armhf`, and `armv7` systems. Official support ends with 2025.12. Use the repair’s migration guidance to move to a supported Home Assistant OS or Container installation. [Migration guide](https://www.home-assistant.io/blog/2025/05/22/deprecating-core-and-supervised-installation-methods-and-32-bit-systems/#how-to-migrate)

### Labs preview features

(2025.12) Open **Settings > System > Labs** to enable preview features. They start disabled, offer an optional backup when enabled, and can be turned off without restarting Home Assistant. [Labs](https://www.home-assistant.io/blog/2025/12/03/release-202512/#home-assistant-labs-)

### Marketplace installation

(2026-11-home-assistant-documentation) Administrators can install community integrations, cards, themes, and templates from **Settings > Marketplace** after accepting the community-project notice, and catalog installs work without a GitHub account. A new integration opens its setup flow immediately, and integration updates still require a restart. [Marketplace](https://www.home-assistant.io/blog/2026/11/04/release-202611/#browse-and-install)

### Marketplace repository and download sources

(2026-11-home-assistant-documentation) Use **Add from link** for unlisted public repositories after connecting your account with GitHub device sign-in. **Download source** switches catalog and project downloads to the community mirrors with a third-party proxy fallback, and migration selects those mirrors automatically for the Chinese version of HACS. [Custom repositories](https://www.home-assistant.io/blog/2026/11/04/release-202611/#custom-repositories) · [Download sources](https://www.home-assistant.io/blog/2026/11/04/release-202611/#where-your-downloads-come-from)

### Network discovery browsers

(2025.5) In **Settings > System > Network**, use the browsers at the bottom of the page to inspect DHCP, Zeroconf/mDNS, and UPnP/SSDP discoveries. [Discovery browsers](https://www.home-assistant.io/blog/2025/05/07/release-20255/#discover-what-home-assistant-is-discovering)

### OpenThread Border Router default

(2026.6) The OpenThread Border Router app now ships Thread 1.4 by default. [Thread 1.4](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Package index fallback

(2026.7-update-2) Starting in 2026.7.1, Home Assistant falls back to PyPI when the extra package index is unavailable. [Package index fallback](https://github.com/home-assistant/core/pull/175404)

### Protocol dashboards in Settings

(2026.1) Open the protocols section just below the main settings to reach dashboards for Matter, Zigbee, Z-Wave, Thread, Bluetooth, KNX, and Insteon. A shortcut appears once its integration is set up. [Protocol dashboards](https://www.home-assistant.io/blog/2026/01/07/release-20261/#easier-navigation-to-protocol-dashboards)

### Protocol integration entity limits

(2026.7-update-2) Starting in 2026.7.3, the entity limit exempts certain protocol integrations. [Entity limit exemptions](https://github.com/home-assistant/core/pull/176973)

### Python 3.14 runtime

(2026.3) Core now runs on Python 3.14. Officially supported installations get the runtime upgrade automatically as part of the normal update. [Python runtime](https://www.home-assistant.io/blog/2026/03/04/release-20263/#running-on-python-314-)

### Quick search

(2026.2) Open Quick search with `⌘K` on macOS, `Ctrl+K` on Windows and Linux, or a configured mobile gesture to search navigation, commands, entities, devices, and areas in one panel. The `e`, `d`, and `c` shortcuts open with the Entities, Devices, and Commands filters selected. [Quick search](https://www.home-assistant.io/blog/2026/02/04/release-20262/#quick-search-the-fastest-way-to-anything)

### Raspberry Pi bootloader updates

(2026.7) On Home Assistant OS 18 or later, install the Raspberry Pi EEPROM firmware update from **Settings > Updates** and reboot when prompted. Raspberry Pi 4 requires SD-card boot, and Home Assistant Yellow with Compute Module 4 has no bootloader update entity. [Raspberry Pi firmware updates](https://www.home-assistant.io/blog/2026/07/01/release-20267/#keeping-your-raspberry-pi-firmware-up-to-date)

### Recorder schema 51 migration

(2025.11-update-2) Use 2025.11.2 or later for the corrected migration to Recorder schema 51. This release also checks the database collation of `statistics_meta`. [Schema migration](https://github.com/home-assistant/core/pull/156267) · [Collation check](https://github.com/home-assistant/core/pull/156327)

### Restart confirmation and running automations

(2026.9) The restart confirmation lists currently running automations and scripts, and updates the list as they start and finish. [Restart confirmation](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### Restore customizations when re-adding devices and entities

(2025.7) Home Assistant restores user customizations such as names and settings when a deleted device or entity is added again. [Restored customizations](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

### Restoring entity IDs

(2025.6) Use the reset icon beside the entity ID in the entity settings to restore that entity’s original ID. To reset all IDs for a device, choose **Recreate entity IDs** in its three-dot menu. [Entity ID restoration](https://www.home-assistant.io/blog/2025/06/11/release-20256/#resetrestore-entity-ids)

### Standalone Core Python dependencies

(2026-11-home-assistant-documentation) Run standalone Home Assistant Core inside a virtual environment so packages are installed there. After upgrading, you can remove the old `deps` folder from the configuration directory. [Core package installation](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Supervisor update progress

(2025.11) Supervisor-managed Home Assistant and add-on updates report their progress through downloading and unpacking. [Update progress](https://www.home-assistant.io/blog/2025/11/05/release-202511/#progress-for-home-assistant-and-add-on-updates)

### System Monitor host sensors

(2025.12-update-2) System Monitor exposes fan and battery sensors for the Home Assistant host. [System Monitor](https://www.home-assistant.io/integrations/systemmonitor)

### System update reboot indicator

(2026.8-2) On Home Assistant OS, check the system update entity to see whether an update requires a reboot to finish. [Reboot indicator](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

### Tools and template editor

(2026.8) Open **Tools**, the new name for **Developer Tools**, to test templates, inspect states, or reload configuration. The template editor remembers whether you use a side-by-side or stacked split, and you can drag the divider to resize it. [Tools rename](https://www.home-assistant.io/changelogs/#just-tools-no-developer-required) · [Template editor](https://www.home-assistant.io/changelogs/#a-roomier-template-editor)

## Logs, history and diagnostics

### Action history

(2026-11-home-assistant-documentation) Open **Settings > Tools > Action history** to filter action calls by search and time range. Open an entry to inspect the cause, user, context ID, and targets, copy the call data as YAML, or open a linked trace. **Perform again** reruns the recorded action. [Action history](https://www.home-assistant.io/blog/2026/11/04/release-202611/#every-action-on-the-record)

### AirVisual API key in debug logs

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, AirVisual redacts its API key from debug logs. [AirVisual log redaction](https://github.com/home-assistant/core/pull/182280)

### Core logs on Home Assistant OS

(2025.11) Home Assistant OS stops writing a duplicate Core log file in the configuration directory. If you rely on that file, use **Settings > System > Logs** to view or download the OS logs, or use `ha core logs` from the CLI. [OS logging change](https://www.home-assistant.io/blog/2025/11/05/release-202511/#improved-logging-efficiency)

### Deleting a statistics time range

(2026-11-home-assistant-documentation) In **Settings > Tools > Statistics**, select the delete option for a statistic and choose a time range. The dialog previews the affected statistics before deletion. [Statistics deletion](https://www.home-assistant.io/blog/2026/11/04/release-202611/#remove-bad-readings-from-your-history)

### Device analytics download

(2025.8-update-2) Download a device analytics dump from system diagnostics. [System diagnostics](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

### Device analytics sharing

(2026.2) Opt in to sharing anonymized device information in **Settings > System > Labs** and opt out whenever you want. After enabling sharing, use **Preview device analytics** on the Analytics page to inspect the data shared. [Device analytics](https://www.home-assistant.io/blog/2026/02/04/release-20262/#help-us-out-and-share-your-devices)

### Duplicate Core log file on Home Assistant OS

(2026.1) Use the OS option for duplicate logging to restore the Core log file in the configuration directory. If you set the option through the official Terminal & SSH add-on, update the add-on to 9.22.0 or later first. [Duplicate log file option](https://www.home-assistant.io/common-tasks/os/#enable-duplicate-log-file)

### Immich error logging

(2026.6) Version 2026.6.4 prevents the Immich integration from exposing its API key in error logs. [Immich log redaction](https://github.com/home-assistant/core/pull/173541)

### Integration debug logs

(2026-11-home-assistant-documentation) Enable debug logging for an integration and select **Show logs** on its banner to stream and download its log lines, including its libraries’ messages since startup. **Settings > System > Logs** can also filter the error list and raw logs by integration. [Integration logs](https://www.home-assistant.io/blog/2026/11/04/release-202611/#live-logs-for-each-integration)

### RESTful Command headers in logs

(2026-11-home-assistant-core-release-notes) Core 2026.11.3 stops logging RESTful Command header values, including any credentials supplied in those headers. [RESTful Command logging](https://github.com/home-assistant/core/pull/193394)

### Serial port diagnostics

(2026.9) Under **Settings > Connectivity > Serial**, see which integrations and apps use a port, which attached ports are unused, and which expected ports are missing. [Serial panel](https://www.home-assistant.io/blog/2026/09/02/release-20269/#serial-and-mqtt-panels)

## Network, authentication and Cloud

### Auth provider credential creation

(2026-10-home-assistant-core-release-notes) In 2026.10.2, the auth provider's credential creation command protects the owner account and existing credentials. Use the password-change flow to update existing credentials. [Credential creation safeguards](https://github.com/home-assistant/core/pull/186398)

### Authorization server URLs

(2025.9-update-2) Home Assistant’s authorization server prefers absolute URLs starting in 2025.9.4. Clients should accept absolute URLs from the server. [Authorization server URL change](https://github.com/home-assistant/core/pull/152313)

### Cleaning up imported web server YAML

(2026.8.0) After the web server settings are imported, check Repairs for guidance on removing the old YAML. Cleanup is optional. [Web server YAML migration](https://www.home-assistant.io/blog/2026/08/05/release-20268/#what-this-means-for-yaml)

### Client IPs for Cloud remote access

(2026.9) Home Assistant Cloud now forwards the client IP for remote requests. Failed logins show that address, and Home Assistant can apply IP bans to it. [Remote access IPs](https://www.home-assistant.io/blog/2026/09/02/release-20269/#seeing-through-the-cloud)

### Cloud setup and settings

(2026.8) Start guided Cloud setup from the overview and resume it later if needed. The overview links to separate settings pages for remote access, backups, voice assistants, and other features. [Cloud settings](https://www.home-assistant.io/changelogs/#home-assistant-cloud-now-easier-to-explore)

### Cloud sign-in after email confirmation

(core-changelogs) Confirm your email when signing up for Home Assistant Cloud to be signed in automatically and continue to remote access, voice, or backup setup. [Cloud sign-up](https://www.home-assistant.io/changelogs/#float-in-to-be-a-cloud-subscriber)

### Credential redaction in integration diagnostics

(2026-11-home-assistant-core-release-notes) Core 2026.11.2 redacts the Solar-Log password from diagnostics. Core 2026.11.3 redacts Switcher credentials from diagnostics. [Solar-Log diagnostics](https://github.com/home-assistant/core/pull/191582) · [Switcher diagnostics](https://github.com/home-assistant/core/pull/193835)

### Expired Cloud subscriptions in Repairs

(2025.6-update-2) Home Assistant Cloud now raises a Repairs issue when the subscription expires. [Cloud subscription repair](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### go2rtc debug UI credentials

(2025.12) Set both `username` and `password` when enabling the go2rtc debug UI. [Debug UI credentials](https://github.com/home-assistant/core/pull/157008)

### go2rtc log credentials

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, Home Assistant redacts credentials in go2rtc server log output. [go2rtc log redaction](https://github.com/home-assistant/core/pull/181583)

### HTTPS TLS profiles

(2026-11-home-assistant-documentation) The HTTP integration now defaults to **Intermediate v6**, while **Modern v6** requires TLS 1.3. A repair offers an upgrade for older profiles. [HTTP integration](https://www.home-assistant.io/integrations/http/)

### Local-only access checks

(2026.4) Starting in 2026.4.4, Home Assistant enforces the user's `local_only` setting during WebSocket authentication and when handling signed requests. [WebSocket authentication](https://github.com/home-assistant/core/pull/168812) · [Signed requests](https://github.com/home-assistant/core/pull/169066)

### Loopback OAuth redirect ports

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, OAuth clients can use a dynamically assigned port with a registered loopback redirect URI. [Loopback redirect handling](https://github.com/home-assistant/core/pull/185544)

### Refresh tokens for deactivated users

(2025.12) Starting in 2025.12.4, deactivating a user removes their refresh tokens. [User deactivation](https://github.com/home-assistant/core/pull/159443)

### Refresh tokens on user deletion

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, deleting a user revokes that user's refresh tokens. Clients using those tokens lose the ability to refresh their access tokens. [User deletion and tokens](https://github.com/home-assistant/core/pull/186558)

### Stream source TLS verification

(2026-10-home-assistant-core-release-notes) Core 2026.10.1 restores unverified TLS as the default for stream sources and adds the `verify_ssl` option to enable certificate verification. [Stream TLS settings](https://github.com/home-assistant/core/pull/184877)

### Supervisor app endpoint exposure

(2026.4-update-2) Update Supervisor to 2026.03.2 or later for the fix for unauthenticated app endpoints exposed to the LAN through host network mode (CVE-2026-34205). [Supervisor security advisory](https://github.com/home-assistant/core/security/advisories/GHSA-gh5m-4m97-c95h)

### Trusted proxy networks in recovery

(2026.7) Starting in 2026.7.2, the saved recovery HTTP configuration preserves the full trusted proxy network. [Recovery HTTP configuration](https://github.com/home-assistant/core/pull/176075)

### Web server defaults and settings

(2026.8) New Home Assistant OS installations open at the usual web address without `:8123`. On upgrade, the first start imports existing web server YAML settings into the UI and keeps the configured port. Manage the port, listening interface, and trusted proxies in the UI. If the new settings fail or you leave them unconfirmed for five minutes, Home Assistant restores the previous settings. Update clients that use the old address if you change the port. [Web server settings](https://www.home-assistant.io/changelogs/#the-same-home-assistant-minus-the-magic-number)

## Storage

### Disk usage in storage settings

(2025.9) Open **Settings > System > Storage** to see disk usage and identify what is taking up space. [Storage insights](https://www.home-assistant.io/blog/2025/09/03/release-20259/#storage-insights)

### Local disk storage

(2026-11-home-assistant-documentation) On Home Assistant OS, select **Settings > System > Storage > Add storage > Local disk** to use an already formatted internal or USB drive for backups, media, or shared files. Home Assistant tracks the filesystem identifier and raises a repair when the drive disconnects. [Local disk storage](https://www.home-assistant.io/common-tasks/os/#local-disk-storage)

### Network share usage

(2026.9) Open **Settings > Storage** to see used and total space per reachable network mount. Usage bars turn amber above 85% and red above 95%. [Network storage](https://www.home-assistant.io/blog/2026/09/02/release-20269/#how-full-is-your-network-storage)
