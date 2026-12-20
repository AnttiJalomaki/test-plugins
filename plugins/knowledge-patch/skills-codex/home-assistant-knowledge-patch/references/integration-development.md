# Custom Integration and Frontend Development

## Add-on WebSocket ping and pong payloads

(2025.9-update-2)

Starting in 2025.9.1, the add-on WebSocket proxy forwards the data carried in ping and pong frames. [WebSocket proxy fix](https://github.com/home-assistant/core/pull/151654)

## App build migration

(2026.5)

App maintainers should migrate their builds to Docker BuildKit. [BuildKit migration](https://developers.home-assistant.io/blog/2026/04/02/builder-migration)

## Authorization server URLs

(2025.9-update-2)

Home Assistant’s authorization server prefers absolute URLs starting in 2025.9.4. Clients should accept absolute URLs from the server. [Authorization server URL change](https://github.com/home-assistant/core/pull/152313)

## Backup agent API

(2025.3)

If your custom integration implements a backup agent, check it against the updated `BackupAgent` API. [Backup agent API changes](https://developers.home-assistant.io/blog/2025/03/04/backup-agent-api-changes)

## Brand images in custom integrations

(2026.3)

Custom integrations can package their own brand images. [Brands proxy API](https://developers.home-assistant.io/blog/2026/02/24/brands-proxy-api)

## BrowseMediaSource domain

(2026.6)

Supply `domain` when constructing a `BrowseMediaSource` in a custom integration. [Media source API change](https://developers.home-assistant.io/blog/2026/05/20/browse-media-source-root-class)

## CalculatedState field removal

(2025.12)

Remove accesses to `CalculatedState.capability_attributes` in custom integrations. [CalculatedState change](https://developers.home-assistant.io/blog/2025/11/10/calculated-state-capability-attributes-removed)

## Config entries, flows, and subentries

(2025.3)

Custom integrations can use config subentries. Check existing integrations for changes to config-entry state transitions and new checks on config flow unique IDs. [Config subentries](https://developers.home-assistant.io/blog/2025/02/16/config-subentries) · [State transitions](https://developers.home-assistant.io/blog/2025/02/19/new-config-entry-states) · [Unique ID checks](https://developers.home-assistant.io/blog/2025/03/01/config-flow-unique-id/)

(2025.4)

Review custom integrations that implement `ConfigSubentryFlow` against the API changes in this release. [ConfigSubentryFlow changes](https://developers.home-assistant.io/blog/2025/03/24/config-subentry-flow-changes)

(2025.8)

Update custom integrations that rely on a `result` field on the base `FlowResult` TypedDict. The field has been removed from that type. [FlowResult type change](https://developers.home-assistant.io/blog/2025/07/31/result-removed-from-flowresult/)

(2026.1-update-2)

Home Assistant 2026.1.3 migrates stored config entry unique IDs to strings. Compare migrated `unique_id` values as strings in custom integrations. [Config entry migration](https://github.com/home-assistant/core/pull/161370)

(2026.6)

Using a config-entry listener together with config-flow reloading methods is deprecated. [Config flow listener deprecation](https://developers.home-assistant.io/blog/2026/05/07/config-entry-listener-together-with-reloading-methods)

## Custom integration deprecations

(2026.5)

The legacy Device Tracker platform API is deprecated. Update custom integrations that assign entity IDs whose domain prefix differs from the entity's actual domain, since those IDs are also deprecated. [Device Tracker API](https://developers.home-assistant.io/blog/2026/04/20/legacy-device-tracker-deprecation) · [Entity ID domains](https://developers.home-assistant.io/blog/2026/04/07/entity-id-mismatched-domain-deprecated)

## Custom integration device areas

(2025.9)

`DeviceEntry.suggested_area` is deprecated and scheduled for removal. Update custom integrations that read this attribute. [Device registry deprecation](https://developers.home-assistant.io/blog/2025/08/01/suggested-area-removed-from-deviceentry/)

## Custom theme, card, and panel compatibility

(2025.5)

Migrate custom themes and cards off the removed Polymer `--paper-*` tokens. For example, replace `--paper-item-icon-color` with `--state-icon-color`, `--paper-font-title_-_font-size` with `--ha-font-size-xl`, and `--code-font-family` with `--ha-font-family-code`. The release notes list the full mappings and removed tokens. [Theme token migration](https://www.home-assistant.io/blog/2025/05/07/release-20255/#backward-incompatible-changes)

(2026.8)

Starting in 2026.8.2, set `handle_safe_area: false` on a custom panel if the panel handles safe-area insets itself. [Custom panel option](https://github.com/home-assistant/core/pull/178598)

```yaml
panel_custom:
  - name: my-panel
    url_path: my-panel
    module_url: /local/my-panel.js
    handle_safe_area: false
```

## Device identification button category

(2025.12)

Device identification buttons are now classified as diagnostic entities. [Identification button category](https://developers.home-assistant.io/blog/2025/11/21/identify-buttons-diagnostic-category)

## Device tracker location accuracy type

(2025.5)

Custom integrations that set location accuracy on `TrackerEntity` should check the changed attribute type. [Device tracker API change](https://developers.home-assistant.io/blog/2025/04/24/device-tracker-accuracy)

## Discovery model imports

(2025.2)

The DHCP, SSDP, USB, and Zeroconf `ServiceInfo` models moved. Update imports in custom integrations that use these discovery types. [ServiceInfo migration](https://developers.home-assistant.io/blog/2025/01/15/service-info)

## Docker manifest discovery in hassfest

(2026.8-2)

Starting in 2026.8.2, hassfest discovers Docker `manifest.json` files only in documented locations. Move manifests from custom locations if hassfest needs to discover them. [Manifest discovery change](https://github.com/home-assistant/core/pull/178265)

## Frozen unit systems

(2025.4)

`UnitSystem` is now a frozen dataclass. Custom integrations that need different values must create a new unit system instead of assigning to fields. [UnitSystem change](https://developers.home-assistant.io/blog/2025/03/25/frozen-unit-system)

## Icon translation ranges

(2025.6)

Custom integrations can use ranges in icon translations to select icons by value. [Range-based icons](https://developers.home-assistant.io/blog/2025/05/22/range-based-icons/)

## Integration development hooks

(2026.2)

The project switched its Git hook runner from `pre-commit` to `prek`. [Hook runner migration](https://developers.home-assistant.io/blog/2026/01/13/replace-pre-commit-with-prek/)

## Labs listener deprecation

(2026.3)

The Labs `async_listen` helper is deprecated. Update custom integrations that register Labs listeners using the helper. [Labs migration](https://developers.home-assistant.io/blog/2026/02/16/labs-async-listen-deprecation)

## Loopback OAuth redirect ports

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, OAuth clients can use a dynamically assigned port with a registered loopback redirect URI. [Loopback redirect handling](https://github.com/home-assistant/core/pull/185544)

## MQTT subscription status callback

(2025.12)

Custom integrations can use a status callback to track MQTT subscription status. [MQTT subscription status](https://developers.home-assistant.io/blog/2025/11/23/mqtt-subscribe-wait)

## OAuth 2.0 token request errors

(2026.3-update-2)

Review exception handling around OAuth 2.0 token requests when updating a custom integration for 2026.3. The helper's error handling changed, and the 2026.3.2 changes to August and Yale show how integrations adapted their handlers. [OAuth helper changes](https://developers.home-assistant.io/blog/2026/02/19/oauth-token-request-error-handling) · [August migration](https://github.com/home-assistant/core/pull/165397) · [Yale setup](https://github.com/home-assistant/core/pull/165430)

## Sensor display precision defaults

(2025.6)

Sensor device classes now provide a default display precision for sensors that use the class. [Default display precision](https://developers.home-assistant.io/blog/2025/05/26/sensor-default-display-precision/)

## Services, action translations, and registration

(2025.10)

Passing `hass` to service helpers is deprecated. [Service helper deprecation](https://developers.home-assistant.io/blog/2025/09/22/deprecate-hass-argument-service-helpers)

(2025.10)

Custom integrations can use the updated registration API for platform entity services. [Entity service registration](https://developers.home-assistant.io/blog/2025/09/25/entity-services-api-changes/)

(2025.11)

WebSocket `get_services` and REST `/api/services` no longer return service translations. [Service API change](https://developers.home-assistant.io/blog/2025/10/24/service-web-api-changes)

(2025.12)

Service action translations can now use placeholders in descriptions. [Action translation placeholders](https://developers.home-assistant.io/blog/2025/11/27/service-translation-placeholders/)

## Store serialization

(2025.12)

Custom integrations must opt in to serializing `Store` data in a worker thread. [Store serialization](https://developers.home-assistant.io/blog/2025/11/25/storage-helper-opt-in-serialize-in-executor)

## Temperature interval conversion deprecation

(2025.11)

`TemperatureConverter.convert_interval` is deprecated. [Temperature interval conversion](https://developers.home-assistant.io/blog/2025/11/04/convert-interval-deprecation/)

## Trigger initialization flag deprecation

(2026.7)

The `home_assistant_start` flag on `async_initialize_triggers` is deprecated for custom integrations. [Trigger initialization deprecation](https://developers.home-assistant.io/blog/2026/06/30/async-initialize-triggers-home-assistant-start-deprecated)

## Update coordinator refreshes and retries

(2025.11)

The update coordinator now supports retriggering a refresh. [Coordinator retriggering](https://developers.home-assistant.io/blog/2025/10/05/coordinator-retrigger)

(2025.12)

A custom integration can specify a retry delay for a failed Data Update Coordinator refresh. [Coordinator Retry After](https://developers.home-assistant.io/blog/2025/11/17/retry-after-update-failed)

## Webhook helper reconfiguration

(2026.3)

Custom integrations that use the webhook helper can now support reconfiguration. [Webhook helper changes](https://developers.home-assistant.io/blog/2026/02/18/reconfiguration-support-for-webhook-helper)

## Zeroconf discovery field removal

(2026.7)

Third-party discovery clients must tolerate the absence of `requires_api_password` in the `_home-assistant._tcp` mDNS announcement. [Zeroconf announcement](https://github.com/home-assistant/core/pull/173090)
