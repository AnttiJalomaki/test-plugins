# Endpoint State and Lifecycle

## Endpoint and platform shutdowns

### Assistants API shutdown

Source batches: `api-changelog`.

The Assistants API shut down August 26, 2026. Migrate generation to Responses and conversation state to the Conversations API.

### Legacy Images and Realtime beta removal

Source batches: `api-changelog`.

The legacy image models identified in the May 12 notice and the Realtime beta interface were removed that day. Move to a supported image model and the generally available Realtime interface.

### Reusable prompt, Evals, and Agent Builder deprecations

Source batches: `api-changelog`.

Deprecation of reusable prompt objects, the Evals platform, and Agent Builder was announced June 3, 2026.

### Reusable prompt object shutdown

Source batches: `deprecations`.

The November 30, 2026 shutdown covers the reusable prompt objects and the `v1/prompts` API. Move reusable prompt content into application code.

### Evals read-only period and shutdown

Source batches: `deprecations`.

Existing evals became read-only October 31, 2026, ahead of the scheduled November 30 shutdown of the Evals API and dashboard. The transition includes evaluation graders, and Promptfoo is a documented migration option.

### Agent Builder shutdown

Source batches: `deprecations`.

Agent Builder was scheduled to shut down November 30, 2026, with ChatKit remaining available. Migrate Agent Builder workflows to the Agents SDK or Workspace Agents.

### Self-serve fine-tuning cutoff

Source batches: `deprecations`.

Organizations needed a prior training run to create jobs starting May 7, 2026, and inference on a fine-tuned model in the previous 60 days starting July 2. Remaining customers lose the ability to create jobs on January 6, 2027, and inference remains available until the underlying base model is deprecated.

### Lifecycle definitions and retirement notice

Source batches: `release-lifecycle`, `deprecations`.

A legacy model or endpoint stops receiving updates and may be deprecated later. A deprecation announcement takes effect immediately and gives a shutdown date, when standard API access ends. Active users of a deprecated model are notified by email.

Minimum notice is six months for generally available models and three months for specialized variants. Preview notice can be shorter, for example two weeks, and safety or compliance issues can shorten these windows. Dedicated capacity can sometimes extend access after shutdown.

## Conversation state and continuation

### Chat Completions storage default

Source batches: `responses-api`.

Chat Completions stores responses by default for new accounts. Set `store: false` to disable storage.

### Stateless reasoning replay

Source batches: `responses-api`.

Set `store: false` and replay every returned reasoning item in the next request's `input` to carry reasoning context between turns. Each item includes `encrypted_content` by default, and Zero Data Retention organizations have `store: false` enforced automatically.

### GPT-5.6 persisted reasoning across turns

Source batches: `gpt-5.6`.

Set `reasoning.context` to `all_turns` to reuse earlier reasoning, `current_turn` to limit it to the current turn, or `auto` (also the omitted behavior) to use the model default reported in the response's `reasoning.context`. With `all_turns`, continue with `previous_response_id` or replay all prior user inputs and response output items, preserving item types, IDs, `call_id`, `caller`, and assistant `phase` values.

```json
{"reasoning": {"context": "all_turns"}}
```

### Forking a response chain

Source batches: `responses-migration`.

Reuse the same stored response ID as `previous_response_id` in multiple requests to fork from that turn. Resend top-level `instructions` on each continuation because the parent response's instructions are request-scoped.

### Responses migration for edited prefixes and instructions

Source batches: `changelog-2026-11`.

The November text models change how Responses preserves reasoning when a conversation prefix is edited and how it handles top-level `instructions`. Check the migration guide referenced by the November 17 entry before reusing continuation logic.

### Current model migration: reasoning reuse after history changes

Source batches: `latest-model-current`.

Starting with this release, Responses drops earlier reasoning items after edits to conversation history, certain model changes including downgrades, or changes to the end user or organization. Keep earlier input unchanged when updating settings between responses to preserve reasoning and keep that input eligible for prompt caching.

### Current model migration: placement of Responses instructions

Source batches: `latest-model-current`.

Responses appends top-level `instructions` after `input`. Put stable guidance in a `developer` message as the first `input` item so it can be cached, and use top-level `instructions` for guidance specific to the current request.

```json
{
  "input": [
    {"role": "developer", "content": "Use the support team’s house style."},
    {"role": "user", "content": "Explain how to reset a password."}
  ],
  "instructions": "Answer in Spanish for this request."
}
```

### Assistant message phases

Source batches: `api-changelog`.

Use the Responses assistant message's `phase` field to distinguish intermediate `commentary` from the `final_answer`.

