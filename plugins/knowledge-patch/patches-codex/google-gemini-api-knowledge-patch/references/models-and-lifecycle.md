# Models, endpoints, and lifecycle operations

Use this reference for model IDs, generation configuration, redirects, and retirement guidance. Dated launch and migration notes retain their historical scope.

## Generation configuration

### 3.8 Flash configuration and limits

_Source: `rolling-2026-09-02`, `latest-model`._

Set `model="gemini-3.8-flash"` in generation requests to use the generally available 3.8 Flash model. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash)

For `gemini-3.8-flash`, replace `thinking_budget` with `generation_config.thinking_level` in Interactions requests. The accepted values are `low`, `medium` (the default), and `high`. Requests using `minimal` need a different level. [Reasoning levels](https://ai.google.dev/gemini-api/docs/latest-model#understanding-reasoning-levels) · [Migration checklist](https://ai.google.dev/gemini-api/docs/latest-model#migrate-to-gemini-3-8-flash)

```json
{
  "model": "gemini-3.8-flash",
  "input": "Summarize this status update in one sentence.",
  "generation_config": {"thinking_level": "low"}
}
```

`gemini-3.8-flash` supports a 1M-token context window and up to 64k output tokens. [Model overview](https://ai.google.dev/gemini-api/docs/latest-model#new-model)

### 3.7 Flash configuration and limits

_Source: `rolling-2026-08-13`, `gemini-3.7`._

Set `model="gemini-3.7-flash"` in generation requests to use the generally available release. Introductory pricing applies through December 31, 2026. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.7-flash)

For `gemini-3.7-flash`, set `generation_config.thinking_level` to `low`, `medium`, or `high` in an Interactions API request. It defaults to `medium`. [Reasoning levels](https://ai.google.dev/gemini-api/docs/latest-model#understanding-reasoning-levels)

```json
{
  "model": "gemini-3.7-flash",
  "input": "Summarize this status update in one sentence.",
  "generation_config": {"thinking_level": "low"}
}
```

`gemini-3.7-flash` has a 1M-token context window, a 64k-token output limit, and the same built-in tools as `gemini-3.6-flash`. [Model overview](https://ai.google.dev/gemini-api/docs/latest-model)

### Production IDs and defaults

_Source: `gemini-3.6`._

Use `gemini-3.6-flash` or `gemini-3.5-flash-lite` for the generally available models. The default `thinking_level` is `medium` for Flash and `minimal` for Flash-Lite. Both support native Computer Use, a 1M-token context window, and up to 64k output tokens.

### Thinking configuration

_Source: `gemini-3.6`._

When migrating to Flash, replace `thinking_budget` with `thinking_level` set to `"medium"` or `"high"`. For Flash-Lite, keep `"minimal"` for high-volume extraction or routing and set `"medium"` or `"high"` for multi-step tool workflows.

### Sampling parameters for 3.6 Flash and 3.5 Flash-Lite

_Source: `gemini-3.6`._

For `gemini-3.6-flash` and `gemini-3.5-flash-lite`, remove `temperature`, `top_p`, and `top_k` from generation config. The two releases ignore these parameters, and future model generations reject them with HTTP 400.

### Candidate count

_Source: `gemini-3.6`._

Remove `candidate_count` when migrating to a 3-series model. These models do not support the parameter.

### Prefilled model turns

_Source: `gemini-3.6`._

For `gemini-3.6-flash`, `gemini-3.5-flash-lite`, and future models, the API returns HTTP 400 when the last non-empty turn is a `model` turn. Remove the trailing prefill and use an Interactions API `system_instruction` to constrain the output.

```python
from google import genai

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-3.6-flash",
    input="Translate 'Hello world' to Spanish.",
    system_instruction="Output only the translation.",
)
```

## Text-generation migration targets and shutdowns

### Model lifecycle metadata

_Source: `rolling-2026-01-12`._

The API now reports the lifecycle stage and deprecation timeline for some models. Use the timeline, when available, to plan model migrations. [Model stages](https://ai.google.dev/api/generate-content#ModelStatus)

### Stable 3.1 Flash-Lite shutdown

_Source: `model-deprecations`._

The earliest announced shutdown date for `gemini-3.1-flash-lite` is May 7, 2027. Migrate generation requests to `gemini-3.5-flash-lite`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### 3 Flash preview replacement

_Source: `model-deprecations`._

Use `gemini-3.6-flash` when migrating requests from `gemini-3-flash-preview`. The schedule gives the replacement with no announced shutdown date. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### Stable 2.5 retirement and replacement guidance

_Source: `model-deprecations`, `release-lifecycle`._

The September 4, 2026 schedule lists no announced shutdown date for `gemini-2.5-pro`, `gemini-2.5-flash`, or `gemini-2.5-flash-lite`. [Pro schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-pro-models) · [Flash schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

An earlier schedule listed migration options of `gemini-3.1-pro-preview` for `gemini-2.5-pro`, `gemini-3.6-flash` for `gemini-2.5-flash`, and `gemini-3.1-flash-lite` for `gemini-2.5-flash-lite`. Exact shutdown dates are communicated in advance.

### 2.5 Pro preview replacement

_Source: `model-deprecations`._

The recommended migration target for `gemini-2.5-pro-preview-03-25`, `gemini-2.5-pro-preview-05-06`, and `gemini-2.5-pro-preview-06-05` is `gemini-3.1-pro-preview`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-pro-models)

### 2.5 Flash preview replacement

_Source: `model-deprecations`._

Migrate `gemini-2.5-flash-preview-05-20` and `gemini-2.5-flash-preview-09-25` requests to `gemini-3.6-flash`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

### September 2.5 Flash-Lite preview migration

_Source: `rolling-2026-03-10`, `rolling-2026-03-31`, `model-deprecations`._

The API scheduled `gemini-2.5-flash-lite-preview-09-2025` to shut down on March 31, 2026. The March 31 replacement recommendation was `gemini-3.1-flash-lite-preview`; the deprecation schedule now recommends the stable ID `gemini-3.1-flash-lite`. Update requests that still reference the September preview. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

### Retired 2.0 Flash and Flash-Lite models

_Source: `rolling-2026-02-18`, `rolling-2026-06-01`, `model-deprecations`._

The API scheduled `gemini-2.0-flash`, `gemini-2.0-flash-001`, `gemini-2.0-flash-lite`, and `gemini-2.0-flash-lite-001` for shutdown on June 1, 2026, with guidance to migrate before that date. The June 1 migration guidance named `gemini-3.5-flash` or `gemini-3.1-flash-lite` for retired 2.0 Flash or Flash-Lite IDs. The deprecation schedule now recommends `gemini-3.6-flash` for `gemini-2.0-flash` and `gemini-2.0-flash-001`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models)

### 2.0 Flash-Lite preview replacement

_Source: `model-deprecations`._

Use `gemini-2.5-flash-lite` for requests still configured with `gemini-2.0-flash-lite-preview` or `gemini-2.0-flash-lite-preview-02-05`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models)

### Preview and experimental model shutdowns

_Source: `rolling-2025-11-04`._

Migrate requests using these model IDs before their scheduled shutdown dates in 2025.

- **November 18** — `gemini-2.5-flash-lite-preview-06-17`, `gemini-2.5-flash-preview-05-20`.
- **December 2** — `gemini-2.0-flash-thinking-exp`, `gemini-2.0-flash-thinking-exp-01-21`, `gemini-2.0-flash-thinking-exp-1219`, `gemini-2.5-pro-preview-03-25`, `gemini-2.5-pro-preview-05-06`, `gemini-2.5-pro-preview-06-05`.
- **December 9** — `gemini-2.0-flash-lite-preview`, `gemini-2.0-flash-lite-preview-02-05`, `gemini-2.0-flash-exp`, `gemini-2.0-pro-exp`, `gemini-2.0-pro-exp-02-05`.

### February 17 model shutdowns

_Source: `rolling-2026-01-15`._

The API scheduled `gemini-2.5-flash-preview-09-25`, `imagen-4.0-generate-preview-06-06`, and `imagen-4.0-ultra-generate-preview-06-06` to shut down on February 17, 2026. Migrate requests using these model IDs before that date. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### 1.5 model shutdown

_Source: `rolling-2025-09-29`._

The API shut down `gemini-1.5-pro`, `gemini-1.5-flash-8b`, and `gemini-1.5-flash` on September 29, 2025. [API changelog](https://ai.google.dev/gemini-api/docs/changelog#09-29-2025)

### 1.0 Pro support ended

_Source: `rolling-2025-02-18`._

As of February 18, 2025, the API has ended support for 1.0 Pro. Update requests to use a supported model. [Supported models](https://ai.google.dev/gemini-api/docs/models/gemini)

### Fine-tuning support ended

_Source: `rolling-2025-05-27`._

The shutdown of the last tunable model ended fine-tuning support across the API on May 27, 2025. [Fine-tuning documentation](https://ai.google.dev/gemini-api/docs/model-tuning)

## Text-generation launch IDs and alias behavior

### Latest aliases and the 3.5 Flash release

_Source: `rolling-2026-01-21`, `rolling-2026-05-19`._

In the January 21, 2026 alias update, `gemini-pro-latest` resolved to `gemini-3-pro-preview` and `gemini-flash-latest` resolved to `gemini-3-flash-preview`. The May 19, 2026 update made `gemini-3.5-flash` generally available and redirected `gemini-flash-latest` to it. [3.5 Flash model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash)

### 3 Pro Preview shutdown announcement and redirect

_Source: `rolling-2026-02-26`, `rolling-2026-03-09`._

The February 26 announcement scheduled `gemini-3-pro-preview` to shut down on March 9, 2026 and advised migration before that cutoff. The March 9 update reports that requests using `gemini-3-pro-preview` resolve to `gemini-3.1-pro-preview`; use that reported redirect behavior for this ID. [Replacement model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview)

### 3.1 Pro Preview custom-tools endpoint

_Source: `rolling-2026-02-19`._

Use `gemini-3.1-pro-preview-customtools` as the model ID when your application combines Bash with custom tools. This endpoint gives custom tools higher priority.

### 3.1 Flash-Lite preview and stable endpoints

_Source: `rolling-2026-03-03`, `rolling-2026-05-07`._

The preview launched as `gemini-3.1-flash-lite-preview`. The generally available release uses `gemini-3.1-flash-lite`. The API scheduled the preview for deprecation on May 11, 2026 and shutdown on May 25, 2026, with requests to be updated to the stable ID. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite) · [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### 2.5 Pro preview IDs, billing, and redirects

_Source: `rolling-2025-04-04`, `rolling-2025-05-06`, `rolling-2025-06-05`, `rolling-2025-06-26`._

The April 4, 2025 billing-enabled public preview used `gemini-2.5-pro-preview-03-25`; the free-tier endpoint at that time was `gemini-2.5-pro-exp-03-25`.

The May 6 preview could be selected explicitly with `gemini-2.5-pro-preview-05-06`, and requests to `gemini-2.5-pro-preview-03-25` then automatically used the May 6 version. The June 5 preview with adaptive thinking used `gemini-2.5-pro-preview-06-05`.

Starting June 26, 2025, requests to `gemini-2.5-pro-preview-03-25` and `gemini-2.5-pro-preview-05-06` redirected to stable `gemini-2.5-pro`. The experimental `gemini-2.5-pro-exp-03-25` shut down that day, with migration guidance to use `gemini-2.5-pro`.

### 2.5 Flash preview deprecation

_Source: `rolling-2025-06-17`._

Switch requests to the stable model ID `gemini-2.5-flash` ahead of the scheduled July 15, 2025 deprecation of `gemini-2.5-flash-preview-04-17`.

### 2.5 Flash-Lite preview

_Source: `rolling-2025-06-17`._

Use `gemini-2.5-flash-lite-preview-06-17` as the model ID for the Flash-Lite preview.

### September preview model IDs

_Source: `rolling-2025-09-25`._

To select a September preview in a generation request, use `gemini-2.5-flash-preview-09-2025` or `gemini-2.5-flash-lite-preview-09-2025` as the model ID. [Model documentation](https://ai.google.dev/gemini-api/docs/models)

### 2.0 Pro experimental preview

_Source: `rolling-2025-02-05`._

The experimental public preview of 2.0 Pro is available under the model ID `gemini-2.0-pro-exp-02-05`.

### 2.0 Flash-Lite experimental preview

_Source: `rolling-2025-02-05`._

The experimental public preview of 2.0 Flash-Lite is available under the model ID `gemini-2.0-flash-lite-preview-02-05`.

## Image model availability and retirement

### Stable image generation model IDs

_Source: `rolling-2026-05-28`._

Use `gemini-3.1-flash-image` or `gemini-3-pro-image` for generally available image generation. [Flash Image model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image) · [Pro Image model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image)

### Lite image generation and editing general availability

_Source: `rolling-2026-06-30`._

Use `gemini-3.1-flash-lite-image` as the generally available model ID for image generation and editing. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-image)

### 2.5 Flash Image shutdown

_Source: `model-deprecations`._

The schedule lists October 2, 2026 as the shutdown date for `gemini-2.5-flash-image`, which was also the replacement for `gemini-2.0-flash-preview-image-generation` and `gemini-2.5-flash-image-preview`. Use `gemini-3.1-flash-image`, the stable successor to the listed replacement `gemini-3.1-flash-image-preview`. [2.5 schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models) · [2.0 schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models) · [3-series schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### Image preview endpoints and stable successors

_Source: `rolling-2026-02-26`, `rolling-2026-05-28`._

Nano Banana 2 launched in preview as `gemini-3.1-flash-image-preview`. The API later deprecated it and `gemini-3-pro-image-preview`, scheduling both to shut down on June 25, 2026. Switch to the corresponding stable IDs, `gemini-3.1-flash-image` and `gemini-3-pro-image`. [Flash Image preview documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image-preview) · [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### Image-generation endpoint shutdown deadline

_Source: `rolling-2025-11-11`._

The API scheduled `gemini-2.0-flash-exp-image-generation` and `gemini-2.0-flash-preview-image-generation` to shut down on November 14, 2025. Migrate image-generation requests that use either model ID.

### 2.5 Flash Image preview shutdown

_Source: `rolling-2025-12-04`._

The API scheduled `gemini-2.5-flash-image-preview` to shut down on January 15, 2026. Migrate image-generation requests that use this model ID before the cutoff.

### Dedicated image-generation models and replacements

_Source: `rolling-2025-02-06`, `rolling-2025-06-24`, `rolling-2025-08-14`, `rolling-2025-11-10`, `rolling-2026-06-15`, `model-deprecations`._

Use `gemini-3.1-flash-image` for requests using `imagen-4.0-generate-001`, `imagen-4.0-ultra-generate-001`, or `imagen-4.0-fast-generate-001`. The API scheduled those endpoints to shut down on August 17, 2026; the announcement directed developers to the deprecation schedule for a stable or preview replacement. The same current destination applies to `imagen-3.0-generate-002`, `imagen-4.0-generate-preview-06-06`, and `imagen-4.0-ultra-generate-preview-06-06`, whose listed replacements were in the retired 4.0 series. [Image model schedule](https://ai.google.dev/gemini-api/docs/deprecations#imagen-models)

`imagen-3.0-generate-002` became generally available for image generation in February 2025 and shut down on November 10, 2025; the migration recommendation at that shutdown was a fourth-generation image model. The fourth-generation Standard and Ultra previews launched as `imagen-4.0-generate-preview-06-06` and `imagen-4.0-ultra-generate-preview-06-06`. Ultra, Standard, and Fast tiers became generally available in August 2025. [Image generation documentation](https://ai.google.dev/gemini-api/docs/imagen)

## Embedding endpoints and migration

### Multimodal embedding preview and stable endpoint

_Source: `rolling-2026-03-10`, `rolling-2026-04-22`, `model-deprecations`._

`gemini-embedding-2-preview` embeds text, images, video, audio, and PDFs in a shared vector space for cross-modal retrieval. The generally available multimodal embedding model uses `gemini-embedding-2`. The deprecation schedule lists August 10, 2026 as the shutdown date for the preview ID written there as `embedding-2-preview`; use `gemini-embedding-2`. [Embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings) · [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

### Stable and legacy text embeddings

_Source: `rolling-2025-07-14`, `rolling-2025-12-03`, `model-deprecations`._

The earliest announced shutdown date for `gemini-embedding-001` is May 14, 2028. Use `gemini-embedding-2` as the replacement for it and for `text-embedding-004`. The API scheduled `text-embedding-004` to shut down on January 14, 2026, with guidance to migrate before the cutoff. [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

The July 2025 recommendation was to move from `gemini-embedding-exp-03-07` to stable `gemini-embedding-001` ahead of its scheduled August 14, 2025 deprecation.

### Legacy embedding shutdown and replacement

_Source: `rolling-2025-09-16`, `model-deprecations`._

`embedding-001`, `embedding-gecko-001`, and `gemini-embedding-exp-03-07` (alias `gemini-embedding-exp`) were initially scheduled to shut down in October 2025. The schedule gives October 30, 2025 as the exact date for all four IDs. Migrate requests using any of them to `gemini-embedding-2`. [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

## Live audio and speech endpoints

### 3.1 Flash Live preview model ID

_Source: `rolling-2026-03-26`._

Set the Live API session model to `gemini-3.1-flash-live-preview` for real-time audio-to-audio dialogue. [Live API documentation](https://ai.google.dev/gemini-api/docs/live-api)

### Live translation preview endpoint

_Source: `model-deprecations`._

Set the Live API session model to `gemini-3.5-live-translate-preview` to select the translation preview. [Live API model list](https://ai.google.dev/gemini-api/docs/deprecations#live-api-models)

### Live audio replacements

_Source: `model-deprecations`._

Use `gemini-3.1-flash-live-preview` for sessions previously configured with `gemini-2.0-flash-live-001` or `gemini-live-2.5-flash-preview`. The schedule also recommends it for `gemini-2.5-flash-native-audio-preview-12-2025`, which has no announced shutdown date. [Live API schedule](https://ai.google.dev/gemini-api/docs/deprecations#live-api-models)

### 3.1 Flash TTS preview model ID

_Source: `rolling-2026-04-15`._

Use `gemini-3.1-flash-tts-preview` as the model ID for text-to-speech requests. [Text-to-speech documentation](https://ai.google.dev/gemini-api/docs/speech-generation)

### Speech synthesis preview replacement

_Source: `model-deprecations`._

Use `gemini-3.1-flash-tts-preview` when migrating from `gemini-2.5-flash-preview-tts` or `gemini-2.5-pro-preview-tts`. Neither 2.5 endpoint has an announced shutdown date in the schedule. [Audio model schedule](https://ai.google.dev/gemini-api/docs/deprecations#audio-models)

### Earlier Live preview IDs and shutdowns

_Source: `rolling-2025-04-09`, `rolling-2025-05-20`, `rolling-2025-09-23`, `rolling-2025-10-20`, `api-changelog`._

`gemini-2.0-flash-live-001` launched as the billing-enabled public preview of the Live API. It and `gemini-live-2.5-flash-preview` were later scheduled for shutdown on December 9, 2025.

`gemini-2.5-flash-exp-native-audio-thinking-dialog` was the experimental Live endpoint for native audio output. It and `gemini-2.5-flash-preview-native-audio-dialog` shut down on October 20, 2025, with a migration target of `gemini-2.5-flash-native-audio-preview-09-2025`, the September 2025 native audio preview.

The December 2025 native audio preview uses `gemini-2.5-flash-native-audio-preview-12-2025`. [Live model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-live)

### Non-streaming speech-to-text

_Source: `rolling-2026-08-26`._

Use `gemini-3.5-transcribe` for generally available non-streaming transcription. It supports per-utterance language detection across 85+ languages, speaker diarization, word-level timestamps, and custom vocabulary biasing for up to 1,000 terms. [Audio transcription guide](https://ai.google.dev/gemini-api/docs/transcribe) · [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe)

### Live speech-to-text

_Source: `rolling-2026-08-26`._

Use `gemini-3.5-transcribe-live` for generally available bidirectional transcription over WebSockets through the Live API. It emits interim and finalized transcription events and supports Smart transcription mode and multiple voice activity detection strategies. [Live transcription guide](https://ai.google.dev/gemini-api/docs/live-api/live-transcribe)

## Video endpoints and retirement

### Stable Omni endpoint and preview retirement

_Source: `rolling-2026-08-27`, `model-deprecations`._

Set `model="gemini-omni-1.1-flash"` to use the generally available endpoint. The API scheduled `gemini-omni-flash-preview` for deprecation on September 30, 2026; the deprecation schedule also lists that date as its endpoint shutdown. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-omni-flash) · [Video model schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-omni-flash-models)

### Conversational video generation and editing

_Source: `rolling-2026-06-30`._

Use `gemini-omni-flash-preview` with the Interactions API in public preview to generate 3–10 second videos at 720p from text prompts or to animate still images. Use follow-up prompts to edit and refine the generated video. [Video generation and editing guide](https://ai.google.dev/gemini-api/docs/omni)

### Veo 3.1 Lite preview model ID

_Source: `rolling-2026-03-31`._

Use `veo-3.1-lite-generate-preview` as the model ID for video generation with Veo 3.1 Lite Preview. [Model documentation](https://ai.google.dev/gemini-api/docs/models/veo-3.1-lite-generate-preview)

### Video generation endpoint shutdowns

_Source: `rolling-2026-06-15`._

The API scheduled `veo-2.0-generate-001`, `veo-3.0-generate-001`, and `veo-3.0-fast-generate-001` to shut down on June 30, 2026. Migrate to `veo-3.1-generate-preview` or `veo-3.1-fast-generate-preview`, or use the generally available 3.1 models on the enterprise platform. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations) · [Enterprise model documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate)

### Veo 3.0 preview replacement

_Source: `rolling-2025-10-15`, `model-deprecations`._

`veo-3.0-generate-preview` and `veo-3.0-fast-generate-preview` were scheduled to shut down on November 12, 2025. Replace them with `veo-3.1-generate-preview` and `veo-3.1-fast-generate-preview`, respectively. [Video model schedule](https://ai.google.dev/gemini-api/docs/deprecations#veo-models)

### Video generation general availability

_Source: `rolling-2025-04-09`._

Use `veo-2.0-generate-001` for generally available video generation from text or images. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

### Veo 3 preview model ID

_Source: `rolling-2025-07-17`._

Use `veo-3.0-generate-preview` to generate video with audio. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

### Fast video generation preview

_Source: `rolling-2025-07-31`._

Veo 3 Fast Preview is available as a separate model for video generation.

## Music, robotics, and Gemma endpoints

### Lyria 3.5 public preview

_Source: `rolling-2026-09-03`._

Set `model="lyria-3.5"` to generate full-length songs with control over duration and structure. The model accepts text and image inputs and returns 44.1 kHz stereo audio. [Model documentation](https://ai.google.dev/gemini-api/docs/models/lyria-3.5) · [Music generation guide](https://ai.google.dev/gemini-api/docs/music-generation)

### Full-length music preview replacement

_Source: `model-deprecations`._

Use `lyria-3.5` when migrating requests from `lyria-3-pro-preview`. The schedule gives the replacement with no announced shutdown date. [Music model schedule](https://ai.google.dev/gemini-api/docs/deprecations#lyria-models)

### Lyria 3 music generation previews

_Source: `rolling-2026-03-25`._

Use `lyria-3-clip-preview` for 30-second music clips and `lyria-3-pro-preview` for full-length songs. Both models accept text and image inputs and generate 48 kHz stereo audio. [Music generation guide](https://ai.google.dev/gemini-api/docs/music-generation)

### Robotics ER 2 public preview endpoints

_Source: `rolling-2026-07-30`._

Use `gemini-robotics-er-2-preview` for spatial reasoning, code execution, multi-step tool orchestration, finding moments in video, progress classification, and multi-robot coordination, or use `gemini-robotics-er-2-streaming-preview` for real-time text output in a bidirectional Live API session. Both endpoints accept text, image, video, and audio inputs and support blocking function calls for physical robot actions. [Robotics overview](https://ai.google.dev/gemini-api/docs/robotics-overview) · [Robotics streaming guide](https://ai.google.dev/gemini-api/docs/robotics-streaming)

### Robotics preview migrations

_Source: `rolling-2026-04-14`, `rolling-2026-07-30`, `model-deprecations`._

`gemini-robotics-er-1.6-preview` added instrument reading for robotics requests. The API scheduled `gemini-robotics-er-1.5-preview` to shut down on April 30, 2026, at 9 a.m. PST and recommended migration to the 1.6 preview.

The API subsequently scheduled `gemini-robotics-er-1.6-preview` to shut down on August 31, 2026. Migrate requests using that ID to `gemini-robotics-er-2-preview`. [Robotics documentation](https://ai.google.dev/gemini-api/docs/robotics-overview) · [Robotics model schedule](https://ai.google.dev/gemini-api/docs/deprecations#robotics-models)

### Gemma 4 API model IDs

_Source: `rolling-2026-04-02`._

Use `gemma-4-26b-a4b-it` or `gemma-4-31b-it` as the model ID in Gemini API requests. Both models are also available in AI Studio. [Gemma documentation](https://ai.google.dev/gemma/docs/core)

### Instruction-tuned preview availability

_Source: `rolling-2025-05-20`._

Use `gemma-3n-e4b-it` to access the instruction-tuned preview through the API.

## Managed agents and research

### Managed Agents public preview

_Source: `rolling-2026-05-19`._

Deploy stateful agents that run in isolated, hosted Linux sandboxes. [Managed Agents quickstart](https://ai.google.dev/gemini-api/docs/managed-agents-quickstart)

### Antigravity Agent preview ID

_Source: `rolling-2026-05-19`._

Use `antigravity-preview-05-2026` to select the general-purpose managed agent in public preview. It can write and execute code, manage files, and browse the web inside its sandbox. [Antigravity Agent guide](https://ai.google.dev/gemini-api/docs/antigravity-agent)

### Managed-agent default and model selection

_Source: `gemini-3.6`, `gemini-3.7`, `latest-model`._

Requests using `agent="antigravity-preview-05-2026"` run on `gemini-3.8-flash` by default, and the Antigravity SDK also defaults to `gemini-3.8-flash`. Use `agent_config` to select the underlying model for a managed agent request. [Managed agent update](https://ai.google.dev/gemini-api/docs/latest-model#updated-antigravity-agent)

### Deep Research preview model IDs

_Source: `rolling-2026-04-21`._

Use `deep-research-preview-04-2026` for research streamed to a client UI or `deep-research-max-preview-04-2026` for more comprehensive automated context gathering and synthesis. Both previews support collaborative planning, visualizations, MCP server integration, and File Search. [Deep Research documentation](https://ai.google.dev/gemini-api/docs/deep-research)

## Media inputs, video controls, and Live sessions

Use this reference for media input methods, video generation controls, and Live connection behavior.

### File input and video understanding

#### Inline video size limit

_Source: `rolling-2025-03-12`._

Send video files smaller than 20 MB directly in the request as inline media. [Inline video documentation](https://ai.google.dev/gemini-api/docs/vision#inline-video)

#### Cloud Storage and presigned URL inputs

_Source: `rolling-2026-01-08`._

The API accepts files from Cloud Storage buckets and presigned URLs from public or private databases as inputs. The file size limit increased from 20 MB to 100 MB. [File input methods guide](https://ai.google.dev/gemini-api/docs/file-input-methods)

#### Video input for image generation

_Source: `rolling-2026-05-28`._

Pass a directly uploaded video or a public YouTube URL alongside a text prompt to generate an image. This input is supported only by `gemini-3.1-flash-image`. [Video-to-image generation guide](https://ai.google.dev/gemini-api/docs/image-generation#video-to-image)

#### Agentic video understanding

_Source: `rolling-2026-09-01`._

Agentic video understanding is available through the Interactions API and `generateContent` with `gemini-3.7-flash`, `gemini-3.6-flash`, and `gemini-3.5-flash-lite`. The model navigates the video timeline and requests transcripts, frames, or audio tracks on demand. [Agentic video understanding guide](https://ai.google.dev/gemini-api/docs/video-understanding#agentic-video-understanding)

### Veo generation controls

#### Image-to-video input for Veo 3 Preview

_Source: `rolling-2025-07-31`._

Veo 3 Preview now accepts a source image for video generation. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

#### Regional availability of `allow_adult`

_Source: `rolling-2025-08-07`._

Image-to-video requests in restricted regions now support the `allow_adult` setting. [Video generation parameters](https://ai.google.dev/gemini-api/docs/video?example=dialogue#veo-model-parameters)

#### Third-generation video generation general availability

_Source: `rolling-2025-09-09`._

The standard and Fast variants are generally available. Video generation requests can select an aspect ratio and output resolution and specify a seed. [Video generation options](https://ai.google.dev/gemini-api/docs/video#model-features)

#### 3.1 video generation public preview

_Source: `rolling-2025-10-15`._

Veo 3.1 and 3.1 Fast entered public preview. The release added video generation guided by up to three reference images. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

#### Veo 3 output durations

_Source: `rolling-2025-10-15`._

Veo 3 video generation requests can select 4, 6, or 8 seconds of output. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

#### Veo 4K output and portrait support

_Source: `rolling-2026-01-13`._

Veo video generation now offers 4K output and expands portrait video support across all output resolutions. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

#### Veo 3.1 video extension

_Source: `api-changelog`._

The Veo 3.1 preview release supports extending clips previously generated by Veo. [Veo 3.1 documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

#### Veo 3.1 first and last frames

_Source: `api-changelog`._

Provide a first-frame image and a last-frame image to guide the start and end of a new clip in the Veo 3.1 preview release. [Veo 3.1 documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

### Omni video controls

#### Video extension

_Source: `rolling-2026-08-27`._

Use the `extend` task or request an extension directly in a prompt to generate a continuation at the end of an existing clip. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

#### First- and last-frame interpolation

_Source: `rolling-2026-08-27`._

Use the `image_to_video` task with up to two images. Supply two images to set the first and last frames of the generated video. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

#### Output resolution

_Source: `rolling-2026-08-27`._

Set `video_config.resolution` to `"360p"`, `"720p"` (the default), `"1080p"`, or `"4k"`. The API upscales 1080p and 4K output. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

```json
{"video_config": {"resolution": "1080p"}}
```

### Live sessions, turns, and usage

#### Session continuity

_Source: `rolling-2025-04-09`._

Use the handle provided through `session_resumption` to resume a Live session after reconnecting. The server can retain session state for up to 24 hours.

Enable sliding-window context compression to extend Live sessions beyond the uncompressed context limit.

The server sends a `GoAway` message before closing a Live connection, giving the client time to prepare to reconnect.

#### Voice activity, interruption, and turn coverage

_Source: `rolling-2025-04-09`._

Adjust automatic voice activity detection sensitivity, or disable automatic detection and send `activityStart` and `activityEnd` to mark turns explicitly.

Configure whether user activity interrupts the model while it is responding.

Choose whether turns include all incoming audio and video or only input captured during detected speech.

#### Input media resolution

_Source: `rolling-2025-04-09`._

Choose the resolution of input media to trade off input quality and token usage.

#### Speech output language and preview voices

_Source: `rolling-2025-04-09`._

Set the audio output language in `speechConfig`. The April 2025 Live preview adds two voices and 30 languages.

#### Token usage reporting

_Source: `rolling-2025-04-09`._

Read `usageMetadata` on Live server messages for token counts broken down by modality and by prompt or response.

### Streaming speech generation

#### Streaming speech generation

_Source: `rolling-2026-06-17`._

To receive audio incrementally from `gemini-3.1-flash-tts-preview`, call `streamGenerateContent` or set `stream: true` in the Interactions API request. [Text-to-speech streaming guide](https://ai.google.dev/gemini-api/docs/speech-generation#streaming)
