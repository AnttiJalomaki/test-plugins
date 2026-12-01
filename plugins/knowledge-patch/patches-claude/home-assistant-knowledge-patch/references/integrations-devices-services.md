# Integrations, Devices, and Services

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [Appliances, vacuums and garden](#appliances-vacuums-and-garden)

- [Cameras, alarms and access](#cameras-alarms-and-access)

- [Energy, meters and charging](#energy-meters-and-charging)

- [Heating, cooling and air quality](#heating-cooling-and-air-quality)

- [Integration setup](#integration-setup)

- [Lighting, covers and home control](#lighting-covers-and-home-control)

- [Media, notifications and files](#media-notifications-and-files)

- [Networks, servers and monitoring](#networks-servers-and-monitoring)

- [Presence, travel, calendars and other services](#presence-travel-calendars-and-other-services)

- [Protocols and connectivity](#protocols-and-connectivity)

- [Weather, measurements and other entities](#weather-measurements-and-other-entities)

## Appliances, vacuums and garden

### Chef iQ Bluetooth probes

(2026.7-update-2) Use the Chef iQ integration to read wireless probe temperatures from passive Bluetooth broadcasts. Setup can use the probe directly without a cloud account, base station, or hub. [Chef iQ](https://www.home-assistant.io/integrations/chef_iq)

### Cosori and VÁGNER POOL setup

(2025.12-update-2) Set up compatible Cosori devices through VeSync and VÁGNER POOL devices through SEKO PoolDose. Both brands appear in the integration picker. [Virtual integrations](https://www.home-assistant.io/blog/2025/12/03/release-202512/#new-integrations)

### Ecovacs account credential persistence

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, Ecovacs saves account credentials to avoid repeated device verification. [Ecovacs credential persistence](https://github.com/home-assistant/core/pull/186796)

### Ecovacs mopping and emptying controls

(2025.12-update-2) On supported Ecovacs robots, use the border spin switch for edge mopping and the auto-empty selector to configure emptying. [Ecovacs](https://www.home-assistant.io/integrations/ecovacs)

### Gardena Bluetooth scanning

(2026.6-update-2) Starting in 2026.6.2, the Gardena integration uses active Bluetooth scanning. [Gardena scanner mode](https://github.com/home-assistant/core/pull/173062)

### Gardena Bluetooth tank pressure and water temperature

(2026.8.0) Use the new tank pressure and water temperature sensors in automations and dashboards. [Gardena Bluetooth](https://www.home-assistant.io/integrations/gardena_bluetooth)

### Home Connect appliance support

(2025.12-update-2) Use Home Connect for supported BSH air conditioners and microwaves. [Home Connect](https://www.home-assistant.io/integrations/home_connect)

### Home Connect Favorite button events

(2026.9) Use short and long presses of the Favorite button on supported hobs and hoods in automations. Supported air conditioners also expose a setpoint temperature option. [Home Connect](https://www.home-assistant.io/integrations/home_connect)

### Home Connect power entities

(2025.2) Some appliances can lose their power entity when the Home Connect API omits the power setting.

### Home Connect program entities

(2025.4) Starting in 2025.4.4, Home Connect creates the active and selected program entities only for appliances that provide programs. [Program entity creation](https://github.com/home-assistant/core/pull/143185)

### Home Connect washer spin speeds

(2025.3) The washer spin-speed options gained 900 RPM in 2025.3.2 and 700 RPM in 2025.3.4.

### Husqvarna Automower connection-ready events

(2025.9-update-2) Starting in 2025.9.2, use the new event entity to trigger automations when the Automower integration’s WebSocket connection becomes ready. [Automower connection events](https://github.com/home-assistant/core/pull/151428)

### Husqvarna Automower maintenance and errors

(2025.9) Reset cutting-blade usage time from Home Assistant and use the new error event entity to trigger maintenance alerts. [Husqvarna Automower](https://www.home-assistant.io/integrations/husqvarna_automower)

### Lawn mower exposure

(2025.4-update-2) Lawn mower entities can be exposed through the Google Assistant and HomeKit integrations. [Google Assistant](https://www.home-assistant.io/integrations/google_assistant) · [HomeKit](https://www.home-assistant.io/integrations/homekit)

### LG ThinQ energy monitoring

(2025.10) Supported LG ThinQ devices now expose energy usage sensors. [LG ThinQ](https://www.home-assistant.io/integrations/lg_thinq)

### LG ThinQ humidity control

(2026.2) The LG ThinQ integration supports controlling humidifiers and dehumidifiers. [LG ThinQ support](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Litter-Robot feeder and globe controls

(2025.10-update-2) Feeder entities report the last and next feedings and the amount dispensed today, and a switch controls gravity mode. Litter-Robot 4 also exposes globe light settings. [Litter-Robot](https://www.home-assistant.io/integrations/litterrobot)

### Miele appliance integration

(2025.5-update-2) Use the Miele integration to monitor and control supported appliances, including washing machines, dryers, and dishwashers. [Miele](https://www.home-assistant.io/integrations/miele)

### Miele consumption sensor restoration

(2025.11-update-2) Use 2025.11.1 or later if Miele consumption sensors restore corrupt states. [Miele state restoration](https://github.com/home-assistant/core/pull/155966)

### Miele dishwasher program 201

(2026.4-update-2) The Miele integration recognizes dishwasher program ID `201` starting in 2026.4.2. [Miele program mapping](https://github.com/home-assistant/core/pull/167536)

### Miele filling-level statistics

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, Miele filling-level sensors declare a `state_class`, making them eligible for long-term statistics. [Miele sensor state class](https://github.com/home-assistant/core/pull/181093)

### Miele hob boost state

(2025.8-update-2) Starting in 2025.8.2, Miele recognizes the previously missing `boost2` code from hobs. [Hob code fix](https://github.com/home-assistant/core/pull/150481)

### Miele TQ1000WP dryer programs

(2026.2-update-2) Starting in 2026.2.2, the Miele integration recognizes programs and program phases for the TQ1000WP tumble dryer. [Miele program mappings](https://github.com/home-assistant/core/pull/162871)

### Miele vacuum support and consumption forecasts

(2025.6) Miele now supports vacuums and adds hob plate sensors, dryer step sensors, and washer-dryer program phases. Supported appliances can report energy and water forecasts. [Miele changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Miele WQ1000 programs

(2025.12-update-2) Version 2025.12.2 adds program ID codes for Miele WQ1000 appliances. [Program support](https://github.com/home-assistant/core/pull/158175)

### Probe Plus Bluetooth thermometers

(2025.6-update-2) Use Probe Plus to bring live readings from Bluetooth meat thermometers compatible with the PROBE PLUS app into Home Assistant. [Probe Plus](https://www.home-assistant.io/integrations/probe_plus)

### Rain Bird options updates

(2026.7-update-2) Use 2026.7.2 or later for the Rain Bird integration to react to changes saved in its options. [Rain Bird options listener](https://github.com/home-assistant/core/pull/175571)

### Resume a paused Home Connect appliance

(2025.7) Starting in 2025.7.2, use the Resume command button when a supported Home Connect appliance is paused. [Resume button](https://github.com/home-assistant/core/pull/148512)

### Roborock cleaning controls

(2026.5-update-2) Roborock Q7 vacuums gain cleaning-route control, and Q10 S5+ vacuums gain dedicated sensor and select entities. [Roborock additions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Roborock code login

(2025.10-update-2) Roborock uses version 4 of its verification-code login API starting in 2025.10.2. [Roborock login](https://github.com/home-assistant/core/pull/153593)

### Roborock dock water box sensors

(2026.2-update-2) Use the Roborock integration’s new sensors to monitor the dock water box status. [Roborock changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Roborock dryer controls and routines

(2025.4) Use the Roborock integration's dryer controls and press its routine button entities to start configured routines. [Roborock](https://www.home-assistant.io/integrations/roborock)

### Roborock MQTT reauthentication

(2025.12) Starting in 2025.12.5, an unauthorized Roborock MQTT session triggers the integration’s reauthentication flow. [Roborock reauthentication](https://github.com/home-assistant/core/pull/159719)

### Roborock Q10 map and controls

(2026.8.0) Use the new map image, do-not-disturb switch, and volume control on supported Q10 vacuums. [Roborock](https://www.home-assistant.io/integrations/roborock)

### Roborock Q10 support

(2026.4-update-2) The Roborock integration now supports Q10 robot vacuums. [Roborock](https://www.home-assistant.io/blog/2026/04/01/release-20264/#noteworthy-improvements-to-existing-integrations)

### Roborock Q7 support

(2026.1) Roborock Q7 devices gain read-only battery, status, and cleaning sensors. [Roborock](https://www.home-assistant.io/integrations/roborock)

### Roborock region selection

(2026.2) Home Assistant 2026.2.3 adds a region selector to the Roborock integration. [Roborock region selection](https://github.com/home-assistant/core/pull/160898)

### Roborock V1 dock controls

(2026.9) V1 vacuums can start mop washing, drying, and emptying at the dock. [Roborock](https://www.home-assistant.io/integrations/roborock)

### Roborock Zeo washer and dryer controls

(2026.3-update-2) Use the Roborock integration to select programs, temperatures, and drying modes on Zeo laundry appliances and monitor detergent status. [Roborock](https://www.home-assistant.io/integrations/roborock)

### SharkIQ authentication

(2025.9-update-2) SharkIQ switches authentication methods in 2025.9.2. Use that release or later when troubleshooting SharkIQ sign-in. [SharkIQ authentication update](https://github.com/home-assistant/core/pull/151046)

### SmartThings air conditioner controls

(2025.10-update-2) Supported SmartThings air conditioners expose display light control. Motion presets are available starting in 2025.10.2. [SmartThings](https://www.home-assistant.io/integrations/smartthings) · [Motion presets](https://github.com/home-assistant/core/pull/153830)

### SmartThings air conditioners without demand response status

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.3, SmartThings adds air conditioners even when they do not report a demand response status. [SmartThings air conditioner setup](https://github.com/home-assistant/core/pull/193458)

### SmartThings appliance and air quality sensors

(2026.1-update-2) SmartThings adds PM1, PM2.5, and PM10 air quality sensors, hood filter usage sensors, and temperature sensors for One Door refrigerators. [SmartThings](https://www.home-assistant.io/integrations/smartthings)

### SmartThings audio notifications

(2026.2) The SmartThings integration supports sending audio notifications. [SmartThings notifications](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### SmartThings button events

(2025.3) SmartThings button events were restored in 2025.3.1.

### SmartThings configuration-entry diagnostics

(2025.3-update-2) Starting in 2025.3.1, download diagnostics from the SmartThings integration entry to troubleshoot that configuration. [SmartThings diagnostics](https://github.com/home-assistant/core/pull/139939)

### SmartThings cooling setpoint range

(2026.8) Starting in 2026.8.1, the integration uses the cooling setpoint range for air conditioners. [Cooling setpoint change](https://github.com/home-assistant/core/pull/178430)

### SmartThings CoolSelect+ binary sensor

(2025.4-update-2) Starting in 2025.4.3, the SmartThings integration exposes the CoolSelect+ binary sensor on supported appliances. [CoolSelect+ sensor](https://github.com/home-assistant/core/pull/143216)

### SmartThings device capabilities

(2025.4) SmartThings adds firmware updates, event entities, PM0.1 sensors, washer rinse-cycle settings, and TV and media-player support. The 2025.4.1 patch adds climate preset mode support. [SmartThings](https://www.home-assistant.io/integrations/smartthings) · [Climate preset modes](https://github.com/home-assistant/core/pull/142180)

### SmartThings oven cavities and dishwasher options

(2026.3-update-2) Dual-cavity ovens expose separate entities for each oven chamber. Supported dishwashers expose switch and select entities for wash options such as sanitize, heated dry, and speed booster. [SmartThings](https://www.home-assistant.io/integrations/smartthings)

### SmartThings reauthentication

(2025.1) Starting in 2025.1.3, the SmartThings integration supports reauthentication.

### SmartThings sign-in and push updates

(2025.3) Set up SmartThings by signing in with a Samsung account. Push updates work with a private Home Assistant instance.

### SmartThings SmartTag entities

(2025.5) Starting in 2025.5.2, the SmartThings integration skips entity creation for SmartTags. [SmartTag entity change](https://github.com/home-assistant/core/pull/145066)

### SmartThings steam closet modes and sensor readings

(2025.6-update-2) SmartThings adds steam closet modes and exposes freezer and cooler temperatures and atmospheric pressure on supported devices. [SmartThings changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### SmartThings suggested areas

(2025.5-update-2) Starting in 2025.5.2, SmartThings applies suggested areas only to newly added devices. [Suggested area change](https://github.com/home-assistant/core/pull/145063)

### SmartThings vacuum and dishwasher controls

(2026.4) Supported robot vacuums expose fan speed, driving and cleaning modes, water spray, sound detection and sensitivity, a full dust-bag sensor, a HEPA filter reset button, and a Do Not Disturb time entity. Supported dishwashers expose start, pause, resume, cancel, and drain actions. [SmartThings](https://www.home-assistant.io/integrations/smartthings)

### SmartThings vacuum support

(2025.8-update-2) Control supported vacuum cleaners through the SmartThings integration. [SmartThings](https://www.home-assistant.io/integrations/smartthings)

### SmartThings washer prewash state

(2025.3-update-2) Starting in 2025.3.2, SmartThings maps the washer's prewash job state so automations can distinguish it from other stages. [Prewash job state](https://github.com/home-assistant/core/pull/140097)

### SNOO right safety clip sensor

(2025.7-update-2) Starting in 2025.7.2, the right safety clip binary sensor reports the correct clip state. [Safety clip state fix](https://github.com/home-assistant/core/pull/148647)

### Swing2Sleep Smarla cradle

(2025.6-update-2) Use the Swing2Sleep Smarla integration to connect the Smarla motorized cradle to Home Assistant. [Swing2Sleep Smarla](https://www.home-assistant.io/integrations/smarla)

### Tilt Pi hydrometer readings

(2025.7-update-2) The Tilt Pi integration exposes brewing temperature and specific gravity readings. [Tilt Pi](https://www.home-assistant.io/integrations/tilt_pi)

### ToGrill alarm silence button

(core-changelogs) Use the button entity to silence the thermometer's alarm from Home Assistant. [ToGrill](https://www.home-assistant.io/integrations/togrill)

### ToGrill ambient temperature

(2026.2-update-2) Use the new ToGrill ambient temperature sensor to monitor the temperature around the grill. [ToGrill changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### ToGrill ambient temperature alarms

(2026.4-update-2) Set lower and upper ambient temperature limits for alarms through the ToGrill integration. [ToGrill](https://www.home-assistant.io/integrations/togrill)

### ToGrill Bluetooth thermometers

(2025.9-update-2) Add the ToGrill integration to monitor readings from compatible Bluetooth grill thermometers. [ToGrill](https://www.home-assistant.io/integrations/togrill/)

### Vacuum cleaning by area

(2026.3) Open the vacuum entity’s settings and use **Map vacuum segments to areas** to map rooms on the vacuum’s map to Home Assistant areas. Use `vacuum.clean_area` to clean one or more mapped areas with a supported Matter, Ecovacs, or Roborock vacuum, and update the mapping if a Repair reports that the segments changed. [Area cleaning](https://www.home-assistant.io/blog/2026/03/04/release-20263/#send-your-vacuum-to-clean-specific-areas)

### VegeHub actuator switches

(2025.11-update-2) VegeHub now exposes switches that automations can use to control actuators. [VegeHub](https://www.home-assistant.io/integrations/vegehub)

### VegeHub sensors and irrigation relays

(2025.7-update-2) The Vegetronix VegeHub integration reads connected sensors and controls irrigation relays. [VegeHub](https://www.home-assistant.io/integrations/vegehub)

### Whirlpool oven controls

(2026.8-2) Control the oven light, choose the cooking mode with a select entity, and set the target oven temperature with a number entity. [Whirlpool](https://www.home-assistant.io/integrations/whirlpool)

## Cameras, alarms and access

### Axis camera basic authentication

(2026-11-home-assistant-core-release-notes) Core 2026.11.2 restores support for Axis cameras that use HTTP Basic authentication. [Axis authentication](https://github.com/home-assistant/core/pull/191972)

### Blink token persistence

(2026-11-home-assistant-core-release-notes) Core 2026.11.3 saves Blink's refreshed token every time it changes so the latest token is available after a restart. [Blink token storage](https://github.com/home-assistant/core/pull/193455)

### Bosch Alarm integration

(2025.4-update-2) Use the Bosch Alarm integration to monitor and control Bosch intrusion alarm panels. [Bosch Alarm](https://www.home-assistant.io/integrations/bosch_alarm)

### Comelit climate presets

(2025.6-update-2) Supported Comelit climate entities now offer preset modes. [Comelit changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Comelit force alarm actions

(2026.4) Starting in 2026.4.2, Comelit accepts force alarm actions. [Comelit action change](https://github.com/home-assistant/core/pull/167202)

### Comelit reconfiguration

(2025.11-update-2) 2025.11.2 fixes the reconfiguration flow for existing Comelit entries. [Comelit reconfiguration](https://github.com/home-assistant/core/pull/156193)

### ekey bionyx access events

(2025.10-update-2) Add the ekey bionyx integration to receive events for individual finger scans and digital inputs. [ekey bionyx](https://www.home-assistant.io/integrations/ekeybionyx)

### EZVIZ battery and online status

(2025.9-update-2) Use the new battery status and online status sensors to monitor supported EZVIZ cameras. [EZVIZ](https://www.home-assistant.io/integrations/ezviz)

### Foscam RTSP URL encoding

(2025.11-update-2) Starting in 2025.11.2, Foscam URL-encodes RTSP stream URLs. Use this version if an RTSP stream fails because its URL contains characters that require encoding. [Foscam RTSP URLs](https://github.com/home-assistant/core/pull/156488)

### Harbor Sleep camera night mode

(core-changelogs) Use the camera's select entity to set night mode to **Auto**, **On**, or **Off**. [Harbor Sleep](https://www.home-assistant.io/integrations/harbor)

### Hikvision camera streams and snapshots

(2026.2) The Hikvision integration can show snapshots and streams from cameras and NVRs. [Hikvision support](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Hikvision setup and NVR support

(2026.1) Add Hikvision through the integration UI. NVRs support automatic video-channel discovery and extended event detection. Use 2026.1.1 or later for NVR binary sensor detection. [Hikvision](https://www.home-assistant.io/integrations/hikvision) · [NVR binary sensors](https://github.com/home-assistant/core/pull/160254)

### Imou camera settings and contacts

(core-changelogs) Imou adds select controls for night vision mode and volume, and binary sensors for door and window contacts. [Imou](https://www.home-assistant.io/integrations/imou)

### Imou live camera streams

(2026.7-update-2) The Imou integration now exposes live camera streaming in Home Assistant. [Imou](https://www.home-assistant.io/integrations/imou)

### ISEO Argo lock access

(2026.9) Connect to the lock locally over Bluetooth. Home Assistant acts as its gateway, synchronizes its access log to Activity, and exposes actions to manage lock users. [ISEO Argo BLE](https://www.home-assistant.io/integrations/iseo_argo_ble)

### Local Harbor Sleep monitoring

(2026.8.0) Connect a Harbor Sleep baby monitor on your local network to read temperature, Wi-Fi signal strength, and stream quality as sensors. [Harbor Sleep](https://www.home-assistant.io/integrations/harbor)

### Local UniFi Access

(2026.4) The UniFi Access integration manages locks, doors, and access readers over the local network and receives real-time device status. [UniFi Access](https://www.home-assistant.io/integrations/unifi_access)

### motionEye setup without a username

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, you can leave the motionEye username field empty when configuring the integration. [Username handling](https://github.com/home-assistant/core/pull/181270)

### NASweb alarm control panel

(2025.12-update-2) Arm or disarm a NASweb security system through its alarm control panel entity. [NASweb](https://www.home-assistant.io/integrations/nasweb)

### Ness Alarm polling interval

(2026.3-update-2) Starting in 2026.3.1, the Ness Alarm integration polls every five seconds. [Ness Alarm polling change](https://github.com/home-assistant/core/pull/164835)

### Nuki battery statistics

(2025.12-update-2) Starting in 2025.12.5, the Nuki battery sensor declares a state class for Recorder statistics. [Nuki battery metadata](https://github.com/home-assistant/core/pull/159756)

### ONVIF event webhooks

(2026-11-home-assistant-core-release-notes) Core 2026.11.1 generates a random webhook ID for ONVIF events. Starting in 2026.11.2, Home Assistant subscribes to webhook notifications only when it has a webhook URL. [Webhook IDs](https://github.com/home-assistant/core/pull/191606) · [Webhook subscription](https://github.com/home-assistant/core/pull/191846)

### Reolink audio and chime controls

(2025.9-update-2) Reolink adds separate speak and doorbell volume controls and a number entity for the chime silent time. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink battery camera setup

(2026.6) Supported battery cameras can connect directly to Home Assistant, with model and feature limitations. Use either the direct connection or the Home Hub or NVR connection for a given camera. [Reolink battery cameras](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Reolink camera and floodlight controls

(2025.7-update-2) Supported cameras now expose IR brightness, baby-cry sensitivity, and privacy mask switches. The integration also supports both PoE and Wi-Fi floodlights. [Reolink changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Reolink camera configuration

(2026.9) Set the floodlight's on and off schedule, synchronize the camera clock with a button, and set the anti-flicker frequency with a select entity. Supported devices also expose tamper alarm control. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink camera controls

(2025.12-update-2) Supported cameras gain an exposure mode selector and audio noise reduction controls. Starting in 2025.12.4, the integration skips the firmware check at startup. [Reolink](https://www.home-assistant.io/integrations/reolink) · [Firmware check](https://github.com/home-assistant/core/pull/158275)

### Reolink detection and day/night sensors

(2025.4-update-2) Supported Reolink cameras expose smart AI detection sensors and a day/night state sensor that can be used in automations. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink detection categories

(2025.11) Supported Reolink cameras can report bicycle detection and more specific person, vehicle, and animal detection types for automations. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink encoding, sirens, and lights

(2025.10) Supported Reolink cameras expose an encoding select entity, Home Hubs support sirens, and supported light entities offer color-temperature control. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink password length

(2025.4) Reolink passwords are limited to 31 characters. If an existing password is longer, the integration starts a reauthentication flow that asks you to change it. [Reolink password limit](https://github.com/home-assistant/core/pull/140789)

### Reolink pet chime

(2026.2-update-2) The Reolink integration adds a pet chime option for compatible devices, so pet detections can have a distinct sound. [Reolink changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Reolink pre-siren and detection entities

(2026.8-2) Supported Reolink devices expose pre-siren entities, and AI-detection binary sensors now use the motion device class. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink PTZ controls and patrol state

(2026.3-update-2) Supported cameras expose new diagonal and continuous-rotation PTZ buttons. The patrol switch reports the camera's current patrol state. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink recording controls

(2025.8-update-2) Use pre-recording entities and post-recording time controls to configure recording behavior on supported Reolink cameras. [Reolink](https://www.home-assistant.io/integrations/reolink)

### Reolink setup without ONVIF push

(2025.5-update-2) Starting in 2025.5.2, the Reolink integration can set up devices that lack ONVIF push support. [Reolink setup change](https://github.com/home-assistant/core/pull/144869)

### Risco panel clock

(2026.1) Call `risco.set_time` to synchronize a local alarm panel’s clock. [Risco](https://www.home-assistant.io/integrations/risco)

### Satel Integra transport

(2026.5) The integration now supports encrypted connections to Satel Integra panels. [Encrypted connections](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Schlage access codes

(2026.4) Schlage lock actions can add, delete, and retrieve access codes from automations and scripts. [Schlage](https://www.home-assistant.io/integrations/schlage)

### Two-way camera audio

(2026-11-home-assistant-documentation) Enable **Two-way audio** under **Settings > System > Labs** and open Home Assistant over HTTPS to use the talk button on a supported Matter or Reolink stream. Reolink cameras require RTSP for this feature. [Two-way audio](https://www.home-assistant.io/blog/2026/11/04/release-202611/#talk-back-through-your-cameras)

### UniFi Access door rules and event direction

(2026.5-update-2) Use the new select entity to apply a temporary door lock rule and access event direction to distinguish entry from exit. UniFi Discovery can now find Access consoles automatically, and setup warns when supplied with a UniFi Protect API key. [UniFi Access changes](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### UniFi Access duplicate events

(2026-10-home-assistant-core-release-notes) Core 2026.10.3 fixes duplicate events from the UniFi Access integration. Review any deduplication added to automations in response to the duplicate events. [UniFi Access event fix](https://github.com/home-assistant/core/pull/185160)

### UniFi Protect alarm and relay support

(2026.5) Use UniFi Protect 7.1 or later for the new alarm control panel, PoE and SuperLink siren entities, and SuperLink Relay switches. [UniFi Protect requirements](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### UniFi Protect alarm profiles

(2026.6-update-2) Use the new UniFi Protect select entity to switch alarm profiles from Home Assistant. [Alarm profile select](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### UniFi Protect API key setup

(2026.9) Select **API key only (limited feature set)** for a new or existing entry and use a key from the UniFi OS Console. This mode covers only alarm panels, cameras with streams and snapshots, and lights. [API key mode](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

### UniFi Protect detection switches

(2026.9) Smart detection and audio alarm switches are now available while recording is disabled. [Detection switches](https://github.com/home-assistant/core/pull/174963)

### UniFi Protect events with multiple object types

(2026.1-update-2) Starting in 2026.1.3, Protect can detect multiple smart object types in a single event. [Smart object detection](https://github.com/home-assistant/core/pull/161189)

### UniFi Protect host override

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.1, UniFi Protect honors the configured host override in public-only mode. [Host override](https://github.com/home-assistant/core/pull/181176)

### UniFi Protect PTZ presets and patrols

(2026.3) Use `unifiprotect.ptz_goto_preset` to send a supported camera to a preset. The PTZ patrol select entity reports live patrol state. [UniFi Protect](https://www.home-assistant.io/integrations/unifiprotect)

### UniFi Protect RTSPS certificates

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, the UniFi Protect integration skips certificate verification for its RTSPS camera streams. [UniFi Protect RTSPS handling](https://github.com/home-assistant/core/pull/184930)

## Energy, meters and charging

### Amber Electric site selection

(2026.6-update-2) Starting in 2026.6.4, the Amber Electric setup flow excludes closed sites from the site picker. [Amber Electric setup](https://github.com/home-assistant/core/pull/174084)

### AmberElectric forecasts

(2025.8-update-2) Use the new AmberElectric forecast actions to inform automations that schedule electricity use. [AmberElectric](https://www.home-assistant.io/integrations/amberelectric)

### Anglian Water account number

(2025.12) The Anglian Water integration tracks smart-meter water use and costs. Starting in 2025.12.1, the configuration entry requires an account number. [Anglian Water](https://www.home-assistant.io/integrations/anglian_water) · [Account number requirement](https://github.com/home-assistant/core/pull/157939)

### Besen charger over Bluetooth

(2026.9) Connect compatible Besen EV chargers over Bluetooth Low Energy through Home Assistant's Bluetooth support or an ESPHome Bluetooth proxy. [Besen](https://www.home-assistant.io/integrations/besen)

### Blue Current charging sessions

(2025.10-update-2) Start a charging session from an automation using the new Blue Current start charge session action. [Blue Current](https://www.home-assistant.io/integrations/blue_current)

### Duke Energy history retrieval

(2025.4-update-2) Starting in 2025.4.3, the Duke Energy integration limits retrieval to energy data from the account's service start date onward. [Service start date](https://github.com/home-assistant/core/pull/136054)

### EARN-E P1 meter readings

(2026.5-update-2) The EARN-E P1 integration receives live electricity and gas readings pushed by the meter over the local network. [EARN-E P1 Meter](https://www.home-assistant.io/integrations/earn_e_p1)

### eGauge energy monitors

(2026.1-update-2) Use the eGauge integration to read residential or commercial energy monitors, including installations that monitor solar generation. [eGauge](https://www.home-assistant.io/integrations/egauge)

### eGauge virtual registers

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.2, the eGauge integration supports virtual registers through `egauge-async` 0.6.0. [eGauge virtual registers](https://github.com/home-assistant/core/pull/192004)

### energieleser local meter readings

(2026.7-update-2) The energieleser integration reads consumption from stromleser, gasleser, wasserleser, and wärmeleser devices over their local HTTP API. [energieleser](https://www.home-assistant.io/integrations/energieleser)

### EnergyID data export

(2025.12-update-2) Use the EnergyID integration to send Home Assistant data to EnergyID for tracking and benchmarking. [EnergyID](https://www.home-assistant.io/integrations/energyid)

### Enphase Envoy AC battery controls

(2026.8-2) Enphase Envoy exposes ACB battery sensors and adds sleep and wake controls. [Enphase Envoy](https://www.home-assistant.io/integrations/enphase_envoy)

### Enphase Envoy panel DC measurements

(2025.7-update-2) Use Enphase Envoy to monitor DC voltage and current for individual solar panels. [Enphase Envoy changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Enphase IQ Meter Collar and C6 Combiner

(2025.9-update-2) The Enphase Envoy integration adds support for the IQ Meter Collar and C6 Combiner. [Enphase Envoy](https://www.home-assistant.io/integrations/enphase_envoy)

### ENTSO-E loading block

(2025.12-update-2) Version 2025.12.1 blocks the `entsoe` integration from loading. [Loading change](https://github.com/home-assistant/core/pull/158036)

### Envertech EVT800 power and energy

(2026.7-update-2) Use the Envertech EVT800 integration to receive the microinverter's power and energy readings over the local network. [Envertech EVT800](https://www.home-assistant.io/integrations/envertech_evt800)

### Essent dynamic prices

(2025.12-update-2) The Essent integration exposes electricity and gas prices for customers on variable pricing contracts in the Netherlands. [Essent](https://www.home-assistant.io/integrations/essent)

### Essent update interval

(2026.1-update-2) Starting in 2026.1.2, Essent refreshes its data once an hour. [Essent polling interval](https://github.com/home-assistant/core/pull/160959)

### Fronius backup mode sensor

(2026.8.0) Use the new binary sensor to detect when the system enters or leaves backup mode. [Fronius](https://www.home-assistant.io/integrations/fronius)

### Green Planet Energy cheapest intervals

(2026.7) Use the Green Planet Energy actions to find a contiguous low-cost period for a load that needs to run for longer than a single price interval. [Energy price actions](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations)

### Green Planet Energy daily price times

(2026.3-update-2) Use the new timestamp sensors for the day's lowest and highest electricity prices to schedule loads. [Green Planet Energy](https://www.home-assistant.io/integrations/green_planet_energy)

### Green Planet Energy hourly pricing

(2026.2) The Green Planet Energy integration provides hourly electricity prices. Use 2026.2.2 or later for corrected price unit conversion. [New integrations](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-integrations) · [Price conversion fix](https://github.com/home-assistant/core/pull/162511)

### Green Planet Energy price retrieval

(2026.9) Call `green_planet_energy.get_prices` to retrieve electricity prices for a specified period in a script or automation. [Price retrieval](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

### Greencell charger telemetry over MQTT

(2026.7-update-2) Connect Greencell charging devices over MQTT to track charging sessions, charger status, voltage, current, and power. [Greencell](https://www.home-assistant.io/integrations/greencell)

### Growatt inverter controls

(2025.11) The Growatt integration can control MIN/TLX inverters and enable grid charging. Use 2025.11.1 or later if a legacy Growatt configuration entry fails to authenticate after upgrading. [Growatt](https://www.home-assistant.io/integrations/growatt_server) · [Legacy entry fix](https://github.com/home-assistant/core/pull/155993)

### Growatt power and energy sensor statistics

(2025.12) Starting in 2025.12.3, Growatt power and energy sensors declare a `state_class` for Recorder statistics. [Growatt sensor metadata](https://github.com/home-assistant/core/pull/158705)

### HomeWizard battery charge modes

(2026.1) Select **Zero charge only** or **Zero discharge only** to constrain the battery in one direction. [HomeWizard](https://www.home-assistant.io/integrations/homewizard)

### HomeWizard battery group mode

(2025.7) Use battery group mode to control how HomeWizard batteries charge and discharge. [HomeWizard changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### HomeWizard charging and battery group sensors

(2026.6) HomeWizard charging strategies support smart charging, and battery groups expose target-power and group-power sensors. [HomeWizard charging](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### HomeWizard total consumption readings

(2025.10-update-2) Use 2025.10.3 or later if a HomeWizard sensor with the `total_increasing` state class reports spurious zeroes. [HomeWizard readings](https://github.com/home-assistant/core/pull/154264)

### Hypontech Cloud load, grid, and battery sensors

(2026.7-update-2) Hypontech Cloud now exposes load, grid, and battery sensors alongside inverter production data. [Hypontech Cloud](https://www.home-assistant.io/integrations/hypontech)

### Hypontech solar production

(2026.3-update-2) The Hypontech Cloud integration exposes inverter power production, energy yields, and system status. Use 2026.3.3 or later for the corrected plant power unit when output exceeds 1,000 W. [Hypontech Cloud](https://www.home-assistant.io/integrations/hypontech) · [Power unit correction](https://github.com/home-assistant/core/pull/165959)

### Imeon inverter energy monitoring

(2025.5) Use the Imeon Inverter integration to monitor battery and solar usage in the Energy dashboard. [Imeon Inverter](https://www.home-assistant.io/integrations/imeon_inverter)

### Imeon inverter sensor metadata

(2025.8-update-2) Starting in 2025.8.3, Imeon inverter sensors report corrected units and device classes. Check templates that apply a fixed unit conversion to their readings. [Sensor unit and class fix](https://github.com/home-assistant/core/pull/150847)

### IOmeter sensor updates

(2026-11-home-assistant-core-release-notes) Core 2026.11.3 rolls the `iometer` dependency back from 1.0.3 to 1.0.2 to restore sensor updates. [IOmeter dependency rollback](https://github.com/home-assistant/core/pull/193267)

### IOmeter three-phase readings

(core-changelogs) IOmeter exposes per-phase readings for supported three-phase electricity meters. [IOmeter](https://www.home-assistant.io/integrations/iometer)

### Kostal Plenticore installer login

(2025.6) The Kostal Plenticore integration now accepts an installer login. [Kostal Plenticore](https://www.home-assistant.io/integrations/kostal_plenticore)

### Kostal Plenticore inverter power limit

(2026.4-update-2) Use the active power limit control to adjust the solar inverter's output power from Home Assistant. [Kostal Plenticore](https://www.home-assistant.io/integrations/kostal_plenticore)

### Local Homevolt battery readings

(2026.3-update-2) The Homevolt integration reads battery power, energy, voltage, temperature, and status over the local network. Use 2026.3.1 or later for the corrected energy unit. [Homevolt](https://www.home-assistant.io/integrations/homevolt) · [Energy unit correction](https://github.com/home-assistant/core/pull/164959)

### Local IOmeter readings

(2025.3-update-2) Use the IOmeter integration to read data locally from an IOmeter device. [IOmeter](https://www.home-assistant.io/integrations/iometer)

### Local Solarman energy devices

(2026.4) Use the Solarman integration over the local network for energy production and consumption readings and supported smart plugs and meter readers. [Solarman](https://www.home-assistant.io/integrations/solarman)

### NexBlue charger telemetry

(2026.9) Connect the charger account to discover its chargers and get read-only sensors for charging state, power, and session and lifetime energy. [NexBlue](https://www.home-assistant.io/integrations/nexblue)

### Nord Pool normalized price indices

(2025.8-update-2) Use the new Nord Pool action to obtain normalized price indices for price-based automations. [Nord Pool](https://www.home-assistant.io/integrations/nordpool)

### Nord Pool price binary sensor

(2026.6-update-2) Nord Pool now exposes a binary sensor for price-based automations, so you can use its state as a trigger or condition. [Nord Pool additions](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Nord Pool quarter-hour intervals

(2025.10) Use 2025.10.1 or later for corrected Nord Pool handling of 15-minute intervals. [Interval fix](https://github.com/home-assistant/core/pull/153350)

### NRGkick local charging data

(2026.2) The NRGkick integration monitors Gen2 mobile EV chargers locally, including charging state, energy, power by phase, and device temperatures. In 2026.2.3, the vehicle-connected timestamp only updates while a vehicle is connected. [New integrations](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-integrations) · [Connection timestamp](https://github.com/home-assistant/core/pull/163292)

### Ohme charging controls

(2026.6-update-2) Set the charger's state-of-charge input through a number entity and toggle solar boost through a switch entity. [Ohme controls](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Ohme sensor statistics

(2025.12-update-2) Starting in 2025.12.3, Ohme sensors declare the `measurement` state class for Recorder statistics. [Ohme sensor metadata](https://github.com/home-assistant/core/pull/158541)

### Older SolarLog devices

(2025.12) Use 2025.12.5 or later for older SolarLog devices that need unquoted cookies. [SolarLog compatibility](https://github.com/home-assistant/core/pull/157839)

### Older Wallbox models without Eco-Smart data

(2025.6-update-2) Starting in 2025.6.2, the Wallbox integration handles responses from older models that omit the Eco-Smart field. [Wallbox compatibility](https://github.com/home-assistant/core/pull/146847)

### OMIE electricity prices

(2026.5-update-2) The OMIE integration exposes current-hour and next-hour day-ahead spot prices for both Spain and Portugal. Use the sensors for the relevant market when scheduling loads. [OMIE](https://www.home-assistant.io/integrations/omie)

### OMIE prices by date

(2026.8-2) Use the new OMIE action to retrieve electricity prices for a specific date in a script or automation. [OMIE](https://www.home-assistant.io/integrations/omie)

### OpenEVSE charging switches

(2026.9) Use switches to divert surplus solar power to charging, enable the current shaper to limit charging current, or manually force charging on or off. [OpenEVSE](https://www.home-assistant.io/integrations/openevse)

### OpenEVSE manual override

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, requesting the current manual override state leaves that state in place. Automations can repeat the same request without toggling the override. [OpenEVSE override behavior](https://github.com/home-assistant/core/pull/185257)

### Opower grid exports and compensation

(2025.5) Opower separates grid exports and export compensation from consumption and cost. In the Energy dashboard, add `Opower {utility name} elec {account number} return` under **Return to grid** and use `Opower {utility name} elec {account number} compensation` to track the credit. [Opower export statistics](https://github.com/home-assistant/core/pull/135258)

### Powerfox gas meters

(2026.2) The Powerfox integration supports gas meters as well as electricity meters. [Powerfox support](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Powerfox local readings

(2026.3) Use the Powerfox Local integration to read a Poweropti device directly over the local network. [Powerfox Local](https://www.home-assistant.io/integrations/powerfox_local)

### Powerwall 3 support

(2026.7) The Tesla Powerwall integration supports Powerwall 3 and adds sensors for operation mode and maximum charge and discharge power. [Powerwall changes](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations)

### Silla Prism charger telemetry

(2026.9) Provide the MQTT topic shown in the Silla app to monitor the wallbox through its local MQTT API. The integration exposes charging status, electrical readings, and session and lifetime energy. [Silla Prism](https://www.home-assistant.io/integrations/silla_prism)

### Smart Meter B Route

(2025.10-update-2) Use the Smart Meter B Route integration to read real-time energy consumption from a Japanese smart meter that supports the B Route protocol. [Smart Meter B Route](https://www.home-assistant.io/integrations/route_b_smart_meter)

### Sofar inverter setup

(2026.9) Connect a PV-only or hybrid inverter over Modbus TCP, directly or through a TCP bridge. Setup detects the inverter model automatically. [Sofar Inverter Modbus](https://www.home-assistant.io/integrations/sofar)

### SolarEdge battery sensors

(2026.5) Enable the battery sensors you need in the entity registry because they start disabled. The integration provides aggregate daily charge and discharge energy and per-battery daily energy, state of charge, and current power. [SolarEdge battery sensors](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### SolarEdge module statistics after gaps

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, SolarEdge module statistics retain their accumulated sum across gaps in the data. [SolarEdge statistics fix](https://github.com/home-assistant/core/pull/186753)

### Teleinfo meter setup

(2026.5) Connect a Teleinfo USB adapter to the TIC output of a Linky or compatible older French electricity meter. Add the integration manually in 2026.5.3 and later because that patch disabled USB discovery. [Teleinfo](https://www.home-assistant.io/integrations/teleinfo) · [USB discovery change](https://github.com/home-assistant/core/pull/170933)

### Tesla Fleet OAuth scopes

(2026.4-update-2) Starting in 2026.4.1, Tesla Fleet refreshes OAuth scopes during reauthentication and correctly handles the scope for charge-current control. [Charge-current scope](https://github.com/home-assistant/core/pull/166919) · [Scope refresh](https://github.com/home-assistant/core/pull/166920)

### Tesla Fleet partner registration across regions

(2026.2-update-2) Starting in 2026.2.2, Tesla Fleet partner registration uses all regions. [Partner registration change](https://github.com/home-assistant/core/pull/162525)

### Tesla Wall Connector power calculation

(2026.8) Set the integration's power calculation to match single-phase or split-phase service, or three-phase service, so the total power reading reflects the installation. [Tesla Wall Connector](https://www.home-assistant.io/integrations/tesla_wall_connector)

### Tesla Wall Connector sensors

(2026.8.0) Use the new vehicle current and Wi-Fi signal sensors to monitor the connected vehicle's current draw and the Wall Connector's signal strength. [Tesla Wall Connector](https://www.home-assistant.io/integrations/tesla_wall_connector)

### Teslemetry charging and preconditioning

(2025.9) Use the new Teslemetry actions to control Tesla charging and preconditioning from automations. [Teslemetry](https://www.home-assistant.io/integrations/teslemetry)

### Teslemetry cover states with missing data

(2026.7-update-2) Starting in 2026.7.2, Teslemetry only reports a cover as open or closed when it has the data to determine that state. [Teslemetry cover states](https://github.com/home-assistant/core/pull/175748)

### Teslemetry hazard lights and valet mode

(2025.6-update-2) Teslemetry exposes a hazard lights binary sensor, a valet mode switch, and a credit balance sensor. [Teslemetry changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Teslemetry rear defroster and tonneau

(core-changelogs) Use the rear defroster binary sensor to detect when it is active and the Cybertruck tonneau cover entity to open or close the bed cover. [Teslemetry](https://www.home-assistant.io/integrations/teslemetry)

### Teslemetry reauthentication on login errors

(2026.7-update-2) Starting in 2026.7.2, Teslemetry starts its reauthentication flow when it receives a `LoginRequired` error. [Teslemetry reauthentication](https://github.com/home-assistant/core/pull/174255)

### Teslemetry seat cooling and Tessie navigation

(2026.8.0) Teslemetry exposes seat cooler controls. Tessie exposes a text entity for setting the navigation destination. [Teslemetry](https://www.home-assistant.io/integrations/teslemetry) · [Tessie](https://www.home-assistant.io/integrations/tessie)

### Teslemetry tariff schedules

(2026.4) Use the Teslemetry energy price calendar to read the buy and sell tariff schedules, including time-of-use periods. [Teslemetry](https://www.home-assistant.io/integrations/teslemetry)

### Tessie energy history

(2026.3-update-2) The Tessie integration provides energy history for the Energy dashboard and adds grid and island status sensors for energy sites. Vehicles gain an energy remaining sensor and battery health diagnostics. [Tessie](https://www.home-assistant.io/integrations/tessie)

### Tessie live energy setup

(2025.4-update-2) Starting in 2025.4.3, Tessie sets up live energy data only if its Energy Live API check succeeds. [Energy Live API check](https://github.com/home-assistant/core/pull/142510)

### Tibber EV charging controls and sensors

(2026.2-update-2) Tibber adds binary sensors for EV charger status and more EV charging settings. The integration also adds temperature and grid sensors. [Tibber changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Update entities for Paperless-ngx, Immich, and LaMetric Time

(2025.7-update-2) These integrations now expose update entities for tracking available releases. [Integration changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Vehicle monitoring and idle charging power

(2025.8) The Volvo integration exposes vehicle information including battery status and location. Starting in 2025.8.3, the charging power sensor reports zero while charging is inactive. [Volvo](https://www.home-assistant.io/integrations/volvo) · [Charging power](https://github.com/home-assistant/core/pull/150797)

### Victron BLE charger and inverter support

(2026.8.0) The Victron BLE integration now supports Orion XS devices and inverters. [Victron BLE](https://www.home-assistant.io/integrations/victron_ble)

### Victron BLE reauthentication

(2026.4-update-2) Version 2026.4.2 fixes spurious reauthentication prompts triggered by unknown bitmask combinations. Version 2026.4.4 also fixes prompts triggered by unrecognized Bluetooth advertisement mode bytes. [Bitmask handling](https://github.com/home-assistant/core/pull/167809) · [Advertisement handling](https://github.com/home-assistant/core/pull/168209)

### Victron Bluetooth monitoring

(2025.12) Use Victron BLE to monitor compatible Victron Energy devices directly over Bluetooth Low Energy. [Victron BLE](https://www.home-assistant.io/integrations/victron_ble)

### Victron GX over MQTT

(2026.5) Use the Victron GX integration to monitor and control equipment connected to a GX device, such as a Cerbo GX, over MQTT. It covers inverters, solar chargers, battery systems, grid meters, and EV chargers. [Victron GX](https://www.home-assistant.io/integrations/victron_gx)

### Victron site statistics and forecasts

(2025.10) Use Victron Remote Monitoring to import site statistics and forecasts for both solar production and consumption from the VRM portal. [Victron Remote Monitoring](https://www.home-assistant.io/integrations/victron_remote_monitoring)

### Volvo reduced guard and engine status

(2025.12-update-2) Compatible vehicles get a button to enable reduced guard mode. Starting in 2025.12.4, engine status is enabled for all engine types. [Volvo](https://www.home-assistant.io/integrations/volvo) · [Engine status](https://github.com/home-assistant/core/pull/158437)

### Volvo vehicle controls

(2025.11-update-2) The Volvo integration adds button entities for vehicle controls. [Volvo](https://www.home-assistant.io/integrations/volvo)

### Wallbox charging schedule resume

(2026.7-update-2) Use the new Wallbox button entity to resume the charger's schedule when switching back from EcoSmart solar charging. [Wallbox](https://www.home-assistant.io/integrations/wallbox)

### Wallbox installations with multiple chargers

(2025.10-update-2) Use 2025.10.2 or later if the Wallbox integration hits API rate limits when managing multiple chargers. [Wallbox rate limits](https://github.com/home-assistant/core/pull/153074)

### WaterFurnace climate and energy

(2026.5-update-2) WaterFurnace geothermal systems now expose a climate entity and energy statistics for tracking energy use over time. [WaterFurnace additions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Watergate Sonic automatic shut-off

(core-changelogs) Use the switch entity to enable or disable automatic leak shut-off on the Sonic. [Watergate](https://www.home-assistant.io/integrations/watergate)

### Zinvolt output limit

(2026.6-update-2) Starting in 2026.6.2, the Zinvolt integration sets the maximum output to 2 kW when the device is unlocked. [Zinvolt output limit](https://github.com/home-assistant/core/pull/173367)

## Heating, cooling and air quality

### Actron Air controllers

(2025.11-update-2) Use the Actron Air integration to control Actron Air air conditioning controllers from Home Assistant. [Actron Air](https://www.home-assistant.io/integrations/actron_air)

### Actron Air mode switches

(2026.1-update-2) Use switch entities to control Away Mode, Continuous Fan, Quiet Mode, and Turbo Mode. [Actron Air](https://www.home-assistant.io/integrations/actron_air)

### Adax heating energy sensors

(2025.7-update-2) Adax exposes energy sensors for tracking heater consumption. [Adax changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Airobot air quality and hysteresis

(2026.1-update-2) Read air quality from Airobot sensor entities and adjust the hysteresis band through number entities. [Airobot](https://www.home-assistant.io/integrations/airobot)

### Airobot local thermostat control

(2025.12-update-2) Use the Airobot integration to monitor and control floor-heating thermostats over their local REST API. [Airobot](https://www.home-assistant.io/integrations/airobot)

### AirPatrol Wi-Fi control and sensors

(2026.1-update-2) Use AirPatrol Wi-Fi devices to control air conditioners from Home Assistant. The integration also exposes temperature and humidity sensors. [AirPatrol](https://www.home-assistant.io/integrations/airpatrol)

### Airthings Cloud illuminance

(2025.6-update-2) Airthings Cloud adds a sensor that reports illuminance in lux on supported devices. [Airthings Cloud changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Airzone Q-Adapt select entities

(2026.1-update-2) Use 2026.1.2 or later if Airzone Q-Adapt select entities fail. [Q-Adapt select fix](https://github.com/home-assistant/core/pull/160695)

### Awair absolute humidity

(2025.9-update-2) Awair now exposes an absolute humidity sensor that can be used in automations. [Awair](https://www.home-assistant.io/integrations/awair)

### Awair dew point

(2025.8-update-2) Use the new Awair dew point sensor as an input to humidity and condensation automations. [Awair](https://www.home-assistant.io/integrations/awair)

### Climate state restoration

(2025.11-update-2) Starting in 2025.11.2, climate state reproduction handles a `None` target temperature when restoring a captured state. [Climate state reproduction](https://github.com/home-assistant/core/pull/156220)

### Control4 climate devices

(2025.11-update-2) Use the Control4 integration for climate devices such as thermostats. [Control4](https://www.home-assistant.io/integrations/control4)

### Duco ventilation state

(2026.7-update-2) Use the new select entity to set the ventilation state of a Duco box node. [Duco](https://www.home-assistant.io/integrations/duco)

### Eurotronic Comet Blue thermostats

(2026.5-update-2) Use the Eurotronic Comet Blue integration to read status and set temperatures over Bluetooth. It also supports compatible Sygonix HT100 BT, Xavax Hama, and Lidl Silvercrest RT2000BT thermostats. [Eurotronic Comet Blue](https://www.home-assistant.io/integrations/eurotronic_cometblue)

### Flow-it ventilation

(2026.9) Flow-it discovers compatible ventilation systems on the local network and exposes fan speed and presets such as Auto and Boost. [Flow-it](https://www.home-assistant.io/integrations/flow_it)

### Fresh-r ventilation monitoring

(2026.4-update-2) Connect the Fresh-r integration to the Fresh-r cloud dashboard to monitor indoor air quality, CO₂ levels, and ventilation performance. [Fresh-r](https://www.home-assistant.io/integrations/freshr)

### Fujitsu FGLair fan-off mode

(2025.7) Starting in 2025.7.4, the Fujitsu FGLair integration includes fan off among its supported fan modes. [Fan modes](https://github.com/home-assistant/core/pull/149277)

### Fumis stove control

(2026.5-update-2) Connect a stove equipped with a Fumis WiRCU Wi-Fi module through the Fumis online service to read room temperature, change the target temperature, and turn the stove on or off. [Fumis](https://www.home-assistant.io/integrations/fumis)

### Generic Thermostat preset matching

(2025.2) Setting a Generic Thermostat's target temperature to a configured preset temperature automatically activates the matching preset.

### Google Nest fan timer

(2026.6-update-2) Use the new `nest.set_fan_timer` action in scripts or automations to configure a Nest thermostat's fan timer. [Nest fan timer](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Guntamatic local heater monitoring

(2026.6-update-2) The Guntamatic integration reads sensor data from the local web interface of supported wood and pellet heaters. [Guntamatic](https://www.home-assistant.io/integrations/guntamatic)

### Hanna pool measurements

(2025.12-update-2) A Hanna Pool Controller can provide pH, chlorine, oxidation-reduction potential (ORP), and water temperature to Home Assistant. [Hanna](https://www.home-assistant.io/integrations/hanna)

### Helty Flow local ventilation control

(2026.7-update-2) Use the Helty Flow integration to control ventilation units fitted with the smart Wi-Fi interface over the local network. [Helty Flow](https://www.home-assistant.io/integrations/helty)

### Homee sirens and thermostat support

(2025.7-update-2) Homee now provides a siren platform for supported devices and supports the HeatIt Thermostat TF056. [Homee changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Honeywell Lyric schedule status

(core-changelogs) Use the schedule status sensor to distinguish when the thermostat is following its schedule and when it is on a temporary hold. [Honeywell Lyric](https://www.home-assistant.io/integrations/lyric)

### HortiMaX Pro greenhouse readings

(2026.9) Connect a HortiMaX Pro greenhouse controller to read temperature, humidity, vent and screen position, irrigation volume, and energy use. The integration is read-only. [HortiMaX Pro](https://www.home-assistant.io/integrations/hortimax)

### Hot Spring polling interval

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, Home Assistant polls the spa every 60 seconds. [Hot Spring polling](https://github.com/home-assistant/core/pull/182150)

### Hot Spring spa control

(2026.9) Connect over the local network to monitor and control a spa fitted with the Connected Spa Kit 2 module. [Hot Spring](https://www.home-assistant.io/integrations/hotspring)

### Huum default temperature range

(2025.10-update-2) If the Huum API returns zero for the temperature range, Home Assistant falls back to the default range starting in 2025.10.4. [Huum temperature range](https://github.com/home-assistant/core/pull/153871)

### Independent horizontal swing

(2025.1) Climate integrations can now expose an independent horizontal swing control.

### IntelliClima filter maintenance

(core-changelogs) Use the filter-cleaning binary sensor to trigger a maintenance reminder when the filter needs cleaning. [IntelliClima](https://www.home-assistant.io/integrations/intelliclima)

### iZone duct temperatures

(core-changelogs) Use the supply and return air temperature sensors to monitor a ducted system. [iZone](https://www.home-assistant.io/integrations/izone)

### Levoit setup through VeSync

(2026.1) Find Levoit in the integration picker to set it up through VeSync. [Levoit](https://www.home-assistant.io/integrations/levoit)

### Local Trane thermostat control

(2026.3) The Trane Local integration controls supported Trane and American Standard thermostats over the local network using mutual TLS. [Trane Local](https://www.home-assistant.io/integrations/trane)

### Lyric authorization endpoint

(2026.5-update-2) Use 2026.5.4 or later to authorize the Lyric integration against its updated OAuth endpoint. [Lyric OAuth URL](https://github.com/home-assistant/core/pull/171181)

### MELCloud heat pump zone controls

(2026.8-2) For air-to-water heat pump zones, use on/off control, an operation-mode select, and a flow-temperature number. [MELCloud](https://www.home-assistant.io/integrations/melcloud)

### MELCloud Home climate control

(2026.7-update-2) Use the MELCloud Home integration for air conditioners and heat pumps connected to the MELCloud Home service. [MELCloud Home](https://www.home-assistant.io/integrations/melcloud_home)

### MELCloud Home energy reporting

(2026.8-2) MELCloud Home now reports energy consumption for connected equipment. [MELCloud Home](https://www.home-assistant.io/integrations/melcloud_home)

### Midea appliance controls and filter alerts

(core-changelogs) Supported appliances expose fan, humidifier, light, and switch controls, with select, number, and button entities for settings and common actions. Use the full dust filter binary sensor to trigger a filter maintenance reminder. [Midea](https://www.home-assistant.io/integrations/midea)

### Midea protocol devices

(2026.8.0) Use the Midea integration to monitor and control devices that speak the Midea protocol, including compatible air conditioners and air purifiers. [Midea](https://www.home-assistant.io/integrations/midea)

### Mill heating energy statistics

(2025.5) Use the Mill integration's statistics to track heating energy usage over time. [Mill](https://www.home-assistant.io/integrations/mill)

### Mitsubishi Comfort

(2026.6) Setup uses a Kumo Cloud account for discovery and credentials, then controls each indoor unit over the local network. Kumo Station outdoor units provide temperature monitoring. [Mitsubishi Comfort](https://www.home-assistant.io/integrations/mitsubishi_comfort)

### Modern Forms breeze mode

(core-changelogs) Modern Forms supports breeze mode, which automatically varies the fan speed. [Modern Forms](https://www.home-assistant.io/integrations/modern_forms)

### myUplink SMO20 priority

(2026-11-home-assistant-core-release-notes) Core 2026.11.2 adds a priority sensor for myUplink SMO20 devices. [SMO20 priority sensor](https://github.com/home-assistant/core/pull/192061)

### NeoPool light opt-in

(2026.9) Enable the light entity in integration options when a light is wired to the controller's relay. The controller cannot detect the light wiring. [NeoPool](https://www.home-assistant.io/integrations/neopool)

### NeoPool over Modbus TCP

(2026.8-2) Connect a compatible NeoPool controller over local Modbus TCP to monitor water chemistry, filtration, and hydrolysis. [NeoPool](https://www.home-assistant.io/integrations/neopool)

### Nest climate capabilities

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, Nest climate entities update `supported_features` from the thermostat's current device traits. [Nest supported features](https://github.com/home-assistant/core/pull/181660)

### NIBE heat pump binary coil mappings

(2025.7-update-2) Starting in 2025.7.2, the NIBE Heat Pump integration handles binary coils that use non-default mappings. [Binary coil compatibility](https://github.com/home-assistant/core/pull/148354)

### Optional Nexia HVAC run mode fields

(2026-11-home-assistant-core-release-notes) Starting in Core 2026.11.1, the fields for `nexia.set_hvac_run_mode` are optional. Automations can omit fields they do not need to set. [Nexia action fields](https://github.com/home-assistant/core/pull/190498)

### OSO Energy grid tariff optimization

(2026.1-update-2) Home Assistant 2026.1.1 adds a **Nettleie** optimization option for grid tariffs. [Nettleie option](https://github.com/home-assistant/core/pull/160494)

### OSO Energy holiday and away modes

(2025.8-update-2) Use the new holiday mode actions and custom away mode to schedule how an OSO water heater operates while you are away. [OSO Energy](https://www.home-assistant.io/integrations/osoenergy)

### Ouman EH-800 heating control

(2026.6-update-2) The Ouman EH-800 integration monitors and controls heating locally through climate, number, select, sensor, and valve entities. [Ouman EH-800](https://www.home-assistant.io/integrations/ouman_eh_800)

### PoolDose metering and dosing controls

(2026.1-update-2) PoolDose exposes water meter sensors, number entities for dosing targets, and select entities for the pool's operating mode. [PoolDose](https://www.home-assistant.io/integrations/pooldose)

### Prana ventilation control

(2026.2-update-2) Use the Prana integration to monitor and control Prana heat recovery ventilation units from Home Assistant. [Prana](https://www.home-assistant.io/integrations/prana)

### Qube heat pump hot water and switches

(2026.6-update-2) Control domestic hot water through a water heater entity with a boost mode for surplus energy. The integration also exposes switches for summer mode, the anti-legionella cycle, the heating curve, and heating demand. [Qube heat pump controls](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Qube Heat Pump monitoring

(2026.4) Connect to the Qube heat pump using Modbus TCP to read energy and operating data over the local network. [Qube Heat Pump](https://www.home-assistant.io/integrations/hr_energy_qube)

### Repeated Nest turn-on calls

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, `climate.turn_on` is idempotent for Nest thermostats, so an automation can call it repeatedly without changing the result. [Nest turn-on behavior](https://github.com/home-assistant/core/pull/182086)

### Ruuvi indoor air quality score

(2026.2-update-2) Ruuvi exposes the Indoor Air Quality Score (IAQS) as a sensor. [Ruuvi changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Saunum sauna control

(2025.12-update-2) Use the Saunum integration with a Leil sauna controller to monitor operation and control temperature and ventilation. [Saunum](https://www.home-assistant.io/integrations/saunum)

### Saunum session action

(2026.3) Use `saunum.start_session` to start a sauna session with a specified duration, target temperature, and fan duration in one action. [Saunum](https://www.home-assistant.io/integrations/saunum)

### SEKO PoolDose monitoring

(2025.9-update-2) Use the SEKO PoolDose integration to monitor temperature and chemical levels in a pool or spa. [SEKO PoolDose](https://www.home-assistant.io/integrations/pooldose)

### Senz OAuth configuration

(2025.12-update-2) In 2025.12.5, Senz uses updated OAuth2 URLs and requests the `openid` scope. [Senz OAuth update](https://github.com/home-assistant/core/pull/159265)

### Shelly climate and valve entities

(2025.11) The Shelly integration can now expose climate and valve entities. [Shelly](https://www.home-assistant.io/integrations/shelly)

### SmartThings appliance and climate controls

(2025.6) SmartThings adds support for water heaters, cooktops and hobs, and heat pump zone climates. Supported devices also gain controls for hood fan speeds, washer spin and soil levels, and valve positions. [SmartThings changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Somfy Thermostat PRO in Overkiz

(2026.8.0) Set up the Somfy Thermostat PRO through the Overkiz integration. [Overkiz](https://www.home-assistant.io/integrations/overkiz)

### SwitchBot Cloud humidifiers and climate controls

(2025.10-update-2) SwitchBot Cloud supports humidifiers and the Climate Panel. Supported air conditioners can now be turned off through the integration. [SwitchBot Cloud](https://www.home-assistant.io/integrations/switchbot_cloud)

### SwitchBot radiator thermostat support

(2025.12-update-2) The smart radiator thermostat is supported by both the SwitchBot and SwitchBot Cloud integrations. [SwitchBot](https://www.home-assistant.io/integrations/switchbot) · [SwitchBot Cloud](https://www.home-assistant.io/integrations/switchbot_cloud)

### Tado heating circuit selection

(2026.9) Choose the heating circuit that serves each zone when a system has multiple circuits. [Tado](https://www.home-assistant.io/integrations/tado)

### uHoo air quality monitors

(2026.2-update-2) The uHoo integration exposes indoor temperature, humidity, CO₂, and PM2.5 readings, along with uHoo’s virus and mold risk indices. [uHoo](https://www.home-assistant.io/integrations/uhoo)

### VeSync child lock

(2025.12-update-2) Use the child lock switch to control the lock on supported VeSync devices. [VeSync](https://www.home-assistant.io/integrations/vesync)

### VeSync LAP-V102S-AUSR support

(2025.5-update-2) Starting in 2025.5.1, the VeSync integration supports the LAP-V102S-AUSR. [VeSync device support](https://github.com/home-assistant/core/pull/144437)

### VeSync particulate readings

(2026.2-update-2) VeSync exposes PM1 and PM10 air quality readings as sensors on supported devices. [VeSync changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### VeSync tower fan speed

(2025.10-update-2) Starting in 2025.10.4, VeSync shows the fan speed for supported smart tower fans. [Tower fan speed](https://github.com/home-assistant/core/pull/154842)

### ViCare setup after quota exhaustion

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, ViCare retries setup if its API quota has been exhausted. [ViCare setup retry](https://github.com/home-assistant/core/pull/181629)

### Vistapool filtration schedules

(core-changelogs) Use the time entities for the three filtration intervals to set the pool pump's schedule from Home Assistant. [Vistapool](https://www.home-assistant.io/integrations/vistapool)

### Watts Vision + heating zones

(2026.1-update-2) Use the Watts Vision + integration to control individual heating zones. [Watts Vision +](https://www.home-assistant.io/integrations/watts)

### Watts Vision + HVAC state and timer

(2026.6-update-2) Watts Vision + climate entities expose HVAC action and preset modes, and the integration adds an action for timer mode. [Watts Vision + controls](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

## Integration setup

### Datadog setup

(2025.8) Add the Datadog integration through the UI. [Datadog UI setup](https://www.home-assistant.io/blog/2025/08/06/release-20258/#now-available-to-set-up-from-the-ui)

### DuckDNS setup

(2025.12) Add DuckDNS from **Settings > Devices & services**. [DuckDNS](https://www.home-assistant.io/integrations/duckdns)

### Existing integrations gain UI setup

(2026.2) Set up Namecheap DynamicDNS, OpenEVSE, Proxmox VE, and WaterFurnace from **Settings > Devices & services**. [UI setup additions](https://www.home-assistant.io/blog/2026/02/04/release-20262/#now-available-to-set-up-from-the-ui)

### Filter and NMBS setup

(2025.2) Filter and NMBS can now be configured through the integration UI.

### Integration setup from the UI

(2026.4) Set up Leviton Decora Wi-Fi and Orvibo under **Settings > Devices & services**. [UI setup additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#now-available-to-set-up-from-the-ui)

(2026.6) Set up Elgato Avea, openSenseMap, and OPNsense through **Settings > Devices & services**. [New UI setup flows](https://www.home-assistant.io/blog/2026/06/03/release-20266/#now-available-to-set-up-from-the-ui)

(2026.7) Set up SAJ Solar Inverter, SMTP, Swisscom Internet-Box, and UniFi AP from **Settings > Devices & services**. SMTP also exposes notify entities for sending email. [UI setup flows](https://www.home-assistant.io/blog/2026/07/01/release-20267/#now-available-to-set-up-from-the-ui) · [SMTP notify entities](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations)

(2026.8) AquaLogic and OpenWrt (luci) now support integration setup through the UI. [UI setup](https://www.home-assistant.io/changelogs/#now-available-to-set-up-from-the-ui)

(2026.9) Set up Flexit, Netio, and Remember The Milk in the UI. [UI setup](https://www.home-assistant.io/blog/2026/09/02/release-20269/#now-available-to-set-up-from-the-ui)

### Integration setup in the UI

(2026.3) InfluxDB, Ness Alarm, and Splunk can now be configured from the integrations UI. [UI setup](https://www.home-assistant.io/blog/2026/03/04/release-20263/#now-available-to-set-up-from-the-ui)

### KNX entity setup in the UI

(2026.1) Configure time, date, datetime, sensor, scene, text, and fan entities through the KNX UI. [KNX](https://www.home-assistant.io/integrations/knx)

### London Underground UI setup

(2025.11) Add London Underground from **Settings > Devices & services**. [London Underground](https://www.home-assistant.io/integrations/london_underground)

### Nederlandse Spoorwegen and Satel Integra setup

(2025.10) Both integrations can now be configured from the UI. Use 2025.10.1 or later for Satel Integra YAML imports to avoid creating new binary sensor entities during import. [UI setup](https://www.home-assistant.io/blog/2025/10/01/release-202510/#now-available-to-set-up-from-the-ui) · [Satel Integra import fix](https://github.com/home-assistant/core/pull/153419)

### Niko Home Control setup

(2025.1) Niko Home Control can now be set up through the integration UI.

### PJLink and Pico TTS setup

(2026.5) PJLink and Pico TTS can now be added from the integrations UI. [UI setup](https://www.home-assistant.io/blog/2026/05/06/release-20265/#now-available-to-set-up-from-the-ui)

### STIEBEL ELTRON setup

(2025.5) STIEBEL ELTRON can now be configured through the integrations UI. [STIEBEL ELTRON](https://www.home-assistant.io/integrations/stiebel_eltron)

### VIVOTEK setup

(2026.1) Set up VIVOTEK through the integrations UI. [VIVOTEK](https://www.home-assistant.io/integrations/vivotek)

## Lighting, covers and home control

### AiDot local lighting control

(2026.6-update-2) The AiDot integration controls supported Wi-Fi lights, including A19 and BR30 bulbs, over the local network without a cloud connection. [AiDot](https://www.home-assistant.io/integrations/aidot)

### Aladdin Connect garage doors

(2025.9) Add the Aladdin Connect integration to monitor and control supported Genie garage doors. [Aladdin Connect](https://www.home-assistant.io/integrations/aladdin_connect)

### BleBox firmware and cover controls

(2026.6-update-2) BleBox update entities expose installed and latest firmware versions and can install updates from Home Assistant. Supported covers and shutters gain tilt-only mode and 180-degree tilt. [BleBox changes](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Bond host retention

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, the Bond integration keeps its known host address while Zeroconf continues to announce the device at that address. [Bond host retention](https://github.com/home-assistant/core/pull/181975)

### Casper Glow brightness over Bluetooth

(2026.4-update-2) The Casper Glow integration controls portable sleep lights over Bluetooth, including brightness adjustments from bedtime automations. [Casper Glow](https://www.home-assistant.io/integrations/casper_glow)

### Cync devices

(2025.10-update-2) Use the Cync integration for supported GE Lighting devices, including lights originally sold as C by GE. [Cync](https://www.home-assistant.io/integrations/cync)

### DALI lighting integrations

(2025.11) Use Sunricher DALI for Sunricher systems or Lunatone Gateway for lighting exposed through a Lunatone DALI gateway. [Sunricher DALI](https://www.home-assistant.io/integrations/sunricher_dali) · [Lunatone Gateway](https://www.home-assistant.io/integrations/lunatone)

### Edifier infrared speaker control

(2026.7-update-2) Pair Edifier Infrared with a configured IR transmitter to control the speaker. Commands are one-way, so the integration reports assumed state. [Edifier Infrared](https://www.home-assistant.io/integrations/edifier_infrared)

### Fluss+ Button

(2026.1-update-2) Connect a Fluss+ Button to control your smart home through Home Assistant. [Fluss+](https://www.home-assistant.io/integrations/fluss)

### Fluss+ cover entities

(2026.7-update-2) Use Fluss+ cover entities to control supported gates and garage doors. [Fluss+](https://www.home-assistant.io/integrations/fluss)

### Fourth-generation Shelly Flood support

(2025.3-update-2) Use the Shelly integration to add fourth-generation Shelly Flood sensors. [Shelly integration changes](https://www.home-assistant.io/blog/2025/03/05/release-20253/#noteworthy-improvements-to-existing-integrations)

### Govee local light effects

(2025.3-update-2) Select effects for supported lights through the Govee lights local integration. [Govee integration changes](https://www.home-assistant.io/blog/2025/03/05/release-20253/#noteworthy-improvements-to-existing-integrations)

### Homee fans and alarm panels

(2025.6-update-2) The Homee integration now exposes supported fans and alarm control panels as Home Assistant entities. [Homee changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### HomeKit Bridge air purifiers

(2025.5) HomeKit Bridge can expose supported air purifier entities to Apple Home. [HomeKit Bridge](https://www.home-assistant.io/integrations/homekit)

### HomeKit Controller water level

(2026.3-update-2) Supported HomeKit devices now expose water-level sensor entities that you can use in automations, for example to detect when a humidifier needs refilling. [HomeKit Controller](https://www.home-assistant.io/integrations/homekit_controller)

### HomeKit Device duration and diagnostics

(core-changelogs) More HomeKit accessories expose duration, fault, and low-battery sensors. Use valve duration to track how long a valve has been running and the diagnostic sensors to flag faults or low batteries. [HomeKit Device](https://www.home-assistant.io/integrations/homekit_controller)

### HomeKit Device fan activity

(2025.4-update-2) Starting in 2025.4.2, HomeKit Device climate entities report an active fan through `hvac_action` even when heating and cooling are off. [Fan activity reporting](https://github.com/home-assistant/core/pull/142443)

### HomeKit TV power

(2025.4-update-2) TVs exposed through the HomeKit integration support on and off controls in Apple Home. [HomeKit](https://www.home-assistant.io/integrations/homekit)

### HomematicIP Cloud carbon dioxide sensor

(core-changelogs) Use the CO₂ sensor on supported devices to trigger ventilation based on room readings. [HomematicIP Cloud](https://www.home-assistant.io/integrations/homematicip_cloud)

### HomematicIP Cloud doorbell events

(2025.5-update-2) Starting in 2025.5.2, a doorbell activation emits a single event. Automations that work around duplicate events can rely on one event per activation. [Doorbell event change](https://github.com/home-assistant/core/pull/144357)

### HomematicIP entity recovery

(2026.2-update-2) Starting in 2026.2.3, HomematicIP entities recover when the access point reconnects to the cloud. [HomematicIP recovery](https://github.com/home-assistant/core/pull/162575)

### Hue Bridge Pro MotionAware sensors

(2025.10) The Hue integration supports MotionAware sensors on the Hue Bridge Pro. [Philips Hue](https://www.home-assistant.io/integrations/hue)

### Kaiser Nienhaus setup

(2025.6-update-2) Set up supported Kaiser Nienhaus devices using Motionblinds. The Kaiser Nienhaus entry points to that integration. [Kaiser Nienhaus](https://www.home-assistant.io/integrations/kaiser_nienhaus)

### KlikAanKlikUit RF control

(2026.7-update-2) The KlikAanKlikUit integration controls self-learning devices at 433.92 MHz. It reports assumed state because the devices send no feedback. [KlikAanKlikUit](https://www.home-assistant.io/integrations/klik_aan_klik_uit)

### LIFX pulse effect color temperature

(2026.3-update-2) The `lifx.effect_pulse` action now rejects the mired `color_temp` argument. Pass the equivalent Kelvin value as `color_temp_kelvin`. [Pulse effect migration](https://github.com/home-assistant/core/pull/161848)

```yaml
actions:
  - action: lifx.effect_pulse
    target:
      entity_id: light.living_room
    data:
      color_temp_kelvin: 4000
```

### LIFX themes on newer lights

(2025.9-update-2) The LIFX integration adds theme support for newer LIFX devices in 2025.9.2. [LIFX theme compatibility](https://github.com/home-assistant/core/pull/151898)

### Lutron Caséta multi-tap actions

(2025.10) Use multi-tap button actions as automation inputs through the Lutron Caséta integration. [Lutron Caséta](https://www.home-assistant.io/integrations/lutron_caseta)

### Nanoleaf discovery during manual setup

(2025.8-update-2) Starting in 2025.8.3, starting a manual Nanoleaf setup dismisses the corresponding discovery flow. [Nanoleaf setup flow](https://github.com/home-assistant/core/pull/150818)

### Niko Home Control heating zones

(2025.12-update-2) Control Niko heating zones through climate entities. [Niko Home Control](https://www.home-assistant.io/integrations/niko_home_control)

### Niko Home Control scenes

(2025.11-update-2) Niko Home Control now adds its scenes to Home Assistant, where you can use them in automations. [Niko Home Control](https://www.home-assistant.io/integrations/niko_home_control)

### OpenDisplay e-paper displays

(2026.4) Home Assistant discovers OpenDisplay e-paper devices over Bluetooth LE and can send images to them. [OpenDisplay](https://www.home-assistant.io/integrations/opendisplay)

### OpenDisplay Flex diagnostics

(2026.5-update-2) OpenDisplay Flex devices expose chip temperature from passive Bluetooth advertisements. Battery- and solar-powered units also expose battery percentage and voltage. [OpenDisplay diagnostics](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### OpenRGB lighting control

(2025.11-update-2) Use the OpenRGB integration to control RGB lighting across supported hardware brands. [OpenRGB](https://www.home-assistant.io/integrations/openrgb)

### Overkiz contact sensors and towel dryer controls

(2026.8-2) Overkiz contact sensors gain separate window and tilt binary sensors. The supported electric towel dryer exposes number entities for boost and drying duration. [Overkiz](https://www.home-assistant.io/integrations/overkiz)

### Overkiz cover states and controls

(2026.5-update-2) Starting in 2026.5.1, Overkiz sets `is_closed` to `None` when a device reports an unknown cover state. Version 2026.5.3 adds tilt control for `UpDownSheerScreen` covers and a stop command for pergola horizontal awnings. [Unknown states](https://github.com/home-assistant/core/pull/170081) · [Sheer-screen tilt](https://github.com/home-assistant/core/pull/170563) · [Awning stop command](https://github.com/home-assistant/core/pull/171034)

### Overkiz Rexel Energeasy Connect

(2026.7) Overkiz supports Rexel Energeasy Connect through its cloud and local APIs. Use 2026.7.1 or later for the local setup fix, and 2026.7.2 or later for the fix to cloud OAuth sessions expiring after a day. [Overkiz support](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations) · [Local setup](https://github.com/home-assistant/core/pull/175409) · [OAuth session](https://github.com/home-assistant/core/pull/176010)

### Overkiz water consumption statistics

(2025.10-update-2) Use 2025.10.3 or later for the corrected state class on Overkiz water consumption sensors. [Water consumption state class](https://github.com/home-assistant/core/pull/154164)

### Philips Hue Bluetooth control

(2025.12) Use the Philips Hue BLE integration to control Hue Bluetooth lights directly. A Hue Bridge is optional for this setup. [Philips Hue BLE](https://www.home-assistant.io/integrations/hue_ble)

### Relative brightness in LIFX actions

(2025.7-update-2) Starting in 2025.7.4, `lifx.set_state` correctly applies relative brightness changes from `brightness_step` and `brightness_step_pct`. [Brightness step fix](https://github.com/home-assistant/core/pull/149217)

### Shelly cameras

(2026.9) Shelly cameras expose a camera entity, motion detection, and a privacy switch that disables the lens. [Shelly](https://www.home-assistant.io/integrations/shelly)

### Shelly circuit breakers

(2026.8-2) The Shelly integration supports on/off control for circuit breakers and exposes output-state and safety-switch sensors. [Shelly](https://www.home-assistant.io/integrations/shelly)

### Shelly HTTPS-only mode

(2026.8) Generation 2 and newer Shelly devices with firmware 2.0 can use Enhanced Security, the firmware's HTTPS-only mode, with the integration. [Shelly](https://www.home-assistant.io/integrations/shelly)

### Shelly integration aliases

(2025.4-update-2) Set up supported FrankEver, LinkedGo, and Ogemray devices through the Shelly integration. [New virtual integrations](https://www.home-assistant.io/blog/2025/04/02/release-20254/#new-integrations)

### Shelly multichannel sub-devices

(2025.6) Shelly represents channels on multichannel hardware as sub-devices. Starting in 2025.6.2, the main device’s area is used as the suggested area for its sub-devices. [Shelly changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations) · [Suggested area](https://github.com/home-assistant/core/pull/146810)

### Shelly occupancy

(2026.6-update-2) Supported Shelly devices now expose occupancy as a binary sensor for dashboards and automations. [Shelly occupancy](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Shelly presence and virtual components

(2025.10-update-2) Shelly exposes presence and presence zone entities and supports virtual buttons and object-based entities. Use 2025.10.2 or later for the updated presence zone firmware API. [Shelly](https://www.home-assistant.io/integrations/shelly) · [Presence zone compatibility](https://github.com/home-assistant/core/pull/153737)

### Shelly script events

(2025.3) Shelly scripts can now expose event entities in Home Assistant.

### Shelly tilt, rotation, and playback entities

(2026.5-update-2) Shelly Cury exposes tilt and rotation binary sensors, and the Shelly Wall Display exposes a media player entity for its built-in audio playback. [Shelly additions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Shelly Wall Display XL motion detection

(core-changelogs) Use the Wall Display XL's motion sensor as an automation trigger. [Shelly](https://www.home-assistant.io/integrations/shelly)

### Sleeping Shelly RPC devices

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.1, Shelly adds newly supported entities for a restored sleeping RPC device when it wakes. Check for the entities after the device's next wake. [Shelly entity setup](https://github.com/home-assistant/core/pull/190447)

### SwitchBot air purifier controls

(2026.5-update-2) Supported SwitchBot air purifiers gain percentage-based fan speed control and a button to toggle the built-in light sensor. [Air purifier controls](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### SwitchBot Bot cloud webhooks

(2026.4) Starting in 2026.4.2, the SwitchBot Cloud integration enables webhook updates for Bot devices. [SwitchBot webhook support](https://github.com/home-assistant/core/pull/165647)

### SwitchBot Cloud fan support

(2025.8-update-2) SwitchBot Cloud now exposes fan entities for supported devices. [SwitchBot Cloud](https://www.home-assistant.io/integrations/switchbot_cloud)

### SwitchBot Cloud lights and curtains

(core-changelogs) Use SwitchBot Cloud to control Permanent Outdoor Lights and the Curtain4 motor. [SwitchBot Cloud](https://www.home-assistant.io/integrations/switchbot_cloud)

### SwitchBot Contact Sensor button events

(2026.7-update-2) Use the Contact Sensor's button event entity to trigger automations on button presses. [SwitchBot](https://www.home-assistant.io/integrations/switchbot)

### SwitchBot device support

(2026.6-update-2) The SwitchBot integration adds support for the Permanent Outdoor Light, Weather Station, Lock Vision, Lock Vision Pro, and Lock Pro Wi-Fi. The Meter CO₂ gains a display time offset number entity, and the Air Purifier exposes LED settings. [SwitchBot additions](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### SwitchBot evaporative humidifiers

(2025.7-update-2) The SwitchBot integration now supports evaporative humidifiers. [SwitchBot changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### SwitchBot garage door openers

(2025.11-update-2) The SwitchBot integration now supports garage door openers. [SwitchBot](https://www.home-assistant.io/integrations/switchbot)

### SwitchBot Keypad Vision events and sensors

(2026.4-update-2) Keypad Vision exposes doorbell events, tamper alarms, and charging sensors. Use 2026.4.3 or later for corrected doorbell detection. [SwitchBot additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#noteworthy-improvements-to-existing-integrations) · [Doorbell detection](https://github.com/home-assistant/core/pull/168098)

### SwitchBot Keypad Vision passwords

(2026.3-update-2) The SwitchBot integration can add passwords to Keypad Vision devices programmatically. [SwitchBot](https://www.home-assistant.io/integrations/switchbot)

### SwitchBot lamps and standing fan

(2026.8.0) The SwitchBot integration supports the Candle Warmer Lamp and RGBIC Neon Rope Light and exposes fan and select controls for the Standing Fan. [SwitchBot](https://www.home-assistant.io/integrations/switchbot)

### SwitchBot Remote support

(2025.3-update-2) Use the SwitchBot integration to add a SwitchBot Remote. [SwitchBot integration changes](https://www.home-assistant.io/blog/2025/03/05/release-20253/#noteworthy-improvements-to-existing-integrations)

### SwitchBot Roller Shade and Hub Mini Matter

(2025.5-update-2) The SwitchBot integration supports the Roller Shade and the Matter-enabled Hub Mini. [SwitchBot](https://www.home-assistant.io/integrations/switchbot)

### SwitchBot vacuums and locks

(2025.6-update-2) The SwitchBot integration adds support for robot vacuums such as the K10 Plus and for the Lock Ultra and Lock Lite. [SwitchBot changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Tasmota cameras

(2025.10-update-2) The Tasmota integration now supports cameras. [Tasmota](https://www.home-assistant.io/integrations/tasmota)

### TRMNL e-paper display monitoring

(2026.4) The TRMNL integration exposes battery levels and can manage the display sleep schedule. [TRMNL](https://www.home-assistant.io/integrations/trmnl)

### Tuya chasing tape lights

(core-changelogs) Home Assistant Core 2026.9 exposes Tuya chasing RGB tape lights in the `HCDD` device category as light entities. [Tuya](https://www.home-assistant.io/integrations/tuya)

### Tuya covers with position control only

(2025.10-update-2) Use 2025.10.2 or later for correct position handling on Tuya covers that offer position control without position feedback. [Tuya cover position](https://github.com/home-assistant/core/pull/153803)

### Tuya doorbell events

(2025.12) Use Tuya doorbell events as automation triggers. [Tuya](https://www.home-assistant.io/integrations/tuya)

### Tuya litter box entities

(2025.12-update-2) Use switch, button, light, and sensor entities to control and monitor supported Tuya litter boxes. [Tuya](https://www.home-assistant.io/integrations/tuya)

### Velux closed state

(2025.9) Starting in 2025.9.2, Velux determines whether a window is closed using its position percentage. [Velux closed-state handling](https://github.com/home-assistant/core/pull/151679)

### Velux GPU window rain sensors

(2025.9-update-2) Use 2025.9.2 or later when relying on rain detection from a Velux GPU window. [Velux GPU rain sensor fix](https://github.com/home-assistant/core/pull/151857)

### Velux rain detection

(2025.8-update-2) Use the precipitation state from Velux windows equipped with rain sensors in automations. [Velux](https://www.home-assistant.io/integrations/velux)

### WiZ fan support

(2025.8-update-2) Control supported WiZ fans through the WiZ integration. [WiZ](https://www.home-assistant.io/integrations/wiz)

### WiZ occupancy reports

(2026.5-update-2) Starting in 2026.5.1, the WiZ integration accepts `wfsens` as a source of occupancy reports. [WiZ occupancy source](https://github.com/home-assistant/core/pull/166799)

### WLED segment freezing

(2026.5-update-2) The WLED integration can freeze the effect on an individual LED segment while the other segments keep running. [WLED segment freezing](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Xiaomi BLE Body Composition Scale S400

(2025.5-update-2) Use the Xiaomi BLE integration to add the Body Composition Scale S400. [Xiaomi BLE](https://www.home-assistant.io/integrations/xiaomi_ble)

### YoLink Class A valve state

(2025.8-update-2) Starting in 2025.8.2, YoLink reports the correct valve state when the device runs in Class A mode. [Valve state fix](https://github.com/home-assistant/core/pull/150456)

## Media, notifications and files

### Alexa Devices announcement and communication switches

(2026.7-update-2) Use the new switches to toggle announcements and communications on Echo devices from Home Assistant. [Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices)

### Alexa Devices country site detection

(2025.8) The Alexa Devices integration automatically detects the country site starting in 2025.8.3. [Country site autodetection](https://github.com/home-assistant/core/pull/150989)

### Alexa Devices integration

(2025.6) Use Alexa Devices to connect and control supported Echo, Fire TV, and other Alexa-enabled devices. Starting in 2025.6.1, whole-home audio devices are excluded from the integration’s speak notification entities. [Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices) · [Speak entity filtering](https://github.com/home-assistant/core/pull/146688)

### Alexa Devices sensors

(2025.7-update-2) Supported Echo devices now expose sensor entities and additional binary sensors through Alexa Devices. [Alexa Devices changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Alexa Devices to-do lists

(2026.7) Alexa Devices now exposes a to-do list platform for managing Alexa shopping and to-do lists in Home Assistant. [Alexa Devices changes](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations)

### Apple TV keyboard input

(2026.5) Use the Apple TV integration's keyboard input actions to send text to the device. Version 2026.5.3 fixes the keyboard focus binary sensor being absent after a cold start. [Keyboard actions](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations) · [Keyboard focus sensor](https://github.com/home-assistant/core/pull/170360)

### Bang & Olufsen battery monitoring

(2026.2-update-2) Monitor battery level and charging status for portable Beosound speakers and Beoremote One remotes. [Bang & Olufsen changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Beoremote One button events

(2025.12-update-2) Trigger automations from Beoremote One button presses through the Bang & Olufsen integration’s event entities. [Bang & Olufsen](https://www.home-assistant.io/integrations/bang_olufsen)

### Bluesound discovery over IPv4

(2025.3-update-2) Starting in 2025.3.3, the Bluesound integration uses IPv4 only for Zeroconf discovery. [Bluesound Zeroconf change](https://github.com/home-assistant/core/pull/140226)

### HDFury audio unmute offset

(2026.4-update-2) The HDFury integration exposes audio unmute offset controls for adjusting the delay before audio resumes. [HDFury](https://www.home-assistant.io/integrations/hdfury)

### HDFury HDMI controls

(2026.2) The HDFury integration supports processors such as VRROOM and Diva. Select HDMI ports, change operation modes, mute audio, and monitor input and output signal status. [New integrations](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-integrations)

### HEOS media browsing

(2025.4) Browse sources such as TuneIn through the HEOS integration and play the item on a HEOS device. [HEOS](https://www.home-assistant.io/integrations/heos)

### HTML5 push notifications

(2026.5) The HTML5 integration now exposes notification events and an entity action named `html5.send_message`. [HTML5 changes](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Immich file uploads

(2025.8-update-2) Use the new Immich upload action to send files to Immich from an automation or script. [Immich](https://www.home-assistant.io/integrations/immich)

### Immich media edits

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.1, the Immich integration returns the versions of images shown by the server, including edited images. [Immich image selection](https://github.com/home-assistant/core/pull/184955)

### Jellyfin shuffle and queue

(2026.4-update-2) Jellyfin media player entities now support shuffling playback and enqueueing media. [Jellyfin](https://www.home-assistant.io/integrations/jellyfin)

### Karakeep bookmark statistics

(2026.8.0) Connect a self-hosted Karakeep instance to expose bookmark statistics as sensors. [Karakeep](https://www.home-assistant.io/integrations/karakeep)

### LG TV via Serial

(2026.6) Connect to an LG TV's RS-232 port with a direct serial connection, a USB-to-serial adapter, or an ESPHome serial proxy. The integration can control the TV while it is in standby. [LG TV via Serial](https://www.home-assistant.io/integrations/lg_tv_rs232)

### LG webOS screen switch

(2026.9) Use the screen switch to turn off the display while keeping audio playing. [LG webOS TV](https://www.home-assistant.io/integrations/webostv)

### LG webOS TV setup while powered off

(2025.2-update-2) Starting in 2025.2.2, the LG webOS TV integration can initialize while the TV is off.

### Local Harman Luxury Audio control

(2026.8.0) Control supported network streamers, including the Arcam Radia ST5 and ST60 and compatible JBL and Mark Levinson streamers, directly over the local network. Setup works without a cloud account. [Harman Luxury Audio](https://www.home-assistant.io/integrations/harman_luxury)

### Local Lyngdorf audio controls

(2026.8.0) Control power, volume, input source, and sound mode on Lyngdorf audio processors and amplifiers. Home Assistant keeps the controls in sync with the device over the local network. [Lyngdorf](https://www.home-assistant.io/integrations/lyngdorf)

### Lyngdorf audio controls

(2026.9) Use number entities for lip sync and channel trims, selects for RoomPerfect position and voicing, and the remote entity for on-screen menus. Devices with a streaming module expose now-playing information and playback controls. [Lyngdorf](https://www.home-assistant.io/integrations/lyngdorf)

### Lyngdorf input and streaming source sensors

(core-changelogs) Read the current input and streaming source from their sensor entities. [Lyngdorf](https://www.home-assistant.io/integrations/lyngdorf)

### Manual Sonos host resolution

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.3, Sonos continues polling the remaining manually configured hosts when one host fails to resolve. [Sonos manual host polling](https://github.com/home-assistant/core/pull/193579)

### Matrix image notifications from read-only files

(2025.5-update-2) Starting in 2025.5.3, Matrix notifications can send images from files with read-only access. [Matrix image notifications](https://github.com/home-assistant/core/pull/144819)

### Mealie 3.7 meal plan types

(2026.1-update-2) The integration supports dessert, drink, and snack meal plans from Mealie 3.7. [Mealie](https://www.home-assistant.io/integrations/mealie)

### Mealie meal plan editing

(core-changelogs) Use the Mealie actions for updating or deleting meal plan entries from automations and scripts. [Mealie](https://www.home-assistant.io/integrations/mealie)

### Mealie shopping list responses

(2026.3) Use `mealie.get_shopping_list_items` to retrieve structured shopping list data in an automation that needs more detail than the to-do entity provides. [Mealie](https://www.home-assistant.io/integrations/mealie)

### Media player libraries in browser search

(2026.9) Search in the media browser to include libraries exposed by media players, such as Music Assistant, Sonos, Squeezebox, and Jellyfin. [Media browser search](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### Media source search

(2026.8) Integrations can offer search directly in the media browser. Immich can search by photo contents, and Overseerr can find and request movies or shows from the browser. [Media browser search](https://www.home-assistant.io/changelogs/#search-your-media) · [Media source search API](https://developers.home-assistant.io/blog/2026/07/03/media-source-search)

### Monitoring your own YouTube channel

(2025.5-update-2) The YouTube integration can now monitor a channel you own. [YouTube](https://www.home-assistant.io/integrations/youtube)

### Music Assistant action responses

(2025.1) Music Assistant actions that return response data can now pass their results to automations and scripts.

### Music Assistant built-in player entity

(2025.4) Starting in 2025.4.1, the Music Assistant integration skips media-player entity creation for its built-in player. [Built-in player change](https://github.com/home-assistant/core/pull/142192)

### Music Assistant favorites button

(2025.7) The new button entity adds the currently playing item to favorites. It works with queues, external sources, and radio stations. [Music Assistant changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Music Assistant player options

(2026.5) Player settings exposed by Music Assistant now appear as number, text, switch, and select entities. The integration also supports media player sound modes. [Music Assistant player options](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Music Assistant pre-announcement URLs

(2026.2) Use a pre-announcement URL to play a custom sound before a text-to-speech announcement. [Music Assistant announcements](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Music Assistant setup and reauthentication

(2025.12-update-2) Starting in 2025.12.2, setting up the integration skips the Music Assistant onboarding completion check. Starting in 2025.12.4, a Music Assistant add-on connection skips reauthentication. [Onboarding](https://github.com/home-assistant/core/pull/158270) · [Add-on reauthentication](https://github.com/home-assistant/core/pull/159372)

### ntfy notification options and events

(2025.10) Outgoing ntfy notifications support tags, icons, URLs, and attachments. Subscribe to topics through the integration's event platform to trigger automations on incoming messages. [ntfy](https://www.home-assistant.io/integrations/ntfy)

### ntfy notification updates and cleanup

(2026.2) Use sequence IDs to update an existing ntfy notification. The integration also adds separate actions for dismissing and deleting notifications. [ntfy changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### ntfy notifications

(2025.5) Use the ntfy integration to send notifications to phones or desktops through the ntfy publish-subscribe service. [ntfy](https://www.home-assistant.io/integrations/ntfy)

### OneDrive file uploads

(2025.4) Use the OneDrive integration's upload action to send a file to OneDrive from an automation or script. [OneDrive](https://www.home-assistant.io/integrations/onedrive)

### PlayStation Network game monitoring

(2025.7-update-2) Use PlayStation Network to track the game currently being played and show game information on a dashboard. [PlayStation Network](https://www.home-assistant.io/integrations/playstation_network)

### PlayStation Network presence and notifications

(2025.8-update-2) Use the new online status and last-online sensors for your account and friends, and the PS Plus subscription binary sensor for your own account. The integration also adds a notification platform and supports PS Vita. [PlayStation Network](https://www.home-assistant.io/integrations/playstation_network)

### qBittorrent lifetime statistics

(2026.2-update-2) Starting in 2026.2.2, the qBittorrent integration filters out transient zero readings from its lifetime statistics. [qBittorrent statistics change](https://github.com/home-assistant/core/pull/162821)

### Radarr library and queue responses

(2026.3) Use `radarr.get_movies` for movie library details and `radarr.get_queue` for the current download queue. [Radarr](https://www.home-assistant.io/integrations/radarr)

### RS-232 control for TVs and audio equipment

(2026.9) Use Samsung TV via ExLink or Tonewinner to control supported equipment over RS-232 through a USB-to-serial adapter or an ESPHome serial proxy. ExLink also works with supported TVs that lack network access. [ExLink](https://www.home-assistant.io/integrations/samsung_exlink) · [Tonewinner](https://www.home-assistant.io/integrations/tonewinner)

### Russound RIO media playback

(2025.8-update-2) Russound RIO media players now support the `media_player.play_media` action. [Russound RIO](https://www.home-assistant.io/integrations/russound_rio)

### Russound RIO presets in the media browser

(2025.9-update-2) Open the media browser to browse presets saved on a Russound RIO device. [Russound RIO](https://www.home-assistant.io/integrations/russound_rio)

### Russound RIO sub-devices and zone controls

(2025.7-update-2) Russound RIO adds sub-device support and exposes number and switch entities for controlling zones. [Russound RIO changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Sonos alarm switches when speakers start offline

(2026.4-update-2) Use 2026.4.1 or later if Sonos alarm switches are missing after a speaker was offline during setup. [Sonos alarm switches](https://github.com/home-assistant/core/pull/167303)

### Sonos album playback from the music library

(2026.8-2) Starting in 2026.8.3, opening an album in the Sonos music library shows its artwork and a button to play the album. [Sonos album playback](https://github.com/home-assistant/core/pull/177510)

### Sonos playlists in Favorites

(2025.6-update-2) Find Sonos playlists under **Favorites** when browsing media from the Sonos integration. [Sonos changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Sonos podcast favorites

(2026.2-update-2) Find Sonos podcast favorites in Home Assistant’s media browser. [Sonos changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Sonos search and sources

(2026.6) Sonos can search tracks, albums, and artists across music services from Home Assistant. In 2026.6.4, Sonos favorites are also included in the media player's source list. [Sonos search](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations) · [Sonos favorites as sources](https://github.com/home-assistant/core/pull/174231)

### Sonos TV autoplay switches

(2026.5) Use **TV Autoplay** and **Ungroup on Autoplay** to control whether a Sonos home theater speaker switches to TV audio and leaves its existing group when the TV turns on. [Sonos switches](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Sonos UPnP repair

(2025.12) Starting in 2025.12.5, the Sonos integration creates a Repairs issue when UPnP is disabled on the Sonos system. [Sonos UPnP repair](https://github.com/home-assistant/core/pull/159330)

### Spotify Liked Songs

(2026.2-update-2) Play the **Liked Songs** collection directly through the Spotify integration. [Spotify changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Squeezebox alarm monitoring

(2026.1-update-2) Use binary sensors to tell whether an alarm is upcoming, active, or snoozed. A timestamp sensor gives the time of the next alarm. [Squeezebox](https://www.home-assistant.io/integrations/squeezebox)

### Squeezebox playlist search

(2025.9-update-2) Starting in 2025.9.2, Squeezebox honors the playlist media class filter in `search_media`. [Playlist filter fix](https://github.com/home-assistant/core/pull/151973)

### Squeezebox service updates

(2025.6-update-2) Squeezebox exposes service updates through update entities. [Squeezebox changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### Squeezebox with multiple servers

(2025.10) Use 2025.10.2 or later to connect more than one Lyrion Music Server to the same Home Assistant instance. [Multiple server support](https://github.com/home-assistant/core/pull/154081)

### Squeezebox without Apps or Radio plugins

(2025.8-update-2) Use 2025.8.2 or later for Squeezebox installations without Apps or Radio plugins. It completes the startup fix for that configuration. [Initial fix](https://github.com/home-assistant/core/pull/150267) · [Follow-up fix](https://github.com/home-assistant/core/pull/150475)

### Steam Online player entities

(2026.8.0) Steam Online gained an image platform and **Last online**, **Level**, and **Now playing** sensors. [Steam Online](https://www.home-assistant.io/integrations/steam_online)

### Telegram Bot event entities

(2025.11) Use the Telegram Bot event entities to trigger automations on activity such as incoming messages. [Telegram Bot](https://www.home-assistant.io/integrations/telegram_bot)

### Telegram Bot setup

(2025.7) Add Telegram Bot from **Settings > Devices & services**. Starting in 2025.7.1, bots configured with the plain text parser load after restart. [UI setup](https://www.home-assistant.io/blog/2025/07/02/release-20257/#now-available-to-set-up-from-the-ui) · [Plain text parser fix](https://github.com/home-assistant/core/pull/148050)

### Telegram Bot with multiple webhook secrets

(2025.7-update-2) Starting in 2025.7.4, Telegram Bot handles configurations that use multiple webhook secrets. [Webhook secret fix](https://github.com/home-assistant/core/pull/149103)

### Transmission free disk space

(core-changelogs) Use the available-disk-space sensor to alert when the download location is running low on space. [Transmission](https://www.home-assistant.io/integrations/transmission)

### Transmission torrent events

(2026.5) Use the Transmission event entity to trigger automations on torrent activity such as a completed download. [Torrent events](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Unquoted phone numbers in voice notifications

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.3, Twilio Call and ClickSend TTS accept unquoted E.164 phone numbers in YAML, such as `+12025550123`. [E.164 number handling](https://github.com/home-assistant/core/pull/193434)

### Vizio host updates on rediscovery

(2026.7-update-2) Starting in 2026.7.3, rediscovering a Vizio device through Zeroconf updates the host address saved in its integration entry. [Vizio rediscovery](https://github.com/home-assistant/core/pull/176628)

### VIZIO SmartCast Crave speakers

(core-changelogs) Crave portable speakers expose a battery level sensor and a charging binary sensor. [VIZIO SmartCast](https://www.home-assistant.io/integrations/vizio)

### VIZIO soundbar authentication

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, the VIZIO integration can connect to soundbars that require authentication. [Soundbar authentication](https://github.com/home-assistant/core/pull/181556)

### WiiM discovery and playback

(2026.4) WiiM streamers are discovered through Zeroconf and expose playback, volume, and input source controls. [WiiM](https://www.home-assistant.io/integrations/wiim)

### WiiM multi-room playback

(2026.8-2) WiiM supports multi-room grouping and synchronizes playback metadata. [WiiM](https://www.home-assistant.io/integrations/wiim)

### Xbox images

(2025.11-update-2) Xbox now provides images for the game currently being played, the avatar, and the Gamerpic for you and your friends. [Xbox](https://www.home-assistant.io/integrations/xbox)

### XMPP servers without TLS

(2025.9-update-2) XMPP connections to servers without TLS work again in 2025.9.2. [XMPP compatibility fix](https://github.com/home-assistant/core/pull/150957)

### Yoto media browsing and player limits

(2026.7-update-2) Browse Yoto media from Home Assistant and use the new number entities to set display brightness and maximum volume. [Yoto](https://www.home-assistant.io/integrations/yoto)

## Networks, servers and monitoring

### Aruba SSH host key negotiation

(2025.6-update-2) Starting in 2025.6.1, the Aruba integration stops setting the SSH `HostKeyAlgorithms` option explicitly. Host key negotiation follows the SSH client's configuration. [Aruba SSH change](https://github.com/home-assistant/core/pull/146619)

### DNS IP CNAME support

(2026.7-update-2) Starting in 2026.7.1, the DNS IP integration handles CNAME records in DNS responses. [DNS IP CNAME handling](https://github.com/home-assistant/core/pull/175313)

### Fing presence monitoring

(2025.11-update-2) Use the Fing integration for network scans, device detection, and presence monitoring. [Fing](https://www.home-assistant.io/integrations/fing)

### FRITZ!Box Tools discovery

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, FRITZ!Box Tools limits SSDP discovery to devices that support TR-064. [FRITZ!Box Tools discovery filter](https://github.com/home-assistant/core/pull/185816)

### Gatus endpoint health

(2026.8-2) Connect a Gatus instance to get a binary sensor for each monitored endpoint, so automations can react to outages and recovery. [Gatus](https://www.home-assistant.io/integrations/gatus)

### InfluxDB 1.x reconfiguration

(2026.5-update-2) Use 2026.5.2 or later to reconfigure a connection to InfluxDB 1.x. [InfluxDB reconfiguration](https://github.com/home-assistant/core/pull/170448)

### LibreNMS device status

(2026.9) Connect a LibreNMS instance to get an online-status binary sensor for each monitored device. [LibreNMS](https://www.home-assistant.io/integrations/librenms)

### MikroTik interface controls

(2026.9) Ethernet and Wi-Fi interfaces have on/off switches and an interface connectivity binary sensor. Use a select entity to set the PoE output mode. [MikroTik](https://www.home-assistant.io/integrations/mikrotik)

### OctoPrint temperature controls

(2025.11-update-2) Set the 3D printer’s tool and bed temperatures through the OctoPrint integration. [OctoPrint](https://www.home-assistant.io/integrations/octoprint)

### Pi-hole v6 API support

(2025.8) The Pi-hole integration now supports API v6. [Integration changes](https://www.home-assistant.io/blog/2025/08/06/release-20258/#noteworthy-improvements-to-existing-integrations)

### Ping packet-loss sensor

(2026.1) Enable the new packet-loss sensor to monitor packet loss as a percentage. It is disabled by default. [Ping](https://www.home-assistant.io/integrations/ping)

### Portainer container entities

(2025.11-update-2) Portainer adds switches and buttons for container control and sensors for container monitoring. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Portainer container events

(2026.9) Use the Docker event entity to react to container lifecycle changes as they happen. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Portainer container health and updates

(2026.8-2) Monitor container health status and use the integration's new update entities. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Portainer container pause and resume

(2026.4-update-2) The Portainer integration exposes pause and resume buttons for containers. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Portainer image pruning

(2026.2-update-2) The Portainer integration adds a button to prune images and a state sensor. [Portainer changes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Portainer resource usage

(2025.12-update-2) Portainer can report resource usage for individual containers. [Portainer](https://www.home-assistant.io/integrations/portainer)

### Portainer SSL verification setting

(2026.3) Starting in 2026.3.2, Portainer respects its configured SSL verification setting. [Portainer SSL fix](https://github.com/home-assistant/core/pull/165079)

### Portainer volume and container controls

(2026.5-update-2) Portainer exposes volume management, including a button to prune unused volumes, and new buttons to kill or recreate containers. [Portainer controls](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Prometheus water heater metrics

(2025.12) The Prometheus integration now exports metrics for entities in the `water_heater` domain. [Prometheus](https://www.home-assistant.io/integrations/prometheus)

### Proxmox VE credentials and controls

(2026.4) Proxmox VE supports token-based authentication and discovers nodes, VMs, and containers at runtime. It adds snapshot and node-level suspend-all buttons, plus uptime, storage, network, and backup sensors. [Proxmox VE](https://www.home-assistant.io/integrations/proxmoxve)

### Proxmox VE realm names

(2026.7) Use 2026.7.4 or later if a Proxmox VE authentication realm contains uppercase letters. [Proxmox VE authentication fix](https://github.com/home-assistant/core/pull/176742)

### Proxmox VE resource sensors

(2026.3-update-2) The Proxmox VE integration exposes CPU, memory, disk usage, and status sensors for nodes, virtual machines, and containers. [Proxmox VE](https://www.home-assistant.io/integrations/proxmoxve)

### Proxmox VE virtual machine pause

(core-changelogs) Use the new per-VM button entity to pause a virtual machine while leaving it powered on. [Proxmox VE](https://www.home-assistant.io/integrations/proxmoxve)

### Pterodactyl integration

(2025.4-update-2) Use the Pterodactyl integration to monitor and control a Pterodactyl game server management panel. [Pterodactyl](https://www.home-assistant.io/integrations/pterodactyl)

### Synology DSM external storage

(2025.5) Use the Synology DSM integration to monitor external USB drives connected to the NAS. [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm)

### UniFi device LEDs

(2025.11-update-2) Use the UniFi integration to control the LEDs on supported network devices. [UniFi](https://www.home-assistant.io/integrations/unifi)

### UniFi setup with an unmonitored cellular WAN

(2026.7-update-2) Use 2026.7.3 or later to set up the UniFi integration with a cellular or 5G WAN that has no monitors. [UniFi cellular WAN setup](https://github.com/home-assistant/core/pull/176223)

### UniFi switch port control

(2025.9) The UniFi integration can enable or disable individual ports on UniFi switches. [UniFi](https://www.home-assistant.io/integrations/unifi)

### UniFi zone-based rules

(2025.3) The UniFi integration supports the zone-based rules introduced in UniFi version 9.

### Uptime Kuma monitoring

(2025.8-update-2) Add the Uptime Kuma integration to track the status and uptime of services and websites in Home Assistant. [Uptime Kuma](https://www.home-assistant.io/integrations/uptime_kuma)

### Uptime Kuma monitoring periods

(2026.3-update-2) Uptime Kuma exposes uptime ratios and average response times as sensors for 1-day, 30-day, and 365-day periods. [Uptime Kuma](https://www.home-assistant.io/integrations/uptime_kuma)

### Vodafone Station unlinked device trackers

(2025.9-update-2) Starting in 2025.9.2, Vodafone Station preserves device tracker entities that are unlinked from a device during cleanup. [Vodafone Station tracker fix](https://github.com/home-assistant/core/pull/151904)

### Whois status sensor

(2025.6-update-2) The Whois integration exposes domain status as a sensor that automations can read. [Whois changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

## Presence, travel, calendars and other services

### CalDAV event identifiers

(2026.5-update-2) Starting in 2026.5.3, CalDAV populates `uid` and, for recurring instances, `recurrence_id` on calendar events. [CalDAV event identifiers](https://github.com/home-assistant/core/pull/170910)

### Calendar groups

(2026-11-home-assistant-documentation) Create a calendar group in the Group integration to expose all member calendars’ events through one entity. [Group integration](https://www.home-assistant.io/integrations/group/)

### Chess.com accounts without a name

(2026.4-update-2) The Chess.com integration monitors ratings and game data. Use 2026.4.2 or later for accounts without a name. [Chess.com](https://www.home-assistant.io/integrations/chess_com) · [Account support](https://github.com/home-assistant/core/pull/167824)

### Fressnapf Tracker setup

(2026.1) Use Fressnapf GPS trackers for pet location and activity. Use 2026.1.2 or later if the SMS verification code starts with zero. [Fressnapf Tracker](https://www.home-assistant.io/integrations/fressnapf_tracker) · [SMS code handling](https://github.com/home-assistant/core/pull/160834)

### Google Health and Fitbit data

(2026.8) Connect a Google account to expose Google Health and Fitbit Web API readings such as steps, distance, weight, and resting heart rate. This integration can run alongside the existing Fitbit integration. [Google Health integration](https://www.home-assistant.io/integrations/google_health)

### Habitica actions

(2025.4-update-2) Habitica adds and expands actions for managing habits, rewards, and dailies from automations and scripts. [Habitica](https://www.home-assistant.io/integrations/habitica)

### Habitica notifications

(2025.11-update-2) The Habitica integration now supports sending notifications from Home Assistant. [Habitica](https://www.home-assistant.io/integrations/habitica)

### Habitica zero values

(2026.5-update-2) Starting in 2026.5.4, Habitica honors an explicit `0` for interval and streak values. [Habitica zero-value handling](https://github.com/home-assistant/core/pull/171468)

### HomeLink routines

(2026.1-update-2) Use the HomeLink integration to trigger Home Assistant routines from a vehicle. [HomeLink](https://www.home-assistant.io/integrations/gentex_homelink)

### Kiosker blackout controls

(2026.7-update-2) Use the clear-blackout button to dismiss a blackout and the new sensors and binary sensors to track blackout details. [Kiosker](https://www.home-assistant.io/integrations/kiosker)

### LoJack vehicle locations

(2026.4-update-2) Connect your LoJack by Spireon account to show enrolled vehicles' GPS locations on the Home Assistant map. [LoJack](https://www.home-assistant.io/integrations/lojack)

### Nintendo Parental Controls

(2025.11-update-2) Use the Nintendo Parental Controls integration to monitor device usage and manage play restrictions. [Nintendo Parental Controls](https://www.home-assistant.io/integrations/nintendo_parental_controls)

### Proximity distance measurement

(2025.3) Proximity now measures distance to the edge of each monitored zone, accounting for its radius. Review thresholds based on distance to the zone center.

### Proximity matching with `in_zones`

(2026.7-update-2) Use 2026.7.1 or later for Proximity to correctly match monitored trackers that expose `in_zones`. [Proximity matching](https://github.com/home-assistant/core/pull/172602)

### Remote Calendar events in the same update period

(2026.2-update-2) Use 2026.2.3 or later for the correction to how Remote Calendar handles multiple events in the same update period. [Remote Calendar event handling](https://github.com/home-assistant/core/pull/163186)

### Remote Calendar refresh

(2025.6-update-2) 2025.6.1 restores updates for Remote Calendar feeds that stopped refreshing. [Remote Calendar refresh fix](https://github.com/home-assistant/core/pull/146702)

### Remote calendar URLs

(2025.4) Use the Remote calendar integration to add a calendar by URL. [Remote calendar](https://www.home-assistant.io/integrations/remote_calendar)

### ScorpionTrack location sharing

(2026.8-2) Supply a public ScorpionTrack location-share link to create a device tracker for each vehicle in the shared feed. [ScorpionTrack](https://www.home-assistant.io/integrations/scorpiontrack)

### Specialized Turbo e-bike telemetry

(2026.9) Read ride and battery telemetry over Bluetooth Low Energy. For an encrypted bike, authenticate through the bike account or enter its key manually. [Specialized Turbo](https://www.home-assistant.io/integrations/specialized_turbo)

### Subaru API generation 4

(2026.6-update-2) Use 2026.6.4 or later for Subaru vehicles that require `API_GEN_4`. [Subaru API compatibility](https://github.com/home-assistant/core/pull/173956)

### Subaru vehicle status sensors

(core-changelogs) Use the new sensors to monitor doors, windows, hood or tailgate, and individual door locks. The integration also exposes EV plug and charging status and vehicle health warning lights. [Subaru](https://www.home-assistant.io/integrations/subaru)

### Traccar Client location payload

(2025.6-update-2) Starting in 2025.6.2, Home Assistant accepts the new JSON location payload sent by Traccar Client. [Traccar Client compatibility](https://github.com/home-assistant/core/pull/147254)

### Tractive switch availability

(2025.9) Starting in 2025.9.2, Tractive switches report `unavailable` while the tracker is in the energy-saving zone. [Tractive state change](https://github.com/home-assistant/core/pull/151817)

### Workday calendar

(2025.10) View the Workday integration's calendar from the calendar sidebar. [Workday](https://www.home-assistant.io/integrations/workday)

## Protocols and connectivity

### Appliance and hub discovery

(2025.8) Search for Bauknecht to find the Whirlpool Appliances integration, or search for Z-Box Hub to find the Fibaro integration. [Virtual integrations](https://www.home-assistant.io/blog/2025/08/06/release-20258/#new-integrations)

### Bluetooth advertisement diagnostics

(2025.2) Open **Settings > Devices & services > Bluetooth > Configure** to inspect connection slot allocations. Use **Advertisement monitor** to see raw advertisements and identify which adapter or proxy is receiving them.

### Bluetooth connection graph

(2025.6) Use the graph in the Bluetooth integration to see which devices connect directly and which use a Bluetooth proxy. It also shows in-range devices that Home Assistant has yet to identify. [Bluetooth visualization](https://www.home-assistant.io/blog/2025/06/11/release-20256/#making-sense-of-bluetooth)

### Bluetooth discovery with alternating names

(2025.10-update-2) Home Assistant can discover Bluetooth devices that alternate the name in their advertisements starting in 2025.10.3. [Bluetooth discovery](https://github.com/home-assistant/core/pull/154347)

### Broadlink and SMLIGHT infrared transmitters

(2026.5) Broadlink RM-series devices and supported SMLIGHT SLZB devices can now supply infrared transmitter entities for integrations using the infrared platform. [Transmitter support](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### BTHome BLE missing readings

(2026.1-update-2) Use 2026.1.1 or later if BTHome BLE readings are missing in 2026.1. The patch restores the parser version that reports those readings. [BTHome BLE data fix](https://github.com/home-assistant/core/pull/160694)

### Built-in Zigbee and Thread firmware updates

(2025.4) Use Home Assistant update entities to update the firmware on the Home Assistant Yellow's Zigbee/Thread radio or a Home Assistant ZBT-1.

### Configure integration sub-entries from the UI

(2025.7) Add sub-entries from an integration's page to reuse the parent entry's credentials or connection. Use them to configure MQTT devices through the UI or create conversation agents with different prompts under one account. Support in 2025.7 covers MQTT, Anthropic, Google Generative AI, Ollama, OpenAI Conversation, and Telegram Bot. [Integration sub-entries](https://www.home-assistant.io/blog/2025/07/02/release-20257/#integration-sub-entries)

### Connect ZWA-2 placement over Wi-Fi or PoE

(release-archive) Use a Wi-Fi or Power over Ethernet (PoE) setup to place the Connect ZWA-2 away from the Home Assistant host. [October 2025 announcement](https://www.home-assistant.io/blog/2025/10/13/portable-z-wave-with-wifi-and-poe/)

### Disabled MQTT discovery entities

(2026.4) Starting in 2026.4.3, Home Assistant preserves disabled entities created by MQTT discovery during cleanup. [MQTT discovery retention](https://github.com/home-assistant/core/pull/168382)

### ESPHome climate defrosting

(2026-11-home-assistant-core-release-notes) Starting in 2026.11.1, ESPHome climate entities can expose `defrosting` as their `hvac_action` when the device reports it. Use this attribute to detect active defrosting. [ESPHome climate action mapping](https://github.com/home-assistant/core/pull/189776)

### ESPHome deep sleep after setup

(2025.5-update-2) 2025.5.2 fixes entity availability for ESPHome devices where deep sleep was enabled after the integration entry was created. [Deep sleep availability](https://github.com/home-assistant/core/pull/144970)

### ESPHome device logs

(2025.3) Enable device log shadowing in the ESPHome integration to capture an ESPHome device's logs in Home Assistant.

### ESPHome infrared proxies

(2026.4) Add an ESPHome infrared transmitter as a proxy and position it so its signal reaches the appliance. The Infrared integration exposes the transmitter to integrations that implement the appliance's protocol, such as LG Infrared, which exposes media-player controls and remote buttons and uses assumed states for its one-way commands. [Infrared setup](https://www.home-assistant.io/blog/2026/04/01/release-20264/#infrared-becoming-a-first-class-citizen-of-home-assistant) · [Infrared entity platform](https://developers.home-assistant.io/blog/2026/03/30/infrared-entity-platform)

### ESPHome sub-devices

(2025.7) A single ESPHome node can represent multiple logical devices in Home Assistant, such as the devices controlled by an RF bridge or Modbus gateway. The node must run ESPHome 2025.7 or later. [ESPHome sub-devices](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### ESPHome update queue

(2026.7) Starting in 2026.7.2, Home Assistant skips its global ESPHome update lock when the ESPHome dashboard has a build queue. [ESPHome build queue](https://github.com/home-assistant/core/pull/176162)

### ESPHome updates for deep-sleep devices

(2025.6) Home Assistant can now update ESPHome devices that use deep sleep, including battery-powered devices. [ESPHome changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#noteworthy-improvements-to-existing-integrations)

### ESPHome water heater away mode

(2026.5) Supported ESPHome water heater entities can now use away mode from Home Assistant. [Water heater support](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### ESPHome water heater devices

(2026.2) The ESPHome integration supports water heater devices. [ESPHome support](https://www.home-assistant.io/blog/2026/02/04/release-20262/#noteworthy-improvements-to-existing-integrations)

### Hisense Matter dry and fan modes

(2026.4-update-2) Starting in 2026.4.2, supported Hisense air conditioners expose dry and fan modes through Matter. [Hisense climate modes](https://github.com/home-assistant/core/pull/167282)

### Infrared and radio frequency panels

(2026.7) Open the Infrared or Radio frequency panel in **Settings** to find configured proxies and transmitters. Each panel appears when you have configured hardware of that type. [Infrared and radio frequency panels](https://www.home-assistant.io/blog/2026/07/01/release-20267/#dedicated-panels-for-infrared-and-radio-frequency)

### Infrared receiver events

(2026.6) An ESPHome device with a wired IR receiver can pass received commands into Home Assistant as events. LG Infrared is the first device integration to expose those received commands as event entities usable by automations. [Infrared receivers](https://www.home-assistant.io/blog/2026/06/03/release-20266/#infrared-now-also-listens)

### Integration config-entry selectors

(2025.2-update-2) Starting in 2025.2.2, the config-entry selectors for Habitica, Nord Pool, and Transmission only show entries for their respective integrations.

### KNX entity setup

(2026.9) Create weather and select entities from the KNX panel. YAML-defined KNX entities can specify their own unique IDs and be assigned to devices. [KNX entity setup](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

### KNX entity setup, telegrams, and state restoration

(2026.8) Configure KNX button and notify entities in the UI. Press `s` in the KNX panel to open **Send telegram**, and use the DPT reference and project device view to inspect project data. KNX entities now restore state after a reload or restart. [KNX](https://www.home-assistant.io/integrations/knx)

### KNX group monitor

(2025.8-update-2) Use the new KNX group monitor to search and filter group traffic when troubleshooting. [KNX](https://www.home-assistant.io/integrations/knx)

### KNX numbers, time, and periodic state sends

(2026.3) Configure number entities and send the current time to KNX from the UI. Use the periodic send option on a KNX exposure to resend its entity’s state to the bus at intervals. [KNX](https://www.home-assistant.io/integrations/knx)

### KNX scenes activated from the bus

(2025.9) KNX scene entities now update their state when activated externally over the bus. State-based automations can therefore also react to activations outside Home Assistant. [KNX scene updates](https://github.com/home-assistant/core/pull/151218)

### KNX State Updater

(2025.2) With State Updater disabled, KNX reads each `state_address` once when the connection is established. With it enabled, KNX also reads a `state_address` after an hour without receiving a value.

### LoRaWAN network servers

(2026-11-home-assistant-documentation) Connect ChirpStack or The Things Network to discover matching LoRaWAN device integrations, and inspect connections, gateways, and radio details under **Settings > Connectivity > LoRaWAN**. The Things Network and self-hosted The Things Stack connections use an application API key, while stored payload fields remain available through **The Things Network (Cloud Storage)**. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/) · [The Things Network setup](https://www.home-assistant.io/integrations/thethingsnetwork_lorawan/)

### Matter 1.5 cameras

(2026-11-home-assistant-documentation) The Matter integration exposes Matter 1.5 camera entities with snapshots, a privacy-mode state, and live WebRTC video streamed directly to the browser. [Matter cameras](https://www.home-assistant.io/blog/2026/11/04/release-202611/#matter-cameras)

### Matter air quality and carbon monoxide

(2026.3) Supported Matter devices can now expose carbon monoxide alarm states and total volatile organic compound (TVOC) air quality level sensors. [Matter](https://www.home-assistant.io/integrations/matter)

### Matter commissioning options

(2026.6) During Matter setup, name the device and assign it to an area, and choose a device class for contact sensors and covers based on what they are attached to. On iOS, the prefilled name and device-class selection require the corresponding app update. [Matter setup changes](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Matter dishwasher alarms and battery storage

(2025.7) The Matter integration can now report alarms from supported dishwashers and handle battery storage devices. [Matter changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Matter firmware updates with identical version strings

(2026.3-update-2) Starting in 2026.3.3, the Matter integration detects firmware updates even when the displayed version string matches the installed version. [Matter firmware detection](https://github.com/home-assistant/core/pull/165509)

### Matter microwave and temperature control devices

(2025.8-update-2) The Matter integration now supports microwave ovens and temperature control devices. [Matter](https://www.home-assistant.io/integrations/matter)

### Matter network map

(2026.9) Select **Show map** in the Matter panel to see paths to devices over Thread and Wi-Fi, including border routers and access points. Link color identifies the transport, and link thickness and direction show signal strength on each side. Update the Matter Server if the panel reports that it lacks map support. [Matter network map](https://www.home-assistant.io/blog/2026/09/02/release-20269/#insights-into-your-matter-world)

### Matter occupancy and climate

(2025.10-update-2) Matter adds occupancy hold-time control and can report heating and cooling fan activity. Supported thermostats expose an outdoor temperature sensor. [Matter](https://www.home-assistant.io/integrations/matter)

### Matter pumps

(2025.6) The Matter integration now supports the pump device type. [Matter pump support](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Matter radon sensors

(2026.5) Radon measurements from supported Matter devices now appear as native sensors. [Matter radon support](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### Matter siren entities

(2026.6) Supported Matter sirens are exposed as `siren` entities that can be turned on or off from dashboards and automations. [Matter sirens](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Matter soil moisture and projector entity support

(2026.7) Matter-certified soil moisture sensors are now supported. Projectors have their own media player device class, also exposed through Google Assistant, HomeKit, and SmartThings. [Entity support](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Matter speaker volume

(2026.1) Matter speakers that expose the LevelControl cluster get a volume slider entity. [Matter](https://www.home-assistant.io/integrations/matter)

### Matter thermostat remote sensing

(2026.1-update-2) Matter thermostats gain three diagnostic binary sensors that report remote sensing status. [Matter](https://www.home-assistant.io/integrations/matter)

### Matter valves at zero percent

(2025.8) Use the Close command for a Matter valve at 0%. The 2025.8.3 fix accounts for the Open command rejecting `TargetLevel=0`. [Matter valve commands](https://github.com/home-assistant/core/pull/150922)

### Matter water heater off mode

(2026.4-update-2) Use 2026.4.1 or later if you control a Matter water heater using its off mode. This release corrects how the integration handles that mode. [Water heater off mode](https://github.com/home-assistant/core/pull/167286)

### Matter water heaters

(2025.5) The Matter integration supports the water heater device type introduced in Matter 1.4. [Matter](https://www.home-assistant.io/integrations/matter)

### Modbus delays and temperature bounds

(2025.9) Starting in 2025.9.2, Modbus accepts `delay` values greater than 1 and fractional `min_temp` and `max_temp` values for Modbus lights. [Modbus delay](https://github.com/home-assistant/core/pull/151832) · [Temperature bounds](https://github.com/home-assistant/core/pull/151833)

### Modbus message wait

(2025.10) Use 2025.10.2 or later for the configured `message_wait_milliseconds` delay to take effect. [Modbus delay fix](https://github.com/home-assistant/core/pull/153709)

### Modbus reload without a YAML configuration

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, Modbus supports reloading when there is no Modbus configuration in YAML. [Modbus reload fix](https://github.com/home-assistant/core/pull/186554)

### MQTT broker diagnostics and tools

(2026.9) Open **Settings > Connectivity > MQTT** to check broker status and discovered devices, and configure broker connection and discovery separately. **Publish a packet** sends a test payload with a topic, QoS, and retain flag, and the subscribe view formats incoming messages and lets you copy them. [MQTT panel](https://www.home-assistant.io/blog/2026/09/02/release-20269/#serial-and-mqtt-panels)

### MQTT broker reconfiguration

(2025.2) Use **Reconfigure** on the MQTT integration entry's context menu to change broker settings. **Configure** opens the MQTT settings page with publish and subscribe tools and access to MQTT options.

### MQTT client certificate keys

(2025.4) Starting in 2025.4.2, MQTT client setup accepts elliptic-curve certificate keys. [Client certificate setup](https://github.com/home-assistant/core/pull/142698)

### MQTT date and time entities

(2026.5) MQTT devices can now expose date, time, and datetime entities. [MQTT entity platforms](https://www.home-assistant.io/blog/2026/05/06/release-20265/#noteworthy-improvements-to-existing-integrations)

### MQTT device discovery node IDs

(2025.4-update-2) Starting in 2025.4.3, MQTT device discovery works with discovery topics that include the optional `node_id` segment. [MQTT device discovery](https://github.com/home-assistant/core/pull/142784)

### MQTT device discovery options

(2026.5) Starting in 2026.5.2, MQTT device discovery honors shared QoS and encoding options. [Shared discovery options](https://github.com/home-assistant/core/pull/170195)

### MQTT device reconfiguration

(2026.5-update-2) Starting in 2026.5.2, the MQTT device subentry form recalls its saved device settings when you reconfigure the device. [MQTT device settings](https://github.com/home-assistant/core/pull/170484)

### MQTT device tracker overrides

(2026.3-update-2) Use 2026.3.2 or later if you override MQTT device tracker values through JSON state attributes. This release fixes those overrides for trackers without a reset. [MQTT device tracker fix](https://github.com/home-assistant/core/pull/165529)

### MQTT device triggers and tags after reload

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, reloading MQTT stops causing duplicate callbacks for MQTT device triggers and tag scans. [MQTT reload behavior](https://github.com/home-assistant/core/pull/185998)

### MQTT discovery respects user-disabled entities

(2026.6) Starting in 2026.6.3, MQTT discovery leaves entities disabled when the user has disabled them. [MQTT entity enablement](https://github.com/home-assistant/core/pull/173404)

### MQTT Fan and Siren value templates

(2026.6-update-2) Use 2026.6.1 or later when configuring a value template in an MQTT Fan or Siren subentry through the UI. [MQTT subentry template fix](https://github.com/home-assistant/core/pull/172980)

### MQTT infrared commands

(2026.8) Use the new MQTT infrared platform to send infrared commands through an MQTT-connected transmitter. [MQTT](https://www.home-assistant.io/integrations/mqtt)

### MQTT JSON light color mode at startup

(2026.4-update-2) MQTT lights using the JSON schema initialize their color mode correctly in 2026.4.2. Version 2026.4.4 also fixes restoration of a null color mode at startup. [Color mode initialization](https://github.com/home-assistant/core/pull/167429) · [Startup restoration](https://github.com/home-assistant/core/pull/168608)

### MQTT message expiry and time subentries

(2026.6) MQTT publishing supports a message expiry interval. MQTT date, datetime, and time entities can now be configured as subentries. [MQTT improvements](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations) · [Publish API expiry](https://developers.home-assistant.io/blog/2026/05/11/mqtt-publish-api-message-expiry-interval)

### MQTT number bounds

(2025.4) Starting in 2025.4.2, an MQTT number's `max` can equal its `min`. [Number configuration validation](https://github.com/home-assistant/core/pull/142522)

### MQTT sensors with empty units

(2025.7) Starting in 2025.7.3, MQTT sensors ignore an empty `unit_of_measurement` string. [MQTT sensor units](https://github.com/home-assistant/core/pull/149006)

### On/off MQTT JSON light color modes

(2025.9-update-2) Starting in 2025.9.2, on/off-only lights using the MQTT JSON schema populate the `supported_color_modes` attribute. [MQTT light attribute fix](https://github.com/home-assistant/core/pull/152126)

### Radio frequency transmitters

(2026.5) When setting up an RF device integration such as Honeywell String Lights or Novy Cooker Hood, select a transmitter that supports the device's frequency. An ESPHome node with a compatible sub-GHz transmitter such as the CC1101, or a Broadlink RM4 Pro on 433 MHz, can provide the transmitter entity. [RF setup](https://www.home-assistant.io/blog/2026/05/06/release-20265/#radio-frequency-joins-infrared-as-a-first-class-citizen)

### Shared Modbus connections

(2026.9) Device-specific integrations can supply their own register maps and use the standalone `modbus-connection` library to share a connection to the same endpoint. Fronius offers optional Modbus TCP (SunSpec) for current, voltage, power, and lifetime energy per MPP tracker. Sofar Inverter Modbus and Flexit also use shared connections. Use the generic YAML Modbus integration when you need to supply a register map yourself. [Modbus setup](https://www.home-assistant.io/blog/2026/09/02/release-20269/#modernizing-modbus)

### SMLIGHT setup hostnames

(2025.5) Starting in 2025.5.2, the SMLIGHT setup flow can retain the DNS hostname entered during setup. [SMLIGHT hostname change](https://github.com/home-assistant/core/pull/142514)

### SMLIGHT Ultima Bluetooth and infrared

(2026.8-2) Supported Ultima devices can serve as Bluetooth proxies and expose an infrared receiver. [SMLIGHT](https://www.home-assistant.io/integrations/smlight)

### Z-Wave climate preset selection

(2026.2) Use 2026.2.3 or later for the correction to Z-Wave climate preset selection. [Z-Wave preset fix](https://github.com/home-assistant/core/pull/162728)

### Z-Wave discovery through ESPHome

(2025.10-update-2) Starting in 2025.10.2, ESPHome discovery handles uninitialized Z-Wave adapters and updates all adapter options. [Uninitialized adapters](https://github.com/home-assistant/core/pull/153790) · [Discovery options](https://github.com/home-assistant/core/pull/154113)

### Z-Wave JS Access Control

(2026.8) Update the Z-Wave JS app to 1.6.0 or later and open a supported lock's **Access Control** tab in Z-Wave JS UI. Depending on the lock, you can assign multiple PINs or fingerprints per user, start enrollment at the lock, manage admin codes, move or bulk-delete credentials, and review the audit log. [Access Control](https://www.home-assistant.io/changelogs/#z-wave-lock-credentials-properly-managed)

### Z-Wave lock credential management

(2026.6) On a Z-Wave lock's device page, open the menu and choose **Manage access** to manage users and credentials, with numeric PINs and alphanumeric passwords where supported. The dialog warns about reused PINs, and the same operations are available as automation actions, including `zwave_js.set_credential`, which drops slot-count validation in 2026.6.4. [Z-Wave credentials](https://www.home-assistant.io/blog/2026/06/03/release-20266/#z-wave-smart-lock-credential-management) · [Set credential action](https://github.com/home-assistant/core/pull/173644)

### Z-Wave RF region selection

(2025.8) Starting in 2025.8.3, setup asks you to choose the RF region if the country is missing. [Manual RF region selection](https://github.com/home-assistant/core/pull/150959)

### Z-Wave Smart Start and Long Range inclusion

(2025.5) Scan the Smart Start QR code in the mobile companion app to register a device before it powers on. It appears immediately and joins the network at power-on or reboot. When the scanned device supports Long Range, the setup offers a choice between the existing mesh and a direct Long Range connection. [Z-Wave inclusion](https://www.home-assistant.io/blog/2025/05/07/release-20255/#z-wave-long-range-support-and-improved-smart-start)

### ZHA device management

(2026.7) Open the full-page ZHA device management view to access the **Clusters**, **Bindings**, **Signature**, and **Neighbors** tools in separate tabs. [ZHA device management](https://www.home-assistant.io/blog/2026/07/01/release-20267/#the-zha-zigbee-device-management-got-an-overhaul)

### ZHA setup and firmware updates

(2025.10) Starting in 2025.10.2, ZHA discoveries via Zeroconf require manual setup during onboarding. ZHA also blocks integration reloads while adapter firmware is being updated. [Onboarding discovery](https://github.com/home-assistant/core/pull/153914) · [Firmware update behavior](https://github.com/home-assistant/core/pull/152626)

### Zigbee Green Power

(2026-11-home-assistant-documentation) ZHA supports Green Power devices such as batteryless Friends of Hue switches. Look up their **Source ID** on the device page. [ZHA](https://www.home-assistant.io/integrations/zha/)

## Weather, measurements and other entities

### Absolute humidity device class

(2025.8) Sensor and number entities can now use the absolute humidity device class. [Absolute humidity](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

### AccuWeather hourly forecasts

(2025.10-update-2) The AccuWeather integration now supports hourly forecasts. Use 2025.10.2 or later for the corrected hourly forecast refresh interval. [AccuWeather](https://www.home-assistant.io/integrations/accuweather) · [Refresh interval](https://github.com/home-assistant/core/pull/153957)

### Altruist environmental sensors

(2025.7-update-2) The Altruist integration reads local temperature, humidity, PM2.5, PM10, CO₂, and noise measurements from supported sensors. [Altruist](https://www.home-assistant.io/integrations/altruist)

### Aqvify water-level sensors

(2026.7-update-2) Use the Aqvify integration to expose well and tank water-level readings from the Aqvify cloud API as sensors for alerts and automations. [Aqvify](https://www.home-assistant.io/integrations/aqvify)

### Assumed state on groups

(2025.11) Switch, fan, light, and cover groups report `assumed_state: true` when any member has an assumed state. [Group assumed-state change](https://github.com/home-assistant/core/pull/154163)

### Dyson fan and generic LED infrared control

(2026.8-2) Set up Dyson Infrared or LED Infrared with an existing infrared transmitter. Both use assumed state because communication is one-way, and Dyson Infrared displays the state implied by the last command sent. [Dyson Infrared](https://www.home-assistant.io/integrations/dyson_infrared) · [LED Infrared](https://www.home-assistant.io/integrations/led_infrared)

### Ecowitt soil conductivity

(2026.8.0) Use a supported Ecowitt soil conductivity sensor to track soil conductivity in Home Assistant. [Ecowitt](https://www.home-assistant.io/integrations/ecowitt)

### Ecowitt soil moisture sensors

(2025.9-update-2) Use 2025.9.2 or later if Ecowitt soil moisture sensors fail to work with the integration. [Ecowitt compatibility fix](https://github.com/home-assistant/core/pull/151685)

### Environment Canada radar forecast

(core-changelogs) Environment Canada radar images can be smoothed and extended with a short-term forecast. [Environment Canada](https://www.home-assistant.io/integrations/environment_canada)

### Environment Canada weather alert action

(2026.7) Use the Environment Canada `get_alerts` action to fetch currently active weather alerts on demand. [Weather alert action](https://www.home-assistant.io/blog/2026/07/01/release-20267/#noteworthy-improvements-to-existing-integrations)

### Frequency and current sensor units

(2026.5) Frequency sensors support automatic conversion from mHz through GHz, and electric current sensors accept microamperes (`µA`). [Sensor units](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Fuelprices.dk product sensors

(2026.8-2) Select a Danish fuel station and the products to track. The integration creates one price sensor per selected product at that station. [Fuelprices.dk](https://www.home-assistant.io/integrations/fuelprices_dk)

### Gallons per day

(2026.1) Volume-flow sensors can now use gallons per day, for example to track heating oil consumption. [Volume-flow unit](https://www.home-assistant.io/blog/2026/01/07/release-20261/#other-noteworthy-changes)

### GeoSphere Austria warnings

(2026.8-2) Use municipality-level weather warnings from GeoSphere Austria to trigger notifications or other automations when the warning level rises. [GeoSphere Austria Warnings](https://www.home-assistant.io/integrations/geosphere_austria_warnings)

### Google Weather forecasts

(2025.12-update-2) Google Weather supplies current conditions, 24 hours of hourly forecasts, and 10 days of daily forecasts. [Google Weather](https://www.home-assistant.io/integrations/google_weather)

### IMGW-PIB water flow

(2025.8-update-2) Use the new IMGW-PIB water flow sensor to monitor flow in Home Assistant. [IMGW-PIB](https://www.home-assistant.io/integrations/imgw_pib)

### LG air conditioner infrared control

(2026.8.0) Use the LG Infrared integration to control supported LG air conditioners. [LG Infrared](https://www.home-assistant.io/integrations/lg_infrared)

### Marantz and Samsung infrared control

(2026.6-update-2) Use an infrared transmitter already configured in Home Assistant to control a Marantz amplifier or a Samsung TV through the corresponding integration. An ESPHome device with an IR LED can serve as the transmitter. [Marantz Infrared](https://www.home-assistant.io/integrations/marantz_infrared) · [Samsung Infrared](https://www.home-assistant.io/integrations/samsung_infrared)

### Measurement units

(2025.10) Volume accepts `MCF` for thousands of cubic feet, speed accepts `m/min`, and pressure accepts `inH₂O`. [Release notes](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes)

### Meteo.lt forecasts

(2025.11) Use Meteo.lt for Lithuanian weather forecasts. Starting in 2025.11.2, the integration lifts its own forecast limit. [Meteo.lt](https://www.home-assistant.io/integrations/meteo_lt) · [Forecast limit removal](https://github.com/home-assistant/core/pull/155877)

### Milliwatts in number entities

(2025.3) Starting in 2025.3.3, `mW` is an allowed unit for number entities.

### OpenWeatherMap wind gust sensor

(2025.9-update-2) Use the new wind gust sensor in dashboards and weather automations. [OpenWeatherMap](https://www.home-assistant.io/integrations/openweathermap)

### Parts per billion for sulfur dioxide

(2026.2) Sulfur dioxide sensors and number entities accept `ppb` as a unit of measurement. [Sulfur dioxide units](https://www.home-assistant.io/blog/2026/02/04/release-20262/#other-noteworthy-changes)

### Radon device class

(2026.8) Use the radon device class for sensor and number entities that represent radon measurements. [Radon device class](https://www.home-assistant.io/changelogs/#and-a-few-more)

### Sensor classes and units

(2025.6) Sensors now support a reactive-energy device class. They can also use `Wh/km` for energy per distance, `mg/m³` for concentration, and liters for gas volume. [Sensor changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Sensor device classes

(2025.3) Use the new wind direction device class for wind direction sensors. The energy distance device class accepts `kWh/100mi`, `kWh/100km`, and `mi/kWh` and supports conversion between them.

### Sensor display precision defaults

(2025.6) Sensor device classes now provide a default display precision for sensors that use the class. [Default display precision](https://developers.home-assistant.io/blog/2025/05/26/sensor-default-display-precision/)

### Smaller energy and power units

(2025.1) Energy sensors accept `mWh`, and power sensors accept `mW`.

### Valve groups

(2025.11) Use the Group integration to operate multiple valves through one group entity. [Valve groups](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

### Volume flow in cubic meters per minute

(2025.9) Volume-flow entities can use `m³/min` as their unit of measurement. [Volume-flow unit](https://www.home-assistant.io/blog/2025/09/03/release-20259/#other-noteworthy-changes)

### Weighted circular mean

(2025.4-update-2) Starting in 2025.4.1, circular mean statistics consistently store and use the weighted mean. [Circular mean correction](https://github.com/home-assistant/core/pull/142208)
