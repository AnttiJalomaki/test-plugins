# Custom Integration and Frontend Development

- [Configuration flows, selectors, and discovery](#configuration-flows-selectors-and-discovery)
- [Entity, action, and storage APIs](#entity-action-and-storage-apis)
- [Custom frontend and dashboard development](#custom-frontend-and-dashboard-development)

[Deprecations](breaking-changes.md#deprecations)

## Configuration flows, selectors, and discovery

### Integration entry selectors
Version boundary: Changed in 2025.2.2

The config entry selectors for Habitica, Nord Pool, and Transmission now list only entries for the respective integration.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Integration sub-entries
Version boundary: Added in 2025.7

Add a sub-entry on the integration page to reuse its parent configuration entry's credentials, and use that page to see the devices and services belonging to each entry or sub-entry. Anthropic, Google Generative AI, MQTT, Ollama, OpenAI Conversation, and Telegram Bot support sub-entries, including separate AI agents and MQTT devices configured through the UI.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Object selector fields and multiple selections
Version boundary: Added in 2025.7

Object selectors in blueprints and integrations can define fields and allow multiple selections.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Initial entity IDs
Version boundary: Changed in 2025.7.2

An entity's `object_id` is used as the basis for its `entity_id` when the entity is first added.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Update coordinator retriggering
Version boundary: Changed in 2025.11

A custom integration can now retrigger an update through its update coordinator.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Discovery events for immediate setup
Version boundary: Changed in 2025.11.2

A discovery flow skips the discovery event when it creates a configuration entry immediately.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Data Update Coordinator retry delays
Version boundary: Added in 2025.12

Custom integrations can use Retry After with the Data Update Coordinator to defer a retry.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Choose selector
Version boundary: Added in 2026.1

Integration developers can use the choose selector to let users pick among different input types in the UI.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Config entry unique IDs
Version boundary: Changed in 2026.1.3

Config entries are migrated to string unique IDs.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Brand images in custom integrations
Version boundary: Added in 2026.3

Custom integrations can ship their own brand images.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Area selector ordering
Version boundary: Added in 2026.3.2

The area selector supports reordering selected areas.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### hassfest Docker manifest discovery
Version boundary: Changed in 2026.8.2

hassfest limits Docker `manifest.json` discovery to documented locations.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Configuration values in schema logs
Version boundary: Changed in 2026.11.2

`empty_config_schema` omits configuration values from its log output.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

## Entity, action, and storage APIs

### Frozen UnitSystem
Version boundary: Changed in 2025.4

The `UnitSystem` dataclass is now frozen, so custom integrations cannot assign to its fields in place.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Range-based icon translations
Version boundary: Added in 2025.6

Custom integrations can use ranges in their icon translations.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### MQTT subscription status callback
Version boundary: Added in 2025.12

Custom integrations can supply a status callback for an MQTT subscription.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Device identification button category
Version boundary: Changed in 2025.12

Device identification buttons are now classified as diagnostic.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Service action description placeholders
Version boundary: Added in 2025.12

Custom integrations can use placeholders in translations of service action descriptions.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### ESPHome action responses
Version boundary: Added in 2026.1

Home Assistant can receive structured JSON from ESPHome device actions using API action responses, introduced in ESPHome 2025.12. Automations can use the returned data to query device information or read sensor values on demand.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### aiohttp client header limits
Version boundary: Changed in 2026.10.4

The aiohttp client header limits in Home Assistant increase to 64 KiB.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.4>

## Custom frontend and dashboard development

### Custom dashboard strategy registration
Version boundary: Added in 2026.5

Register a custom dashboard strategy from a custom integration or a frontend module to generate a dashboard dynamically.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Custom panel safe area
Version boundary: Added in 2026.8.2

Set `handle_safe_area: false` on a `panel_custom` panel to opt out of automatic safe-area handling.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>
