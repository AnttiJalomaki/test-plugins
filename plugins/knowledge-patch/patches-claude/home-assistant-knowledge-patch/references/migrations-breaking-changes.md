# Migrations and Breaking Changes

- [Installation and system upgrades](#installation-and-system-upgrades)
- [Template and automation migrations](#template-and-automation-migrations)
- [Integration removals](#integration-removals)
- [Integration migrations and compatibility](#integration-migrations-and-compatibility)
- [Entity states and attributes](#entity-states-and-attributes)
- [Actions and configuration](#actions-and-configuration)
- [Installation deprecations and web server migration](../SKILL.md#breaking-changes-and-deprecations)
- [HACS migration to Marketplace](../SKILL.md#hacs-migration-to-marketplace)
- [Purpose-specific trigger and condition keys](automations-templates-assist.md#purpose-specific-trigger-and-condition-keys)
- [Custom integration API changes](custom-integration-development.md)

## Installation and system upgrades

### Authentication failure notifications
Version boundary: Removed in 2025.4

Integration authentication failures no longer create persistent notifications with `notification_id` set to `config_entry_reconfigure`. Automations triggered by those notifications stop firing for authentication failures.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Core logs on Home Assistant OS
Version boundary: Removed in 2025.11

Home Assistant OS stopped writing the duplicate Core log to the configuration directory. View or download the Core logs in **Settings** > **System** > **Logs**, or run `ha core logs --help` for CLI options.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Recorder database schema 51 migration
Version boundary: Changed in 2025.11.2

This patch corrects the Recorder database migration to schema 51.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Advanced mode profile setting
Version boundary: Removed in 2026.6

The user profile's **Advanced mode** toggle has been removed. Features previously gated by the toggle are available by default.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Minimum frontend browser versions
Version boundary: Changed in 2026.11

The frontend requires Chrome 67, Safari 15.4 including iOS and iPadOS 15.4, or Firefox 98 or newer. Fire tablets running Amazon WebView 59 also lose access, including through kiosk browsers that use that WebView.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Python dependency installation for standalone Core
Version boundary: Removed in 2026.11

Standalone Core outside a virtual environment no longer installs Python packages into the configuration directory's `deps` folder. Run standalone Core in a virtual environment to install packages there. You can remove `deps` after upgrading.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Template and automation migrations

### Modern YAML for template lights and switches
Version boundary: Added in 2025.4

Template lights and switches now support the Template integration's modern YAML format.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Modern YAML for template covers
Version boundary: Added in 2025.5

Define a template cover under `template:` using a `cover:` block.

```yaml
template:
  - cover:
      - name: Garage door
        device_class: garage
        state: "{{ 'open' if is_state('binary_sensor.garage_door', 'on') else 'closed' }}"
        open_cover:
          action: script.open_garage_door
        close_cover:
          action: script.close_garage_door
```

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Modern YAML for template fans, locks, alarm panels, and vacuums
Version boundary: Added in 2025.6

These entity types can now be defined under `template:` using modern YAML. For example, a template lock can read and control an existing lock.

```yaml
template:
  - lock:
      - name: Side Door Lock
        state: "{{ is_state('lock.side_door', 'locked') }}"
        lock:
          action: lock.lock
          target:
            entity_id: lock.side_door
        unlock:
          action: lock.unlock
          target:
            entity_id: lock.side_door
```

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Legacy template migration
Version boundary: Changed in 2025.12.2

The patch corrects handling of the legacy `entity_id` field during template migration and fixes support for multiple top-level sections of the Template integration.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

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

## Integration removals

### Removed integrations
Version boundary: Removed in 2025.1

DTE Energy Bridge, Simulated, and Stookalert are removed. Stookwijzer can provide the same information as Stookalert.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Oncue by Kohler
Version boundary: Removed in 2025.5

The Oncue by Kohler integration was removed after its companion app was discontinued.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### RTSPtoWebRTC integration
Version boundary: Removed in 2025.6

Home Assistant removes RTSPtoWebRTC. The replacement integration is go2rtc.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### JuiceNet integration
Version boundary: Removed in 2025.7

JuiceNet was removed after its API services shut down.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Uonet+ Vulcan integration
Version boundary: Removed in 2025.9

The Uonet+ Vulcan integration is no longer available. Vulcan changed its API and prohibits access from unofficial software.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Removed integrations
Version boundary: Removed in 2025.11

Vultr, IBM Watson IoT Platform, and Plum Lightpad are no longer available after their upstream APIs or services were shut down.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Removed integrations
Version boundary: Removed in 2025.12

Dominos Pizza and Flick Electric have been removed. Bluetooth Tracker, CUPS, Decora, dlib Face Detect, dlib Face Identify, Eddystone Temperature, GStreamer, Keyboard, LIRC, Pandora, Raspberry Pi Camera, SMS, Snips, and TensorFlow were also removed because they are incompatible with supported installation methods.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Removed integrations
Version boundary: Removed in 2026.4

BMW Connected Drive / Mini Connected, Duke Energy, and Tfiac have been removed. For EU-registered BMW vehicles, a custom integration is available for BMW's CarData API.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### LANnouncer integration
Version boundary: Removed in 2026.5

LANnouncer was deprecated in 2025.10 and has been removed. Switch to another notification integration if you still reference it.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Konnected integration
Version boundary: Removed in 2026.6

The legacy Konnected.io integration was deprecated in 2025.10 and has been removed. To keep using existing Konnected hardware, migrate it by flashing ESPHome firmware.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Gitter and MS Teams integrations
Version boundary: Removed in 2026.7

Use the Matrix integration to connect to Gitter now that the standalone Gitter integration has been removed. The MS Teams integration has been removed following the retirement of Office 365 Connectors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Permobil and Volvo On Call integrations
Version boundary: Removed in 2026.8

Permobil has no replacement. For supported cars, migrate from Volvo On Call to the Volvo integration.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### VLC integration
Version boundary: Removed in 2026.9

The VLC integration that accessed local audio hardware has been removed. The separate VLC via Telnet integration remains available on any installation method.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Configurator integration
Version boundary: Deprecated in 2026.9

The Configurator integration is deprecated for use by custom integrations.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Flipr integration removal
Version boundary: Removed in 2026.11

Flipr keeps only a stub that shows configuration alerts. You can remove the integration from your setup.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#farewell-to-the-following>

## Integration migrations and compatibility

### Tesla Fleet bundled OAuth credentials
Version boundary: Removed in 2025.1

Tesla Fleet no longer ships included OAuth application credentials. Tesla ended open-source application registrations and is moving to pay-per-use pricing.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Minimum Zabbix version
Version boundary: Changed in 2025.1

The Zabbix integration now requires Zabbix 5.0 or later.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Z-Wave controller migration and NVM restore
Version boundary: Changed in 2025.5.3

Z-Wave updates the configuration entry's unique ID during a controller migration and after restoring an NVM backup.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Met Office DataHub migration
Version boundary: Changed in 2025.6

Met Office moves from DataPoint to DataHub. To keep the integration working, subscribe to DataHub's **Global spot dataset** and provide a new API key. The free tier's 360 calls per day are sufficient.

The weather entity's hourly forecast now has one entry per hour. The integration uses a single set of sensors in place of the daily and three-hourly sets, replaces the old visibility sensors with one `visibility` sensor in meters, and drops the `Site ID`, `Site name`, and `Sensor ID` attributes.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Z-Wave USB migration
Version boundary: Changed in 2025.7.4

The Z-Wave USB migration flow now includes a confirmation step.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Vacuum battery sensor migration
Version boundary: Removed in 2025.8

Ecovacs, Matter, Miele, Roborock, and Tuya vacuum entities drop the battery property and expose a battery level sensor in its place. Update automations, scripts, and cards that read the property to use the sensor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### UniFi Protect minimum version and API credentials
Version boundary: Changed in 2025.8

UniFi Protect requires version 6.0.0 or later as the integration moves to the Public API. If the configured user has sufficient permissions, the integration attempts to create an API key automatically. If this fails, reauthentication requires re-entering the password and supplying the API key manually.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Minimum Z-Wave JS server versions
Version boundary: Changed in 2025.8

Z-Wave requires `zwave-js-server` 3.2.1 or later (schema 44). The minimum versions are 0.20.0 for the Z-Wave JS add-on, 4.8.0 for the Z-Wave JS UI add-on, and 10.11.0 for the Z-Wave JS UI Docker container.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Minimum ESPHome version for stable BLE
Version boundary: Changed in 2025.8.3

The minimum ESPHome version for stable BLE support is 2025.8.0.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Official support for Zabbix 5.0
Version boundary: Removed in 2025.10

Zabbix 5.0 connections can still work. Future integration updates omit compatibility checks for that version.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Minimum Mealie version
Version boundary: Changed in 2025.11

The `mealie` integration requires Mealie 2 or later.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Self-hosted Sentry minimum version
Version boundary: Changed in 2026.2

If you use self-hosted Sentry, you must upgrade the Sentry server to 20.6.0 or later before updating Home Assistant because the SDK now uses the `/envelope` endpoint.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### pyLoad API compatibility
Version boundary: Removed in 2026.4

The integration drops support for the legacy pyLoad 0.4.x API. Users of the deprecated pyLoad 0.4.x should switch to pyLoad-ng 0.5.0.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Proxmox VE reauthentication during migration
Version boundary: Changed in 2026.4.2

The Proxmox VE migration no longer triggers the erroneous reauthentication prompt.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### ESPHome and Shelly Bluetooth scanner migration
Version boundary: Changed in 2026.6

ESPHome Bluetooth proxies default to **Auto**, and existing ESPHome proxies and Shelly scanners set to **Active** migrate to **Auto**. ESPHome proxies set to **Passive** keep that setting, and you can change the scanning mode in the device options under **Settings** > **Devices & services**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Z-Wave JS server minimum versions
Version boundary: Changed in 2026.7

Z-Wave JS requires `zwave-js-server` 3.9.0 or newer (schema 49). Use at least version 1.4.0 of the Z-Wave JS app or 11.19.1 of the Z-Wave JS UI Docker container.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### KNX telegram history migration
Version boundary: Changed in 2026.7.1

The patch fixes migration of KNX telegram history from 2026.3 and earlier.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Paperless-ngx minimum server version
Version boundary: Changed in 2026.8

Paperless-ngx requires server version 2.19 or later and supports 3.0. Update servers running 2.18 or earlier before upgrading Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect minimum version
Version boundary: Changed in 2026.9

UniFi Protect 7.2.105 or later is required for the integration to set up. Update UniFi Protect on the console and then reload the integration.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Hue migration for multi-channel Zigbee devices
Version boundary: Changed in 2026.11.2

Hue migration can complete for multi-channel Zigbee devices.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### FRITZ!Box Tools switch migration
Version boundary: Changed in 2026.11.3

FRITZ!Box Tools avoids duplicate unique IDs when migrating switches.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### AdGuard Home setup with HTTPS
Version boundary: Changed in 2026.11

If AdGuard Home forces HTTPS, setup fails for an integration configured without SSL. Remove the integration and add it again with SSL enabled.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Bitcoin integration setup
Version boundary: Changed in 2026.11

On the first restart, Home Assistant imports `currency` from `configuration.yaml` into a UI configuration entry and keeps existing sensor names and entity IDs. It creates all 21 sensors because `display_options` is no longer supported.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Tomorrow.io API key and location entries
Version boundary: Changed in 2026.11

Tomorrow.io automatically consolidates locations sharing an API key into one configuration entry, with a subentry and device for each location. Change the nowcast timestep with **Reconfigure** on the location.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Minimum Uptime Kuma version
Version boundary: Changed in 2026.11

Upgrade Uptime Kuma to at least 2.0.0 before upgrading Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Minimum Z-Wave JS versions
Version boundary: Changed in 2026.11

Use Z-Wave JS app 1.9.0 or newer, Z-Wave JS UI Docker container 11.24.2 or newer, or `zwave-js-server` 3.11.0 or newer for a self-managed installation.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Entity states and attributes

### 1-Wire and RFXtrx counter units
Version boundary: Removed in 2025.1

1-Wire and RFXtrx counters no longer report `count` as their unit of measurement.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### HomeWizard Energy water-use unit
Version boundary: Changed in 2025.1

The Water usage sensor changes from `l/min` to `L/min`, so automations, scripts, or templates that rely on the old unit may need updating. Long-term statistics are preserved, and Repairs prompts you to update their unit.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### UniFi Network Device State values
Version boundary: Changed in 2025.1

Update direct state comparisons in automations, scripts, and templates to the new lowercase values, such as `firmware_mismatch` in place of `Firmware Mismatch`. The affected values are `connected`, `pending`, `firmware_mismatch`, `upgrading`, `provisioning`, `heartbeat_missed`, `adopting`, `deleting`, `inform_error`, `adoption_failed`, `isolated`, and `unknown`.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Ecovacs vacuum lifespan attributes
Version boundary: Removed in 2025.2

The vacuum entity drops the main brush, side brush, and filter lifespan attributes. Use the dedicated sensor entities for those readings.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### IMGW-PIB flood entities
Version boundary: Removed in 2025.2

IMGW-PIB no longer provides the flood alarm and flood warning binary sensors or the corresponding flood alarm level and flood warning level sensors.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Litter-Robot vacuum attributes
Version boundary: Removed in 2025.2

Litter-Robot vacuum entities drop their extra state attributes. The values were previously moved to sensor entities.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### SmartThings renamed entity states
Version boundary: Changed in 2025.3

SmartThings renamed states for dishwasher, oven, washer, and dryer jobs, oven mode, media source and playback, and robot cleaner movement and turbo mode. Automations and other configuration that compare those states may need updating.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### GPSD main sensor attributes
Version boundary: Removed in 2025.3

GPSD removes the deprecated state attributes from its main sensor. Read the dedicated sensors that replaced the attributes in 2024.9.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### 17TRACK state attributes
Version boundary: Removed in 2025.5

17TRACK entities drop their previously deprecated state attributes. Update automations and scripts to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### FRITZ!SmartHome climate attributes
Version boundary: Deprecated in 2025.5

The extra climate state attributes have moved to dedicated entities and are scheduled for removal in 2025.11. Update automations and scripts that read those attributes to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Total Connect alarm panel state attributes
Version boundary: Removed in 2025.5

The Total Connect alarm control panel drops its previously deprecated state attributes. Update automations and scripts to use the dedicated sensors.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Meater probe cook states
Version boundary: Changed in 2025.7

Update automations and scripts that compare the Meater probe's cook state to use these values.

```text
Not Started        -> not_started
Configured         -> configured
Started            -> started
Ready For Resting  -> ready_for_resting
Resting            -> resting
Slightly Underdone -> slightly_underdone
Finished           -> finished
Slightly Overdone  -> slightly_overdone
OVERCOOK!          -> overcooked
```

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Miele hob plate states
Version boundary: Changed in 2025.7

Update automations, scripts, and templates that compare hob plate states. Numeric states `0` through `18` become `plate_step_0` through `plate_step_18`, `110` and `220` become `plate_step_warm`, and `117`, `118`, and `217` become `plate_step_boost`. These changes require action only where the raw states are used.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Media players moving from standby to off
Version boundary: Changed in 2025.8

With the deprecation of media player `standby`, Android Debug Bridge, Apple TV, Cambridge Audio, LOOKin, Mediaroom, Roku, Snapcast, and Sony PlayStation 4 now report `off` in the same situations. Update automations and scripts that match `standby` for these integrations.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### 1-Wire raw value attribute
Version boundary: Removed in 2025.9

The 1-Wire integration removes the previously deprecated `raw_value` attribute.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### SwitchBot Bluetooth vacuum battery sensor
Version boundary: Removed in 2025.9

SwitchBot Bluetooth replaces the vacuum entity’s battery property with a battery level sensor. Update automations, scripts, and dashboards that read the property to use the sensor.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Matter nitrogen dioxide sensor device class
Version boundary: Removed in 2025.9.2

Matter nitrogen dioxide sensors no longer have a device class.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Home Connect Alarm clock time entity
Version boundary: Removed in 2025.10

The Alarm clock entity was removed from the time platform. Use the number entity for the alarm clock instead.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Shelly Gas and Shelly Air attributes
Version boundary: Removed in 2025.10

For Shelly Gas, migrate from the Gas entity's Detected attribute to the Gas detected entity, and from the Operation entity's Self test attribute to the Self test entity. For Shelly Air, use a template entity if you still need the Operational hours value removed from the Lamp Life entity.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SmartThings WindFree preset value
Version boundary: Changed in 2025.10

The air conditioner preset value changed from `windFree` to `wind_free`. Update automations that use the old value.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ZHA cover target attributes
Version boundary: Removed in 2025.10

ZHA removed two extra attributes from its cover entities, `target_lift_position` and `target_tilt_position`.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ZhongHong fan-mode values
Version boundary: Changed in 2025.10

ZhongHong climate entities normalize values in the `set_fan_mode` action to lowercase. Update automations that expect uppercase values.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### AsusWRT reachability timestamp
Version boundary: Removed in 2025.11

The `asuswrt` device tracker dropped its `last_time_reachable` attribute. Use `last_changed` in automations that referred to it.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### OralB state and attribute values
Version boundary: Changed in 2025.11

Update automations to use `flight_menu`, `selection_menu`, `final_test`, and `pcb_test` for toothbrush states, and `daily_clean`, `gum_care`, `tongue_cleaning`, `super_sensitive`, and `deep_clean` for brushing modes. Pressure values are `power_button_pressed` and `button_pressed`, and sector values are `no_sector` and `sector_1` through `sector_4`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Xbox account and activity sensors
Version boundary: Removed in 2025.11

The Xbox integration removed the **Account tier** and **Gold tenure** sensors and the **In party** and **In multiplayer** binary sensors.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Tailscale hairpinning sensor
Version boundary: Removed in 2026.1

The **Supports hairpinning** binary sensor was removed because the Tailscale API no longer tracks the value and always returns null for it.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### UniFi Protect select values
Version boundary: Changed in 2026.1

Update automations, scripts, and templates that check or set UniFi Protect select states to use the new `snake_case` values. Affected selects include chime type, recording mode, infrared mode, status light mode, HDR mode, doorbell text, and LCD message.

- Chime type `Mechanical` and `Digital` become `mechanical` and `digital`.
- Recording mode `Always`, `Detections`, and `Never` become `always`, `detections`, and `never`.
- Infrared mode `Auto`, `On`, and `AutoNoLEDsOn` become `auto`, `on`, and `auto_no_leds_on`.
- Status light mode `On`, `Off`, and `OnWhenDark` become `on`, `off`, and `on_when_dark`.
- HDR mode `Auto`, `On`, and `Off` become `auto`, `on`, and `off`.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Tractive activity, calorie, and sleep sensors
Version boundary: Removed in 2026.2

The Tractive API dropped support for the `activity`, `calories burned`, and `sleep` sensors. You must update any automations or scripts that use these entities.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Light color-temperature arguments and attributes
Version boundary: Removed in 2026.3

Use `color_temp_kelvin` in action data to set a light's color temperature. The former mired-based `color_temp` argument is no longer supported. For light entity state, replace `color_temp` and `kelvin` with `color_temp_kelvin`, `min_mireds` with `max_color_temp_kelvin`, and `max_mireds` with `min_color_temp_kelvin`.

```yaml
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Snapcast group entities and actions
Version boundary: Removed in 2026.3

Snapcast group media player entities and Snapcast-specific grouping actions have been removed. Update any automations or scripts that use them.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Transmission port forwarding sensor
Version boundary: Removed in 2026.4.1

The Transmission integration removes its port forward sensor.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Mismatched entity ID domains
Version boundary: Deprecated in 2026.5

Entity IDs whose prefix differs from their entity's domain are deprecated.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Certificate Expiry no-error value
Version boundary: Changed in 2026.6

When there is no error, the Certificate Expiry sensor's `error` attribute is `None`. Replace comparisons with the string `"None"` with the Jinja `is none` test.

```jinja
{{ state_attr('sensor.example_certificate_expiry', 'error') is none }}
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### IronOS uptime sensor
Version boundary: Changed in 2026.6

The uptime sensor now reports the soldering iron's start timestamp. Update automations and dashboards that read the former duration in seconds.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Device tracker battery attributes
Version boundary: Removed in 2026.7

The `battery_level` attribute was removed from iCloud, StarLine, and Tractive device trackers. Use their dedicated battery sensors in automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Ohme energy sensor
Version boundary: Removed in 2026.8

The Ohme energy sensor has been removed. Use an Integration (Riemann sum) helper with a power sensor to estimate charger energy.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Besen pending charge state
Version boundary: Changed in 2026.11

The **Charging status** sensor reports `scheduled` for a pending scheduled start. Update automations, scripts, and templates that used `canceled` to detect that state.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Matter concentration sensor units
Version boundary: Changed in 2026.11

New sensors use their reported unit. Existing sensors retain a convertible display unit and convert the reading, so 189 ppb previously mislabeled as 189 ppm now reads 0.189 ppm. Select the device's unit in entity settings or update automations that compare the value. TVOC sensors reporting µg/m³ or mg/m³ switch to the **Volatile organic compounds** device class, and in **Settings** > **Tools** > **Statistics** you can relabel their old unit without converting it or delete the old statistics.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### NINA warning attributes
Version boundary: Removed in 2026.11

Use the dedicated sensors for `headline`, `sender`, `severity`, `sent`, `start`, and `expires`, plus **More information URL** for `web`. Use `nina.get_details` for `description`, `recommended_actions`, and the full `affected_areas` list, or the **Affected areas** sensor for the shortened list.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Rituals Perfume Genie sensor states
Version boundary: Changed in 2026.11

**Fill** is a numeric percentage and is unknown when no measurement is available. Use a numeric comparison in automations or scripts and use the new **Cartridge** binary sensor for cartridge presence, since **Perfume** is now unknown without a cartridge.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### UniFi Protect HDR and UP Sense entities
Version boundary: Removed in 2026.11

Use the HDR mode select in place of the old HDR switch. Replace deprecated read-only UP Sense settings with the matching switches or the **Motion sensitivity** number. Repairs identify automation or script references to removed entities, including references to an enabled HDR switch.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Watergate Sonic backflow measurements
Version boundary: Changed in 2026.11

**Water meter volume** and **Water meter duration** now report forward flow, with reverse flow exposed by separate negative volume and duration sensors. At the first update, devices with recorded backflow show a one-time increase equal to the lifetime backflow, which you can correct with **Settings** > **Tools** > **Statistics** > **Adjust a statistic**. Firmware that only reports a differential meter still uses that measurement and has no negative sensors.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Xiaomi BLE S400 impedance sensors
Version boundary: Changed in 2026.11

`impedance_low` now reports the actual low-frequency measurement and the new `impedance_high` sensor reports the high-frequency one. The old `impedance` entity stops updating and can be removed.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

## Actions and configuration

### devolo Home Control URL override
Version boundary: Removed in 2025.1

The integration no longer offers the development option to set a custom mydevolo URL.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### LIFX action color temperature
Version boundary: Changed in 2025.1

Use `color_temp_kelvin` in LIFX action data. The old `color_temp` and `kelvin` arguments are no longer valid.

```yaml
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### MQTT publish templates
Version boundary: Removed in 2025.2

The `mqtt.publish` action drops `topic_template` and `payload_template`. Use `topic` and `payload` for both literal values and templates in automations and scripts.

```yaml
actions:
  - action: mqtt.publish
    data:
      topic: home/hall/temperature
      payload: "{{ states('sensor.hall_temperature') }}"
```

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Lutron Caseta Pico Paddle Remote trigger
Version boundary: Removed in 2025.2.1

Lutron Caseta drops the `PaddleSwitchPico` device trigger for the Pico Paddle Remote.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### MQTT JSON light color mode
Version boundary: Removed in 2025.3

MQTT JSON lights drop legacy `color_mode` support, which was flagged through Repairs for YAML setups. Discovery still accepts configurations that use the removed parameters and logs a warning.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Synology DSM polling interval
Version boundary: Removed in 2025.3

Synology DSM drops its scan interval option and uses the 15-minute default. Use Home Assistant's general custom polling interval configuration if needed.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Required value for number.set_value
Version boundary: Changed in 2025.3.3

The `number.set_value` action now requires `data.value`.

```yaml
actions:
  - action: number.set_value
    target:
      entity_id: number.humidity_target
    data:
      value: 50
```

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Network UPS Tools scan interval
Version boundary: Removed in 2025.5

The NUT integration's scan interval option is removed. Scans default to every 60 seconds, and you can use Home Assistant's general custom polling interval method to change that.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Rachio calendar event addresses
Version boundary: Removed in 2025.6.2

Rachio calendar events no longer contain address information.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Alexa Devices speech notifications for WHA devices
Version boundary: Removed in 2025.6.1

The Alexa Devices integration excludes WHA devices from its speak notification entities.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Google Calendar event creation
Version boundary: Removed in 2025.7

The deprecated Google Calendar `add_event` action was removed. Automations and scripts that call it need to use the entity-based `create_event` action instead.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Plex client scanning
Version boundary: Removed in 2025.7

The deprecated `plex.scan_for_clients` action was removed. Update automations and scripts to press the **Scan Clients** button entity.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### hddtemp deprecation
Version boundary: Changed in 2025.7.2

The `hddtemp` deprecation was reverted.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Motion Blinds tilt positions
Version boundary: Changed in 2025.11

Tilt now uses `0` for fully closed and `100` for fully open. Update automations that use `current_tilt_position` by converting old positions with `100 - old`, and swap calls to `open_cover_tilt` and `close_cover_tilt` to preserve their previous effects.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Nederlandse Spoorwegen timestamp
Version boundary: Changed in 2025.11

The Nederlandse Spoorwegen entity changed from a string to a timestamp. Update automations and scripts that use its value.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Hive alarm control panel
Version boundary: Removed in 2025.12

Hive's alarm control panel entity has been removed because the Hive APIs no longer support its security products.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Coolmaster medium fan mode
Version boundary: Changed in 2026.1

Coolmaster climate entities use `medium` in place of `med`. Update automations that set or check this fan mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Telegram Bot action parameters
Version boundary: Removed in 2026.1

Telegram Bot actions no longer accept undefined parameters. Remove any such parameters from your automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Redundant Tuya climate off preset
Version boundary: Removed in 2026.2.1

Tuya climate entities no longer expose the redundant `off` preset.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### BSB-Lan water heater mode
Version boundary: Changed in 2026.3

The water heater operation mode state changes from `on` to `performance`. Update automations and scripts that use the old state.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### StarLine ignition and autostart
Version boundary: Removed in 2026.3

Use the new binary sensors in automations and scripts that read the engine switch's removed `ignition` and `autostart` attributes.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Tado mobile device tracking
Version boundary: Removed in 2026.3

The integration no longer provides mobile devices or their associated device tracker entities.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### LIFX pulse color temperature
Version boundary: Removed in 2026.3

The `lifx.effect_pulse` action requires `color_temp_kelvin` when you set a color temperature. Replace any mired-based `color_temp` argument.

```yaml
action: lifx.effect_pulse
target:
  entity_id: light.living_room
data:
  color_temp_kelvin: 3000
```

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Litter-Robot 4 night-light mode
Version boundary: Removed in 2026.4

The deprecated night-light mode switch is removed for Litter-Robot 4. Update automations and scripts to use the select entity introduced in 2025.10.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### MQTT entity ID configuration
Version boundary: Removed in 2026.4

Use `default_entity_id` in place of the removed `object_id` option to suggest an MQTT entity ID. MQTT discovery continues to process messages that contain `object_id` and ignores that option.

```yaml
mqtt:
  sensor:
    - name: Hall temperature
      state_topic: home/hall/temperature
      default_entity_id: sensor.hall_temperature
```

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Roth Touchline climate presets
Version boundary: Changed in 2026.4

Update automations and scripts to use `none` for `Normal`, `sleep` for `Night`, `away` for `Holiday`, and `program_1`, `program_2`, and `program_3` for `Pro 1`, `Pro 2`, and `Pro 3`, respectively.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Tuya valve switches
Version boundary: Removed in 2026.4

Tuya drops the deprecated switch entities used to control valves. Update automations and scripts to target the corresponding valve entities.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Z-Wave Installer panel
Version boundary: Removed in 2026.4

The hidden Z-Wave Installer panel is removed. Use Z-Wave JS UI in the Z-Wave app for the same functionality.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Gardena Bluetooth watering finish time
Version boundary: Changed in 2026.5

The **Finish watering** value moves from a binary sensor to a regular sensor that reports the expected finish timestamp. Update automations, scripts, and dashboards to reference the new sensor entity.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### SmartThings media player sources
Version boundary: Changed in 2026.6

SmartThings media players use standardized values in the `source` attribute, including `digital_input` for `D.IN` and `bluetooth` for `BT`. Update automations, dashboards, and templates that compare those values.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Velux gateway reboot action
Version boundary: Removed in 2026.6

Replace calls to the deprecated `velux.reboot_gateway` action with the Velux gateway's reboot button entity.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Reolink Duo lens sub-devices
Version boundary: Changed in 2026.7

Duo PoE and Duo WiFi move camera and motion/AI sensor entities with `lens 0` or `lens 1` name suffixes to per-lens sub-devices and drop those suffixes. Update automations that target the parent camera device to target the appropriate lens sub-device.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### AirNow station radius
Version boundary: Removed in 2026.8

AirNow no longer offers a station radius option because its API no longer uses a distance parameter. Existing entries are updated automatically and the saved radius is discarded.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Gardena Bluetooth valve activation reason
Version boundary: Changed in 2026.8

The valve’s `activation_reason` sensor reports a fixed set of values. Update automations, scripts, and templates that match the old text values.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Edifier Infrared button mappings
Version boundary: Changed in 2026.8

R2000DB and R2730DB command mappings are corrected automatically, including the swapped power and mute commands on R2730DB. Update scripts and automations that relied on the old mappings.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### ScreenLogic polling interval
Version boundary: Removed in 2026.8

ScreenLogic now polls at a fixed interval and no longer provides an integration-specific polling interval option. Use Home Assistant’s custom polling setup or call `homeassistant.update_entity` when you need a different update frequency.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect AI Port
Version boundary: Removed in 2026.8

The upgrade automatically removes AI Port devices and their diagnostic sensors from Home Assistant. The devices can still be configured in UniFi Protect.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Legacy SMTP notification actions
Version boundary: Changed in 2026.8.2

Home Assistant unregisters legacy SMTP notify actions when it unloads the integration.

Source: <https://github.com/home-assistant/core/releases/tag/2026.8.2>

### Flexit Nordic BACnet fireplace mode
Version boundary: Removed in 2026.9

Replace calls to the removed `switch.<device>_fireplace_mode` entity in automations and scripts with `climate.set_preset_mode` on the Flexit climate entity.

```yaml
action: climate.set_preset_mode
target:
  entity_id: climate.flexit
data:
  preset_mode: fireplace
```

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### OmniLogic polling interval
Version boundary: Removed in 2026.10.1

The OmniLogic integration no longer exposes a user-configurable polling interval.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### iCloud completed reminders
Version boundary: Changed in 2026.11

The iCloud integration no longer fetches completed Reminders by default.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Bluesound grouping actions
Version boundary: Removed in 2026.11

Replace `bluesound.join` and `bluesound.unjoin` with `media_player.join` and `media_player.unjoin` in automations and scripts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Integration-specific polling overrides
Version boundary: Removed in 2026.11

Control4, Hive, Keenetic NDMS2 Router, Kraken, Plaato, and Risco ignore previously configured polling intervals and use their defaults. Control4 polls every five seconds. For a different Control4 interval, disable polling in the integration's system options and schedule `homeassistant.update_entity` in an automation.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Network device trackers are disabled by default
Version boundary: Changed in 2026.11

Trackers from network-scanning integrations such as FRITZ!Box Tools, UniFi Network, NETGEAR, and Nmap Tracker now always belong to a device, whose name prefixes customized tracker names. Newly discovered trackers are added disabled even when another integration knows their MAC address. The migration preserves existing trackers' enabled or disabled settings.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### DoorBird event payloads
Version boundary: Changed in 2026.11

The `entity_id` in a DoorBird event now points to the last ring image for a doorbell event or the last motion image for a motion event. Other events omit `entity_id`. Update automations that read it to use the corresponding image entity.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### GTFS time-zone offsets
Version boundary: Changed in 2026.11

GTFS now handles the offset between the feed's time zone and Home Assistant's time zone automatically. An existing manual `offset` may overcorrect stop times.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Swedish holidays and Workday
Version boundary: Changed in 2026.11

Swedish Holiday calendars omit ordinary Sundays and still include named Sunday holidays. If you enabled Sunday as a workday and relied on the holiday calendar to exclude it, add Sunday to the excluded days in Workday options.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Evohome reset and override actions
Version boundary: Removed in 2026.11

Use the controller's **Reset** button in place of `evohome.reset_system` and the controller climate entity's **Reset** preset. Use the zone's **Reset** button in place of `evohome.clear_zone_override`.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### iRobot Roomba and Braava connection settings
Version boundary: Removed in 2026.11

The **Continuous** and **Delay** options are gone. Home Assistant always keeps a connection open, so the iRobot app uses the cloud while Home Assistant is connected, even if you previously disabled **Continuous** for local app access.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Matter climate power and mode
Version boundary: Changed in 2026.11

Turning a Matter climate entity on resumes its last supported non-off HVAC mode and also powers on devices with a separate power switch. `climate.turn_on` preserves the active mode on a running device or on a device that retained its mode while powered off.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Matter tilt-only cover actions
Version boundary: Changed in 2026.11

Tilt-only Matter covers now use `cover.open_cover_tilt`, `cover.close_cover_tilt`, `cover.stop_cover_tilt`, and `cover.toggle_cover_tilt`. Update standard cover calls for those entities in automations, scripts, and device actions. Voice commands to open or close them may stop working.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### MQTT device registration requires a unique ID
Version boundary: Changed in 2026.11

An MQTT entity without a `unique_id` ignores its `device` configuration, including a `via_device` reference that previously created a device registry entry. Add a `unique_id` to link an entity to a device.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Nanoleaf touch gesture triggers
Version boundary: Removed in 2026.11

Replace single tap, double tap, and swipe device triggers with the **Touch gesture** event entity. Use an `event.received` trigger on the entity and filter on its `event_type` attribute.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### SMTP fails on unreadable attachments
Version boundary: Changed in 2026.11

The SMTP notify action errors and does not send the message if it cannot read an attachment. Check attachment paths or build the list from files that exist when attaching optional files in automations or scripts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Legacy Telegram notifications
Version boundary: Removed in 2026.11

Add each chat ID as a Telegram Bot subentry and send messages through its notify entity with `notify.send_message`. Use `telegram_bot` actions for photos, documents, or keyboards. Remove `platform: telegram` entries under `notify` in `configuration.yaml`, which otherwise raise a repair.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Tuya child devices and channel names
Version boundary: Changed in 2026.11

Each channel of a multi-channel Tuya device has a **Channel** child device that inherits the parent's area until assigned its own. Targeting the parent still includes the channels' entities. Update consumers of display names or `friendly_name` for changes such as **Socket 1** becoming **Channel 1 Socket**, or **Socket** on a single-channel device.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Xiaomi Miio actions require explicit targets
Version boundary: Changed in 2026.11

Add an explicit target to the following `xiaomi_miio` actions. Calls without a target fail validation.

- Light: `light_set_scene`, `light_set_delayed_turn_off`, `light_reminder_on`, `light_reminder_off`, `light_night_light_mode_on`, `light_night_light_mode_off`, `light_eyecare_mode_on`, `light_eyecare_mode_off`
- Switch: `switch_set_wifi_led_on`, `switch_set_wifi_led_off`, `switch_set_power_mode`, `switch_set_power_price`
- Fan: `fan_reset_filter`, `fan_set_extra_features`

```yaml
action: xiaomi_miio.fan_reset_filter
target:
  entity_id: fan.air_purifier
```

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### Z-Wave child devices for labeled endpoints
Version boundary: Changed in 2026.11

Non-root endpoints described as separate parts in the Z-Wave JS device database now get child devices when they have an endpoint label or belong to an endpoint group. Parent device targets still reach those entities. The redundant endpoint-2 slat cover is removed for Fibaro FGR223 and Shelly Qubino Wave Shutter QNSH-001P10.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>

### ZHA group devices
Version boundary: Changed in 2026.11

ZHA moves group entities from the coordinator to a device named after each group, carrying over entity IDs and custom names and areas. Replace coordinator device targets with the group device or entity, and assign an area to the group device or entity if it previously relied on the coordinator's area.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes>
