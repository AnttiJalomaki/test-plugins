# Automations, Scripts, and Templates

## Active issues in templates

(2025.12)

`issues()` now returns only active issues. Counts and checks based on it exclude fixed issues. [Issue filtering](https://github.com/home-assistant/core/pull/156274)

## Adding automation building blocks

(2025.11)

Use the same add dialog for triggers, conditions, and actions. Open its second tab to insert building blocks such as repeats or branches. [Automation add dialog](https://www.home-assistant.io/blog/2025/11/05/release-202511/#a-brand-new-way-to-add-triggers-conditions-and-actions-in-your-automations)

## Area selector ordering

(2026.3)

Starting in 2026.3.2, area selectors support reordering selected areas. [Area selector change](https://github.com/home-assistant/core/pull/165211)

## Assumed state on groups

(2025.11)

Switch, fan, light, and cover groups report `assumed_state: true` when any member has an assumed state. [Group assumed-state change](https://github.com/home-assistant/core/pull/154163)

## Automation and script metadata

(2025.1)

Set the description, category, labels, and areas from the dialog when creating or renaming an automation or script.

## Automation and script variable scope

(2025.3)

The `wait` variable and variables set through `response_variable` now propagate to enclosing scopes even when the inner sequence contains a `variables` action. Response variables from `parallel` branches also propagate to the enclosing scope, so check for names that your automation or script previously treated as local.

(2025.4)

A nested `variables` action updates an existing variable in its enclosing scope. A name that has yet to be defined is created in the top-level run scope, so rename variables that previously relied on separate scopes. [Variable scope change](https://github.com/home-assistant/core/pull/141114)

```yaml
actions:
  - variables:
      status: pending
  - sequence:
      - variables:
          status: ready
          detail: complete
  - action: persistent_notification.create
    data:
      message: "{{ status }}, {{ detail }}"  # ready, complete
```

## Automation block menus

(2025.10-update-2)

Open a block's ⋮ menu directly in the main automation editor to test a condition or run an action. The settings sidebar can also be resized to fit wider fields. [Block menus](https://www.home-assistant.io/blog/2025/10/01/release-202510/#the-overflow-menu-is-back) · [Sidebar sizing](https://www.home-assistant.io/blog/2025/10/01/release-202510/#the-sidebar-is-resizable)

## Automation editor clipboard and undo

(2025.10)

Select a trigger, condition, or action and press Ctrl+V to paste a copied block directly below it. Use Ctrl+Z and Ctrl+Y to undo or redo edits, with up to 75 undo steps. [Automation editor](https://www.home-assistant.io/blog/2025/10/01/release-202510/#automation-editor)

## Automation editor sidebar

(2025.9)

Select a trigger, condition, or action to edit its settings in the right sidebar while keeping the automation visible. On small screens the editor uses a resizable bottom sheet, and mobile editing now supports drag and drop. [Automation editor](https://www.home-assistant.io/blog/2025/09/03/release-20259/#automation-editor-sidebar)

## Automation step notes

(2026.6)

Use **Notes** in the sidebar for a trigger, condition, action, option, or script field to store an explanation alongside its name. Notes are retained when duplicating, exporting, or sharing the automation as a blueprint. [Automation notes](https://www.home-assistant.io/blog/2026/06/03/release-20266/#add-notes-to-any-step-in-your-automation)

## Automation target picker

(2025.11)

The target picker shows device and area context for entities and counts how many entities an action will affect. Expand a floor, area, or device to inspect the included entities before using it as a target. [Target picker](https://www.home-assistant.io/blog/2025/11/05/release-202511/#a-brand-new-target-picker)

## Bayesian helper setup

(2025.9)

Create Bayesian sensors through the Home Assistant UI. [Bayesian](https://www.home-assistant.io/integrations/bayesian)

## Blueprint device selector model ID

(2025.4)

Filter a blueprint's device selector by model ID when it should only offer a specific device model. [Device selector](https://www.home-assistant.io/docs/blueprint/selectors/#device-selector)

## Blueprint usage counts

(2025.12-update-2)

The Blueprints panel shows how many automations and scripts use each blueprint. [Blueprint usage](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

## Button helper triggers

(2026.9)

Use a button-press trigger with a button helper to start an automation when the helper is pressed. [Button triggers](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

## CalDAV event identifiers

(2026.5-update-2)

Starting in 2026.5.3, CalDAV populates `uid` and, for recurring instances, `recurrence_id` on calendar events. [CalDAV event identifiers](https://github.com/home-assistant/core/pull/170910)

## Calendar groups

(2026-11-home-assistant-documentation)

Create a calendar group in the Group integration to expose all member calendars’ events through one entity. [Group integration](https://www.home-assistant.io/integrations/group/)

## Choose selector

(2026.1)

Use the choose selector in an integration to let users pick among different input types. [Choose selector](https://www.home-assistant.io/blog/2026/01/07/release-20261/#other-noteworthy-changes)

## Clearing the IMAP event template

(2026-09-home-assistant-core-release-notes)

Starting in 2026.9.3, clearing the IMAP integration's custom-data event template resets the option and stops applying the saved template. [IMAP template reset](https://github.com/home-assistant/core/pull/182377)

## Conditional setup and blueprint inputs

(2026-11-home-assistant-documentation)

Integration forms and blueprints can conditionally show a field based on an earlier answer, and blueprints can apply the condition to a whole input section. Hidden fields are optional and their values are discarded. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

## Continue on error in the visual editor

(2026.3)

Choose **Continue on error** from an action’s three-dot menu to let later actions run if that action fails. The editor marks each action with the option enabled. [Automation editor](https://www.home-assistant.io/blog/2026/03/04/release-20263/#continue-on-error-in-the-automation-editor)

## Cover movement speed

(2026.9)

Pass the optional `speed` parameter to `cover.open_cover`, `cover.close_cover`, or `cover.set_cover_position` on covers that support variable speed. [Cover actions](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

## Default entity IDs in template YAML

(2025.9)

All entity types using modern `template` YAML now let you set their default entity ID in the configuration. [Template integration](https://www.home-assistant.io/integrations/template/)

## Deprecated device config entry attributes in templates

(2026-10-home-assistant-core-release-notes)

Core 2026.10.1 preserves template access to deprecated device config entry attributes. Existing templates using those attributes continue to work after upgrading to this patch. [Template compatibility](https://github.com/home-assistant/core/pull/185361)

## Device discovery automation triggers

(2025.5)

Device discovery now emits `config_entry_discovered` in place of the `config_entry_discovery` persistent notification. In an existing automation, replace the notification trigger with an event trigger. [Discovery event change](https://github.com/home-assistant/core/pull/141546)

```yaml
triggers:
  - trigger: event
    event_type: config_entry_discovered
```

## Device names in templates

(2025.5)

Use `device_name` to resolve the name of a Home Assistant device in a template. [Template additions](https://www.home-assistant.io/blog/2025/05/07/release-20255/#other-noteworthy-changes)

## Discovery flows that create entries immediately

(2025.11)

Starting in 2025.11.2, a discovery flow that creates a config entry immediately skips the discovery event. Automations listening for `config_entry_discovered` no longer trigger when those flows create the entry. [Discovery event change](https://github.com/home-assistant/core/pull/155753)

## Dynamic target exclusions

(2026-11-home-assistant-documentation)

Use **Exclude target** on a trigger, condition, or action to omit matching entities, devices, areas, floors, or labels. In YAML, `target.exclude` takes the same keys as `target`, and Home Assistant resolves the exclusion each time the step runs. [Target exclusions](https://www.home-assistant.io/docs/automation/targets/#excluding-targets)

```yaml
- action: light.turn_on
  target:
    floor_id: ground_floor
    exclude:
      area_id: kitchen
```

## Editing a running timer

(2026.7)

Change a running timer's duration directly in its dialog. [Timer duration](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

## Empty JSON webhook requests

(2025.12-update-2)

Upgrade to 2025.12.3 if an empty JSON body causes a webhook exception. [Webhook handling](https://github.com/home-assistant/core/pull/158254)

## Entity names in templates

(2026.4)

Use `entity_name` to retrieve an entity's name for display when composing it with device or area names. [Template additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```jinja
{{ entity_name('sensor.kitchen_temperature') }}
```

## Enum values in config entry templates

(2026.6)

Starting in 2026.6.3, `config_entry_attr()` returns an enum's value for enum attributes. [Template return values](https://github.com/home-assistant/core/pull/173554)

## ESPHome action responses

(2026.1)

With ESPHome 2025.12 or later, Home Assistant actions can receive JSON from user-defined ESPHome API actions. Set `response_variable` to use the returned data in subsequent automation steps, as in this call to a configured device action. [ESPHome action responses](https://esphome.io/components/api/#action-responses)

```yaml
actions:
  - action: esphome.garage_read_status
    response_variable: garage_status
```

## Event trigger warnings for composite devices

(2026.8-2)

Starting in 2026.8.3, an event trigger that filters on a composite device logs a warning. [Event trigger warning](https://github.com/home-assistant/core/pull/179490)

## Failed authentication notification triggers

(2025.4)

Integration authentication failures no longer create persistent notifications with `notification_id: config_entry_reconfigure`. Update automations that use this notification as their trigger. [Notification change](https://github.com/home-assistant/core/pull/140932)

## Floor and area aliases in templates

(2025.5)

`floor_id()` and `area_id()` now resolve aliases as well as names, so a template can pass the configured alias to either lookup. [Template additions](https://www.home-assistant.io/blog/2025/05/07/release-20255/#other-noteworthy-changes)

## Full-screen YAML and template editing

(2025.7)

Use the maximize button in the upper-right corner of a code editor to enter or exit full-screen mode. This works throughout the UI, including automation, script, and template editors. [Full-screen editors](https://www.home-assistant.io/blog/2025/07/02/release-20257/#full-screen-code-editors)

## Generic Thermostat cycle timing

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.1, Generic Thermostat rechecks whether to switch when its minimum cycle time or cooldown expires. [Thermostat timing](https://github.com/home-assistant/core/pull/185221)

## Google Calendar event creation

(2025.7)

Replace the removed `google.add_event` action in scripts and automations with `calendar.create_event` and target the relevant calendar entity. [Calendar migration](https://github.com/home-assistant/core/pull/146432)

## Habitica actions

(2025.4-update-2)

Habitica adds and expands actions for managing habits, rewards, and dailies from automations and scripts. [Habitica](https://www.home-assistant.io/integrations/habitica)

## Hex decoding and base64 encoding

(2025.6)

Use `from_hex` to decode hex into bytes. `base64_encode` accepts bytes as well as strings, so `{{ '48656c6c6f' | from_hex | base64_encode }}` returns `SGVsbG8=`. [Template filter changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

## History Stats preview

(2025.8-update-2)

Use the preview in the History Stats options dialog to check the result before saving the configuration. [History Stats](https://www.home-assistant.io/integrations/history_stats)

## History Stats windows that end before now

(2025.5-update-2)

Starting in 2025.5.3, `history_stats` correctly calculates statistics for sliding windows whose end time is before the current time. [History Stats window fix](https://github.com/home-assistant/core/pull/145117)

## Home Assistant update trigger

(2026-11-home-assistant-documentation)

Use the new update trigger to run an automation at the first startup after a Home Assistant update. It supplies both the previous and current versions. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

## Inline YAML linting

(2026.6)

YAML editors in the UI flag syntax errors such as invalid indentation and unclosed quotes on the affected line as you type. [YAML linting](https://www.home-assistant.io/blog/2026/06/03/release-20266/#yaml-linting-inside-the-ui-editors)

## Label targets include configuration and diagnostic entities

(2025.10)

An action targeting a label now also affects configuration and diagnostic entities assigned that label. Review label assignments used by existing automations and scripts so that actions reach only the intended entities. [Label target change](https://github.com/home-assistant/core/pull/149309)

## Legacy template migration and removal

(2025.12)

Legacy template platforms are deprecated. 2025.12.1 corrects migration errors and a missing template key in the repair. 2025.12.2 fixes migration of the legacy `entity_id` field and support for multiple top-level template configuration sections. [2025.12.1 migration fixes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#2025121---december-5) · [2025.12.2 template fixes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#2025122---december-8)

(2026.6)

Move legacy `platform: template` entries to the top-level `template:` integration before upgrading. The removal affects `alarm_control_panel`, `binary_sensor`, `cover`, `fan`, `light`, `lock`, `sensor`, `switch`, `vacuum`, and `weather`. [Migration guide](https://community.home-assistant.io/t/removal-of-legacy-template-entities-in-2026-6/1011847)

## Live condition testing

(2026.6)

Condition icons in the automation editor and dashboard visibility settings show live pass, fail, unevaluated, and configuration-error states. Hover over the indicator to see the result or error details. [Live condition tests](https://www.home-assistant.io/blog/2026/06/03/release-20266/#see-at-a-glance-which-conditions-pass)

(2026.7)

Live condition results now cover conditions nested inside actions, and the dashboard visibility editor shows its condition indicator on mobile. [Live condition testing](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

## Media browsing action

(2025.3)

Call `media_player.browse_media` on a media player that supports browsing and capture the result with `response_variable`.

## Media player search

(2025.5)

Call `media_player.search_media` on a media player that implements search. Custom media-player integrations can implement support for the action. [Media player search API](https://developers.home-assistant.io/blog/2025/04/17/search-media-play/)

## Mobile app notification groups

(2026.5)

The Mobile app integration exposes a notification entity for each device alongside its existing notify actions. Use the Group helper in the UI to combine phones or tablets and send a notification to the group. [Mobile app notification entities](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

## Modern template platforms and trigger-based updates

(2025.4)

Define template lights and switches under the top-level `template:` integration using a `light:` or `switch:` entry. [Template integration](https://www.home-assistant.io/integrations/template)

```yaml
template:
  - switch:
      - name: Desk lamp
        state: "{{ is_state('switch.desk_outlet', 'on') }}"
        turn_on:
          action: switch.turn_on
          target:
            entity_id: switch.desk_outlet
        turn_off:
          action: switch.turn_off
          target:
            entity_id: switch.desk_outlet
```

(2025.5)

A `template:` item with a `triggers:` list can now declare `switch:` or `light:` entities. Their templates update when the configured triggers fire. [Template integration](https://www.home-assistant.io/integrations/template/)

(2025.5)

Define covers under a `cover:` entry in the top-level `template:` integration. [Template integration](https://www.home-assistant.io/integrations/template/)

```yaml
template:
  - cover:
      - name: Garage cover
        state: "{{ states('cover.garage_door') }}"
        open_cover:
          action: cover.open_cover
          target:
            entity_id: cover.garage_door
        close_cover:
          action: cover.close_cover
          target:
            entity_id: cover.garage_door
```

(2025.6)

The top-level `template:` integration now accepts `fan:`, `lock:`, `alarm_control_panel:`, and `vacuum:` entries. Covers now also support trigger-based updates by sharing a template block with `triggers:`. [Template changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: cover.garage_door
    cover:
      - name: Garage door proxy
        state: "{{ states('cover.garage_door') }}"
        open_cover:
          action: cover.open_cover
          target:
            entity_id: cover.garage_door
        close_cover:
          action: cover.close_cover
          target:
            entity_id: cover.garage_door
```

(2025.7)

Compatible template platforms now support variables, icons, and pictures. A `template:` block with `triggers:` can now declare `alarm_control_panel:`, `lock:`, `vacuum:`, and `fan:` entities. [Template platform changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

(2026.6)

The Template integration now supports the `device_tracker` platform as a migration target for automations that use the deprecated `device_tracker.see` action. [Template platform addition](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

(2026.7)

Template lights can now expose and control color in xy coordinates. [Template light color](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

(2026-11-home-assistant-documentation)

Template now supports water heater and media player entities, and template covers can report and set movement speed. Trigger-based template entities can use variables defined on their triggers. [Template integration](https://www.home-assistant.io/integrations/template/)

## Moon phase automations

(2026.8)

Trigger an automation on a particular phase or any phase change, and use the matching conditions to test the current phase. [Moon phase automations](https://www.home-assistant.io/changelogs/#we-cant-stop-adding-triggers-and-conditions)

## Multiple states in a timed state condition

(2026-10-home-assistant-core-release-notes)

Starting in 2026.10.2, a state condition accepts a list in `state` alongside a `for` duration. [State condition change](https://github.com/home-assistant/core/pull/186165)

```yaml
conditions:
  - condition: state
    entity_id: input_select.house_mode
    state:
      - Home
      - Guest
    for:
      minutes: 5
```

## Music Assistant action responses

(2025.1)

Music Assistant actions that return response data can now pass their results to automations and scripts.

## New template functions

(2025.4)

Use `floor_entities('upstairs')` to retrieve a floor's entities. Templates also support `combine` for dictionaries, `flatten` and `shuffle` for lists, `difference`, `intersect`, `symmetric_difference`, and `union` for set operations, `typeof` for type inspection, and `md5`, `sha1`, `sha256`, and `sha512` for hashing. [Templating reference](https://www.home-assistant.io/docs/configuration/templating/)

## Object selector fields and multiple objects

(2025.7)

An object selector in a blueprint or integration can now expose individual fields and allow selection of multiple objects. [Object selector changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

## Paste YAML into the visual editor

(2025.5)

Paste a full automation or a YAML snippet for a trigger, condition, or action directly into the visual editor to convert it to editable UI blocks. [Pasting YAML](https://www.home-assistant.io/blog/2025/05/07/release-20255/#pasting-automations-and-scripts-yaml-directly-into-the-ui)

## Persistent notification update triggers

(2026.9)

Updating an existing notification now emits `update_type: updated`. Match both `added` and `updated` in automations that need to handle creation and edits. [Notification triggers](https://github.com/home-assistant/core/pull/171067)

## Person and tracker zone membership

(2026.6-update-2)

Starting in 2026.6.1, a person entity correctly inherits `in_zones` from its source tracker when that tracker is in the home zone. [Person zone propagation](https://github.com/home-assistant/core/pull/173007)

(2026.7)

A zone's person count and `persons` attribute use each person's `in_zones` list, so one person can count toward multiple overlapping zones. Position-aware trackers now use the smallest containing zone for their state, so review automations that depend on the state or on zone counts. [Zone changes](https://github.com/home-assistant/core/pull/172942) · [Tracker zone selection](https://github.com/home-assistant/core/pull/173106)

(2026.7)

A Person entity sourced from a presence scanner associated with the home zone no longer reports the zone's latitude and longitude. Check `in_zones` directly for membership. [Person coordinates](https://github.com/home-assistant/core/pull/173042)

```jinja
{{ 'home' in (state_attr('person.alex', 'in_zones') or []) }}
```

(2026.7-update-2)

Use 2026.7.1 or later for Proximity to correctly match monitored trackers that expose `in_zones`. [Proximity matching](https://github.com/home-assistant/core/pull/172602)

## Purpose-specific automation setup and key migrations

(2025.12)

Enable the preview in Labs to use domain-specific options such as a trigger when a light turns on or a condition that checks whether climate equipment is heating. The target-first picker shows options by floor, area, and device. An area target can trigger on any light in that area as membership changes, and conditions can target labels. [Purpose-specific triggers and conditions](https://www.home-assistant.io/blog/2025/12/03/release-202512/#purpose-specific-triggers-and-conditions)

(2026.1)

The Labs preview adds triggers for button presses, scene activation, sirens turning on or off, updates becoming available, and locks being locked, unlocked, opened, or jammed. Device trackers can trigger on the first arrival home, last departure, or any arrival or departure. Climate triggers cover HVAC mode, target temperature changes and thresholds, and changes in current temperature or current or target humidity. Humidifier triggers cover on/off, starting to humidify or dry, and humidity changes or thresholds. Light brightness gains change and threshold triggers. [Purpose-specific triggers](https://www.home-assistant.io/blog/2026/01/07/release-20261/#purpose-specific-triggers-and-conditions-progress)

(2026.2)

The Labs preview adds triggers for a calendar event starting or ending, a person arriving home or leaving home, and a vacuum returning to its dock. [New triggers](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-triggers)

(2026.2)

The Labs preview adds armed home, away, night, and vacation plus disarmed and triggered checks for alarms, idle/listening/processing/responding for Assist satellites, home or not home for people and device trackers, and locked/unlocked/open/jammed for locks. It also adds on/off/cooling/drying for climate, on/off for fans, sirens, and switches, on/off/humidifying/drying for humidifiers, on/off/playing/paused/not playing for media players, and mowing or cleaning plus docked, paused, returning, and error states for lawn mowers and vacuums. [Condition list](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-conditions)

(2026.4)

In the Labs preview, Door, Garage door, Gate, and Window work with both binary sensors and covers, and Motion works with binary sensors and event entities. Use area, floor, or label targets to apply these triggers and conditions to matching entities as membership changes. [Cross-domain automation](https://www.home-assistant.io/blog/2026/04/01/release-20264/#new-cross-domain-triggers-and-conditions)

(2026.4)

The cross-domain categories cover occupancy, temperature, humidity, illuminance, and power, with change or threshold triggers for the numeric readings. The Battery category adds low, charging, level-change, and threshold triggers, while Air quality checks for pollutants and Climate can compare current or target temperature to a threshold. [Cross-domain automation](https://www.home-assistant.io/blog/2026/04/01/release-20264/#new-cross-domain-triggers-and-conditions)

(2026.4)

The Labs preview adds counter increment, decrement, reset, and limit triggers, a generic trigger for event entities, remote on/off triggers, to-do item add/complete/remove triggers, and triggers for valve movement to open or closed and water-heater operation mode changes. It also covers all cover types, supports moisture detection and value thresholds, adds schedule-active, selected-option, text, and humidifier target-humidity conditions, and lets input booleans and input text use the corresponding switch and text triggers. [Domain-specific automation additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#more-triggers-and-conditions-for-existing-domains)

(2026.5)

In the Labs automation preview, set **For** on supported state-based triggers to fire after the state persists, such as when a door stays open for two minutes. All Labs entity conditions can check whether the state has already held for a specified duration. [Trigger and condition durations](https://www.home-assistant.io/blog/2026/05/06/release-20265/#automations-that-finally-understand-for-a-while)

(2026.5)

Timers gain started, paused, restarted, cancelled, finished, and time remaining triggers. Media players gain playback, power, mute, and volume triggers plus mute and volume conditions, remotes gain on/off conditions, and new conditions check update availability or whether a to-do list has any incomplete items. [New automation options](https://www.home-assistant.io/blog/2026/05/06/release-20265/#a-few-more-triggers-and-conditions-to-play-with)

(2026.5)

Replace the removed Labs `entered_home` and `left_home` triggers with ordinary state triggers for transitions to or from `home`. Replace `is_home` and `is_not_home` with ordinary state conditions that test for `home` or negate that test. [Presence migration](https://github.com/home-assistant/core/pull/168406)

(2026.6)

In Labs purpose-specific triggers, replace `any` with `each` and `last` with `all` in YAML, or reselect the behavior in the automation editor. The default is now `each`. [Trigger migration](https://github.com/home-assistant/core/pull/172348)

(2026.6)

Enable the automation preview in **Settings > System > Labs** to trigger when a person or device tracker enters or leaves any configured zone or when a zone becomes occupied or empty. Conditions check whether a person or tracker is in or outside a zone, or whether the zone is occupied or empty, and both triggers and conditions support **For**. [Zone automation](https://www.home-assistant.io/blog/2026/06/03/release-20266/#purpose-specific-triggers-and-conditions)

(2026.7)

Purpose-specific triggers and conditions are now available in the automation editor and YAML without enabling the Labs preview. Integrations, including custom ones, can supply their own triggers and conditions. [Purpose-specific automations](https://www.home-assistant.io/blog/2026/07/01/release-20267/#creating-automations-just-became-easier-natural-and-more-powerful)

(2026.7)

Reselect the affected trigger or condition in the editor and save, or replace its old key in YAML. Automations and scripts that use the old keys require this update to run. [Key migration](https://github.com/home-assistant/core/pull/174463)

- Triggers: `battery.low` → `battery.became_low`, `battery.not_low` → `battery.no_longer_low`, `lawn_mower.docked` → `lawn_mower.returned_to_dock`, `schedule.turned_off` → `schedule.block_ended`, `schedule.turned_on` → `schedule.block_started`, `timer.time_remaining` → `timer.remaining_time_reached`, `update.update_became_available` → `update.became_available`, and `vacuum.docked` → `vacuum.returned_to_dock`.
- Conditions: `climate.target_humidity` → `climate.is_target_humidity` and `climate.target_temperature` → `climate.is_target_temperature`.

## Querying Recorder statistics

(2025.6)

Select `recorder.get_statistics` in **Developer Tools > Actions** to query stored statistics directly, or call the action from a script or automation. [Recorder action](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

## Radon automations

(2026-11-home-assistant-documentation)

Use `air_quality.radon_crossed_threshold` to trigger when radon crosses a threshold and `air_quality.is_radon_value` to test the current reading in a condition. [Radon trigger](https://www.home-assistant.io/triggers/air_quality.radon_crossed_threshold/) · [Radon condition](https://www.home-assistant.io/conditions/air_quality.is_radon_value/)

## Read label descriptions in templates

(2025.7)

Use `{{ label_description('Kitchen') }}` to read the description of the Kitchen label. [Label description lookup](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

## Related links and prefilled automations

(2026.6)

Device and area pages link to related or already-filtered views, and label navigation includes scenes and scripts. With the Labs automation preview enabled, start a new automation or script from an entity, device, or area to prefill the target in the relevant step. [Related links](https://www.home-assistant.io/blog/2026/06/03/release-20266/#quick-links-between-everything-you-care-about)

## Reload shell commands

(2026.5)

After editing the Shell command integration's YAML, run its reload action to apply the changes while Home Assistant is running. [Shell command reload](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

## Repeat blocks in the visual editor

(2025.10)

Choose **Repeat multiple times**, **Repeat until**, **Repeat while**, or **Repeat for each** when adding a repeat action. **Repeat until** checks the condition after each run and **Repeat while** checks it before each run. [Repeat blocks](https://www.home-assistant.io/blog/2025/10/01/release-202510/#repeat-repeat-repeat-repeat)

## REST commands with digest authentication and templated hosts

(2026.7-update-2)

Use 2026.7.2 or later when a `rest_command` combines digest authentication with a templated host in its URL. [REST command digest authentication](https://github.com/home-assistant/core/pull/176155)

## REST response and request compatibility

(2025.7)

In 2025.7.2, REST sensors honor the response charset in `Content-Type`, REST Basic authentication handles UTF-8 credentials, and support for non-primitive REST query parameters is restored. [Response charset](https://github.com/home-assistant/core/pull/148223) · [Basic authentication](https://github.com/home-assistant/core/pull/148225) · [Query parameters](https://github.com/home-assistant/core/pull/148286)

## Schedule helper read action

(2025.3)

Call `schedule.get_schedule` to retrieve a schedule helper's configuration in an automation or script.

## Select weekdays on a time trigger

(2025.8)

In the automation editor, select weekdays on the time trigger itself to fire at the specified time only on those days. [Time trigger weekdays](https://www.home-assistant.io/blog/2025/08/06/release-20258/#weekdays-in-time-trigger)

## Sensor-group unavailable and unknown states

(2026.2)

A sensor group is `unavailable` if every member is unavailable or missing from the state machine. Otherwise, with `ignore_non_numeric: false` (the default), the group calculates a value only when all members exist and have numeric states, and reports `unknown` when any member fails that check. [Sensor-group state rules](https://github.com/home-assistant/core/pull/152167)

## Sentence-trigger context

(2025.1)

Automations using a sentence trigger now receive the full conversation input in the trigger context.

## Shorthand template conditions in choose branches

(2026.5-update-2)

Version 2026.5.3 fixes a crash affecting all automations when a `choose` branch uses a shorthand template condition. [Shorthand template condition fix](https://github.com/home-assistant/core/pull/171018)

## Signed Sun and calendar trigger offsets

(2026-11-home-assistant-documentation)

When `offset_type` is omitted, `sun.*`, `calendar.event_started`, and `calendar.event_ended` triggers now interpret negative offsets as before the event and positive offsets as after it. Flip the sign in existing YAML that supplied `offset` without `offset_type`. [Offset migration](https://www.home-assistant.io/blog/2026/11/04/release-202611/#backward-incompatible-changes)

```yaml
offset: "-00:15:00"
```

## Solar period automations

(2026.9)

The Sun integration has a condition and start and end triggers for each of golden hour, blue hour, midnight sun, and polar night. For golden or blue hour, choose morning, evening, or either. [Sun automations](https://www.home-assistant.io/blog/2026/09/02/release-20269/#golden-hour-blue-hour-and-polar-sun-automations)

## SQL query templates

(2025.12)

The SQL integration accepts templates in the query itself, so the SQL can use values from Home Assistant. [SQL integration](https://www.home-assistant.io/integrations/sql)

```sql
SELECT {{ states('sensor.example') | int(0) }} AS value
```

## Standard doorbell events

(2026.5)

Ring doorbell event entities now report `ring`; update any automation filtering their old `ding` event type. The Labs **Doorbell rang** trigger works across integrations that expose the standard event, and 2026.5.2 fixes duplicate doorbell events when an entity becomes unavailable. [Ring event migration](https://github.com/home-assistant/core/pull/167728) · [Duplicate event fix](https://github.com/home-assistant/core/pull/170354)

## Target counts on automation rows

(2026.6)

Device, area, floor, and label pills in the automation editor show how many entities each target expands to after any domain or device-class filtering. Select a pill to inspect the matching entities from the row. [Target counts](https://www.home-assistant.io/blog/2026/06/03/release-20266/#see-exactly-how-many-things-an-automation-targets)

## Target selector device filters

(2025.11)

Remove device filters from target selector definitions. [Target selector change](https://developers.home-assistant.io/blog/2025/10/14/device-filter-removed-from-target-selector)

## Template entity setup in the UI

(2025.8)

Set up template covers, fans, lights, locks, and vacuums through the UI and configure availability templates for all platforms available there. Alarm control panels and selects now have a preview entity during setup. [Template entity setup](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

## Template event and update entities

(2025.9)

The Template integration can now define event and update entities. [Event entities](https://www.home-assistant.io/integrations/template#event) · [Update entities](https://www.home-assistant.io/integrations/template#update)

## Template range functions

(2025.12)

Templates now have `clamp` to constrain a number to a range, `wrap` to cycle a number within a range, and `remap` to map a number between ranges. [Template functions](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

## Template states, attributes, and restoration

(2025.8)

Trigger-based numeric template sensors can report `unknown`, and template locks can report `opening`. YAML optimistic modes now cover template alarm control panels, fans, lights, locks, switches, and vacuums, with explicit `optimistic: false` handled correctly starting in 2025.8.2. [Template entity changes](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes) · [Optimistic mode fix](https://github.com/home-assistant/core/pull/150421)

(2025.8)

A binary sensor’s state template now produces `unknown` when it returns `None`. Return `False` explicitly in branches that should produce `off`. [Binary sensor state handling](https://github.com/home-assistant/core/pull/128861)

(2026.3)

A template fan’s `state` template yields `unavailable` on a syntax error and `unknown` when it returns `None`. A syntax error in the `percentage` template yields a `None` percentage, so numeric comparisons may need to handle a missing value. [Template fan behavior](https://github.com/home-assistant/core/pull/162328)

(2026.8)

Template fans, covers, and device trackers now restore their previous state after a restart. [Template state restoration](https://www.home-assistant.io/changelogs/#and-a-few-more)

(2026.9)

Template the entire `attributes` mapping. Custom attributes are also available on template alarm control panels, buttons, covers, device trackers, fans, images, lights, locks, numbers, selects, switches, updates, and weather entities. A trigger-based template entity can define its own `conditions` to gate all updates to that entity. [Template options](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: binary_sensor.garage_door
    sensor:
      - name: Garage door reading
        conditions:
          - condition: state
            entity_id: input_boolean.record_garage_door
            state: "on"
        state: "{{ trigger.to_state.state }}"
        attributes: "{{ {'source': trigger.entity_id} }}"
```

## Template timing with multiple triggers

(2025.10-update-2)

Starting in 2025.10.2, `delay_on` and `auto_off` work with multiple triggers. [Template timing](https://github.com/home-assistant/core/pull/153839)

## Templated webhook IDs

(2025.10)

Webhook triggers now accept a template for `webhook_id`. [Webhook triggers](https://www.home-assistant.io/docs/automation/trigger/#webhook-trigger)

```yaml
triggers:
  - trigger: webhook
    webhook_id: "{{ 'front_door' ~ '_button' }}"
```

## Templates in the visual action editor

(2025.5)

In an automation or script action, fields containing templates now use a code editor while other fields remain editable through their usual visual controls. [Template fields](https://www.home-assistant.io/blog/2025/05/07/release-20255/#improved-ui-experience-when-using-templates-in-automations--scripts)

## Text helper pattern validation

(2026-11-home-assistant-core-release-notes)

Starting in 2026.11.2, `input_text.set_value` rejects values that violate the helper's configured pattern. Make sure values generated by automations match the pattern before calling the action. [Text helper validation](https://github.com/home-assistant/core/pull/192100)

## Time trigger mappings without an offset

(2026.5-update-2)

Use 2026.5.3 or later when a time trigger's `at` entry is a mapping with `entity_id` and the optional `offset` is omitted. [Time trigger fix](https://github.com/home-assistant/core/pull/171006)

```yaml
triggers:
  - trigger: time
    at:
      - entity_id: input_datetime.departure
```

## Time-trigger offsets for datetime helpers

(2025.2)

A time trigger can run before or after a date-and-time helper's value. This trigger fires 30 minutes before the configured departure time.

```yaml
triggers:
  - trigger: time
    at:
      - entity_id: input_datetime.departure
        offset: "-00:30:00"
```

## Traces, template errors, and nested runs

(2026.7)

Automation and script traces now always include template errors. [Trace errors](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

(core-changelogs)

Open a trace step to see the entities, devices, and areas it targeted in a dedicated display. [Automation traces](https://www.home-assistant.io/changelogs/#other-noteworthy-changes)

(2026-11-home-assistant-documentation)

From a trace’s step details or timeline, use **View trace of** to open the exact script or automation run that the step called, including individual repeat iterations. Activity details also link to each called script run separately. [Nested traces](https://www.home-assistant.io/blog/2026/11/04/release-202611/#follow-a-trace-into-the-script-it-called) · [Activity details](https://www.home-assistant.io/blog/2026/11/04/release-202611/#every-action-on-the-record)

## Translated attribute values in templates

(2026.4)

Use `state_attr_translated` for display text such as a climate entity's current HVAC action. [Template additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```jinja
{{ state_attr_translated('climate.living_room', 'hvac_action') }}
```

## Trigger and condition helpers in configuration checks

(2026.4-update-2)

Starting in 2026.4.2, the `check_config` script initializes trigger and condition helpers before checking configuration. [Configuration check](https://github.com/home-assistant/core/pull/167589)

## Trigger variables in duration templates

(2025.6)

A trigger’s `for` template can now use values declared in `trigger_variables`. [Trigger changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

```yaml
trigger_variables:
  delay_seconds: 30
triggers:
  - trigger: state
    entity_id: binary_sensor.hall_motion
    to: "off"
    for:
      seconds: "{{ delay_seconds }}"
actions:
  - action: light.turn_off
    target:
      entity_id: light.hall
```

## Utility Meter resets and state classes

(2026.5-update-2)

Starting in 2026.5.3, renaming a utility meter preserves its scheduled `next_reset`. Utility meters also use a compatible `state_class` for device classes that disallow `total_increasing`. [Reset scheduling](https://github.com/home-assistant/core/pull/170957) · [State class](https://github.com/home-assistant/core/pull/170962)

## Vacuum area controls

(2026.5)

Open **Clean by area** in the vacuum's more-info dialog to configure the mapping or start a job for one or more mapped areas. A template vacuum can participate by exposing segments and implementing its `clean_segment` action. [Template vacuum segments and area controls](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

## Vacuum cleaning by area

(2026.3)

Open the vacuum entity’s settings and use **Map vacuum segments to areas** to map rooms on the vacuum’s map to Home Assistant areas. Use `vacuum.clean_area` to clean one or more mapped areas with a supported Matter, Ecovacs, or Roborock vacuum, and update the mapping if a Repair reports that the segments changed. [Area cleaning](https://www.home-assistant.io/blog/2026/03/04/release-20263/#send-your-vacuum-to-clean-specific-areas)

## Valve groups

(2025.11)

Use the Group integration to operate multiple valves through one group entity. [Valve groups](https://www.home-assistant.io/blog/2025/11/05/release-202511/#other-noteworthy-changes)

## Vibration conditions

(2026.8)

Use a purpose-specific condition to check whether a device is vibrating or idle inside an automation, alongside the existing triggers for vibration starting or stopping. [Vibration conditions](https://www.home-assistant.io/changelogs/#we-cant-stop-adding-triggers-and-conditions)

## Webhook boolean validation

(2026.5)

In YAML webhook triggers, replace values such as `1` or `"yes"` for `local_only` with the boolean `true` or `false`. [Webhook validation](https://github.com/home-assistant/core/pull/169296)

```yaml
triggers:
  - trigger: webhook
    webhook_id: example_local_webhook
    local_only: true
```

## Weighted circular mean

(2025.4-update-2)

Starting in 2025.4.1, circular mean statistics consistently store and use the weighted mean. [Circular mean correction](https://github.com/home-assistant/core/pull/142208)

## Workday calendar

(2025.10)

View the Workday integration's calendar from the calendar sidebar. [Workday](https://www.home-assistant.io/integrations/workday)

## YAML and template autocomplete

(2026.5)

The YAML and Jinja editors now offer contextual completions. In Jinja, Home Assistant suggests its functions, filters and tests, and offers matching entity, device, area, floor, or label IDs inside supported function arguments. [Editor autocomplete](https://www.home-assistant.io/blog/2026/05/06/release-20265/#smarter-code-editors-with-autocomplete)

## YAML and template editor toolbar

(2025.10)

Use the toolbar to undo or redo edits and copy the editor contents. [Editor toolbar](https://www.home-assistant.io/blog/2025/10/01/release-202510/#template--yaml-editors-get-a-toolbar)
