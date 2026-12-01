# Migrations and Breaking Changes

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [Installation, authentication and interface compatibility](#installation-authentication-and-interface-compatibility)

- [Automation, templates and shared entity behavior](#automation-templates-and-shared-entity-behavior)

- [Integration removals](#integration-removals)

- [Appliances, vacuums and garden](#appliances-vacuums-and-garden)

- [Cameras, alarms and access](#cameras-alarms-and-access)

- [Energy, meters and charging](#energy-meters-and-charging)

- [Heating, cooling and air quality](#heating-cooling-and-air-quality)

- [Lighting, covers and home control](#lighting-covers-and-home-control)

- [Media, notifications and files](#media-notifications-and-files)

- [Networks, servers and monitoring](#networks-servers-and-monitoring)

- [Presence, travel, calendars and other services](#presence-travel-calendars-and-other-services)

- [Protocols and connectivity](#protocols-and-connectivity)

- [Weather, measurements and other entities](#weather-measurements-and-other-entities)

## Installation, authentication and interface compatibility

### Alert card colors

(2026-11-home-assistant-documentation) In a manually configured Alert card, replace `color` with `alert_color` and use `clear_color` for the clear state. Red is the default alert color, `alert_color: none` disables it, and pulsing applies only during an alert. [Alert card migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

```yaml
alert_color: none
clear_color: green
```

### Frontend browser minimums

(2026-11-home-assistant-documentation) Use Chrome 67, Safari 15.4, or Firefox 98 or later. Fire tablets with WebView 59 also need an OS update or a different client, including when using a kiosk app that shares that WebView. [Browser requirements](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### HACS migration

(2026-11-home-assistant-documentation) Existing HACS installs migrate automatically at startup, with installed projects, custom repositories, and update entities carried over. The standalone HACS installer stops at Home Assistant 2026.11. [HACS migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#thank-you-hacs)

### Login at nonlocal IP addresses

(2026-11-home-assistant-documentation) For a public IP address, global IPv6 address, or Tailscale address, the browser URL’s scheme, host, and port must match the request URL Home Assistant sees. For an **Invalid client id** error behind a reverse proxy, check the forwarded scheme and host, including the port, and the trusted-proxy settings. [Login origin validation](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Automation, templates and shared entity behavior

### Contextual entity names

(2026-11-home-assistant-documentation) Cards, badges, and rows without an explicit name now combine the device and entity names, and the old displayed name becomes a voice alias if migration changes it. Use **Main entity of the device** to display the device name for its primary entity or set a name on the card, and replace template reads of the soon-to-be-deprecated `friendly_name` attribute with `entity_name()`, `device_name()`, or `area_name()` as appropriate. [Entity name migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Device registry ownership

(2026.8) A registry device belongs to one config entry and at most one subentry. Upgrades automatically split devices previously shared across integrations and move entities to the appropriate device. Review automations that target the old device ID directly and follow any repair that appears. [Device migration](https://www.home-assistant.io/changelogs/#a-cleaner-way-to-handle-your-devices) · [Device registry API](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)

### Event trigger warnings for composite devices

(2026.8-2) Starting in 2026.8.3, an event trigger that filters on a composite device logs a warning. [Event trigger warning](https://github.com/home-assistant/core/pull/179490)

### Label targets include configuration and diagnostic entities

(2025.10) An action targeting a label now also affects configuration and diagnostic entities assigned that label. Review label assignments used by existing automations and scripts so that actions reach only the intended entities. [Label target change](https://github.com/home-assistant/core/pull/149309)

### Labs trigger behavior values

(2026.6) In Labs purpose-specific triggers, replace `any` with `each` and `last` with `all` in YAML, or reselect the behavior in the automation editor. The default is now `each`. [Trigger migration](https://github.com/home-assistant/core/pull/172348)

### Legacy template platforms removed

(2026.6) Move legacy `platform: template` entries to the top-level `template:` integration before upgrading. The removal affects `alarm_control_panel`, `binary_sensor`, `cover`, `fan`, `light`, `lock`, `sensor`, `switch`, `vacuum`, and `weather`. [Migration guide](https://community.home-assistant.io/t/removal-of-legacy-template-entities-in-2026-6/1011847)

### LLM tool names in custom prompts

(2026.9) Tool names now use the offering integration's domain as a prefix followed by two underscores. Update tools named explicitly in prompts, for example to `homeassistant__GetLiveContext` and `intent__HassTurnOn`. [LLM tool names](https://github.com/home-assistant/core/pull/179938)

### Overlapping zones and tracker state

(2026.7) A zone's person count and `persons` attribute use each person's `in_zones` list, so one person can count toward multiple overlapping zones. Position-aware trackers now use the smallest containing zone for their state, so review automations that depend on the state or on zone counts. [Zone changes](https://github.com/home-assistant/core/pull/172942) · [Tracker zone selection](https://github.com/home-assistant/core/pull/173106)

### Persistent notification update triggers

(2026.9) Updating an existing notification now emits `update_type: updated`. Match both `added` and `updated` in automations that need to handle creation and edits. [Notification triggers](https://github.com/home-assistant/core/pull/171067)

### Person and Device Tracker automation migration

(2026.5) Replace the removed Labs `entered_home` and `left_home` triggers with ordinary state triggers for transitions to or from `home`. Replace `is_home` and `is_not_home` with ordinary state conditions that test for `home` or negate that test. [Presence migration](https://github.com/home-assistant/core/pull/168406)

### Person coordinates from presence scanners

(2026.7) A Person entity sourced from a presence scanner associated with the home zone no longer reports the zone's latitude and longitude. Check `in_zones` directly for membership. [Person coordinates](https://github.com/home-assistant/core/pull/173042)

```jinja
{{ 'home' in (state_attr('person.alex', 'in_zones') or []) }}
```

### Renamed purpose-specific trigger and condition keys

(2026.7) Reselect the affected trigger or condition in the editor and save, or replace its old key in YAML. Automations and scripts that use the old keys require this update to run. [Key migration](https://github.com/home-assistant/core/pull/174463)

- Triggers: `battery.low` → `battery.became_low`, `battery.not_low` → `battery.no_longer_low`, `lawn_mower.docked` → `lawn_mower.returned_to_dock`, `schedule.turned_off` → `schedule.block_ended`, `schedule.turned_on` → `schedule.block_started`, `timer.time_remaining` → `timer.remaining_time_reached`, `update.update_became_available` → `update.became_available`, and `vacuum.docked` → `vacuum.returned_to_dock`.
- Conditions: `climate.target_humidity` → `climate.is_target_humidity` and `climate.target_temperature` → `climate.is_target_temperature`.

### Sensor-group unavailable and unknown states

(2026.2) A sensor group is `unavailable` if every member is unavailable or missing from the state machine. Otherwise, with `ignore_non_numeric: false` (the default), the group calculates a value only when all members exist and have numeric states, and reports `unknown` when any member fails that check. [Sensor-group state rules](https://github.com/home-assistant/core/pull/152167)

### Signed Sun and calendar trigger offsets

(2026-11-home-assistant-documentation) When `offset_type` is omitted, `sun.*`, `calendar.event_started`, and `calendar.event_ended` triggers now interpret negative offsets as before the event and positive offsets as after it. Flip the sign in existing YAML that supplied `offset` without `offset_type`. [Offset migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

```yaml
offset: "-00:15:00"
```

### Standard doorbell events

(2026.5) Ring doorbell event entities now report `ring`; update any automation filtering their old `ding` event type. The Labs **Doorbell rang** trigger works across integrations that expose the standard event, and 2026.5.2 fixes duplicate doorbell events when an entity becomes unavailable. [Ring event migration](https://github.com/home-assistant/core/pull/167728) · [Duplicate event fix](https://github.com/home-assistant/core/pull/170354)

### Supervisor action failures

(2026.5) Supervisor actions now raise errors and stop the containing script or automation on failure. Set `continue_on_error: true` on an individual action step if subsequent steps should still run, and use 2026.5.2 or later for `hassio.backup_partial` calls that specify folders. [Supervisor action errors](https://github.com/home-assistant/core/pull/166558) · [Partial backup fix](https://github.com/home-assistant/core/pull/170312)

### Template binary sensor `None` handling

(2025.8) A binary sensor’s state template now produces `unknown` when it returns `None`. Return `False` explicitly in branches that should produce `off`. [Binary sensor state handling](https://github.com/home-assistant/core/pull/128861)

### Text helper pattern validation

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, `input_text.set_value` rejects values that violate the helper's configured pattern. Make sure values generated by automations match the pattern before calling the action. [Text helper validation](https://github.com/home-assistant/core/pull/192100)

### Webhook boolean validation

(2026.5) In YAML webhook triggers, replace values such as `1` or `"yes"` for `local_only` with the boolean `true` or `false`. [Webhook validation](https://github.com/home-assistant/core/pull/169296)

```yaml
triggers:
  - trigger: webhook
    webhook_id: example_local_webhook
    local_only: true
```

## Integration removals

### JuiceNet removal

(2025.7) JuiceNet was removed after its API shut down. Update dashboards and automations that depend on its entities. [Integration removal](https://www.home-assistant.io/blog/2025/07/02/release-20257/#farewell-to-the-following)

### Konnected integration removed

(2026.6) The legacy Konnected.io integration is removed. Flash Konnected hardware with ESPHome firmware to keep using it in Home Assistant. [Konnected migration guide](https://support.konnected.io/migrating-from-konnected-legacy-home-assistant-integration-to-esphome)

### LANnouncer removal

(2026.5) LANnouncer has been removed. Migrate any remaining notification actions that target it to another notification integration. [LANnouncer removal](https://www.home-assistant.io/blog/2026/05/06/release-20265/#farewell-to-the-following)

### Oncue removal and Rehlko generator monitoring

(2025.5) The Oncue by Kohler integration has been removed. The new Rehlko integration monitors Kohler generators enabled for Rehlko Energy Management. [Rehlko](https://www.home-assistant.io/integrations/rehlko)

### Removed integrations

(2025.1) DTE Energy Bridge, Simulated, and Stookalert have been removed. Use Stookwijzer for the information previously provided by Stookalert.

(2025.11) Vultr, IBM Watson IoT Platform, and Plum Lightpad have been removed from Home Assistant. [Removed integrations](https://www.home-assistant.io/blog/2025/11/05/release-202511/#farewell-to-the-following)

(2025.12) Dominos Pizza and Flick Electric are removed. Bluetooth Tracker, CUPS, Decora, dlib Face Detect, dlib Face Identify, Eddystone Temperature, GStreamer, Keyboard, LIRC, Pandora, Raspberry Pi Camera, SMS, Snips, and TensorFlow are removed because they are incompatible with supported installation methods. [Integration removals](https://www.home-assistant.io/blog/2025/12/03/release-202512/#farewell-to-the-following)

(2026.4) BMW Connected Drive / Mini Connected, Duke Energy, and Tfiac have been removed. EU-registered BMW vehicles can use the separate CarData custom integration. [Integration removals](https://www.home-assistant.io/blog/2026/04/01/release-20264/#farewell-to-the-following) · [CarData integration](https://github.com/kvanbiesen/bmw-cardata-ha)

(2026.7) Use Matrix to connect to Gitter now that the standalone integration is removed. This release also removes Acer projector, Ampio Smog, ATEN Rack PDU, Avi-on, BeeWi SmartClim, BlinkStick, Clementine, Dovado, ELIQ Online, Greenwave Reality, Logentries, Microsoft Face and its Detect and Identify integrations, MS Teams, Mycroft, SCSGate, ThermoWorks Smoke, Tikteck, UniFi LED, and Watson TTS. [Integration removals](https://www.home-assistant.io/blog/2026/07/01/release-20267/#farewell-to-the-following)

(2026.8) Permobil and Volvo On Call were removed. Permobil's API was deprecated. For supported vehicles, set up the Volvo integration. [Removed integrations](https://www.home-assistant.io/changelogs/#farewell-to-the-following)

### RTSPtoWebRTC removal

(2025.6) Replace RTSPtoWebRTC with the go2rtc integration when upgrading to 2025.6. [Integration removal](https://www.home-assistant.io/blog/2025/06/11/release-20256/#farewell-to-the-following)

### Uonet+ Vulcan removal

(2025.9) Remove Uonet+ Vulcan from your configuration and update automations that depend on its entities. The integration was removed after upstream API and policy changes. [Removed integration](https://www.home-assistant.io/blog/2025/09/03/release-20259/#farewell-to-the-following)

### VLC removal

(2026.9) The VLC integration for direct audio hardware access has been removed. Use the VLC via Telnet integration for network control. [VLC removal](https://www.home-assistant.io/blog/2026/09/02/release-20269/#farewell-to-the-following)

## Appliances, vacuums and garden

### Anova cook time display units

(core-changelogs) Anova cook time sensors now suggest hours as their display unit. [Anova](https://www.home-assistant.io/integrations/anova)

### Ecovacs mower area units

(2025.5) Starting in 2025.5.3, the Ecovacs mower `total_stats_area` sensor reports square meters again. Review templates and dashboards that interpret the reading. [Mower area unit change](https://github.com/home-assistant/core/pull/145380)

### Gardena Bluetooth activation reason

(2026.8) The valve's `activation_reason` sensor now uses a fixed set of values. Update automations, scripts, and templates that compare its state against the former free-form text. [Activation reason change](https://github.com/home-assistant/core/pull/177187)

### Gardena Bluetooth watering timestamp

(2026.5) Replace references to the **Finish watering** binary sensor with the new sensor entity, which reports the expected end time as a timestamp. [Entity migration](https://github.com/home-assistant/core/pull/169476)

### Home Connect alarm clock entity

(2025.10) Update references to the Home Connect Alarm clock time entity to use the number entity. The time entity was removed. [Entity removal](https://github.com/home-assistant/core/pull/152188)

### Home Connect configuration entries

(2025.3) You can now configure only one Home Connect entry. Appliances linked to that account share the entry.

### Home Connect program and option keys

(2025.3) Program switches are deprecated, and switches or program select entities may disappear when the corresponding program key is missing from `aiohomeconnect`. Actions reject undocumented program and option keys, so report missing keys upstream and include integration or device diagnostics for missing programs.

### Husqvarna Automower BLE setup PIN

(2025.9) Enter the mower’s PIN when setting up the Bluetooth integration. [Automower BLE setup](https://github.com/home-assistant/core/pull/135440)

### Husqvarna Automower calendar event names

(2025.8) Update exact-match checks on calendar summaries to account for the new device-name prefix. [Calendar summaries](https://github.com/home-assistant/core/pull/147405)

### iRobot connection options

(2026-11-home-assistant-documentation) The Roomba and Braava integration now keeps a persistent connection and removes **Continuous** and **Delay**. The iRobot app uses the cloud while Home Assistant holds the connection. [iRobot connection change](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### La Marzocco gateway firmware

(2025.5) The integration now requires gateway firmware v5, which dropped local communication. Review automations that use the missing steam and coffee boiler temperatures, shot timer, scale, steam temperature number, or prebrew and preinfusion numbers. Starting in 2025.5.3, the integration also marks the backflush binary sensor as unsupported on the GS3 MP. [Gateway firmware migration](https://github.com/home-assistant/core/pull/142098) · [GS3 MP backflush](https://github.com/home-assistant/core/pull/145406)

### Litter-Robot night-light mode

(2026.4) The deprecated Litter-Robot 4 night-light mode switch has been removed. Change automations and scripts to select the mode using the replacement select entity. [Night-light switch removal](https://github.com/home-assistant/core/pull/165636)

### Meater cook states

(2025.7) Update state checks to lowercase snake_case, such as `Not Started` to `not_started` or `Ready For Resting` to `ready_for_resting`. Replace `OVERCOOK!` with `overcooked`. [Meater state mapping](https://www.home-assistant.io/blog/2025/07/02/release-20257/#backward-incompatible-changes)

### Miele hob plate states

(2025.7) Update automations and templates to compare the new state strings. Levels `0` through `18` become `plate_step_0` through `plate_step_18`, codes `110` and `220` become `plate_step_warm`, and codes `117`, `118`, and `217` become `plate_step_boost`. [Miele state mapping](https://www.home-assistant.io/blog/2025/07/02/release-20257/#backward-incompatible-changes)

### OralB state values

(2025.11) Update state and attribute comparisons to use underscores in the affected OralB values. Toothbrush states use `flight_menu`, `selection_menu`, `final_test`, and `pcb_test`, modes use `daily_clean`, `gum_care`, `tongue_cleaning`, `super_sensitive`, and `deep_clean`, pressure uses `power_button_pressed` and `button_pressed`, and sectors use `no_sector` and `sector_1` through `sector_4`. [OralB state change](https://github.com/home-assistant/core/pull/153605)

### Rachio calendar event addresses

(2025.6) Starting in 2025.6.2, Rachio calendar events omit address information. Update templates or automations that read it from the event. [Rachio event change](https://github.com/home-assistant/core/pull/145896)

### Rain Bird controller compatibility

(2026.3-update-2) Use 2026.3.1 or later for compatibility with Rain Bird controllers updated by Rain Bird 2.x. [Rain Bird compatibility fix](https://github.com/home-assistant/core/pull/163915)

### Rain Bird device migration

(2025.7-update-2) 2025.7.4 fixes a migration that could create extra Rain Bird devices. [Device migration fix](https://github.com/home-assistant/core/pull/149078)

### Removed vacuum attributes

(2025.2) Replace references to Ecovacs main-brush, side-brush, and filter lifespan attributes with the dedicated sensors. Litter-Robot vacuum entities also drop extra attributes that were migrated to sensor entities.

### Roborock action and fan-speed validation

(2026.4-update-2) Starting in 2026.4.2, actions unavailable on newer Roborock devices raise `ServiceNotSupported`. Version 2026.4.4 also validates fan speed requests, so use a speed supported by the target device. [Unsupported actions](https://github.com/home-assistant/core/pull/167470) · [Fan speed validation](https://github.com/home-assistant/core/pull/168623)

### SmartThings entity changes

(2025.3) Switch-capable devices retain energy and power sensors only where the corresponding capabilities are available. Recheck state comparisons for dishwasher, oven, washer, and dryer job states, oven modes, media inputs and playback, and robot cleaner movement and turbo modes.

### SmartThings media player source values

(2026.6) Update automations, templates, and dashboards that match the `source` attribute to use standardized values, such as `digital_input` for `D.IN` and `bluetooth` for `BT`. [SmartThings source mapping](https://github.com/home-assistant/core/pull/160034)

### SmartThings oven setpoint sentinel

(2025.5) Starting in 2025.5.2, an oven setpoint reported as `1 °F` becomes unknown. Handle that state before converting the setpoint to a number in templates. [Oven setpoint handling](https://github.com/home-assistant/core/pull/145038)

### SmartThings oven setpoint units

(2025.3-update-2) Starting in 2025.3.4, the SmartThings oven setpoint follows the oven's temperature unit. Review automations that assume a fixed unit. [Oven setpoint units](https://github.com/home-assistant/core/pull/140666)

### SmartThings refrigerator controls and sensors

(2025.7-update-2) Supported Samsung refrigerators now expose Ice Bites control and sensors for water filter replacement and usage. [SmartThings changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### SmartThings WindFree preset

(2025.10) Replace `windFree` with `wind_free` in presets used by automations, scripts, and templates for SmartThings air conditioners. [Preset rename](https://github.com/home-assistant/core/pull/152833)

### SNOO update transport

(2025.8-update-2) The SNOO integration switches from PubNub to MQTT in 2025.8.2. If you filter outbound traffic from Home Assistant, account for the MQTT connection. [SNOO transport change](https://github.com/home-assistant/core/pull/150570)

### SwitchBot Bluetooth vacuum battery sensor

(2025.9) Use the separate battery level sensor in automations, templates, and dashboards that used the SwitchBot Bluetooth vacuum’s battery property. [Vacuum battery migration](https://github.com/home-assistant/core/pull/150227)

### Vacuum battery level sensors

(2025.8) For Ecovacs, Matter, Miele, Roborock, and Tuya vacuums, migrate automations, templates, and cards from the vacuum entity’s battery property to its separate battery level sensor. [Battery sensor migrations](https://www.home-assistant.io/blog/2025/08/06/release-20258/#backward-incompatible-changes) · [Developer deprecation](https://developers.home-assistant.io/blog/2025/07/02/vacuum-battery-properties-deprecated/)

### Whirlpool washer and dryer door state

(2025.8) Read door state from the new binary sensor. The main washer or dryer state sensor reports cycle state only. [Door binary sensor](https://github.com/home-assistant/core/pull/144078)

## Cameras, alarms and access

### Bosch SHC child lock entity availability

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, Bosch SHC creates a child lock switch only for devices that expose `ChildProtection`. [Bosch SHC child lock filtering](https://github.com/home-assistant/core/pull/184908)

### DoorBird event entity IDs

(2026-11-home-assistant-documentation) DoorBird doorbell and motion events now carry the matching last-ring or last-motion image entity in `entity_id`. Other DoorBird events omit the field, so update any automation reading it. [DoorBird event data](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Elk-M1 settings and reconfiguration

(2026.6-update-2) Use individual number entities to change Elk-M1 settings such as timers that were previously exposed through a single sensor. Version 2026.6.4 allows reconfiguration of entries that have no `unique_id`. [Elk-M1 number entities](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations) · [Reconfiguration fix](https://github.com/home-assistant/core/pull/174230)

### go2rtc camera session cleanup

(2026.8-2) Starting in 2026.8.3, cleanup after a camera failure removes only the failing camera's go2rtc sessions. [Camera session cleanup](https://github.com/home-assistant/core/pull/179534)

### go2rtc stream URLs with credentials

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.3, Home Assistant skips automatic re-addition of go2rtc streams whose URLs contain credentials. [go2rtc stream handling](https://github.com/home-assistant/core/pull/193436)

### Legacy Foscam support

(2025.11) Use 2025.11.2 or later for the compatibility update for legacy Foscam models. [Legacy Foscam compatibility](https://github.com/home-assistant/core/pull/156226)

### ONVIF continuous PTZ

(2026.6) Calling `onvif.ptz` with `continuous_duration: 0` leaves the camera moving until it receives a separate Stop command. Supply a positive duration in seconds if the action should stop the movement automatically. [ONVIF continuous movement](https://github.com/home-assistant/core/pull/163173)

### ONVIF preset movement speed

(2025.11) `GoToPreset` now leaves the movement speed unset by default. Put `speed: 0.5` in the action data to preserve the previous default. [ONVIF speed change](https://github.com/home-assistant/core/pull/149636)

### Reolink Duo lens sub-devices

(2026.7) Reolink Duo PoE and Duo WiFi camera and motion/AI sensor entities are now attached to individual lens sub-devices. Retarget automations that selected those entities through the parent camera device. [Reolink device migration](https://github.com/home-assistant/core/pull/173037)

### Reolink Wi-Fi signal thresholds

(2025.8) Update thresholds for the Wi-Fi signal sensor to use dBm. The new range is −85 to −30 dBm, with old bar values 0 through 4 corresponding roughly to −85, −75, −65, −55, and −45 dBm. [Wi-Fi signal units](https://github.com/home-assistant/core/pull/149191)

### Satel Integra startup states

(2026.3) Satel Integra binary sensors and switches now start as `unknown` until the alarm panel reports their states. Account for `unknown` in automations that evaluate these entities at startup. [Satel Integra change](https://github.com/home-assistant/core/pull/158533)

### SIA alarm status `CF`

(2025.9) Change checks for SIA status code `CF` (armed with malfunctions) from `armed_custom_bypass` to `armed_away`. [SIA state mapping](https://github.com/home-assistant/core/pull/132628)

### SimpliSafe sensor availability

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.1, SimpliSafe sensors become `unavailable` when SimpliSafe reports them offline. Account for that state in automations that depend on the sensor's reading. [SimpliSafe sensor availability](https://github.com/home-assistant/core/pull/190501)

### Tedee lock state during calibration and updates

(2026.8) Starting in 2026.8.2, the lock state is `unknown` during calibration and updates. [Tedee lock state](https://github.com/home-assistant/core/pull/179048)

### Total Connect alarm panel attributes

(2025.5) Replace references to the removed alarm control panel attributes with the dedicated sensors. [Total Connect attribute removal](https://github.com/home-assistant/core/pull/142625)

### Ukraine Alarm setup

(2025.11-update-2) Starting in 2025.11.2, the Ukraine Alarm integration no longer allows selecting a state during setup. [Ukraine Alarm configuration](https://github.com/home-assistant/core/pull/156183)

### UniFi Protect legacy controls

(2026-11-home-assistant-documentation) Replace the removed HDR mode switch with the HDR mode select and removed UP Sense setting sensors with their matching switches or **Motion sensitivity** number. Repairs list automations and scripts that reference affected entities. [UniFi Protect migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### UniFi Protect minimum version

(2026.9) The integration requires UniFi Protect 7.2.105 or later. Upgrade Protect, then reload the integration. [Minimum version](https://github.com/home-assistant/core/pull/179954)

### UniFi Protect select values

(2026.1) Update automations, scripts, and templates that read or set Protect select entities to use their new snake_case values. For example, use `mechanical` for `Mechanical`, `detections` for `Detections`, `auto_no_leds_on` for `AutoNoLEDsOn`, and `on_when_dark` for `OnWhenDark`. The change also affects HDR mode, doorbell text, and LCD message options. [Select value migration](https://github.com/home-assistant/core/pull/159284)

### UniFi Protect upgrade and authentication

(2025.8) Upgrade Protect to at least 6.0.0 for the Public API. If automatic API key creation fails, including when the account lacks sufficient permissions, reauthenticate with your password and supply an API key manually. [Protect API migration](https://github.com/home-assistant/core/pull/149126)

### UniFi Protect vehicle detection

(2025.12) Move automations from the removed legacy license plate sensor to the **Vehicle Detection Event** entity. It fires after a three-second delay and provides license plate recognition, vehicle type and color, and confidence scores. [Vehicle detection event](https://www.home-assistant.io/integrations/unifiprotect/#vehicle-detection-event)

### UniFi Protect versions and detection events

(2026.8) UniFi Protect now requires version 7.1 or later, and USL smart sensors require 7.2 or later. AI Port diagnostics are removed on upgrade, and detection binary sensors lose `event_score`. Replace score-based conditions and get event IDs and detected types from the new **Motion detection**, **Smart detection**, and **Sound detection** event entities. [Protect compatibility](https://github.com/home-assistant/core/pull/177620) · [USL sensor support](https://www.home-assistant.io/changelogs/#noteworthy-improvements-to-existing-integrations) · [Detection changes](https://github.com/home-assistant/core/pull/174948) · [AI Port removal](https://github.com/home-assistant/core/pull/174378)

### Yale August OAuth migration

(2025.9) Reauthenticate once after upgrading to switch the August integration to the official OAuth API. Open the notification or go to **Settings > Devices & services > August**, choose **Reconfigure**, and complete OAuth sign-in. [August migration](https://github.com/home-assistant/core/pull/151080)

## Energy, meters and charging

### Amber Electric price precision

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, Amber Electric prices can have more than two decimal places. Check automations that compare prices against thresholds chosen for rounded values. [Price precision](https://github.com/home-assistant/core/pull/181157)

### Besen scheduled charging state

(2026-11-home-assistant-documentation) Update comparisons for pending scheduled charging from `canceled` to `scheduled` on the **Charging status** sensor. [Besen migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Bitcoin configuration import

(2026-11-home-assistant-documentation) Existing Bitcoin YAML is imported as a UI entry on the first restart, using `currency` and preserving entity IDs. The removed `display_options` filter means all 21 sensors are created. [Bitcoin migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### DLQ energy sensor unit

(2026.4-update-2) The DLQ `ADD_ELE` energy sensor reports its unit as `kWh` starting in 2026.4.3. [Energy unit](https://github.com/home-assistant/core/pull/168026)

### Enphase Envoy battery device class

(2026.1) Starting in 2026.1.1, some Envoy battery entities use the `energy_storage` device class. [Battery device class](https://github.com/home-assistant/core/pull/160603)

### Flo consumption by device

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, the Flo integration scopes water consumption readings to each Flo device. [Per-device consumption](https://github.com/home-assistant/core/pull/181246)

### Fronius Gen24 firmware compatibility

(2025.5) 2025.5.1 works around a certificate verification problem with Gen24 firmware `1.35.4-1` for existing entries. 2025.5.2 also applies the workaround during new setup. [Existing entries](https://github.com/home-assistant/core/pull/144463) · [New setup](https://github.com/home-assistant/core/pull/144940)

### Growatt V1 output power

(2026.6) Version 2026.6.4 corrects a factor-of-1,000 underreporting of Growatt V1 API `total_output_power`. Recheck thresholds or scaling added to compensate for the old readings. [Growatt output power](https://github.com/home-assistant/core/pull/172474)

### HomeWizard water-flow units

(2025.1) The Water usage sensor changes from `l/min` to `L/min`. Update any unit comparisons and use the generated repair to update the unit for existing long-term statistics.

### Ohme energy sensor removal

(2026.8) Replace the removed Ohme energy sensor in the Energy dashboard and automations with an **Integration – Riemann sum** helper fed by a power sensor. [Ohme sensor removal](https://github.com/home-assistant/core/pull/174664) · [Integration helper](https://www.home-assistant.io/integrations/integration/)

### Powerfox FLOW adapter compatibility

(2025.8) Use Home Assistant 2025.8.2 or later with the Powerfox FLOW adapter to pick up the compatibility fix. [Powerfox FLOW support](https://github.com/home-assistant/core/pull/150429)

### Renault charge limits

(2026.4) Use the Renault battery charge limits to set the minimum and target state of charge, and read the selected mode through the charging settings mode sensor. [Renault](https://www.home-assistant.io/integrations/renault)

### Renault entity discovery

(2025.11) Renault discovery stops creating invalid entities for inferred capabilities. Check entity references against the vehicle's supported capabilities. [Renault discovery change](https://github.com/home-assistant/core/pull/154137)

### SolarEdge device removal without an API key

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.1, you can remove a SolarEdge device from Home Assistant even when the integration has no API key configured. [SolarEdge device removal](https://github.com/home-assistant/core/pull/191373)

### TechnoVE status state

(2025.3) Replace `high_charge_period` with `high_tariff_period` in comparisons against the TechnoVE status sensor.

### Tesla Fleet and Teslemetry route destinations

(2026.7) Route tracker states now derive from the route coordinates and zone membership. Enable the disabled-by-default Destination sensor (`sensor.<vehicle>_destination`) and use its state wherever you previously matched the destination on the route tracker, including reads of Teslemetry's removed `location_name` attribute. [Tesla Fleet](https://github.com/home-assistant/core/pull/172513) · [Teslemetry](https://github.com/home-assistant/core/pull/172514)

### Tesla Fleet OAuth credentials

(2025.1) Tesla Fleet removed its bundled OAuth application credentials. Supply your own application credentials when configuring the integration.

### Teslemetry streamed sensor units

(2026.8) Starting in 2026.8.2, streamed tire pressure and isolation resistance are converted to the units declared by their sensors. Check thresholds that were set using the previous readings. [Teslemetry units](https://github.com/home-assistant/core/pull/177541)

### Tibber quarter-hour electricity prices

(2025.10) `tibber.get_prices` now returns 15-minute prices. Remove reads of `price_level` and update thresholds using `intraday_price_ranking` for its new 0–1 scale. [Tibber pricing change](https://github.com/home-assistant/core/pull/151881)

### Utility Meter resets and state classes

(2026.5-update-2) Starting in 2026.5.3, renaming a utility meter preserves its scheduled `next_reset`. Utility meters also use a compatible `state_class` for device classes that disallow `total_increasing`. [Reset scheduling](https://github.com/home-assistant/core/pull/170957) · [State class](https://github.com/home-assistant/core/pull/170962)

### Watergate Sonic water meter totals

(2026-11-home-assistant-documentation) On firmware with separate meters, **Water meter volume** and **Water meter duration** report positive flow, with reverse flow exposed by separate negative sensors. If lifetime backflow produces a one-time consumption spike after upgrading, correct it with **Adjust a statistic** under **Settings > Tools > Statistics**. [Watergate meter migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Heating, cooling and air quality

### AVM FRITZ!SmartHome climate attributes

(2025.5) Move automations and scripts from the climate entity's extra attributes to dedicated sensors. The deprecated attributes are scheduled for removal in 2025.11. [Climate attribute migration](https://github.com/home-assistant/core/pull/143394)

### BSB-LAN version 1 JSON API

(2026.7) If Home Assistant raises a BSB-LAN repair for a device that only speaks JSON API v1, update the device to firmware that supports JSON API v2. [BSB-LAN firmware requirement](https://github.com/home-assistant/core/pull/172843)

### BSB-Lan water heater mode

(2026.3) Update scripts and automations that match the BSB-Lan water heater operation mode `on` to match `performance`. [BSB-Lan mode change](https://github.com/home-assistant/core/pull/160256)

### Control4 HVAC action states

(2026.2-update-2) Starting in 2026.2.3, the Control4 integration correctly maps the reported HVAC action for multi-stage and idle states. [Control4 HVAC action mapping](https://github.com/home-assistant/core/pull/163222)

### Coolmaster fan mode

(2026.1) Use `medium` in place of `med` when setting or checking the fan mode of a Coolmaster climate entity. [Fan mode change](https://github.com/home-assistant/core/pull/157253)

### Duco ventilation and sensor changes

(2026.5) Duco supports local control of ventilation and monitoring of CO₂ and humidity. Version 2026.5.2 adds target flow level and mode end time sensors and removes temperature sensors, so check dashboards and automations that used those readings. [Duco](https://www.home-assistant.io/integrations/duco) · [New sensors](https://github.com/home-assistant/core/pull/169298) · [Temperature sensor removal](https://github.com/home-assistant/core/pull/170237)

### EcoNet fan mode select values

(2026.6-update-2) Starting in 2026.6.4, the EcoNet fan mode select returns its option as a string. Check numeric comparisons in templates that read the select's value. [EcoNet fan mode value](https://github.com/home-assistant/core/pull/174274)

### Evohome reset controls

(2026-11-home-assistant-documentation) Replace `evohome.reset_system` and the controller climate entity’s **Reset** preset with the controller’s **Reset** button. Replace `evohome.clear_zone_override` with the zone’s **Reset** button. [Evohome migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Flexit Nordic fireplace mode

(2026.9) Replace references to the removed `switch.<device>_fireplace_mode` with `climate.set_preset_mode` on the Flexit Nordic BACnet climate entity. [Fireplace mode migration](https://github.com/home-assistant/core/pull/179272)

```yaml
action: climate.set_preset_mode
target:
  entity_id: climate.flexit
data:
  preset_mode: fireplace
```

### Generic Thermostat cycle timing

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, Generic Thermostat rechecks whether to switch when its minimum cycle time or cooldown expires. [Thermostat timing](https://github.com/home-assistant/core/pull/185221)

### Generic Thermostat tolerance boundaries

(2025.5) The thermostat turns on its target switch only when the measured temperature is strictly outside the target range defined by its tolerances. An exact boundary temperature no longer turns the switch on. [Thermostat threshold change](https://github.com/home-assistant/core/pull/138209)

### Hive alarm control panel

(2025.12) Remove references to the Hive alarm control panel from dashboards and automations. Hive dropped API support for its security products, and the integration removes the entity. [Hive alarm removal](https://github.com/home-assistant/core/pull/156184)

### Hot Spring adapter compatibility

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, the Hot Spring setup flow rejects the Spa Network Adapter (SNA). [Adapter compatibility](https://github.com/home-assistant/core/pull/181261)

### Midea air conditioner capabilities

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.3, Midea air conditioners expose entities only for supported capabilities. Review automations targeting air conditioner entities that disappear after the upgrade. [Midea capability filtering](https://github.com/home-assistant/core/pull/193994)

### myUplink energy log sensors

(2026-11-home-assistant-core-release-notes) Core 2026.11.1 restores the myUplink energy log sensors removed in 2026.11. [Energy log sensor restoration](https://github.com/home-assistant/core/pull/190696)

### NIBE date coil entities

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, NIBE Heat Pump excludes date coils when creating number entities. Review references to number entities that were created from those coils. [NIBE date coil filtering](https://github.com/home-assistant/core/pull/185229)

### NIBE Heat Pump flow units

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, NIBE Heat Pump recognizes `l/min` as a flow sensor unit. [Flow unit mapping](https://github.com/home-assistant/core/pull/181433)

### OmniLogic polling interval

(2026-10-home-assistant-core-release-notes) The OmniLogic integration removes its user-configurable polling interval in 2026.10.1. Review automations that depend on the previously configured refresh cadence. [OmniLogic polling change](https://github.com/home-assistant/core/pull/184380)

### Pentair ScreenLogic state values

(2025.2) Update comparisons for pH and ORP dosing states to `dosing`, `mixing`, and `monitoring`. For climate entities, update `preset_mode` comparisons to `solar`, `solar_preferred`, `heater`, and `dont_change`.

### Plugwise zone profiles and device support

(2025.12-update-2) Plugwise supports Anna P1 and provides a zone profile selector for Adam devices. Version 2025.12.4 reverts the entity category assignment for the thermostat schedule selector. [Plugwise](https://www.home-assistant.io/integrations/plugwise) · [Schedule selector](https://github.com/home-assistant/core/pull/158901)

### Rabbit Air fan preset values

(2026.7) Update state comparisons and action calls that use `Auto`, `Manual`, or `Pollen` to use `auto`, `manual`, or `pollen`. [Rabbit Air preset values](https://github.com/home-assistant/core/pull/172931)

### Roth Touchline climate presets

(2026.4) Update state checks and action data to use `none` for `Normal`, `sleep` for `Night`, `away` for `Holiday`, and `program_1`, `program_2`, or `program_3` for `Pro 1`, `Pro 2`, or `Pro 3` respectively. [Preset migration](https://github.com/home-assistant/core/pull/166390)

### ScreenLogic polling interval

(2026.8) ScreenLogic now polls at a fixed interval and removes its polling interval option. Use Home Assistant's custom polling setup for a different frequency, or call `homeassistant.update_entity` to refresh on demand. [ScreenLogic polling](https://github.com/home-assistant/core/pull/175576) · [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

### SmartThings thermostat automatic mode

(2025.5) Starting in 2025.5.3, SmartThings thermostat `auto` maps to the Home Assistant HVAC mode `heat_cool`. Update automations that compare or select the mapped HVAC mode. [Thermostat mode mapping](https://github.com/home-assistant/core/pull/145098)

### Tado mobile device tracking removal

(2026.3) Tado no longer provides mobile device tracker entities. Update presence automations and templates that depend on those trackers. [Tado change](https://github.com/home-assistant/core/pull/160881)

### VeSync fan mode

(2026.1) Replace `advancedSleep` with `advanced_sleep` in automations and scripts that use this fan mode. [Fan mode change](https://github.com/home-assistant/core/pull/158956)

### VeSync sleep preset rename

(2026.2) Replace `advanced_sleep` with `sleep` in preset state comparisons and calls that select the VeSync preset. [VeSync preset migration](https://github.com/home-assistant/core/pull/160573)

```yaml
actions:
  - action: fan.set_preset_mode
    target:
      entity_id: fan.bedroom_purifier
    data:
      preset_mode: sleep
```

### ViCare temperature differences

(2026-11-home-assistant-core-release-notes) Core 2026.11.2 treats the heating curve shift and domestic hot water hysteresis as temperature differences in kelvin (K). Use temperature differences when setting these values or comparing them in automations. [ViCare temperature units](https://github.com/home-assistant/core/pull/191179)

### Vistapool controller compatibility

(2026.6-update-2) The Vistapool integration monitors and controls compatible AquaRite, Vistapool, Sugar Valley, Poolwatch, Kripsol, and Dagen pool controllers through the Hayward cloud API. Controller state updates arrive by push. [Vistapool](https://www.home-assistant.io/integrations/vistapool)

### ZhongHong fan mode values

(2025.10) Use lowercase fan-mode values in `climate.set_fan_mode` calls and in comparisons against the fan mode of ZhongHong climate entities. [Fan mode change](https://github.com/home-assistant/core/pull/151559)

## Lighting, covers and home control

### AVM FRITZ!SmartHome device registry

(2025.5) The integration merges a physical device's units into one device registry entry. Check automations and scripts that target old device entries, since the merge can remove or replace those entries. [Device registry migration](https://github.com/home-assistant/core/pull/142845)

### AVM FRITZ!SmartHome sub-units without a main device

(2025.7-update-2) Starting in 2025.7.2, the integration handles sub-units reported without their main device. [Sub-unit compatibility](https://github.com/home-assistant/core/pull/148507)

### Cover movement speed

(2026.9) Pass the optional `speed` parameter to `cover.open_cover`, `cover.close_cover`, or `cover.set_cover_position` on covers that support variable speed. [Cover actions](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### devolo Home Control endpoint

(2025.1) The devolo Home Control integration removed the option to override the mydevolo URL.

### Edifier Infrared button mappings

(2026.8) The corrected R2000DB and R2730DB command mappings migrate automatically, including the swapped power and mute commands on the R2730DB. Update scripts and automations that used the incorrect mappings. [Infrared mapping migration](https://github.com/home-assistant/core/pull/177472)

### Fractional TRÅDFRI light transitions

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, TRÅDFRI lights preserve fractional transition durations, such as a `transition` of `0.5` seconds. [TRÅDFRI transition durations](https://github.com/home-assistant/core/pull/185633)

### FRITZ!SmartHome lock sensors

(2026-10-home-assistant-core-release-notes) Core 2026.10.3 corrects swapped readings on the lock and device lock sensors. Check which sensor your automations reference if they were configured around the swapped behavior. [FRITZ!SmartHome lock sensor correction](https://github.com/home-assistant/core/pull/187119)

### FRITZ!SmartHome missing power readings

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, missing power meter values stop producing zero readings. Review automations that used a zero reading to detect that an appliance had stopped. [FRITZ!SmartHome power readings](https://github.com/home-assistant/core/pull/184968)

### FRITZ!SmartHome routine switches

(2026.1) Use switch entities to enable or disable FRITZ! Smart Home routines. Version 2026.1.1 fixes compatibility with older FRITZ!Box models that lack support for these triggers. [FRITZ!SmartHome](https://www.home-assistant.io/integrations/fritzbox) · [Older model compatibility](https://github.com/home-assistant/core/pull/160555)

### Homee illuminance units

(2026.2-update-2) Starting in 2026.2.3, the Homee integration recognizes lux as a measurement unit. [Homee units](https://github.com/home-assistant/core/pull/163180)

### HomeKit Bridge child accessory names

(2025.5) Home Assistant's configured names now take precedence for fan preset switches, media player source switches, power-strip outlets, and stateless programmable trigger switches. Change these names in Home Assistant where applicable. [Accessory naming change](https://github.com/home-assistant/core/pull/142531)

### HomeKit Controller doorbell event type

(2026.7) Starting in 2026.7.1, HomeKit Controller doorbell event entities use the `ring` event type. Update automation filters that match the previous value. [Doorbell event type](https://github.com/home-assistant/core/pull/173621)

### HomematicIP Cloud HmIP-FLC lock state

(2026.5) Version 2026.5.2 corrects the reversed lock state for HmIP-FLC devices. Recheck automations that compensated for the previous polarity. [Lock state correction](https://github.com/home-assistant/core/pull/170159)

### HomematicIP Cloud refused alarm activation

(2026.8-2) Starting in 2026.8.2, the integration reports when an alarm activation request is refused. [Alarm activation reporting](https://github.com/home-assistant/core/pull/179139)

### Hue migration with multi-channel devices

(2026-11-home-assistant-core-release-notes) Use 2026.11.2 or later if a Hue migration fails on multi-channel Zigbee devices. [Hue migration compatibility](https://github.com/home-assistant/core/pull/191719)

### Hyperion 2.1.1 compatibility

(2025.11) Use Home Assistant 2025.11.2 or later with Hyperion 2.1.1. [Hyperion compatibility fix](https://github.com/home-assistant/core/pull/156343)

### LIFX color-temperature argument

(2025.1) Replace `color_temp` and `kelvin` in LIFX action data with `color_temp_kelvin`, for example `color_temp_kelvin: 3500`.

### Lutron Caséta Pico Paddle Remote triggers

(2025.2) 2025.2.1 reverts the device trigger addition for `PaddleSwitchPico`.

### Migrated Hue bridges

(2025.9-update-2) Home Assistant 2025.9.1 adds support for migrated Hue bridges. [Hue bridge support](https://github.com/home-assistant/core/pull/151411)

### Motion Blinds tilt migration

(2025.11) Motion Blinds now uses `0` for fully closed tilt and `100` for fully open tilt. Convert tilt targets with `100 - old` and reverse threshold comparisons, for example change `current_tilt_position > 75` to `< 25`. Swap `cover.open_cover_tilt` and `cover.close_cover_tilt` calls that relied on the previous direction. [Motion Blinds tilt change](https://github.com/home-assistant/core/pull/149777)

### Motion Blinds tilt without position feedback

(2026.4) On blinds that support tilt without reporting the tilt position, open and close tilt operations now jog the slats up or down by a small step. Review automations that expected these operations to move the slats to an endpoint. [Tilt command change](https://github.com/home-assistant/core/pull/164694)

### Nanoleaf touch gesture triggers

(2026-11-home-assistant-documentation) Replace removed Nanoleaf touch device triggers with an `event.received` trigger on the **Touch gesture** event entity and filter on `event_type`. [Nanoleaf migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Overkiz local gateway rediscovery

(2026.8) As of 2026.8.3, rediscovery of an Overkiz local gateway no longer updates its saved host. [Overkiz rediscovery](https://github.com/home-assistant/core/pull/179422)

### Overkiz towel dryer modes

(2025.5) On Atlantic Electrical Towel Dryer devices, Home Assistant's `auto` HVAC mode now selects Overkiz `auto`. Select `prog` as a preset if your automation previously used `auto` to activate the program. [Overkiz mode mapping](https://github.com/home-assistant/core/pull/143243)

### Rituals Perfume Genie sensor states

(2026-11-home-assistant-documentation) Compare **Fill** as a numeric percentage and handle an `unknown` state when a measurement is missing. Use the **Cartridge** binary sensor for cartridge presence, since **Perfume** is `unknown` without a cartridge. [Rituals sensor migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Shelly BLU TRV external temperature

(2025.2) Starting with 2025.2.1, the External Temperature number entity no longer takes its state from the thermostat's current temperature reading.

### Shelly Gas and Shelly Air attribute removals

(2025.10) For Shelly Gas, replace reads of the Gas entity's **Detected** attribute and the Operation entity's **Self test** attribute with the separate **Gas detected** and **Self test** entities. For Shelly Air, use a template entity if you still need the operational hours formerly exposed by **Lamp Life**. [Attribute removals](https://github.com/home-assistant/core/pull/140386)

### Shelly thermostats with inverted relay wiring

(core-changelogs) Shelly climate entities now report heating and cooling correctly when the thermostat's relay output is wired inverted. Review automations or templates that compensate for the old readings. [Shelly](https://www.home-assistant.io/integrations/shelly)

### Shelly Wi-Fi setup over Bluetooth

(2025.12) Configure Wi-Fi on generation 2 and later Shelly devices directly from Home Assistant over Bluetooth. Starting in 2025.12.1, sleeping devices from those generations no longer get a restart button. [Shelly](https://www.home-assistant.io/integrations/shelly) · [Restart button change](https://github.com/home-assistant/core/pull/158047)

### Slide Local position inversion

(2025.10) **Invert position** now also inverts the reported `open` and `closed` states. Review state checks and template covers that compensate for inversion. [Cover state change](https://github.com/home-assistant/core/pull/150418)

### SwitchBot Cloud Plug Mini current units

(2025.7-update-2) 2025.7.2 corrects the unit reported by the Plug Mini current sensor in SwitchBot Cloud. Check templates that convert the sensor’s readings using a fixed unit. [Current unit fix](https://github.com/home-assistant/core/pull/148314)

### Telldus Live YAML import removal

(2026-11-home-assistant-documentation) Remove any remaining `tellduslive:` configuration after upgrading. Existing entries already imported from YAML continue through the UI configuration. [Telldus Live migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Tuya channel child devices

(2026-11-home-assistant-documentation) Multi-channel Tuya devices now put channel entities on separate child devices that inherit the parent area by default. Targeting the parent still includes its channel entities, and templates or cards that depend on the old displayed names need updating. [Tuya device migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Tuya duplicate HVAC modes become presets

(2026.2) For Tuya climate modes moved to presets, change affected automation and script calls from `climate.set_hvac_mode` to `climate.set_preset_mode` and pass the preset name in `preset_mode`. Version 2026.2.1 removes the redundant `off` preset. [Tuya migration](https://github.com/home-assistant/core/pull/160918) · [Off preset fix](https://github.com/home-assistant/core/pull/161040)

### Tuya fan speed at zero

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.4, setting a Tuya fan's speed to `0%` turns the fan off. [Tuya fan behavior](https://github.com/home-assistant/core/pull/181972)

### Tuya sensor units

(2026.6) Units supplied by the Tuya API now take precedence over Home Assistant's defaults. Check unit-sensitive templates and thresholds against the unit the device reports after upgrading. [Tuya unit precedence](https://github.com/home-assistant/core/pull/170338)

### Tuya valve entities

(2026.4) The deprecated switches for controlling Tuya valves were removed. Migrate references to the corresponding valve entities and use valve actions to open or close them. [Tuya valve migration](https://github.com/home-assistant/core/pull/164657)

### Uncalibrated Shelly RPC covers

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, uncalibrated Shelly RPC covers report their state based on their last movement direction. [Shelly cover state](https://github.com/home-assistant/core/pull/185624)

### Velux gateway reboot

(2026.6) Replace the removed `velux.reboot_gateway` action with a press of the gateway's reboot button entity. [Velux reboot change](https://github.com/home-assistant/core/pull/169796)

### Xiaomi Miio explicit targets

(2026-11-home-assistant-documentation) Provide an explicit entity target for `xiaomi_miio` light, switch, and fan actions such as `xiaomi_miio.light_set_scene` and `xiaomi_miio.fan_reset_filter`. Calls without a target now fail validation. [Xiaomi Miio action migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Xiaomi S400 impedance sensors

(2026-11-home-assistant-documentation) Remove the stale `impedance` entity and review references to `impedance_low`, which now reports the actual low-frequency measurement. Use the new `impedance_high` entity for the high-frequency value. [S400 impedance mapping](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Media, notifications and files

### Alexa Devices playback and voice events

(2026.6) Alexa Devices exposes Echo speakers as media players with playback, volume, and mute controls, and exposes voice commands heard by Echo devices as events usable in automations. Starting in 2026.6.4, virtual groups have their event entities removed. [Alexa Devices changes](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations) · [Virtual groups](https://github.com/home-assistant/core/pull/174303)

### Alexa Devices sound selections

(2025.9) The sound list now matches the Alexa mobile app and `variant` is optional. Verify that automations still reference available sounds. [Alexa Devices sounds](https://github.com/home-assistant/core/pull/151317)

### Alexa Devices voice events after reload

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, reloading Alexa Devices no longer replays the last voice command as a voice event. [Alexa Devices event handling](https://github.com/home-assistant/core/pull/192463)

### Bluesound group actions

(2026-11-home-assistant-documentation) Replace the removed `bluesound.join` and `bluesound.unjoin` actions with `media_player.join` and `media_player.unjoin`. [Bluesound action migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Denon AVR stopped playback state

(2026.2-update-2) Starting in 2026.2.1, the Denon AVR integration maps the receiver’s reported `stopped` status when updating the media player state. [Denon AVR state mapping](https://github.com/home-assistant/core/pull/162283)

### forked_daapd media identifiers

(2026.5) Starting in 2026.5.3, forked_daapd returns `media_content_id` as a string. Compare those IDs as strings in templates and automations. [Media ID type](https://github.com/home-assistant/core/pull/171059)

### HDMI-CEC power off

(2026.6) The `turn_off` action on HDMI-CEC switches and media players now sends the standard CEC standby command. To reproduce the former power-off command, use `hdmi_cec.send_command` with keypress `0x44` followed by `0x6c`. [HDMI-CEC standby](https://github.com/home-assistant/core/pull/170206)

### HEOS group validation

(2025.1) Grouping a HEOS media player now raises an exception if any requested member is invalid. Supply valid HEOS players for every group member.

### HEOS queue editing

(2025.5) Use the HEOS integration to add items to the play queue or remove queued items. [HEOS](https://www.home-assistant.io/integrations/heos)

### JVC Projector picture mode and HDR selects

(2026.4) Replace the deprecated picture mode and HDR processing sensors in automations, templates, scripts, and dashboards with `select.jvc_projector_picture_mode` and `select.jvc_projector_hdr_processing`. Home Assistant removes disabled sensors that automations and scripts do not reference, and creates a Repair issue when it detects usage. [JVC migration](https://github.com/home-assistant/core/pull/165194)

### Legacy Telegram notifier removal

(2026-11-home-assistant-documentation) Remove `platform: telegram` from the YAML `notify` configuration and add each chat ID as a Telegram Bot subentry. Use `notify.send_message` with the resulting notify entity for text or the `telegram_bot` actions for photos, documents, and keyboards. [Telegram Bot notifiers](https://www.home-assistant.io/integrations/telegram_bot/#notifiers)

### LG Netcast channel source names

(2026.6-update-2) Starting in 2026.6.3, the LG Netcast source list distinguishes channels with duplicate names. Check source selections in automations that refer to an affected channel by name. [LG Netcast source list](https://github.com/home-assistant/core/pull/173560)

### LG webOS TV off-state handling

(2025.11) An LG webOS TV media player without a turn-on automation trigger now reports `unavailable` when the TV is off. Update automations that match `off` for that configuration. [LG webOS TV state change](https://github.com/home-assistant/core/pull/155164)

### LG webOS TV source clearing

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, the LG webOS TV media player clears its `source` when the active app is absent from the source list. [Source handling](https://github.com/home-assistant/core/pull/181381)

### LG webOS TV volume control

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, LG webOS TV hides the volume-set control when the TV reports it as unsupported. Core 2026.11.3 keeps the control available when the TV speaker is active. [Volume capability check](https://github.com/home-assistant/core/pull/192203) · [TV speaker behavior](https://github.com/home-assistant/core/pull/193694)

### Mealie server requirement

(2025.11) Upgrade Mealie servers to version 2 or later for the Home Assistant integration. [Mealie compatibility](https://github.com/home-assistant/core/pull/153203)

### Media player toggle behavior

(2025.4) The media player toggle action changes in 2025.4. Check automations that call `media_player.toggle` against the new behavior. [Media player toggle change](https://developers.home-assistant.io/blog/2025/03/14/media-player-toggle-adjusted/)

### Media players moving from `standby` to `off`

(2025.8) Change state checks from `standby` to `off` for Android Debug Bridge, Apple TV, Cambridge Audio, LOOKin, Mediaroom, Roku, Snapcast, and PlayStation 4 media players. Custom media-player platforms should move away from the deprecated `STANDBY` state. [Affected integrations](https://www.home-assistant.io/blog/2025/08/06/release-20258/#backward-incompatible-changes) · [Developer deprecation](https://developers.home-assistant.io/blog/2025/07/16/media-player-standby-state-deprecated)

### OneDrive file deletion

(2026.6-update-2) Use the new OneDrive delete action to remove files from OneDrive in an automation. [OneDrive delete action](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Paperless-ngx server requirement

(2026.8) Upgrade the Paperless-ngx server to at least 2.19 before installing this Home Assistant release. The integration also regains compatibility with Paperless-ngx 3.0. [Paperless-ngx compatibility](https://github.com/home-assistant/core/pull/176889)

### Plex client scan

(2025.7) Replace the removed `plex.scan_for_clients` action with `button.press` targeting the Plex Media Server **Scan Clients** button entity. [Plex action removal](https://github.com/home-assistant/core/pull/146608)

### pyLoad API requirement

(2026.4) The pyLoad integration now requires the pyLoad-ng 0.5.0 API. Upgrade pyLoad 0.4.x servers before using them with this release. [pyLoad API change](https://github.com/home-assistant/core/pull/164495)

### SMTP attachments must be readable

(2026-11-home-assistant-documentation) The SMTP notify action fails when an attachment is unreadable. Check paths or include only files that exist before calling the action. [SMTP attachment handling](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### SMTP legacy notify action lifecycle

(2026.8-2) Starting in 2026.8.2, unloading an SMTP integration entry also unloads its legacy notify actions. [SMTP action unload](https://github.com/home-assistant/core/pull/176747)

### Snapcast group removal

(2026.3) Update automations and scripts that target Snapcast group media-player entities or call Snapcast-specific grouping actions. Both have been removed. [Snapcast change](https://github.com/home-assistant/core/pull/160945)

### Spotify device volume support

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, Spotify respects the active playback device's volume-control support. Check the playback device's capabilities if volume control is unavailable. [Spotify volume support](https://github.com/home-assistant/core/pull/192778)

### Squeezebox item IDs

(2025.4-update-2) Starting in 2025.4.3, Squeezebox uses strings for item IDs. Compare these IDs as strings in automations and templates. [Item ID type](https://github.com/home-assistant/core/pull/142793)

### Squeezebox missing media metadata

(2025.5) Starting in 2025.5.3, missing album and artist metadata use `None` in place of the literal string `"None"`. Update templates that check for the string. [Squeezebox metadata change](https://github.com/home-assistant/core/pull/144971)

### Telegram Bot action parameters

(2026.1) Remove undefined parameters from Telegram Bot action data in automations and scripts. Calls now accept only supported parameters. [Notification action parameters](https://www.home-assistant.io/integrations/telegram_bot/#notification-actions)

### Transmission port-forward sensor removal

(2026.4) Starting in 2026.4.1, the Transmission integration no longer provides its port-forward sensor. Update automations and dashboards that reference it. [Sensor removal](https://github.com/home-assistant/core/pull/167269)

### VIZIO app name on non-app inputs

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, VIZIO drops the unknown-app placeholder from `app_name` on non-app inputs. Update templates that use that placeholder to detect those inputs. [VIZIO app name handling](https://github.com/home-assistant/core/pull/181417)

### Xbox entity removals

(2025.11) Xbox removes the **Account tier** and **Gold tenure** sensors and the **In party** and **In multiplayer** binary sensors. Update dashboards and automations that reference these entities. [Xbox entity removal](https://github.com/home-assistant/core/pull/154891)

### Xbox media identifiers and follower counts

(2025.12) The Xbox media browser now supports multiple accounts and uses a new media-source identifier format. Re-select Xbox media in automations and scripts that use saved identifiers. The **Following** and **Followers** sensors now exclude friends from their counts. [Xbox media browser](https://github.com/home-assistant/core/pull/155925) · [Follower counts](https://github.com/home-assistant/core/pull/155536)

## Networks, servers and monitoring

### AdGuard Home HTTPS setup

(2026-11-home-assistant-documentation) If an AdGuard Home server forces HTTPS and setup fails with SSL disabled, remove and re-add the integration with SSL enabled. [HTTPS setup change](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### airOS monitoring and firmware compatibility

(2025.8) Use the airOS integration to obtain device status and metrics from the local airOS API. Firmware 8.7.11 is supported starting in 2025.8.1. [airOS](https://www.home-assistant.io/integrations/airos) · [Firmware support](https://github.com/home-assistant/core/pull/150298)

### airOS version 6 firmware

(2025.10-update-2) Use 2025.10.2 or later for compatibility with airOS devices running version 6 firmware. [airOS firmware compatibility](https://github.com/home-assistant/core/pull/153736)

### AsusWRT device list

(2025.10) Starting in 2025.10.3, the AsusWRT device list is populated only with online clients. [Client filtering](https://github.com/home-assistant/core/pull/154322)

### Asuswrt tracker timestamps

(2025.11) Asuswrt device trackers drop `last_time_reachable`. Use the tracker state object's `last_changed` in automations that need a state-change timestamp. [Asuswrt tracker change](https://github.com/home-assistant/core/pull/154219)

### FRITZ!Box CPU temperature sensor availability

(2026.4-update-2) Starting in 2026.4.3, FRITZ!Box Tools creates a CPU temperature sensor only on devices that support that reading. [Sensor availability](https://github.com/home-assistant/core/pull/167905)

### FRITZ!Box Tools upgrade compatibility

(2026-11-home-assistant-core-release-notes) Core 2026.11.3 handles older FRITZ!Box Tools config entries that lack an SSL option and fixes duplicate unique IDs during switch migration. [Older config entries](https://github.com/home-assistant/core/pull/193670) · [Switch migration](https://github.com/home-assistant/core/pull/185485)

### NUT status values and polling

(2025.5) The status sensor now reports the UPS Display state and separates multiple statuses with commas. The scan interval option was removed and polling defaults to 60 seconds. Use Home Assistant's standard custom polling workflow for a different interval. [Status change](https://github.com/home-assistant/core/pull/141335) · [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

### Omada API compatibility

(2026.3) Use 2026.3.4 or later if your Omada controller is affected by the breaking API changes addressed in that patch. [Omada compatibility fix](https://github.com/home-assistant/core/pull/166206)

### Portainer stack controls and image pruning action

(2026.3) Portainer exposes Docker stack status and container counts as sensors and provides switches to start and stop stacks. Automations can call `portainer.prune_images` to remove unused images. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Proxmox VE migration and reauthentication

(2026.4-update-2) Upgrade to 2026.4.2 or later if the 2026.4 Proxmox VE migration triggered an unexpected reauthentication prompt. [Proxmox VE migration](https://github.com/home-assistant/core/pull/167624)

### Self-hosted Sentry minimum version

(2026.2) Upgrade a self-hosted Sentry server to **20.6.0** or later before updating Home Assistant. The integration now requires the `/envelope` endpoint. [Sentry requirement](https://github.com/home-assistant/core/pull/159415)

### Synology DSM polling

(2025.3) Synology DSM no longer has a scan interval option and polls every 15 minutes by default. Use Home Assistant's standard custom polling workflow to change the interval. [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

### Tailscale hairpinning sensor

(2026.1) Remove references to the retired **Supports hairpinning** binary sensor from dashboards and automations. The Tailscale API no longer tracks the value. [Sensor removal](https://github.com/home-assistant/core/pull/156728)

### UniFi Network device states

(2025.1) Device State sensors now expose lowercase values with underscores for spaces. Update automations, scripts, and templates that match the old values, such as `Connected` to `connected` and `Firmware Mismatch` to `firmware_mismatch`.

### UniFi WAN latency on monitor failure

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, UniFi reports WAN latency as `unknown` when its monitor is unresponsive. Account for that state in latency alerts. [WAN latency handling](https://github.com/home-assistant/core/pull/181809)

### Uptime Kuma 2.0 migration

(2025.10) Home Assistant 2025.10.4 improves migration to Uptime Kuma 2.0.0. [Migration change](https://github.com/home-assistant/core/pull/155055)

### Uptime Kuma minimum version

(2026-11-home-assistant-documentation) Upgrade the Uptime Kuma server to 2.0.0 or later before updating Home Assistant. [Uptime Kuma requirement](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Zabbix 5.0 support

(2025.10) Official compatibility support for Zabbix 5.0 has ended. Existing connections can still work. [Zabbix support change](https://github.com/home-assistant/core/pull/149450)

### Zabbix server compatibility

(2025.1) The Zabbix integration now requires Zabbix 5.0 or later.

## Presence, travel, calendars and other services

### Device tracker battery sensors

(2026.7) Replace reads of the removed `battery_level` tracker attribute with the dedicated battery sensor for iCloud, StarLine, and Tractive devices. [iCloud](https://github.com/home-assistant/core/pull/174117) · [StarLine](https://github.com/home-assistant/core/pull/174118) · [Tractive](https://github.com/home-assistant/core/pull/172756)

### Friendly names for mobile zone states

(2025.11) Companion app updates use the custom zone's friendly name as the `person` and `device_tracker` state in both **Zone Name Only** and **Exact** modes. For `zone.kids_school` named `School`, change state comparisons from `kids_school` to `School`. [Mobile zone state change](https://github.com/home-assistant/core/pull/149453)

### Google Calendar event creation

(2025.7) Replace the removed `google.add_event` action in scripts and automations with `calendar.create_event` and target the relevant calendar entity. [Calendar migration](https://github.com/home-assistant/core/pull/146432)

### Google Maps Travel Time migration

(2025.5) The move to the Routes API removes the `Destination addresses` and `Origin addresses` state attributes. The sensor refreshes every 10 minutes, up from five. [Routes API migration](https://github.com/home-assistant/core/pull/140691)

### GTFS time-zone offset

(2026-11-home-assistant-documentation) GTFS now adjusts agency-local stop times automatically. Remove a manual `offset` that was added to compensate for the difference between the feed and Home Assistant time zones. [GTFS migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### HERE Travel Time polling

(2025.10) Automatic updates now run every 30 minutes per route, up from every five minutes. The HERE Base Plan includes 5,000 free requests per month. [Polling change](https://github.com/home-assistant/core/pull/147222)

### iCloud Reminders default fetch

(2026-11-home-assistant-documentation) The iCloud integration now omits completed reminders from its default fetch. [Reminders behavior](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Jewish Calendar holiday sensor migration

(2025.4) Update Israeli holiday name comparisons to use `Shmini Atzeret, Simchat Torah` for Simchat Torah and `Family Day, Rosh Chodesh` for 30 Shvat. Replace reads of the removed `type_id` state attribute with reads of `type`. [Holiday sensor change](https://github.com/home-assistant/core/pull/137247)

### Local Calendar polling

(2025.6-update-2) 2025.6.1 restores Local Calendar's previous scan interval for event updates. [Local Calendar scan interval](https://github.com/home-assistant/core/pull/146700)

### Nederlandse Spoorwegen route sensors

(2026.1) The former single sensor splits into individual route sensors. Update dashboards and automations to reference the sensor for the route they track. [Nederlandse Spoorwegen](https://www.home-assistant.io/integrations/nederlandse_spoorwegen)

### Nederlandse Spoorwegen timestamp state

(2025.11) The Nederlandse Spoorwegen entity now represents a timestamp. Update scripts and automations that expect its former text representation. [Timestamp entity change](https://github.com/home-assistant/core/pull/154011)

### SleepIQ timer units

(2026.5) Starting in 2026.5.3, the SleepIQ climate and foot warmer timers use minutes. Review timer values that were chosen to compensate for the previous seconds interpretation. [Timer unit correction](https://github.com/home-assistant/core/pull/171013)

### StarLine engine switch attributes

(2026.3) Use the new StarLine binary sensor entities for ignition and autostart in place of the engine switch’s removed `ignition` and `autostart` attributes. [StarLine migration](https://github.com/home-assistant/core/pull/163289)

### Swedish Workday Sundays

(2026-11-home-assistant-documentation) Ordinary Sundays no longer count as Swedish holidays, while named holidays such as Easter Sunday still count. If you included Sunday as a workday and depended on holidays to exclude it, add Sunday to the Workday integration’s excluded days. [Workday migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Traccar Server token migration

(2025.11) Existing Traccar Server entries require a one-time migration from username and password to an API token. Generate a token in the Traccar server's user settings and enter it via **Settings > Devices & services > Traccar Server > Reconfigure**. [Traccar Server authentication change](https://github.com/home-assistant/core/pull/155297)

### Tractive sensor removals

(2026.2) Update automations and scripts that reference Tractive’s `activity`, `calories burned`, or `sleep` sensors. The Tractive API dropped these sensors and the integration removed them. [Tractive removals](https://github.com/home-assistant/core/pull/160089)

## Protocols and connectivity

### Administrator permissions for Z-Wave lock actions

(2026.9) The `zwave_js` actions `set_user`, `delete_user`, `delete_all_users`, `set_credential`, `delete_credential`, and `delete_all_credentials` require an administrator account. [Z-Wave JS permissions](https://github.com/home-assistant/core/pull/177300)

### Bluetooth Auto scanning

(2026.6) Bluetooth adapters and ESPHome proxies now default to **Auto**, which uses active scanning on one scanner at a time when an integration needs it. ESPHome proxies and Shelly scanners previously set to **Active** migrate to **Auto**, and ESPHome proxies set to **Passive** keep that setting. Select **Active** in the adapter or device options under **Settings > Devices & services** if required. [Bluetooth adapters](https://github.com/home-assistant/core/pull/171985) · [ESPHome proxies](https://github.com/home-assistant/core/pull/171996) · [Shelly scanners](https://github.com/home-assistant/core/pull/172008)

### ESPHome Bluetooth firmware requirement

(2025.8) Starting in Home Assistant 2025.8.3, the minimum stable ESPHome firmware version for BLE is 2025.8.0. [ESPHome BLE minimum version](https://github.com/home-assistant/core/pull/150924)

### ESPHome entity IDs

(2025.12) ESPHome now uses Home Assistant’s standard entity ID generation rules. Use the ID shown in Home Assistant when referencing a newly created ESPHome entity. [ESPHome changes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#noteworthy-improvements-to-existing-integrations)

### ESPHome serial proxies

(2026.5) Configure ESPHome's `serial_proxy` component for the UART connected to your device, then select the proxy in the integration's serial port picker, which also lists local USB ports. Denon RS-232 and Russound RIO support these proxies, and custom integrations can migrate from `pyserial` to `serialx` to use them. [Serial proxies](https://www.home-assistant.io/blog/2026/05/06/release-20265/#serial-ports-over-the-network-with-esphome) · [Serial migration](https://developers.home-assistant.io/blog/2026/04/27/pyserial-to-serialx)

### KNX initial expose values

(2026.9) A KNX expose adopts the first value locally for read requests and periodic sends. To transmit it as soon as it is available, enable **Send on initialization** in the KNX panel or set `send_on_init: true` in YAML. [KNX initialization](https://github.com/home-assistant/core/pull/178793)

### KNX telegram history at startup

(2026-10-home-assistant-core-release-notes) Core 2026.10.2 removes the initialization timeout for the KNX SQLite telegram store. Core 2026.10.3 also defers the overall startup timeout while the store initializes. [Store initialization](https://github.com/home-assistant/core/pull/185940) · [Startup timeout](https://github.com/home-assistant/core/pull/186980)

### KNX telegram history migration

(2026.7) Use 2026.7.1 or later to migrate KNX telegram history from 2026.3 or earlier. [KNX history migration fix](https://github.com/home-assistant/core/pull/175396)

### Legacy MQTT JSON light color mode

(2025.3) Remove the deprecated `color_mode` configuration from MQTT JSON lights defined in YAML. Discovery payloads that still include the removed parameters log a warning and continue to configure the light.

### Legacy Z-Wave cover movement states

(2026.3) Starting in 2026.3.3, covers using Multilevel Switch Command Class versions 1–3 omit moving states. Check automations that depend on those states for affected covers. [Z-Wave cover change](https://github.com/home-assistant/core/pull/165909)

### Matter bridge parent links

(2026.8-2) Starting in 2026.8.2, composed devices behind a Matter bridge retain their **Via device** link. [Matter bridge device links](https://github.com/home-assistant/core/pull/179118)

### Matter climate turn-on behavior

(2026-11-home-assistant-documentation) `climate.turn_on` resumes the last supported non-off mode, preserves the mode of an already running device, and activates a separate power switch where the device exposes one. [Matter climate behavior](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Matter concentration sensor units

(2026-11-home-assistant-documentation) New sensors use the reported unit, and existing sensors with convertible units keep their display unit with a corrected value, such as 189 ppb displaying as 0.189 ppm. Review thresholds or change the display unit, and for TVOC in µg/m³ or mg/m³, which moves to the volatile organic compounds device class, relabel without conversion or delete the old statistics in **Settings > Tools > Statistics**. [Matter concentration migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Matter fan automatic mode

(2026.4) Starting in 2026.4.1, a Matter fan in automatic mode can have a null percentage setting. Handle a missing percentage in templates that read this setting. [Matter fan change](https://github.com/home-assistant/core/pull/167279)

### Matter lock users and credentials

(2026.4) Open **Manage lock** on a Matter lock's device page to add, edit, or remove users with a PIN and either full or one-time access. Matter actions let scripts and automations create and remove users, set and clear PIN or RFID credentials, and query lock capabilities. [Matter lock manager](https://www.home-assistant.io/blog/2026/04/01/release-20264/#matter-lock-manager)

### Matter nitrogen dioxide sensor metadata

(2025.9) Starting in 2025.9.2, Matter nitrogen dioxide sensors have no device class. Update any filters that relied on their previous device class. [Matter sensor change](https://github.com/home-assistant/core/pull/151782)

### Matter thermostat temperature offsets

(2026-10-home-assistant-core-release-notes) In 2026.10.1, the supported range for `TemperatureOffset` depends on the device's Thermostat cluster revision. Check the supported range before reusing the same offset across devices. [Matter thermostat offset ranges](https://github.com/home-assistant/core/pull/180517)

### Matter tilt-only covers

(2026-11-home-assistant-documentation) For a Matter cover that only tilts, use `cover.open_cover_tilt`, `cover.close_cover_tilt`, `cover.stop_cover_tilt`, and `cover.toggle_cover_tilt` in place of the ordinary movement actions. [Matter cover migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### More vacuum battery properties removed

(2026.8) Replace reads of the vacuum entity's `battery_level` with its separate battery sensor for LG ThinQ, Neato, Romy, Shark IQ, SwitchBot Cloud, Template, TP-Link, and Xiaomi Miio. [Vacuum battery migration](https://www.home-assistant.io/changelogs/#backward-incompatible-changes)

### MQTT certificate migration

(2026.6-update-2) Use 2026.6.1 or later if MQTT config entry migration fails because the certificate files are missing. MQTT now creates the files before migrating the entry. [MQTT certificate migration](https://github.com/home-assistant/core/pull/173087)

### MQTT default entity IDs

(2026.4) Replace the removed `object_id` option in MQTT YAML or discovery payloads with `default_entity_id`, including the entity domain in the suggested ID. Discovery ignores legacy `object_id` values and continues processing the payload. [MQTT option removal](https://github.com/home-assistant/core/pull/164460)

```yaml
mqtt:
  sensor:
    - name: Workshop temperature
      state_topic: workshop/temperature
      default_entity_id: sensor.workshop_temperature
```

### MQTT device registry identifiers

(2026-11-home-assistant-documentation) Supply `unique_id` on an MQTT entity to use its `device` configuration. Without it, that configuration is ignored, including `via_device` entries that previously created a registry device. [MQTT device configuration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### MQTT lock reset payloads

(2025.10) Starting in 2025.10.2, a reset payload changes an MQTT lock's state to `unknown`. [MQTT lock reset](https://github.com/home-assistant/core/pull/153647)

### MQTT payload encoding

(2026-11-home-assistant-core-release-notes) Core 2026.11.1 validates MQTT payload encodings and handles unknown encodings on receipt. Check custom encoding names when upgrading an MQTT configuration. [MQTT encoding validation](https://github.com/home-assistant/core/pull/190539)

### Private BLE Device IRK requirement

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, the Private BLE Device setup flow requires the device's Identity Resolving Key (IRK). [IRK requirement](https://github.com/home-assistant/core/pull/181969)

### Self-referencing MQTT device discovery

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, MQTT discovery ignores a `via_device` value that points back to the same device. Use the upstream device's identifier when specifying a parent device. [MQTT discovery parent validation](https://github.com/home-assistant/core/pull/192776)

### Shelly Matter covers without a tilt reading

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, the Matter integration creates the cover entity for Shelly devices even when the tilt attribute is null. [Shelly Matter cover setup](https://github.com/home-assistant/core/pull/182042)

### Z-Wave adapter migration and discovery

(2025.10) Starting in 2025.10.1, Z-Wave can migrate a USB adapter connection to a socket connection with the same Home ID. Discovery of a Z-Wave adapter now configures the add-on through the config flow. [USB-to-socket migration](https://github.com/home-assistant/core/pull/153522) · [Adapter discovery](https://github.com/home-assistant/core/pull/153575)

### Z-Wave controller recovery

(2025.5-update-2) 2025.5.2 fixes the stored unique ID after a controller reset. 2025.5.3 also corrects the configuration entry's unique ID during controller migration and after restoring an NVM backup. [Controller reset](https://github.com/home-assistant/core/pull/144813) · [Controller migration](https://github.com/home-assistant/core/pull/145185) · [NVM restore](https://github.com/home-assistant/core/pull/145221)

### Z-Wave cover movement states

(2026.4-update-2) Starting in 2026.4.3, Z-Wave uses current position and cover capabilities to determine movement state. Check automations that run when a cover starts opening or closing after upgrading. [Cover state change](https://github.com/home-assistant/core/pull/168096)

### Z-Wave device availability and USB migration

(2025.7) Starting in 2025.7.4, entities of Z-Wave devices marked dead remain available. USB migration now includes a confirmation step. [Entity availability](https://github.com/home-assistant/core/pull/148611) · [USB migration](https://github.com/home-assistant/core/pull/149243)

### Z-Wave endpoint child devices

(2026-11-home-assistant-documentation) Labeled or grouped non-root endpoints in the Z-Wave JS device database now appear as child devices. Parent-device targets still cover those entities, and the redundant endpoint-2 slat cover is removed for Fibaro FGR223 and Shelly Qubino Wave Shutter QNSH-001P10. [Z-Wave endpoint migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Z-Wave entity defaults

(2025.6) 2025.6.2 disables Indicator Command Class entities by default and disables the idle notification button. [Indicator entities](https://github.com/home-assistant/core/pull/147018) · [Idle notification button](https://github.com/home-assistant/core/pull/147026)

### Z-Wave fan speed percentages

(2026.3) Review exact fan speed comparisons after upgrading. A Z-Wave fan speed previously reported as 67% can now report as 66%. [Z-Wave fan percentages](https://github.com/home-assistant/core/pull/163093)

### Z-Wave idle notification state

(2026.1-update-2) Starting in 2026.1.1, Z-Wave excludes the idle notification state when creating notification binary sensors. [Idle notification sensors](https://github.com/home-assistant/core/pull/160604)

### Z-Wave Installer panel removal

(2026.4) The hidden YAML-enabled Z-Wave Installer panel has been removed. Use Z-Wave JS UI in the Z-Wave app for its functionality. [Z-Wave panel removal](https://github.com/home-assistant/core/pull/165388)

### Z-Wave JS server minimum versions

(2026.7) Core 2026.7 requires schema 49. Update to at least Z-Wave JS app 1.4.0, Z-Wave JS UI Docker 11.19.1, or standalone `zwave-js-server` 3.9.0, according to your installation. [Z-Wave JS requirements](https://github.com/home-assistant/core/pull/173309)

### Z-Wave JS server minimums

(2026-11-home-assistant-documentation) Home Assistant 2026.11 requires Z-Wave JS app 1.9.0, Z-Wave JS UI 11.24.2, or standalone `zwave-js-server` 3.11.0 or later, depending on the installation. [Z-Wave JS requirements](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Z-Wave server requirements

(2025.8) Upgrade to `zwave-js-server` 3.2.1 or later (schema 44). The minimum versions are 0.20.0 for the Z-Wave JS add-on, 4.8.0 for the Z-Wave JS UI add-on, and 10.11.0 for the Z-Wave JS UI Docker image. [Server requirements](https://github.com/home-assistant/core/pull/149616)

### ZBT radio config entry identifiers

(2026.5-update-2) Version 2026.5.2 migrates the unique IDs for ZBT-1 and ZBT-2 to their hardware serial numbers. [Serial-number migration](https://github.com/home-assistant/core/pull/169879)

### ZHA cover attributes

(2025.10) Remove references to `target_lift_position` and `target_tilt_position` on ZHA cover entities. [Cover attribute removal](https://github.com/home-assistant/core/pull/142534)

### ZHA event identifiers

(2025.5) Starting in 2025.5.2, ZHA strips the `_CLIENT` suffix from event `unique_id` values. Update event filters and templates that match suffixed IDs. [ZHA identifier change](https://github.com/home-assistant/core/pull/145006)

### ZHA group devices

(2026-11-home-assistant-documentation) ZHA groups with group entities now get their own devices. Retarget automations that selected the coordinator to the group device or entity, and assign an explicit area if the group previously relied on the coordinator’s area. [ZHA group migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Weather, measurements and other entities

### 1-Wire raw values

(2025.9) The deprecated `raw_value` attribute has been removed. Update templates and automations that read it. [1-Wire attribute removal](https://github.com/home-assistant/core/pull/150112)

### 17TRACK state attributes

(2025.5) Replace references to removed 17TRACK state attributes with the dedicated sensors. [17TRACK attribute removal](https://github.com/home-assistant/core/pull/142622)

### AirNow reporting station radius

(2026.8) The AirNow API no longer uses a station radius. The integration removes the option and discards saved radius values during migration. [AirNow radius removal](https://github.com/home-assistant/core/pull/176740)

### Aquacell stale readings

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, Aquacell sensors become `unavailable` when their data goes stale. Account for that state in templates and automations that consume their readings. [Aquacell availability](https://github.com/home-assistant/core/pull/185762)

### Certificate Expiry error attribute

(2026.6) The certificate sensor's `error` attribute now returns `None` when there is no error. In Jinja, replace comparisons to the string `"None"` with `is none`. [Certificate Expiry attribute](https://github.com/home-assistant/core/pull/170878)

### Configurator deprecation

(2026.9) The Configurator integration is deprecated. [Configurator deprecation](https://developers.home-assistant.io/blog/2026/08/31/deprecate-configurator)

### Counter units

(2025.1) 1-Wire and RFXtrx counters now report no unit of measurement. Review templates and customizations that expect the `count` unit.

### Custom polling interval removal

(2026-11-home-assistant-documentation) Control4 now polls every five seconds, and Hive, Keenetic NDMS2 Router, Kraken, Plaato, and Risco use their integration defaults. For a custom Control4 schedule, disable integration polling in system options and call `homeassistant.update_entity` from a time-based automation. [Polling changes](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### Discovery flows that create entries immediately

(2025.11) Starting in 2025.11.2, a discovery flow that creates a config entry immediately skips the discovery event. Automations listening for `config_entry_discovered` no longer trigger when those flows create the entry. [Discovery event change](https://github.com/home-assistant/core/pull/155753)

### GPSD sensor attributes

(2025.3) The main GPSD sensor's deprecated state attributes have been removed. Use the dedicated sensors introduced in 2024.9 in automations and templates.

### Hddtemp deprecation rollback

(2025.7) The `hddtemp` integration's deprecation was reverted in 2025.7.2. [Deprecation rollback](https://github.com/home-assistant/core/pull/148482)

### IMGW-PIB flood entities

(2025.2) The flood alarm and flood warning binary sensors and their two level sensors were removed after the API stopped providing the data.

### IronOS uptime sensor

(2026.6) The uptime sensor now reports the timestamp when the soldering iron started. Update templates or dashboard logic that expects elapsed seconds. [IronOS uptime](https://github.com/home-assistant/core/pull/169699)

### Kelvin-only light color temperature

(2026.3) Replace mired `color_temp` action data with `color_temp_kelvin`, using a Kelvin value. Templates reading light state attributes should use `color_temp_kelvin`, `min_color_temp_kelvin`, and `max_color_temp_kelvin` in place of `color_temp`, `kelvin`, `min_mireds`, and `max_mireds`. [Light changes](https://github.com/home-assistant/core/pull/161777)

```yaml
actions:
  - action: light.turn_on
    target:
      entity_id: light.kitchen
    data:
      color_temp_kelvin: 3000
```

### LCN carbon dioxide sensor metadata

(2025.4-update-2) Starting in 2025.4.2, the LCN CO₂ sensor declares a carbon dioxide device class and a unit of measurement. [LCN sensor metadata](https://github.com/home-assistant/core/pull/142320)

### Met Office DataHub migration

(2025.6) Sign up for DataHub’s Global spot dataset and give the integration a new API key. The free 360-call daily quota is sufficient. The weather entity now supplies hourly forecasts at one-hour intervals. Migrate references to `visibility` and `visibility_distance` to the single `visibility` sensor, which reports meters, and update consumers of the former daily and three-hourly sensors or the removed `Site ID`, `Site name`, and `Sensor ID` attributes. [Met Office migration](https://www.home-assistant.io/blog/2025/06/11/release-20256/#backward-incompatible-changes)

### Micro-unit encoding

(2025.9) Update exact unit comparisons and downstream exports such as InfluxDB to use the Greek small letter mu (`μ`, U+03BC) in `μSv/h`, `μS/cm`, `μV`, `μg/ft³`, `μg/m³`, `μmol/s⋅m²`, `μg`, and `μs`. [Encoding change](https://github.com/home-assistant/core/pull/144853)

### Météo-France weather conditions

(2025.4-update-2) In 2025.4.4, Météo-France recognizes additional API states and changes the Home Assistant weather condition reported for `Ciel clair`. Check comparisons for clear-sky conditions in weather automations. [New API states](https://github.com/home-assistant/core/pull/143137) · [Condition mapping](https://github.com/home-assistant/core/pull/143198)

### Network scanner device trackers

(2026-11-home-assistant-documentation) Network-scanning trackers always get a registry device, and new trackers start disabled. Enable the trackers you want to use, and expect renamed trackers to display the device name as a prefix. [Tracker migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### NINA alert attribute removal

(2026-11-home-assistant-documentation) Use `nina.get_details` for `description`, `recommended_actions`, and the full `affected_areas` list. Use sensors for `headline`, `sender`, `severity`, `web` (**More information URL**), `sent`, `start`, `expires`, and the shortened affected areas list. [NINA attribute replacements](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### pilight disabled

(2026.5) The pilight integration is disabled in this release because its library relies on `setuptools.pkg_resources`, which was removed in setuptools 82.0.0. [pilight compatibility](https://github.com/home-assistant/core/pull/167760)

### REST response and request compatibility

(2025.7) In 2025.7.2, REST sensors honor the response charset in `Content-Type`, REST Basic authentication handles UTF-8 credentials, and support for non-primitive REST query parameters is restored. [Response charset](https://github.com/home-assistant/core/pull/148223) · [Basic authentication](https://github.com/home-assistant/core/pull/148225) · [Query parameters](https://github.com/home-assistant/core/pull/148286)

### Template fan error and unknown states

(2026.3) A template fan’s `state` template yields `unavailable` on a syntax error and `unknown` when it returns `None`. A syntax error in the `percentage` template yields a `None` percentage, so numeric comparisons may need to handle a missing value. [Template fan behavior](https://github.com/home-assistant/core/pull/162328)

### Tomorrow.io locations as subentries

(2026-11-home-assistant-documentation) Existing locations migrate to subentries grouped by API key, with a device for each location. Change the nowcast timestep through **Reconfigure** on the location. [Tomorrow.io migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

### WeatherFlow statistics reset timestamps

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, WeatherFlow stops updating `last_reset` on every device report. [WeatherFlow reset timestamp](https://github.com/home-assistant/core/pull/186141)

### WeatherFlow Tempest battery percentage

(2026.3-update-2) WeatherFlow Tempest stations now report battery level as a percentage. Review thresholds in automations that use this reading. [WeatherFlow](https://www.home-assistant.io/integrations/weatherflow)

### Zeroconf discovery field removal

(2026.7) Third-party discovery clients must tolerate the absence of `requires_api_password` in the `_home-assistant._tcp` mDNS announcement. [Zeroconf announcement](https://github.com/home-assistant/core/pull/173090)