### Replaying output items in Go and Java

Source batches: `responses-migration`.

When building request history manually, convert each output item to the input union before appending it to the history. In Go SDK v3, decode the item's raw JSON into `ResponseInputItemUnion` and call `ToParam()`. In Java, convert the item to `ResponseInputItem` through `JsonValue`.

```go
// history already contains the input to first.
for _, item := range first.Output {
    var inputItem responses.ResponseInputItemUnion
    if err := json.Unmarshal([]byte(item.RawJSON()), &inputItem); err != nil {
        panic(err)
    }
    history = append(history, inputItem.ToParam())
}
```

```java
first.output().stream()
    .map(item -> JsonValue.from(item).convert(ResponseInputItem.class))
    .forEach(history::add);
```

### Incremental input over WebSockets

Source batches: `responses-api`.

Responses supports persistent WebSocket connections that accept incremental inputs using `previous_response_id`.

### Mid-turn steering and continuations

Source batches: `api-changelog`, `latest-model`.

Send additional instructions over a Responses WebSocket while a response is in progress to steer that same turn.

A steering continuation preserves work the response completed before the update.

## Streaming SDK integration

### .NET Responses streaming

Source batches: `streaming-responses`.

Construct `ResponsesClient` with the API key and pass the model ID and input to `CreateResponseStreamingAsync`. Read `Delta` from `StreamingResponseOutputTextDeltaUpdate` to print generated text as it arrives.

```csharp
using System;
using OpenAI.Responses;

#pragma warning disable OPENAI001

ResponsesClient client = new(Environment.GetEnvironmentVariable("OPENAI_API_KEY")!);
var updates = client.CreateResponseStreamingAsync(
    Environment.GetEnvironmentVariable("MODEL")!, "Say hello.");

await foreach (StreamingResponseUpdate update in updates)
{
    if (update is StreamingResponseOutputTextDeltaUpdate text)
    {
        Console.Write(text.Delta);
    }
}
```

### Ruby stream iteration

Source batches: `streaming-responses`.

Use `each` on the stream from `client.responses.stream` to read typed Responses events. For Chat Completions, `stream.text.each` yields just the text fragments.

```ruby
require "openai"

client = OpenAI::Client.new
stream = client.chat.completions.stream(
  model: ENV.fetch("MODEL"),
  messages: [{ role: :user, content: "Say hello." }]
)
stream.text.each { |text| print(text) }
```

## Text, reasoning, and coding model replacements

### December 11 text and reasoning snapshots

Source batches: `deprecations`.

For the December 11, 2026 shutdown, use these replacements.

- Use `gpt-5.6-sol` for `gpt-5-2025-08-07` and `o3-2025-04-16`.
- Use `gpt-5.6-terra` for `gpt-5-mini-2025-08-07`.
- Use `gpt-5.6-luna` for `gpt-5-nano-2025-08-07`.
- Use `gpt-5.6-sol` with `reasoning.mode: "pro"` in Responses for `gpt-5-pro-2025-10-06` and `o3-pro-2025-06-10`.

### October 23 base model and alias retirements

Source batches: `deprecations`.

The October 23, 2026 shutdown lists these replacements.

- Use `gpt-5.6-terra` for `gpt-3.5-turbo-0125`, `gpt-3.5-turbo`, `gpt-3.5-turbo-completions`, `o4-mini`, and `o4-mini-2025-04-16`.
- Use `gpt-5.6-sol` for `gpt-4-0613`, `gpt-4`, `gpt-4-0613-completions`, `gpt-4-completions`, `gpt-4-turbo`, `gpt-4-turbo-2024-04-09`, `gpt-4-turbo-completions`, `gpt-4o-2024-05-13`, `o1`, `o1-2024-12-17`, `o3-mini`, and `o3-mini-2025-01-31`.
- Use `gpt-5.6-sol` with `reasoning.mode: "pro"` in Responses for `o1-pro` and `o1-pro-2025-03-19`.
- Use `gpt-5.6-luna` for `gpt-4.1-nano` and `gpt-4.1-nano-2025-04-14`, and `gpt-image-2` for `gpt-image-1`.

### Legacy text replacement for the September 28 shutdown

Source batches: `deprecations`, `release-lifecycle`.

The September 28, 2026 shutdown covers `gpt-3.5-turbo-instruct`, `gpt-3.5-turbo-1106`, `babbage-002`, and `davinci-002`. The September 2026 capture of the deprecation notice lists `gpt-5.6-terra` as the replacement for all four models.

### August 10 chat snapshots

Source batches: `deprecations`.

