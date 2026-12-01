# Automations, Templates, Assist, and AI

Guidance is grouped by task. Parenthesized labels attribute the source batch; changes from different releases keep their version-specific scope.

## Contents

- [Assist, conversation agents and AI tasks](#assist-conversation-agents-and-ai-tasks)

- [Blueprints and selectors](#blueprints-and-selectors)

- [Editing and debugging automations](#editing-and-debugging-automations)

- [Templates, variables and helpers](#templates-variables-and-helpers)

- [Triggers, conditions and actions](#triggers-conditions-and-actions)

## Assist, conversation agents and AI tasks

### AI conversation debugging

(2025.12) Open the debug interface in the voice assistant configuration panel to inspect the system prompt and tool calls for an AI conversation. [Conversation debugging](https://www.home-assistant.io/blog/2025/12/03/release-202512/#get-insight-into-your-ai-conversations)

### AI suggestions when saving automations and scripts

(2025.8) Set a default AI Task entity and enable **AI suggestions** to show **Suggest with AI** in the save dialog for names, descriptions, categories, and labels. The request sends the full automation or script, existing automation and script names, and labels to the configured AI. [AI suggestions](https://www.home-assistant.io/blog/2025/08/06/release-20258/#work-faster-with-suggest-with-ai-buttons)

### AI Task image generation

(2025.10) Call `ai_task.generate_image` with an image-capable AI Task entity and optionally attach source media to transform. In later actions, use `{{ generated.url }}` for the generated image path and prepend your Home Assistant base URL when an absolute URL is needed. [AI Task image generation](https://www.home-assistant.io/blog/2025/10/01/release-202510/#ai-task---draw-me-a-sheep)

```yaml
actions:
  - action: ai_task.generate_image
    data:
      entity_id: ai_task.image_generator
      task_name: Garden illustration
      instructions: Draw a watercolor of a herb garden.
    response_variable: generated
```

### AI Task support for `anthropic`

(2025.12-update-2) The `anthropic` integration can now provide an AI Task entity for use in automations and scripts. [Integration](https://www.home-assistant.io/integrations/anthropic)

### Analog phone calls from Assist

(2025.2) Target an analog phone configured as an Assist satellite with `assist_satellite.announce` to call it and play a message when someone answers. With an LLM-based conversation agent, `assist_satellite.start_conversation` can call the phone, speak the opening message, and listen for a response.

### Ask a question from an Assist automation

(2025.7) Use `assist_satellite.ask_question` with expected sentences so the local Speech-to-Phrase pipeline can recognize the replies. Set `response_variable` to branch on the matched answer's `id` and use any captured `slots` in later actions. [Ask Question](https://www.home-assistant.io/blog/2025/07/02/release-20257/#let-assist-ask-the-questions)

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
  - condition: template
    value_template: "{{ answer.id == 'genre' }}"
  - action: music_assistant.play_media
    target:
      entity_id: media_player.living_room_speakers
    data:
      media_id: "My {{ answer.slots.genre }} playlist"
      media_type: playlist
```

### Assist in quick search

(2026.8-2) Start an Assist command directly from quick search. [Assist in quick search](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

### Assist response details

(2026.4) In the desktop web Assist dialog, expand **Show details** on an AI agent's response to inspect its thinking steps, tool calls, arguments, and results. [Assist response details](https://www.home-assistant.io/blog/2026/04/01/release-20264/#what-is-an-ai-powered-assist-thinking)

### Assist yes/no blueprint

(2025.7-update-2) Import the release’s blueprint to run different actions for a yes or no answer from an Assist satellite. It includes alternate replies such as “Make it so” and “Let’s not.” [Import the blueprint](https://my.home-assistant.io/redirect/blueprint_import?blueprint_url=https%3A%2F%2Fwww.home-assistant.io%2Fblueprints%2Fblog%2F2025-07%2Fask_yes_no_question.yaml)

### Assistant troubleshooting tools and permissions

(2026-11-home-assistant-documentation) An administrator can attach an LLM API to a conversation agent or MCP server to enable diagnostics and actions, including searching action definitions, calling actions, and reloading integrations. System log access requires administrator privileges, the MCP server can expose read-only tools, and only the user who started a conversation can continue it. [Troubleshooting tools](https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot)

### Built-in Assist voice commands

(2025.9) The default conversation agent supports fuzzy intent matching for English. Built-in intents also let you adjust active media players’ volume and set fan speeds. [Assist changes](https://www.home-assistant.io/blog/2025/09/03/release-20259/#other-noteworthy-changes)

### Calendar access for conversation agents

(2025.2) Expose calendar entities to Assist so an LLM-based conversation agent can retrieve today's and this week's events.

### Cloud speech-to-text preview

(2026.9) Cloud subscribers can enable the new speech-to-text engine in **Settings > System > Labs**. [Speech-to-text preview](https://www.home-assistant.io/blog/2026/09/02/release-20269/#test-the-new-voice-processing)

### Cloud text-to-speech styles

(2025.5) Home Assistant Cloud text-to-speech offers voice variants with styles such as friendly, angry, sad, or whisper. Available variants depend on the language and voice. [Voice variants](https://www.home-assistant.io/blog/2025/05/07/release-20255/#lots-of-new-text-to-speech-voice-variants-for-home-assistant-cloud-subscribers)

### Complete shopping list items with Assist

(2025.7) Ask Assist to check off or mark a named shopping list item as complete. [Shopping list intent](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

### Continued LLM conversations in Assist

(2025.4) When a supported LLM asks a question, Assist continues listening for the reply without another wake word.

### Conversation agents through LiteLLM and llama.cpp

(2026.8) Connect a LiteLLM proxy to create one conversation agent per configured model. The llama.cpp integration can connect to a local llama.cpp server or another OpenAI-compatible endpoint, with separate model and instructions per agent. [LiteLLM](https://www.home-assistant.io/integrations/litellm) · [llama.cpp](https://www.home-assistant.io/integrations/llama_cpp)

### Conversation fallback history

(2025.2) The default conversation agent and its LLM fallback now share command history. A follow-up handled by the fallback can refer to a command handled locally earlier in the conversation.

### Conversation reasoning effort

(2026.1-update-2) Set reasoning effort to `xhigh` in the `openai_conversation` integration for models that support it. [Conversation integration](https://www.home-assistant.io/integrations/openai_conversation)

### Date and time values in conversation tool results

(2026.2) Starting in 2026.2.2, Google Generative AI handles JSON serialization of `datetime` objects in tool results. The OpenAI, Ollama, OpenRouter, and Cloud conversation integrations handle serialization of `time` objects in tool results. [2026.2.2 notes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#202622---february-13)

### Default Assist exposure

(2025.1) Use the toggle in Voice Assistant settings to control whether newly added entities are exposed to Assist by default.

### ElevenLabs speech-to-text

(2025.11) ElevenLabs can now provide speech-to-text for a Home Assistant voice pipeline. [ElevenLabs](https://www.home-assistant.io/integrations/elevenlabs)

### Experimental Android wake words

(2026.3) Enable **Wake word detection** under **Settings > Companion App > Assist for Android** and choose **Okay Nabu**, **Hey Jarvis**, or **Hey Mycroft** to open Assist even on a locked phone. Detection runs on the phone and can be started or stopped from automations using Companion App notification commands. [Android wake words](https://www.home-assistant.io/blog/2026/03/04/release-20263/#wake-word-detection-on-your-android-phone-experimental) · [Notification commands](https://companion.home-assistant.io/docs/notifications/notification-commands#wake-word-detection)

### Fish Audio text-to-speech

(2026.1-update-2) Use the Fish Audio integration to generate speech from text in Home Assistant. [Fish Audio](https://www.home-assistant.io/integrations/fish_audio)

### Gemma support in Google Generative AI

(2025.5-update-2) Starting in 2025.5.3, the Google Generative AI integration works with Gemma models. [Gemma compatibility](https://github.com/home-assistant/core/pull/145479)

### Google Assistant SDK text commands

(2025.10-update-2) The `google_assistant_sdk.send_text_command` action is available again in 2025.10.2. [Text command action](https://github.com/home-assistant/core/pull/153735)

### Google Assistant stop commands for covers and valves

(2025.12) Starting in 2025.12.4, Google Assistant treats a cover or valve with an assumed state or a reported position as running so it accepts stop commands. [Cover and valve stop commands](https://github.com/home-assistant/core/pull/158919)

### Google Assistant vacuum room commands

(2026.7) You can ask Google Assistant to send a supported robot vacuum to clean a specific room. [Vacuum room commands](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Google Generative AI default and text-to-speech

(2025.7) The integration now defaults to Gemini 2.5 Flash. Its text-to-speech support accepts delivery instructions in the prompt, such as asking the voice to speak cheerfully. [Google Generative AI changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Home Assistant update trigger

(2026-11-home-assistant-documentation) Use the new update trigger to run an automation at the first startup after a Home Assistant update. It supplies both the previous and current versions. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

### In-area Assist confirmations

(2025.10) Built-in Assist plays a short beep in place of its spoken confirmation when all effects of a command are in the satellite's area. AI-enabled assistants still give spoken responses. [Assist confirmations](https://www.home-assistant.io/blog/2025/10/01/release-202510/#beep-boop)

### KNX assistant tools

(2026-11-home-assistant-documentation) Attach the KNX LLM API to a conversation agent or MCP server to expose tools for the telegram store, project file, and data point types. [KNX tools](https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot)

### Lawn mower voice commands

(2025.10) Exposed lawn mower entities now support Assist intents to start mowing and return to the dock. [Release notes](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes)

### Object selectors in structured AI Task output

(2025.8-update-2) Use 2025.8.3 or later when defining a structured output field with an object selector for an AI Task from the `openai_conversation` integration. [Object selector conversion fix](https://github.com/home-assistant/core/pull/150916)

### Ollama thinking option

(2025.7) Set the Ollama integration's `think` option to control whether the model uses thinking mode. [Ollama changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### OpenAI content generation action

(2025.4) Use the OpenAI conversation integration's new content generation action from an automation or script. [OpenAI conversation](https://www.home-assistant.io/integrations/openai_conversation)

### Reasoning settings by model generation

(2026.9) The `google_generative_ai_conversation` integration offers a thinking budget for the 2.5 series and a thinking level for the 3 series. [Reasoning settings](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

### Removing to-do items through Assist

(2026.3) Ask Assist to remove a named item from a to-do list using the new remove-item intent. [Assist changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

### Source image attachments for AI Task

(2025.10-update-2) In the image-generation action's `data`, set `attachments` to a media source ID and its MIME type. [Doorbell automation example](https://www.home-assistant.io/blog/2025/10/01/release-202510/#ai-task---draw-me-a-sheep)

```yaml
attachments:
  media_content_id: media-source://media_source/local/doorbell_test.png
  media_content_type: image/png
```

### Start an Assist conversation on ESPHome satellites

(2025.4) With an LLM conversation agent, target an ESPHome Assist satellite with `assist_satellite.start_conversation` to speak a prompt from an automation and listen for the reply. The satellite can play a custom sound before speaking the prompt.

### Streaming Assist text chat

(2025.3) Assist text chat now displays responses from an LLM conversation agent as they arrive. Commands can execute while the agent is still generating the reply.

### Streaming Cloud text-to-speech

(2025.8) Home Assistant Cloud voices can begin speaking an Assist reply while the conversation agent is still generating it. [Cloud voice streaming](https://www.home-assistant.io/blog/2025/08/06/release-20258/#streaming-text-to-speech-for-home-assistant-cloud)

### Structured AI Task output

(2025.8) Add an **AI Task** sub-entry to a supported AI integration to call `ai_task.generate_data` from automations, scripts, or template entities, with optional camera or file attachments. For structured output, declare selector fields under `structure` and read them from the response’s `data` object, as in this example using the default AI Task entity set in **Settings > System > General**. [AI Task](https://www.home-assistant.io/blog/2025/08/06/release-20258/#integrate-ai-into-your-workflow-using-ai-task)

```yaml
template:
  - triggers:
      - trigger: time_pattern
        minutes: "/5"
    actions:
      - action: ai_task.generate_data
        data:
          task_name: Count birds
          instructions: Count the birds visible in the camera image.
          structure:
            birds:
              selector:
                number:
          attachments:
            media_content_id: media-source://camera/camera.chicken_coop
            media_content_type: image/jpeg
        response_variable: result
    sensor:
      - name: Coop bird count
        state: "{{ result.data.birds }}"
```

### Thermostat targets from voice

(2025.2) “Set the temperature to 19 degrees” sets the target temperature and can resolve a thermostat from the satellite's area or floor. Name the device in the request to target it explicitly.

### Time values in conversation tool results

(2026.1-update-2) Starting in 2026.1.1, tool results sent to `anthropic` can include time objects. Home Assistant serializes these values as JSON. [Time serialization](https://github.com/home-assistant/core/pull/160459)

### To-do lists in Assist

(2025.5) With a tool-capable conversation agent, Assist can fetch to-do list items for voice and chat requests. [To-do list tool](https://www.home-assistant.io/blog/2025/05/07/release-20255/#noteworthy-improvements-to-existing-integrations)

### Two wake words per voice satellite

(2025.10) Configure a second wake word and its Assist pipeline on a supported ESPHome voice satellite. Assigning a different pipeline to each wake word lets a single satellite serve two languages or offer both local and cloud Assist. [Wake words](https://www.home-assistant.io/blog/2025/10/01/release-202510/#hello-hola)

### Voice broadcasts

(2025.2) Say “Broadcast it is time for dinner” to relay the message to the other voice assistants in the home. Intent availability depends on the configured language.

### Voice commands for vacuum areas

(2026.4) Ask Assist to “clean the kitchen” to send a supported vacuum to that area once the vacuum's segments are mapped to Home Assistant areas. [Voice area cleaning](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

### Wake-word response across Android and voice satellites

(2026.3-update-2) When a wake word is detected by more than one device, only the fastest responds. This applies both to multiple Android phones and to Android phones used alongside voice satellites. [Android wake words](https://www.home-assistant.io/blog/2026/03/04/release-20263/#wake-word-detection-on-your-android-phone-experimental)

### Web search in conversation agents

(2025.4) The OpenAI and Google AI conversation integrations can use web search. Starting in 2025.4.1, enabling Google Search depends on Assist availability. [Google Search option change](https://github.com/home-assistant/core/pull/141712)

## Blueprints and selectors

### Area selector ordering

(2026.3) Starting in 2026.3.2, area selectors support reordering selected areas. [Area selector change](https://github.com/home-assistant/core/pull/165211)

### Blueprint device selector model ID

(2025.4) Filter a blueprint's device selector by model ID when it should only offer a specific device model. [Device selector](https://www.home-assistant.io/docs/blueprint/selectors/#device-selector)

### Blueprint usage counts

(2025.12-update-2) The Blueprints panel shows how many automations and scripts use each blueprint. [Blueprint usage](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

### Conditional setup and blueprint inputs

(2026-11-home-assistant-documentation) Integration forms and blueprints can conditionally show a field based on an earlier answer, and blueprints can apply the condition to a whole input section. Hidden fields are optional and their values are discarded. [2026.11 release notes](https://www.home-assistant.io/blog/2026/11/04/release-202611/)

### Object selector fields and multiple objects

(2025.7) An object selector in a blueprint or integration can now expose individual fields and allow selection of multiple objects. [Object selector changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

## Editing and debugging automations

### Adding automation building blocks

(2025.11) Use the same add dialog for triggers, conditions, and actions. Open its second tab to insert building blocks such as repeats or branches. [Automation add dialog](https://www.home-assistant.io/blog/2025/11/05/release-202511/#a-brand-new-way-to-add-triggers-conditions-and-actions-in-your-automations)

### Automation and script metadata

(2025.1) Set the description, category, labels, and areas from the dialog when creating or renaming an automation or script.

### Automation editor clipboard and undo

(2025.10) Select a trigger, condition, or action and press Ctrl+V to paste a copied block directly below it. Use Ctrl+Z and Ctrl+Y to undo or redo edits, with up to 75 undo steps. [Automation editor](https://www.home-assistant.io/blog/2025/10/01/release-202510/#automation-editor)

### Automation editor sidebar

(2025.9) Select a trigger, condition, or action to edit its settings in the right sidebar while keeping the automation visible. On small screens the editor uses a resizable bottom sheet, and mobile editing now supports drag and drop. [Automation editor](https://www.home-assistant.io/blog/2025/09/03/release-20259/#automation-editor-sidebar)

### Automation step notes

(2026.6) Use **Notes** in the sidebar for a trigger, condition, action, option, or script field to store an explanation alongside its name. Notes are retained when duplicating, exporting, or sharing the automation as a blueprint. [Automation notes](https://www.home-assistant.io/blog/2026/06/03/release-20266/#add-notes-to-any-step-in-your-automation)

### Continue on error in the visual editor

(2026.3) Choose **Continue on error** from an action’s three-dot menu to let later actions run if that action fails. The editor marks each action with the option enabled. [Automation editor](https://www.home-assistant.io/blog/2026/03/04/release-20263/#continue-on-error-in-the-automation-editor)

### Label filtering in configuration tables

(2026.6-update-2) Filter the Helpers, Automations, Scenes, and Scripts tables by label from their search bars. [Label filters](https://www.home-assistant.io/blog/2026/06/03/release-20266/#other-noteworthy-changes)

### Live condition results

(2026.6) Condition icons in the automation editor and dashboard visibility settings show live pass, fail, unevaluated, and configuration-error states. Hover over the indicator to see the result or error details. [Live condition tests](https://www.home-assistant.io/blog/2026/06/03/release-20266/#see-at-a-glance-which-conditions-pass)

### Paste YAML into the visual editor

(2025.5) Paste a full automation or a YAML snippet for a trigger, condition, or action directly into the visual editor to convert it to editable UI blocks. [Pasting YAML](https://www.home-assistant.io/blog/2025/05/07/release-20255/#pasting-automations-and-scripts-yaml-directly-into-the-ui)

### Repeat blocks in the visual editor

(2025.10) Choose **Repeat multiple times**, **Repeat until**, **Repeat while**, or **Repeat for each** when adding a repeat action. **Repeat until** checks the condition after each run and **Repeat while** checks it before each run. [Repeat blocks](https://www.home-assistant.io/blog/2025/10/01/release-202510/#repeat-repeat-repeat-repeat)

### Target counts on automation rows

(2026.6) Device, area, floor, and label pills in the automation editor show how many entities each target expands to after any domain or device-class filtering. Select a pill to inspect the matching entities from the row. [Target counts](https://www.home-assistant.io/blog/2026/06/03/release-20266/#see-exactly-how-many-things-an-automation-targets)

### Targets in automation traces

(core-changelogs) Open a trace step to see the entities, devices, and areas it targeted in a dedicated display. [Automation traces](https://www.home-assistant.io/changelogs/#other-noteworthy-changes)

### Traces for nested runs

(2026-11-home-assistant-documentation) From a trace’s step details or timeline, use **View trace of** to open the exact script or automation run that the step called, including individual repeat iterations. Activity details also link to each called script run separately. [Nested traces](https://www.home-assistant.io/blog/2026/11/04/release-202611/#follow-a-trace-into-the-script-it-called) · [Activity details](https://www.home-assistant.io/blog/2026/11/04/release-202611/#every-action-on-the-record)

## Templates, variables and helpers

### Active issues in templates

(2025.12) `issues()` now returns only active issues. Counts and checks based on it exclude fixed issues. [Issue filtering](https://github.com/home-assistant/core/pull/156274)

### Automation and script variable scope

(2025.3) The `wait` variable and variables set through `response_variable` now propagate to enclosing scopes even when the inner sequence contains a `variables` action. Response variables from `parallel` branches also propagate to the enclosing scope, so check for names that your automation or script previously treated as local.

### Clearing the IMAP event template

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.3, clearing the IMAP integration's custom-data event template resets the option and stops applying the saved template. [IMAP template reset](https://github.com/home-assistant/core/pull/182377)

### Default entity IDs in template YAML

(2025.9) All entity types using modern `template` YAML now let you set their default entity ID in the configuration. [Template integration](https://www.home-assistant.io/integrations/template/)

### Deprecated device config entry attributes in templates

(2026-10-home-assistant-core-release-notes) Core 2026.10.1 preserves template access to deprecated device config entry attributes. Existing templates using those attributes continue to work after upgrading to this patch. [Template compatibility](https://github.com/home-assistant/core/pull/185361)

### Device names in templates

(2025.5) Use `device_name` to resolve the name of a Home Assistant device in a template. [Template additions](https://www.home-assistant.io/blog/2025/05/07/release-20255/#other-noteworthy-changes)

### Entity names in templates

(2026.4) Use `entity_name` to retrieve an entity's name for display when composing it with device or area names. [Template additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```jinja
{{ entity_name('sensor.kitchen_temperature') }}
```

### Enum values in config entry templates

(2026.6) Starting in 2026.6.3, `config_entry_attr()` returns an enum's value for enum attributes. [Template return values](https://github.com/home-assistant/core/pull/173554)

### Floor and area aliases in templates

(2025.5) `floor_id()` and `area_id()` now resolve aliases as well as names, so a template can pass the configured alias to either lookup. [Template additions](https://www.home-assistant.io/blog/2025/05/07/release-20255/#other-noteworthy-changes)

### Hex decoding and base64 encoding

(2025.6) Use `from_hex` to decode hex into bytes. `base64_encode` accepts bytes as well as strings, so `{{ '48656c6c6f' | from_hex | base64_encode }}` returns `SGVsbG8=`. [Template filter changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Legacy template configuration migration

(2025.12) Legacy template platforms are deprecated. 2025.12.1 corrects migration errors and a missing template key in the repair. 2025.12.2 fixes migration of the legacy `entity_id` field and support for multiple top-level template configuration sections. [2025.12.1 migration fixes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#2025121---december-5) · [2025.12.2 template fixes](https://www.home-assistant.io/blog/2025/12/03/release-202512/#2025122---december-8)

### Modern template cover YAML

(2025.5) Define covers under a `cover:` entry in the top-level `template:` integration. [Template integration](https://www.home-assistant.io/integrations/template/)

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

### Modern template entities and triggered covers

(2025.6) The top-level `template:` integration now accepts `fan:`, `lock:`, `alarm_control_panel:`, and `vacuum:` entries. Covers now also support trigger-based updates by sharing a template block with `triggers:`. [Template changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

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

### Modern YAML for template lights and switches

(2025.4) Define template lights and switches under the top-level `template:` integration using a `light:` or `switch:` entry. [Template integration](https://www.home-assistant.io/integrations/template)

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

### MQTT publish templates and empty payloads

(2025.2) Replace `topic_template` and `payload_template` with `topic` and `payload`, which accept templates in automations and scripts. Starting with 2025.2.1, omitting `payload` sends an empty payload.

```yaml
actions:
  - action: mqtt.publish
    data:
      topic: "home/living_room/temperature"
      payload: "{{ states('sensor.living_room_temperature') }}"
```

### New template functions

(2025.4) Use `floor_entities('upstairs')` to retrieve a floor's entities. Templates also support `combine` for dictionaries, `flatten` and `shuffle` for lists, `difference`, `intersect`, `symmetric_difference`, and `union` for set operations, `typeof` for type inspection, and `md5`, `sha1`, `sha256`, and `sha512` for hashing. [Templating reference](https://www.home-assistant.io/docs/configuration/templating/)

### Read label descriptions in templates

(2025.7) Use `{{ label_description('Kitchen') }}` to read the description of the Kitchen label. [Label description lookup](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

### REST commands with digest authentication and templated hosts

(2026.7-update-2) Use 2026.7.2 or later when a `rest_command` combines digest authentication with a templated host in its URL. [REST command digest authentication](https://github.com/home-assistant/core/pull/176155)

### Shorthand template conditions in choose branches

(2026.5-update-2) Version 2026.5.3 fixes a crash affecting all automations when a `choose` branch uses a shorthand template condition. [Shorthand template condition fix](https://github.com/home-assistant/core/pull/171018)

### SQL query templates

(2025.12) The SQL integration accepts templates in the query itself, so the SQL can use values from Home Assistant. [SQL integration](https://www.home-assistant.io/integrations/sql)

```sql
SELECT {{ states('sensor.example') | int(0) }} AS value
```

### Template device trackers

(2026.6) The Template integration now supports the `device_tracker` platform as a migration target for automations that use the deprecated `device_tracker.see` action. [Template platform addition](https://www.home-assistant.io/blog/2026/06/03/release-20266/#noteworthy-improvements-to-existing-integrations)

### Template entity attributes and conditions

(2026.9) Template the entire `attributes` mapping. Custom attributes are also available on template alarm control panels, buttons, covers, device trackers, fans, images, lights, locks, numbers, selects, switches, updates, and weather entities. A trigger-based template entity can define its own `conditions` to gate all updates to that entity. [Template options](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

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

### Template entity setup in the UI

(2025.8) Set up template covers, fans, lights, locks, and vacuums through the UI and configure availability templates for all platforms available there. Alarm control panels and selects now have a preview entity during setup. [Template entity setup](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes)

### Template entity state restoration

(2026.8) Template fans, covers, and device trackers now restore their previous state after a restart. [Template state restoration](https://www.home-assistant.io/changelogs/#and-a-few-more)

### Template entity states and optimistic mode

(2025.8) Trigger-based numeric template sensors can report `unknown`, and template locks can report `opening`. YAML optimistic modes now cover template alarm control panels, fans, lights, locks, switches, and vacuums, with explicit `optimistic: false` handled correctly starting in 2025.8.2. [Template entity changes](https://www.home-assistant.io/blog/2025/08/06/release-20258/#other-noteworthy-changes) · [Optimistic mode fix](https://github.com/home-assistant/core/pull/150421)

### Template errors in traces

(2026.7) Automation and script traces now always include template errors. [Trace errors](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Template event and update entities

(2025.9) The Template integration can now define event and update entities. [Event entities](https://www.home-assistant.io/integrations/template#event) · [Update entities](https://www.home-assistant.io/integrations/template#update)

### Template light xy color

(2026.7) Template lights can now expose and control color in xy coordinates. [Template light color](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Template platform options and triggers

(2025.7) Compatible template platforms now support variables, icons, and pictures. A `template:` block with `triggers:` can now declare `alarm_control_panel:`, `lock:`, `vacuum:`, and `fan:` entities. [Template platform changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

### Template platforms and trigger variables

(2026-11-home-assistant-documentation) Template now supports water heater and media player entities, and template covers can report and set movement speed. Trigger-based template entities can use variables defined on their triggers. [Template integration](https://www.home-assistant.io/integrations/template/)

### Template range functions

(2025.12) Templates now have `clamp` to constrain a number to a range, `wrap` to cycle a number within a range, and `remap` to map a number between ranges. [Template functions](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

### Template timing with multiple triggers

(2025.10-update-2) Starting in 2025.10.2, `delay_on` and `auto_off` work with multiple triggers. [Template timing](https://github.com/home-assistant/core/pull/153839)

### Templated webhook IDs

(2025.10) Webhook triggers now accept a template for `webhook_id`. [Webhook triggers](https://www.home-assistant.io/docs/automation/trigger/#webhook-trigger)

```yaml
triggers:
  - trigger: webhook
    webhook_id: "{{ 'front_door' ~ '_button' }}"
```

### Templates in the visual action editor

(2025.5) In an automation or script action, fields containing templates now use a code editor while other fields remain editable through their usual visual controls. [Template fields](https://www.home-assistant.io/blog/2025/05/07/release-20255/#improved-ui-experience-when-using-templates-in-automations--scripts)

### Translated attribute values in templates

(2026.4) Use `state_attr_translated` for display text such as a climate entity's current HVAC action. [Template additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

```jinja
{{ state_attr_translated('climate.living_room', 'hvac_action') }}
```

### Trigger variables in duration templates

(2025.6) A trigger’s `for` template can now use values declared in `trigger_variables`. [Trigger changes](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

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

### Trigger-based template switches and lights

(2025.5) A `template:` item with a `triggers:` list can now declare `switch:` or `light:` entities. Their templates update when the configured triggers fire. [Template integration](https://www.home-assistant.io/integrations/template/)

### Variable assignment across automation and script scopes

(2025.4) A nested `variables` action updates an existing variable in its enclosing scope. A name that has yet to be defined is created in the top-level run scope, so rename variables that previously relied on separate scopes. [Variable scope change](https://github.com/home-assistant/core/pull/141114)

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

### YAML and template autocomplete

(2026.5) The YAML and Jinja editors now offer contextual completions. In Jinja, Home Assistant suggests its functions, filters and tests, and offers matching entity, device, area, floor, or label IDs inside supported function arguments. [Editor autocomplete](https://www.home-assistant.io/blog/2026/05/06/release-20265/#smarter-code-editors-with-autocomplete)

### YAML and template editor toolbar

(2025.10) Use the toolbar to undo or redo edits and copy the editor contents. [Editor toolbar](https://www.home-assistant.io/blog/2025/10/01/release-202510/#template--yaml-editors-get-a-toolbar)

## Triggers, conditions and actions

### Automation block menus

(2025.10-update-2) Open a block's ⋮ menu directly in the main automation editor to test a condition or run an action. The settings sidebar can also be resized to fit wider fields. [Block menus](https://www.home-assistant.io/blog/2025/10/01/release-202510/#the-overflow-menu-is-back) · [Sidebar sizing](https://www.home-assistant.io/blog/2025/10/01/release-202510/#the-sidebar-is-resizable)

### Automation target picker

(2025.11) The target picker shows device and area context for entities and counts how many entities an action will affect. Expand a floor, area, or device to inspect the included entities before using it as a target. [Target picker](https://www.home-assistant.io/blog/2025/11/05/release-202511/#a-brand-new-target-picker)

### Bayesian helper setup

(2025.9) Create Bayesian sensors through the Home Assistant UI. [Bayesian](https://www.home-assistant.io/integrations/bayesian)

### Button helper triggers

(2026.9) Use a button-press trigger with a button helper to start an automation when the helper is pressed. [Button triggers](https://www.home-assistant.io/blog/2026/09/02/release-20269/#other-noteworthy-changes)

### Cross-domain automation triggers and conditions

(2026.4) In the Labs preview, Door, Garage door, Gate, and Window work with both binary sensors and covers, and Motion works with binary sensors and event entities. Use area, floor, or label targets to apply these triggers and conditions to matching entities as membership changes. [Cross-domain automation](https://www.home-assistant.io/blog/2026/04/01/release-20264/#new-cross-domain-triggers-and-conditions)

### Device discovery automation triggers

(2025.5) Device discovery now emits `config_entry_discovered` in place of the `config_entry_discovery` persistent notification. In an existing automation, replace the notification trigger with an event trigger. [Discovery event change](https://github.com/home-assistant/core/pull/141546)

```yaml
triggers:
  - trigger: event
    event_type: config_entry_discovered
```

### Durations for purpose-specific automations

(2026.5) In the Labs automation preview, set **For** on supported state-based triggers to fire after the state persists, such as when a door stays open for two minutes. All Labs entity conditions can check whether the state has already held for a specified duration. [Trigger and condition durations](https://www.home-assistant.io/blog/2026/05/06/release-20265/#automations-that-finally-understand-for-a-while)

### Dynamic target exclusions

(2026-11-home-assistant-documentation) Use **Exclude target** on a trigger, condition, or action to omit matching entities, devices, areas, floors, or labels. In YAML, `target.exclude` takes the same keys as `target`, and Home Assistant resolves the exclusion each time the step runs. [Target exclusions](https://www.home-assistant.io/docs/automation/targets/#excluding-targets)

```yaml
- action: light.turn_on
  target:
    floor_id: ground_floor
    exclude:
      area_id: kitchen
```

### Editing a running timer

(2026.7) Change a running timer's duration directly in its dialog. [Timer duration](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

### Empty JSON webhook requests

(2025.12-update-2) Upgrade to 2025.12.3 if an empty JSON body causes a webhook exception. [Webhook handling](https://github.com/home-assistant/core/pull/158254)

### ESPHome action responses

(2026.1) With ESPHome 2025.12 or later, Home Assistant actions can receive JSON from user-defined ESPHome API actions. Set `response_variable` to use the returned data in subsequent automation steps, as in this call to a configured device action. [ESPHome action responses](https://esphome.io/components/api/#action-responses)

```yaml
actions:
  - action: esphome.garage_read_status
    response_variable: garage_status
```

### Failed authentication notification triggers

(2025.4) Integration authentication failures no longer create persistent notifications with `notification_id: config_entry_reconfigure`. Update automations that use this notification as their trigger. [Notification change](https://github.com/home-assistant/core/pull/140932)

### Helper deletion from the list

(2025.12-update-2) Delete helpers directly from the Helpers panel. [Helper management](https://www.home-assistant.io/blog/2025/12/03/release-202512/#other-noteworthy-changes)

### History Stats preview

(2025.8-update-2) Use the preview in the History Stats options dialog to check the result before saving the configuration. [History Stats](https://www.home-assistant.io/integrations/history_stats)

### History Stats windows that end before now

(2025.5-update-2) Starting in 2025.5.3, `history_stats` correctly calculates statistics for sliding windows whose end time is before the current time. [History Stats window fix](https://github.com/home-assistant/core/pull/145117)

### Inline YAML linting

(2026.6) YAML editors in the UI flag syntax errors such as invalid indentation and unclosed quotes on the affected line as you type. [YAML linting](https://www.home-assistant.io/blog/2026/06/03/release-20266/#yaml-linting-inside-the-ui-editors)

### Local To-do file repair

(2026-09-home-assistant-core-release-notes) Starting in 2026.9.2, Local To-do repairs malformed ICS storage files with CRLF line endings during setup. [ICS repair](https://github.com/home-assistant/core/pull/181581)

### Measurement and battery automation

(2026.4) The cross-domain categories cover occupancy, temperature, humidity, illuminance, and power, with change or threshold triggers for the numeric readings. The Battery category adds low, charging, level-change, and threshold triggers, while Air quality checks for pollutants and Climate can compare current or target temperature to a threshold. [Cross-domain automation](https://www.home-assistant.io/blog/2026/04/01/release-20264/#new-cross-domain-triggers-and-conditions)

### Media browsing action

(2025.3) Call `media_player.browse_media` on a media player that supports browsing and capture the result with `response_variable`.

### Media player search

(2025.5) Call `media_player.search_media` on a media player that implements search. Custom media-player integrations can implement support for the action. [Media player search API](https://developers.home-assistant.io/blog/2025/04/17/search-media-play/)

### Mobile app notification groups

(2026.5) The Mobile app integration exposes a notification entity for each device alongside its existing notify actions. Use the Group helper in the UI to combine phones or tablets and send a notification to the group. [Mobile app notification entities](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Model Context Protocol integrations

(2025.2) Use Model Context Protocol Server to expose Home Assistant tools to external MCP clients. Use Model Context Protocol to give a Home Assistant conversation agent access to tools from external MCP servers.

### Moon phase automations

(2026.8) Trigger an automation on a particular phase or any phase change, and use the matching conditions to test the current phase. [Moon phase automations](https://www.home-assistant.io/changelogs/#we-cant-stop-adding-triggers-and-conditions)

### Multiple states in a timed state condition

(2026-10-home-assistant-core-release-notes) Starting in 2026.10.2, a state condition accepts a list in `state` alongside a `for` duration. [State condition change](https://github.com/home-assistant/core/pull/186165)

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

### New Labs automation options

(2026.5) Timers gain started, paused, restarted, cancelled, finished, and time remaining triggers. Media players gain playback, power, mute, and volume triggers plus mute and volume conditions, remotes gain on/off conditions, and new conditions check update availability or whether a to-do list has any incomplete items. [New automation options](https://www.home-assistant.io/blog/2026/05/06/release-20265/#a-few-more-triggers-and-conditions-to-play-with)

### New options for domain-specific automations

(2026.4) The Labs preview adds counter increment, decrement, reset, and limit triggers, a generic trigger for event entities, remote on/off triggers, to-do item add/complete/remove triggers, and triggers for valve movement to open or closed and water-heater operation mode changes. It also covers all cover types, supports moisture detection and value thresholds, adds schedule-active, selected-option, text, and humidifier target-humidity conditions, and lets input booleans and input text use the corresponding switch and text triggers. [Domain-specific automation additions](https://www.home-assistant.io/blog/2026/04/01/release-20264/#more-triggers-and-conditions-for-existing-domains)

### New purpose-specific automation triggers

(2026.1) The Labs preview adds triggers for button presses, scene activation, sirens turning on or off, updates becoming available, and locks being locked, unlocked, opened, or jammed. Device trackers can trigger on the first arrival home, last departure, or any arrival or departure. Climate triggers cover HVAC mode, target temperature changes and thresholds, and changes in current temperature or current or target humidity. Humidifier triggers cover on/off, starting to humidify or dry, and humidity changes or thresholds. Light brightness gains change and threshold triggers. [Purpose-specific triggers](https://www.home-assistant.io/blog/2026/01/07/release-20261/#purpose-specific-triggers-and-conditions-progress)

### OpenRouter integration

(2025.8) Set up OpenRouter to use models available through its API in automations. [OpenRouter](https://www.home-assistant.io/integrations/open_router)

### PDF input for content generation

(2025.5) `openai_conversation.generate_content` accepts PDFs, so automations can use it to summarize a report. [OpenAI Conversation](https://www.home-assistant.io/integrations/openai_conversation/#service-openai_conversationgenerate_content)

### Person zone membership at home

(2026.6-update-2) Starting in 2026.6.1, a person entity correctly inherits `in_zones` from its source tracker when that tracker is in the home zone. [Person zone propagation](https://github.com/home-assistant/core/pull/173007)

### Purpose-specific automation triggers and conditions

(2025.12) Enable the preview in Labs to use domain-specific options such as a trigger when a light turns on or a condition that checks whether climate equipment is heating. The target-first picker shows options by floor, area, and device. An area target can trigger on any light in that area as membership changes, and conditions can target labels. [Purpose-specific triggers and conditions](https://www.home-assistant.io/blog/2025/12/03/release-202512/#purpose-specific-triggers-and-conditions)

### Purpose-specific automations are enabled by default

(2026.7) Purpose-specific triggers and conditions are now available in the automation editor and YAML without enabling the Labs preview. Integrations, including custom ones, can supply their own triggers and conditions. [Purpose-specific automations](https://www.home-assistant.io/blog/2026/07/01/release-20267/#creating-automations-just-became-easier-natural-and-more-powerful)

### Purpose-specific calendar, person, and vacuum triggers

(2026.2) The Labs preview adds triggers for a calendar event starting or ending, a person arriving home or leaving home, and a vacuum returning to its dock. [New triggers](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-triggers)

### Purpose-specific conditions

(2026.2) The Labs preview adds armed home, away, night, and vacation plus disarmed and triggered checks for alarms, idle/listening/processing/responding for Assist satellites, home or not home for people and device trackers, and locked/unlocked/open/jammed for locks. It also adds on/off/cooling/drying for climate, on/off for fans, sirens, and switches, on/off/humidifying/drying for humidifiers, on/off/playing/paused/not playing for media players, and mowing or cleaning plus docked, paused, returning, and error states for lawn mowers and vacuums. [Condition list](https://www.home-assistant.io/blog/2026/02/04/release-20262/#new-conditions)

### Purpose-specific zone triggers and conditions

(2026.6) Enable the automation preview in **Settings > System > Labs** to trigger when a person or device tracker enters or leaves any configured zone or when a zone becomes occupied or empty. Conditions check whether a person or tracker is in or outside a zone, or whether the zone is occupied or empty, and both triggers and conditions support **For**. [Zone automation](https://www.home-assistant.io/blog/2026/06/03/release-20266/#purpose-specific-triggers-and-conditions)

### Querying Recorder statistics

(2025.6) Select `recorder.get_statistics` in **Developer Tools > Actions** to query stored statistics directly, or call the action from a script or automation. [Recorder action](https://www.home-assistant.io/blog/2025/06/11/release-20256/#other-noteworthy-changes)

### Radon automations

(2026-11-home-assistant-documentation) Use `air_quality.radon_crossed_threshold` to trigger when radon crosses a threshold and `air_quality.is_radon_value` to test the current reading in a condition. [Radon trigger](https://www.home-assistant.io/triggers/air_quality.radon_crossed_threshold/) · [Radon condition](https://www.home-assistant.io/conditions/air_quality.is_radon_value/)

### Related links and prefilled automations

(2026.6) Device and area pages link to related or already-filtered views, and label navigation includes scenes and scripts. With the Labs automation preview enabled, start a new automation or script from an entity, device, or area to prefill the target in the relevant step. [Related links](https://www.home-assistant.io/blog/2026/06/03/release-20266/#quick-links-between-everything-you-care-about)

### Reload shell commands

(2026.5) After editing the Shell command integration's YAML, run its reload action to apply the changes while Home Assistant is running. [Shell command reload](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Schedule helper read action

(2025.3) Call `schedule.get_schedule` to retrieve a schedule helper's configuration in an automation or script.

### Select weekdays on a time trigger

(2025.8) In the automation editor, select weekdays on the time trigger itself to fire at the specified time only on those days. [Time trigger weekdays](https://www.home-assistant.io/blog/2025/08/06/release-20258/#weekdays-in-time-trigger)

### Sentence-trigger context

(2025.1) Automations using a sentence trigger now receive the full conversation input in the trigger context.

### Sleep as Android automation events

(2025.9) Connect the Sleep as Android app to trigger Home Assistant automations from alarm clock and sleep cycle events. [Sleep as Android](https://www.home-assistant.io/integrations/sleep_as_android/)

### Solar period automations

(2026.9) The Sun integration has a condition and start and end triggers for each of golden hour, blue hour, midnight sun, and polar night. For golden or blue hour, choose morning, evening, or either. [Sun automations](https://www.home-assistant.io/blog/2026/09/02/release-20269/#golden-hour-blue-hour-and-polar-sun-automations)

### Time trigger mappings without an offset

(2026.5-update-2) Use 2026.5.3 or later when a time trigger's `at` entry is a mapping with `entity_id` and the optional `offset` is omitted. [Time trigger fix](https://github.com/home-assistant/core/pull/171006)

```yaml
triggers:
  - trigger: time
    at:
      - entity_id: input_datetime.departure
```

### Time-trigger offsets for datetime helpers

(2025.2) A time trigger can run before or after a date-and-time helper's value. This trigger fires 30 minutes before the configured departure time.

```yaml
triggers:
  - trigger: time
    at:
      - entity_id: input_datetime.departure
        offset: "-00:30:00"
```

### Trend sensor unique IDs

(2025.7) Trend binary sensors configured in YAML can now be given a `unique_id`. [Trend changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

### Trigger and condition helpers in configuration checks

(2026.4-update-2) Starting in 2026.4.2, the `check_config` script initializes trigger and condition helpers before checking configuration. [Configuration check](https://github.com/home-assistant/core/pull/167589)

### Vacuum area controls

(2026.5) Open **Clean by area** in the vacuum's more-info dialog to configure the mapping or start a job for one or more mapped areas. A template vacuum can participate by exposing segments and implementing its `clean_segment` action. [Template vacuum segments and area controls](https://www.home-assistant.io/blog/2026/05/06/release-20265/#other-noteworthy-changes)

### Vibration conditions

(2026.8) Use a purpose-specific condition to check whether a device is vibrating or idle inside an automation, alongside the existing triggers for vibration starting or stopping. [Vibration conditions](https://www.home-assistant.io/changelogs/#we-cant-stop-adding-triggers-and-conditions)

### VoIP announcement error recovery

(2025.11-update-2) Starting in 2025.11.3, the VoIP integration resets its state after an announcement error. [VoIP announcements](https://github.com/home-assistant/core/pull/156384)

### Wyoming satellite announcement URLs

(2026.6-update-2) Version 2026.6.2 restricts which URL protocols FFmpeg accepts for Wyoming satellite announcements. Check the protocol used by custom announcement sources when upgrading. [Wyoming protocol restriction](https://github.com/home-assistant/core/pull/173381)
