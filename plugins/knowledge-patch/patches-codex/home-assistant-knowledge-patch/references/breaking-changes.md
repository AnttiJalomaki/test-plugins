# Breaking Changes and Migrations

## 1-Wire raw values

(2025.9)

The deprecated `raw_value` attribute has been removed. Update templates and automations that read it. [1-Wire attribute removal](https://github.com/home-assistant/core/pull/150112)

## 17TRACK state attributes

(2025.5)

Replace references to removed 17TRACK state attributes with the dedicated sensors. [17TRACK attribute removal](https://github.com/home-assistant/core/pull/142622)

## AdGuard Home HTTPS setup

(2026-11-home-assistant-documentation)

If an AdGuard Home server forces HTTPS and setup fails with SSL disabled, remove and re-add the integration with SSL enabled. [HTTPS setup change](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## AirNow reporting station radius

(2026.8)

The AirNow API no longer uses a station radius. The integration removes the option and discards saved radius values during migration. [AirNow radius removal](https://github.com/home-assistant/core/pull/176740)

## airOS monitoring and firmware compatibility

(2025.8)

Use the airOS integration to obtain device status and metrics from the local airOS API. Firmware 8.7.11 is supported starting in 2025.8.1. [airOS](https://www.home-assistant.io/integrations/airos) · [Firmware support](https://github.com/home-assistant/core/pull/150298)

## Alexa Devices sound selections

(2025.9)

The sound list now matches the Alexa mobile app and `variant` is optional. Verify that automations still reference available sounds. [Alexa Devices sounds](https://github.com/home-assistant/core/pull/151317)

## Amber Electric price precision

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.1, Amber Electric prices can have more than two decimal places. Check automations that compare prices against thresholds chosen for rounded values. [Price precision](https://github.com/home-assistant/core/pull/181157)

## Anglian Water account number

(2025.12)

The Anglian Water integration tracks smart-meter water use and costs. Starting in 2025.12.1, the configuration entry requires an account number. [Anglian Water](https://www.home-assistant.io/integrations/anglian_water) · [Account number requirement](https://github.com/home-assistant/core/pull/157939)

## Aquacell stale readings

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.2, Aquacell sensors become `unavailable` when their data goes stale. Account for that state in templates and automations that consume their readings. [Aquacell availability](https://github.com/home-assistant/core/pull/185762)

## AsusWRT device list

(2025.10)

Starting in 2025.10.3, the AsusWRT device list is populated only with online clients. [Client filtering](https://github.com/home-assistant/core/pull/154322)

## Asuswrt tracker timestamps

(2025.11)

Asuswrt device trackers drop `last_time_reachable`. Use the tracker state object's `last_changed` in automations that need a state-change timestamp. [Asuswrt tracker change](https://github.com/home-assistant/core/pull/154219)

## AVM FRITZ!SmartHome climate attributes

(2025.5)

Move automations and scripts from the climate entity's extra attributes to dedicated sensors. The deprecated attributes are scheduled for removal in 2025.11. [Climate attribute migration](https://github.com/home-assistant/core/pull/143394)

## AVM FRITZ!SmartHome device registry

(2025.5)

The integration merges a physical device's units into one device registry entry. Check automations and scripts that target old device entries, since the merge can remove or replace those entries. [Device registry migration](https://github.com/home-assistant/core/pull/142845)

## AVM FRITZ!SmartHome sub-units without a main device

(2025.7-update-2)

Starting in 2025.7.2, the integration handles sub-units reported without their main device. [Sub-unit compatibility](https://github.com/home-assistant/core/pull/148507)

## Besen scheduled charging state

(2026-11-home-assistant-documentation)

Update comparisons for pending scheduled charging from `canceled` to `scheduled` on the **Charging status** sensor. [Besen migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Bitcoin configuration import

(2026-11-home-assistant-documentation)

Existing Bitcoin YAML is imported as a UI entry on the first restart, using `currency` and preserving entity IDs. The removed `display_options` filter means all 21 sensors are created. [Bitcoin migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Bluesound group actions

(2026-11-home-assistant-documentation)

Replace the removed `bluesound.join` and `bluesound.unjoin` actions with `media_player.join` and `media_player.unjoin`. [Bluesound action migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Bond host retention

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, the Bond integration keeps its known host address while Zeroconf continues to announce the device at that address. [Bond host retention](https://github.com/home-assistant/core/pull/181975)

## Bosch SHC child lock entity availability

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, Bosch SHC creates a child lock switch only for devices that expose `ChildProtection`. [Bosch SHC child lock filtering](https://github.com/home-assistant/core/pull/184908)

## BSB-LAN version 1 JSON API

(2026.7)

If Home Assistant raises a BSB-LAN repair for a device that only speaks JSON API v1, update the device to firmware that supports JSON API v2. [BSB-LAN firmware requirement](https://github.com/home-assistant/core/pull/172843)

## BSB-Lan water heater mode

(2026.3)

Update scripts and automations that match the BSB-Lan water heater operation mode `on` to match `performance`. [BSB-Lan mode change](https://github.com/home-assistant/core/pull/160256)

## Certificate Expiry error attribute

(2026.6)

The certificate sensor's `error` attribute now returns `None` when there is no error. In Jinja, replace comparisons to the string `"None"` with `is none`. [Certificate Expiry attribute](https://github.com/home-assistant/core/pull/170878)

## Coolmaster fan mode

(2026.1)

Use `medium` in place of `med` when setting or checking the fan mode of a Coolmaster climate entity. [Fan mode change](https://github.com/home-assistant/core/pull/157253)

## Counter units

(2025.1)

1-Wire and RFXtrx counters now report no unit of measurement. Review templates and customizations that expect the `count` unit.

## Custom polling interval removal

(2026-11-home-assistant-documentation)

Control4 now polls every five seconds, and Hive, Keenetic NDMS2 Router, Kraken, Plaato, and Risco use their integration defaults. For a custom Control4 schedule, disable integration polling in system options and call `homeassistant.update_entity` from a time-based automation. [Polling changes](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Device registry ownership

(2026.8)

A registry device belongs to one config entry and at most one subentry. Upgrades automatically split devices previously shared across integrations and move entities to the appropriate device. Review automations that target the old device ID directly and follow any repair that appears. [Device migration](https://www.home-assistant.io/changelogs/#a-cleaner-way-to-handle-your-devices) · [Device registry API](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)

## Device tracker battery sensors

(2026.7)

Replace reads of the removed `battery_level` tracker attribute with the dedicated battery sensor for iCloud, StarLine, and Tractive devices. [iCloud](https://github.com/home-assistant/core/pull/174117) · [StarLine](https://github.com/home-assistant/core/pull/174118) · [Tractive](https://github.com/home-assistant/core/pull/172756)

## devolo Home Control endpoint

(2025.1)

The devolo Home Control integration removed the option to override the mydevolo URL.

## DLQ energy sensor unit

(2026.4-update-2)

The DLQ `ADD_ELE` energy sensor reports its unit as `kWh` starting in 2026.4.3. [Energy unit](https://github.com/home-assistant/core/pull/168026)

## DoorBird event entity IDs

(2026-11-home-assistant-documentation)

DoorBird doorbell and motion events now carry the matching last-ring or last-motion image entity in `entity_id`. Other DoorBird events omit the field, so update any automation reading it. [DoorBird event data](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Duco ventilation and sensor changes

(2026.5)

Duco supports local control of ventilation and monitoring of CO₂ and humidity. Version 2026.5.2 adds target flow level and mode end time sensors and removes temperature sensors, so check dashboards and automations that used those readings. [Duco](https://www.home-assistant.io/integrations/duco) · [New sensors](https://github.com/home-assistant/core/pull/169298) · [Temperature sensor removal](https://github.com/home-assistant/core/pull/170237)

## EcoNet fan mode select values

(2026.6-update-2)

Starting in 2026.6.4, the EcoNet fan mode select returns its option as a string. Check numeric comparisons in templates that read the select's value. [EcoNet fan mode value](https://github.com/home-assistant/core/pull/174274)

## Ecovacs mower area units

(2025.5)

Starting in 2025.5.3, the Ecovacs mower `total_stats_area` sensor reports square meters again. Review templates and dashboards that interpret the reading. [Mower area unit change](https://github.com/home-assistant/core/pull/145380)

## Edifier Infrared button mappings

(2026.8)

The corrected R2000DB and R2730DB command mappings migrate automatically, including the swapped power and mute commands on the R2730DB. Update scripts and automations that used the incorrect mappings. [Infrared mapping migration](https://github.com/home-assistant/core/pull/177472)

## EDL21 dependency compatibility

(2026-10-home-assistant-core-release-notes)

Core 2026.10.3 constrains `bitstring` to versions below 5 because of a `pysml` incompatibility. Respect the `bitstring<5` constraint when managing dependencies for an EDL21 installation. [EDL21 dependency constraint](https://github.com/home-assistant/core/pull/186985)

## Enphase Envoy battery device class

(2026.1)

Starting in 2026.1.1, some Envoy battery entities use the `energy_storage` device class. [Battery device class](https://github.com/home-assistant/core/pull/160603)

## ESPHome Bluetooth firmware requirement

(2025.8)

Starting in Home Assistant 2025.8.3, the minimum stable ESPHome firmware version for BLE is 2025.8.0. [ESPHome BLE minimum version](https://github.com/home-assistant/core/pull/150924)

## ESPHome entity IDs

(2025.12)

ESPHome now uses Home Assistant’s standard entity ID generation rules. Use the ID shown in Home Assistant when referencing a newly created ESPHome entity. [ESPHome changes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#noteworthy-improvements-to-existing-integrations)

## Evohome reset controls

(2026-11-home-assistant-documentation)

Replace `evohome.reset_system` and the controller climate entity’s **Reset** preset with the controller’s **Reset** button. Replace `evohome.clear_zone_override` with the zone’s **Reset** button. [Evohome migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Flo consumption by device

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.1, the Flo integration scopes water consumption readings to each Flo device. [Per-device consumption](https://github.com/home-assistant/core/pull/181246)

## forked_daapd media identifiers

(2026.5)

Starting in 2026.5.3, forked_daapd returns `media_content_id` as a string. Compare those IDs as strings in templates and automations. [Media ID type](https://github.com/home-assistant/core/pull/171059)

## Fractional TRÅDFRI light transitions

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, TRÅDFRI lights preserve fractional transition durations, such as a `transition` of `0.5` seconds. [TRÅDFRI transition durations](https://github.com/home-assistant/core/pull/185633)

## Friendly names for mobile zone states

(2025.11)

Companion app updates use the custom zone's friendly name as the `person` and `device_tracker` state in both **Zone Name Only** and **Exact** modes. For `zone.kids_school` named `School`, change state comparisons from `kids_school` to `School`. [Mobile zone state change](https://github.com/home-assistant/core/pull/149453)

## FRITZ!Box Tools upgrade compatibility

(2026-11-home-assistant-core-release-notes)

Core 2026.11.3 handles older FRITZ!Box Tools config entries that lack an SSL option and fixes duplicate unique IDs during switch migration. [Older config entries](https://github.com/home-assistant/core/pull/193670) · [Switch migration](https://github.com/home-assistant/core/pull/185485)

## FRITZ!SmartHome missing power readings

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, missing power meter values stop producing zero readings. Review automations that used a zero reading to detect that an appliance had stopped. [FRITZ!SmartHome power readings](https://github.com/home-assistant/core/pull/184968)

## Fronius Gen24 firmware compatibility

(2025.5)

2025.5.1 works around a certificate verification problem with Gen24 firmware `1.35.4-1` for existing entries. 2025.5.2 also applies the workaround during new setup. [Existing entries](https://github.com/home-assistant/core/pull/144463) · [New setup](https://github.com/home-assistant/core/pull/144940)

## Fujitsu FGLair fan-off mode

(2025.7)

Starting in 2025.7.4, the Fujitsu FGLair integration includes fan off among its supported fan modes. [Fan modes](https://github.com/home-assistant/core/pull/149277)

## Gardena Bluetooth activation reason

(2026.8)

The valve's `activation_reason` sensor now uses a fixed set of values. Update automations, scripts, and templates that compare its state against the former free-form text. [Activation reason change](https://github.com/home-assistant/core/pull/177187)

## Gardena Bluetooth watering timestamp

(2026.5)

Replace references to the **Finish watering** binary sensor with the new sensor entity, which reports the expected end time as a timestamp. [Entity migration](https://github.com/home-assistant/core/pull/169476)

## Generic Thermostat tolerance boundaries

(2025.5)

The thermostat turns on its target switch only when the measured temperature is strictly outside the target range defined by its tolerances. An exact boundary temperature no longer turns the switch on. [Thermostat threshold change](https://github.com/home-assistant/core/pull/138209)

## Google Maps Travel Time migration

(2025.5)

The move to the Routes API removes the `Destination addresses` and `Origin addresses` state attributes. The sensor refreshes every 10 minutes, up from five. [Routes API migration](https://github.com/home-assistant/core/pull/140691)

## GPSD sensor attributes

(2025.3)

The main GPSD sensor's deprecated state attributes have been removed. Use the dedicated sensors introduced in 2024.9 in automations and templates.

## Growatt power and energy sensor statistics

(2025.12)

Starting in 2025.12.3, Growatt power and energy sensors declare a `state_class` for Recorder statistics. [Growatt sensor metadata](https://github.com/home-assistant/core/pull/158705)

## Growatt V1 output power

(2026.6)

Version 2026.6.4 corrects a factor-of-1,000 underreporting of Growatt V1 API `total_output_power`. Recheck thresholds or scaling added to compensate for the old readings. [Growatt output power](https://github.com/home-assistant/core/pull/172474)

## GTFS time-zone offset

(2026-11-home-assistant-documentation)

GTFS now adjusts agency-local stop times automatically. Remove a manual `offset` that was added to compensate for the difference between the feed and Home Assistant time zones. [GTFS migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Hddtemp deprecation rollback

(2025.7)

The `hddtemp` integration's deprecation was reverted in 2025.7.2. [Deprecation rollback](https://github.com/home-assistant/core/pull/148482)

## HDMI-CEC power off

(2026.6)

The `turn_off` action on HDMI-CEC switches and media players now sends the standard CEC standby command. To reproduce the former power-off command, use `hdmi_cec.send_command` with keypress `0x44` followed by `0x6c`. [HDMI-CEC standby](https://github.com/home-assistant/core/pull/170206)

## HEOS group validation

(2025.1)

Grouping a HEOS media player now raises an exception if any requested member is invalid. Supply valid HEOS players for every group member.

## HERE Travel Time polling

(2025.10)

Automatic updates now run every 30 minutes per route, up from every five minutes. The HERE Base Plan includes 5,000 free requests per month. [Polling change](https://github.com/home-assistant/core/pull/147222)

## Hisense Matter dry and fan modes

(2026.4-update-2)

Starting in 2026.4.2, supported Hisense air conditioners expose dry and fan modes through Matter. [Hisense climate modes](https://github.com/home-assistant/core/pull/167282)

## Hive alarm control panel

(2025.12)

Remove references to the Hive alarm control panel from dashboards and automations. Hive dropped API support for its security products, and the integration removes the entity. [Hive alarm removal](https://github.com/home-assistant/core/pull/156184)

## Home Connect alarm clock entity

(2025.10)

Update references to the Home Connect Alarm clock time entity to use the number entity. The time entity was removed. [Entity removal](https://github.com/home-assistant/core/pull/152188)

## Home Connect configuration entries

(2025.3)

You can now configure only one Home Connect entry. Appliances linked to that account share the entry.

## Home Connect power entities

(2025.2)

Some appliances can lose their power entity when the Home Connect API omits the power setting.

## Home Connect program and option keys

(2025.3)

Program switches are deprecated, and switches or program select entities may disappear when the corresponding program key is missing from `aiohomeconnect`. Actions reject undocumented program and option keys, so report missing keys upstream and include integration or device diagnostics for missing programs.

## Home Connect program entities

(2025.4)

Starting in 2025.4.4, Home Connect creates the active and selected program entities only for appliances that provide programs. [Program entity creation](https://github.com/home-assistant/core/pull/143185)

## Home Connect washer spin speeds

(2025.3)

The washer spin-speed options gained 900 RPM in 2025.3.2 and 700 RPM in 2025.3.4.

## HomeKit Bridge child accessory names

(2025.5)

Home Assistant's configured names now take precedence for fan preset switches, media player source switches, power-strip outlets, and stateless programmable trigger switches. Change these names in Home Assistant where applicable. [Accessory naming change](https://github.com/home-assistant/core/pull/142531)

## HomeKit Controller doorbell event type

(2026.7)

Starting in 2026.7.1, HomeKit Controller doorbell event entities use the `ring` event type. Update automation filters that match the previous value. [Doorbell event type](https://github.com/home-assistant/core/pull/173621)

## HomematicIP Cloud HmIP-FLC lock state

(2026.5)

Version 2026.5.2 corrects the reversed lock state for HmIP-FLC devices. Recheck automations that compensated for the previous polarity. [Lock state correction](https://github.com/home-assistant/core/pull/170159)

## HomematicIP Cloud refused alarm activation

(2026.8-2)

Starting in 2026.8.2, the integration reports when an alarm activation request is refused. [Alarm activation reporting](https://github.com/home-assistant/core/pull/179139)

## HomeWizard water-flow units

(2025.1)

The Water usage sensor changes from `l/min` to `L/min`. Update any unit comparisons and use the generated repair to update the unit for existing long-term statistics.

## Hot Spring polling interval

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, Home Assistant polls the spa every 60 seconds. [Hot Spring polling](https://github.com/home-assistant/core/pull/182150)

## HTML5 push notifications

(2026.5)

The HTML5 integration now exposes notification events and an entity action named `html5.send_message`. [HTML5 changes](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

## Husqvarna Automower BLE setup PIN

(2025.9)

Enter the mower’s PIN when setting up the Bluetooth integration. [Automower BLE setup](https://github.com/home-assistant/core/pull/135440)

## Husqvarna Automower calendar event names

(2025.8)

Update exact-match checks on calendar summaries to account for the new device-name prefix. [Calendar summaries](https://github.com/home-assistant/core/pull/147405)

## iCloud Reminders default fetch

(2026-11-home-assistant-documentation)

The iCloud integration now omits completed reminders from its default fetch. [Reminders behavior](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## IMGW-PIB flood entities

(2025.2)

The flood alarm and flood warning binary sensors and their two level sensors were removed after the API stopped providing the data.

## InfluxDB 1.x reconfiguration

(2026.5-update-2)

Use 2026.5.2 or later to reconfigure a connection to InfluxDB 1.x. [InfluxDB reconfiguration](https://github.com/home-assistant/core/pull/170448)

## iRobot connection options

(2026-11-home-assistant-documentation)

The Roomba and Braava integration now keeps a persistent connection and removes **Continuous** and **Delay**. The iRobot app uses the cloud while Home Assistant holds the connection. [iRobot connection change](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## IronOS uptime sensor

(2026.6)

The uptime sensor now reports the timestamp when the soldering iron started. Update templates or dashboard logic that expects elapsed seconds. [IronOS uptime](https://github.com/home-assistant/core/pull/169699)

## Jewish Calendar holiday sensor migration

(2025.4)

Update Israeli holiday name comparisons to use `Shmini Atzeret, Simchat Torah` for Simchat Torah and `Family Day, Rosh Chodesh` for 30 Shvat. Replace reads of the removed `type_id` state attribute with reads of `type`. [Holiday sensor change](https://github.com/home-assistant/core/pull/137247)

## JVC Projector picture mode and HDR selects

(2026.4)

Replace the deprecated picture mode and HDR processing sensors in automations, templates, scripts, and dashboards with `select.jvc_projector_picture_mode` and `select.jvc_projector_hdr_processing`. Home Assistant removes disabled sensors that automations and scripts do not reference, and creates a Repair issue when it detects usage. [JVC migration](https://github.com/home-assistant/core/pull/165194)

## Kelvin-only light color temperature

(2026.3)

Replace mired `color_temp` action data with `color_temp_kelvin`, using a Kelvin value. Templates reading light state attributes should use `color_temp_kelvin`, `min_color_temp_kelvin`, and `max_color_temp_kelvin` in place of `color_temp`, `kelvin`, `min_mireds`, and `max_mireds`. [Light changes](https://github.com/home-assistant/core/pull/161777)

```yaml
actions:
  - action: light.turn_on
    target:
      entity_id: light.kitchen
    data:
      color_temp_kelvin: 3000
```

## KNX scenes activated from the bus

(2025.9)

KNX scene entities now update their state when activated externally over the bus. State-based automations can therefore also react to activations outside Home Assistant. [KNX scene updates](https://github.com/home-assistant/core/pull/151218)

## KNX telegram history migration

(2026.7)

Use 2026.7.1 or later to migrate KNX telegram history from 2026.3 or earlier. [KNX history migration fix](https://github.com/home-assistant/core/pull/175396)

## La Marzocco gateway firmware

(2025.5)

The integration now requires gateway firmware v5, which dropped local communication. Review automations that use the missing steam and coffee boiler temperatures, shot timer, scale, steam temperature number, or prebrew and preinfusion numbers. Starting in 2025.5.3, the integration also marks the backflush binary sensor as unsupported on the GS3 MP. [Gateway firmware migration](https://github.com/home-assistant/core/pull/142098) · [GS3 MP backflush](https://github.com/home-assistant/core/pull/145406)

## Legacy MQTT JSON light color mode

(2025.3)

Remove the deprecated `color_mode` configuration from MQTT JSON lights defined in YAML. Discovery payloads that still include the removed parameters log a warning and continue to configure the light.

## Legacy Telegram notifier removal

(2026-11-home-assistant-documentation)

Remove `platform: telegram` from the YAML `notify` configuration and add each chat ID as a Telegram Bot subentry. Use `notify.send_message` with the resulting notify entity for text or the `telegram_bot` actions for photos, documents, and keyboards. [Telegram Bot notifiers](https://www.home-assistant.io/integrations/telegram_bot/#notifiers)

## LG Netcast channel source names

(2026.6-update-2)

Starting in 2026.6.3, the LG Netcast source list distinguishes channels with duplicate names. Check source selections in automations that refer to an affected channel by name. [LG Netcast source list](https://github.com/home-assistant/core/pull/173560)

## LG webOS TV off-state handling

(2025.11)

An LG webOS TV media player without a turn-on automation trigger now reports `unavailable` when the TV is off. Update automations that match `off` for that configuration. [LG webOS TV state change](https://github.com/home-assistant/core/pull/155164)

## LIFX color-temperature argument

(2025.1)

Replace `color_temp` and `kelvin` in LIFX action data with `color_temp_kelvin`, for example `color_temp_kelvin: 3500`.

## LIFX pulse effect color temperature

(2026.3-update-2)

The `lifx.effect_pulse` action now rejects the mired `color_temp` argument. Pass the equivalent Kelvin value as `color_temp_kelvin`. [Pulse effect migration](https://github.com/home-assistant/core/pull/161848)

```yaml
actions:
  - action: lifx.effect_pulse
    target:
      entity_id: light.living_room
    data:
      color_temp_kelvin: 4000
```

## Litter-Robot night-light mode

(2026.4)

The deprecated Litter-Robot 4 night-light mode switch has been removed. Change automations and scripts to select the mode using the replacement select entity. [Night-light switch removal](https://github.com/home-assistant/core/pull/165636)

## Lutron Caséta Pico Paddle Remote triggers

(2025.2)

2025.2.1 reverts the device trigger addition for `PaddleSwitchPico`.

## Matter climate turn-on behavior

(2026-11-home-assistant-documentation)

`climate.turn_on` resumes the last supported non-off mode, preserves the mode of an already running device, and activates a separate power switch where the device exposes one. [Matter climate behavior](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Matter concentration sensor units

(2026-11-home-assistant-documentation)

New sensors use the reported unit, and existing sensors with convertible units keep their display unit with a corrected value, such as 189 ppb displaying as 0.189 ppm. Review thresholds or change the display unit, and for TVOC in µg/m³ or mg/m³, which moves to the volatile organic compounds device class, relabel without conversion or delete the old statistics in **Settings > Tools > Statistics**. [Matter concentration migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Matter fan automatic mode

(2026.4)

Starting in 2026.4.1, a Matter fan in automatic mode can have a null percentage setting. Handle a missing percentage in templates that read this setting. [Matter fan change](https://github.com/home-assistant/core/pull/167279)

## Matter firmware updates with identical version strings

(2026.3-update-2)

Starting in 2026.3.3, the Matter integration detects firmware updates even when the displayed version string matches the installed version. [Matter firmware detection](https://github.com/home-assistant/core/pull/165509)

## Matter nitrogen dioxide sensor metadata

(2025.9)

Starting in 2025.9.2, Matter nitrogen dioxide sensors have no device class. Update any filters that relied on their previous device class. [Matter sensor change](https://github.com/home-assistant/core/pull/151782)

## Matter thermostat temperature offsets

(2026-10-home-assistant-core-release-notes)

In 2026.10.1, the supported range for `TemperatureOffset` depends on the device's Thermostat cluster revision. Check the supported range before reusing the same offset across devices. [Matter thermostat offset ranges](https://github.com/home-assistant/core/pull/180517)

## Matter tilt-only covers

(2026-11-home-assistant-documentation)

For a Matter cover that only tilts, use `cover.open_cover_tilt`, `cover.close_cover_tilt`, `cover.stop_cover_tilt`, and `cover.toggle_cover_tilt` in place of the ordinary movement actions. [Matter cover migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Matter valves at zero percent

(2025.8)

Use the Close command for a Matter valve at 0%. The 2025.8.3 fix accounts for the Open command rejecting `TargetLevel=0`. [Matter valve commands](https://github.com/home-assistant/core/pull/150922)

## Matter water heater off mode

(2026.4-update-2)

Use 2026.4.1 or later if you control a Matter water heater using its off mode. This release corrects how the integration handles that mode. [Water heater off mode](https://github.com/home-assistant/core/pull/167286)

## Mealie server requirement

(2025.11)

Upgrade Mealie servers to version 2 or later for the Home Assistant integration. [Mealie compatibility](https://github.com/home-assistant/core/pull/153203)

## Meater cook states

(2025.7)

Update state checks to lowercase snake_case, such as `Not Started` to `not_started` or `Ready For Resting` to `ready_for_resting`. Replace `OVERCOOK!` with `overcooked`. [Meater state mapping](https://www.home-assistant.io/blog/2025/07/02/release-20257/#backward-incompatible-changes)

## Media player toggle behavior

(2025.4)

The media player toggle action changes in 2025.4. Check automations that call `media_player.toggle` against the new behavior. [Media player toggle change](https://developers.home-assistant.io/blog/2025/03/14/media-player-toggle-adjusted/)

## Media players moving from `standby` to `off`

(2025.8)

Change state checks from `standby` to `off` for Android Debug Bridge, Apple TV, Cambridge Audio, LOOKin, Mediaroom, Roku, Snapcast, and PlayStation 4 media players. Custom media-player platforms should move away from the deprecated `STANDBY` state. [Affected integrations](https://www.home-assistant.io/blog/2025/08/06/release-20258/#backward-incompatible-changes) · [Developer deprecation](https://developers.home-assistant.io/blog/2025/07/16/media-player-standby-state-deprecated)

## Met Office DataHub migration

(2025.6)

Sign up for DataHub’s Global spot dataset and give the integration a new API key. The free 360-call daily quota is sufficient. The weather entity now supplies hourly forecasts at one-hour intervals. Migrate references to `visibility` and `visibility_distance` to the single `visibility` sensor, which reports meters, and update consumers of the former daily and three-hourly sensors or the removed `Site ID`, `Site name`, and `Sensor ID` attributes. [Met Office migration](https://www.home-assistant.io/blog/2025/06/11/release-20256/#backward-incompatible-changes)

## Micro-unit encoding

(2025.9)

Update exact unit comparisons and downstream exports such as InfluxDB to use the Greek small letter mu (`μ`, U+03BC) in `μSv/h`, `μS/cm`, `μV`, `μg/ft³`, `μg/m³`, `μmol/s⋅m²`, `μg`, and `μs`. [Encoding change](https://github.com/home-assistant/core/pull/144853)

## Miele filling-level statistics

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.1, Miele filling-level sensors declare a `state_class`, making them eligible for long-term statistics. [Miele sensor state class](https://github.com/home-assistant/core/pull/181093)

## Miele hob plate states

(2025.7)

Update automations and templates to compare the new state strings. Levels `0` through `18` become `plate_step_0` through `plate_step_18`, codes `110` and `220` become `plate_step_warm`, and codes `117`, `118`, and `217` become `plate_step_boost`. [Miele state mapping](https://www.home-assistant.io/blog/2025/07/02/release-20257/#backward-incompatible-changes)

## Modbus delays and temperature bounds

(2025.9)

Starting in 2025.9.2, Modbus accepts `delay` values greater than 1 and fractional `min_temp` and `max_temp` values for Modbus lights. [Modbus delay](https://github.com/home-assistant/core/pull/151832) · [Temperature bounds](https://github.com/home-assistant/core/pull/151833)

## Modbus message wait

(2025.10)

Use 2025.10.2 or later for the configured `message_wait_milliseconds` delay to take effect. [Modbus delay fix](https://github.com/home-assistant/core/pull/153709)

## Motion Blinds tilt migration

(2025.11)

Motion Blinds now uses `0` for fully closed tilt and `100` for fully open tilt. Convert tilt targets with `100 - old` and reverse threshold comparisons, for example change `current_tilt_position > 75` to `< 25`. Swap `cover.open_cover_tilt` and `cover.close_cover_tilt` calls that relied on the previous direction. [Motion Blinds tilt change](https://github.com/home-assistant/core/pull/149777)

## Motion Blinds tilt without position feedback

(2026.4)

On blinds that support tilt without reporting the tilt position, open and close tilt operations now jog the slats up or down by a small step. Review automations that expected these operations to move the slats to an endpoint. [Tilt command change](https://github.com/home-assistant/core/pull/164694)

## MQTT certificate migration

(2026.6-update-2)

Use 2026.6.1 or later if MQTT config entry migration fails because the certificate files are missing. MQTT now creates the files before migrating the entry. [MQTT certificate migration](https://github.com/home-assistant/core/pull/173087)

## MQTT client certificate keys

(2025.4)

Starting in 2025.4.2, MQTT client setup accepts elliptic-curve certificate keys. [Client certificate setup](https://github.com/home-assistant/core/pull/142698)

## MQTT default entity IDs

(2026.4)

Replace the removed `object_id` option in MQTT YAML or discovery payloads with `default_entity_id`, including the entity domain in the suggested ID. Discovery ignores legacy `object_id` values and continues processing the payload. [MQTT option removal](https://github.com/home-assistant/core/pull/164460)

```yaml
mqtt:
  sensor:
    - name: Workshop temperature
      state_topic: workshop/temperature
      default_entity_id: sensor.workshop_temperature
```

## MQTT device registry identifiers

(2026-11-home-assistant-documentation)

Supply `unique_id` on an MQTT entity to use its `device` configuration. Without it, that configuration is ignored, including `via_device` entries that previously created a registry device. [MQTT device configuration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## MQTT device tracker overrides

(2026.3-update-2)

Use 2026.3.2 or later if you override MQTT device tracker values through JSON state attributes. This release fixes those overrides for trackers without a reset. [MQTT device tracker fix](https://github.com/home-assistant/core/pull/165529)

## MQTT Fan and Siren value templates

(2026.6-update-2)

Use 2026.6.1 or later when configuring a value template in an MQTT Fan or Siren subentry through the UI. [MQTT subentry template fix](https://github.com/home-assistant/core/pull/172980)

## MQTT JSON light color mode at startup

(2026.4-update-2)

MQTT lights using the JSON schema initialize their color mode correctly in 2026.4.2. Version 2026.4.4 also fixes restoration of a null color mode at startup. [Color mode initialization](https://github.com/home-assistant/core/pull/167429) · [Startup restoration](https://github.com/home-assistant/core/pull/168608)

## MQTT lock reset payloads

(2025.10)

Starting in 2025.10.2, a reset payload changes an MQTT lock's state to `unknown`. [MQTT lock reset](https://github.com/home-assistant/core/pull/153647)

## MQTT number bounds

(2025.4)

Starting in 2025.4.2, an MQTT number's `max` can equal its `min`. [Number configuration validation](https://github.com/home-assistant/core/pull/142522)

## MQTT payload encoding

(2026-11-home-assistant-core-release-notes)

Core 2026.11.1 validates MQTT payload encodings and handles unknown encodings on receipt. Check custom encoding names when upgrading an MQTT configuration. [MQTT encoding validation](https://github.com/home-assistant/core/pull/190539)

## MQTT publish templates and empty payloads

(2025.2)

Replace `topic_template` and `payload_template` with `topic` and `payload`, which accept templates in automations and scripts. Starting with 2025.2.1, omitting `payload` sends an empty payload.

```yaml
actions:
  - action: mqtt.publish
    data:
      topic: "home/living_room/temperature"
      payload: "{{ states('sensor.living_room_temperature') }}"
```

## MQTT sensors with empty units

(2025.7)

Starting in 2025.7.3, MQTT sensors ignore an empty `unit_of_measurement` string. [MQTT sensor units](https://github.com/home-assistant/core/pull/149006)

## Music Assistant built-in player entity

(2025.4)

Starting in 2025.4.1, the Music Assistant integration skips media-player entity creation for its built-in player. [Built-in player change](https://github.com/home-assistant/core/pull/142192)

## myUplink energy log sensors

(2026-11-home-assistant-core-release-notes)

Core 2026.11.1 restores the myUplink energy log sensors removed in 2026.11. [Energy log sensor restoration](https://github.com/home-assistant/core/pull/190696)

## myUplink SMO20 priority

(2026-11-home-assistant-core-release-notes)

Core 2026.11.2 adds a priority sensor for myUplink SMO20 devices. [SMO20 priority sensor](https://github.com/home-assistant/core/pull/192061)

## Nanoleaf touch gesture triggers

(2026-11-home-assistant-documentation)

Replace removed Nanoleaf touch device triggers with an `event.received` trigger on the **Touch gesture** event entity and filter on `event_type`. [Nanoleaf migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Nederlandse Spoorwegen timestamp state

(2025.11)

The Nederlandse Spoorwegen entity now represents a timestamp. Update scripts and automations that expect its former text representation. [Timestamp entity change](https://github.com/home-assistant/core/pull/154011)

## Ness Alarm polling interval

(2026.3-update-2)

Starting in 2026.3.1, the Ness Alarm integration polls every five seconds. [Ness Alarm polling change](https://github.com/home-assistant/core/pull/164835)

## Network scanner device trackers

(2026-11-home-assistant-documentation)

Network-scanning trackers always get a registry device, and new trackers start disabled. Enable the trackers you want to use, and expect renamed trackers to display the device name as a prefix. [Tracker migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## NIBE date coil entities

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, NIBE Heat Pump excludes date coils when creating number entities. Review references to number entities that were created from those coils. [NIBE date coil filtering](https://github.com/home-assistant/core/pull/185229)

## NIBE heat pump binary coil mappings

(2025.7-update-2)

Starting in 2025.7.2, the NIBE Heat Pump integration handles binary coils that use non-default mappings. [Binary coil compatibility](https://github.com/home-assistant/core/pull/148354)

## NIBE Heat Pump flow units

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.2, NIBE Heat Pump recognizes `l/min` as a flow sensor unit. [Flow unit mapping](https://github.com/home-assistant/core/pull/181433)

## NINA alert attribute removal

(2026-11-home-assistant-documentation)

Use `nina.get_details` for `description`, `recommended_actions`, and the full `affected_areas` list. Use sensors for `headline`, `sender`, `severity`, `web` (**More information URL**), `sent`, `start`, `expires`, and the shortened affected areas list. [NINA attribute replacements](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Nord Pool quarter-hour intervals

(2025.10)

Use 2025.10.1 or later for corrected Nord Pool handling of 15-minute intervals. [Interval fix](https://github.com/home-assistant/core/pull/153350)

## NUT status values and polling

(2025.5)

The status sensor now reports the UPS Display state and separates multiple statuses with commas. The scan interval option was removed and polling defaults to 60 seconds. Use Home Assistant's standard custom polling workflow for a different interval. [Status change](https://github.com/home-assistant/core/pull/141335) · [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

## Ohme energy sensor removal

(2026.8)

Replace the removed Ohme energy sensor in the Energy dashboard and automations with an **Integration – Riemann sum** helper fed by a power sensor. [Ohme sensor removal](https://github.com/home-assistant/core/pull/174664) · [Integration helper](https://www.home-assistant.io/integrations/integration/)

## Omada API compatibility

(2026.3)

Use 2026.3.4 or later if your Omada controller is affected by the breaking API changes addressed in that patch. [Omada compatibility fix](https://github.com/home-assistant/core/pull/166206)

## OmniLogic polling interval

(2026-10-home-assistant-core-release-notes)

The OmniLogic integration removes its user-configurable polling interval in 2026.10.1. Review automations that depend on the previously configured refresh cadence. [OmniLogic polling change](https://github.com/home-assistant/core/pull/184380)

## ONVIF continuous PTZ

(2026.6)

Calling `onvif.ptz` with `continuous_duration: 0` leaves the camera moving until it receives a separate Stop command. Supply a positive duration in seconds if the action should stop the movement automatically. [ONVIF continuous movement](https://github.com/home-assistant/core/pull/163173)

## ONVIF preset movement speed

(2025.11)

`GoToPreset` now leaves the movement speed unset by default. Put `speed: 0.5` in the action data to preserve the previous default. [ONVIF speed change](https://github.com/home-assistant/core/pull/149636)

## OpenEVSE manual override

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, requesting the current manual override state leaves that state in place. Automations can repeat the same request without toggling the override. [OpenEVSE override behavior](https://github.com/home-assistant/core/pull/185257)

## Opower grid exports and compensation

(2025.5)

Opower separates grid exports and export compensation from consumption and cost. In the Energy dashboard, add `Opower {utility name} elec {account number} return` under **Return to grid** and use `Opower {utility name} elec {account number} compensation` to track the credit. [Opower export statistics](https://github.com/home-assistant/core/pull/135258)

## OralB state values

(2025.11)

Update state and attribute comparisons to use underscores in the affected OralB values. Toothbrush states use `flight_menu`, `selection_menu`, `final_test`, and `pcb_test`, modes use `daily_clean`, `gum_care`, `tongue_cleaning`, `super_sensitive`, and `deep_clean`, pressure uses `power_button_pressed` and `button_pressed`, and sectors use `no_sector` and `sector_1` through `sector_4`. [OralB state change](https://github.com/home-assistant/core/pull/153605)

## Overkiz towel dryer modes

(2025.5)

On Atlantic Electrical Towel Dryer devices, Home Assistant's `auto` HVAC mode now selects Overkiz `auto`. Select `prog` as a preset if your automation previously used `auto` to activate the program. [Overkiz mode mapping](https://github.com/home-assistant/core/pull/143243)

## Paperless-ngx server requirement

(2026.8)

Upgrade the Paperless-ngx server to at least 2.19 before installing this Home Assistant release. The integration also regains compatibility with Paperless-ngx 3.0. [Paperless-ngx compatibility](https://github.com/home-assistant/core/pull/176889)

## Parts per billion for sulfur dioxide

(2026.2)

Sulfur dioxide sensors and number entities accept `ppb` as a unit of measurement. [Sulfur dioxide units](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

## Pentair ScreenLogic state values

(2025.2)

Update comparisons for pH and ORP dosing states to `dosing`, `mixing`, and `monitoring`. For climate entities, update `preset_mode` comparisons to `solar`, `solar_preferred`, `heater`, and `dont_change`.

## Plex client scan

(2025.7)

Replace the removed `plex.scan_for_clients` action with `button.press` targeting the Plex Media Server **Scan Clients** button entity. [Plex action removal](https://github.com/home-assistant/core/pull/146608)

## Portainer SSL verification setting

(2026.3)

Starting in 2026.3.2, Portainer respects its configured SSL verification setting. [Portainer SSL fix](https://github.com/home-assistant/core/pull/165079)

## Private BLE Device IRK requirement

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, the Private BLE Device setup flow requires the device's Identity Resolving Key (IRK). [IRK requirement](https://github.com/home-assistant/core/pull/181969)

## Prometheus water heater metrics

(2025.12)

The Prometheus integration now exports metrics for entities in the `water_heater` domain. [Prometheus](https://www.home-assistant.io/integrations/prometheus)

## Proximity distance measurement

(2025.3)

Proximity now measures distance to the edge of each monitored zone, accounting for its radius. Review thresholds based on distance to the zone center.

## pyLoad API requirement

(2026.4)

The pyLoad integration now requires the pyLoad-ng 0.5.0 API. Upgrade pyLoad 0.4.x servers before using them with this release. [pyLoad API change](https://github.com/home-assistant/core/pull/164495)

## Rabbit Air fan preset values

(2026.7)

Update state comparisons and action calls that use `Auto`, `Manual`, or `Pollen` to use `auto`, `manual`, or `pollen`. [Rabbit Air preset values](https://github.com/home-assistant/core/pull/172931)

## Rachio calendar event addresses

(2025.6)

Starting in 2025.6.2, Rachio calendar events omit address information. Update templates or automations that read it from the event. [Rachio event change](https://github.com/home-assistant/core/pull/145896)

## Rain Bird device migration

(2025.7-update-2)

2025.7.4 fixes a migration that could create extra Rain Bird devices. [Device migration fix](https://github.com/home-assistant/core/pull/149078)

## Relative brightness in LIFX actions

(2025.7-update-2)

Starting in 2025.7.4, `lifx.set_state` correctly applies relative brightness changes from `brightness_step` and `brightness_step_pct`. [Brightness step fix](https://github.com/home-assistant/core/pull/149217)

## Removed and disabled integrations

(2025.1)

DTE Energy Bridge, Simulated, and Stookalert have been removed. Use Stookwijzer for the information previously provided by Stookalert.

(2025.5)

The Oncue by Kohler integration has been removed. The new Rehlko integration monitors Kohler generators enabled for Rehlko Energy Management. [Rehlko](https://www.home-assistant.io/integrations/rehlko)

(2025.6)

Replace RTSPtoWebRTC with the go2rtc integration when upgrading to 2025.6. [Integration removal](https://www.home-assistant.io/blog/2025/06/11/release-20256/#farewell-to-the-following)

(2025.7)

JuiceNet was removed after its API shut down. Update dashboards and automations that depend on its entities. [Integration removal](https://www.home-assistant.io/blog/2025/07/02/release-20257/#farewell-to-the-following)

(2025.9)

Remove Uonet+ Vulcan from your configuration and update automations that depend on its entities. The integration was removed after upstream API and policy changes. [Removed integration](https://www.home-assistant.io/blog/2025/09/03/release-20259/#farewell-to-the-following)

(2025.11)

Vultr, IBM Watson IoT Platform, and Plum Lightpad have been removed from Home Assistant. [Removed integrations](https://www.home-assistant.io/blog/2025/11/05/release-202511/#farewell-to-the-following)

(2025.12)

Dominos Pizza and Flick Electric are removed. Bluetooth Tracker, CUPS, Decora, dlib Face Detect, dlib Face Identify, Eddystone Temperature, GStreamer, Keyboard, LIRC, Pandora, Raspberry Pi Camera, SMS, Snips, and TensorFlow are removed because they are incompatible with supported installation methods. [Integration removals](https://www.home-assistant.io/blog/2025/12/03/release-202512/#farewell-to-the-following)

(2026.4)

BMW Connected Drive / Mini Connected, Duke Energy, and Tfiac have been removed. EU-registered BMW vehicles can use the separate CarData custom integration. [Integration removals](https://www.home-assistant.io/blog/2026/04/01/release-20264/#farewell-to-the-following) · [CarData integration](https://github.com/kvanbiesen/bmw-cardata-ha)

(2026.5)

LANnouncer has been removed. Migrate any remaining notification actions that target it to another notification integration. [LANnouncer removal](https://www.home-assistant.io/blog/2026/05/06/release-20265/#farewell-to-the-following)

(2026.5)

The pilight integration is disabled in this release because its library relies on `setuptools.pkg_resources`, which was removed in setuptools 82.0.0. [pilight compatibility](https://github.com/home-assistant/core/pull/167760)

(2026.6)

The legacy Konnected.io integration is removed. Flash Konnected hardware with ESPHome firmware to keep using it in Home Assistant. [Konnected migration guide](https://support.konnected.io/migrating-from-konnected-legacy-home-assistant-integration-to-esphome)

(2026.7)

Use Matrix to connect to Gitter now that the standalone integration is removed. This release also removes Acer projector, Ampio Smog, ATEN Rack PDU, Avi-on, BeeWi SmartClim, BlinkStick, Clementine, Dovado, ELIQ Online, Greenwave Reality, Logentries, Microsoft Face and its Detect and Identify integrations, MS Teams, Mycroft, SCSGate, ThermoWorks Smoke, Tikteck, UniFi LED, and Watson TTS. [Integration removals](https://www.home-assistant.io/blog/2026/07/01/release-20267/#farewell-to-the-following)

(2026.8)

Permobil and Volvo On Call were removed. Permobil's API was deprecated. For supported vehicles, set up the Volvo integration. [Removed integrations](https://www.home-assistant.io/changelogs/#farewell-to-the-following)

(2026.9)

The VLC integration for direct audio hardware access has been removed. Use the VLC via Telnet integration for network control. [VLC removal](https://www.home-assistant.io/blog/2026/09/02/release-20269/#farewell-to-the-following)

(2026.9)

The Configurator integration is deprecated. [Configurator deprecation](https://developers.home-assistant.io/blog/2026/08/31/deprecate-configurator)

## Removed vacuum attributes

(2025.2)

Replace references to Ecovacs main-brush, side-brush, and filter lifespan attributes with the dedicated sensors. Litter-Robot vacuum entities also drop extra attributes that were migrated to sensor entities.

## Renault entity discovery

(2025.11)

Renault discovery stops creating invalid entities for inferred capabilities. Check entity references against the vehicle's supported capabilities. [Renault discovery change](https://github.com/home-assistant/core/pull/154137)

## Reolink Duo lens sub-devices

(2026.7)

Reolink Duo PoE and Duo WiFi camera and motion/AI sensor entities are now attached to individual lens sub-devices. Retarget automations that selected those entities through the parent camera device. [Reolink device migration](https://github.com/home-assistant/core/pull/173037)

## Reolink password length

(2025.4)

Reolink passwords are limited to 31 characters. If an existing password is longer, the integration starts a reauthentication flow that asks you to change it. [Reolink password limit](https://github.com/home-assistant/core/pull/140789)

## Reolink Wi-Fi signal thresholds

(2025.8)

Update thresholds for the Wi-Fi signal sensor to use dBm. The new range is −85 to −30 dBm, with old bar values 0 through 4 corresponding roughly to −85, −75, −65, −55, and −45 dBm. [Wi-Fi signal units](https://github.com/home-assistant/core/pull/149191)

## Repeated Nest turn-on calls

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, `climate.turn_on` is idempotent for Nest thermostats, so an automation can call it repeatedly without changing the result. [Nest turn-on behavior](https://github.com/home-assistant/core/pull/182086)

## Resume a paused Home Connect appliance

(2025.7)

Starting in 2025.7.2, use the Resume command button when a supported Home Connect appliance is paused. [Resume button](https://github.com/home-assistant/core/pull/148512)

## Rituals Perfume Genie sensor states

(2026-11-home-assistant-documentation)

Compare **Fill** as a numeric percentage and handle an `unknown` state when a measurement is missing. Use the **Cartridge** binary sensor for cartridge presence, since **Perfume** is `unknown` without a cartridge. [Rituals sensor migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Roborock action and fan-speed validation

(2026.4-update-2)

Starting in 2026.4.2, actions unavailable on newer Roborock devices raise `ServiceNotSupported`. Version 2026.4.4 also validates fan speed requests, so use a speed supported by the target device. [Unsupported actions](https://github.com/home-assistant/core/pull/167470) · [Fan speed validation](https://github.com/home-assistant/core/pull/168623)

## Roth Touchline climate presets

(2026.4)

Update state checks and action data to use `none` for `Normal`, `sleep` for `Night`, `away` for `Holiday`, and `program_1`, `program_2`, or `program_3` for `Pro 1`, `Pro 2`, or `Pro 3` respectively. [Preset migration](https://github.com/home-assistant/core/pull/166390)

## Satel Integra startup states

(2026.3)

Satel Integra binary sensors and switches now start as `unknown` until the alarm panel reports their states. Account for `unknown` in automations that evaluate these entities at startup. [Satel Integra change](https://github.com/home-assistant/core/pull/158533)

## Satel Integra transport

(2026.5)

The integration now supports encrypted connections to Satel Integra panels. [Encrypted connections](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

## ScreenLogic polling interval

(2026.8)

ScreenLogic now polls at a fixed interval and removes its polling interval option. Use Home Assistant's custom polling setup for a different frequency, or call `homeassistant.update_entity` to refresh on demand. [ScreenLogic polling](https://github.com/home-assistant/core/pull/175576) · [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

## Self-hosted Sentry minimum version

(2026.2)

Upgrade a self-hosted Sentry server to **20.6.0** or later before updating Home Assistant. The integration now requires the `/envelope` endpoint. [Sentry requirement](https://github.com/home-assistant/core/pull/159415)

## Self-referencing MQTT device discovery

(2026-11-home-assistant-core-release-notes)

Starting in 2026.11.2, MQTT discovery ignores a `via_device` value that points back to the same device. Use the upstream device's identifier when specifying a parent device. [MQTT discovery parent validation](https://github.com/home-assistant/core/pull/192776)

## Shelly BLU TRV external temperature

(2025.2)

Starting with 2025.2.1, the External Temperature number entity no longer takes its state from the thermostat's current temperature reading.

## Shelly Gas and Shelly Air attribute removals

(2025.10)

For Shelly Gas, replace reads of the Gas entity's **Detected** attribute and the Operation entity's **Self test** attribute with the separate **Gas detected** and **Self test** entities. For Shelly Air, use a template entity if you still need the operational hours formerly exposed by **Lamp Life**. [Attribute removals](https://github.com/home-assistant/core/pull/140386)

## Shelly Matter covers without a tilt reading

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, the Matter integration creates the cover entity for Shelly devices even when the tilt attribute is null. [Shelly Matter cover setup](https://github.com/home-assistant/core/pull/182042)

## SIA alarm status `CF`

(2025.9)

Change checks for SIA status code `CF` (armed with malfunctions) from `armed_custom_bypass` to `armed_away`. [SIA state mapping](https://github.com/home-assistant/core/pull/132628)

## SleepIQ timer units

(2026.5)

Starting in 2026.5.3, the SleepIQ climate and foot warmer timers use minutes. Review timer values that were chosen to compensate for the previous seconds interpretation. [Timer unit correction](https://github.com/home-assistant/core/pull/171013)

## Slide Local position inversion

(2025.10)

**Invert position** now also inverts the reported `open` and `closed` states. Review state checks and template covers that compensate for inversion. [Cover state change](https://github.com/home-assistant/core/pull/150418)

## SmartThings button events

(2025.3)

SmartThings button events were restored in 2025.3.1.

## SmartThings cooling setpoint range

(2026.8)

Starting in 2026.8.1, the integration uses the cooling setpoint range for air conditioners. [Cooling setpoint change](https://github.com/home-assistant/core/pull/178430)

## SmartThings entity changes

(2025.3)

Switch-capable devices retain energy and power sensors only where the corresponding capabilities are available. Recheck state comparisons for dishwasher, oven, washer, and dryer job states, oven modes, media inputs and playback, and robot cleaner movement and turbo modes.

## SmartThings media player source values

(2026.6)

Update automations, templates, and dashboards that match the `source` attribute to use standardized values, such as `digital_input` for `D.IN` and `bluetooth` for `BT`. [SmartThings source mapping](https://github.com/home-assistant/core/pull/160034)

## SmartThings oven setpoint sentinel

(2025.5)

Starting in 2025.5.2, an oven setpoint reported as `1 °F` becomes unknown. Handle that state before converting the setpoint to a number in templates. [Oven setpoint handling](https://github.com/home-assistant/core/pull/145038)

## SmartThings SmartTag entities

(2025.5)

Starting in 2025.5.2, the SmartThings integration skips entity creation for SmartTags. [SmartTag entity change](https://github.com/home-assistant/core/pull/145066)

## SmartThings thermostat automatic mode

(2025.5)

Starting in 2025.5.3, SmartThings thermostat `auto` maps to the Home Assistant HVAC mode `heat_cool`. Update automations that compare or select the mapped HVAC mode. [Thermostat mode mapping](https://github.com/home-assistant/core/pull/145098)

## SmartThings WindFree preset

(2025.10)

Replace `windFree` with `wind_free` in presets used by automations, scripts, and templates for SmartThings air conditioners. [Preset rename](https://github.com/home-assistant/core/pull/152833)

## SMTP attachments must be readable

(2026-11-home-assistant-documentation)

The SMTP notify action fails when an attachment is unreadable. Check paths or include only files that exist before calling the action. [SMTP attachment handling](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## SMTP legacy notify action lifecycle

(2026.8-2)

Starting in 2026.8.2, unloading an SMTP integration entry also unloads its legacy notify actions. [SMTP action unload](https://github.com/home-assistant/core/pull/176747)

## Snapcast group removal

(2026.3)

Update automations and scripts that target Snapcast group media-player entities or call Snapcast-specific grouping actions. Both have been removed. [Snapcast change](https://github.com/home-assistant/core/pull/160945)

## SNOO right safety clip sensor

(2025.7-update-2)

Starting in 2025.7.2, the right safety clip binary sensor reports the correct clip state. [Safety clip state fix](https://github.com/home-assistant/core/pull/148647)

## SolarEdge module statistics after gaps

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.2, SolarEdge module statistics retain their accumulated sum across gaps in the data. [SolarEdge statistics fix](https://github.com/home-assistant/core/pull/186753)

## Squeezebox missing media metadata

(2025.5)

Starting in 2025.5.3, missing album and artist metadata use `None` in place of the literal string `"None"`. Update templates that check for the string. [Squeezebox metadata change](https://github.com/home-assistant/core/pull/144971)

## Squeezebox with multiple servers

(2025.10)

Use 2025.10.2 or later to connect more than one Lyrion Music Server to the same Home Assistant instance. [Multiple server support](https://github.com/home-assistant/core/pull/154081)

## StarLine engine switch attributes

(2026.3)

Use the new StarLine binary sensor entities for ignition and autostart in place of the engine switch’s removed `ignition` and `autostart` attributes. [StarLine migration](https://github.com/home-assistant/core/pull/163289)

## Subaru API generation 4

(2026.6-update-2)

Use 2026.6.4 or later for Subaru vehicles that require `API_GEN_4`. [Subaru API compatibility](https://github.com/home-assistant/core/pull/173956)

## Swedish Workday Sundays

(2026-11-home-assistant-documentation)

Ordinary Sundays no longer count as Swedish holidays, while named holidays such as Easter Sunday still count. If you included Sunday as a workday and depended on holidays to exclude it, add Sunday to the Workday integration’s excluded days. [Workday migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## SwitchBot Cloud Plug Mini current units

(2025.7-update-2)

2025.7.2 corrects the unit reported by the Plug Mini current sensor in SwitchBot Cloud. Check templates that convert the sensor’s readings using a fixed unit. [Current unit fix](https://github.com/home-assistant/core/pull/148314)

## Synology DSM polling

(2025.3)

Synology DSM no longer has a scan interval option and polls every 15 minutes by default. Use Home Assistant's standard custom polling workflow to change the interval. [Custom polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval)

## Tado mobile device tracking removal

(2026.3)

Tado no longer provides mobile device tracker entities. Update presence automations and templates that depend on those trackers. [Tado change](https://github.com/home-assistant/core/pull/160881)

## Tailscale hairpinning sensor

(2026.1)

Remove references to the retired **Supports hairpinning** binary sensor from dashboards and automations. The Tailscale API no longer tracks the value. [Sensor removal](https://github.com/home-assistant/core/pull/156728)

## TechnoVE status state

(2025.3)

Replace `high_charge_period` with `high_tariff_period` in comparisons against the TechnoVE status sensor.

## Tedee lock state during calibration and updates

(2026.8)

Starting in 2026.8.2, the lock state is `unknown` during calibration and updates. [Tedee lock state](https://github.com/home-assistant/core/pull/179048)

## Telegram Bot action parameters

(2026.1)

Remove undefined parameters from Telegram Bot action data in automations and scripts. Calls now accept only supported parameters. [Notification action parameters](https://www.home-assistant.io/integrations/telegram_bot/#notification-actions)

## Telegram Bot with multiple webhook secrets

(2025.7-update-2)

Starting in 2025.7.4, Telegram Bot handles configurations that use multiple webhook secrets. [Webhook secret fix](https://github.com/home-assistant/core/pull/149103)

## Telldus Live YAML import removal

(2026-11-home-assistant-documentation)

Remove any remaining `tellduslive:` configuration after upgrading. Existing entries already imported from YAML continue through the UI configuration. [Telldus Live migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Tesla Fleet and Teslemetry route destinations

(2026.7)

Route tracker states now derive from the route coordinates and zone membership. Enable the disabled-by-default Destination sensor (`sensor.<vehicle>_destination`) and use its state wherever you previously matched the destination on the route tracker, including reads of Teslemetry's removed `location_name` attribute. [Tesla Fleet](https://github.com/home-assistant/core/pull/172513) · [Teslemetry](https://github.com/home-assistant/core/pull/172514)

## Tesla Fleet OAuth credentials

(2025.1)

Tesla Fleet removed its bundled OAuth application credentials. Supply your own application credentials when configuring the integration.

## Tesla Fleet OAuth scopes

(2026.4-update-2)

Starting in 2026.4.1, Tesla Fleet refreshes OAuth scopes during reauthentication and correctly handles the scope for charge-current control. [Charge-current scope](https://github.com/home-assistant/core/pull/166919) · [Scope refresh](https://github.com/home-assistant/core/pull/166920)

## Teslemetry cover states with missing data

(2026.7-update-2)

Starting in 2026.7.2, Teslemetry only reports a cover as open or closed when it has the data to determine that state. [Teslemetry cover states](https://github.com/home-assistant/core/pull/175748)

## Teslemetry streamed sensor units

(2026.8)

Starting in 2026.8.2, streamed tire pressure and isolation resistance are converted to the units declared by their sensors. Check thresholds that were set using the previous readings. [Teslemetry units](https://github.com/home-assistant/core/pull/177541)

## Tibber quarter-hour electricity prices

(2025.10)

`tibber.get_prices` now returns 15-minute prices. Remove reads of `price_level` and update thresholds using `intraday_price_ranking` for its new 0–1 scale. [Tibber pricing change](https://github.com/home-assistant/core/pull/151881)

## Tomorrow.io locations as subentries

(2026-11-home-assistant-documentation)

Existing locations migrate to subentries grouped by API key, with a device for each location. Change the nowcast timestep through **Reconfigure** on the location. [Tomorrow.io migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Total Connect alarm panel attributes

(2025.5)

Replace references to the removed alarm control panel attributes with the dedicated sensors. [Total Connect attribute removal](https://github.com/home-assistant/core/pull/142625)

## Traccar Server token migration

(2025.11)

Existing Traccar Server entries require a one-time migration from username and password to an API token. Generate a token in the Traccar server's user settings and enter it via **Settings > Devices & services > Traccar Server > Reconfigure**. [Traccar Server authentication change](https://github.com/home-assistant/core/pull/155297)

## Tractive sensor removals

(2026.2)

Update automations and scripts that reference Tractive’s `activity`, `calories burned`, or `sleep` sensors. The Tractive API dropped these sensors and the integration removed them. [Tractive removals](https://github.com/home-assistant/core/pull/160089)

## Tractive switch availability

(2025.9)

Starting in 2025.9.2, Tractive switches report `unavailable` while the tracker is in the energy-saving zone. [Tractive state change](https://github.com/home-assistant/core/pull/151817)

## Transmission port-forward sensor removal

(2026.4)

Starting in 2026.4.1, the Transmission integration no longer provides its port-forward sensor. Update automations and dashboards that reference it. [Sensor removal](https://github.com/home-assistant/core/pull/167269)

## Tuya channel child devices

(2026-11-home-assistant-documentation)

Multi-channel Tuya devices now put channel entities on separate child devices that inherit the parent area by default. Targeting the parent still includes its channel entities, and templates or cards that depend on the old displayed names need updating. [Tuya device migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Tuya duplicate HVAC modes become presets

(2026.2)

For Tuya climate modes moved to presets, change affected automation and script calls from `climate.set_hvac_mode` to `climate.set_preset_mode` and pass the preset name in `preset_mode`. Version 2026.2.1 removes the redundant `off` preset. [Tuya migration](https://github.com/home-assistant/core/pull/160918) · [Off preset fix](https://github.com/home-assistant/core/pull/161040)

## Tuya fan speed at zero

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.4, setting a Tuya fan's speed to `0%` turns the fan off. [Tuya fan behavior](https://github.com/home-assistant/core/pull/181972)

## Tuya sensor units

(2026.6)

Units supplied by the Tuya API now take precedence over Home Assistant's defaults. Check unit-sensitive templates and thresholds against the unit the device reports after upgrading. [Tuya unit precedence](https://github.com/home-assistant/core/pull/170338)

## Tuya valve entities

(2026.4)

The deprecated switches for controlling Tuya valves were removed. Migrate references to the corresponding valve entities and use valve actions to open or close them. [Tuya valve migration](https://github.com/home-assistant/core/pull/164657)

## Uncalibrated Shelly RPC covers

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, uncalibrated Shelly RPC covers report their state based on their last movement direction. [Shelly cover state](https://github.com/home-assistant/core/pull/185624)

## UniFi Network device states

(2025.1)

Device State sensors now expose lowercase values with underscores for spaces. Update automations, scripts, and templates that match the old values, such as `Connected` to `connected` and `Firmware Mismatch` to `firmware_mismatch`.

## UniFi Protect server, authentication, and detection migrations

(2025.8)

Upgrade Protect to at least 6.0.0 for the Public API. If automatic API key creation fails, including when the account lacks sufficient permissions, reauthenticate with your password and supply an API key manually. [Protect API migration](https://github.com/home-assistant/core/pull/149126)

(2025.12)

Move automations from the removed legacy license plate sensor to the **Vehicle Detection Event** entity. It fires after a three-second delay and provides license plate recognition, vehicle type and color, and confidence scores. [Vehicle detection event](https://www.home-assistant.io/integrations/unifiprotect/#vehicle-detection-event)

(2026.1)

Update automations, scripts, and templates that read or set Protect select entities to use their new snake_case values. For example, use `mechanical` for `Mechanical`, `detections` for `Detections`, `auto_no_leds_on` for `AutoNoLEDsOn`, and `on_when_dark` for `OnWhenDark`. The change also affects HDR mode, doorbell text, and LCD message options. [Select value migration](https://github.com/home-assistant/core/pull/159284)

(2026.8)

UniFi Protect now requires version 7.1 or later, and USL smart sensors require 7.2 or later. AI Port diagnostics are removed on upgrade, and detection binary sensors lose `event_score`. Replace score-based conditions and get event IDs and detected types from the new **Motion detection**, **Smart detection**, and **Sound detection** event entities. [Protect compatibility](https://github.com/home-assistant/core/pull/177620) · [USL sensor support](https://www.home-assistant.io/changelogs/#noteworthy-improvements-to-existing-integrations) · [Detection changes](https://github.com/home-assistant/core/pull/174948) · [AI Port removal](https://github.com/home-assistant/core/pull/174378)

(2026.9)

The integration requires UniFi Protect 7.2.105 or later. Upgrade Protect, then reload the integration. [Minimum version](https://github.com/home-assistant/core/pull/179954)

(2026.9)

Smart detection and audio alarm switches are now available while recording is disabled. [Detection switches](https://github.com/home-assistant/core/pull/174963)

(2026.9)

Select **API key only (limited feature set)** for a new or existing entry and use a key from the UniFi OS Console. This mode covers only alarm panels, cameras with streams and snapshots, and lights. [API key mode](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.1, UniFi Protect honors the configured host override in public-only mode. [Host override](https://github.com/home-assistant/core/pull/181176)

(2026-11-home-assistant-documentation)

Replace the removed HDR mode switch with the HDR mode select and removed UP Sense setting sensors with their matching switches or **Motion sensitivity** number. Repairs list automations and scripts that reference affected entities. [UniFi Protect migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## UniFi WAN latency on monitor failure

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.2, UniFi reports WAN latency as `unknown` when its monitor is unresponsive. Account for that state in latency alerts. [WAN latency handling](https://github.com/home-assistant/core/pull/181809)

## Uptime Kuma upgrades

(2025.10)

Home Assistant 2025.10.4 improves migration to Uptime Kuma 2.0.0. [Migration change](https://github.com/home-assistant/core/pull/155055)

(2026-11-home-assistant-documentation)

Upgrade the Uptime Kuma server to 2.0.0 or later before updating Home Assistant. [Uptime Kuma requirement](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Vacuum battery sensor migration

(2025.8)

For Ecovacs, Matter, Miele, Roborock, and Tuya vacuums, migrate automations, templates, and cards from the vacuum entity’s battery property to its separate battery level sensor. [Battery sensor migrations](https://www.home-assistant.io/blog/2025/08/06/release-20258/#backward-incompatible-changes) · [Developer deprecation](https://developers.home-assistant.io/blog/2025/07/02/vacuum-battery-properties-deprecated/)

(2025.9)

Use the separate battery level sensor in automations, templates, and dashboards that used the SwitchBot Bluetooth vacuum’s battery property. [Vacuum battery migration](https://github.com/home-assistant/core/pull/150227)

(2026.8)

Replace reads of the vacuum entity's `battery_level` with its separate battery sensor for LG ThinQ, Neato, Romy, Shark IQ, SwitchBot Cloud, Template, TP-Link, and Xiaomi Miio. [Vacuum battery migration](https://www.home-assistant.io/changelogs/#backward-incompatible-changes)

(2026.9)

The base vacuum entity's `battery_level` property has been removed. Publish the reading from a separate battery sensor in custom vacuum integrations. [Vacuum entity change](https://github.com/home-assistant/core/pull/175682)

## Velux closed state

(2025.9)

Starting in 2025.9.2, Velux determines whether a window is closed using its position percentage. [Velux closed-state handling](https://github.com/home-assistant/core/pull/151679)

## Velux gateway reboot

(2026.6)

Replace the removed `velux.reboot_gateway` action with a press of the gateway's reboot button entity. [Velux reboot change](https://github.com/home-assistant/core/pull/169796)

## VeSync fan mode

(2026.1)

Replace `advancedSleep` with `advanced_sleep` in automations and scripts that use this fan mode. [Fan mode change](https://github.com/home-assistant/core/pull/158956)

## VeSync sleep preset rename

(2026.2)

Replace `advanced_sleep` with `sleep` in preset state comparisons and calls that select the VeSync preset. [VeSync preset migration](https://github.com/home-assistant/core/pull/160573)

```yaml
actions:
  - action: fan.set_preset_mode
    target:
      entity_id: fan.bedroom_purifier
    data:
      preset_mode: sleep
```

## ViCare temperature differences

(2026-11-home-assistant-core-release-notes)

Core 2026.11.2 treats the heating curve shift and domestic hot water hysteresis as temperature differences in kelvin (K). Use temperature differences when setting these values or comparing them in automations. [ViCare temperature units](https://github.com/home-assistant/core/pull/191179)

## VIZIO app name on non-app inputs

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.2, VIZIO drops the unknown-app placeholder from `app_name` on non-app inputs. Update templates that use that placeholder to detect those inputs. [VIZIO app name handling](https://github.com/home-assistant/core/pull/181417)

## VIZIO soundbar authentication

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.2, the VIZIO integration can connect to soundbars that require authentication. [Soundbar authentication](https://github.com/home-assistant/core/pull/181556)

## Watergate Sonic water meter totals

(2026-11-home-assistant-documentation)

On firmware with separate meters, **Water meter volume** and **Water meter duration** report positive flow, with reverse flow exposed by separate negative sensors. If lifetime backflow produces a one-time consumption spike after upgrading, correct it with **Adjust a statistic** under **Settings > Tools > Statistics**. [Watergate meter migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## WeatherFlow statistics reset timestamps

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.2, WeatherFlow stops updating `last_reset` on every device report. [WeatherFlow reset timestamp](https://github.com/home-assistant/core/pull/186141)

## Whirlpool washer and dryer door state

(2025.8)

Read door state from the new binary sensor. The main washer or dryer state sensor reports cycle state only. [Door binary sensor](https://github.com/home-assistant/core/pull/144078)

## Xbox entity removals

(2025.11)

Xbox removes the **Account tier** and **Gold tenure** sensors and the **In party** and **In multiplayer** binary sensors. Update dashboards and automations that reference these entities. [Xbox entity removal](https://github.com/home-assistant/core/pull/154891)

## Xbox media identifiers and follower counts

(2025.12)

The Xbox media browser now supports multiple accounts and uses a new media-source identifier format. Re-select Xbox media in automations and scripts that use saved identifiers. The **Following** and **Followers** sensors now exclude friends from their counts. [Xbox media browser](https://github.com/home-assistant/core/pull/155925) · [Follower counts](https://github.com/home-assistant/core/pull/155536)

## Xiaomi Miio explicit targets

(2026-11-home-assistant-documentation)

Provide an explicit entity target for `xiaomi_miio` light, switch, and fan actions such as `xiaomi_miio.light_set_scene` and `xiaomi_miio.fan_reset_filter`. Calls without a target now fail validation. [Xiaomi Miio action migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Xiaomi S400 impedance sensors

(2026-11-home-assistant-documentation)

Remove the stale `impedance` entity and review references to `impedance_low`, which now reports the actual low-frequency measurement. Use the new `impedance_high` entity for the high-frequency value. [S400 impedance mapping](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Yale August OAuth migration

(2025.9)

Reauthenticate once after upgrading to switch the August integration to the official OAuth API. Open the notification or go to **Settings > Devices & services > August**, choose **Reconfigure**, and complete OAuth sign-in. [August migration](https://github.com/home-assistant/core/pull/151080)

## Z-Wave cover movement states

(2026.3)

Starting in 2026.3.3, covers using Multilevel Switch Command Class versions 1–3 omit moving states. Check automations that depend on those states for affected covers. [Z-Wave cover change](https://github.com/home-assistant/core/pull/165909)

(2026.4-update-2)

Starting in 2026.4.3, Z-Wave uses current position and cover capabilities to determine movement state. Check automations that run when a cover starts opening or closing after upgrading. [Cover state change](https://github.com/home-assistant/core/pull/168096)

## Z-Wave device availability and USB migration

(2025.7)

Starting in 2025.7.4, entities of Z-Wave devices marked dead remain available. USB migration now includes a confirmation step. [Entity availability](https://github.com/home-assistant/core/pull/148611) · [USB migration](https://github.com/home-assistant/core/pull/149243)

## Z-Wave endpoint child devices

(2026-11-home-assistant-documentation)

Labeled or grouped non-root endpoints in the Z-Wave JS device database now appear as child devices. Parent-device targets still cover those entities, and the redundant endpoint-2 slat cover is removed for Fibaro FGR223 and Shelly Qubino Wave Shutter QNSH-001P10. [Z-Wave endpoint migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Z-Wave entity defaults

(2025.6)

2025.6.2 disables Indicator Command Class entities by default and disables the idle notification button. [Indicator entities](https://github.com/home-assistant/core/pull/147018) · [Idle notification button](https://github.com/home-assistant/core/pull/147026)

## Z-Wave fan speed percentages

(2026.3)

Review exact fan speed comparisons after upgrading. A Z-Wave fan speed previously reported as 67% can now report as 66%. [Z-Wave fan percentages](https://github.com/home-assistant/core/pull/163093)

## Z-Wave Installer panel removal

(2026.4)

The hidden YAML-enabled Z-Wave Installer panel has been removed. Use Z-Wave JS UI in the Z-Wave app for its functionality. [Z-Wave panel removal](https://github.com/home-assistant/core/pull/165388)

## Z-Wave JS server requirements

(2025.8)

Upgrade to `zwave-js-server` 3.2.1 or later (schema 44). The minimum versions are 0.20.0 for the Z-Wave JS add-on, 4.8.0 for the Z-Wave JS UI add-on, and 10.11.0 for the Z-Wave JS UI Docker image. [Server requirements](https://github.com/home-assistant/core/pull/149616)

(2026.7)

Core 2026.7 requires schema 49. Update to at least Z-Wave JS app 1.4.0, Z-Wave JS UI Docker 11.19.1, or standalone `zwave-js-server` 3.9.0, according to your installation. [Z-Wave JS requirements](https://github.com/home-assistant/core/pull/173309)

(2026-11-home-assistant-documentation)

Home Assistant 2026.11 requires Z-Wave JS app 1.9.0, Z-Wave JS UI 11.24.2, or standalone `zwave-js-server` 3.11.0 or later, depending on the installation. [Z-Wave JS requirements](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## Z-Wave RF region selection

(2025.8)

Starting in 2025.8.3, setup asks you to choose the RF region if the country is missing. [Manual RF region selection](https://github.com/home-assistant/core/pull/150959)

## Zabbix server compatibility

(2025.1)

The Zabbix integration now requires Zabbix 5.0 or later.

(2025.10)

Official compatibility support for Zabbix 5.0 has ended. Existing connections can still work. [Zabbix support change](https://github.com/home-assistant/core/pull/149450)

## ZBT radio config entry identifiers

(2026.5-update-2)

Version 2026.5.2 migrates the unique IDs for ZBT-1 and ZBT-2 to their hardware serial numbers. [Serial-number migration](https://github.com/home-assistant/core/pull/169879)

## ZHA cover attributes

(2025.10)

Remove references to `target_lift_position` and `target_tilt_position` on ZHA cover entities. [Cover attribute removal](https://github.com/home-assistant/core/pull/142534)

## ZHA event identifiers

(2025.5)

Starting in 2025.5.2, ZHA strips the `_CLIENT` suffix from event `unique_id` values. Update event filters and templates that match suffixed IDs. [ZHA identifier change](https://github.com/home-assistant/core/pull/145006)

## ZHA group devices

(2026-11-home-assistant-documentation)

ZHA groups with group entities now get their own devices. Retarget automations that selected the coordinator to the group device or entity, and assign an explicit area if the group previously relied on the coordinator’s area. [ZHA group migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

## ZHA setup and firmware updates

(2025.10)

Starting in 2025.10.2, ZHA discoveries via Zeroconf require manual setup during onboarding. ZHA also blocks integration reloads while adapter firmware is being updated. [Onboarding discovery](https://github.com/home-assistant/core/pull/153914) · [Firmware update behavior](https://github.com/home-assistant/core/pull/152626)

## ZhongHong fan mode values

(2025.10)

Use lowercase fan-mode values in `climate.set_fan_mode` calls and in comparisons against the fan mode of ZhongHong climate entities. [Fan mode change](https://github.com/home-assistant/core/pull/151559)