Use `gpt-5.6-sol` for `gpt-5.2-chat-latest` and `gpt-5.3-chat-latest`, which shut down August 10, 2026.

### July 23 model retirements

Source batches: `deprecations`.

For models removed July 23, 2026, use these replacements.

- Use `gpt-5.6-sol` for `gpt-5-chat-latest`, `gpt-5.1-chat-latest`, `gpt-5-codex`, `gpt-5.1-codex`, `gpt-5.1-codex-max`, `gpt-5.2-codex`, `o3-deep-research`, `o4-mini-deep-research`, and both deep-research snapshots dated `2025-06-26`.
- Use `gpt-5.6-terra` for `gpt-5.1-codex-mini`, `computer-use-preview`, `computer-use-preview-2025-03-11`, `gpt-4o-search-preview-2025-03-11`, and `gpt-4o-mini-search-preview-2025-03-11`.
- Use `gpt-audio-1.5` for `gpt-audio-mini-2025-10-06` and `gpt-realtime-2.1-mini` for `gpt-realtime-mini-2025-10-06`.

### March 26 legacy text snapshot retirements

Source batches: `deprecations`.

The March 26, 2026 shutdown lists `gpt-4-0314` and `gpt-4-0125-preview`, including the latter's aliases `gpt-4-turbo-preview` and `gpt-4-turbo-preview-completions`. It recommends `gpt-5`, or `gpt-4.1` for latency-sensitive tasks without reasoning. The source lists `gpt-4-1106-preview` under both March 26 and October 23, with `gpt-5.6-sol` as its October replacement.

### February chat and coding snapshot retirements

Source batches: `deprecations`.

The February 17, 2026 shutdown listed `gpt-5.1-chat-latest` as the replacement for `chatgpt-4o-latest`. The February 12 shutdown of `codex-mini-latest` also ended support for its legacy local shell tool. The notice lists `gpt-5-codex-mini` for the model and the newer shell tool for shell use.

## Fine-tuned and image model replacements

### Fine-tuned replacement bases for the October 23 shutdown

Source batches: `deprecations`, `release-lifecycle`.

For the October 23, 2026 fine-tuned model shutdown, the September 2026 deprecation table lists `gpt-5.6-terra` for `ft-gpt-3.5-turbo`, `ft-babbage-002`, `ft-davinci-002`, and `ft-o4-mini-2025-04-16`. It lists `gpt-5.6-sol` for `ft-gpt-4` and `gpt-5.6-luna` for `ft-gpt-4.1-nano-2025-04-14`.

### December 1 image model consolidation

Source batches: `deprecations`.

Move `gpt-image-1-mini`, `gpt-image-1.5`, and `chatgpt-image-latest` to `gpt-image-2` for the December 1, 2026 shutdown.

### Retired image model IDs

Source batches: `deprecations`.

Use `gpt-image-2` in requests that still reference `dall-e-2` or `dall-e-3`.

## Audio, Realtime, transcription, and moderation replacements

### Legacy transcription shutdown and replacement IDs

Source batches: `api-changelog`, `deprecations`.

