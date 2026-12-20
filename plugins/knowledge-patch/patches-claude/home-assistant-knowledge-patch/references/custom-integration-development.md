# Custom Integration Development

- [Implement configuration flows and selectors](#implement-configuration-flows-and-selectors)
- [Implement entities, actions, and frontend extensions](#implement-entities-actions-and-frontend-extensions)
- [Use runtime and storage APIs](#use-runtime-and-storage-apis)

## Implement configuration flows and selectors

### Integration entry selectors
Version boundary: Changed in 2025.2.2

The config entry selectors for Habitica, Nord Pool, and Transmission now list only entries for the respective integration.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Device selector model ID filter
Version boundary: Added in 2025.4

Blueprint device selectors can filter devices by model ID.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Integration sub-entries
Version boundary: Added in 2025.7

Add a sub-entry on the integration page to reuse its parent configuration entry's credentials, and use that page to see the devices and services belonging to each entry or sub-entry. Anthropic, Google Generative AI, MQTT, Ollama, OpenAI Conversation, and Telegram Bot support sub-entries, including separate AI agents and MQTT devices configured through the UI.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Object selector fields and multiple selections
Version boundary: Added in 2025.7

Object selectors in blueprints and integrations can define fields and allow multiple selections.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Discovery events for immediate setup
Version boundary: Changed in 2025.11.2

A discovery flow skips the discovery event when it creates a configuration entry immediately.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Device identification button category
Version boundary: Changed in 2025.12

Device identification buttons are now classified as diagnostic.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Choose selector
Version boundary: Added in 2026.1

Integration developers can use the choose selector to let users pick among different input types in the UI.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Config entry unique IDs
Version boundary: Changed in 2026.1.3

Config entries are migrated to string unique IDs.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### BrowseMediaSource domain
Version boundary: Changed in 2026.6

Custom integration code that constructs a `BrowseMediaSource` must supply its domain.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Conditional configuration fields and blueprint inputs
Version boundary: Added in 2026.11

An integration form field can depend on another field's value. While hidden, it is optional and its value is not saved. Blueprint inputs and whole input groups can also depend on earlier answers.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Implement entities, actions, and frontend extensions

### Milliwatts for power number entities
Version boundary: Changed in 2025.3.3

Power number entities accept `mW` as a unit of measurement.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Frozen UnitSystem
Version boundary: Changed in 2025.4

The `UnitSystem` dataclass is now frozen, so custom integrations cannot assign to its fields in place.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Sensor device class and units
Version boundary: Added in 2025.6

Sensors have a reactive energy device class with corresponding units. Energy distance accepts `Wh/km`, concentration accepts `mg/m³`, and gas volume accepts liters.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Range-based icon translations
Version boundary: Added in 2025.6

Custom integrations can use ranges in their icon translations.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Default sensor display precision
Version boundary: Added in 2025.6

Sensor device classes now provide a default display precision.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Initial entity IDs
Version boundary: Changed in 2025.7.2

An entity's `object_id` is used as the basis for its `entity_id` when the entity is first added.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Absolute humidity device class
Version boundary: Added in 2025.8

Absolute humidity is available as a device class for sensor and number entities.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Cubic meters per minute
Version boundary: Added in 2025.9

Home Assistant supports `m³/min` as a volume flow rate unit.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Additional volume, speed, and pressure units
Version boundary: Added in 2025.10

Supported units now include `MCF` for volume (1,000 cubic feet), `m/min` for speed sensors, and `inH₂O` for pressure.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Climate state reproduction with an unset temperature
Version boundary: Changed in 2025.11.2

Home Assistant can reproduce a climate entity’s state when its target temperature is `None`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Service action description placeholders
Version boundary: Added in 2025.12

Custom integrations can use placeholders in translations of service action descriptions.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Gallons per day for volume flow rate
Version boundary: Added in 2026.1

Volume flow rate sensors can use gallons per day.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Blueprint WebSocket permissions
Version boundary: Changed in 2026.1.2

Blueprint WebSocket commands now require administrator permissions.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Parts per billion for sulfur dioxide
Version boundary: Added in 2026.2

Sulfur dioxide sensors and number entities can use `ppb` as their unit of measurement.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Brand images in custom integrations
Version boundary: Added in 2026.3

Custom integrations can ship their own brand images.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Area selector ordering
Version boundary: Added in 2026.3.2

The area selector supports reordering selected areas.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Custom dashboard strategy registration
Version boundary: Added in 2026.5

Register a custom dashboard strategy from a custom integration or a frontend module to generate a dashboard dynamically.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Frequency and current sensor units
Version boundary: Added in 2026.5

Frequency sensors support units from `mHz` through `GHz` with automatic conversion, and electric current sensors support `µA`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Projector media player device class
Version boundary: Added in 2026.7

Media players can use the `projector` device class, which is also surfaced through Google Assistant, HomeKit, and SmartThings.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Radon device class
Version boundary: Added in 2026.8

Sensor and number entities can now use the radon device class.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Custom panel safe area
Version boundary: Added in 2026.8.2

Set `handle_safe_area: false` on a `panel_custom` panel to opt out of automatic safe-area handling.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### hassfest Docker manifest discovery
Version boundary: Changed in 2026.8.2

hassfest limits Docker `manifest.json` discovery to documented locations.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### aiohttp client header limits
Version boundary: Changed in 2026.10.4

The aiohttp client header limits in Home Assistant increase to 64 KiB.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.4>

## Use runtime and storage APIs

### MQTT subscription status callback
Version boundary: Added in 2025.12

Custom integrations can supply a status callback for an MQTT subscription.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Data Update Coordinator retry delays
Version boundary: Added in 2025.12

Custom integrations can use Retry After with the Data Update Coordinator to defer a retry.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Store serialization in a worker thread
Version boundary: Changed in 2025.12

Serializing `Store` data in a worker thread now requires opting in.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>
