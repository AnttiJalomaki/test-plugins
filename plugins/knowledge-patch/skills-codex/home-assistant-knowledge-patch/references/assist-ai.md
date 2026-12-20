# Assist, Voice, and AI

## AI conversation debugging

(2025.12)

Open the debug interface in the voice assistant configuration panel to inspect the system prompt and tool calls for an AI conversation. [Conversation debugging](https://www.home-assistant.io/blog/2025/12/03/release-202512/#get-insight-into-your-ai-conversations)

## AI suggestions when saving automations and scripts

(2025.8)

Set a default AI Task entity and enable **AI suggestions** to show **Suggest with AI** in the save dialog for names, descriptions, categories, and labels. The request sends the full automation or script, existing automation and script names, and labels to the configured AI. [AI suggestions](https://www.home-assistant.io/blog/2025/08/06/release-20258/#work-faster-with-suggest-with-ai-buttons)

## AI Task image generation and source attachments

(2025.10)

Call `ai_task.generate_image` with an image-capable AI Task entity and optionally attach source media to transform. In later actions, use `{{ generated.url }}` for the generated image path and prepend your Home Assistant base URL when an absolute URL is needed. [AI Task image generation](https://www.home-assistant.io/blog/2025/10/01/release-202510/#ai-task---draw-me-a-sheep)

```yaml
actions:
  - action: ai_task.generate_image
    data:
      entity_id: ai_task.image_generator
      task_name: Garden illustration
      instructions: Draw a watercolor of a herb garden.
    response_variable: generated
```

(2025.10-update-2)

In the image-generation action's `data`, set `attachments` to a media source ID and its MIME type. [Doorbell automation example](https://www.home-assistant.io/blog/2025/10/01/release-202510/#ai-task---draw-me-a-sheep)

```yaml
attachments:
  media_content_id: media-source://media_source/local/doorbell_test.png
  media_content_type: image/png
```

## AI Task support for `anthropic`

(2025.12-update-2)

The `anthropic` integration can now provide an AI Task entity for use in automations and scripts. [Integration](https://www.home-assistant.io/integrations/anthropic)

## Assist in quick search

(2026.8-2)

Start an Assist command directly from quick search. [Assist in quick search](https://www.home-assistant.io/blog/2026/08/05/release-20268/#other-noteworthy-changes)

## Assist questions and conversations from automations

(2025.2)

Target an analog phone configured as an Assist satellite with `assist_satellite.announce` to call it and play a message when someone answers. With an LLM-based conversation agent, `assist_satellite.start_conversation` can call the phone, speak the opening message, and listen for a response.

(2025.4)

With an LLM conversation agent, target an ESPHome Assist satellite with `assist_satellite.start_conversation` to speak a prompt from an automation and listen for the reply. The satellite can play a custom sound before speaking the prompt.

(2025.7)

Use `assist_satellite.ask_question` with expected sentences so the local Speech-to-Phrase pipeline can recognize the replies. Set `response_variable` to branch on the matched answer's `id` and use any captured `slots` in later actions. [Ask Question](https://www.home-assistant.io/blog/2025/07/02/release-20257/#let-assist-ask-the-questions)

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

(2025.7-update-2)

Import the release’s blueprint to run different actions for a yes or no answer from an Assist satellite. It includes alternate replies such as “Make it so” and “Let’s not.” [Import the blueprint](https://my.home-assistant.io/redirect/blueprint_import?blueprint_url=https%3A%2F%2Fwww.home-assistant.io%2Fblueprints%2Fblog%2F2025-07%2Fask_yes_no_question.yaml)

## Assist response details

(2026.4)

In the desktop web Assist dialog, expand **Show details** on an AI agent's response to inspect its thinking steps, tool calls, arguments, and results. [Assist response details](https://www.home-assistant.io/blog/2026/04/01/release-20264/#what-is-an-ai-powered-assist-thinking)

## Assistant troubleshooting tools and permissions

(2026-11-home-assistant-documentation)

An administrator can attach an LLM API to a conversation agent or MCP server to enable diagnostics and actions, including searching action definitions, calling actions, and reloading integrations. System log access requires administrator privileges, the MCP server can expose read-only tools, and only the user who started a conversation can continue it. [Troubleshooting tools](https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot)

## Built-in Assist voice commands

(2025.9)

The default conversation agent supports fuzzy intent matching for English. Built-in intents also let you adjust active media players’ volume and set fan speeds. [Assist changes](https://www.home-assistant.io/blog/2025/09/03/release-20259/#other-noteworthy-changes)

## Calendar access for conversation agents

(2025.2)

Expose calendar entities to Assist so an LLM-based conversation agent can retrieve today's and this week's events.

## Cloud speech synthesis and styles

(2025.5)

Home Assistant Cloud text-to-speech offers voice variants with styles such as friendly, angry, sad, or whisper. Available variants depend on the language and voice. [Voice variants](https://www.home-assistant.io/blog/2025/05/07/release-20255/#lots-of-new-text-to-speech-voice-variants-for-home-assistant-cloud-subscribers)

(2025.8)

Home Assistant Cloud voices can begin speaking an Assist reply while the conversation agent is still generating it. [Cloud voice streaming](https://www.home-assistant.io/blog/2025/08/06/release-20258/#streaming-text-to-speech-for-home-assistant-cloud)

## Cloud speech-to-text preview

(2026.9)

Cloud subscribers can enable the new speech-to-text engine in **Settings > System > Labs**. [Speech-to-text preview](https://www.home-assistant.io/blog/2026/09/02/release-20269/#test-the-new-voice-processing)

## Complete shopping list items with Assist

(2025.7)

Ask Assist to check off or mark a named shopping list item as complete. [Shopping list intent](https://www.home-assistant.io/blog/2025/07/02/release-20257/#other-noteworthy-changes)

## Continued LLM conversations in Assist

(2025.4)

When a supported LLM asks a question, Assist continues listening for the reply without another wake word.

## Conversation agents through LiteLLM and llama.cpp

(2026.8)

Connect a LiteLLM proxy to create one conversation agent per configured model. The llama.cpp integration can connect to a local llama.cpp server or another OpenAI-compatible endpoint, with separate model and instructions per agent. [LiteLLM](https://www.home-assistant.io/integrations/litellm) · [llama.cpp](https://www.home-assistant.io/integrations/llama_cpp)

## Conversation fallback history

(2025.2)

The default conversation agent and its LLM fallback now share command history. A follow-up handled by the fallback can refer to a command handled locally earlier in the conversation.

## Conversation reasoning and thinking options

(2025.7)

Set the Ollama integration's `think` option to control whether the model uses thinking mode. [Ollama changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

(2026.1-update-2)

Set reasoning effort to `xhigh` in the `openai_conversation` integration for models that support it. [Conversation integration](https://www.home-assistant.io/integrations/openai_conversation)

(2026.9)

The `google_generative_ai_conversation` integration offers a thinking budget for the 2.5 series and a thinking level for the 3 series. [Reasoning settings](https://www.home-assistant.io/blog/2026/09/02/release-20269/#noteworthy-improvements-to-existing-integrations)

## Date and time serialization in conversation tool results

(2026.1-update-2)

Starting in 2026.1.1, tool results sent to `anthropic` can include time objects. Home Assistant serializes these values as JSON. [Time serialization](https://github.com/home-assistant/core/pull/160459)

(2026.2)

Starting in 2026.2.2, Google Generative AI handles JSON serialization of `datetime` objects in tool results. The OpenAI, Ollama, OpenRouter, and Cloud conversation integrations handle serialization of `time` objects in tool results. [2026.2.2 notes](https://www.home-assistant.io/blog/2026/02/04/release-20262/#202622---february-13)

## Default Assist exposure

(2025.1)

Use the toggle in Voice Assistant settings to control whether newly added entities are exposed to Assist by default.

## ElevenLabs speech-to-text

(2025.11)

ElevenLabs can now provide speech-to-text for a Home Assistant voice pipeline. [ElevenLabs](https://www.home-assistant.io/integrations/elevenlabs)

## Experimental Android wake words

(2026.3)

Enable **Wake word detection** under **Settings > Companion App > Assist for Android** and choose **Okay Nabu**, **Hey Jarvis**, or **Hey Mycroft** to open Assist even on a locked phone. Detection runs on the phone and can be started or stopped from automations using Companion App notification commands. [Android wake words](https://www.home-assistant.io/blog/2026/03/04/release-20263/#wake-word-detection-on-your-android-phone-experimental) · [Notification commands](https://companion.home-assistant.io/docs/notifications/notification-commands#wake-word-detection)

## Fish Audio text-to-speech

(2026.1-update-2)

Use the Fish Audio integration to generate speech from text in Home Assistant. [Fish Audio](https://www.home-assistant.io/integrations/fish_audio)

## Gemma support in Google Generative AI

(2025.5-update-2)

Starting in 2025.5.3, the Google Generative AI integration works with Gemma models. [Gemma compatibility](https://github.com/home-assistant/core/pull/145479)

## Google Assistant SDK text commands

(2025.10-update-2)

The `google_assistant_sdk.send_text_command` action is available again in 2025.10.2. [Text command action](https://github.com/home-assistant/core/pull/153735)

## Google Assistant stop commands for covers and valves

(2025.12)

Starting in 2025.12.4, Google Assistant treats a cover or valve with an assumed state or a reported position as running so it accepts stop commands. [Cover and valve stop commands](https://github.com/home-assistant/core/pull/158919)

## Google Assistant vacuum room commands

(2026.7)

You can ask Google Assistant to send a supported robot vacuum to clean a specific room. [Vacuum room commands](https://www.home-assistant.io/blog/2026/07/01/release-20267/#other-noteworthy-changes)

## Google Generative AI default and text-to-speech

(2025.7)

The integration now defaults to Gemini 2.5 Flash. Its text-to-speech support accepts delivery instructions in the prompt, such as asking the voice to speak cheerfully. [Google Generative AI changes](https://www.home-assistant.io/blog/2025/07/02/release-20257/#noteworthy-improvements-to-existing-integrations)

## In-area Assist confirmations

(2025.10)

Built-in Assist plays a short beep in place of its spoken confirmation when all effects of a command are in the satellite's area. AI-enabled assistants still give spoken responses. [Assist confirmations](https://www.home-assistant.io/blog/2025/10/01/release-202510/#beep-boop)

## KNX assistant tools

(2026-11-home-assistant-documentation)

Attach the KNX LLM API to a conversation agent or MCP server to expose tools for the telegram store, project file, and data point types. [KNX tools](https://www.home-assistant.io/blog/2026/11/04/release-202611/#your-ai-assistant-can-help-troubleshoot)

## Lawn mower exposure

(2025.4-update-2)

Lawn mower entities can be exposed through the Google Assistant and HomeKit integrations. [Google Assistant](https://www.home-assistant.io/integrations/google_assistant) · [HomeKit](https://www.home-assistant.io/integrations/homekit)

## Lawn mower voice commands

(2025.10)

Exposed lawn mower entities now support Assist intents to start mowing and return to the dock. [Release notes](https://www.home-assistant.io/blog/2025/10/01/release-202510/#other-noteworthy-changes)

## LLM tool names in custom prompts

(2026.9)

Tool names now use the offering integration's domain as a prefix followed by two underscores. Update tools named explicitly in prompts, for example to `homeassistant__GetLiveContext` and `intent__HassTurnOn`. [LLM tool names](https://github.com/home-assistant/core/pull/179938)

## Model Context Protocol integrations

(2025.2)

Use Model Context Protocol Server to expose Home Assistant tools to external MCP clients. Use Model Context Protocol to give a Home Assistant conversation agent access to tools from external MCP servers.

## OpenAI content generation action

(2025.4)

Use the OpenAI conversation integration's new content generation action from an automation or script. [OpenAI conversation](https://www.home-assistant.io/integrations/openai_conversation)

## OpenRouter integration

(2025.8)

Set up OpenRouter to use models available through its API in automations. [OpenRouter](https://www.home-assistant.io/integrations/open_router)

## PDF input for content generation

(2025.5)

`openai_conversation.generate_content` accepts PDFs, so automations can use it to summarize a report. [OpenAI Conversation](https://www.home-assistant.io/integrations/openai_conversation/#service-openai_conversationgenerate_content)

## Removing to-do items through Assist

(2026.3)

Ask Assist to remove a named item from a to-do list using the new remove-item intent. [Assist changes](https://www.home-assistant.io/blog/2026/03/04/release-20263/#other-noteworthy-changes)

## Streaming Assist text chat

(2025.3)

Assist text chat now displays responses from an LLM conversation agent as they arrive. Commands can execute while the agent is still generating the reply.

## Structured AI Task output and selectors

(2025.8)

Add an **AI Task** sub-entry to a supported AI integration to call `ai_task.generate_data` from automations, scripts, or template entities, with optional camera or file attachments. For structured output, declare selector fields under `structure` and read them from the response’s `data` object, as in this example using the default AI Task entity set in **Settings > System > General**. [AI Task](https://www.home-assistant.io/blog/2025/08/06/release-20258/#integrate-ai-into-your-workflow-using-ai-task)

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

(2025.8-update-2)

Use 2025.8.3 or later when defining a structured output field with an object selector for an AI Task from the `openai_conversation` integration. [Object selector conversion fix](https://github.com/home-assistant/core/pull/150916)

## Thermostat targets from voice

(2025.2)

“Set the temperature to 19 degrees” sets the target temperature and can resolve a thermostat from the satellite's area or floor. Name the device in the request to target it explicitly.

## To-do lists in Assist

(2025.5)

With a tool-capable conversation agent, Assist can fetch to-do list items for voice and chat requests. [To-do list tool](https://www.home-assistant.io/blog/2025/05/07/release-20255/#noteworthy-improvements-to-existing-integrations)

## Two wake words per voice satellite

(2025.10)

Configure a second wake word and its Assist pipeline on a supported ESPHome voice satellite. Assigning a different pipeline to each wake word lets a single satellite serve two languages or offer both local and cloud Assist. [Wake words](https://www.home-assistant.io/blog/2025/10/01/release-202510/#hello-hola)

## Unquoted phone numbers in voice notifications

(2026-11-home-assistant-core-release-notes)

Starting in 2026.11.3, Twilio Call and ClickSend TTS accept unquoted E.164 phone numbers in YAML, such as `+12025550123`. [E.164 number handling](https://github.com/home-assistant/core/pull/193434)

## Voice broadcasts

(2025.2)

Say “Broadcast it is time for dinner” to relay the message to the other voice assistants in the home. Intent availability depends on the configured language.

## Voice commands for vacuum areas

(2026.4)

Ask Assist to “clean the kitchen” to send a supported vacuum to that area once the vacuum's segments are mapped to Home Assistant areas. [Voice area cleaning](https://www.home-assistant.io/blog/2026/04/01/release-20264/#other-noteworthy-changes)

## VoIP announcement error recovery

(2025.11-update-2)

Starting in 2025.11.3, the VoIP integration resets its state after an announcement error. [VoIP announcements](https://github.com/home-assistant/core/pull/156384)

## Wake-word response across Android and voice satellites

(2026.3-update-2)

When a wake word is detected by more than one device, only the fastest responds. This applies both to multiple Android phones and to Android phones used alongside voice satellites. [Android wake words](https://www.home-assistant.io/blog/2026/03/04/release-20263/#wake-word-detection-on-your-android-phone-experimental)

## Web search in conversation agents

(2025.4)

The OpenAI and Google AI conversation integrations can use web search. Starting in 2025.4.1, enabling Google Search depends on Assist availability. [Google Search option change](https://github.com/home-assistant/core/pull/141712)

## Wyoming satellite announcement URLs

(2026.6-update-2)

Version 2026.6.2 restricts which URL protocols FFmpeg accepts for Wyoming satellite announcements. Check the protocol used by custom announcement sources when upgrading. [Wyoming protocol restriction](https://github.com/home-assistant/core/pull/173381)
