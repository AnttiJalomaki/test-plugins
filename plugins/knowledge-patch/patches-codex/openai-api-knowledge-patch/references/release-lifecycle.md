# Release Lifecycle and Migrations

## Lifecycle and notice periods

### Model retirement notice (deprecations)

Minimum notice is six months for generally available models and three months for specialized variants. Preview notice can be shorter, for example two weeks, and safety or compliance issues can shorten these windows. Dedicated capacity can sometimes extend access after shutdown.

### Legacy and deprecated status (release-lifecycle)

A legacy model or endpoint stops receiving updates and may be deprecated later. A deprecation announcement takes effect immediately and gives a shutdown date, when standard API access ends. Active users of a deprecated model are notified by email.

## APIs, workflows, and fine-tuning

### Assistants API shutdown (api-changelog)

The Assistants API shut down August 26, 2026. Migrate generation to Responses and conversation state to the Conversations API.

### Reusable prompt, Evals, and Agent Builder deprecations (api-changelog)

Deprecation of reusable prompt objects, the Evals platform, and Agent Builder was announced June 3, 2026.

### Legacy Images and Realtime beta removal (api-changelog)

The legacy image models identified in the May 12 notice and the Realtime beta interface were removed that day. Move to a supported image model and the generally available Realtime interface.

### Reusable prompt object shutdown (deprecations)

The November 30, 2026 shutdown covers the reusable prompt objects and the `v1/prompts` API. Move reusable prompt content into application code.

### Evals read-only period and shutdown (deprecations)

Existing evals became read-only October 31, 2026, ahead of the scheduled November 30 shutdown of the Evals API and dashboard. The transition includes evaluation graders, and Promptfoo is a documented migration option.

### Agent Builder shutdown (deprecations)

Agent Builder was scheduled to shut down November 30, 2026, with ChatKit remaining available. Migrate Agent Builder workflows to the Agents SDK or Workspace Agents.

### Self-serve fine-tuning cutoff (deprecations)

Organizations needed a prior training run to create jobs starting May 7, 2026, and inference on a fine-tuned model in the previous 60 days starting July 2. Remaining customers lose the ability to create jobs on January 6, 2027, and inference remains available until the underlying base model is deprecated.

### October 23 fine-tuned model retirements (deprecations; release-lifecycle)

The October 23, 2026 shutdown lists `gpt-5.6-terra` as the replacement base model for `ft-gpt-3.5-turbo`, `ft-o4-mini-2025-04-16`, `ft-babbage-002`, and `ft-davinci-002`. Use `gpt-5.6-sol` for `ft-gpt-4` and `gpt-5.6-luna` for `ft-gpt-4.1-nano-2025-04-14`.

The July 2026 capture had listed `gpt-5.4-mini` for `ft-gpt-3.5-turbo`, `ft-babbage-002`, and `ft-davinci-002`, `gpt-5.5` for `ft-gpt-4`, and `gpt-5.4-nano` for `ft-gpt-4.1-nano-2025-04-14`. The September capture updates those mappings to the GPT-5.6 model IDs above.

## Text and reasoning model migrations

### December 11 text and reasoning snapshots (deprecations)

For the December 11, 2026 shutdown, use these replacements.

- Use `gpt-5.6-sol` for `gpt-5-2025-08-07` and `o3-2025-04-16`.
- Use `gpt-5.6-terra` for `gpt-5-mini-2025-08-07`.
- Use `gpt-5.6-luna` for `gpt-5-nano-2025-08-07`.
- Use `gpt-5.6-sol` with `reasoning.mode: "pro"` in Responses for `gpt-5-pro-2025-10-06` and `o3-pro-2025-06-10`.

### October 23 base model and alias retirements (deprecations)

The October 23, 2026 shutdown lists these replacements.

- Use `gpt-5.6-terra` for `gpt-3.5-turbo-0125`, `gpt-3.5-turbo`, `gpt-3.5-turbo-completions`, `o4-mini`, and `o4-mini-2025-04-16`.
- Use `gpt-5.6-sol` for `gpt-4-0613`, `gpt-4`, `gpt-4-0613-completions`, `gpt-4-completions`, `gpt-4-turbo`, `gpt-4-turbo-2024-04-09`, `gpt-4-turbo-completions`, `gpt-4o-2024-05-13`, `o1`, `o1-2024-12-17`, `o3-mini`, and `o3-mini-2025-01-31`.
- Use `gpt-5.6-sol` with `reasoning.mode: "pro"` in Responses for `o1-pro` and `o1-pro-2025-03-19`.
- Use `gpt-5.6-luna` for `gpt-4.1-nano` and `gpt-4.1-nano-2025-04-14`, and `gpt-image-2` for `gpt-image-1`.

### September 28 legacy text retirement (deprecations; release-lifecycle)

The September 28, 2026 shutdown covers `gpt-3.5-turbo-instruct`, `gpt-3.5-turbo-1106`, `babbage-002`, and `davinci-002`. The recommended replacement is `gpt-5.6-terra`.

The July 2026 capture had listed `gpt-5.4-mini` or `gpt-5-mini`. The September capture updates all four mappings to `gpt-5.6-terra`.

### August 10 chat snapshots (deprecations)

Use `gpt-5.6-sol` for `gpt-5.2-chat-latest` and `gpt-5.3-chat-latest`, which shut down August 10, 2026.

### July 23 model retirements (deprecations; release-lifecycle)

