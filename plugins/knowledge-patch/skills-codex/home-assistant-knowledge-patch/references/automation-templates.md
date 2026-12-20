# Automations, Scripts, and Templates

- [Automation and script editing](#automation-and-script-editing)
- [Triggers and conditions](#triggers-and-conditions)
- [Actions, helpers, and groups](#actions-helpers-and-groups)
- [Template expressions and variables](#template-expressions-and-variables)
- [Template entities](#template-entities)
- [Automation and template migrations](breaking-changes.md#automation-and-template-migrations)

## Automation and script editing

### Automation and script metadata
Version boundary: Added in 2025.1

When creating or renaming an automation or script, you can set its description, category, labels, and areas in the same dialog.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

### Template fields in the automation and script editors
Version boundary: Changed in 2025.5

An action field that contains a template opens in a code editor. The other fields in that action remain editable in the visual editor.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### YAML paste in the automation and script editors
Version boundary: Added in 2025.5

Paste YAML directly into the visual editor to convert it into editable UI blocks. An automation paste can contain the whole automation or a single trigger, condition, or action.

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

### Blueprint usage counts
Version boundary: Added in 2025.12

The Blueprints panel shows how many automations and scripts use each blueprint.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Live inline template previews
Version boundary: Added in 2026.2

The template editor previews the rendered result as you type without a manual refresh.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Continue on error in the visual automation editor
Version boundary: Added in 2026.3

Open an action's three-dot menu and enable **Continue on error** to let subsequent actions run if that action fails. The editor marks the action row when the option is enabled.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### YAML and Jinja autocomplete
Version boundary: Added in 2026.5

Home Assistant's code editors offer context-aware YAML and Jinja autocomplete. Inside a template, suggestions include functions, filters, tests, and globals, as well as entity, device, area, floor, or label IDs according to the argument being edited.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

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

### Live testing for conditions inside actions
Version boundary: Changed in 2026.7

Live condition testing now covers conditions inside automation actions. The live indicator also works on mobile in the dashboard visibility editor.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Automation trace targets
Version boundary: Changed in 2026.9

An automation trace now lists the entities, devices, and areas each step targets in the same form as the automation editor.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Trace storage for automations without an ID
Version boundary: Changed in 2026.10.1

Home Assistant can store traces for automations without an ID.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Automation and script target exclusions
Version boundary: Added in 2026.11

Use **Exclude target** or put an `exclude` block inside `target` with the same target keys to exclude entities, devices, areas, floors, or labels. Triggers, conditions, and actions resolve the exclusions dynamically each time they run.

```yaml
action: light.turn_off
target:
  floor_id: ground_floor
  exclude:
    area_id: kitchen
```

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Links to exact runs in traces
Version boundary: Added in 2026.11

Use **View trace of** in a step's details or timeline to open the exact script or automation run it started, including individual repeat iterations and recursive script calls. Activity details also link each called script run to its own trace.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#follow-a-trace-into-the-script-it-called>

### Action history
Version boundary: Added in 2026.11

Use **Settings** > **Tools** > **Action history** to search past action calls by time and inspect their targets, cause, user, context ID, and data. You can copy the call data as YAML and open its trace when available.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#every-action-on-the-record>

## Triggers and conditions

- [Purpose-specific automations by default](breaking-changes.md#purpose-specific-automations-by-default)
- [Purpose-specific trigger and condition keys](breaking-changes.md#purpose-specific-trigger-and-condition-keys)
- [Signed sun and calendar trigger offsets](breaking-changes.md#signed-sun-and-calendar-trigger-offsets)

### Sentence-trigger input
Version boundary: Added in 2025.1

Automations using a sentence trigger can access the full conversation input.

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

### Discovery event for automations
Version boundary: Changed in 2025.5

Device discovery stops creating the `config_entry_discovery` persistent notification. Change automations that watched for that notification to trigger on `config_entry_discovered`.

```yaml
triggers:
  - trigger: event
    event_type: config_entry_discovered
```

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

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

### Weekday filtering in time triggers
Version boundary: Added in 2025.8

Select the days on the time trigger itself to restrict when it fires. For a weekday-only schedule, set the trigger time to 07:00 and select Monday through Friday in the trigger editor.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Templated webhook IDs
Version boundary: Added in 2025.10

An automation's webhook trigger can use a template for `webhook_id`.

```yaml
triggers:
  - trigger: webhook
    webhook_id: "{{ 'garage' ~ '-arrived' }}"
```

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

### Purpose-specific automation triggers and conditions
Version boundary: Added in 2025.12

The Labs preview adds triggers and conditions for domains such as Light, Climate, and Fan, plus a target-first picker for triggers, conditions, and actions that lets you browse by floor, area, and device. You can target labels or areas, so a trigger for any light turning on in an area follows changes to that area's devices.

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

### Purpose-specific calendar, person, and vacuum triggers
Version boundary: Added in 2026.2

The opt-in preview under **Settings** > **System** > **Labs** adds triggers for the start or end of a calendar event, a person arriving home or leaving home, and a vacuum returning to its dock.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Purpose-specific automation conditions
Version boundary: Added in 2026.2

The Labs preview adds conditions for alarm panels (armed home, away, night, or vacation, disarmed, or triggered), Assist satellites (idle, listening, processing, or responding), locks (locked, unlocked, open, or jammed), media players (on, off, playing, paused, or not playing), and people and device trackers (home or not home). Other checks cover fans, sirens, and switches (on or off), climate (on, off, heating, cooling, or drying), humidifiers (on, off, humidifying, or drying), and mowers and vacuums (docked, paused, returning, an error, and either mowing or cleaning depending on the device).

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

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

### Webhook `local_only` values
Version boundary: Changed in 2026.5

Webhook YAML requires a boolean `local_only` value. Replace values such as `1` and `"yes"` with `true` or `false`.

```yaml
triggers:
  - trigger: webhook
    webhook_id: example-local-hook
    local_only: true
```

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

### Labs trigger behavior options
Version boundary: Changed in 2026.6

In the opt-in purpose-specific trigger preview, `any` becomes `each`, `last` becomes `all`, and `each` is now the default. Re-select the behavior in the automation editor or replace the old values in YAML.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Labs zone triggers and conditions
Version boundary: Added in 2026.6

In the opt-in preview under **Settings** > **System** > **Labs**, trigger when a person or device tracker enters or leaves any configured zone or when the zone becomes occupied or empty. Conditions can check presence or absence in a zone and whether it is occupied or empty, and both triggers and conditions support **For**.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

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

### Button helper triggers
Version boundary: Changed in 2026.9

Button triggers can now fire from a press on a button helper as well as a physical button.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Golden hour, blue hour, and polar sun automations
Version boundary: Added in 2026.9

The Sun integration provides a condition and start and end triggers for each of golden hour, blue hour, midnight sun, and polar night. Golden and blue hour can be restricted to morning, evening, or either.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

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

### Radon thresholds in automations
Version boundary: Added in 2026.11

Use the `air_quality.radon_crossed_threshold` trigger for a radon threshold crossing or the `air_quality.is_radon_value` condition to check the current level.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Core update automation trigger
Version boundary: Added in 2026.11

The update trigger fires once Home Assistant has started after an update and provides the previous and current versions. It does not fire on ordinary restarts.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

## Actions, helpers, and groups

### Energy and power sensor units
Version boundary: Added in 2025.1

Energy sensors accept `mWh` and power sensors accept `mW`.

Source: <https://www.home-assistant.io/blog/2025/01/03/release-20251/>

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

### Energy-by-distance sensors
Version boundary: Added in 2025.3

The energy distance sensor device class supports `kWh/100mi`, `kWh/100km`, and `mi/kWh`, including conversion between those units.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Milliwatts for power number entities
Version boundary: Changed in 2025.3.3

Power number entities accept `mW` as a unit of measurement.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Media player search action
Version boundary: Added in 2025.5

Use `media_player.search_media` to search from an automation or script on a media player that supports search.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### History Stats windows that end in the past
Version boundary: Changed in 2025.5.3

`history_stats` handles sliding windows whose configured end time is before the current time.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Recorder statistics action
Version boundary: Added in 2025.6

Use `recorder.get_statistics` to query statistics directly from Recorder in an automation or script.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Default sensor display precision
Version boundary: Added in 2025.6

Sensor device classes now provide a default display precision.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Absolute humidity device class
Version boundary: Added in 2025.8

Absolute humidity is available as a device class for sensor and number entities.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### History Stats configuration preview
Version boundary: Added in 2025.8

The History Stats options flow includes a preview of the configured statistic.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Reordering group members
Version boundary: Added in 2025.8

When editing a group, you can change the order of its member entities.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Cubic meters per minute
Version boundary: Added in 2025.9

Home Assistant supports `m³/min` as a volume flow rate unit.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Bayesian setup in the UI
Version boundary: Added in 2025.9

You can set up the Bayesian integration from the Home Assistant UI.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Encoding of units containing μ
Version boundary: Changed in 2025.9

The encoding changes for `μSv/h` in Aranet, `μmol/s⋅m²` in FYTA, and the units `μS/cm`, `μV`, `μg/ft³`, `μg/m³`, `μg`, and `μs`. Consumers of affected sensor state data, including InfluxDB exports, see different unit strings.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### Additional volume, speed, and pressure units
Version boundary: Added in 2025.10

Supported units now include `MCF` for volume (1,000 cubic feet), `m/min` for speed sensors, and `inH₂O` for pressure.

Source: <https://www.home-assistant.io/blog/2025/10/01/release-202510/>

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

### Climate state reproduction with an unset temperature
Version boundary: Changed in 2025.11.2

Home Assistant can reproduce a climate entity’s state when its target temperature is `None`.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### SQL query templates
Version boundary: Added in 2025.12

The SQL integration accepts templates in queries.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Gallons per day for volume flow rate
Version boundary: Added in 2026.1

Volume flow rate sensors can use gallons per day.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Parts per billion for sulfur dioxide
Version boundary: Added in 2026.2

Sulfur dioxide sensors and number entities can use `ppb` as their unit of measurement.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Vacuum area cleaning
Version boundary: Added in 2026.3

In a supported Matter, Ecovacs, or Roborock vacuum's entity settings, use **Map vacuum segments to areas** to match its detected segments to Home Assistant areas. Then use **Clean area** (`vacuum.clean_area`) to send the vacuum to one or more mapped areas. A change to the vacuum's segments raises a Repair so you can update the mapping. Voice commands for area cleaning are unavailable in this release.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Webhook helper reconfiguration
Version boundary: Added in 2026.3

The webhook helper supports reconfiguration.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Shell command reload
Version boundary: Added in 2026.5

Use the Shell command integration's reload action to read updated YAML configuration while Home Assistant is running.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Frequency and current sensor units
Version boundary: Added in 2026.5

Frequency sensors support units from `mHz` through `GHz` with automatic conversion, and electric current sensors support `µA`.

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

### Running timer duration
Version boundary: Added in 2026.7

Edit a running timer's duration directly from its dialog, without cancelling the timer.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Projector media player device class
Version boundary: Added in 2026.7

Media players can use the `projector` device class, which is also surfaced through Google Assistant, HomeKit, and SmartThings.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Proximity matching for trackers with zone lists
Version boundary: Changed in 2026.7.1

Proximity uses `in_zones` when matching trackers that provide that attribute.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Radon device class
Version boundary: Added in 2026.8

Sensor and number entities can now use the radon device class.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Persistent notification update type
Version boundary: Changed in 2026.9

Updating an existing persistent notification now produces `update_type: updated` instead of `update_type: added`. If an automation needs to catch both creation and edits, have it match both values.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Cover action speed
Version boundary: Added in 2026.9

The open, close, and set position actions for covers accept an optional speed parameter on covers that support multiple speeds.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Local to-do list storage
Version boundary: Changed in 2026.9.2

Local to-do explicitly uses UTF-8 for `.ics` storage. During setup, it repairs malformed `.ics` files with CRLF line endings.

Source: <https://github.com/home-assistant/core/releases/tag/2026.9.2>

### Shell template repairs for static commands
Version boundary: Changed in 2026.10.1

Static `command_line` commands no longer raise the erroneous shell template repair.

Source: <https://github.com/home-assistant/core/releases/tag/2026.10.1>

### Input text pattern validation
Version boundary: Changed in 2026.11.2

`input_text.set_value` rejects values that violate the helper's configured pattern.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

### Energy and volume totals from power and flow sensors
Version boundary: Added in 2026.11

When saving an individual device, solar panel, or whole-home consumption source that only has a power sensor, the Energy dashboard offers to derive an energy sensor or reuse one previously derived from the same source. It can similarly derive gas or water totals from a flow-rate sensor.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Delete statistics for a time range
Version boundary: Added in 2026.11

In **Settings** > **Tools** > **Statistics**, choose a statistic's delete option, select a date range, and preview the readings before deleting them. Use this to remove bad measurements while retaining the rest of the statistic's history.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/#remove-bad-readings-from-your-history>

## Template expressions and variables

### Template functions for lists, dictionaries, and entity lookup
Version boundary: Added in 2025.4

Use `combine` to merge dictionaries, `flatten` to flatten a list of lists, `shuffle` to randomize item order, and `difference`, `intersect`, `symmetric_difference`, and `union` for list set operations. Templates also gain `floor_entities` to retrieve entities associated with a floor, `typeof` for type inspection, and `md5`, `sha1`, `sha256`, and `sha512` for hashing.

```jinja
{{ floor_entities('upstairs') }}
```

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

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

### Hex and Base64 template filters
Version boundary: Added in 2025.6

Use `from_hex` to decode hex text to bytes. The `base64_encode` filter now accepts bytes as well as strings.

```jinja
{{ '4869' | from_hex | base64_encode }}
```

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Label descriptions in templates
Version boundary: Added in 2025.7

Use the `label_description` template method to retrieve the description of a label.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Template math functions
Version boundary: Added in 2025.12

Templates can use `clamp` to constrain a number to a range, `wrap` to wrap it within a range, and `remap` to convert it from one range to another.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Active issues in templates
Version boundary: Changed in 2025.12

`{{ issues() }}` now returns only active issues.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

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

### Config entry enum values in templates
Version boundary: Changed in 2026.6.3

When a config entry attribute is an enum, `config_entry_attr` returns the enum's value.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Template errors in traces
Version boundary: Changed in 2026.7

Automation and script traces now always include template errors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Template tool split view
Version boundary: Changed in 2026.8

In **Tools**, drag the divider between the template editor and its result to resize them. Choose a side-by-side or stacked layout, and Home Assistant remembers your choice.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

## Template entities

- [Legacy template migration](breaking-changes.md#legacy-template-migration)
- [Legacy template platform syntax](breaking-changes.md#legacy-template-platform-syntax)

### Modern YAML for template lights and switches
Version boundary: Added in 2025.4

Template lights and switches now support the Template integration's modern YAML format.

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

### Template entity options and triggers
Version boundary: Added in 2025.7

Variables, icons, and pictures work across all compatible Template platforms. Trigger-based templates can now define alarm control panels, locks, vacuums, and fans.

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

### Template fan error and unknown states
Version boundary: Changed in 2026.3

A syntax error in the `state` template now makes the fan `unavailable`, and a `state` template that returns `None` makes it `unknown`. A syntax error in the `percentage` template yields `None` for the percentage attribute.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Template vacuum segments
Version boundary: Added in 2026.5

Template vacuums can expose their room segments and a `clean_segment` action so they can be used in the vacuum dialog's **Clean by area** view.

Source: <https://www.home-assistant.io/blog/2026/05/06/release-20265/>

### Template device trackers
Version boundary: Added in 2026.6

The Template integration supports device tracker entities as a replacement for the deprecated `device_tracker.see` action.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Template light xy color
Version boundary: Added in 2026.7

Template lights can expose and control xy colors.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Template entity state restoration
Version boundary: Changed in 2026.8

Template fans, covers, and device trackers restore their previous state after a restart.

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

### New Template entity types and cover speed
Version boundary: Added in 2026.11

The Template integration can create water heater and media player entities. Template covers can report and set their speed.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>

### Trigger variables in template entities
Version boundary: Added in 2026.11

Trigger-based template entities can read variables provided by the trigger that fired.

Source: <https://www.home-assistant.io/blog/2026/11/04/release-202611/>
