---
name: home-assistant-knowledge-patch
description: Use for version-specific Home Assistant upgrades, backups, automations, templates, dashboards, integration setup, and custom integration development.
---

# Home Assistant knowledge patch

## References

- [Migrations and Breaking Changes](references/migrations-breaking-changes.md)
- [Backups, System Operations, and Installation](references/backups-system-installation.md)
- [Automations, Templates, Assist, and AI](references/automations-templates-assist.md)
- [Dashboards, Cards, and Energy](references/dashboards-cards-energy.md)
- [Integrations, Devices, and Services](references/integrations-devices-services.md)
- [Custom Integration Development](references/custom-integration-development.md)

## Breaking changes and deprecations

- [Legacy template platform syntax](references/migrations-breaking-changes.md#legacy-template-platform-syntax)
- [Purpose-specific trigger and condition keys](references/automations-templates-assist.md#purpose-specific-trigger-and-condition-keys)
- [HACS migration to Marketplace](#hacs-migration-to-marketplace)

### Core and Supervised installations and 32-bit architectures
Version boundary: Deprecated in 2025.6

The Core and Supervised installation methods and the `i386`, `armhf`, and `armv7` architectures are deprecated. Affected systems get a repair issue with migration guidance after upgrading. Support lasts until 2025.12, when updates and official assistance end, though existing installations can still run.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Python runtime upgrade
Version boundary: Changed in 2026.3

Home Assistant runs on Python 3.14. A normal Home Assistant upgrade updates Python automatically on all officially supported installation methods.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Container image compression
Version boundary: Changed in 2026.3

Home Assistant container images now use `zstd` compression. Docker 23.0.0 or later and containerd 1.5.0 or later support it. If you run an older version of either, verify that your runtime supports `zstd` before upgrading.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Web server settings and YAML migration
Version boundary: Changed in 2026.8

Manage the port, listening network connection, and trusted proxies in the UI, which imports existing web server YAML on the first startup after upgrading. If new settings fail to apply, Home Assistant falls back immediately, and if they go unconfirmed for five minutes, it restores the prior settings and restarts.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

## Backups and updates

### Automatic backup scheduling
Version boundary: Added in 2025.1

The backup setup wizard configures frequency and retention and runs the first backup immediately. Scheduled backups run at 4:45 a.m. and report failures through Repairs, while you can run a backup from the backup page at any time using the same settings.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Automatic backup retention
Version boundary: Added in 2025.1

Set how many backups to keep in backup settings. Cleanup runs after each backup and leaves manually created backups alone.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Backup encryption and restore
Version boundary: Changed in 2025.1

The new backup system replaces the optional password with a mandatory AES-128 encryption key. Download the emergency kit during setup or from backup settings and keep the key for restores, which are now supported on all installation methods, including Home Assistant Container.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Scheduled backup start-time jitter
Version boundary: Added in 2025.1.2

Scheduled backups now vary their start time around the scheduled time.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Backup encryption by location
Version boundary: Changed in 2025.2

You can turn off encryption separately for each backup location except Home Assistant Cloud, where it is always enabled. Backups downloaded through the Home Assistant interface are always delivered unencrypted, even if they are encrypted at the storage location.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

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

## Automation and script workflows

### Automation and script variable scope
Version boundary: Changed in 2025.3

The `wait` variable and variables set via `response_variable` now propagate out of an inner scope even if it contains a `variables` action. A `response_variable` set inside a `parallel` sequence now also propagates to the outer scope.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Automation and script variable assignment
Version boundary: Changed in 2025.4

An inner `variables` action can update an existing outer-scope variable and creates a previously undefined variable at the top level of the run. Use distinct names where previously isolated scopes reused the same variable name.

```yaml
actions:
  - variables:
      count: 1
  - sequence:
      - variables:
          count: 2
          status: ready
  - action: persistent_notification.create
    data:
      message: "{{ count }} {{ status }}" # 2 ready
```

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Automation and script target exclusions
Version boundary: Added in 2026.11

Use **Exclude target** or put an `exclude` block inside `target` with the same target keys to exclude entities, devices, areas, floors, or labels. Triggers, conditions, and actions resolve the exclusions dynamically each time they run.

```yaml
action: light.turn_off
target:
  floor_id: ground_floor
  exclude:
    area_id: kitchen
```

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Marketplace and HACS migration

### HACS migration to Marketplace
Version boundary: Changed in 2026.11

The first startup after upgrading automatically migrates HACS projects, custom repositories, and update entities. Existing HACS links open Marketplace, and the standalone HACS installer no longer supports this release.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#thank-you-hacs>

### Built-in Marketplace
Version boundary: Added in 2026.11

Administrators can browse community integrations, dashboard cards, themes, and templates under **Settings** > **Marketplace**. Accept the notice to install or update catalog projects without a GitHub account. Installing an integration opens its setup flow without a restart, while updates still require a restart and surface under **Settings** > **Updates** through each project's update entity.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#browse-and-install>

### Marketplace custom repositories
Version boundary: Added in 2026.11

Choose **Add from link** to add a project outside the catalog by repository URL. Custom repositories require GitHub device sign-in, which grants Marketplace access to public information only. Private repositories are unsupported.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#custom-repositories>

### Marketplace download sources
Version boundary: Added in 2026.11

Marketplace uses GitHub by default. Change it under **Settings** > **Marketplace** > **⋮** > **Download source** to use the Home Assistant China community mirrors, which may fall back to a third-party proxy for both catalog and project downloads. Migrating from the Chinese version of HACS selects these mirrors automatically.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#where-your-downloads-come-from>
