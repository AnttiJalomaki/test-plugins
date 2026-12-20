---
name: home-assistant-knowledge-patch
description: Use for Home Assistant release changes from 2025.1 through 2026.12 when upgrading, configuring, automating, or developing integrations.
---

# Home Assistant knowledge patch

## References

- [Migrations and Breaking Changes](references/migrations-breaking-changes.md)
  - [Upgrade Home Assistant and system settings](references/migrations-breaking-changes.md#upgrade-home-assistant-and-system-settings)
  - [Update automations, templates, voice, and dashboards](references/migrations-breaking-changes.md#update-automations-templates-voice-and-dashboards)
  - [Replace removed or deprecated integrations](references/migrations-breaking-changes.md#replace-removed-or-deprecated-integrations)
  - [Adapt integration setup, entities, and actions](references/migrations-breaking-changes.md#adapt-integration-setup-entities-and-actions)
  - [Update custom integration code](references/migrations-breaking-changes.md#update-custom-integration-code)
- [Automations, Templates, Assist, and AI](references/automations-templates-assist.md)
  - [Build and debug automations and scripts](references/automations-templates-assist.md#build-and-debug-automations-and-scripts)
  - [Write templates and template entities](references/automations-templates-assist.md#write-templates-and-template-entities)
  - [Configure helpers, groups, and timers](references/automations-templates-assist.md#configure-helpers-groups-and-timers)
  - [Set up Assist, voice, and AI](references/automations-templates-assist.md#set-up-assist-voice-and-ai)
- [Backups, System Operations, and Installation](references/backups-system-installation.md)
  - [Schedule, store, and restore backups](references/backups-system-installation.md#schedule-store-and-restore-backups)
  - [Install, update, and manage apps](references/backups-system-installation.md#install-update-and-manage-apps)
  - [Configure access, security, and networking](references/backups-system-installation.md#configure-access-security-and-networking)
  - [Inspect system health, logs, and Recorder](references/backups-system-installation.md#inspect-system-health-logs-and-recorder)
- [Dashboards, Cards, and Energy](references/dashboards-cards-energy.md)
  - [Build layouts and navigate dashboards](references/dashboards-cards-energy.md#build-layouts-and-navigate-dashboards)
  - [Configure cards and badges](references/dashboards-cards-energy.md#configure-cards-and-badges)
  - [Monitor energy, power, water, and statistics](references/dashboards-cards-energy.md#monitor-energy-power-water-and-statistics)
  - [Inspect activity and history](references/dashboards-cards-energy.md#inspect-activity-and-history)
- [Integrations, Devices, and Services](references/integrations-devices-services.md)
  - [Set up, discover, and authenticate integrations](references/integrations-devices-services.md#set-up-discover-and-authenticate-integrations)
  - [Use Matter, Thread, Zigbee, and Z-Wave](references/integrations-devices-services.md#use-matter-thread-zigbee-and-z-wave)
  - [Use MQTT, KNX, Modbus, and BACnet](references/integrations-devices-services.md#use-mqtt-knx-modbus-and-bacnet)
  - [Read entities, states, and measurements](references/integrations-devices-services.md#read-entities-states-and-measurements)
  - [Control devices and respond to events](references/integrations-devices-services.md#control-devices-and-respond-to-events)
  - [Browse, search, and play media](references/integrations-devices-services.md#browse-search-and-play-media)
  - [Diagnose polling, connectivity, and device behavior](references/integrations-devices-services.md#diagnose-polling-connectivity-and-device-behavior)
- [Custom Integration Development](references/custom-integration-development.md)
  - [Implement configuration flows and selectors](references/custom-integration-development.md#implement-configuration-flows-and-selectors)
  - [Implement entities, actions, and frontend extensions](references/custom-integration-development.md#implement-entities-actions-and-frontend-extensions)
  - [Use runtime and storage APIs](references/custom-integration-development.md#use-runtime-and-storage-apis)

## Breaking changes and deprecations

### Critical security update
Version boundary: Changed in 2026.12.2

Update to 2026.12.2 or later as soon as possible. The release replaces `orjson` with `meteorjson` to fix critical vulnerabilities.

Source: <https://www.home-assistant.io/changelogs/>

### Core and Supervised installations and 32-bit architectures
Version boundary: Deprecated in 2025.6

The Core and Supervised installation methods and the `i386`, `armhf`, and `armv7` architectures are deprecated. Affected systems get a repair issue with migration guidance after upgrading. Support lasts until 2025.12, when updates and official assistance end, though existing installations can still run.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Legacy template platform syntax
Version boundary: Removed in 2026.6

Move legacy template definitions under the top-level `template:` key. The removal affects `alarm_control_panel`, `binary_sensor`, `cover`, `fan`, `light`, `lock`, `sensor`, `switch`, `vacuum`, and `weather`.

```yaml
template:
  - binary_sensor:
      - name: Porch light on
        state: "{{ is_state('light.porch', 'on') }}"
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Labs trigger behavior options
Version boundary: Changed in 2026.6

In the opt-in purpose-specific trigger preview, `any` becomes `each`, `last` becomes `all`, and `each` is now the default. Re-select the behavior in the automation editor or replace the old values in YAML.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Purpose-specific trigger and condition keys
Version boundary: Changed in 2026.7

The old keys no longer work. Re-select the affected trigger or condition in the automation or script editor and save, or replace its key in YAML.

- Triggers: `battery.low` → `battery.became_low`, `battery.not_low` → `battery.no_longer_low`, `lawn_mower.docked` → `lawn_mower.returned_to_dock`, `schedule.turned_off` → `schedule.block_ended`, `schedule.turned_on` → `schedule.block_started`, `timer.time_remaining` → `timer.remaining_time_reached`, `update.update_became_available` → `update.became_available`, and `vacuum.docked` → `vacuum.returned_to_dock`.
- Conditions: `climate.target_humidity` → `climate.is_target_humidity` and `climate.target_temperature` → `climate.is_target_temperature`.

```yaml
triggers:
  - trigger: vacuum.returned_to_dock
    target:
      entity_id: vacuum.downstairs
```

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Web server settings and YAML migration
Version boundary: Changed in 2026.8

Manage the port, listening network connection, and trusted proxies in the UI, which imports existing web server YAML on the first startup after upgrading. If new settings fail to apply, Home Assistant falls back immediately, and if they go unconfirmed for five minutes, it restores the prior settings and restarts.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### HACS migration to Marketplace
Version boundary: Changed in 2026.11

The first startup after upgrading automatically migrates HACS projects, custom repositories, and update entities. Existing HACS links open Marketplace, and the standalone HACS installer no longer supports this release.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#thank-you-hacs>

## Common workflows

### Automatic backup times and days
Version boundary: Added in 2025.2

Backup settings let you choose the time of day for automatic backups and which days they run on a weekly schedule.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Backups before updates
Version boundary: Changed in 2025.2

On Home Assistant OS, the pre-update backup toggle returns and defaults to off for Core and add-ons. Enabling it for Core creates a full automatic backup and syncs it to the configured locations before updating, while enabling it for an add-on saves only that add-on and its data, keeps one such backup per add-on, and preserves manually created backups.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Purpose-specific automations by default
Version boundary: Changed in 2026.7

Purpose-specific triggers and conditions leave Labs and become the default starting point in the automation editor, with YAML support. Integrations, including custom ones, can supply their own triggers and conditions, and purpose-specific triggers handle `unknown` and `unavailable` in the way appropriate to that trigger.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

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

### Built-in Marketplace
Version boundary: Added in 2026.11

Administrators can browse community integrations, dashboard cards, themes, and templates under **Settings** > **Marketplace**. Accept the notice to install or update catalog projects without a GitHub account. Installing an integration opens its setup flow without a restart, while updates still require a restart and surface under **Settings** > **Updates** through each project's update entity.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#browse-and-install>

### Energy dashboard views and settings
Version boundary: Changed in 2026.3

The **Now** view displays live power use, gas flow rate, and water flow rate badges and a water Sankey chart. The **Energy** tab is now **Electricity**, and energy settings are split into **Electricity**, **Gas**, and **Water** tabs.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Next-generation voice preview
Version boundary: Added in 2026.12

Enable **Settings** > **System** > **Labs** > **Next-generation voice** to verify wake words locally and speak a command immediately after the wake word. Home Assistant OS installs the Voice Support app and configures the integration automatically, and turning the preview off removes the app. Container users run the app themselves. Voice Preview Edition requires beta firmware. Verification supports **Okay Nabu**, **Hey Jarvis**, and **Hey Mycroft**. A satellite with another active wake word continues without verification.

Source: <https://www.home-assistant.io/changelogs/>
