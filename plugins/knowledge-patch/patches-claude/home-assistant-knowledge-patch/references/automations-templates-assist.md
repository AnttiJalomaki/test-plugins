# Automations, Templates, Assist, and AI

- [Build and debug automations and scripts](#build-and-debug-automations-and-scripts)
- [Write templates and template entities](#write-templates-and-template-entities)
- [Configure helpers, groups, and timers](#configure-helpers-groups-and-timers)
- [Set up Assist, voice, and AI](#set-up-assist-voice-and-ai)

## Build and debug automations and scripts

### Automation and script metadata
Version boundary: Added in 2025.1

When creating or renaming an automation or script, you can set its description, category, labels, and areas in the same dialog.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Time trigger offsets for datetime helpers
Version boundary: Added in 2025.2

An automation time trigger can apply an offset to an input datetime helper. This trigger fires 30 minutes before the helper's time.

```yaml
triggers:
  - trigger: time
    at:
      - entity_id: input_datetime.departure
        offset: "-00:30:00"
```

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Browse media from an automation
Version boundary: Added in 2025.3

Use `media_player.browse_media` on a media player that supports browsing, and capture the result with `response_variable`.

```yaml
actions:
  - action: media_player.browse_media
    target:
      entity_id: media_player.living_room
    response_variable: media
```

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Automation and script variable scope
Version boundary: Changed in 2025.3

The `wait` variable and variables set via `response_variable` now propagate out of an inner scope even if it contains a `variables` action. A `response_variable` set inside a `parallel` sequence now also propagates to the outer scope.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Automation and script variable assignment
Version boundary: Changed in 2025.4

An inner `variables` action can update an existing outer-scope variable and creates a previously undefined variable at the top level of the run. Use distinct names where previously isolated scopes reused the same variable name.

```yaml
actions:
  - variables:
      count: 1
  - sequence:
      - variables:
          count: 2
          status: ready
  - action: persistent_notification.create
    data:
      message: "{{ count }} {{ status }}" # 2 ready
```

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Template fields in the automation and script editors
Version boundary: Changed in 2025.5

An action field that contains a template opens in a code editor. The other fields in that action remain editable in the visual editor.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### YAML paste in the automation and script editors
Version boundary: Added in 2025.5

Paste YAML directly into the visual editor to convert it into editable UI blocks. An automation paste can contain the whole automation or a single trigger, condition, or action.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Discovery event for automations
Version boundary: Changed in 2025.5

Device discovery stops creating the `config_entry_discovery` persistent notification. Change automations that watched for that notification to trigger on `config_entry_discovered`.

```yaml
triggers:
  - trigger: event
    event_type: config_entry_discovered
```

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Full-screen YAML and template editors
Version boundary: Added in 2025.7

Use the maximize button in the upper-right corner of any code editor to toggle full-screen editing, including in automations, scripts, and templates.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Automation editor sidebar
Version boundary: Changed in 2025.9

Selecting a step in the automation editor opens its settings in a right sidebar. On mobile, settings open in a resizable bottom sheet, and steps can be reordered by drag and drop.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Automation editor undo and redo
Version boundary: Added in 2025.10

The automation editor can undo up to 75 editing steps and redo them with the toolbar or with Ctrl+Z and Ctrl+Y. The YAML and template editors also have toolbar buttons for undo, redo, and copy.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Keyboard paste for automation blocks
Version boundary: Added in 2025.10

After copying a trigger, condition, or action in the automation editor, select a block and press Ctrl+V to paste directly below it.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Templated webhook IDs
Version boundary: Added in 2025.10

An automation's webhook trigger can use a template for `webhook_id`.

```yaml
triggers:
  - trigger: webhook
    webhook_id: "{{ 'garage' ~ '-arrived' }}"
```

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Labels targeting configuration and diagnostic entities
Version boundary: Changed in 2025.10

Actions targeting a label in an automation or script now include configuration and diagnostic entities assigned that label. Review label assignments so that only entities the action should affect carry the target label.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Repeat blocks in the automation editor
Version boundary: Changed in 2025.10

The automation editor offers **Repeat multiple times**, **Repeat until**, **Repeat while**, and **Repeat for each**. **Repeat until** checks its condition after each run, while **Repeat while** checks before each run.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Automation target picker
Version boundary: Changed in 2025.11

The target picker shows device and area context and counts the entities an action will affect. Expand a floor, area, or device to see the individual entities included in that target.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Adding building blocks in the automation editor
Version boundary: Changed in 2025.11

Open the main dialog for adding a trigger, condition, or action. Repeat, branching, and other building blocks now live on the second tab of that dialog.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Purpose-specific automation triggers and conditions
Version boundary: Added in 2025.12

The Labs preview adds triggers and conditions for domains such as Light, Climate, and Fan, plus a target-first picker for triggers, conditions, and actions that lets you browse by floor, area, and device. You can target labels or areas, so a trigger for any light turning on in an area follows changes to that area's devices.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Blueprint usage counts
Version boundary: Added in 2025.12

The Blueprints panel shows how many automations and scripts use each blueprint.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Empty JSON webhook requests
Version boundary: Changed in 2025.12.3

Sending empty JSON data to a webhook no longer raises an exception.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### New purpose-specific automation triggers
Version boundary: Added in 2026.1

The opt-in Home Assistant Labs preview adds these triggers.

- Button press and scene activation.
- Climate HVAC mode changes, target temperature changes and thresholds, current temperature and humidity changes, and target humidity changes.
- Device tracker entry to or exit from home, with options for the first device arriving, the last device leaving, or any change.
- Humidifier on, off, start humidifying, start drying, and humidity changes and thresholds.
- Light brightness changes and thresholds.
- Lock locked, unlocked, opened, or jammed.
- Siren on or off.
- Update available.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### ESPHome action responses
Version boundary: Added in 2026.1

Home Assistant can receive structured JSON from ESPHome device actions using API action responses, introduced in ESPHome 2025.12. Automations can use the returned data to query device information or read sensor values on demand.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Purpose-specific calendar, person, and vacuum triggers
Version boundary: Added in 2026.2

The opt-in preview under **Settings** > **System** > **Labs** adds triggers for the start or end of a calendar event, a person arriving home or leaving home, and a vacuum returning to its dock.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Purpose-specific automation conditions
Version boundary: Added in 2026.2

The Labs preview adds conditions for alarm panels (armed home, away, night, or vacation, disarmed, or triggered), Assist satellites (idle, listening, processing, or responding), locks (locked, unlocked, open, or jammed), media players (on, off, playing, paused, or not playing), and people and device trackers (home or not home). Other checks cover fans, sirens, and switches (on or off), climate (on, off, heating, cooling, or drying), humidifiers (on, off, humidifying, or drying), and mowers and vacuums (docked, paused, returning, an error, and either mowing or cleaning depending on the device).

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Continue on error in the visual automation editor
Version boundary: Added in 2026.3

Open an action's three-dot menu and enable **Continue on error** to let subsequent actions run if that action fails. The editor marks the action row when the option is enabled.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Cross-domain automation triggers and conditions
Version boundary: Added in 2026.4

The opt-in preview under **Settings** > **System** > **Labs** can detect openings and closings and check open or closed states for doors, garage doors, gates, and windows across binary sensors and covers, and trigger on motion across binary sensors and event entities. Temperature triggers can use readings from sensors, climate devices, and water heaters, and targeting by area, floor, or label automatically includes newly matching entities.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Occupancy, environmental, and battery automation checks
Version boundary: Added in 2026.4

The Labs preview adds occupancy detection and clearance, changes and threshold crossings for humidity, illuminance, and power, and battery triggers for low or recovered levels, charging start or stop, level changes, and threshold crossings. Conditions can check occupancy, humidity, illuminance, power, battery level, pollutants such as CO, CO₂, and smoke, and current or target climate temperatures.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Domain-specific automation options
Version boundary: Added in 2026.4

The Labs preview adds triggers for counter increments, decrements, resets, and limits, any event from an event entity, remote on or off, select changes, to-do item additions, completions, and removals, valve opening or closing, and water-heater operation-mode changes. It also adds triggers and conditions for all cover types and for moisture, adds checks for target humidity, active schedules, selected options, and text, and lets input booleans and switches share triggers and input text use text triggers.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Durations for purpose-specific automations
Version boundary: Added in 2026.5

In the opt-in preview under **Settings** > **System** > **Labs**, many state-based purpose-specific triggers have a **For** field that waits for the state to hold for the chosen duration. All entity conditions in the preview can require that the checked state has held for a specified duration.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Purpose-specific media, update, remote, and to-do checks
Version boundary: Added in 2026.5

The Labs preview adds media player triggers for playback start, pause, power on or off, mute or unmute, volume changes, and volume threshold crossings, plus mute, unmute, and numeric volume conditions. It adds update-availability conditions, remote on/off conditions, and to-do conditions for all items completed or any items incomplete.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Purpose-specific timer triggers
Version boundary: Added in 2026.5

The Labs preview can trigger when a timer starts, pauses, restarts, is cancelled, or finishes. **Time remaining** fires when a running timer reaches the selected remaining duration.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### YAML and Jinja autocomplete
Version boundary: Added in 2026.5

Home Assistant's code editors offer context-aware YAML and Jinja autocomplete. Inside a template, suggestions include functions, filters, tests, and globals, as well as entity, device, area, floor, or label IDs according to the argument being edited.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Time trigger entity mapping without an offset
Version boundary: Changed in 2026.5.3

A time trigger's `at` mapping can specify `entity_id` with no `offset`.

```yaml
triggers:
  - trigger: time
    at:
      entity_id: input_datetime.wake_up
```

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Shorthand template conditions in choose actions
Version boundary: Changed in 2026.5.3

A `choose` branch can use a template directly as its `conditions` value. The patch fixes the failure that could affect all automations when this shorthand was used.

```yaml
actions:
  - choose:
      - conditions: "{{ is_state('sun.sun', 'below_horizon') }}"
        sequence:
          - action: light.turn_on
            target:
              entity_id: light.porch
```

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Labs zone triggers and conditions
Version boundary: Added in 2026.6

In the opt-in preview under **Settings** > **System** > **Labs**, trigger when a person or device tracker enters or leaves any configured zone or when the zone becomes occupied or empty. Conditions can check presence or absence in a zone and whether it is occupied or empty, and both triggers and conditions support **For**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Automation target counts
Version boundary: Added in 2026.6

Floor, area, device, and label targets show how many entities they resolve to, taking any domain or device-class filters into account. Select the target to see the included entities.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Live condition testing
Version boundary: Added in 2026.6

Automation conditions and dashboard visibility conditions show live pass, fail, neutral, and configuration-error indicators in their editors. Hover over the indicator to see its status or error message.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Automation step notes
Version boundary: Added in 2026.6

Use the step sidebar's **Notes** field to annotate a trigger, condition, action, option, or script field separately from its name. Notes are retained when you duplicate or export the automation or share it as a blueprint.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Create automations and scripts from targets
Version boundary: Added in 2026.6

With the purpose-specific triggers and conditions preview enabled in Labs, start an automation or script from an entity, device, or area. Home Assistant preconfigures that target in the selected trigger, condition, or action.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Inline YAML linting
Version boundary: Added in 2026.6

The UI's YAML editors flag syntax errors on the affected lines as you type.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Person coordinates from a presence scanner
Version boundary: Changed in 2026.7

Person entities no longer report the home zone's coordinates when their location comes from a presence scanner associated with that zone. Check zone membership through `in_zones`.

```jinja
{{ 'near_home' in (state_attr('person.alex', 'in_zones') or []) }}
```

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Zone counts and tracker states
Version boundary: Changed in 2026.7

Zone counts and the `persons` attribute now use each person's `in_zones`, so a person can count in several zones at once. Position-aware device trackers use the smallest containing zone for their state.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Live testing for conditions inside actions
Version boundary: Changed in 2026.7

Live condition testing now covers conditions inside automation actions. The live indicator also works on mobile in the dashboard visibility editor.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Template errors in traces
Version boundary: Changed in 2026.7

Automation and script traces now always include template errors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Vibration conditions
Version boundary: Added in 2026.8

Purpose-specific vibration conditions let an automation check whether a device is currently vibrating or whether it is still.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Moon phase triggers and conditions
Version boundary: Added in 2026.8

Trigger an automation when the moon enters a selected phase or on any phase change. Use a Moon condition to check the current phase.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Event triggers on composite devices
Version boundary: Changed in 2026.8.3

Home Assistant logs a warning if an event trigger filters on a composite device.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Activity details and automation traces
Version boundary: Added in 2026.9

Select an Activity row to see the initiating event, intervening automations or scripts, and resulting state change with millisecond timestamps. Select a step to open its entity or go directly to the automation's trace.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Automation trace targets
Version boundary: Changed in 2026.9

An automation trace now lists the entities, devices, and areas each step targets in the same form as the automation editor.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Golden hour, blue hour, and polar sun automations
Version boundary: Added in 2026.9

The Sun integration provides a condition and start and end triggers for each of golden hour, blue hour, midnight sun, and polar night. Golden and blue hour can be restricted to morning, evening, or either.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Trace storage for automations without an ID
Version boundary: Changed in 2026.10.1

Home Assistant can store traces for automations without an ID.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Multiple states in a timed state condition
Version boundary: Changed in 2026.10.2

A state condition can combine a list of allowed `state` values with a `for` duration.

```yaml
condition: state
entity_id: media_player.living_room
state:
  - playing
  - paused
for:
  minutes: 5
```

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.2>

### Links to exact runs in traces
Version boundary: Added in 2026.11

Use **View trace of** in a step's details or timeline to open the exact script or automation run it started, including individual repeat iterations and recursive script calls. Activity details also link each called script run to its own trace.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#follow-a-trace-into-the-script-it-called>

### Radon thresholds in automations
Version boundary: Added in 2026.11

Use the `air_quality.radon_crossed_threshold` trigger for a radon threshold crossing or the `air_quality.is_radon_value` condition to check the current level.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Core update automation trigger
Version boundary: Added in 2026.11

The update trigger fires once Home Assistant has started after an update and provides the previous and current versions. It does not fire on ordinary restarts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Multi-press and hold triggers for physical buttons
Version boundary: Added in 2026.12

In the automation editor, target a device or area with `button.pressed` and set **Number of presses** for double, triple, or quadruple presses. Use `button.held` to start an action, set **Interval** to repeat it, use `button.hold_ended` on release, or test `button.is_being_held` in a condition. At release, ZHA supports all four for most Zigbee remotes and wall switches, and Universal Devices ISY/IoX supports all four. Lutron Caséta and OpenDisplay support `button.pressed`. Multi-press requires the button to report multiple presses, and repeats require both hold start and end. Buttons from other integrations may appear in the picker before their events work.

Source: <https://www.home-assistant.io/changelogs/>

### Recorder state history in automations
Version boundary: Added in 2026.12

Use `recorder.get_history` in an automation or script to fetch an entity's recorded state history. This also covers entities without long-term statistics.

Source: <https://www.home-assistant.io/changelogs/>

### Scripts declined by script mode
Version boundary: Changed in 2026.12.3

`script.turn_on` no longer blocks when the script mode refuses the run.

Source: <https://www.home-assistant.io/changelogs/>

## Write templates and template entities

### Modern YAML for template lights and switches
Version boundary: Added in 2025.4

Template lights and switches now support the Template integration's modern YAML format.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Template functions for lists, dictionaries, and entity lookup
Version boundary: Added in 2025.4

Use `combine` to merge dictionaries, `flatten` to flatten a list of lists, `shuffle` to randomize item order, and `difference`, `intersect`, `symmetric_difference`, and `union` for list set operations. Templates also gain `floor_entities` to retrieve entities associated with a floor, `typeof` for type inspection, and `md5`, `sha1`, `sha256`, and `sha512` for hashing.

```jinja
{{ floor_entities('upstairs') }}
```

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Trigger-based template switches and lights
Version boundary: Added in 2025.5

Template switches and lights can use a trigger-based `template:` block to control when their templates render.

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: switch.porch_relay
    switch:
      - name: Porch light control
        state: "{{ is_state('switch.porch_relay', 'on') }}"
        turn_on:
          action: switch.turn_on
          target:
            entity_id: switch.porch_relay
        turn_off:
          action: switch.turn_off
          target:
            entity_id: switch.porch_relay
```

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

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

### Device names in templates
Version boundary: Added in 2025.5

Use `device_name` to look up a device's name, including the device associated with an entity.

```jinja
{{ device_name(device_id('light.hall')) }}
```

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Floor and area aliases in templates
Version boundary: Changed in 2025.5

The `floor_id` and `area_id` template functions also resolve configured aliases, for example `{{ area_id('Upstairs hallway') }}` when `Upstairs hallway` is an area alias.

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

### Trigger-based template covers
Version boundary: Added in 2025.6

A modern template cover can render its templates in response to configured triggers.

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: cover.office_blind
    cover:
      - name: Office Blind Mirror
        state: "{{ states('cover.office_blind') }}"
        open_cover:
          action: cover.open_cover
          target:
            entity_id: cover.office_blind
        close_cover:
          action: cover.close_cover
          target:
            entity_id: cover.office_blind
```

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Trigger variables in a duration
Version boundary: Changed in 2025.6

A trigger's `for` template can now use values declared in `trigger_variables`.

```yaml
alias: Hall motion held
trigger_variables:
  hold_seconds: 30
triggers:
  - trigger: state
    entity_id: binary_sensor.hall_motion
    to: "on"
    for:
      seconds: "{{ hold_seconds }}"
actions:
  - action: persistent_notification.create
    data:
      message: Hall motion has been active for 30 seconds.
```

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Hex and Base64 template filters
Version boundary: Added in 2025.6

Use `from_hex` to decode hex text to bytes. The `base64_encode` filter now accepts bytes as well as strings.

```jinja
{{ '4869' | from_hex | base64_encode }}
```

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Template entity options and triggers
Version boundary: Added in 2025.7

Variables, icons, and pictures work across all compatible Template platforms. Trigger-based templates can now define alarm control panels, locks, vacuums, and fans.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Label descriptions in templates
Version boundary: Added in 2025.7

Use the `label_description` template method to retrieve the description of a label.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Template entity editor
Version boundary: Added in 2025.8

The UI supports template covers, fans, lights, locks, and vacuums, and availability templates for every platform available in the editor. Alarm control panel and select templates also gain an entity preview.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Unknown states for trigger-based numeric template sensors
Version boundary: Changed in 2025.8

Trigger-based numeric template sensors can report an `unknown` state.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Opening state for template locks
Version boundary: Added in 2025.8

Template locks can report the `opening` state.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Optimistic YAML modes for template entities
Version boundary: Added in 2025.8

Template alarm control panels, fans, lights, locks, switches, and vacuums support all optimistic YAML modes.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### None in template binary sensor state
Version boundary: Changed in 2025.8

A template binary sensor's state template returning `None` now produces `unknown`. Return `False` explicitly when you need the sensor to report `off`.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Explicitly disabling optimistic template state
Version boundary: Changed in 2025.8.2

Template entities honor an explicit `optimistic: false` setting.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Default IDs for YAML template entities
Version boundary: Added in 2025.9

All modern template entity definitions can set a default entity ID in YAML.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Template event and update entities
Version boundary: Added in 2025.9

The Template integration can define event and update entities.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### SQL query templates
Version boundary: Added in 2025.12

The SQL integration accepts templates in queries.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Template math functions
Version boundary: Added in 2025.12

Templates can use `clamp` to constrain a number to a range, `wrap` to wrap it within a range, and `remap` to convert it from one range to another.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Active issues in templates
Version boundary: Changed in 2025.12

`{{ issues() }}` now returns only active issues.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Live inline template previews
Version boundary: Added in 2026.2

The template editor previews the rendered result as you type without a manual refresh.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Template fan error and unknown states
Version boundary: Changed in 2026.3

A syntax error in the `state` template now makes the fan `unavailable`, and a `state` template that returns `None` makes it `unknown`. A syntax error in the `percentage` template yields `None` for the percentage attribute.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Translated attribute values in templates
Version boundary: Added in 2026.4

Use `state_attr_translated` to get the translated value of an attribute such as a fan mode, HVAC action, or preset mode.

```jinja
{{ state_attr_translated('climate.living_room', 'hvac_action') }}
```

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Entity names in templates
Version boundary: Added in 2026.4

Use `entity_name` to retrieve an entity's name for display or to combine it with its device or area name. This function is recommended in place of reading the `friendly_name` attribute.

```jinja
{{ entity_name('light.kitchen_ceiling') }}
```

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Template vacuum segments
Version boundary: Added in 2026.5

Template vacuums can expose their room segments and a `clean_segment` action so they can be used in the vacuum dialog's **Clean by area** view.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Template device trackers
Version boundary: Added in 2026.6

The Template integration supports device tracker entities as a replacement for the deprecated `device_tracker.see` action.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Config entry enum values in templates
Version boundary: Changed in 2026.6.3

When a config entry attribute is an enum, `config_entry_attr` returns the enum's value.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Template light xy color
Version boundary: Added in 2026.7

Template lights can expose and control xy colors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Template entity state restoration
Version boundary: Changed in 2026.8

Template fans, covers, and device trackers restore their previous state after a restart.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Template tool split view
Version boundary: Changed in 2026.8

In **Tools**, drag the divider between the template editor and its result to resize them. Choose a side-by-side or stacked layout, and Home Assistant remembers your choice.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Template entity attributes
Version boundary: Added in 2026.9

The `attributes` option can now render the whole mapping from a template, for example `attributes: "{{ {'source': 'outdoors'} }}"`. Custom attribute templates are also available on alarm control panels, buttons, covers, device trackers, fans, images, lights, locks, numbers, selects, switches, updates, and weather entities.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Per-entity conditions in trigger-based templates
Version boundary: Added in 2026.9

Put `conditions` on an individual trigger-based template entity to block all updates to that entity when the conditions fail.

```yaml
template:
  - triggers:
      - trigger: state
        entity_id: sensor.outdoor_temperature
    sensor:
      - name: Filtered outdoor temperature
        conditions:
          - condition: state
            entity_id: input_boolean.record_outdoor_temperature
            state: "on"
        state: "{{ trigger.to_state.state }}"
```

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Shell template repairs for static commands
Version boundary: Changed in 2026.10.1

Static `command_line` commands no longer raise the erroneous shell template repair.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### New Template entity types and cover speed
Version boundary: Added in 2026.11

The Template integration can create water heater and media player entities. Template covers can report and set their speed.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Trigger variables in template entities
Version boundary: Added in 2026.11

Trigger-based template entities can read variables provided by the trigger that fired.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Configure helpers, groups, and timers

### Generic thermostat preset selection
Version boundary: Changed in 2025.2

Setting the target temperature to a value that matches a preset automatically activates that preset.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Read a schedule helper's configuration
Version boundary: Added in 2025.3

Use `schedule.get_schedule` to retrieve a schedule helper's configuration in an automation or script.

```yaml
actions:
  - action: schedule.get_schedule
    target:
      entity_id: schedule.heating
    response_variable: heating_schedule
```

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Generic Thermostat activation thresholds
Version boundary: Changed in 2025.5

Generic Thermostat can turn on its target switch only when the temperature is strictly outside the target range defined by the target temperature and tolerances.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### History Stats windows that end in the past
Version boundary: Changed in 2025.5.3

`history_stats` handles sliding windows whose configured end time is before the current time.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Local Calendar scan interval
Version boundary: Changed in 2025.6.1

Local Calendar returns to its previous scan interval.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Trend unique IDs in YAML
Version boundary: Added in 2025.7

Trend sensors configured in YAML can have a unique ID.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Individual light and cover group controls
Version boundary: Added in 2025.8

Open a light or cover group's entity information dialog to see and control its individual members.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Weekday filtering in time triggers
Version boundary: Added in 2025.8

Select the days on the time trigger itself to restrict when it fires. For a weekday-only schedule, set the trigger time to 07:00 and select Monday through Friday in the trigger editor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### History Stats configuration preview
Version boundary: Added in 2025.8

The History Stats options flow includes a preview of the configured statistic.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Reordering group members
Version boundary: Added in 2025.8

When editing a group, you can change the order of its member entities.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Bayesian setup in the UI
Version boundary: Added in 2025.9

You can set up the Bayesian integration from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Workday calendar
Version boundary: Added in 2025.10

The Workday integration provides a calendar that you can view from the calendar sidebar.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Valve groups
Version boundary: Added in 2025.11

The Group integration can combine multiple valve entities into one valve entity.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Assumed state in groups
Version boundary: Changed in 2025.11

A switch, fan, light, or cover group has an assumed state of `true` if at least one member has an assumed state.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Sensor group availability and numeric members
Version boundary: Changed in 2026.2

A sensor group is `unavailable` when every member is unavailable or missing from the state machine. For other groups, the default `ignore_non_numeric: false` calculates the configured aggregate only when every member is present and numeric, and reports `unknown` otherwise.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Shell command reload
Version boundary: Added in 2026.5

Use the Shell command integration's reload action to read updated YAML configuration while Home Assistant is running.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Utility Meter reset schedule on rename
Version boundary: Changed in 2026.5.3

Renaming a utility meter entity preserves its scheduled `next_reset`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Utility Meter state class compatibility
Version boundary: Changed in 2026.5.3

Utility meters whose device class does not support `total_increasing` use a compatible `state_class`.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Person zone membership from a scanner at home
Version boundary: Changed in 2026.6.1

Person entities now propagate `in_zones` from a scanner in the home zone.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Running timer duration
Version boundary: Added in 2026.7

Edit a running timer's duration directly from its dialog, without cancelling the timer.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Button helper triggers
Version boundary: Changed in 2026.9

Button triggers can now fire from a press on a button helper as well as a physical button.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Green Planet Energy price action
Version boundary: Added in 2026.9

Use Green Planet Energy's `get_prices` action to fetch electricity prices for a specified period.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Local to-do list storage
Version boundary: Changed in 2026.9.2

Local to-do explicitly uses UTF-8 for `.ics` storage. During setup, it repairs malformed `.ics` files with CRLF line endings.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Generic Thermostat cycle and cooldown rechecks
Version boundary: Changed in 2026.10.1

Generic Thermostat no longer delays its recheck after the minimum cycle or cooldown expires.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Extending a running timer
Version boundary: Changed in 2026.12

`timer.change` can extend a running timer past its original duration. Adding 15 minutes after 10 minutes of a 45-minute timer leaves 50 minutes remaining.

Source: <https://www.home-assistant.io/changelogs/>

### Utility Meter 28-day offsets
Version boundary: Changed in 2026.12

UI-created utility meters with a 28-day offset migrate to 27 days and reset on the 28th instead of the 29th. For a later monthly reset, use `cron` in YAML. This meter resets on the 29th in months that have one.

```yaml
utility_meter:
  monthly_energy:
    source: sensor.grid_energy
    cron: "0 0 29 * *"
```

Source: <https://www.home-assistant.io/changelogs/>

## Set up Assist, voice, and AI

### Default exposure of new entities to Assist
Version boundary: Added in 2025.1

Use the toggle in Voice Assistant settings to control whether newly added entities are exposed to Assist by default.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Sentence-trigger input
Version boundary: Added in 2025.1

Automations using a sentence trigger can access the full conversation input.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Calls to analog Assist phones
Version boundary: Added in 2025.2

On an analog phone set up for Assist, `assist_satellite.announce` rings the phone and plays the message when someone picks up. The new `assist_satellite.start_conversation` action speaks first and starts a two-way conversation, which requires an LLM-based conversation agent in this release.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Assist broadcasts
Version boundary: Added in 2025.2

The Broadcast intent sends a spoken message to every other voice assistant in the home. Where the intent is available in your language, try “Broadcast it is time for dinner.”

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Assist thermostat setpoints
Version boundary: Added in 2025.2

Assist can set a thermostat's target temperature by voice. A request such as “Set the temperature to 19 degrees” targets your area when it has its own thermostat or your floor when you have a central unit, and you can also name a specific device.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Calendar events for LLM conversation agents
Version boundary: Added in 2025.2

Expose your calendar entities to let LLM-based conversation agents retrieve today's and this week's events.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Command history for the LLM fallback
Version boundary: Changed in 2025.2

The default conversation agent and its LLM-based fallback share command history, so a follow-up handled by the fallback can refer to an earlier command handled locally.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Model Context Protocol
Version boundary: Added in 2025.2

The Model Context Protocol integration lets conversation agents use tools from external MCP servers. The Model Context Protocol Server integration exposes Home Assistant tools to external MCP clients.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Exposed entities list filter
Version boundary: Added in 2025.2.5

The command that lists exposed entities can filter its results by assistant.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Streaming responses in Assist text chat
Version boundary: Added in 2025.3

Assist streams replies in text chat when you use an LLM conversation agent. Commands execute as they arrive, before the rest of the reply finishes generating.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Assist follow-up questions
Version boundary: Added in 2025.4

When any LLM supported by Home Assistant asks a question, Assist keeps listening for the reply without requiring the wake word again.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Automation-initiated conversations on ESPHome
Version boundary: Added in 2025.4

Automations can now use `assist_satellite.start_conversation` to speak first and listen for a reply on ESPHome-based voice assistants. This requires an LLM integration and supports a custom sound before the prompt.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Web search in conversation integrations
Version boundary: Added in 2025.4

The OpenAI Conversation and Google AI Conversation integrations can search the web. As of 2025.4.1, the ability to enable Google Search in the Google AI integration depends on Assist availability.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Voice Wizard setup choices
Version boundary: Changed in 2025.4

The Voice Wizard guides setup for compatible devices based on your language, the features you want, and the device's capabilities. Speech-to-Phrase is one of the local options.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Lawn mower support in Google Assistant and HomeKit
Version boundary: Added in 2025.4

The Google Assistant and HomeKit integrations can expose lawn mower devices.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Cloud text-to-speech voice styles
Version boundary: Added in 2025.5

Home Assistant Cloud subscribers can choose text-to-speech variants with styles such as friendly, angry, sad, or whisper. Voice options also gain Assamese, both Inuktitut scripts, Oriya, Punjabi, and Latin-script Serbian.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### To-do list items for conversation agents
Version boundary: Added in 2025.5

The new to-do list tool lets LLM-based voice or chat assistants fetch the items in your to-do lists.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### PDFs in the OpenAI Conversation content action
Version boundary: Added in 2025.5

The OpenAI Conversation integration's **Generate content** action accepts PDFs, so an automation can ask it to summarize a PDF report.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Gemma models in Google Generative AI
Version boundary: Changed in 2025.5.3

Gemma models work with the Google Generative AI integration.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Ask Question action for Assist
Version boundary: Added in 2025.7

Use `assist_satellite.ask_question` in an automation to ask a question and act on the reply. Define expected sentences so Speech-to-Phrase can train on them, and use the response's `id` and `slots` to branch on a matching answer.

```yaml
actions:
  - action: assist_satellite.ask_question
    data:
      entity_id: assist_satellite.living_room_voice_assistant
      question: "What kind of music do you want to listen to?"
      answers:
        - id: genre
          sentences:
            - "genre {genre}"
    response_variable: answer
```

For a matching reply, `answer.id` is `genre` and `answer.slots.genre` contains the spoken genre. The action also accepts optional `preannounce` and `preannounce_media_id` fields.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Shopping list completion in Assist
Version boundary: Added in 2025.7

Voice commands can mark shopping list items as completed.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Ollama thinking option
Version boundary: Added in 2025.7

Ollama exposes a configuration option for its `think` parameter.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Google Generative AI default model
Version boundary: Changed in 2025.7

Google Generative AI now defaults to Gemini 2.5 Flash.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Google Generative AI text-to-speech
Version boundary: Added in 2025.7

Google Generative AI supports text-to-speech with 30 voices and 24 languages. A style instruction such as asking for cheerful delivery can control how the speech sounds.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### AI Task action
Version boundary: Added in 2025.8

Add an **AI Task** sub-entry to a supported AI integration, then call `ai_task.generate_data` from an automation, script, or template entity to get text or structured data from instructions and optional camera or file attachments. Set a default AI Task entity in **Settings > System > General** to omit the entity from the action call.

```yaml
template:
  - triggers:
      - trigger: time_pattern
        minutes: "/5"
    actions:
      - action: ai_task.generate_data
        data:
          task_name: Count birds
          instructions: Count the birds in this image.
          structure:
            birds:
              selector:
                number:
          attachments:
            media_content_id: media-source://camera/camera.chicken_coop
            media_content_type: image/jpeg
        response_variable: result
    sensor:
      - name: Birds in coop
        state: "{{ result.data.birds }}"
```

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Suggest with AI in save dialogs
Version boundary: Added in 2025.8

Configure a default AI Task entity and enable **AI suggestions** to show the suggestion button when saving an automation or script. It suggests a name, description, category, and label by sending the full contents of the automation or script, plus the names of your other automations, scripts, and labels, to the LLM.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### OpenAI Conversation attachments
Version boundary: Added in 2025.8

The OpenAI Conversation integration supports camera and file attachments.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Streaming Cloud text-to-speech
Version boundary: Added in 2025.8

Home Assistant Cloud voices can start generating speech before the full AI response is ready.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Object selectors in OpenAI structured output
Version boundary: Changed in 2025.8.3

OpenAI Conversation correctly converts object selectors used in structured AI Task output.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### English fuzzy matching in Assist
Version boundary: Added in 2025.9

The default non-LLM agent supports fuzzy intent matching for English voice pipelines only.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Assist volume and fan-speed intents
Version boundary: Added in 2025.9

Built-in voice intents can change the volume of active media players and control fan speeds.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Punctuation in Assist entity names
Version boundary: Changed in 2025.9.1

The default Assist agent recognizes entity names that contain punctuation.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### AI Task image generation
Version boundary: Added in 2025.10

Call `ai_task.generate_image` on an AI Task entity that supports image generation. You can attach an existing image as input and append `generated_image.url` to your Home Assistant base URL to use the generated image in a notification.

```yaml
actions:
  - action: ai_task.generate_image
    data:
      entity_id: ai_task.google_ai_task
      task_name: Illustrate the front door
      instructions: Turn the attached image into a watercolor illustration.
      attachments:
        media_content_id: media-source://media_source/local/doorbell.png
        media_content_type: image/png
    response_variable: generated_image
```

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Two wake words per voice satellite
Version boundary: Added in 2025.10

ESPHome-based voice satellites can expose a second wake word and an associated Assist pipeline on the device page. Assign each wake word its own assistant to use different languages or different local and cloud pipelines on the same device.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Assist confirmation for commands in the satellite's area
Version boundary: Changed in 2025.10

When every action from a voice command takes place in the voice satellite's own area, Assist plays a short beep in place of the spoken confirmation. This applies to assistants without AI.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Assist lawn mower intents
Version boundary: Added in 2025.10

Lawn mower entities support the start mowing and dock intents for voice control.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Google Assistant SDK text commands
Version boundary: Changed in 2025.10.2

The Google Assistant SDK exposes the `google_assistant_sdk.send_text_command` action again.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### ElevenLabs speech-to-text
Version boundary: Added in 2025.11

ElevenLabs can now serve as a speech-to-text provider.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### VoIP announcement error recovery
Version boundary: Changed in 2025.11.3

The VoIP integration resets its state if an announcement encounters an error.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### AI conversation diagnostics
Version boundary: Added in 2025.12

Open the debug interface from the voice assistant configuration panel to inspect the system prompt and tool calls for an AI conversation.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Anthropic AI Task entities
Version boundary: Added in 2025.12

The Anthropic integration provides AI Task entities for automations and scripts that use the AI Task action.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Stopping covers and valves through Google Assistant
Version boundary: Changed in 2025.12.4

The Google Assistant integration treats a cover or valve as running when its state is assumed or its position is reported, so Google Assistant can stop it.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### OpenAI reasoning effort
Version boundary: Added in 2026.1

The OpenAI integration adds GPT-5.2 and GPT-5.2-pro support and an `xhigh` reasoning effort option.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Date and time values in conversation tool results
Version boundary: Changed in 2026.2.2

OpenAI, Ollama, Open Router, and Cloud conversation tool results can serialize `time` objects to JSON. Google Generative AI tool results can serialize `datetime` objects.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Experimental Android wake word detection
Version boundary: Added in 2026.3

On Android, open **Settings** → **Companion App** → **Assist for Android** and turn on **Enable wake word detection**. The app detects **Okay Nabu**, **Hey Jarvis**, or **Hey Mycroft** locally and can open Assist even when the phone is locked. Only the fastest nearby satellite responds, including when several Android devices are listening. Continuous detection affects battery life, and automations can start or stop it through Companion notification commands.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Assist removal of to-do items
Version boundary: Added in 2026.3

Ask Assist to remove an item from a to-do list using the new remove-item intent.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Anthropic structured tool outputs
Version boundary: Added in 2026.3

The Anthropic integration supports native structured outputs for tool calls on models 4.5 and newer.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Voice commands for vacuum area cleaning
Version boundary: Added in 2026.4

Assist can now send a supported vacuum to a mapped area with a voice command such as “Clean the kitchen.”

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Assist conversation details on desktop
Version boundary: Added in 2026.4

In the desktop web interface only, expand **Show details** on an LLM-powered Assist response to inspect its thinking steps and its tool calls, arguments, and results.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### OpenAI Conversation GPT-5.4 models
Version boundary: Added in 2026.4

The OpenAI Conversation integration supports GPT-5.4 and GPT-5.4-pro, including reasoning effort options.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Alexa Devices playback and voice events
Version boundary: Added in 2026.6

Echo devices can expose media player entities with playback, volume, and mute controls. The integration also exposes an event entity for heard voice commands that automations can react to.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Web fetch for conversation agents
Version boundary: Added in 2026.6

Conversation agents configured through the `anthropic` integration can use the web fetch tool to retrieve live web content.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Wyoming satellite announcement protocols
Version boundary: Changed in 2026.6.2

FFmpeg playback for Wyoming satellite announcements accepts only a restricted set of protocols.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Room cleaning from Google Assistant
Version boundary: Added in 2026.7

Use Google Assistant to send a robot vacuum to a specific room.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Wyoming pipeline errors
Version boundary: Changed in 2026.7.2

An error in a Wyoming satellite pipeline no longer triggers an automatic pipeline restart.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### LiteLLM conversation agents
Version boundary: Added in 2026.8

Connect a hosted or self-hosted LiteLLM proxy to Home Assistant. The integration creates a conversation agent for each configured model.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### llama.cpp conversation agents
Version boundary: Added in 2026.8

Connect a local llama.cpp server or another OpenAI-compatible endpoint as a conversation agent. You can configure multiple agents with their own models and instructions.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Assist from Quick search
Version boundary: Added in 2026.8

Start an Assist command directly from Quick search.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### LLM tool names in custom prompts
Version boundary: Changed in 2026.9

LLM tool names now start with the domain of the integration that provides them, followed by two underscores. Update literal names in custom prompts, for example from `GetLiveContext` to `homeassistant__GetLiveContext` and from `HassTurnOn` to `intent__HassTurnOn`.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Experimental Cloud speech-to-text
Version boundary: Added in 2026.9

Home Assistant Cloud subscribers can opt in to an experimental speech-to-text engine in **Settings** → **System** → **Labs**. The test may be temporary and retains the guarantee that audio is neither logged, stored, nor used for training.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Gemini thinking options
Version boundary: Added in 2026.9

The Gemini integration offers a thinking budget for Gemini 2.5 models and a thinking level for Gemini 3 models.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### LLM tools and MCP permissions
Version boundary: Added in 2026.11

An administrator must attach an LLM API to a conversation agent or the MCP server to expose it. The Home Assistant API adds system information, action search and execution, and integration listing and reload tools. Reading system logs requires an administrator. The MCP server can be configured to expose only read-only tools, and only the user who started an AI conversation can continue it.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot>

### KNX LLM API
Version boundary: Added in 2026.11

Administrators can attach the KNX LLM API to a conversation agent or the MCP server to expose tools for the telegram store, project file, and data point types.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot>

### Alexa Devices voice events after reload
Version boundary: Changed in 2026.11.2

Reloading Alexa Devices no longer replays the last voice command as a voice event.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Home Assistant Link in settings
Version boundary: Changed in 2026.12

Look for **Home Assistant Link** in Settings and voice assistant setup, and for **off-site backups** where the UI previously showed cloud backups. Existing subscriptions and features carry over automatically, and YAML, automations, and scripts continue to use the `cloud` domain.

Source: <https://www.home-assistant.io/changelogs/>

### ESPHome voice satellite timer lists
Version boundary: Added in 2026.12

Each ESPHome voice satellite exposes its voice timers in a timer list entity. Start, extend, pause, or cancel timers in automations, in the entity dialog, or on a **Timer list** dashboard card, and use completion in automations. Reloading ESPHome clears active and paused timers. They are held in memory and also disappear on restart.

Source: <https://www.home-assistant.io/changelogs/>

### Assist command scope
Version boundary: Changed in 2026.12

Delayed commands such as “turn off the lights in five minutes” work from any Assist device, and a broadcast can target an area or floor. A voice satellite now looks in its own area first for a generic command such as “turn on the light,” even if a matching entity name exists elsewhere.

Source: <https://www.home-assistant.io/changelogs/>

### Administrative AI tools
Version boundary: Added in 2026.12

The administrator-only **Home Assistant** tool set can now add discovered integrations and helpers, edit integration options and registry entries, change home and Energy settings, and inspect automation definitions and traces, statistics, repairs, and installed apps. These tools can make changes without confirmation. Use **Device control** for a separate everyday assistant.

Source: <https://www.home-assistant.io/changelogs/>
