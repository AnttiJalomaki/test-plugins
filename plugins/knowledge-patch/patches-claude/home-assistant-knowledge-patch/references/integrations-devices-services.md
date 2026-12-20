# Integrations, Devices, and Services

- [Set up, discover, and authenticate integrations](#set-up-discover-and-authenticate-integrations)
- [Use Matter, Thread, Zigbee, and Z-Wave](#use-matter-thread-zigbee-and-z-wave)
- [Use MQTT, KNX, Modbus, and BACnet](#use-mqtt-knx-modbus-and-bacnet)
- [Read entities, states, and measurements](#read-entities-states-and-measurements)
- [Control devices and respond to events](#control-devices-and-respond-to-events)
- [Browse, search, and play media](#browse-search-and-play-media)
- [Diagnose polling, connectivity, and device behavior](#diagnose-polling-connectivity-and-device-behavior)

## Set up, discover, and authenticate integrations

### Add device or integration dialog
Version boundary: Changed in 2026.12

Start with **Add device or integration** to see discovered devices, add a Zigbee, Z-Wave, or Matter device, or browse by category or brand. Search also finds helpers, and the integration list can be filtered to local or cloud.

Source: <https://www.home-assistant.io/changelogs/>

### Additional integrations available from the UI
Version boundary: Added in 2026.12

Set up Compensation, EPH Controls, London Air, Meraki, MeteoAlarm, and Microsoft Text-to-Speech from the integration picker.

Source: <https://www.home-assistant.io/changelogs/>

### AirVisual API key in debug logs
Version boundary: Changed in 2026.9.3

AirVisual now redacts its API key from debug logs.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### AquaLogic and OpenWrt setup
Version boundary: Changed in 2026.8

AquaLogic and OpenWrt (luci) can now be set up from the UI.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### August OAuth reauthentication
Version boundary: Changed in 2025.9

The August integration switches to OAuth with Yale August’s official API and requires one-time reauthentication after updating. Open the notification or go to **Settings** → **Devices & services** → **August**, then select **Reconfigure** and sign in through OAuth.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Axis camera basic authentication
Version boundary: Changed in 2026.11.2

The Axis integration restores support for cameras using HTTP Basic authentication.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Bauknecht appliance setup
Version boundary: Added in 2025.8

Set up Bauknecht appliances through the Whirlpool Appliances integration. The Bauknecht entry is a virtual integration for finding it.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Besen charger connection
Version boundary: Added in 2026.9

Connect a BS20 or another Besen charger that uses the same protocol over Bluetooth Low Energy. Use Home Assistant’s built-in Bluetooth support or an ESPHome Bluetooth proxy.

Source: <https://www.home-assistant.io/changelogs/>

### Bluesound Zeroconf discovery
Version boundary: Changed in 2025.3.3

Bluesound uses IPv4 only for Zeroconf discovery.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Bluetooth connection graph
Version boundary: Added in 2025.6

The Bluetooth integration graph shows which devices connect directly and which connect through a Bluetooth proxy. It also shows nearby devices that Home Assistant does not yet know about.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Bluetooth discovery with alternating names
Version boundary: Changed in 2025.10.3

Bluetooth discovery handles devices that alternate the names they advertise.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Bluetooth proxy connection at startup
Version boundary: Changed in 2026.6.2

Home Assistant waits for ESPHome and Shelly Bluetooth proxy connections at startup.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Bond host retention on discovery
Version boundary: Changed in 2026.9.3

Bond retains its known host while Zeroconf still announces it.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### BSB-LAN configuration links on custom ports
Version boundary: Changed in 2026.4.2

The BSB-LAN configuration URL now includes the port when it differs from the default.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### BSB-LAN firmware compatibility
Version boundary: Changed in 2026.7

Devices with firmware that only speaks the version 1 JSON API need firmware that supports version 2. A repair notification flags affected devices.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Closed sites in Amber Electric setup
Version boundary: Changed in 2026.6.4

The Amber Electric setup flow filters out closed sites.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Comelit reconfiguration
Version boundary: Changed in 2025.11.2

The reconfiguration flow for an existing Comelit entry works again.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Datadog setup in the UI
Version boundary: Added in 2025.8

You can set up the Datadog integration from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Digest authentication for templated REST command hosts
Version boundary: Changed in 2026.7.2

REST commands using Digest authentication can use a templated host in the URL.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Direct setup for Reolink battery cameras
Version boundary: Added in 2026.6

Supported Reolink battery cameras can connect directly to Home Assistant, although coverage is limited by model and feature and a Home Hub or NVR remains preferred. A camera cannot use both connection methods at the same time.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### DuckDNS setup in the UI
Version boundary: Added in 2025.12

DuckDNS can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Ecowitt soil moisture sensor compatibility
Version boundary: Changed in 2025.9.2

The Ecowitt integration correctly handles soil moisture sensors after a compatibility fix.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### EDL21 dependency compatibility
Version boundary: Changed in 2026.10.3

Home Assistant constrains `bitstring` to versions below 5 because of a `pysml` incompatibility affecting EDL21.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### Elk-M1 configurable settings
Version boundary: Changed in 2026.6

Elk-M1 Control exposes dedicated number entities for configurable settings such as timers that were previously shown in a single sensor.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### ESPHome deep sleep after setup
Version boundary: Changed in 2025.5.2

ESPHome preserves entity availability when you enable deep sleep after setting up the device in Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Filter and NMBS setup
Version boundary: Added in 2025.2

The Filter and NMBS integrations can now be set up from the UI.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Foreca Freemium signup
Version boundary: Changed in 2026.11.1

The Foreca setup flow links directly to the Freemium signup page.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### FRITZ!Box Tools discovery and TR-064
Version boundary: Changed in 2026.10.2

FRITZ!Box Tools ignores devices without TR-064 support during SSDP discovery.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### FRITZ!SmartHome discovery with hostnames
Version boundary: Changed in 2026.10.1

FRITZ!SmartHome SSDP discovery accepts a hostname in a device's presentation URL.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Fronius Gen24 firmware 1.35.4-1 compatibility
Version boundary: Changed in 2025.5.1

The Fronius integration works around an SSL verification issue with Gen24 firmware `1.35.4-1`. The workaround also applies during new setups as of 2025.5.2.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Govee H5179 firmware compatibility
Version boundary: Changed in 2025.2.1

Govee Bluetooth supports the newer firmware on the H5179.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Growatt authentication for legacy entries
Version boundary: Changed in 2025.11.1

Growatt authentication works again for legacy configuration entries affected by the earlier error.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Hikvision NVR binary sensor discovery
Version boundary: Changed in 2026.1.1

The Hikvision integration now detects NVR binary sensors.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Hikvision setup and NVR discovery
Version boundary: Added in 2026.1

Hikvision can be set up from the UI. Network video recorder support includes automatic video channel discovery and extended event detection.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Hot Spring spa connection
Version boundary: Added in 2026.9

Monitor and control a Hot Spring spa on the local network through its Connected Spa Kit 2 module.

Source: <https://www.home-assistant.io/changelogs/>

### Hot Spring Spa Network Adapter setup
Version boundary: Changed in 2026.9.1

The Hot Spring setup flow rejects the Spa Network Adapter (SNA).

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### Husqvarna Automower BLE setup PIN
Version boundary: Changed in 2025.9

Setting up the Husqvarna Automower BLE integration requires the mower’s PIN.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Hyperion 2.1.1 compatibility
Version boundary: Changed in 2025.11.2

The Hyperion integration works with Hyperion 2.1.1 again.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### InfluxDB, Ness Alarm, and Splunk setup
Version boundary: Added in 2026.3

InfluxDB, Ness Alarm, and Splunk can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Infrared transmitters for Marantz and Samsung
Version boundary: Added in 2026.6

The Marantz Infrared and Samsung Infrared integrations can reuse any supported Home Assistant infrared transmitter to control a Marantz amplifier or Samsung TV, respectively.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Integration setup in the UI
Version boundary: Added in 2026.2

Namecheap DynamicDNS, OpenEVSE, Proxmox VE, and WaterFurnace can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Integration setup in the UI
Version boundary: Added in 2026.6

Elgato Avea, openSenseMap, and OPNsense can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Integration setup in the UI
Version boundary: Added in 2026.7

SAJ Solar Inverter, SMTP, Swisscom Internet-Box, and UniFi AP can be set up in the UI. SMTP also exposes notify entities for email.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### ISEO Argo BLE setup
Version boundary: Added in 2026.9

Home Assistant acts as a local Bluetooth gateway for the ISEO Argo lock. The integration syncs the lock's access log to Activity and exposes user management through actions.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Kaiser Nienhaus setup
Version boundary: Added in 2025.6

Kaiser Nienhaus appears as a virtual integration. Use the Motionblinds integration to set up its devices.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### La Marzocco gateway firmware compatibility
Version boundary: Changed in 2025.5

The integration now requires gateway firmware v5, which drops local communication. This release lacks steam and coffee boiler temperatures, the shot timer sensor, scale support, the steam temperature number, and the prebrew and preinfusion numbers.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Legacy Foscam camera compatibility
Version boundary: Changed in 2025.11.2

The Foscam integration supports legacy camera models.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Leviton Decora Wi-Fi and Orvibo setup
Version boundary: Added in 2026.4

Leviton Decora Wi-Fi and Orvibo can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Levoit setup through VeSync
Version boundary: Added in 2026.1

Levoit appears as a virtual integration provided by VeSync. Use VeSync to connect Levoit devices.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### LG webOS TV setup while powered off
Version boundary: Changed in 2025.2.2

The LG webOS TV integration can set up when the television is off.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Local UniFi Access integration
Version boundary: Added in 2026.4

The UniFi Access integration controls locks, doors, and access readers over the local network and receives their status updates in real time.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### London Underground setup
Version boundary: Changed in 2025.11

The London Underground integration can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### LoRaWAN network servers and device discovery
Version boundary: Added in 2026.11

Connect ChirpStack or The Things Network to discover supported LoRaWAN devices such as SenseCAP sensors. Use an application API key for The Things Network or a self-hosted The Things Stack. **The Things Network (Cloud Storage)** remains available for sensor readings from stored payload fields. **Settings** > **Connectivity** > **LoRaWAN** shows gateways and devices and opens the network server's console when adding a device.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Manual HEOS setup during discovery
Version boundary: Changed in 2025.3.2

You can set up HEOS manually while a discovered setup is awaiting confirmation.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Nanoleaf Essentials connection compatibility
Version boundary: Changed in 2026.3

Newer Nanoleaf Essentials devices affected by authorization errors can now connect through the Nanoleaf integration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Nederlandse Spoorwegen setup
Version boundary: Added in 2025.10

Nederlandse Spoorwegen (NS) can now be set up through the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Netio and Remember The Milk setup
Version boundary: Added in 2026.9

Netio and Remember The Milk can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Niko Home Control setup
Version boundary: Added in 2025.1

You can now set up Niko Home Control from the integrations UI.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Older SolarLog device compatibility
Version boundary: Changed in 2025.12.5

The SolarLog integration now sends unquoted cookies for compatibility with older SolarLog devices.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Optional Velbus setup password
Version boundary: Changed in 2025.3.4

The Velbus setup flow accepts an omitted password.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Peblar setup without meter history
Version boundary: Changed in 2026.10.1

Peblar setup can proceed when meter history is missing.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Persistent Ecovacs account credentials
Version boundary: Changed in 2026.10.2

Ecovacs now persists account credentials to avoid repeated device verification.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Philips Hue Bluetooth setup
Version boundary: Added in 2025.12

The Philips Hue BLE integration can control Bluetooth Hue lights directly without a Hue Bridge.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### PJLink and Pico TTS setup
Version boundary: Added in 2026.5

PJLink and Pico TTS can now be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Powerfox FLOW adapter compatibility
Version boundary: Changed in 2025.8.2

The Powerfox integration works with the Powerfox FLOW adapter after a compatibility fix.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Private BLE Device setup key
Version boundary: Changed in 2026.9.3

The Private BLE Device setup flow requires the device's Identity Resolving Key (IRK).

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### Probe Plus thermometer compatibility
Version boundary: Added in 2025.6

The Probe Plus integration provides live temperature readings from Bluetooth meat thermometers compatible with the PROBE PLUS app.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Proxmox VE authentication and discovered resources
Version boundary: Added in 2026.4

Proxmox VE supports token-based authentication and discovers nodes, virtual machines, and containers at runtime. It also adds a node-level suspend-all button and a snapshot button.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Rain Bird 2.x controller compatibility
Version boundary: Changed in 2026.3.1

The Rain Bird integration restores support for controllers updated by Rain Bird 2.x.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Reolink setup without ONVIF push
Version boundary: Changed in 2025.5.2

Reolink setup can complete on devices that lack ONVIF push support.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### REST request compatibility
Version boundary: Changed in 2025.7.2

REST requests again support non-primitive query parameters, and REST basic authentication correctly encodes credentials in UTF-8.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Roborock Q10 compatibility
Version boundary: Added in 2026.4

The Roborock integration supports Q10 robot vacuums.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Satel Integra setup
Version boundary: Added in 2025.10

Satel Integra can now be set up through the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SharkIQ authentication
Version boundary: Changed in 2025.9.2

The SharkIQ integration uses an updated authentication method.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Shelly Wi-Fi setup over Bluetooth
Version boundary: Added in 2025.12

Home Assistant can configure Wi-Fi over Bluetooth on Shelly generation 2 and newer devices.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### SmartThings reauthentication
Version boundary: Added in 2025.1.3

An existing SmartThings integration can now be reauthenticated.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### SmartThings setup and reauthentication
Version boundary: Changed in 2026.12

New setups require a SmartThings Personal Access Token with `application` scopes selected and an account with an active SmartThings API plan. Home Assistant uses the token to create your SmartThings app. Entries using the former Home Assistant Cloud login move to this setup on their next reauthentication.

Source: <https://www.home-assistant.io/changelogs/>

### SmartThings sign-in and push updates
Version boundary: Changed in 2025.3

Set up SmartThings by signing in with your Samsung account, without creating a developer account or access token. Push updates work without inbound port routing or exposing Home Assistant to the internet.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SMLIGHT setup with DNS hostnames
Version boundary: Changed in 2025.5.2

The SMLIGHT setup flow can retain the configured DNS hostname.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Sofar inverter setup
Version boundary: Added in 2026.9

Sofar Inverter Modbus detects the inverter model during setup over Modbus TCP, either directly or through a TCP bridge. It supports PV-only inverters and hybrid inverters with battery storage.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### SolarEdge device removal without an API key
Version boundary: Changed in 2026.11.1

You can remove SolarEdge devices even when the integration has no API key configured.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### Specialized Turbo BLE setup
Version boundary: Added in 2026.9

Specialized Turbo e-bikes with TCU1 or TCX1 through TCX4 can provide ride and battery telemetry over Bluetooth Low Energy. For encrypted bikes, sign in with a Specialized account or enter the key manually. Home Assistant does not store the account password.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### STIEBEL ELTRON setup
Version boundary: Added in 2025.5

The STIEBEL ELTRON integration can now be set up in the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### SwitchBot Bluetooth browser sign-in
Version boundary: Added in 2026.12

Sign in to your SwitchBot account in the browser during setup to discover devices and fetch the keys for locks and other encrypted devices.

Source: <https://www.home-assistant.io/changelogs/>

### SwitchBot Keypad Vision password setup
Version boundary: Added in 2026.3

The SwitchBot integration can add passwords to Keypad Vision devices programmatically.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Switcher credentials in diagnostics
Version boundary: Changed in 2026.11.3

Switcher redacts its credentials in diagnostics.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Tedee authentication grace period at setup
Version boundary: Changed in 2026.11.2

Tedee applies its authentication failure grace period during setup.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Telegram Bot setup
Version boundary: Added in 2025.7

Telegram Bot can be set up through the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Teleinfo meter setup
Version boundary: Added in 2026.5

Use a Teleinfo USB adapter on a French Linky or older electronic meter's Télé-Information Client (TIC) output to read energy indexes, apparent power, current, and tariff information locally. As of 2026.5.3, Teleinfo USB discovery is disabled.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Tesla Fleet charge-current and reauthentication scopes
Version boundary: Changed in 2026.4.1

Tesla Fleet refreshes OAuth scopes on reauthentication and corrects scope handling for charge-current control.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Teslemetry reauthentication
Version boundary: Changed in 2026.7.2

Teslemetry starts reauthentication when it receives a `LoginRequired` error.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Traccar client compatibility
Version boundary: Changed in 2025.6.2

The Traccar integration handles the new JSON payload from Traccar clients.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### UniFi Access setup and door events
Version boundary: Changed in 2026.5

UniFi Access can discover consoles through UniFi Discovery and warns when setup uses a UniFi Protect API key. It supports the UA-HUB-Door, exposes a select entity for temporary door lock rules, and includes entry or exit direction in access events.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### UniFi Protect API-key-only setup
Version boundary: Added in 2026.9

Choose **API key only (limited feature set)** with a UniFi OS Console API key when adding the integration, or switch an existing entry to it. This mode needs no local user account and supports the alarm panel, camera streams and snapshots, and lights, with sensors, switches, events, and media browsing still unavailable.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### UniFi setup with cellular WAN
Version boundary: Changed in 2026.7.3

UniFi setup can complete on installations with cellular or 5G WAN connections that have no monitors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### ViCare setup after API quota exhaustion
Version boundary: Changed in 2026.9.2

ViCare retries setup when its API quota is exhausted.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### ViCare setup after transient API errors
Version boundary: Changed in 2026.10.1

ViCare retries setup after a transient API error.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### VIVOTEK setup in the UI
Version boundary: Added in 2026.1

VIVOTEK can be set up from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Wallbox EcoSmart compatibility
Version boundary: Changed in 2025.6.2

The Wallbox integration handles older models whose API data lacks the EcoSmart key.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Webhook helper reconfiguration
Version boundary: Added in 2026.3

The webhook helper supports reconfiguration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### WiiM streamer discovery and control
Version boundary: Added in 2026.4

The WiiM integration discovers streamers such as the WiiM Pro and WiiM Amp via Zeroconf and controls playback, volume, and input selection.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### WLED color modes after LED configuration changes
Version boundary: Changed in 2026.10.1

WLED light entities update their supported color modes when the device's LED configuration changes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### YoLink device compatibility
Version boundary: Added in 2025.8

The YoLink integration supports the YS8009, YS7A12, and YS6614 devices.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Z-Box Hub setup
Version boundary: Added in 2025.8

Set up a Z-Box Hub through the Fibaro integration. The Z-Box Hub entry is a virtual integration for finding it.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

## Use Matter, Thread, Zigbee, and Z-Wave

### Availability of dead Z-Wave devices' entities
Version boundary: Changed in 2025.7.4

Z-Wave keeps a device's entities available when the device is marked dead.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Connect ZWA-2 over Wi-Fi or PoE
Version boundary: unversioned, documented as of 2026-12-20

You can use a Home Assistant Connect ZWA-2 as a remote Z-Wave controller over Wi-Fi or Power over Ethernet (PoE).

Source: <https://www.home-assistant.io/blog/archives/>

### Default Thread 1.4 in OpenThread Border Router
Version boundary: Changed in 2026.6

The OpenThread Border Router app ships Thread 1.4 by default, including OpenThread's built-in mDNS implementation.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Matter 1.4 water heaters
Version boundary: Added in 2025.5

The Matter integration supports the water heater device type introduced in Matter 1.4.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Matter 1.5 cameras
Version boundary: Added in 2026.11

Matter 1.5 cameras expose snapshots and a live WebRTC stream directly between the browser and the camera. The camera entity reflects the camera's state, including privacy mode.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#matter-cameras>

### Matter 1.5 closure devices
Version boundary: Added in 2026.12

Matter 1.5 garage doors, gates, and roof windows that use the new closure device types appear as covers.

Source: <https://www.home-assistant.io/changelogs/>

### Matter bridge device relationships
Version boundary: Changed in 2026.8.2

Composed devices behind a Matter bridge retain their “via device” relationship.

Source: <https://github.com/home-assistant/core/releases/tag/2026.8.2>

### Matter carbon monoxide alarms and TVOC sensors
Version boundary: Added in 2026.3

Matter exposes carbon monoxide alarm states and total volatile organic compound (TVOC) air quality readings from compatible devices.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Matter climate setpoint rounding
Version boundary: Changed in 2026.5.2

The Matter climate integration rounds fractional temperature setpoints.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Matter device setup
Version boundary: Changed in 2026.6

Matter setup prompts you to name the device and assign an area, and lets you choose what a contact sensor or cover is attached to. On iOS, the pre-filled name and device-class selection require an upcoming app update, and the previous behavior applies until then.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Matter dishwasher alarms and battery storage
Version boundary: Added in 2025.7

The Matter integration supports dishwasher alarms and battery storage capabilities.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Matter fan percentage in Auto mode
Version boundary: Changed in 2026.4.1

A Matter fan's percentage setting can be null when its fan mode is Auto.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Matter firmware update detection
Version boundary: Changed in 2026.3.3

Matter can detect firmware updates even when the version strings are identical.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Matter lock users and credentials
Version boundary: Added in 2026.4

Open **Manage lock** on a Matter lock's device page to list, add, edit, or remove users and assign full-access or one-time PINs. The lock deletes one-time PINs after use, and automations and scripts can use Matter actions to create or remove users, set or clear PIN or RFID credentials, and query lock capabilities.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Matter microwave ovens and temperature control devices
Version boundary: Added in 2025.8

The Matter integration supports microwave ovens and temperature control devices.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Matter modes for Hisense air conditioners
Version boundary: Added in 2026.4.2

The Matter integration recognizes Hisense air conditioners for both Dry and Fan modes.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Matter network map
Version boundary: Added in 2026.9

Open **Show map** in the Matter panel to see Thread and Wi-Fi paths, links with signal strength, and devices including routers, border routers, and battery-powered end devices. The panel reports when the Matter Server is too old to provide the map.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Matter occupancy and climate capabilities
Version boundary: Added in 2025.10

Matter adds support for occupancy sensing hold time, climate running state for heating and cooling fans, and thermostat outdoor temperature sensors.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Matter pumps
Version boundary: Added in 2025.6

Home Assistant supports the Matter pump device type.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Matter radon sensors
Version boundary: Added in 2026.5

Matter radon sensors now appear natively in Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Matter siren entities
Version boundary: Added in 2026.6

Supported Matter sirens are exposed as `siren` entities that automations and dashboards can turn on or off.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Matter soil moisture sensors
Version boundary: Added in 2026.7

Home Assistant exposes readings from Matter-certified soil moisture sensors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Matter speaker volume
Version boundary: Added in 2026.1

Matter exposes a volume slider for speakers that use the LevelControl cluster.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Matter thermostat remote sensing
Version boundary: Added in 2026.1

Matter exposes three diagnostic binary sensors for thermostat remote sensing status.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Matter thermostat temperature offset range
Version boundary: Changed in 2026.10.1

The allowed range for `TemperatureOffset` depends on the thermostat's `ClusterRevision`.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Mobile Smart Start and Z-Wave Long Range inclusion
Version boundary: Added in 2025.5

Scan the Smart Start QR code in the mobile companion app to see the device immediately in Home Assistant and have it join automatically when powered on or rebooted. For a Long Range device, choose between the existing mesh and a direct Long Range connection after scanning.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Shelly Matter covers with null tilt
Version boundary: Changed in 2026.9.3

The Matter integration creates cover entities for Shelly devices even when the tilt attribute is null.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### SwitchBot Matter protocol
Version boundary: Added in 2025.6.2

The SwitchBot integration adds support for the Matter protocol.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### SwitchBot Roller Shade and Hub Mini Matter
Version boundary: Added in 2025.5

The SwitchBot integration supports the Roller Shade and the Matter-enabled Hub Mini.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Two-way audio for Matter and Reolink cameras
Version boundary: Added in 2026.11

Enable the **Two-way audio** preview under **Settings** > **System** > **Labs** for a talk button on supported Matter and Reolink camera streams. Open Home Assistant over HTTPS for microphone access, and use RTSP for Reolink because RTMP and FLV cannot send audio back to the camera.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#talk-back-through-your-cameras>

### Z-Wave add-on setup on adapter discovery
Version boundary: Changed in 2025.10.1

When a Z-Wave adapter is discovered, the setup flow always configures the add-on.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Z-Wave cover movement reporting
Version boundary: Changed in 2026.4.3

Z-Wave uses a cover's current position and capabilities to determine its moving state.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Z-Wave device configuration repairs
Version boundary: Changed in 2026.1.2

Z-Wave cleans up unnecessary **Device config changed** repair issues.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Z-Wave Enbrighten 55258 and ZW4002 fan speeds
Version boundary: Changed in 2026.3.4

Z-Wave uses the corrected fan speed mapping for GE/Jasco Enbrighten 55258 and ZW4002 devices.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Z-Wave Enbrighten ZWA4013 fan speeds
Version boundary: Changed in 2026.3.3

Z-Wave uses the corrected fan speed mapping for the GE/Jasco Enbrighten ZWA4013.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Z-Wave idle notification binary sensor
Version boundary: Changed in 2026.1.1

Z-Wave no longer creates a notification binary sensor for the idle state.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Z-Wave Indicator and idle notification entities
Version boundary: Changed in 2025.6.2

Z-Wave Indicator Command Class entities are disabled by default. This patch also disables the Z-Wave idle notification button.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Z-Wave lock access management
Version boundary: Added in 2026.6

Open **Manage access** from a Z-Wave lock's device menu to manage users and their credentials locally, with a warning if a PIN is already in use. PINs are digits-only, passwords accept the full character set where supported by the lock, and the operations are also available as Home Assistant actions.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Z-Wave RF region when the country is missing
Version boundary: Changed in 2025.8.3

Home Assistant asks for the Z-Wave RF region when the country is missing.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Z-Wave set credential slot validation
Version boundary: Changed in 2026.6.4

The `zwave_js.set_credential` action no longer validates the number of slots.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Zero target level for Matter valves
Version boundary: Changed in 2025.8.3

The Matter integration handles the zero-level case because the valve `Open` command does not support `TargetLevel=0`.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### ZHA device management
Version boundary: Changed in 2026.7

Manage ZHA clusters, bindings, signatures, and neighbors in tabs on the full-page device management view.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### ZHA discovery during onboarding
Version boundary: Changed in 2025.10.2

ZHA skips automatic setup of Zeroconf discoveries during onboarding.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ZHA network health
Version boundary: Added in 2026.12

Open **Network health** in the ZHA panel to find devices with weak connections and devices that joined but never finished setup.

Source: <https://www.home-assistant.io/changelogs/>

### ZHA reconfigure subscription result
Version boundary: Changed in 2026.10.1

The ZHA reconfigure WebSocket subscription now sends a result to the client.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### ZHA reloads during adapter firmware updates
Version boundary: Changed in 2025.10.2

Home Assistant blocks reloading the ZHA integration while the adapter's firmware is updating.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ZHA serial URIs without a port
Version boundary: Changed in 2026.5.3

ZHA config entries can use a URI without an explicit port.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Zigbee and Thread radio firmware updates
Version boundary: Added in 2025.4

Home Assistant update entities can update the firmware of the Home Assistant Yellow Zigbee/Thread radio and the Home Assistant ZBT-1.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Zigbee Green Power in ZHA
Version boundary: Added in 2026.11

ZHA supports Zigbee Green Power devices, including Friends of Hue switches. Look for their **Source ID** in network details. Green Power devices have no parent link in the map and do not offer device reconfiguration or cluster management.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Use MQTT, KNX, Modbus, and BACnet

### Disabled entities in MQTT devices
Version boundary: Changed in 2026.12.2

An MQTT device is retained while it still has disabled entities.

Source: <https://www.home-assistant.io/changelogs/>

### Disabled MQTT discovery entities
Version boundary: Changed in 2026.4.3

MQTT discovery preserves disabled entities that were previously removed by cleanup.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### EC keys in MQTT client setup
Version boundary: Changed in 2025.4.2

MQTT client setup accepts elliptic curve private keys for client certificates.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Equal bounds for MQTT numbers
Version boundary: Changed in 2025.4.2

An MQTT number configuration can set `min` and `max` to the same value.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Intesis Modbus setup
Version boundary: Added in 2026.12

Use a local serial connection to an Intesis Modbus gateway for on/off, mode, temperature, and fan speed control. Initial support covers the gateway for a single Mitsubishi Heavy Industries indoor unit.

Source: <https://www.home-assistant.io/changelogs/>

### KNX bootstrap timeout
Version boundary: Changed in 2026.10.3

Home Assistant holds off the bootstrap timeout while the KNX telegram store initializes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### KNX entity configuration
Version boundary: Added in 2026.9

Create weather and select entities in the KNX panel. YAML-defined KNX entities can have explicit unique IDs and can be assigned to devices.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### KNX entity setup and panel tools
Version boundary: Changed in 2026.8

Configure KNX button and notify entities from the UI. The KNX panel adds a **Send telegram** dialog with the `s` shortcut, a datapoint type reference, and a project device view.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### KNX entity setup in the UI
Version boundary: Added in 2026.1

The KNX UI now supports configuring time, date, datetime, sensor, scene, text, and fan entities.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### KNX entity suggestions from ETS
Version boundary: Added in 2026.12

Use the ETS project to suggest entities by channel type, such as a light switching actuator. The KNX AI tools can now create the suggested entities.

Source: <https://www.home-assistant.io/changelogs/>

### KNX expose initialization
Version boundary: Changed in 2026.9

A KNX expose now adopts the first entity value locally without sending a telegram, regardless of when the value arrives. The first value is available for read requests and periodic sending, and later changes still send as before. To send the initial value immediately, enable **Send on initialization** in the KNX panel or set `send_on_init: true` on the YAML expose.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### KNX group monitor
Version boundary: Added in 2025.8

Use the KNX group monitor to search and filter group traffic.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### KNX numbers, time, and periodic sending
Version boundary: Added in 2026.3

Configure number entities and send the current time from the KNX UI. KNX expose can periodically resend entity states to the bus.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### KNX scene state on bus activation
Version boundary: Changed in 2025.9

KNX scene entities also update their state when a scene is activated externally on the KNX bus.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### KNX SQLite telegram store initialization
Version boundary: Changed in 2026.10.2

KNX no longer cuts off initialization of its SQLite telegram store with a timeout.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### KNX state restoration
Version boundary: Changed in 2026.8

All KNX entities restore their state after a reload or restart.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### KNX State Updater
Version boundary: Changed in 2025.2

With **State Updater** disabled, KNX reads a `state_address` once when the connection is established. With it enabled, KNX also reads the address if it has received no value for an hour.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Modbus delay and light temperature values
Version boundary: Changed in 2025.9.2

Modbus accepts `delay` values greater than 1. Modbus lights accept non-integer values for `max_temp` and `min_temp`.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Modbus inter-message delay
Version boundary: Changed in 2025.10.2

The Modbus integration honors the configured `message_wait_milliseconds` delay again.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Modbus TCP setup and connection sharing
Version boundary: Added in 2026.9

Device-specific Modbus integrations can be set up in the UI and share connections to the same device, while the existing YAML Modbus integration still works. The first examples are Sofar Inverter Modbus, Flexit, and optional Modbus TCP (SunSpec) in Fronius, which exposes current, voltage, power, and lifetime energy per MPP tracker.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### MQTT broker reconfiguration
Version boundary: Changed in 2025.2

To change broker settings, choose **Reconfigure** from the MQTT integration entry's context menu. **Configure** opens the MQTT settings page with subscribe and publish tools and access to MQTT options.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### MQTT date and time entities
Version boundary: Added in 2026.5

MQTT devices can expose `date`, `datetime`, and `time` entities.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### MQTT date and time subentries
Version boundary: Added in 2026.6

MQTT subentries can configure `date`, `datetime`, and `time` entities.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### MQTT device discovery with a node ID
Version boundary: Changed in 2025.4.3

MQTT device discovery now works when the discovery topic includes a `node_id` segment.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### MQTT device reconfiguration
Version boundary: Changed in 2026.5.2

When you reconfigure an MQTT device, the flow recalls the stored device settings from its device subentry.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### MQTT device tracker overrides
Version boundary: Changed in 2026.3.2

MQTT device tracker overrides supplied through JSON state attributes now work without a reset.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### MQTT device triggers and tags after reload
Version boundary: Changed in 2026.10.2

Reloading MQTT no longer causes device triggers and tags to fire twice per event.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### MQTT fan and siren subentry templates
Version boundary: Changed in 2026.6.1

MQTT fan and siren subentry setup now handles value templates correctly.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### MQTT infrared
Version boundary: Added in 2026.8

The MQTT infrared platform can send infrared commands over MQTT.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### MQTT JSON light color mode on startup
Version boundary: Changed in 2026.4.4

MQTT JSON lights no longer restore `None` as their `color_mode` on startup.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### MQTT lock reset state
Version boundary: Changed in 2025.10.2

An MQTT lock returns to the `unknown` state after receiving its reset payload.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### MQTT message expiry
Version boundary: Added in 2026.6

MQTT supports a message expiry interval option, including in the publish API.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### MQTT publish with an empty payload
Version boundary: Changed in 2025.2.1

Omitting `payload` from `mqtt.publish` sends an empty payload.

```yaml
actions:
  - action: mqtt.publish
    data:
      topic: home/hall/status
```

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### MQTT reload with a disabled entity's duplicate unique ID
Version boundary: Changed in 2026.11.2

MQTT avoids a reload loop when it encounters a duplicate unique ID belonging to a disabled entity.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### MQTT settings and test packets
Version boundary: Added in 2026.9

Open **Settings** → **Connectivity** → **MQTT** to check broker status and discovered devices or to configure discovery and broker settings separately. **Publish a packet** accepts a topic, payload, QoS, and retain flag, and the subscription view lets you copy incoming payloads.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### NeoPool over Modbus TCP
Version boundary: Added in 2026.8

Monitor and manage NeoPool controllers, including models sold under brands such as Hidrolife, Aquarite, and Oxilife. The integration connects locally over Modbus TCP and exposes water chemistry, filtration, and hydrolysis data.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Roborock MQTT reauthentication
Version boundary: Changed in 2025.12.5

The Roborock integration starts reauthentication when its MQTT session is unauthorized.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Self-referencing MQTT device relationships
Version boundary: Changed in 2026.11.2

MQTT ignores a `via_device` value that points back to the same device.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Shared MQTT device discovery options
Version boundary: Changed in 2026.5.2

MQTT device discovery applies the shared QoS and encoding options to discovered entities.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Silla Prism MQTT setup
Version boundary: Added in 2026.9

Use the MQTT topic shown in the Silla app to set up local wallbox monitoring. The integration exposes charging status, power, current, voltage, and session and lifetime energy.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### SolarEdge Modbus polling retries
Version boundary: Changed in 2026.11.1

SolarEdge Modbus retries the poll when the first subsystem times out.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### Supported color modes for on/off MQTT JSON lights
Version boundary: Changed in 2025.9.2

On/off lights using the MQTT JSON schema report the `supported_color_modes` attribute.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### User-disabled MQTT entities
Version boundary: Changed in 2026.6.3

MQTT discovery leaves entities disabled when the user has disabled them.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Victron GX over MQTT
Version boundary: Added in 2026.5

The Victron GX integration connects to GX devices such as Cerbo GX, Venus GX, and Color Control GX over MQTT to monitor and control equipment including inverters, solar chargers, batteries, grid meters, and EV chargers.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

## Read entities, states, and measurements

### AccuWeather attribute values
Version boundary: Changed in 2026.12

In automations, scripts, and templates, use lowercase `direction` values such as `nw` for day and night wind and wind gust speed sensors. Match `very_high` in the UV index sensor's `level` attribute.

Source: <https://www.home-assistant.io/changelogs/>

### AccuWeather hourly forecasts
Version boundary: Added in 2025.10

The AccuWeather integration provides hourly forecasts.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Airobot air quality and hysteresis settings
Version boundary: Added in 2026.1

Airobot exposes air quality sensors and number entities for setting the hysteresis band.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Aladdin Connect garage doors
Version boundary: Added in 2025.9

Use the Aladdin Connect integration to control and monitor Genie Aladdin Connect garage doors.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Alexa Devices country site autodetection
Version boundary: Changed in 2025.8.3

The Alexa Devices integration can automatically detect the country site.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Alexa Devices integration
Version boundary: Added in 2025.6

Use the Alexa Devices integration to connect to and control Amazon Echo, Fire TV, and other Alexa-enabled devices.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Alexa Devices sound list
Version boundary: Changed in 2025.9

The sound list matches the Alexa mobile app, and the `variant` parameter is no longer required. Check that sounds selected in existing automations are still in the list.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Amber Electric price precision
Version boundary: Changed in 2026.9.1

Amber Electric preserves price precision beyond two decimal places. Automations and templates that compare prices can receive more precise values.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### Anglian Water account number
Version boundary: Changed in 2025.12.1

An account number is required in the Anglian Water configuration entry.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Apple TV keyboard text input
Version boundary: Added in 2026.5

Apple TV exposes keyboard text input actions that send text to its on-screen keyboard from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Area, device, and other picker search
Version boundary: Changed in 2025.6

The improved entity search now applies to area, category, floor, label, user, and device pickers. The device picker also shows the device's area and integration.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Assumed state in Dyson Infrared and LED Infrared
Version boundary: Added in 2026.8

Both integrations use an infrared transmitter already set up in Home Assistant and communicate one way. Dyson Infrared shows the last command sent to the fan, and LED Infrared uses assumed states for the lights.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### AsusWRT client device list
Version boundary: Changed in 2025.10.3

AsusWRT now includes only online clients from the API in its device list.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Awair absolute humidity sensor
Version boundary: Added in 2025.9

Awair exposes absolute humidity as a sensor entity.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Blink token refresh persistence
Version boundary: Changed in 2026.11.3

Blink stores the updated token on every refresh.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Bluetooth scanning default
Version boundary: Changed in 2026.6

The Bluetooth integration defaults to **Auto**, which switches to active scanning only when an integration needs it and on only one scanner at a time. If you have problems after upgrading, open the adapter's **Configure** dialog under **Settings** > **Devices & services** > **Bluetooth** and select **Active**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Broadlink and SMLIGHT infrared transmitters
Version boundary: Added in 2026.5

Broadlink RM-series and SMLIGHT SLZB devices can act as transmitters for integrations that use the native Infrared platform.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### BSB-Lan water heater mode
Version boundary: Changed in 2026.3

The water heater operation mode state changes from `on` to `performance`. Update automations and scripts that use the old state.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Chef iQ Bluetooth probes
Version boundary: Added in 2026.7

The Chef iQ integration reads temperature broadcasts from wireless cooking probes using passive Bluetooth scanning. No cloud account, base station, or hub is required.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Chess.com accounts without a name
Version boundary: Added in 2026.4.2

The Chess.com integration supports accounts with the name field unset.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Comelit climate presets
Version boundary: Added in 2025.6

Comelit climate entities support preset modes.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Coolmaster medium fan mode
Version boundary: Changed in 2026.1

Coolmaster climate entities use `medium` in place of `med`. Update automations that set or check this fan mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Delayed Israel Rail departures
Version boundary: Changed in 2026.8.2

Delayed trains remain listed in the Israel Rail departures data.

Source: <https://github.com/home-assistant/core/releases/tag/2026.8.2>

### Duco ventilation sensors
Version boundary: Changed in 2026.5.2

Duco gains target flow level and mode end time sensors, and removes its temperature sensors.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Duco ventilation temperatures
Version boundary: Added in 2026.8.0

The Duco integration exposes ventilation temperature sensors.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Duke Energy service start date
Version boundary: Changed in 2025.4.3

Duke Energy data retrieval now respects the service start date when fetching historical data.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### EARN-E P1 smart meter readings
Version boundary: Added in 2026.5

The EARN-E P1 Meter integration receives energy and gas readings pushed by the EARN-E monitor over the local network.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### EcoNet emergency heat
Version boundary: Added in 2025.2.3

The EcoNet integration recognizes the thermostat’s `EMERGENCY_HEAT` state.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Edifier speakers over infrared
Version boundary: Added in 2026.7

The Edifier Infrared integration controls speakers through any supported infrared transmitter already set up in Home Assistant. It uses assumed states because infrared communication is one-way.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Edited Immich images
Version boundary: Changed in 2026.10.1

Home Assistant returns the image shown by the Immich server, including edits made in Immich.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### eGauge virtual registers
Version boundary: Added in 2026.11.2

The eGauge integration supports virtual registers through `egauge-async` 0.6.0.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Empty motionEye usernames
Version boundary: Changed in 2026.9.1

The motionEye integration accepts an empty username.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### EnergyZero gas prices before 06:00
Version boundary: Changed in 2026.10.3

The EnergyZero integration can return gas prices before 06:00.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### Enphase Envoy panel-level measurements
Version boundary: Added in 2025.7

Enphase Envoy provides DC voltage and current readings for individual solar panels.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Enphase IQ Meter Collar and C6 Combiner
Version boundary: Added in 2025.9

The Enphase Envoy integration supports the IQ Meter Collar and C6 Combiner.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### ESPHome climate defrosting
Version boundary: Added in 2026.11.1

ESPHome climate entities can report defrosting as their HVAC action.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### ESPHome device logging
Version boundary: Added in 2025.3

The ESPHome integration has an option to capture a device's logs in Home Assistant for troubleshooting.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### ESPHome radio frequency reception
Version boundary: Added in 2026.12

An ESPHome device with RF reception can pass signals from a remote or a sensor, such as a 433 MHz sensor, to Home Assistant.

Source: <https://www.home-assistant.io/changelogs/>

### ESPHome RF receive frequency range
Version boundary: Changed in 2026.12.3

An ESPHome RF receiver with an unspecified frequency range now accepts any frequency.

Source: <https://www.home-assistant.io/changelogs/>

### ESPHome serial proxies
Version boundary: Added in 2026.5

Configure and flash an ESPHome device with `serial_proxy` on the UART wired to the serial device. The Home Assistant serial-port selector lists these network proxies alongside local USB ports for integrations such as Denon RS-232 and Russound RIO.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### ESPHome sub-devices
Version boundary: Added in 2025.7

One ESP device can represent multiple logical devices in Home Assistant, such as devices reached through an RF bridge or Modbus gateway. This requires ESPHome 2025.7.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### ESPHome update queue
Version boundary: Changed in 2026.7.2

Home Assistant skips its global ESPHome update lock when the ESPHome dashboard has a build queue.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### ESPHome updates for sleeping devices
Version boundary: Added in 2025.6

The ESPHome integration can update devices that use deep sleep.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### ESPHome water heater away mode
Version boundary: Added in 2026.5

ESPHome water heater entities support away mode.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### ESPHome water heaters
Version boundary: Added in 2026.2

The ESPHome integration supports water heater devices.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Essent hourly updates
Version boundary: Changed in 2026.1.2

The Essent integration now updates once an hour.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Eurotronic Comet Blue Bluetooth thermostats
Version boundary: Added in 2026.5

Set up Comet Blue and compatible Sygonix HT100 BT, Xavax Hama, and Silvercrest RT2000BT radiator thermostats over local Bluetooth. Read their status and change target temperatures without a hub or cloud connection.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### EZVIZ camera status sensors
Version boundary: Added in 2025.9

EZVIZ exposes battery status and online status sensors for camera monitoring.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Fing device presence
Version boundary: Added in 2025.11

Use the Fing integration to scan your network, detect devices, and monitor their presence.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Flo consumption scope
Version boundary: Changed in 2026.9.1

Flo reports consumption separately for each device.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### Fourth-generation Shelly Flood sensors
Version boundary: Added in 2025.3

The Shelly integration supports fourth-generation Shelly Flood sensors.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Fressnapf Tracker location and activity
Version boundary: Added in 2026.1

The Fressnapf Tracker integration lets you track your pet's location and monitor its activity with a Fressnapf GPS tracker.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Fressnapf Tracker SMS code
Version boundary: Changed in 2026.1.2

Fressnapf Tracker accepts SMS verification codes with leading zeros.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### FRITZ!Box Tools CPU temperature sensor availability
Version boundary: Changed in 2026.4.3

FRITZ!Box Tools creates a CPU temperature sensor only on devices that support it.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### FRITZ!SmartHome device registry entries
Version boundary: Changed in 2025.5

The integration merges a physical device's units into one device registry entry. The migration can remove old entries and create new ones, so check device references in automations and scripts.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### FRITZ!SmartHome lock sensors
Version boundary: Changed in 2026.10.3

FRITZ!SmartHome corrects the swapped readings on its lock and device lock sensors.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### FRITZ!SmartHome sub-units without a main device
Version boundary: Changed in 2025.7.2

The FRITZ!SmartHome integration handles sub-units reported without a main device.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Fronius backup mode
Version boundary: Added in 2026.8.0

The Fronius integration exposes a backup-mode binary sensor.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Fuelprices.dk sensors
Version boundary: Added in 2026.8.0

Select the fuel products to monitor at a station. Fuelprices.dk creates a price sensor for each selected product.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Fujitsu FGLair fan mode
Version boundary: Added in 2025.7.4

Fujitsu FGLair includes fan off in its supported fan modes.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Gardena Bluetooth active scanning
Version boundary: Changed in 2026.6.2

The Gardena Bluetooth integration requests active scanning.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Gardena Bluetooth valve activation reason
Version boundary: Changed in 2026.8

The valve’s `activation_reason` sensor reports a fixed set of values. Update automations, scripts, and templates that match the old text values.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Gardena Bluetooth watering finish time
Version boundary: Changed in 2026.5

The **Finish watering** value moves from a binary sensor to a regular sensor that reports the expected finish timestamp. Update automations, scripts, and dashboards to reference the new sensor entity.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Gatus endpoint status
Version boundary: Added in 2026.8.0

The Gatus integration exposes each monitored endpoint as a separate binary sensor that can trigger automations when the service goes down or comes back up.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### GitHub account entities
Version boundary: Added in 2026.7

The GitHub integration can expose entities that track GitHub user accounts.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Google Weather forecast intervals
Version boundary: Added in 2025.12

Google Weather provides current conditions, hourly forecasts for the next 24 hours, and daily forecasts for the next 10 days.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Govee local light effects
Version boundary: Added in 2025.3

The Govee lights local integration now supports light effects.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Green Planet Energy cheapest-price intervals
Version boundary: Added in 2026.7

The Green Planet Energy integration provides actions to find the cheapest interval in its electricity prices.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Green Planet Energy hourly prices
Version boundary: Added in 2026.2

The Green Planet Energy integration provides hourly dynamic electricity prices from the German utility.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Greencell EV charging telemetry
Version boundary: Added in 2026.7

The Greencell integration connects over MQTT and exposes charger status, voltage, current, power, and charging session data.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Growatt V1 output power
Version boundary: Changed in 2026.6.4

The Growatt integration corrects a 1,000-fold underreporting of `total_output_power` when using the V1 API.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### HDFury audio unmute offset
Version boundary: Added in 2026.4

HDFury exposes audio unmute offset controls for adjusting audio delay.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### HEOS media browsing
Version boundary: Added in 2025.4

HEOS supports browsing media such as TuneIn and playing the results on HEOS devices.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Hikvision camera snapshots and streams
Version boundary: Added in 2026.2

The Hikvision integration can display snapshots and streams from Hikvision cameras and NVRs.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Hitachi Yutaki second heating zone
Version boundary: Changed in 2026.7.3

In Overkiz, the second heating zone reports its own states.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### HLS camera streams for Google Assistant and Alexa
Version boundary: Changed in 2026.12.3

Google Assistant and Alexa are only offered an HLS camera stream when the camera supports HLS.

Source: <https://www.home-assistant.io/changelogs/>

### Home Connect air conditioners and microwaves
Version boundary: Added in 2025.12

The Home Connect integration supports BSH air conditioners and microwaves.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Home Connect in China
Version boundary: Changed in 2026.12

If the Home Assistant country is China, Home Connect uses its China servers. You might need to enable **Sync to China** for your application in the Home Connect developer portal.

Source: <https://www.home-assistant.io/changelogs/>

### Home Connect power entities
Version boundary: Changed in 2025.2

An appliance may lose its power entity if the API does not report its power setting.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Homee sirens and HeatIt thermostat support
Version boundary: Added in 2025.7

The Homee integration supports siren entities and the HeatIt Thermostat TF056.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### HomeKit Bridge air purifiers
Version boundary: Added in 2025.5

HomeKit Bridge can expose air purifiers to HomeKit.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### HomeKit Bridge names for child accessories
Version boundary: Changed in 2025.5

Names configured in Home Assistant take precedence for fan preset switches, media player source switches, power-strip outlets, and stateless programmable switches for triggers. Change the name in Home Assistant where applicable.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### HomeKit Device climate fan activity
Version boundary: Changed in 2025.4.2

The climate entity's `hvac_action` now reflects fan activity when the fan runs with the heating and cooling target mode off.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### HomeKit Secure Video
Version boundary: Added in 2026.12

Enable recording in HomeKit Bridge's options per camera and link a motion sensor to that camera.

Source: <https://www.home-assistant.io/changelogs/>

### HomematicIP Cloud alarm activation refusals
Version boundary: Changed in 2026.8.2

HomematicIP Cloud reports when an alarm activation is refused.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### HomeWizard battery charge modes
Version boundary: Added in 2026.1

HomeWizard batteries support the **zero charge only** and **zero discharge only** modes.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### HomeWizard battery smart charging
Version boundary: Added in 2026.6

HomeWizard charging strategies support smart charging. Battery groups expose target power and group power sensors.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### HomeWizard Energy Socket local API v2
Version boundary: Added in 2026.12

HomeWizard Energy Sockets can use the local v2 API to switch the outlet and control its switch lock.

Source: <https://www.home-assistant.io/changelogs/>

### Hue Bridge Pro MotionAware sensors
Version boundary: Added in 2025.10

The Philips Hue integration supports MotionAware sensors on the Hue Bridge Pro.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Husqvarna Automower WebSocket readiness
Version boundary: Added in 2025.9.2

The Husqvarna Automower integration exposes an event entity for when the WebSocket connection is ready.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### IMGW-PIB river vegetation sensors
Version boundary: Added in 2026.6

IMGW-PIB exposes sensors for emergent, floating, and submerged river vegetation cover. The sensors are disabled by default and can be enabled individually.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Infrared and radio frequency settings panels
Version boundary: Added in 2026.7

Use the Infrared and Radio Frequency panels in **Settings** to find configured proxies and transmitters. Each panel appears only when there are devices of its type.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Integration detail search
Version boundary: Added in 2026.5

Use the search field at the top of an integration's detail page to find entries and devices by entry title, device name, manufacturer, model, or area.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### iometer sensor updates
Version boundary: Changed in 2026.11.3

Home Assistant reverts the iometer dependency to 1.0.2 to restore sensor updates.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### IOmeter three-phase readings
Version boundary: Added in 2026.9

IOmeter exposes separate readings for each phase on three-phase electricity meters.

Source: <https://www.home-assistant.io/changelogs/>

### IronOS uptime sensor
Version boundary: Changed in 2026.6

The uptime sensor now reports the soldering iron's start timestamp. Update automations and dashboards that read the former duration in seconds.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### JVC Projector picture and HDR settings
Version boundary: Changed in 2026.4

Update references to the deprecated Picture Mode and HDR Processing sensors to use `select.jvc_projector_picture_mode` and `select.jvc_projector_hdr_processing`. Home Assistant removes legacy sensors from the registry if they are disabled and unreferenced by automations or scripts, and keeps sensors it detects in use with a Repair issue.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Kostal Plenticore installer login
Version boundary: Added in 2025.6

The Kostal Plenticore integration supports signing in as an installer.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Kostal Plenticore inverter output limit
Version boundary: Added in 2026.4

Use the active power limit control to adjust the inverter's output power from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### La Marzocco device model
Version boundary: Changed in 2026.11.1

The integration prefers the cloud-reported device model over the Bluetooth-reported model.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### La Marzocco GS3 MP backflush sensor
Version boundary: Changed in 2025.5.3

The La Marzocco integration marks the backflush binary sensor as unsupported on the GS3 MP.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### LCN carbon dioxide sensor metadata
Version boundary: Added in 2025.4.2

The LCN carbon dioxide sensor now reports a device class and a unit of measurement.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### LG Infrared target temperature rounding
Version boundary: Changed in 2026.10.1

LG Infrared now rounds fractional target temperatures.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### LG webOS TV media player state
Version boundary: Changed in 2025.11

When a powered-off LG webOS TV has no automation trigger to turn it on, its media player state changes from `off` to `unavailable`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### LG webOS TV source state
Version boundary: Changed in 2026.9.2

The LG webOS TV media player clears its source when the current app is absent from the source list.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### LG webOS TV volume capability
Version boundary: Changed in 2026.11.2

Home Assistant hides the media player's volume-setting control when the TV reports that it lacks volume-setting support.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### LIFX brightness steps
Version boundary: Changed in 2025.7.4

The `lifx.set_state` action again honors `brightness_step` and `brightness_step_pct`.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Local energieleser meter readings
Version boundary: Added in 2026.7

The energieleser integration reads consumption data from stromleser, gasleser, wasserleser, and wärmeleser devices over their local HTTP API.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Local monitoring for NRGkick Gen2
Version boundary: Added in 2026.2

The NRGkick integration monitors Gen2 mobile EV chargers locally, without a cloud connection. It reports charging status, energy consumption, power across all phases, and device temperatures.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Local Powerfox Poweropti monitoring
Version boundary: Added in 2026.3

The Powerfox Local integration reads Poweropti devices directly over the local network without a cloud connection.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Local Trane and American Standard thermostats
Version boundary: Added in 2026.3

The Trane Local integration controls Trane and American Standard thermostats over the local network using mutual TLS.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Lunatone DALI gateway
Version boundary: Added in 2025.11

The Lunatone Gateway integration controls and monitors DALI lighting through Lunatone’s gateway.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Marketplace card gzip permissions
Version boundary: Changed in 2026.11.3

The gzipped copy of a Marketplace card uses the same file mode as the card.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Marketplace catalog installation fallback
Version boundary: Changed in 2026.11.3

Marketplace keeps the content already resolved when a catalog installation falls back.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Mealie 3.7 meal plan types
Version boundary: Added in 2026.1

The Mealie integration supports the dessert, drink, and snack meal plan types introduced in Mealie 3.7.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Mealie shopping list responses
Version boundary: Added in 2026.3

Use `mealie.get_shopping_list_items` to retrieve structured shopping list data in an automation.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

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

### MELCloud Home energy reporting
Version boundary: Added in 2026.8.0

The MELCloud Home integration reports energy consumption and supports number entities.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### MELCloud Home swing modes
Version boundary: Changed in 2026.10.2

MELCloud Home hides swing modes for units without vanes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Meteo.lt forecast limit
Version boundary: Changed in 2025.11.2

Meteo.lt provides forecasts for locations in Lithuania. This patch removes the integration’s own forecast limit.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Midea air conditioner capability entities
Version boundary: Changed in 2026.11.3

Midea removes air conditioner entities for capabilities the device lacks.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Miele device support and forecasts
Version boundary: Added in 2025.6

Miele adds vacuum support, drying step sensors, washer-dryer program phases, and hob plate sensors. The integration also provides energy and water forecasts.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Miele filling-level sensor state class
Version boundary: Added in 2026.9.1

Miele filling-level sensors now report a `state_class`, allowing Home Assistant to compile statistics from their readings.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### Miele hob boost level
Version boundary: Changed in 2025.8.2

The Miele integration recognizes the `boost2` code from hobs.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Miele hob plate states
Version boundary: Changed in 2025.7

Update automations, scripts, and templates that compare hob plate states. Numeric states `0` through `18` become `plate_step_0` through `plate_step_18`, `110` and `220` become `plate_step_warm`, and `117`, `118`, and `217` become `plate_step_boost`. These changes require action only where the raw states are used.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Miele TQ1000WP programs and phases
Version boundary: Added in 2026.2.2

The Miele integration supports programs and program phases for the TQ1000WP tumble dryer.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Mill heating energy statistics
Version boundary: Added in 2025.5

The Mill integration provides statistics for tracking heating energy use over time.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Minimum Mealie version
Version boundary: Changed in 2025.11

The `mealie` integration requires Mealie 2 or later.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Mobile App custom zone states
Version boundary: Changed in 2025.11

With **Location Sent** set to **Zone Name Only**, the Mobile App tracker and corresponding `person` entity now use the custom zone’s friendly name, as they do with **Exact**. An automation that matched `kids_school` for `zone.kids_school` should match `School` if that is the zone’s friendly name.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Multiple Lyrion Music Servers in Squeezebox
Version boundary: Changed in 2025.10.2

The Squeezebox integration can work with multiple Lyrion Music Servers on a single Home Assistant instance.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Music Assistant built-in player entity
Version boundary: Changed in 2025.4.1

The Music Assistant integration no longer creates a Home Assistant media player entity for its built-in player.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Music Assistant player settings
Version boundary: Added in 2026.5

Music Assistant exposes configurable player settings as number, text, switch, and select entities. It also supports media player sound modes.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Music Assistant pre-announcement URLs
Version boundary: Added in 2026.2

Use a pre-announce URL to play a custom sound before a text-to-speech announcement.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### myUplink energy log sensors
Version boundary: Changed in 2026.11.1

The myUplink integration restores its energy log sensors.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### myUplink SMO20 priority sensor
Version boundary: Added in 2026.11.2

The myUplink integration exposes a priority sensor for SMO20 devices.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Météo-France alert sensor states
Version boundary: Changed in 2026.12

Match `green`, `yellow`, `orange`, or `red` in automations, scripts, and templates. The weather alert sensor previously reported `Vert`, `Jaune`, `Orange`, or `Rouge`, and the interface now translates the new states.

Source: <https://www.home-assistant.io/changelogs/>

### Météo-France weather conditions
Version boundary: Changed in 2025.4.4

The integration recognizes additional conditions from the Météo-France API and maps `Ciel clair` to a different Home Assistant weather condition.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Nederlandse Spoorwegen route sensors
Version boundary: Changed in 2026.1

Nederlandse Spoorwegen replaces its single sensor with separate sensors for individual train routes.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Nederlandse Spoorwegen timestamp
Version boundary: Changed in 2025.11

The Nederlandse Spoorwegen entity changed from a string to a timestamp. Update automations and scripts that use its value.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### NeoPool pool light opt-in
Version boundary: Added in 2026.9

Enable the pool light entity in the NeoPool integration's options when a light is wired to the relay, since the controller cannot detect the wiring.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Nest thermostat capabilities
Version boundary: Changed in 2026.9.2

Nest climate entities recalculate their `supported_features` from live device traits so the available controls can follow changes reported by the thermostat.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Nest thermostat turn-on behavior
Version boundary: Changed in 2026.9.3

The `climate.turn_on` action is idempotent for Nest thermostats. Calling it again after the thermostat is on leaves it on.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### Nettleie optimization
Version boundary: Added in 2026.1.1

An option is available for optimizing electricity network charges (Nettleie).

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Network UPS Tools status format
Version boundary: Changed in 2025.5

The status sensor reports the UPS display state. It separates multiple statuses with commas, so parsers that split status values on spaces need updating.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### New entities on sleeping Shelly RPC devices
Version boundary: Changed in 2026.11.1

A restored Shelly RPC device that is asleep gains its new entities when it wakes.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### NexBlue charger monitoring
Version boundary: Added in 2026.9

Connect your NexBlue account to discover its chargers. The integration exposes read-only sensors including charging state, power, and session and lifetime energy.

Source: <https://www.home-assistant.io/changelogs/>

### Nibe Heat Pump binary coil mappings
Version boundary: Changed in 2025.7.2

The Nibe Heat Pump integration handles binary coils that use non-default mappings.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Nibe Heat Pump date coils
Version boundary: Changed in 2026.10.1

Nibe Heat Pump no longer creates number entities for date coils.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Nibe Heat Pump flow units
Version boundary: Added in 2026.9.2

Nibe Heat Pump recognizes `l/min` as a sensor unit.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### NINA region selection
Version boundary: Changed in 2026.11.2

The NINA configuration flow keeps the selected regions.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Nord Pool 15-minute price intervals
Version boundary: Changed in 2025.10.1

Nord Pool correctly handles 15-minute price intervals.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Nord Pool normalized price indices
Version boundary: Added in 2025.8

The Nord Pool integration provides an action for normalized price indices.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### NRGkick vehicle-connected timestamp
Version boundary: Changed in 2026.2.3

NRGkick stops updating the vehicle-connected timestamp while the vehicle is disconnected.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Ohme and Growatt sensor statistics
Version boundary: Added in 2025.12.3

Ohme sensors declare the `measurement` state class, and Growatt power and energy sensors declare a `state_class`. These attributes let Home Assistant compile long-term statistics for those sensors.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### OMIE day-ahead electricity prices
Version boundary: Added in 2026.5

OMIE exposes the current and next-hour day-ahead electricity spot prices for both Spain and Portugal as sensors.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### OMIE prices by date
Version boundary: Added in 2026.8

Use the OMIE action to retrieve electricity prices for a specific date.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### On-demand Environment Canada alerts
Version boundary: Added in 2026.7

Use the Environment Canada `get_alerts` action to fetch currently active weather alerts on demand.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### OneDrive file deletion
Version boundary: Added in 2026.6

The OneDrive integration exposes an action that can delete files from an automation.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### ONVIF continuous PTZ movement
Version boundary: Changed in 2026.6

With `continuous_duration: 0`, `onvif.ptz` skips the automatic Stop command after ContinuousMove, so you can stop the camera with a separate call. Set a positive duration in seconds in the action data if the camera should stop automatically.

```yaml
continuous_duration: 3
```

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### OpenDisplay image delivery
Version boundary: Added in 2026.4

Home Assistant discovers OpenDisplay e-paper displays over Bluetooth and can send images to them.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### OpenEVSE manual override requests
Version boundary: Changed in 2026.10.1

OpenEVSE leaves manual override alone when it already matches the requested state.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### OpenWeatherMap wind gust sensor
Version boundary: Added in 2025.9

OpenWeatherMap exposes wind gusts through a dedicated sensor entity.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Opower energy exports and compensation
Version boundary: Changed in 2025.5

If you export energy to the grid, set `Opower {utility name} elec {account number} return` as **Return to grid** on the Energy dashboard. Use the separate `Opower {utility name} elec {account number} compensation` statistic to track what you are paid for those exports.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### OralB state and attribute values
Version boundary: Changed in 2025.11

Update automations to use `flight_menu`, `selection_menu`, `final_test`, and `pcb_test` for toothbrush states, and `daily_clean`, `gum_care`, `tongue_cleaning`, `super_sensitive`, and `deep_clean` for brushing modes. Pressure values are `power_button_pressed` and `button_pressed`, and sector values are `no_sector` and `sector_1` through `sector_4`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### OSO Energy holiday and away modes
Version boundary: Added in 2025.8

The OSO Energy integration provides actions for holiday mode and supports a custom away mode.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Overkiz local gateway host on rediscovery
Version boundary: Changed in 2026.8.3

Overkiz uses the saved host when it rediscovers a local gateway.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Overkiz towel dryer modes
Version boundary: Changed in 2025.5

On Atlantic Electrical Towel Dryers, Home Assistant's `auto` HVAC mode now selects Overkiz's `auto` mode. Select `prog` through presets.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Overkiz unknown cover state
Version boundary: Changed in 2026.5.1

When an Overkiz cover reports `unknown`, its `is_closed` value is `None`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Paperless-ngx, Immich, and LaMetric Time update entities
Version boundary: Added in 2025.7

Home Assistant exposes update entities for Paperless-ngx, Immich, and LaMetric Time.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Pentair ScreenLogic state values
Version boundary: Changed in 2025.2

Update references to pH and ORP dosing states to `dosing`, `mixing`, and `monitoring`. For climate `preset_mode`, use `solar`, `solar_preferred`, `heater`, and `dont_change`.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Philips Hue gradient segments
Version boundary: Added in 2026.12

Gradient lights can set a different color for each segment. The segment controls are hidden by default, so the existing light initially works as a single light.

Source: <https://www.home-assistant.io/changelogs/>

### Pi-hole v6 API support
Version boundary: Added in 2025.8

The Pi-hole integration supports the Pi-hole v6 API.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### pilight availability
Version boundary: Changed in 2026.5

The pilight integration is disabled because its library depends on `setuptools.pkg_resources`, which setuptools 82.0.0 removed.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Ping packet loss sensor
Version boundary: Added in 2026.1

The Ping integration exposes packet loss as a percentage through a sensor that is disabled by default.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Portainer container and volume management
Version boundary: Added in 2026.5

Portainer exposes buttons to kill or recreate containers and prune volumes. It also supports volume management.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Portainer container entities
Version boundary: Added in 2025.11

Portainer exposes switches, buttons, and sensors for controlling and monitoring containers.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Portainer container pause and resume
Version boundary: Added in 2026.4

Portainer exposes separate buttons to pause and resume containers.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Portainer disk space sensor defaults
Version boundary: Changed in 2026.12

Disk usage sensors for containers, images, and volumes per environment and the per-volume size sensors are disabled, including on existing installations. Re-enable the sensors you need on their entity pages. Enabled sensors update every 30 minutes.

Source: <https://www.home-assistant.io/changelogs/>

### Portainer image pruning and state sensor
Version boundary: Added in 2026.2

The Portainer integration exposes a button to prune images and a state sensor.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Portainer SSL verification setting
Version boundary: Changed in 2026.3.2

Portainer no longer forces `VERIFY_SSL`.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Powerfox gas meter support
Version boundary: Added in 2026.2

The Powerfox integration supports gas meters alongside electricity meters.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Powerwall 3 support and sensors
Version boundary: Added in 2026.7

The Tesla Powerwall integration supports Powerwall 3 and exposes operation mode and maximum charge and discharge power sensors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Prometheus water heater metrics
Version boundary: Added in 2025.12

The Prometheus integration exports metrics for entities in the `water_heater` domain.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Proximity distance to the zone boundary
Version boundary: Changed in 2025.3

Proximity now measures distance to the edge of a monitored zone and accounts for its radius. Existing automations based on distance from the center may need new thresholds.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Proximity matching for trackers with zone lists
Version boundary: Changed in 2026.7.1

Proximity uses `in_zones` when matching trackers that provide that attribute.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Proxmox VE monitoring sensors
Version boundary: Added in 2026.3

Proxmox VE exposes CPU, memory, disk usage, and status sensors for nodes, virtual machines, and containers.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Proxmox VE nodes returning HTTP 596
Version boundary: Changed in 2026.11.2

The Proxmox VE integration skips nodes that return HTTP status `596`.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Proxmox VE realm names
Version boundary: Changed in 2026.7.4

Proxmox VE authentication accepts realms with uppercase letters.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Qube Heat Pump monitoring
Version boundary: Added in 2026.4

The Qube Heat Pump integration reads energy performance and operating data over Modbus TCP on the local network.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Rabbit Air fan preset values
Version boundary: Changed in 2026.7

Use `auto`, `manual`, and `pollen` in automations, scripts, templates, and action calls that used `Auto`, `Manual`, or `Pollen`.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Radarr movie and queue responses
Version boundary: Added in 2026.3

The `radarr.get_movies` and `radarr.get_queue` actions return details about the library and current download queue, respectively.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Radio frequency transmitters
Version boundary: Added in 2026.5

Select an RF transmitter during setup of a compatible device integration such as Honeywell String Lights or Novy Cooker Hood. Transmitters can be ESPHome devices with a compatible sub-GHz module such as a CC1101, or a Broadlink RM4 Pro, which is limited to 433 MHz.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Rain detection on Velux GPU windows
Version boundary: Changed in 2025.9.2

Rain sensors on Velux GPU windows report precipitation correctly.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Rediscovery of removed Tasmota devices
Version boundary: Changed in 2026.11.3

Tasmota discovery can find a device again after it has been removed.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Rehlko generator monitoring
Version boundary: Added in 2025.5

Use the Rehlko integration to monitor the status of a Kohler generator enabled for Rehlko, formerly Kohler Energy Management.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Renault charging mode and limits
Version boundary: Added in 2026.4

Renault exposes a charging settings mode sensor and controls for setting both the minimum and target battery state of charge.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Reolink AI detection device class
Version boundary: Changed in 2026.8

Reolink AI detection binary sensors now use the `motion` device class.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Reolink baby cry detection
Version boundary: Added in 2025.2

The Reolink integration exposes baby cry detection as a sensor.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Reolink camera sensors
Version boundary: Added in 2025.4

The Reolink integration supports smart AI sensors and exposes a day/night state sensor.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Reolink camera settings
Version boundary: Added in 2026.9

Set floodlight on and off schedule times, synchronize the camera clock with a button, select the anti-flicker frequency, or toggle the tamper alarm from Home Assistant.

Source: <https://www.home-assistant.io/changelogs/>

### Reolink detection categories
Version boundary: Added in 2025.11

Reolink can report bicycles and distinguish types of people, vehicles, and animals detected by cameras.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Reolink device registry cleanup
Version boundary: Changed in 2025.5.2

The Reolink integration corrects device registry entries for devices that were incorrectly combined.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Reolink Duo lens sub-devices
Version boundary: Changed in 2026.7

Duo PoE and Duo WiFi move camera and motion/AI sensor entities with `lens 0` or `lens 1` name suffixes to per-lens sub-devices and drop those suffixes. Update automations that target the parent camera device to target the appropriate lens sub-device.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Reolink exposure and audio noise reduction
Version boundary: Added in 2025.12

Supported Reolink cameras expose an exposure-mode select entity and audio noise reduction controls.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Reolink password length
Version boundary: Changed in 2025.4

Reolink passwords are limited to 31 characters. If an existing password exceeds the limit, the integration opens a reauthentication flow asking you to change it.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Reolink pet chime
Version boundary: Added in 2026.2

The Reolink integration offers a pet chime option for playing a distinct chime when a pet is at the door.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Restoring customizations on re-add
Version boundary: Changed in 2025.7

Home Assistant restores user customizations when a deleted device or entity is added again.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Rexel Energeasy Connect gateways
Version boundary: Added in 2026.7

Overkiz supports Rexel Energeasy Connect through its cloud and local APIs. The 2026.7.1 patch fixes initial setup through the local API.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Risco clock synchronization
Version boundary: Added in 2026.1

Use the Risco integration's `set_time` action to synchronize the local alarm panel's clock.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Roborock dock water box sensors
Version boundary: Added in 2026.2

The Roborock integration exposes sensors for the dock water box status.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Roborock fan speed validation
Version boundary: Changed in 2026.4.4

The Roborock integration validates requested fan speeds and handles errors when setting them.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Roborock Q7 support
Version boundary: Added in 2026.1

The Roborock integration supports Q7 devices in read-only mode with battery, status, and cleaning sensors.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Roborock region selection
Version boundary: Added in 2026.2.3

The Roborock integration now lets you select a region.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Roth Touchline climate presets
Version boundary: Changed in 2026.4

Update automations and scripts to use `none` for `Normal`, `sleep` for `Night`, `away` for `Holiday`, and `program_1`, `program_2`, and `program_3` for `Pro 1`, `Pro 2`, and `Pro 3`, respectively.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### ScorpionTrack location sharing
Version boundary: Added in 2026.8

Set up ScorpionTrack using a public location-share link. Home Assistant creates a device tracker for each vehicle in the shared feed.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### SEKO PoolDose monitoring
Version boundary: Added in 2025.9

The SEKO PoolDose integration monitors water temperature and chemical levels for pools and spas with SEKO water treatment systems.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Senz OAuth2 scope and URLs
Version boundary: Changed in 2025.12.5

The Senz integration requests the `openid` scope and uses updated OAuth2 URLs.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Shelly BLU TRV external temperature
Version boundary: Changed in 2025.2.1

The **External Temperature** number entity no longer takes its state from the Shelly BLU TRV’s current temperature reading.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Shelly camera entities
Version boundary: Added in 2026.9

The Shelly integration exposes camera and motion detection entities, plus a privacy switch that disables the lens.

Source: <https://www.home-assistant.io/changelogs/>

### Shelly circuit breakers
Version boundary: Added in 2026.8.0

The Shelly integration can turn supported circuit breakers on and off and exposes sensors for the output state and safety switch.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Shelly climate and valve entities
Version boundary: Added in 2025.11

The Shelly integration supports climate and valve entities.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Shelly Enhanced Security
Version boundary: Added in 2026.8

The Shelly integration supports the HTTPS-only Enhanced Security mode on firmware 2.0 for Gen 2 and newer devices.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Shelly integration for FrankEver, LinkedGo, and Ogemray
Version boundary: Added in 2025.4

Use the Shelly integration for FrankEver, LinkedGo, and Ogemray devices. The three brands are listed as virtual integrations.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Shelly RPC cover state at position zero
Version boundary: Changed in 2026.11.1

Shelly RPC covers report themselves closed at position `0`.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### Shelly virtual components without a view
Version boundary: Changed in 2026.11.3

The Shelly integration handles virtual components even when they have no view.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Smart Meter B Route
Version boundary: Added in 2025.10

Use the Smart Meter B Route integration to read real-time energy consumption from smart meters that support the Japanese B Route protocol.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SmartThings air conditioner motion presets
Version boundary: Added in 2025.10.2

SmartThings exposes motion presets for air conditioners that support them.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SmartThings air conditioners without demand response status
Version boundary: Changed in 2026.11.3

SmartThings adds air conditioners even when they have no demand response status.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### SmartThings air quality and appliance sensors
Version boundary: Added in 2026.1

SmartThings exposes PM1, PM2.5, and PM10 air quality sensors, hood filter usage, and temperature sensors for One Door refrigerators.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### SmartThings appliance and climate capabilities
Version boundary: Added in 2025.6

SmartThings adds support for cooktops, hobs, and water heaters. It also supports hood fan speeds, Steam Closet modes, freezer and cooler temperatures, washer spin and soil levels, valve positions, heat pump zone climates, and atmospheric pressure.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### SmartThings climate presets
Version boundary: Added in 2025.4.1

SmartThings climate entities can expose preset modes.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### SmartThings CoolSelect+ binary sensor
Version boundary: Changed in 2025.4.3

The SmartThings integration now exposes a binary sensor for CoolSelect+.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### SmartThings dual-cavity ovens
Version boundary: Added in 2026.3

SmartThings exposes separate entities for each chamber of a dual-cavity Samsung oven.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### SmartThings energy and power sensors
Version boundary: Changed in 2025.3

A switch alone no longer provides energy or power sensors. Devices with the corresponding energy or power capabilities still provide those readings.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SmartThings firmware and device capabilities
Version boundary: Added in 2025.4

SmartThings adds firmware updates through Home Assistant, event entities, PM0.1 sensors, washer rinse cycle settings, and TV and media player support.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### SmartThings media player sources
Version boundary: Changed in 2026.6

SmartThings media players use standardized values in the `source` attribute, including `digital_input` for `D.IN` and `bluetooth` for `BT`. Update automations, dashboards, and templates that compare those values.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### SmartThings prewash job state
Version boundary: Added in 2025.3.2

SmartThings recognizes prewash as a job state.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SmartThings range hood fan speed
Version boundary: Added in 2026.1

The SmartThings integration can adjust the fan speed of range hoods.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### SmartThings SmartTag entities
Version boundary: Changed in 2025.5.2

The SmartThings integration no longer creates entities for SmartTags.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### SmartThings suggested device areas
Version boundary: Changed in 2025.5.2

The integration sets a suggested area only for new devices.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### SmartThings thermostat automatic mode
Version boundary: Changed in 2025.5.3

SmartThings maps the thermostat's automatic mode to Home Assistant's `heat_cool` mode.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### SmartThings TV input selection
Version boundary: Added in 2026.6

SmartThings TV media players can select the TV's input source from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### SMLIGHT Ultima Bluetooth and infrared
Version boundary: Added in 2026.8

The SMLIGHT integration supports Bluetooth proxying and infrared reception on Ultima devices.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Snoo transport
Version boundary: Changed in 2025.8.2

The Snoo integration switches from PubNub to MQTT.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### SolarEdge battery storage sensors
Version boundary: Added in 2026.5

SolarEdge exposes aggregate daily charge and discharge energy and per-battery daily charge energy, discharge energy, state of charge, and power. Enable the sensors you need because all of them are disabled by default.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### SolarEdge module statistics after gaps
Version boundary: Changed in 2026.10.2

SolarEdge module statistics retain their sum across gaps in data.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Solarman local integration
Version boundary: Added in 2026.4

The Solarman integration monitors energy production and consumption and controls supported devices over the local network.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Somfy bioclimatic pergola open tilt
Version boundary: Changed in 2026.12

The Overkiz open tilt action sets the slats to vertical at tilt 60. Set the tilt position explicitly to 100 to get the previous open tilt result.

Source: <https://www.home-assistant.io/changelogs/>

### Somfy RTS tilt-only venetian blinds
Version boundary: Changed in 2026.12

Replace `cover.open_cover`, `cover.close_cover`, and `cover.stop_cover` with `cover.open_cover_tilt`, `cover.close_cover_tilt`, and `cover.stop_cover_tilt`. Open tilt moves to the blind's My position. For incremental movement, use the new **Open tilt one step** and **Close tilt one step** buttons.

Source: <https://www.home-assistant.io/changelogs/>

### Sonos Favorites as sources
Version boundary: Changed in 2026.6.4

Sonos includes Favorites in the source list and determines dynamically whether to expose `SELECT_SOURCE`.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Sonos music search
Version boundary: Added in 2026.6

Search for tracks, albums, and artists across your Sonos music services from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Sonos playlists in Favorites
Version boundary: Changed in 2025.6

Sonos playlists now appear under Favorites in the integration.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Sonos podcast favorites
Version boundary: Added in 2026.2

Sonos podcast favorites appear in the media browser.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Sonos UPnP issue
Version boundary: Added in 2025.12.5

The Sonos integration creates an issue when UPnP is disabled on the Sonos system.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Spotify device volume support
Version boundary: Changed in 2026.11.2

The Spotify media player respects whether the playback device supports volume control.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Squeezebox alarm entities
Version boundary: Added in 2026.1

Squeezebox exposes binary sensors for upcoming, active, and snoozed alarms, plus a timestamp sensor for the next scheduled alarm.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Squeezebox playlist search
Version boundary: Changed in 2025.9.2

Squeezebox media searches honor the playlist `media_class_filter`.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Squeezebox service updates
Version boundary: Added in 2025.6

The Squeezebox integration exposes update entities for the Squeezebox service.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Stream recording with non-monotonic packets
Version boundary: Changed in 2026.11.3

The stream recorder skips packets with non-monotonic timestamps.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Stream source TLS verification
Version boundary: Changed in 2026.10.1

Stream sources return to unverified TLS by default. The stream integration adds a `verify_ssl` option to enable verification.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Subaru fourth-generation API support
Version boundary: Added in 2026.6.4

The Subaru integration supports `API_GEN_4`.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Sunricher DALI lighting
Version boundary: Added in 2025.11

The Sunricher DALI integration can manage and monitor DALI lighting systems.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Synology DSM external storage monitoring
Version boundary: Added in 2025.5

The Synology DSM integration can monitor external USB drives attached to the NAS.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### System Monitor fan and battery sensors
Version boundary: Added in 2025.12

The System Monitor integration exposes fan and battery sensors for the host system.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Tado heating circuit selection
Version boundary: Added in 2026.9

Choose which heating circuit serves a Tado zone when the home has more than one circuit.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### TechnoVE status sensor state
Version boundary: Changed in 2025.3

Update references to the TechnoVE status sensor state `high_charge_period` to use `high_tariff_period`.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Tedee lock state during calibration and updates
Version boundary: Changed in 2026.8.2

Tedee locks report `unknown` during calibration and updates.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Telegram Bot plain-text parsing on restart
Version boundary: Changed in 2025.7.1

Telegram bots configured to use the plain-text parser can load after Home Assistant restarts.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Tesla Fleet and Teslemetry route trackers
Version boundary: Changed in 2026.7

Route tracker states now use the route coordinates (`home`, `not_home`, or a zone name), and Teslemetry also drops the `location_name` attribute. For automations that use the destination name, enable the disabled-by-default **Destination** sensor (`sensor.<vehicle>_destination` in Tesla Fleet or `sensor.*_destination` in Teslemetry) and use it in place of the old state or attribute.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Tesla Fleet partner registration regions
Version boundary: Changed in 2026.2.2

Tesla Fleet partner registration uses all regions.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tesla Wall Connector power calculation
Version boundary: Added in 2026.8

Select single-phase or split-phase versus three-phase service in Tesla Wall Connector options to match the total power calculation to the installation.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Teslemetry charging and preconditioning
Version boundary: Added in 2025.9

Teslemetry exposes actions for vehicle charging and preconditioning.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Teslemetry vehicle entities
Version boundary: Added in 2025.6

Teslemetry exposes a hazard lights binary sensor, a valet mode switch, and a credit balance sensor.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Tessie energy site history
Version boundary: Added in 2026.3

Tessie supports full energy history for the Energy dashboard and exposes island and grid status sensors for energy sites.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Tessie navigation destination
Version boundary: Added in 2026.8.0

Use the Tessie integration's text entity to set the navigation destination.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Tibber EV charger sensors and settings
Version boundary: Added in 2026.2

Tibber exposes EV charger status binary sensors and additional EV charging settings. The integration also adds temperature and grid sensors.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tibber price intervals and attributes
Version boundary: Changed in 2025.10

Starting October 1, `tibber.get_prices` returns 15-minute electricity prices in place of hourly prices. The `price_level` attribute was removed, and `intraday_price_ranking` now uses a 0-to-1 scale.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Tile BLE tracking
Version boundary: Added in 2026.12

Track and ring Tile trackers over Bluetooth. The local Tile BLE integration can run alongside the cloud-based Tile integration.

Source: <https://www.home-assistant.io/changelogs/>

### Tilt toggle at the closed 100 position
Version boundary: Changed in 2026.12

Toggling the tilt opens slats closed at 100 on BleBox shutters with 180-degree slats, Lutron Caséta tilt-only blinds, Qbus slats, and Z-Wave window coverings. Use the close tilt action to move the slats to the closed position at 0.

Source: <https://www.home-assistant.io/changelogs/>

### ToGrill ambient temperature alarms
Version boundary: Added in 2026.4

The ToGrill integration lets you set the lower and upper ambient temperature limits for alarms.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### ToGrill Bluetooth thermometers
Version boundary: Added in 2025.9

Home Assistant can monitor ToGrill-compatible Bluetooth grill thermometers through the ToGrill integration.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Traccar Server API token
Version boundary: Changed in 2025.11

Existing Traccar Server setups must reauthenticate using an API token. Generate the token in the Traccar server’s user settings, then enter it under **Settings** > **Devices & services** > **Traccar Server** > **Reconfigure**.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Transient zeros in qBittorrent totals
Version boundary: Changed in 2026.2.2

The qBittorrent integration filters out transient zero values from its all-time statistics.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Tuya fan speed at zero
Version boundary: Changed in 2026.9.4

Setting a Tuya fan's speed to 0% turns the fan off.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.4>

### Tuya sensor unit precedence
Version boundary: Changed in 2026.6

A unit supplied by the Tuya API takes precedence over Home Assistant's default. If a device reports an invalid or unexpected unit, report the device details and its reported unit.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Tuya Water Detector alarm state
Version boundary: Changed in 2025.2.5

The Tuya integration recognizes a Water Detector value of `1` as an alarm state.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Ubiquiti airOS firmware 8.7.11 support
Version boundary: Added in 2025.8.1

The Ubiquiti UISP airOS integration supports devices running airOS firmware 8.7.11.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Ukraine Alarm state selection
Version boundary: Changed in 2025.11.2

The Ukraine Alarm integration blocks selecting a state during configuration.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Uncalibrated Shelly RPC covers
Version boundary: Changed in 2026.10.1

An uncalibrated Shelly RPC cover reports its state based on its last direction of movement.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### UniFi Protect 7.4 alarm panels
Version boundary: Changed in 2026.12

On UniFi Protect 7.4 consoles, replace automations' references to the NVR **Alarm Manager** panel with the appropriate alarm control panel for an arm profile in the global alarm manager.

Source: <https://www.home-assistant.io/changelogs/>

### UniFi Protect alarm equipment
Version boundary: Added in 2026.5

UniFi Protect 7.1 or later is required for the new alarm control panel, PoE Siren and SuperLink Siren entities, and SuperLink Relay switches.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### UniFi Protect alarm profile selection
Version boundary: Added in 2026.6

Use the alarm profile select entity to switch between UniFi Protect alarm profiles from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### UniFi Protect detection entities
Version boundary: Changed in 2026.8

Detection binary sensors lose the `event_score` attribute, so automations that filter on the score need another condition. Event IDs and detected types are now available on the **Motion detection**, **Smart detection**, and **Sound detection** event entities.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### UniFi Protect host override
Version boundary: Changed in 2026.9.1

UniFi Protect now honors the configured host override in public-only mode.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.1>

### UniFi Protect PTZ presets and patrol
Version boundary: Added in 2026.3

Use `unifiprotect.ptz_goto_preset` to trigger a PTZ camera preset. A patrol select entity exposes the current selection with live state updates.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### UniFi Protect RTSPS certificate verification
Version boundary: Changed in 2026.10.1

UniFi Protect skips TLS certificate verification for its RTSPS streams.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### UniFi Protect vehicle detection
Version boundary: Changed in 2025.12

Use the **Vehicle Detection Event** entity in place of the removed legacy license plate event sensor. The event fires after a three-second delay for thumbnail and license plate data quality and can provide license plate recognition, vehicle type, color, and confidence scores.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### UniFi WAN latency state
Version boundary: Changed in 2026.9.2

The UniFi integration reports WAN latency as `unknown` when the monitor is unresponsive.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Update coordinator retriggering
Version boundary: Changed in 2025.11

A custom integration can now retrigger an update through its update coordinator.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Vacuum area cleaning
Version boundary: Added in 2026.3

In a supported Matter, Ecovacs, or Roborock vacuum's entity settings, use **Map vacuum segments to areas** to match its detected segments to Home Assistant areas. Then use **Clean area** (`vacuum.clean_area`) to send the vacuum to one or more mapped areas. A change to the vacuum's segments raises a Repair so you can update the mapping. Voice commands for area cleaning are unavailable in this release.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Velux closed-state detection
Version boundary: Changed in 2025.9.2

The Velux integration determines whether a cover is closed from its position percentage.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Velux precipitation detection
Version boundary: Added in 2025.8

Velux windows equipped with rain sensors can report precipitation to Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### VeSync advanced sleep fan mode
Version boundary: Changed in 2026.1

Replace `advancedSleep` with `advanced_sleep` in automations and scripts that use this VeSync fan mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### VeSync dual-basket air fryers
Version boundary: Changed in 2026.12

Existing sensors are shown as **Basket 1** sensors with their original entity IDs. The second basket has its own **Basket 2** sensors.

Source: <https://www.home-assistant.io/changelogs/>

### VeSync LAP-V102S-AUSR support
Version boundary: Added in 2025.5.1

The VeSync integration supports the `LAP-V102S-AUSR` model.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### VeSync sleep preset
Version boundary: Changed in 2026.2

If your automations or scripts use the VeSync preset `advanced_sleep`, you must change them to use `sleep`.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### VeSync smart tower fan speed
Version boundary: Changed in 2025.10.4

VeSync shows the fan speed for smart tower fans.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ViCare temperature differences
Version boundary: Changed in 2026.11.2

ViCare treats the heating curve shift and domestic hot water hysteresis as temperature differences measured in kelvin (`K`).

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Victron Energy monitoring over Bluetooth
Version boundary: Added in 2025.12

The Victron BLE integration monitors compatible Victron Energy devices in real time over Bluetooth Low Energy.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Victron Remote Monitoring
Version boundary: Added in 2025.10

The Victron Remote Monitoring integration retrieves site statistics and solar production and consumption forecasts from the VRM portal.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Vizio app name on non-app inputs
Version boundary: Changed in 2026.9.2

Vizio drops the unknown-app placeholder from `app_name` on non-app inputs.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Vizio host changes on rediscovery
Version boundary: Changed in 2026.7.3

When Zeroconf rediscovers a Vizio device, the integration updates the host in its configuration entry.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Vodafone Station tracker retention
Version boundary: Changed in 2025.9.2

Vodafone Station preserves `device_tracker` entities that have no associated device.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Volvo charging power while idle
Version boundary: Changed in 2025.8.3

The Volvo integration reports charging power as zero when the vehicle is not charging.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Volvo engine status
Version boundary: Changed in 2025.12.4

The Volvo integration exposes engine status for all engine types.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Wallbox max ICP
Version boundary: Changed in 2025.3.4

The Wallbox integration now uses a fixed value for max ICP.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### WaterFurnace climate and energy entities
Version boundary: Added in 2026.5

WaterFurnace geothermal systems expose a climate entity and energy statistics.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Watts Vision + heating zones
Version boundary: Added in 2026.1

The Watts Vision + integration can control individual heating zones.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Watts Vision + timer mode
Version boundary: Added in 2026.6

Watts Vision + supports a timer mode action and exposes HVAC action and preset mode.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### WeatherFlow sensor reset timestamp
Version boundary: Changed in 2026.10.2

WeatherFlow no longer updates `last_reset` on every device report.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### WeatherFlow Tempest battery readings
Version boundary: Changed in 2026.3

The WeatherFlow integration now reports battery level as a percentage for Tempest stations.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Whirlpool washer and dryer door state
Version boundary: Changed in 2025.8

Washer and dryer door state moves to a dedicated binary sensor, and the main machine state sensor reports only cycle states. Update door-state automations and scripts to use the binary sensor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### WiZ occupancy source
Version boundary: Added in 2026.5.1

WiZ accepts `wfsens` as a source of occupancy data.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### WLED segment freezing
Version boundary: Added in 2026.5

WLED effects can be frozen on individual LED segments.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### WLED Wi-Fi sensors on wired devices
Version boundary: Changed in 2026.10.1

The WLED integration no longer adds Wi-Fi sensors to wired devices.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Xbox following and follower counts
Version boundary: Changed in 2025.12

Friends are no longer included in the **Following** and **Followers** sensor counts.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Xbox game and profile images
Version boundary: Added in 2025.11

The Xbox integration can show the current game image, avatar, and Gamerpic for you and your friends.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Xbox media-source identifiers
Version boundary: Changed in 2025.12

The Xbox media browser now supports multiple accounts and uses a new media-source identifier format.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Xbox sensor updates and last-seen timestamps
Version boundary: Changed in 2025.11.2

Xbox sensors suppress updates caused solely by fluctuations in the “last seen” timestamp.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Xiaomi BLE Body Composition Scale S400
Version boundary: Added in 2025.5

The Xiaomi BLE integration supports the Body Composition Scale S400.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### XMPP servers without TLS
Version boundary: Changed in 2025.9.2

The XMPP integration works with non-TLS servers again.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### YoLink valve state in Class A mode
Version boundary: Changed in 2025.8.2

YoLink valve entities now report their state correctly when the device runs in Class A mode.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### YouTube channel monitoring
Version boundary: Added in 2025.5

The YouTube integration can monitor your own YouTube channel.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Zinvolt maximum output when unlocked
Version boundary: Changed in 2026.6.2

The maximum output is set to 2 kW when the Zinvolt device is unlocked.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

## Control devices and respond to events

### Actron Air mode switches
Version boundary: Added in 2026.1

Actron Air exposes switch entities for Away Mode, Continuous Fan, Quiet Mode, and Turbo Mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### AirPatrol Wi-Fi controls and sensors
Version boundary: Added in 2026.1

The AirPatrol integration controls air conditioners through AirPatrol Wi-Fi devices and exposes temperature and humidity sensors.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Alexa Devices events in virtual groups
Version boundary: Changed in 2026.6.4

The Alexa Devices integration removes event entities from virtual groups.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Alexa lists and Echo communication switches
Version boundary: Added in 2026.7

Alexa Devices exposes Alexa shopping and to-do lists as to-do entities. It also exposes switches for announcements and communications on Echo devices.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### AmberElectric forecast actions
Version boundary: Added in 2025.8

Automations and scripts can request forecasts through AmberElectric actions.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Bang & Olufsen physical button presses
Version boundary: Added in 2025.2

The Bang & Olufsen integration provides entities that let automations react to physical button presses on all Bang & Olufsen devices.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Beoremote One button events
Version boundary: Added in 2025.12

The Bang & Olufsen integration exposes Beoremote One buttons as event entities that automations can react to.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### BleBox cover tilt and firmware controls
Version boundary: Added in 2026.6

BleBox cover and shutter entities support tilt-only mode and 180-degree tilt. The update platform exposes installed and latest firmware versions and can start firmware updates from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Bosch SHC child lock switch
Version boundary: Changed in 2026.10.1

The Bosch SHC integration creates a child lock switch only when `ChildProtection` exists.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### CalDAV calendar event identifiers
Version boundary: Changed in 2026.5.3

CalDAV populates `uid` and `recurrence_id` in calendar events.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Camera motion events in HomeKit
Version boundary: Changed in 2026.11.1

The HomeKit integration delivers camera motion events to HomeKit again.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### Clearing the IMAP custom data event template
Version boundary: Changed in 2026.9.3

Clearing the custom data event template in the IMAP integration's options now resets the saved template.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### Comelit force alarm actions
Version boundary: Added in 2026.4.2

The Comelit integration allows force alarm actions.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Control4 climate devices
Version boundary: Added in 2025.11

The Control4 integration supports climate devices such as thermostats.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Cover action speed
Version boundary: Added in 2026.9

The open, close, and set position actions for covers accept an optional speed parameter on covers that support multiple speeds.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Denon HEOS grouping validation
Version boundary: Changed in 2025.1

Every member passed to a HEOS grouping action must be a valid HEOS player. An unknown or invalid member now causes the action to raise an exception.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### EcoNet fan mode option type
Version boundary: Changed in 2026.6.4

The EcoNet fan mode select entity's return type changed from integer to string.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Ecovacs edge mopping and auto-empty controls
Version boundary: Added in 2025.12

The Ecovacs integration exposes a border spin switch for mopping edges and an auto-empty select entity.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Edifier Infrared button mappings
Version boundary: Changed in 2026.8

R2000DB and R2730DB command mappings are corrected automatically, including the swapped power and mute commands on R2730DB. Update scripts and automations that relied on the old mappings.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### ekey bionyx access events
Version boundary: Added in 2025.10

The ekey bionyx integration receives events for individual finger scans and digital inputs from ekey bionyx access-control systems.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Enphase Envoy ACB battery controls
Version boundary: Added in 2026.8.0

Enphase Envoy exposes ACB battery sensors and controls to put the battery to sleep and wake it.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Environment Canada radar options
Version boundary: Added in 2026.9

Environment Canada radar images can be smoothed and can include a short-term forecast.

Source: <https://www.home-assistant.io/changelogs/>

### Eurotronic Comet Blue setpoints and offset
Version boundary: Added in 2026.6

Eurotronic Comet Blue thermostats expose number entities for the eco and comfort setpoints and the temperature offset.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Flic buttons over Bluetooth
Version boundary: Added in 2026.11

Pair Flic 2, Flic Duo, and Flic Twist directly over Bluetooth without an account. Button presses expose events for automations, and Flic Twist also reports how far it was turned.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#new-integrations>

### FRITZ!SmartHome routine switches
Version boundary: Added in 2026.1

Switch entities let you enable or disable FRITZ! Smart Home routines from Home Assistant.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Fumis pellet stove controls
Version boundary: Added in 2026.5

Use the Fumis online service to connect pellet stoves, pellet boilers, and hybrid wood and pellet stoves equipped with a Fumis WiRCU Wi-Fi module. The integration reports room temperature and can set a target temperature or turn the stove on or off.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Google Nest fan timer action
Version boundary: Added in 2026.6

Use `nest.set_fan_timer` to set a Nest thermostat's fan timer from an automation or script.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Growatt inverter controls
Version boundary: Added in 2025.11

The Growatt integration can control MIN/TLX inverters and enable grid charging.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### HDFury HDMI controls and signal status
Version boundary: Added in 2026.2

The HDFury integration can select HDMI ports, change operating modes, and mute audio on devices such as the VRROOM and Diva. It also reports input and output signal status.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### HDMI-CEC standby command
Version boundary: Changed in 2026.6

Calling `turn_off` on an HDMI-CEC switch or media player sends the standard CEC standby command. If you relied on the previous power-off command, you can still send it through `hdmi_cec.send_command` using keypress `0x44` followed by `0x6c`.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### HEOS play queue controls
Version boundary: Added in 2025.5

The HEOS integration can add items to the play queue and remove queued items.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Home Connect Favorite button events
Version boundary: Added in 2026.9

Home Connect exposes short and long presses of the Favorite button on hobs and hoods as events for automations.

Source: <https://www.home-assistant.io/changelogs/>

### Home Connect resume button
Version boundary: Added in 2025.7.2

Home Connect provides a resume command button when an appliance is paused.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Homee fans and alarm control panels
Version boundary: Added in 2025.6

The Homee integration supports fans and exposes alarm control panels.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### HomeKit Controller support for resource-limited devices
Version boundary: Changed in 2025.9.4

HomeKit Controller polls characteristics in batches to avoid overwhelming resource-limited devices.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### HomeKit doorbell event type
Version boundary: Changed in 2026.7.1

The HomeKit Device doorbell event entity uses `ring` as its event type.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### HomeKit television power control
Version boundary: Added in 2025.4

You can turn televisions exposed by the HomeKit integration on or off from HomeKit.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### HomeLink triggers from vehicles
Version boundary: Added in 2026.1

The HomeLink integration lets you use your vehicle's HomeLink controls to trigger smart home routines.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### HomematicIP Cloud doorbell events
Version boundary: Changed in 2025.5.2

HomematicIP Cloud fires a single doorbell event per press, so an automation listening for the event receives it once.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### HomeWizard battery group mode
Version boundary: Added in 2025.7

Use battery group mode to adjust charging and discharging behavior for HomeWizard batteries.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### HTML5 push notifications
Version boundary: Added in 2026.5

HTML5 Push Notifications is classified as a notification service and gains an event platform and the `html5.send_message` entity action.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Husqvarna Automower calendar event summaries
Version boundary: Changed in 2025.8

Husqvarna Automower prefixes calendar event summaries with the device name. This may affect automations that match the previous summary format.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Immich file uploads
Version boundary: Added in 2025.8

The Immich integration provides an action to upload files directly to Immich.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Infrared proxies and LG TV control
Version boundary: Added in 2026.4

The Infrared integration uses ESPHome proxies with an IR transmitter, and the controlled device still needs an integration that speaks its IR protocol. Set up a proxy such as the Seeed Studio XIAO IR Mate and add LG Infrared to get a media player and remote-control buttons for an LG TV, with assumed states because IR is one-way.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Infrared receiver event entities
Version boundary: Added in 2026.6

Supported Infrared transmitters can expose received commands as event entities to drive automations. ESPHome is the first transmitter integration to support receiving, using a wired IR receiver, and LG Infrared is the first device integration to expose the received commands as events.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Jellyfin queue controls
Version boundary: Added in 2026.4

Jellyfin media player entities support shuffle and enqueueing media.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Jewish Calendar holiday sensor
Version boundary: Changed in 2025.4

In Israel, the holiday sensor reports `Shmini Atzeret, Simchat Torah` for Simchat Torah and `Family Day, Rosh Chodesh` for the 30th of Shvat. Use the `type` attribute in place of the removed `type_id`.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### KlikAanKlikUit radio frequency control
Version boundary: Added in 2026.7

The KlikAanKlikUit integration controls self-learning 433.92 MHz devices. It uses assumed states because the devices provide no RF feedback.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### LG ThinQ humidity controls
Version boundary: Added in 2026.2

The LG ThinQ integration can control humidifiers and dehumidifiers.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### LG TV serial control
Version boundary: Added in 2026.6

LG TV via Serial controls compatible LG TVs over RS-232 using a direct cable, USB-to-serial adapter, or ESPHome serial proxy. Control works even while the TV is in standby.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### LG webOS TV screen switch
Version boundary: Added in 2026.9

Use the screen switch to turn off the TV picture while keeping the audio running.

Source: <https://www.home-assistant.io/changelogs/>

### LG webOS TV volume control with the TV speaker
Version boundary: Changed in 2026.11.3

The LG webOS TV media player keeps its volume-setting control available when the TV speaker is active.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Local Harman Luxury Audio control
Version boundary: Added in 2026.8.0

Control Arcam Radia ST5 and ST60 streamers and equivalent JBL and Mark Levinson models directly over the local network without a cloud account.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Local Helty Flow control
Version boundary: Added in 2026.7

The Helty Flow integration controls ventilation units equipped with the smart Wi-Fi interface directly over the local network.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Lutron Caseta multi-tap actions
Version boundary: Added in 2025.10

Lutron Caseta supports multi-tap button actions for automations.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Matrix image notifications with read-only access
Version boundary: Changed in 2025.5.3

Matrix notifications can send an image when Home Assistant has read-only access to the image file.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### MELCloud air-to-water zone controls
Version boundary: Added in 2026.8

Use on/off control, an operation-mode select, and a flow-temperature number for air-to-water heat pump zones in the MELCloud integration.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### MikroTik interface controls
Version boundary: Added in 2026.9

Use switches to turn Ethernet and Wi-Fi interfaces on or off, a select entity to set the PoE output mode, and a binary sensor to check interface connectivity.

Source: <https://www.home-assistant.io/changelogs/>

### Mitsubishi Comfort local control
Version boundary: Added in 2026.6

Mitsubishi Comfort uses a Kumo Cloud account for initial discovery and credential retrieval, then controls each indoor unit over the local network. The integration also supports temperature monitoring for Kumo Station outdoor units.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Mobile App notification entities
Version boundary: Added in 2026.5

The Mobile App integration exposes a notification entity for each device alongside the existing notify actions. Use the Group helper in the UI to send one notification to several devices.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Music Assistant favorites button
Version boundary: Added in 2025.7

Press the Music Assistant button entity to add the currently playing item to favorites. It works with queued items, external sources, and radio stations.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Music Assistant grouped playback targets
Version boundary: Changed in 2026.12.1

A play media request sent to a Music Assistant player in a group now plays on the selected player.

Source: <https://www.home-assistant.io/changelogs/>

### Niko Home Control heating zones
Version boundary: Added in 2025.12

The Niko Home Control integration exposes climate entities for controlling Niko heating zones.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Niko Home Control scenes
Version boundary: Added in 2025.11

The integration makes scenes from Niko Home Control available in Home Assistant.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### NRGkick charging control
Version boundary: Added in 2026.3

NRGkick EV chargers expose a switch that can enable or pause vehicle charging.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### ntfy notification updates and removal
Version boundary: Added in 2026.2

Use sequence IDs to update ntfy notifications. Separate actions are available to dismiss or delete notifications.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### ntfy notifications and incoming events
Version boundary: Added in 2025.10

Outgoing ntfy notifications can include tags, icons, URLs, and attachments. Use the event platform to subscribe to a topic and trigger automations on incoming messages.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### OctoPrint temperature controls
Version boundary: Added in 2025.11

The OctoPrint integration can set the temperature of the printer’s tool and bed.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Ohme charging controls
Version boundary: Added in 2026.6

Ohme EV chargers expose a state-of-charge input number and a solar boost switch.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### OneDrive file upload action
Version boundary: Added in 2025.4

The OneDrive integration provides an action for uploading files to OneDrive from automations and scripts.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### ONVIF event webhook IDs
Version boundary: Changed in 2026.11.1

ONVIF uses a randomly generated webhook ID for events.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### ONVIF webhook subscription URLs
Version boundary: Changed in 2026.11.2

ONVIF subscribes to webhook notifications only when a webhook URL is available.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### OpenEVSE charging switches
Version boundary: Added in 2026.9

Enable solar PV divert to charge from surplus solar power, or enable the current shaper to limit charging to protect your electrical service. A manual override switch can force charging on or off.

Source: <https://www.home-assistant.io/changelogs/>

### Overkiz towel dryer timing controls
Version boundary: Added in 2026.8.0

The Atlantic electrical towel dryer exposes number entities for boost and drying duration through Overkiz.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### PlayStation Network activity and notifications
Version boundary: Added in 2025.8

PlayStation Network exposes sensors for your and your friends’ online status, current game, and last online time. It also adds a PS Plus subscription binary sensor, a notification platform, and PS Vita support.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### PoolDose meters and dosing controls
Version boundary: Added in 2026.1

PoolDose exposes water meter sensors, number entities for dosing targets, and select entities for the pool's operating mode.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Portainer Docker events
Version boundary: Added in 2026.9

Use the Docker event entity to react to container lifecycle changes as they happen, without waiting for the next polling update.

Source: <https://www.home-assistant.io/changelogs/>

### Portainer Docker stacks and image pruning action
Version boundary: Added in 2026.3

Docker stacks get status and container count sensors and start/stop switches. The `portainer.prune_images` action removes unused images.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Qube domestic hot water controls
Version boundary: Added in 2026.6

Qube heat pumps expose a water heater entity with a boost mode that can use surplus energy. Separate switches control summer mode, the anti-legionella cycle, the heating curve, and heating demand.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Reolink camera controls and floodlights
Version boundary: Added in 2025.7

Reolink adds IR brightness control, baby cry sensitivity adjustment, and privacy mask switches. Both PoE and Wi-Fi floodlights now have full support with multiple command ID pushes.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Reolink doorbell and chime controls
Version boundary: Added in 2025.9

Reolink exposes speak volume and doorbell volume controls and a number entity for the chime silent time.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Reolink Home Hub Pro playback
Version boundary: Changed in 2025.4.3

Playback now works with the Reolink Home Hub Pro.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Reolink playback through NVRs and hubs
Version boundary: Changed in 2026.11.2

The Reolink integration restores playback for NVRs and hubs.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Reolink PTZ controls and patrol state
Version boundary: Changed in 2026.3

Reolink adds five PTZ buttons for diagonal movement and continuous rotation. The PTZ patrol switch now reports patrol status in real time.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Reolink recording controls
Version boundary: Added in 2025.8

Reolink exposes post-recording time controls and pre-recording entities.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Restart button for sleeping Shelly devices
Version boundary: Changed in 2025.12.1

Home Assistant no longer creates a restart button for sleeping Shelly generation 2 and newer devices.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Ring doorbell event type
Version boundary: Changed in 2026.5

Update Ring automations that match `ding` to use the standard `ring` event type. The Labs preview's **Doorbell rang** trigger works with doorbell event entities that use this standard.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Roborock dryer and routine controls
Version boundary: Added in 2025.4

The Roborock integration exposes dryer controls and button entities that start routines.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Roborock Q10 controls and map
Version boundary: Added in 2026.8.0

The Roborock integration exposes a do-not-disturb switch, a map image, and a volume control for Q10 vacuums.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Roborock V1 dock controls
Version boundary: Changed in 2026.9

Dock controls such as starting mop washing, drying, or emptying are now available for V1 vacuums.

Source: <https://www.home-assistant.io/changelogs/>

### Roborock Zeo laundry controls
Version boundary: Added in 2026.3

The Roborock integration supports Zeo washers and dryers with program selection, temperature controls, drying modes, and detergent status sensors.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Russound RIO media playback
Version boundary: Added in 2025.8

You can use the Play media action with Russound RIO media players.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Russound RIO zone control
Version boundary: Added in 2025.7

Russound RIO supports sub-devices and exposes number and switch entities for zone control.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Samsung ExLink serial control
Version boundary: Added in 2026.9

Control a Samsung TV with an ExLink RS-232 port even if it lacks a network connection. Connect through a serial cable, a USB-to-serial adapter, or an ESPHome serial proxy.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Saunum session action
Version boundary: Added in 2026.3

Use `saunum.start_session` to start a sauna session with a specified duration, target temperature, and fan duration in one action.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Schlage access code actions
Version boundary: Added in 2026.4

Schlage exposes actions to add, delete, and retrieve door lock access codes.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Sensibo full-state action
Version boundary: Changed in 2026.10.3

The Sensibo `full_state` action no longer modifies the integration's shared coordinator data.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### Shelly device commands
Version boundary: Added in 2026.12

Use `shelly.command` to send a command directly to a Shelly device for a feature without an entity.

Source: <https://www.home-assistant.io/changelogs/>

### Shelly presence, virtual buttons, and flood sensors
Version boundary: Added in 2025.10

Shelly supports presence and presence zone components and virtual buttons. The Shelly Flood Gen4 exposes a sensor for an unplugged cable.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Shelly script event entities
Version boundary: Added in 2025.3

The Shelly integration can expose script events as entities for use in automations.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Sleep as Android automation events
Version boundary: Added in 2025.9

Connect the Sleep as Android app to trigger Home Assistant automations from alarm-clock or sleep-cycle events.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### SmartThings audio notifications
Version boundary: Added in 2026.2

The SmartThings integration supports audio notifications.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### SmartThings button events
Version boundary: Changed in 2025.3.1

Automations can again react to SmartThings button events.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SmartThings dishwasher actions
Version boundary: Added in 2026.4

SmartThings dishwashers gain actions to start, pause, resume, cancel, and drain.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### SmartThings dishwasher options
Version boundary: Added in 2026.3

SmartThings exposes switch and select entities for Samsung dishwasher options such as sanitize, heated dry, and speed booster.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### SmartThings oven setpoint units
Version boundary: Changed in 2025.3.4

The oven setpoint gained a unit of measurement in 2025.3.3 and follows the SmartThings temperature unit starting in 2025.3.4.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SmartThings refrigerator setpoint availability
Version boundary: Changed in 2026.3.3

SmartThings creates a refrigerator setpoint entity only when a setpoint range is available.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### SmartThings Samsung refrigerator controls
Version boundary: Added in 2025.7

SmartThings can control ice bites and exposes water filter replacement and usage sensors for Samsung refrigerators.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### SmartThings vacuum controls
Version boundary: Added in 2026.4

SmartThings robot vacuums expose fan speed, driving and cleaning modes, water spray, sound detection and sensitivity, dust-bag status, a HEPA filter reset button, and a time entity for Do Not Disturb schedules. The integration also supports stick cleaners.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Sonos music library album playback
Version boundary: Added in 2026.8.3

Open a Sonos music library album to access its play button.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Sonos TV autoplay controls
Version boundary: Added in 2026.5

Sonos home theater speakers expose separate **TV Autoplay** and **Ungroup on Autoplay** switches.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### SwitchBot AI Art Frame image uploads
Version boundary: Added in 2026.7

Use the SwitchBot Cloud integration to upload images to the SwitchBot AI Art Frame.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### SwitchBot Bot cloud webhook
Version boundary: Added in 2026.4.2

The SwitchBot Cloud integration enables webhook support for SwitchBot Bot devices.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### SwitchBot Cloud climate controls
Version boundary: Added in 2025.10

SwitchBot Cloud supports turning off air conditioners, adds a humidifier platform, and supports the Climate Panel.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### SwitchBot evaporative humidifiers
Version boundary: Added in 2025.7

The SwitchBot integration supports evaporative humidifiers.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### SwitchBot garage door openers
Version boundary: Added in 2025.11

The SwitchBot integration supports garage door openers.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### SwitchBot Keypad Vision events and sensors
Version boundary: Added in 2026.4

SwitchBot Keypad Vision exposes doorbell events, tamper alarms, and charging sensors.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### SwitchBot Remote support
Version boundary: Added in 2025.3

The SwitchBot integration now supports the SwitchBot Remote.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### SwitchBot smart radiator thermostat
Version boundary: Added in 2025.12

Both the SwitchBot and SwitchBot Cloud integrations support the SwitchBot smart radiator thermostat.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### SwitchBot vacuums and locks
Version boundary: Added in 2025.6

The SwitchBot integration supports robot vacuums, including the K10 Plus, and the Lock Ultra and Lock Lite.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### System Bridge desktop notifications
Version boundary: Added in 2026.6

System Bridge exposes a notify entity that can send desktop notifications from automations.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Telegram Bot event entities
Version boundary: Added in 2025.11

Telegram Bot exposes event entities you can use in automations, for example to react to an incoming message.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Telegram Bot webhook secrets
Version boundary: Changed in 2025.7.4

The Telegram Bot integration handles multiple webhook secrets.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Teslemetry tariff calendar
Version boundary: Added in 2026.4

Teslemetry exposes an energy price calendar with both buy and sell tariff schedules, including time-of-use periods.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Tonewinner serial control
Version boundary: Added in 2026.9

Control Tonewinner AV processors, receivers, and amplifiers over RS-232 through a USB-to-serial adapter or an ESPHome serial proxy.

Source: <https://www.home-assistant.io/changelogs/>

### Tractive switches in energy-saving zones
Version boundary: Changed in 2025.9.2

Tractive switch entities are marked unavailable when the tracker is in an energy-saving zone.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Transmission torrent events
Version boundary: Added in 2026.5

Transmission exposes a torrent event entity that automations can use to react to events such as download completion.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### TRMNL display sleep schedules
Version boundary: Added in 2026.4

The TRMNL integration can manage e-paper display sleep schedules and monitor battery levels.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Tuya litter box controls and doorbell events
Version boundary: Added in 2025.12

Tuya cat litter boxes expose switches, buttons, lights, and sensors. The integration also supports doorbell events for use in automations.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### UniFi device LED control
Version boundary: Added in 2025.11

The UniFi integration can control LEDs on supported network devices.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### UniFi Protect detection switches with recording disabled
Version boundary: Changed in 2026.9

Smart detection switches such as person and vehicle detection and audio alarm toggles stay available while recording is disabled. Their entity IDs and toggle behavior are preserved.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### UniFi switch port control
Version boundary: Added in 2025.9

The UniFi integration can enable or disable individual switch ports.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Unsupported Roborock actions
Version boundary: Changed in 2026.4.2

Roborock actions raise `ServiceNotSupported` for newer devices that do not yet support the requested operation.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### VegeHub actuator switches
Version boundary: Added in 2025.11

The VegeHub integration exposes switches for controlling actuators.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### VegeHub irrigation control
Version boundary: Added in 2025.7

The VegeHub integration reads sensors and controls irrigation relays on the Vegetronix VegeHub.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Vistapool filtration schedule
Version boundary: Added in 2026.9

Use the time entities for the three filtration intervals to set the pool pump’s schedule from Home Assistant.

Source: <https://www.home-assistant.io/changelogs/>

### Volvo location and control buttons
Version boundary: Added in 2025.11

The Volvo integration can show the car’s location and exposes buttons for controlling the car.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Whirlpool oven controls
Version boundary: Added in 2026.8.0

The Whirlpool integration exposes an oven light, a select entity for cook mode, and a number entity for the target temperature.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### WiiM multi-room groups
Version boundary: Added in 2026.8

The WiiM integration supports multi-room grouping and synchronizes metadata.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

## Browse, search, and play media

### Media browser search
Version boundary: Added in 2026.8

Integrations that supply media can offer search inside the media browser. Immich can search photos by their contents, and Overseerr can search for and request movies and shows.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Media browser search across player libraries
Version boundary: Changed in 2026.9

Media browser search also searches players with their own libraries, including Music Assistant, Sonos, Squeezebox, and Jellyfin.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Media player search action
Version boundary: Added in 2025.5

Use `media_player.search_media` to search from an automation or script on a media player that supports search.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Music Assistant action responses
Version boundary: Added in 2025.1

Music Assistant integration actions can return response data for use in automations and scripts.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Russound RIO presets in the media browser
Version boundary: Added in 2025.9

Browse a Russound RIO device’s saved presets in the Home Assistant media browser.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

## Diagnose polling, connectivity, and device behavior

### Foscam RTSP URL encoding
Version boundary: Changed in 2025.11.2

The Foscam integration URL-encodes the RTSP URL.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Fuelprices.dk missing prices and outages
Version boundary: Changed in 2026.12

When a station response omits a price, the sensor becomes `unknown`. Include that state in missing-price checks. Temporary polling failures now log at `info` without firing `system_log_event`. To detect an outage, trigger when a Fuelprices.dk price sensor becomes `unavailable`.

Source: <https://www.home-assistant.io/changelogs/>

### GeoNet NZ polling
Version boundary: Changed in 2026.12

GeoNet NZ Quakes and GeoNet NZ Volcano always poll every five minutes. Both ignore a custom scan interval in YAML.

Source: <https://www.home-assistant.io/changelogs/>

### HERE Travel Time polling
Version boundary: Changed in 2025.10

HERE Travel Time automatically polls every 30 minutes, up from 5 minutes. The HERE Base Plan includes 5,000 free requests per month, enough for one route at the new polling interval.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Home Connect event listening after token refresh errors
Version boundary: Changed in 2026.10.3

A token refresh error no longer stops the Home Connect event listener.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### Hot Spring polling interval
Version boundary: Changed in 2026.9.3

Home Assistant now polls Hot Spring devices every 60 seconds.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.3>

### Husqvarna Automower blade timer and error events
Version boundary: Added in 2025.9

The Husqvarna Automower integration can reset cutting blade usage time and exposes an event entity for mower errors.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Immich API keys in error logs
Version boundary: Changed in 2026.6.4

Immich error logging now avoids exposing the API key.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### La Marzocco WebSocket reconnection
Version boundary: Changed in 2025.11.3

This patch fixes WebSocket reconnection in the La Marzocco integration.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### LG Netcast duplicate channel names
Version boundary: Changed in 2026.6.3

LG Netcast disambiguates channels with duplicate names in the media player's source list.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Missing FRITZ!SmartHome power meter values
Version boundary: Changed in 2026.10.1

The integration no longer reports zero for missing power meter values.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Missing stations in WeatherFlow Cloud updates
Version boundary: Changed in 2026.11.1

WeatherFlow Cloud avoids leaving a station's entities stuck when the station disappears from the API payload.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### Ness Alarm polling interval
Version boundary: Changed in 2026.3.1

Ness Alarm polls the panel every five seconds.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Offline SimpliSafe sensors
Version boundary: Changed in 2026.11.1

Home Assistant marks SimpliSafe sensors unavailable when SimpliSafe reports them offline.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.1>

### OpenDisplay Flex diagnostic sensors
Version boundary: Added in 2026.5

OpenDisplay Flex exposes chip temperature from passive Bluetooth LE advertisements. Battery- and solar-powered devices also expose battery percentage and voltage.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Polling manually configured Sonos hosts
Version boundary: Changed in 2026.11.3

Sonos keeps polling the other manually configured hosts when one host fails to resolve.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Reolink encoding, sirens, and light control
Version boundary: Added in 2025.10

Reolink adds a select entity for camera encoding, support for the Home Hub siren, and color-temperature control for light entities.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### REST sensor response encoding
Version boundary: Changed in 2025.7.2

REST sensors honor the response charset declared in the HTTP `Content-Type` header.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### RESTful Command header values in logs
Version boundary: Changed in 2026.11.3

RESTful Command omits header values from its log output.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Restore original entity IDs
Version boundary: Added in 2025.6

Use the reset icon next to **Entity ID** in an entity's configuration to restore its original ID. To reset every entity ID on a device, choose **Recreate entity IDs** from the device page's three-dot menu.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Satel Integra startup states
Version boundary: Changed in 2026.3

Binary sensors and switches initially report `unknown` until the alarm panel reports their states. This can be visible on larger installations or slower connections.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Shelly RPC update progress after reconnect
Version boundary: Changed in 2026.11.3

Home Assistant clears Shelly RPC firmware update progress when the device reconnects.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Signal Messenger startup with an unavailable REST API
Version boundary: Changed in 2026.10.1

The Signal Messenger notification integration can load when its REST API is down at startup.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### SmartThings integration diagnostics
Version boundary: Added in 2025.3.1

SmartThings supports downloading diagnostics for the integration entry.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Solar-Log password in diagnostics
Version boundary: Changed in 2026.11.2

Solar-Log redacts its password in diagnostics.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Stale Aquacell sensor readings
Version boundary: Changed in 2026.10.2

Aquacell sensors become `unavailable` when their data is stale.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Teslemetry cover states with missing data
Version boundary: Changed in 2026.7.2

Teslemetry covers no longer report a false open or closed state when the underlying data is missing.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Tuya duplicate HVAC modes
Version boundary: Changed in 2026.2

Tuya now exposes duplicate HVAC modes as presets. Automations and scripts that use those modes may need to switch from `set_hvac_mode` to `set_preset_mode`.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### UniFi Access duplicate events
Version boundary: Changed in 2026.10.3

The UniFi Access integration no longer emits duplicate access events.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.3>

### UniFi options for unloaded entries
Version boundary: Changed in 2026.11.2

You can open the UniFi options flow for an unloaded integration entry.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### UniFi polling for unavailable v2 endpoints
Version boundary: Changed in 2026.11.3

UniFi disables polling for v2 endpoints that are unavailable.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.3>

### Unrecognized Husqvarna Automower errors
Version boundary: Changed in 2026.10.1

The Husqvarna Automower error sensor reports `unknown` when the error is unknown.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>