For models removed July 23, 2026, use these replacements.

- Use `gpt-5.6-sol` for `gpt-5-chat-latest`, `gpt-5.1-chat-latest`, `gpt-5-codex`, `gpt-5.1-codex`, `gpt-5.1-codex-max`, `gpt-5.2-codex`, `o3-deep-research`, `o4-mini-deep-research`, and both deep-research snapshots dated `2025-06-26`.
- Use `gpt-5.6-terra` for `gpt-5.1-codex-mini`, `computer-use-preview`, `computer-use-preview-2025-03-11`, `gpt-4o-search-preview-2025-03-11`, and `gpt-4o-mini-search-preview-2025-03-11`.
- Use `gpt-audio-1.5` for `gpt-audio-mini-2025-10-06` and `gpt-realtime-2.1-mini` for `gpt-realtime-mini-2025-10-06`.

The July 23, 2026 shutdown also removed `gpt-4o-mini-tts-2025-03-20`. Use `gpt-4o-mini-tts-2025-12-15` in requests pinned to the old snapshot.

### March 26 legacy text snapshot retirements (deprecations)

The March 26, 2026 shutdown lists `gpt-4-0314` and `gpt-4-0125-preview`, including the latter's aliases `gpt-4-turbo-preview` and `gpt-4-turbo-preview-completions`. It recommends `gpt-5`, or `gpt-4.1` for latency-sensitive tasks without reasoning. The source lists `gpt-4-1106-preview` under both March 26 and October 23, with `gpt-5.6-sol` as its October replacement.

### February chat and coding snapshot retirements (deprecations)

The February 17, 2026 shutdown listed `gpt-5.1-chat-latest` as the replacement for `chatgpt-4o-latest`. The February 12 shutdown of `codex-mini-latest` also ended support for its legacy local shell tool. The notice lists `gpt-5-codex-mini` for the model and the newer shell tool for shell use.

## Audio, transcription, and Realtime migrations

### Legacy transcription shutdown (api-changelog; deprecations)

The four legacy transcription models listed on August 26 shut down February 26, 2027. Use the file transcription replacement for files and final transcripts of committed Realtime turns, or the live replacement for streaming transcription. Both support free-form transcription context, keyword hints, and multiple expected languages.

Replace `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, and `gpt-4o-transcribe-diarize` with `gpt-transcribe` for file or committed-turn transcription and `gpt-live-transcribe` for streaming.

### January 20 audio, Realtime, and transcription retirements (deprecations)

For the January 20, 2027 shutdown, use these replacements.

- Use `gpt-realtime-2.1` for `gpt-realtime` and `gpt-4o-realtime`.
- Use `gpt-realtime-2.1-mini` for `gpt-realtime-mini` and `gpt-4o-mini-realtime`.
- Use `gpt-audio-1.5` for `gpt-audio`, `gpt-4o-audio`, `gpt-audio-mini`, and `gpt-4o-mini-audio`.
- The listed successor to `gpt-4o-mini-transcribe-2025-03-20` is `gpt-4o-mini-transcribe-2025-12-15`. For deployments migrating off the legacy transcription family, use the February migration IDs above.

### Audio and Realtime preview model retirements (deprecations)

The May 7, 2026 shutdown lists `gpt-realtime-1.5` for `gpt-4o-realtime-preview` and its `2025-06-03` and `2024-12-17` snapshots, and `gpt-audio-1.5` for `gpt-4o-audio-preview`. The mini previews `gpt-4o-mini-realtime-preview` and `gpt-4o-mini-audio-preview` were removed the same day, with `gpt-realtime-mini` and `gpt-audio-mini` listed as replacements at shutdown.

### January audio and Realtime alias changes (release-lifecycle)

On January 13, 2026, `gpt-audio-mini` and `gpt-realtime-mini` switched to `gpt-audio-mini-2025-12-15` and `gpt-realtime-mini-2025-12-15`, respectively. Use the dated IDs to pin those versions.

### January speech model alias changes (release-lifecycle)

On January 13, 2026, `gpt-4o-mini-tts` and `gpt-4o-mini-transcribe` switched to `gpt-4o-mini-tts-2025-12-15` and `gpt-4o-mini-transcribe-2025-12-15`, respectively.

### October 2024 audio preview snapshots (release-lifecycle)

The `2024-10-01` snapshots of `gpt-4o-realtime-preview` and `gpt-4o-audio-preview` shut down October 10, 2025. Replace them with `gpt-realtime-1.5` on Realtime and `gpt-audio-1.5` on Chat Completions, respectively.

## Image and video model migrations

### December 1 image model consolidation (deprecations)

Move `gpt-image-1-mini`, `gpt-image-1.5`, and `chatgpt-image-latest` to `gpt-image-2` for the December 1, 2026 shutdown.

### Videos API retirement (deprecations)

The September 24, 2026 shutdown covers the Videos API, `sora-2`, `sora-2-pro`, `sora-2-2025-10-06`, `sora-2-2025-12-08`, and `sora-2-pro-2025-10-06`. The notice lists no replacement.

### Retired image model IDs (deprecations)

Use `gpt-image-2` in requests that still reference `dall-e-2` or `dall-e-3`.

## Moderation migrations

### Text moderation model shutdown (release-lifecycle)

The `text-moderation-007`, `text-moderation-stable`, and `text-moderation-latest` IDs shut down October 27, 2025. Use `omni-moderation-latest` in moderation requests.