The four legacy transcription models listed on August 26 shut down February 26, 2027. Replace `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, and `gpt-4o-transcribe-diarize` with `gpt-transcribe` for files and final transcripts of committed Realtime turns, or `gpt-live-transcribe` for streaming transcription. Both replacements support free-form transcription context, keyword hints, and multiple expected languages.

### January 20 audio, Realtime, and transcription retirements

Source batches: `deprecations`.

For the January 20, 2027 shutdown, use these replacements.

- Use `gpt-realtime-2.1` for `gpt-realtime` and `gpt-4o-realtime`.
- Use `gpt-realtime-2.1-mini` for `gpt-realtime-mini` and `gpt-4o-mini-realtime`.
- Use `gpt-audio-1.5` for `gpt-audio`, `gpt-4o-audio`, `gpt-audio-mini`, and `gpt-4o-mini-audio`.
- The listed successor to `gpt-4o-mini-transcribe-2025-03-20` is `gpt-4o-mini-transcribe-2025-12-15`. For deployments migrating off the legacy transcription family, use the February migration IDs above.

### Audio and Realtime preview model retirements

Source batches: `deprecations`.

The May 7, 2026 shutdown lists `gpt-realtime-1.5` for `gpt-4o-realtime-preview` and its `2025-06-03` and `2024-12-17` snapshots, and `gpt-audio-1.5` for `gpt-4o-audio-preview`. The mini previews `gpt-4o-mini-realtime-preview` and `gpt-4o-mini-audio-preview` were removed the same day, with `gpt-realtime-mini` and `gpt-audio-mini` listed as replacements at shutdown.

### October 2024 audio preview snapshots

Source batches: `release-lifecycle`.

The `2024-10-01` snapshots of `gpt-4o-realtime-preview` and `gpt-4o-audio-preview` shut down October 10, 2025. Replace them with `gpt-realtime-1.5` on Realtime and `gpt-audio-1.5` on Chat Completions, respectively.

### July text-to-speech snapshot shutdown

Source batches: `release-lifecycle`.

The July 23, 2026 shutdown also removed `gpt-4o-mini-tts-2025-03-20`. Use `gpt-4o-mini-tts-2025-12-15` in requests pinned to the old snapshot.

### January audio and Realtime alias changes

Source batches: `release-lifecycle`.

On January 13, 2026, `gpt-audio-mini` and `gpt-realtime-mini` switched to `gpt-audio-mini-2025-12-15` and `gpt-realtime-mini-2025-12-15`, respectively. Use the dated IDs to pin those versions.

### January speech model alias changes

Source batches: `release-lifecycle`.

On January 13, 2026, `gpt-4o-mini-tts` and `gpt-4o-mini-transcribe` switched to `gpt-4o-mini-tts-2025-12-15` and `gpt-4o-mini-transcribe-2025-12-15`, respectively.

### Text moderation model shutdown

Source batches: `release-lifecycle`.

The `text-moderation-007`, `text-moderation-stable`, and `text-moderation-latest` IDs shut down October 27, 2025. Use `omni-moderation-latest` in moderation requests.

## Images, Files, and Video

## File input and image detail

### GPT-5.6 image and PDF detail

Source batches: `gpt-5.6`, `gpt-5.6-update-2`.

Image inputs at `original` or `auto` detail retain their original dimensions, including when detail is omitted. PDF page-image detail is configurable through the Responses `input_file` block, where omitted or `auto` detail can use high page-image detail.

To control page-image detail for a PDF flow on Chat Completions, move the request to Responses and set `input_file.detail` on the file block.

### Expanded file inputs

Source batches: `api-changelog`.

Responses and Chat Completions accept additional document, presentation, spreadsheet, code, and text formats as file inputs.

## Image generation and editing

### Transparent output preview

Source batches: `api-changelog`, `changelog-2026-08`.

The August 20 preview supports transparent output on Images generations and edits and in the Responses image generation tool. Set `"background": "transparent"` and select PNG or WebP output.

For the transparency preview, select `gpt-image-2` or pin the `gpt-image-2-2026-04-21` snapshot.

### JSON image edits

Source batches: `api-changelog`.

For supported image models, send `application/json` to `/v1/images/edits` with an `images` array and, optionally, a `mask`. Reference each input with a `file_id` or `image_url`, as in this request fragment.

```json
{"images":[{"file_id":"file_123"}],"mask":{"file_id":"file_456"}}
```

### Image model IDs and quality settings

Source batches: `changelog-2026-09`.

Select `gpt-image-2.5-sunburst` or `gpt-image-2.5-flare` for generation or editing through the Images API or the Responses image generation tool. Both use `gpt-image-2` token rates and accept `quality` values of `xhigh` and `max`, as in this Images request body.

```json
{"model":"gpt-image-2.5-flare","prompt":"A red ceramic cup on a white table","quality":"xhigh"}
```

### Image output formats and markup-guided editing

Source batches: `changelog-2026-11`.

Select `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` on `/v1/images/generations` or `/v1/images/edits` for adjustable complexity, SVG output, or animated GIF output. Markup-guided editing is available on supported 2.5 and 2.6 image models.

### Image generation through Batch

Source batches: `api-changelog`.

Batch supports the image models in the February 10 release and the April 21 image model.

## Retired Videos API and its historical operations

### Videos API retirement

Source batches: `deprecations`.

The September 24, 2026 shutdown covers the Videos API, `sora-2`, `sora-2-pro`, `sora-2-2025-10-06`, `sora-2-2025-12-08`, and `sora-2-pro-2025-10-06`. The notice lists no replacement.

### Video character references and extensions

Source batches: `api-changelog`.

Use `/v1/videos/characters` for reusable character references and `/v1/videos/extensions` to extend videos. Generations can run up to 20 seconds, the Pro variant supports 1080p, and Batch accepts `POST /v1/videos`.

### Video edits

Source batches: `api-changelog`.

Use `POST /v1/videos/edits` to edit existing videos. Deprecation of `POST /v1/videos/{video_id}/remix` was announced for six months after March 12, 2026.
