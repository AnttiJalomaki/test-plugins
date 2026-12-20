# Assist, Voice, and AI

- [Assist setup, exposure, and commands](#assist-setup-exposure-and-commands)
- [Speech providers and notifications](#speech-providers-and-notifications)
- [Conversation agents and AI actions](#conversation-agents-and-ai-actions)

[Home Assistant Link in settings](backup-system.md#home-assistant-link-in-settings)

## Assist setup, exposure, and commands

### Default exposure of new entities to Assist
Version boundary: Added in 2025.1

Use the toggle in Voice Assistant settings to control whether newly added entities are exposed to Assist by default.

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

### Exposed entities list filter
Version boundary: Added in 2025.2.5

The command that lists exposed entities can filter its results by assistant.

Source: <https://www.home-assistant.io/blog/2025/02/05/release-20252/>

### Assist follow-up questions
Version boundary: Added in 2025.4

When any LLM supported by Home Assistant asks a question, Assist keeps listening for the reply without requiring the wake word again.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Automation-initiated conversations on ESPHome
Version boundary: Added in 2025.4

Automations can now use `assist_satellite.start_conversation` to speak first and listen for a reply on ESPHome-based voice assistants. This requires an LLM integration and supports a custom sound before the prompt.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Voice Wizard setup choices
Version boundary: Changed in 2025.4

The Voice Wizard guides setup for compatible devices based on your language, the features you want, and the device's capabilities. Speech-to-Phrase is one of the local options.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

### Lawn mower support in Google Assistant and HomeKit
Version boundary: Added in 2025.4

The Google Assistant and HomeKit integrations can expose lawn mower devices.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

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

### Stopping covers and valves through Google Assistant
Version boundary: Changed in 2025.12.4

The Google Assistant integration treats a cover or valve as running when its state is assumed or its position is reported, so Google Assistant can stop it.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Experimental Android wake word detection
Version boundary: Added in 2026.3

On Android, open **Settings** → **Companion App** → **Assist for Android** and turn on **Enable wake word detection**. The app detects **Okay Nabu**, **Hey Jarvis**, or **Hey Mycroft** locally and can open Assist even when the phone is locked. Only the fastest nearby satellite responds, including when several Android devices are listening. Continuous detection affects battery life, and automations can start or stop it through Companion notification commands.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Assist removal of to-do items
Version boundary: Added in 2026.3

Ask Assist to remove an item from a to-do list using the new remove-item intent.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### Voice commands for vacuum area cleaning
Version boundary: Added in 2026.4

Assist can now send a supported vacuum to a mapped area with a voice command such as “Clean the kitchen.”

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Assist conversation details on desktop
Version boundary: Added in 2026.4

In the desktop web interface only, expand **Show details** on an LLM-powered Assist response to inspect its thinking steps and its tool calls, arguments, and results.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Wyoming satellite announcement protocols
Version boundary: Changed in 2026.6.2

FFmpeg playback for Wyoming satellite announcements accepts only a restricted set of protocols.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Room cleaning from Google Assistant
Version boundary: Added in 2026.7

Use Google Assistant to send a robot vacuum to a specific room.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Assist from Quick search
Version boundary: Added in 2026.8

Start an Assist command directly from Quick search.

Source: <https://www.home-assistant.io/blog/2026/08/05/release-20268/>

### Next-generation voice preview
Version boundary: Added in 2026.12

Enable **Settings** > **System** > **Labs** > **Next-generation voice** to verify wake words locally and speak a command immediately after the wake word. Home Assistant OS installs the Voice Support app and configures the integration automatically, and turning the preview off removes the app. Container users run the app themselves. Voice Preview Edition requires beta firmware. Verification supports **Okay Nabu**, **Hey Jarvis**, and **Hey Mycroft**. A satellite with another active wake word continues without verification.

Source: <https://www.home-assistant.io/changelogs/>

### ESPHome voice satellite timer lists
Version boundary: Added in 2026.12

Each ESPHome voice satellite exposes its voice timers in a timer list entity. Start, extend, pause, or cancel timers in automations, in the entity dialog, or on a **Timer list** dashboard card, and use completion in automations. Reloading ESPHome clears active and paused timers. They are held in memory and also disappear on restart.

Source: <https://www.home-assistant.io/changelogs/>

### Assist command scope
Version boundary: Changed in 2026.12

Delayed commands such as “turn off the lights in five minutes” work from any Assist device, and a broadcast can target an area or floor. A voice satellite now looks in its own area first for a generic command such as “turn on the light,” even if a matching entity name exists elsewhere.

Source: <https://www.home-assistant.io/changelogs/>

### HLS camera streams for Google Assistant and Alexa
Version boundary: Changed in 2026.12.3

Google Assistant and Alexa are only offered an HLS camera stream when the camera supports HLS.

Source: <https://www.home-assistant.io/changelogs/>

## Speech providers and notifications

### Cloud text-to-speech voice styles
Version boundary: Added in 2025.5

Home Assistant Cloud subscribers can choose text-to-speech variants with styles such as friendly, angry, sad, or whisper. Voice options also gain Assamese, both Inuktitut scripts, Oriya, Punjabi, and Latin-script Serbian.

Source: <https://www.home-assistant.io/blog/2025/05/07/release-20255/>

### Alexa Devices integration
Version boundary: Added in 2025.6

Use the Alexa Devices integration to connect to and control Amazon Echo, Fire TV, and other Alexa-enabled devices.

Source: <https://www.home-assistant.io/blog/2025/06/11/release-20256/>

### Google Generative AI text-to-speech
Version boundary: Added in 2025.7

Google Generative AI supports text-to-speech with 30 voices and 24 languages. A style instruction such as asking for cheerful delivery can control how the speech sounds.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Streaming Cloud text-to-speech
Version boundary: Added in 2025.8

Home Assistant Cloud voices can start generating speech before the full AI response is ready.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Alexa Devices country site autodetection
Version boundary: Changed in 2025.8.3

The Alexa Devices integration can automatically detect the country site.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

### Alexa Devices sound list
Version boundary: Changed in 2025.9

The sound list matches the Alexa mobile app, and the `variant` parameter is no longer required. Check that sounds selected in existing automations are still in the list.

Source: <https://www.home-assistant.io/blog/2025/09/03/release-20259/>

### ElevenLabs speech-to-text
Version boundary: Added in 2025.11

ElevenLabs can now serve as a speech-to-text provider.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### VoIP announcement error recovery
Version boundary: Changed in 2025.11.3

The VoIP integration resets its state if an announcement encounters an error.

Source: <https://www.home-assistant.io/blog/2025/11/05/release-202511/>

### Alexa Devices playback and voice events
Version boundary: Added in 2026.6

Echo devices can expose media player entities with playback, volume, and mute controls. The integration also exposes an event entity for heard voice commands that automations can react to.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Alexa Devices events in virtual groups
Version boundary: Changed in 2026.6.4

The Alexa Devices integration removes event entities from virtual groups.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

### Alexa lists and Echo communication switches
Version boundary: Added in 2026.7

Alexa Devices exposes Alexa shopping and to-do lists as to-do entities. It also exposes switches for announcements and communications on Echo devices.

Source: <https://www.home-assistant.io/blog/2026/07/01/release-20267/>

### Experimental Cloud speech-to-text
Version boundary: Added in 2026.9

Home Assistant Cloud subscribers can opt in to an experimental speech-to-text engine in **Settings** → **System** → **Labs**. The test may be temporary and retains the guarantee that audio is neither logged, stored, nor used for training.

Source: <https://www.home-assistant.io/blog/2026/09/02/release-20269/>

### Alexa Devices voice events after reload
Version boundary: Changed in 2026.11.2

Reloading Alexa Devices no longer replays the last voice command as a voice event.

Source: <https://github.com/home-assistant/core/releases/tag/2026.11.2>

## Conversation agents and AI actions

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

### Streaming responses in Assist text chat
Version boundary: Added in 2025.3

Assist streams replies in text chat when you use an LLM conversation agent. Commands execute as they arrive, before the rest of the reply finishes generating.

Source: <https://www.home-assistant.io/blog/2025/03/05/release-20253/>

### Web search in conversation integrations
Version boundary: Added in 2025.4

The OpenAI Conversation and Google AI Conversation integrations can search the web. As of 2025.4.1, the ability to enable Google Search in the Google AI integration depends on Assist availability.

Source: <https://www.home-assistant.io/blog/2025/04/02/release-20254/>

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

### Ollama thinking option
Version boundary: Added in 2025.7

Ollama exposes a configuration option for its `think` parameter.

Source: <https://www.home-assistant.io/blog/2025/07/02/release-20257/>

### Google Generative AI default model
Version boundary: Changed in 2025.7

Google Generative AI now defaults to Gemini 2.5 Flash.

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

### Object selectors in OpenAI structured output
Version boundary: Changed in 2025.8.3

OpenAI Conversation correctly converts object selectors used in structured AI Task output.

Source: <https://www.home-assistant.io/blog/2025/08/06/release-20258/>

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

### AI conversation diagnostics
Version boundary: Added in 2025.12

Open the debug interface from the voice assistant configuration panel to inspect the system prompt and tool calls for an AI conversation.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### Anthropic AI Task entities
Version boundary: Added in 2025.12

The Anthropic integration provides AI Task entities for automations and scripts that use the AI Task action.

Source: <https://www.home-assistant.io/blog/2025/12/03/release-202512/>

### OpenAI reasoning effort
Version boundary: Added in 2026.1

The OpenAI integration adds GPT-5.2 and GPT-5.2-pro support and an `xhigh` reasoning effort option.

Source: <https://www.home-assistant.io/blog/2026/01/07/release-20261/>

### Date and time values in conversation tool results
Version boundary: Changed in 2026.2.2

OpenAI, Ollama, Open Router, and Cloud conversation tool results can serialize `time` objects to JSON. Google Generative AI tool results can serialize `datetime` objects.

Source: <https://www.home-assistant.io/blog/2026/02/04/release-20262/>

### Anthropic structured tool outputs
Version boundary: Added in 2026.3

The Anthropic integration supports native structured outputs for tool calls on models 4.5 and newer.

Source: <https://www.home-assistant.io/blog/2026/03/04/release-20263/>

### OpenAI Conversation GPT-5.4 models
Version boundary: Added in 2026.4

The OpenAI Conversation integration supports GPT-5.4 and GPT-5.4-pro, including reasoning effort options.

Source: <https://www.home-assistant.io/blog/2026/04/01/release-20264/>

### Web fetch for conversation agents
Version boundary: Added in 2026.6

Conversation agents configured through the `anthropic` integration can use the web fetch tool to retrieve live web content.

Source: <https://www.home-assistant.io/blog/2026/06/03/release-20266/>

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

### Administrative AI tools
Version boundary: Added in 2026.12

The administrator-only **Home Assistant** tool set can now add discovered integrations and helpers, edit integration options and registry entries, change home and Energy settings, and inspect automation definitions and traces, statistics, repairs, and installed apps. These tools can make changes without confirmation. Use **Device control** for a separate everyday assistant.

Source: <https://www.home-assistant.io/changelogs/>
