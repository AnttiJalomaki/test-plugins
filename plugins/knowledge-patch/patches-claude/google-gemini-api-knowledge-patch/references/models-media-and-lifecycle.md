# Models, Media, and Lifecycle

Dated launch, redirect, and migration notes describe the guidance recorded at that time. A scheduled shutdown remains a schedule unless the item states that the endpoint shut down. Migration targets from the deprecation schedule appear alongside the relevant model families.

## Configure text generation and thinking

### 3.8 Flash endpoint, thinking, and limits

*Attribution: `rolling-2026-09-02` (2026-09-02); `latest-model` (2026-12-01).*

**Recorded 2026-09-02:** Set `model="gemini-3.8-flash"` in generation requests to use the generally available 3.8 Flash model. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash)

**Recorded 2026-12-01:** For `gemini-3.8-flash`, replace `thinking_budget` with `generation_config.thinking_level` in Interactions requests. The accepted values are `low`, `medium` (the default), and `high`. Requests using `minimal` need a different level. [Reasoning levels](https://ai.google.dev/gemini-api/docs/latest-model#understanding-reasoning-levels) · [Migration checklist](https://ai.google.dev/gemini-api/docs/latest-model#migrate-to-gemini-3-8-flash)

```json
{
  "model": "gemini-3.8-flash",
  "input": "Summarize this status update in one sentence.",
  "generation_config": {"thinking_level": "low"}
}
```

**Recorded 2026-12-01:** `gemini-3.8-flash` supports a 1M-token context window and up to 64k output tokens. [Model overview](https://ai.google.dev/gemini-api/docs/latest-model#new-model)

### 3.7 Flash endpoint, thinking, and limits

*Attribution: `rolling-2026-08-13` (2026-08-13); `gemini-3.7` (2026-12-01).*

**Recorded 2026-08-13:** Set `model="gemini-3.7-flash"` in generation requests to use the generally available release. Introductory pricing applies through December 31, 2026. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.7-flash)

**Recorded 2026-12-01:** For `gemini-3.7-flash`, set `generation_config.thinking_level` to `low`, `medium`, or `high` in an Interactions API request. It defaults to `medium`. [Reasoning levels](https://ai.google.dev/gemini-api/docs/latest-model#understanding-reasoning-levels)

```json
{
  "model": "gemini-3.7-flash",
  "input": "Summarize this status update in one sentence.",
  "generation_config": {"thinking_level": "low"}
}
```

**Recorded 2026-12-01:** `gemini-3.7-flash` has a 1M-token context window, a 64k-token output limit, and the same built-in tools as `gemini-3.6-flash`. [Model overview](https://ai.google.dev/gemini-api/docs/latest-model)

### Production IDs and defaults

*Attribution: `gemini-3.6` (2026-07-21).*

Use `gemini-3.6-flash` or `gemini-3.5-flash-lite` for the generally available models. The default `thinking_level` is `medium` for Flash and `minimal` for Flash-Lite. Both support native Computer Use, a 1M-token context window, and up to 64k output tokens.

### Thinking configuration

*Attribution: `gemini-3.6` (2026-07-21).*

When migrating to Flash, replace `thinking_budget` with `thinking_level` set to `"medium"` or `"high"`. For Flash-Lite, keep `"minimal"` for high-volume extraction or routing and set `"medium"` or `"high"` for multi-step tool workflows.

### Sampling parameters

*Attribution: `gemini-3.6` (2026-07-21).*

Remove `temperature`, `top_p`, and `top_k` from generation config. The two releases ignore these parameters, and future model generations reject them with HTTP 400.

### Candidate count

*Attribution: `gemini-3.6` (2026-07-21).*

Remove `candidate_count` when migrating to a 3-series model. These models do not support the parameter.

### Prefilled model turns

*Attribution: `gemini-3.6` (2026-07-21).*

For these releases and future models, the API returns HTTP 400 when the last non-empty turn is a `model` turn. Remove the trailing prefill and use an Interactions API `system_instruction` to constrain the output.

```python
from google import genai

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-3.6-flash",
    input="Translate 'Hello world' to Spanish.",
    system_instruction="Output only the translation.",
)
```

## Migrate text model endpoints and aliases

### Model lifecycle metadata

*Attribution: `rolling-2026-01-12` (2026-01-12).*

The API now reports the lifecycle stage and deprecation timeline for some models. Use the timeline, when available, to plan model migrations. [Model stages](https://ai.google.dev/api/generate-content#ModelStatus)

### Stable 3.1 Flash-Lite shutdown

*Attribution: `model-deprecations` (2026-12-01).*

The earliest announced shutdown date for `gemini-3.1-flash-lite` is May 7, 2027. Migrate generation requests to `gemini-3.5-flash-lite`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### 3 Flash preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Use `gemini-3.6-flash` when migrating requests from `gemini-3-flash-preview`. The schedule gives the replacement with no announced shutdown date. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### Stable 2.5 lifecycle and migration targets

*Attribution: `model-deprecations` (2026-12-01); `release-lifecycle` (2026-12-01).*

The September 4, 2026 schedule lists no announced shutdown date for
`gemini-2.5-pro`, `gemini-2.5-flash`, or `gemini-2.5-flash-lite`.
An earlier schedule listed migration options of `gemini-3.1-pro-preview` for
`gemini-2.5-pro`, `gemini-3.6-flash` for `gemini-2.5-flash`, and
`gemini-3.1-flash-lite` for `gemini-2.5-flash-lite`; exact shutdown dates
are communicated in advance.
[Pro schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-pro-models) · [Flash schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

### 2.5 Pro preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

The recommended migration target for `gemini-2.5-pro-preview-03-25`, `gemini-2.5-pro-preview-05-06`, and `gemini-2.5-pro-preview-06-05` is `gemini-3.1-pro-preview`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-pro-models)

### 2.5 Flash preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Migrate `gemini-2.5-flash-preview-05-20` and `gemini-2.5-flash-preview-09-25` requests to `gemini-3.6-flash`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

### September 2.5 Flash-Lite preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

The schedule now recommends the stable ID `gemini-3.1-flash-lite` for requests using `gemini-2.5-flash-lite-preview-09-2025`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models)

### 2.0 Flash replacement

*Attribution: `model-deprecations` (2026-12-01).*

The schedule now recommends `gemini-3.6-flash` for requests using `gemini-2.0-flash` or `gemini-2.0-flash-001`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models)

### 2.0 Flash-Lite preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Use `gemini-2.5-flash-lite` for requests still configured with `gemini-2.0-flash-lite-preview` or `gemini-2.0-flash-lite-preview-02-05`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models)

### 1.0 Pro support ended

*Attribution: `rolling-2025-02-18` (2025-02-18).*

As of February 18, 2025, the API has ended support for 1.0 Pro. Update requests to use a supported model. [Supported models](https://ai.google.dev/gemini-api/docs/models/gemini)

### 1.5 model shutdown

*Attribution: `rolling-2025-09-29` (2025-09-29).*

The API shut down `gemini-1.5-pro`, `gemini-1.5-flash-8b`, and `gemini-1.5-flash` on September 29, 2025. [API changelog](https://ai.google.dev/gemini-api/docs/changelog#09-29-2025)

### Fine-tuning support ended

*Attribution: `rolling-2025-05-27` (2025-05-27).*

The shutdown of the last tunable model ended fine-tuning support across the API on May 27, 2025. [Fine-tuning documentation](https://ai.google.dev/gemini-api/docs/model-tuning)

### Experimental 2.0 preview endpoints

*Attribution: `rolling-2025-02-05` (2025-02-05).*

**Recorded 2025-02-05:** The experimental public preview of 2.0 Pro is available under the model ID `gemini-2.0-pro-exp-02-05`.

**Recorded 2025-02-05:** The experimental public preview of 2.0 Flash-Lite is available under the model ID `gemini-2.0-flash-lite-preview-02-05`.

### 2.5 Pro preview access, redirects, and experimental shutdown

*Attribution: `rolling-2025-04-04` (2025-04-04); `rolling-2025-05-06` (2025-05-06); `rolling-2025-06-05` (2025-06-05); `rolling-2025-06-26` (2025-06-26).*

**Recorded 2025-04-04:** `gemini-2.5-pro-preview-03-25` is available as a billing-enabled public preview. For free-tier requests, continue to use `gemini-2.5-pro-exp-03-25`.

**Recorded 2025-05-06:** Use `gemini-2.5-pro-preview-05-06` to select the May 6 preview explicitly. Requests using `gemini-2.5-pro-preview-03-25` automatically use the May 6 version.

**Recorded 2025-06-05:** Use `gemini-2.5-pro-preview-06-05` to select the June 5 preview with adaptive thinking. Starting June 26, 2025, requests to `gemini-2.5-pro-preview-05-06` redirect to `gemini-2.5-pro`.

**Recorded 2025-06-26:** Starting June 26, 2025, requests to `gemini-2.5-pro-preview-03-25` redirect to the stable model `gemini-2.5-pro`.

**Recorded 2025-06-26:** `gemini-2.5-pro-exp-03-25` shut down on June 26, 2025. Update requests to use `gemini-2.5-pro`.

### 2.5 previews and scheduled preview shutdowns

*Attribution: `rolling-2025-06-17` (2025-06-17); `rolling-2025-09-25` (2025-09-25); `rolling-2025-11-04` (2025-11-04); `rolling-2026-01-15` (2026-01-15).*

**Recorded 2025-06-17:** Switch requests to the stable model ID `gemini-2.5-flash` ahead of the scheduled July 15, 2025 deprecation of `gemini-2.5-flash-preview-04-17`.

**Recorded 2025-06-17:** Use `gemini-2.5-flash-lite-preview-06-17` as the model ID for the Flash-Lite preview.

**Recorded 2025-09-25:** To select a September preview in a generation request, use `gemini-2.5-flash-preview-09-2025` or `gemini-2.5-flash-lite-preview-09-2025` as the model ID. [Model documentation](https://ai.google.dev/gemini-api/docs/models)

**Recorded 2025-11-04:** Migrate requests using these model IDs before their scheduled shutdown dates in 2025.

- **November 18** — `gemini-2.5-flash-lite-preview-06-17`, `gemini-2.5-flash-preview-05-20`.
- **December 2** — `gemini-2.0-flash-thinking-exp`, `gemini-2.0-flash-thinking-exp-01-21`, `gemini-2.0-flash-thinking-exp-1219`, `gemini-2.5-pro-preview-03-25`, `gemini-2.5-pro-preview-05-06`, `gemini-2.5-pro-preview-06-05`.
- **December 9** — `gemini-2.0-flash-lite-preview`, `gemini-2.0-flash-lite-preview-02-05`, `gemini-2.0-flash-exp`, `gemini-2.0-pro-exp`, `gemini-2.0-pro-exp-02-05`.

**Recorded 2026-01-15:** The API scheduled `gemini-2.5-flash-preview-09-25`, `imagen-4.0-generate-preview-06-06`, and `imagen-4.0-ultra-generate-preview-06-06` to shut down on February 17, 2026. Migrate requests using these model IDs before that date. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### Text model alias and redirect changes

*Attribution: `rolling-2026-01-21` (2026-01-21); `rolling-2026-03-09` (2026-03-09); `rolling-2026-05-19` (2026-05-19).*

**Recorded 2026-01-21:** Requests using `gemini-pro-latest` now resolve to `gemini-3-pro-preview`. Requests using `gemini-flash-latest` now resolve to `gemini-3-flash-preview`.

**Recorded 2026-03-09:** Requests using `gemini-3-pro-preview` now resolve to `gemini-3.1-pro-preview`. [Replacement model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview)

**Recorded 2026-05-19:** Use `gemini-3.5-flash` as the model ID for the generally available release. Requests using `gemini-flash-latest` now resolve to this model. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash)

### 2.0 Flash and Flash-Lite shutdowns

*Attribution: `rolling-2026-02-18` (2026-02-18).*

The API scheduled `gemini-2.0-flash`, `gemini-2.0-flash-001`, `gemini-2.0-flash-lite`, and `gemini-2.0-flash-lite-001` for shutdown on June 1, 2026. Migrate requests using any of these model IDs before that date. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### 3 Pro Preview shutdown

*Attribution: `rolling-2026-02-26` (2026-02-26).*

The API scheduled `gemini-3-pro-preview` to shut down on March 9, 2026. Migrate requests using this model ID before the cutoff. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### 3.1 Flash-Lite launch and preview retirement

*Attribution: `rolling-2026-03-03` (2026-03-03); `rolling-2026-05-07` (2026-05-07).*

**Recorded 2026-03-03:** The 3.1 Flash-Lite preview launched with the model ID `gemini-3.1-flash-lite-preview`. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-preview)

**Recorded 2026-05-07:** Use `gemini-3.1-flash-lite` as the model ID for the generally available release. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite)

**Recorded 2026-05-07:** The API scheduled `gemini-3.1-flash-lite-preview` for deprecation on May 11, 2026, and shutdown on May 25, 2026. Update requests to use the stable model ID. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### September Flash-Lite preview shutdown and initial replacement

*Attribution: `rolling-2026-03-10` (2026-03-10); `rolling-2026-03-31` (2026-03-31).*

**Recorded 2026-03-10:** The API scheduled `gemini-2.5-flash-lite-preview-09-2025` to shut down on March 31, 2026. Update requests that still reference this ID. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

**Recorded 2026-03-31:** Replace `gemini-2.5-flash-lite-preview-09-2025` with `gemini-3.1-flash-lite-preview` in generation requests. [Replacement model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-preview)

### Replacement models for 2.0 Flash and Flash-Lite

*Attribution: `rolling-2026-06-01` (2026-06-01).*

For requests using a retired 2.0 Flash or Flash-Lite model ID, set the model to `gemini-3.5-flash` or `gemini-3.1-flash-lite`. [3.5 Flash documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash) · [3.1 Flash-Lite documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite)

### Instruction-tuned preview availability

*Attribution: `rolling-2025-05-20` (2025-05-20).*

Use `gemma-3n-e4b-it` to access the instruction-tuned preview through the API.

### Gemma 4 API model IDs

*Attribution: `rolling-2026-04-02` (2026-04-02).*

Use `gemma-4-26b-a4b-it` or `gemma-4-31b-it` as the model ID in Gemini API requests. Both models are also available in AI Studio. [Gemma documentation](https://ai.google.dev/gemma/docs/core)

## Generate and edit images

### Stable image generation model IDs

*Attribution: `rolling-2026-05-28` (2026-05-28).*

Use `gemini-3.1-flash-image` or `gemini-3-pro-image` for generally available image generation. [Flash Image model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image) · [Pro Image model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image)

### Lite image generation and editing general availability

*Attribution: `rolling-2026-06-30` (2026-06-30).*

Use `gemini-3.1-flash-lite-image` as the generally available model ID for image generation and editing. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-image)

### Video input for image generation

*Attribution: `rolling-2026-05-28` (2026-05-28).*

Pass a directly uploaded video or a public YouTube URL alongside a text prompt to generate an image. This input is supported only by `gemini-3.1-flash-image`. [Video-to-image generation guide](https://ai.google.dev/gemini-api/docs/image-generation#video-to-image)

### 2.5 Flash Image input token count

*Attribution: `rolling-2025-11-04` (2025-11-04).*

2.5 Flash Image now counts each input image as 258 tokens, down from 1,290, reducing input costs for image editing. [Image generation documentation](https://ai.google.dev/gemini-api/docs/image-generation)

### 2.5 Flash Image shutdown

*Attribution: `model-deprecations` (2026-12-01).*

The schedule lists October 2, 2026 as the shutdown date for `gemini-2.5-flash-image`, which was also the replacement for `gemini-2.0-flash-preview-image-generation` and `gemini-2.5-flash-image-preview`. Use `gemini-3.1-flash-image`, the stable successor to the listed replacement `gemini-3.1-flash-image-preview`. [2.5 schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-flash-models) · [2.0 schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.0-models) · [3-series schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-3-models)

### Dedicated image-generation endpoint replacement

*Attribution: `model-deprecations` (2026-12-01).*

Use `gemini-3.1-flash-image` for requests using `imagen-4.0-generate-001`, `imagen-4.0-ultra-generate-001`, or `imagen-4.0-fast-generate-001`. The same destination applies to `imagen-3.0-generate-002`, `imagen-4.0-generate-preview-06-06`, and `imagen-4.0-ultra-generate-preview-06-06`, whose listed replacements were in the retired 4.0 series. [Image model schedule](https://ai.google.dev/gemini-api/docs/deprecations#imagen-models)

### Imagen 3 launch and shutdown

*Attribution: `rolling-2025-02-06` (2025-02-06); `rolling-2025-11-10` (2025-11-10).*

**Recorded 2025-02-06:** The model ID `imagen-3.0-generate-002` is generally available for image generation requests.

**Recorded 2025-11-10:** `imagen-3.0-generate-002` shut down on November 10, 2025. Switch image-generation requests to a fourth-generation image model. [Replacement models](https://ai.google.dev/gemini-api/docs/imagen#imagen-4) | [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### Imagen 4 previews, general availability, and shutdown schedule

*Attribution: `rolling-2025-06-24` (2025-06-24); `rolling-2025-08-14` (2025-08-14); `rolling-2026-06-15` (2026-06-15).*

**Recorded 2025-06-24:** The Standard and Ultra image-generation previews launched under the model IDs `imagen-4.0-generate-preview-06-06` and `imagen-4.0-ultra-generate-preview-06-06`, respectively. [Image generation documentation](https://ai.google.dev/gemini-api/docs/image-generation)

**Recorded 2025-08-14:** The fourth-generation image models are generally available in Ultra, Standard, and Fast tiers. [Image generation documentation](https://ai.google.dev/gemini-api/docs/imagen)

**Recorded 2026-06-15:** The API scheduled `imagen-4.0-generate-001`, `imagen-4.0-ultra-generate-001`, and `imagen-4.0-fast-generate-001` to shut down on August 17, 2026. Consult the deprecation schedule to select a stable or preview replacement. [Image model deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations#imagen-models)

### 3.1 Flash Image Preview model ID

*Attribution: `rolling-2026-02-26` (2026-02-26).*

Use `gemini-3.1-flash-image-preview` as the model ID for image generation with Nano Banana 2, which launched in preview. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image-preview)

### Image preview model shutdowns

*Attribution: `rolling-2026-05-28` (2026-05-28).*

The API deprecated `gemini-3.1-flash-image-preview` and `gemini-3-pro-image-preview` and scheduled both to shut down on June 25, 2026. Switch to the corresponding stable model IDs before the cutoff. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### Image-generation endpoint shutdown deadline

*Attribution: `rolling-2025-11-11` (2025-11-11).*

The API scheduled `gemini-2.0-flash-exp-image-generation` and `gemini-2.0-flash-preview-image-generation` to shut down on November 14, 2025. Migrate image-generation requests that use either model ID.

### 2.5 Flash Image preview shutdown

*Attribution: `rolling-2025-12-04` (2025-12-04).*

The API scheduled `gemini-2.5-flash-image-preview` to shut down on January 15, 2026. Migrate image-generation requests that use this model ID before the cutoff.

## Generate, extend, and edit video

### Stable Omni endpoint and preview retirement

*Attribution: `rolling-2026-08-27` (2026-08-27); `model-deprecations` (2026-12-01).*

**Recorded 2026-08-27:** Set `model="gemini-omni-1.1-flash"` to use the generally available endpoint. The API scheduled `gemini-omni-flash-preview` for deprecation on September 30, 2026. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-omni-flash)

**Recorded 2026-12-01:** The schedule lists September 30, 2026 as the endpoint shutdown date for `gemini-omni-flash-preview`. [Video model schedule](https://ai.google.dev/gemini-api/docs/deprecations#gemini-omni-flash-models)

### Video extension

*Attribution: `rolling-2026-08-27` (2026-08-27).*

Use the `extend` task or request an extension directly in a prompt to generate a continuation at the end of an existing clip. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

### First- and last-frame interpolation

*Attribution: `rolling-2026-08-27` (2026-08-27).*

Use the `image_to_video` task with up to two images. Supply two images to set the first and last frames of the generated video. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

### Output resolution

*Attribution: `rolling-2026-08-27` (2026-08-27).*

Set `video_config.resolution` to `"360p"`, `"720p"` (the default), `"1080p"`, or `"4k"`. The API upscales 1080p and 4K output. [Omni guide](https://ai.google.dev/gemini-api/docs/omni)

```json
{"video_config": {"resolution": "1080p"}}
```

### Conversational video generation and editing

*Attribution: `rolling-2026-06-30` (2026-06-30).*

Use `gemini-omni-flash-preview` with the Interactions API in public preview to generate 3–10 second videos at 720p from text prompts or to animate still images. Use follow-up prompts to edit and refine the generated video. [Video generation and editing guide](https://ai.google.dev/gemini-api/docs/omni)

### Veo 3.1 preview inputs, extension, and frame control

*Attribution: `rolling-2025-10-15` (2025-10-15); `api-changelog` (2026-12-01).*

**Recorded 2025-10-15:** Veo 3.1 and 3.1 Fast entered public preview. The release added video generation guided by up to three reference images. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

**Recorded 2026-12-01:** The Veo 3.1 preview release supports extending clips previously generated by Veo. [Veo 3.1 documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

**Recorded 2026-12-01:** Provide a first-frame image and a last-frame image to guide the start and end of a new clip in the Veo 3.1 preview release. [Veo 3.1 documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

### Veo 3.1 Lite preview model ID

*Attribution: `rolling-2026-03-31` (2026-03-31).*

Use `veo-3.1-lite-generate-preview` as the model ID for video generation with Veo 3.1 Lite Preview. [Model documentation](https://ai.google.dev/gemini-api/docs/models/veo-3.1-lite-generate-preview)

### Veo 4K output and portrait support

*Attribution: `rolling-2026-01-13` (2026-01-13).*

Veo video generation now offers 4K output and expands portrait video support across all output resolutions. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

### Regional availability of `allow_adult`

*Attribution: `rolling-2025-08-07` (2025-08-07).*

Image-to-video requests in restricted regions now support the `allow_adult` setting. [Video generation parameters](https://ai.google.dev/gemini-api/docs/video?example=dialogue#veo-model-parameters)

### Veo 3 output durations

*Attribution: `rolling-2025-10-15` (2025-10-15).*

Veo 3 video generation requests can select 4, 6, or 8 seconds of output. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video#veo-3.1)

### Veo 2 and Veo 3 endpoints and generation controls

*Attribution: `rolling-2025-04-09` (2025-04-09); `rolling-2025-07-17` (2025-07-17); `rolling-2025-07-31` (2025-07-31); `rolling-2025-09-09` (2025-09-09).*

**Recorded 2025-04-09:** Use `veo-2.0-generate-001` for generally available video generation from text or images. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

**Recorded 2025-07-17:** Use `veo-3.0-generate-preview` to generate video with audio. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

**Recorded 2025-07-31:** Veo 3 Preview now accepts a source image for video generation. [Video generation documentation](https://ai.google.dev/gemini-api/docs/video)

**Recorded 2025-07-31:** Veo 3 Fast Preview is available as a separate model for video generation.

**Recorded 2025-09-09:** The standard and Fast variants are generally available. Video generation requests can select an aspect ratio and output resolution and specify a seed. [Video generation options](https://ai.google.dev/gemini-api/docs/video#model-features)

### Veo 3 preview shutdown and replacements

*Attribution: `rolling-2025-10-15` (2025-10-15); `model-deprecations` (2026-12-01).*

**Recorded 2025-10-15:** `veo-3.0-generate-preview` and `veo-3.0-fast-generate-preview` were scheduled to shut down on November 12, 2025.

**Recorded 2026-12-01:** Replace `veo-3.0-generate-preview` with `veo-3.1-generate-preview` and `veo-3.0-fast-generate-preview` with `veo-3.1-fast-generate-preview`. [Video model schedule](https://ai.google.dev/gemini-api/docs/deprecations#veo-models)

### Video generation endpoint shutdowns

*Attribution: `rolling-2026-06-15` (2026-06-15).*

The API scheduled `veo-2.0-generate-001`, `veo-3.0-generate-001`, and `veo-3.0-fast-generate-001` to shut down on June 30, 2026. Migrate to `veo-3.1-generate-preview` or `veo-3.1-fast-generate-preview`, or use the generally available 3.1 models on the enterprise platform. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations) · [Enterprise model documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate)

## Supply files and understand video

### Inline video size limit

*Attribution: `rolling-2025-03-12` (2025-03-12).*

Send video files smaller than 20 MB directly in the request as inline media. [Inline video documentation](https://ai.google.dev/gemini-api/docs/vision#inline-video)

### Cloud Storage and presigned URL inputs

*Attribution: `rolling-2026-01-08` (2026-01-08).*

The API accepts files from Cloud Storage buckets and presigned URLs from public or private databases as inputs. The file size limit increased from 20 MB to 100 MB. [File input methods guide](https://ai.google.dev/gemini-api/docs/file-input-methods)

### Agentic video understanding

*Attribution: `rolling-2026-09-01` (2026-09-01).*

Agentic video understanding is available through the Interactions API and `generateContent` with `gemini-3.7-flash`, `gemini-3.6-flash`, and `gemini-3.5-flash-lite`. The model navigates the video timeline and requests transcripts, frames, or audio tracks on demand. [Agentic video understanding guide](https://ai.google.dev/gemini-api/docs/video-understanding#agentic-video-understanding)

## Embed multimodal data and migrate embedding endpoints

### Multimodal embedding preview and stable endpoint

*Attribution: `rolling-2026-03-10` (2026-03-10); `rolling-2026-04-22` (2026-04-22).*

**Recorded 2026-03-10:** Use `gemini-embedding-2-preview` to embed text, images, video, audio, and PDFs in a shared vector space for cross-modal retrieval. [Embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings)

**Recorded 2026-04-22:** Use `gemini-embedding-2` as the model ID for the generally available multimodal embedding model. [Embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings)

### Stable embedding shutdown

*Attribution: `model-deprecations` (2026-12-01).*

The earliest announced shutdown date for `gemini-embedding-001` is May 14, 2028. Use `gemini-embedding-2` as the replacement for it and for `text-embedding-004`. [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

### Embedding preview shutdown

*Attribution: `model-deprecations` (2026-12-01).*

The schedule lists August 10, 2026 as the shutdown date for the preview ID listed as `embedding-2-preview`. Use the stable ID `gemini-embedding-2`. [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

### Legacy embedding shutdown and replacement

*Attribution: `rolling-2025-09-16` (2025-09-16); `model-deprecations` (2026-12-01).*

**Recorded 2025-09-16:** `embedding-001`, `embedding-gecko-001`, and `gemini-embedding-exp-03-07` (alias `gemini-embedding-exp`) were scheduled to shut down in October 2025. [Embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings)

**Recorded 2026-12-01:** The schedule gives October 30, 2025 as the exact shutdown date for `embedding-001`, `embedding-gecko-001`, `gemini-embedding-exp`, and `gemini-embedding-exp-03-07`. Migrate requests using any of those IDs to `gemini-embedding-2`. [Embedding model schedule](https://ai.google.dev/gemini-api/docs/deprecations#embedding-models)

### Experimental text embedding deprecation

*Attribution: `rolling-2025-07-14` (2025-07-14).*

Switch text embedding requests to the stable `gemini-embedding-001` model ahead of the scheduled August 14, 2025 deprecation of `gemini-embedding-exp-03-07`.

### Text embedding endpoint shutdown

*Attribution: `rolling-2025-12-03` (2025-12-03).*

The API scheduled `text-embedding-004` to shut down on January 14, 2026. Migrate embedding requests that use this model ID before the cutoff.

## Configure Live audio and transcription

### 3.1 Flash Live preview model ID

*Attribution: `rolling-2026-03-26` (2026-03-26).*

Set the Live API session model to `gemini-3.1-flash-live-preview` for real-time audio-to-audio dialogue. [Live API documentation](https://ai.google.dev/gemini-api/docs/live-api)

### Live translation preview endpoint

*Attribution: `model-deprecations` (2026-12-01).*

Set the Live API session model to `gemini-3.5-live-translate-preview` to select the translation preview. [Live API model list](https://ai.google.dev/gemini-api/docs/deprecations#live-api-models)

### Live audio replacements

*Attribution: `model-deprecations` (2026-12-01).*

Use `gemini-3.1-flash-live-preview` for sessions previously configured with `gemini-2.0-flash-live-001` or `gemini-live-2.5-flash-preview`. The schedule also recommends it for `gemini-2.5-flash-native-audio-preview-12-2025`, which has no announced shutdown date. [Live API schedule](https://ai.google.dev/gemini-api/docs/deprecations#live-api-models)

### Non-streaming speech-to-text

*Attribution: `rolling-2026-08-26` (2026-08-26).*

Use `gemini-3.5-transcribe` for generally available non-streaming transcription. It supports per-utterance language detection across 85+ languages, speaker diarization, word-level timestamps, and custom vocabulary biasing for up to 1,000 terms. [Audio transcription guide](https://ai.google.dev/gemini-api/docs/transcribe) · [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe)

### Live speech-to-text

*Attribution: `rolling-2026-08-26` (2026-08-26).*

Use `gemini-3.5-transcribe-live` for generally available bidirectional transcription over WebSockets through the Live API. It emits interim and finalized transcription events and supports Smart transcription mode and multiple voice activity detection strategies. [Live transcription guide](https://ai.google.dev/gemini-api/docs/live-api/live-transcribe)

### Live audio preview endpoint selection

*Attribution: `rolling-2025-04-09` (2025-04-09); `rolling-2025-05-20` (2025-05-20); `rolling-2025-09-23` (2025-09-23); `api-changelog` (2026-12-01).*

**Recorded 2025-04-09:** Use `gemini-2.0-flash-live-001` to connect to the billing-enabled public preview of the Live API. [Live API documentation](https://ai.google.dev/gemini-api/docs/live)

**Recorded 2025-05-20:** Use `gemini-2.5-flash-exp-native-audio-thinking-dialog` for experimental Live API sessions with native audio output. [Live API guide](https://ai.google.dev/gemini-api/docs/live-guide#native-audio-output)

**Recorded 2025-09-23:** Set the Live API session model to `gemini-2.5-flash-native-audio-preview-09-2025` to use the September 2025 native audio preview. [Live API guide](https://ai.google.dev/gemini-api/docs/live-guide)

**Recorded 2026-12-01:** Set the Live API session model to `gemini-2.5-flash-native-audio-preview-12-2025` to select the December 2025 native audio preview. [Model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-live)

### Native audio preview shutdowns

*Attribution: `rolling-2025-10-20` (2025-10-20).*

The Live API shut down `gemini-2.5-flash-preview-native-audio-dialog` and `gemini-2.5-flash-exp-native-audio-thinking-dialog` on October 20, 2025. Migrate sessions using either ID to `gemini-2.5-flash-native-audio-preview-09-2025`.

### Live API shutdown deadline

*Attribution: `rolling-2025-10-20` (2025-10-20).*

The Live API scheduled `gemini-2.0-flash-live-001` and `gemini-live-2.5-flash-preview` for shutdown on December 9, 2025.

### Session resumption

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Use the handle provided through `session_resumption` to resume a Live session after reconnecting. The server can retain session state for up to 24 hours.

### Sliding-window context compression

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Enable sliding-window context compression to extend Live sessions beyond the uncompressed context limit.

### Disconnect notice

*Attribution: `rolling-2025-04-09` (2025-04-09).*

The server sends a `GoAway` message before closing a Live connection, giving the client time to prepare to reconnect.

### Voice activity detection

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Adjust automatic voice activity detection sensitivity, or disable automatic detection and send `activityStart` and `activityEnd` to mark turns explicitly.

### Interruption handling

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Configure whether user activity interrupts the model while it is responding.

### Turn coverage

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Choose whether turns include all incoming audio and video or only input captured during detected speech.

### Input media resolution

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Choose the resolution of input media to trade off input quality and token usage.

### Speech output language

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Set the audio output language in `speechConfig`. The preview adds two voices and 30 languages.

### Token usage reporting

*Attribution: `rolling-2025-04-09` (2025-04-09).*

Read `usageMetadata` on Live server messages for token counts broken down by modality and by prompt or response.

## Synthesize speech and music

### Text-to-speech endpoint and incremental audio

*Attribution: `rolling-2026-04-15` (2026-04-15); `rolling-2026-06-17` (2026-06-17).*

**Recorded 2026-04-15:** Use `gemini-3.1-flash-tts-preview` as the model ID for text-to-speech requests. [Text-to-speech documentation](https://ai.google.dev/gemini-api/docs/speech-generation)

**Recorded 2026-06-17:** To receive audio incrementally from `gemini-3.1-flash-tts-preview`, call `streamGenerateContent` or set `stream: true` in the Interactions API request. [Text-to-speech streaming guide](https://ai.google.dev/gemini-api/docs/speech-generation#streaming)

### Speech synthesis preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Use `gemini-3.1-flash-tts-preview` when migrating from `gemini-2.5-flash-preview-tts` or `gemini-2.5-pro-preview-tts`. Neither 2.5 endpoint has an announced shutdown date in the schedule. [Audio model schedule](https://ai.google.dev/gemini-api/docs/deprecations#audio-models)

### Lyria 3.5 public preview

*Attribution: `rolling-2026-09-03` (2026-09-03).*

Set `model="lyria-3.5"` to generate full-length songs with control over duration and structure. The model accepts text and image inputs and returns 44.1 kHz stereo audio. [Model documentation](https://ai.google.dev/gemini-api/docs/models/lyria-3.5) · [Music generation guide](https://ai.google.dev/gemini-api/docs/music-generation)

### Full-length music preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Use `lyria-3.5` when migrating requests from `lyria-3-pro-preview`. The schedule gives the replacement with no announced shutdown date. [Music model schedule](https://ai.google.dev/gemini-api/docs/deprecations#lyria-models)

### Lyria 3 music generation previews

*Attribution: `rolling-2026-03-25` (2026-03-25).*

Use `lyria-3-clip-preview` for 30-second music clips and `lyria-3-pro-preview` for full-length songs. Both models accept text and image inputs and generate 48 kHz stereo audio. [Music generation guide](https://ai.google.dev/gemini-api/docs/music-generation)

## Ground responses, execute code, and control computers

### Code execution inputs, graph output, and grounding

*Attribution: `rolling-2025-02-05` (2025-02-05); `rolling-2025-05-20` (2025-05-20); `rolling-2025-12-17` (2025-12-17).*

**Recorded 2025-02-05:** Code execution can accept a file as input and return a graph generated by the code.

**Recorded 2025-05-20:** Configure code execution and Search grounding together in the same `generateContent` request. [Code execution](https://ai.google.dev/gemini-api/docs/code-execution) | [Search grounding](https://ai.google.dev/gemini-api/docs/grounding)

**Recorded 2025-12-17:** Use the code execution tool with `gemini-3-flash-preview` to process images during a generation request. [Code execution with images](https://ai.google.dev/gemini-api/docs/code-execution#images)

### Search grounding for 2.0 Pro Experimental

*Attribution: `rolling-2025-02-28` (2025-02-28).*

Use Search as a tool with `gemini-2.0-pro-exp-02-05` to ground generated responses in search results. [Grounding documentation](https://ai.google.dev/gemini-api/docs/grounding)

### URL context general availability and 2.0 Flash cutoff

*Attribution: `rolling-2025-08-18` (2025-08-18).*

The URL context tool is generally available. Experimental URL context support for `gemini-2.0-flash` was scheduled to end on August 25, 2025. [URL context documentation](https://ai.google.dev/gemini-api/docs/url-context)

### Maps grounding availability

*Attribution: `rolling-2025-10-17` (2025-10-17); `rolling-2026-03-18` (2026-03-18).*

**Recorded 2025-10-17:** The Maps grounding tool is generally available for generating responses informed by place data. [Maps grounding documentation](https://ai.google.dev/gemini-api/docs/maps-grounding)

**Recorded 2026-03-18:** The Maps grounding tool now supports 3-series models for responses grounded in place data. [Supported models](https://ai.google.dev/gemini-api/docs/maps-grounding#supported_models)

### GMP Contextual View shutdown

*Attribution: `rolling-2026-06-15` (2026-06-15).*

The experimental GMP Contextual View tool, a fixed interface for Maps grounding outputs, was scheduled to shut down on June 15, 2026. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### File Search and visual citations

*Attribution: `rolling-2025-11-06` (2025-11-06); `rolling-2026-05-05` (2026-05-05).*

**Recorded 2025-11-06:** The File Search API entered public preview, enabling you to ground generated responses in your own data. [File Search documentation](https://ai.google.dev/gemini-api/docs/file-search)

**Recorded 2026-05-05:** File Search can now embed and search images directly using `gemini-embedding-2`. Grounding metadata includes `media_id` for visual citations and `page_numbers` to locate the supporting information. [File Search guide](https://ai.google.dev/gemini-api/docs/file-search)

### Context caching for 2.0 Flash

*Attribution: `rolling-2025-04-16` (2025-04-16).*

Context caching is available for `gemini-2.0-flash`, so repeated generation requests can reuse cached input. [Model documentation](https://ai.google.dev/gemini-api/docs/models#gemini-2.0-flash)

### 3.1 Pro Preview custom-tools endpoint

*Attribution: `rolling-2026-02-19` (2026-02-19).*

Use `gemini-3.1-pro-preview-customtools` as the model ID when your application combines Bash with custom tools. This endpoint gives custom tools higher priority.

### Computer Use tool support

*Attribution: `rolling-2026-01-29` (2026-01-29).*

You can include the Computer Use tool in requests to `gemini-3-pro-preview` and `gemini-3-flash-preview`.

### Computer Use public preview

*Attribution: `rolling-2026-06-24` (2026-06-24).*

The Computer Use tool is in public preview on `gemini-3.5-flash`, with built-in support for browser, mobile, and desktop environments. The preview supports simplified actions with intents and configurable safety policies, and includes prompt injection detection. [Computer Use guide](https://ai.google.dev/gemini-api/docs/computer-use)

## Run research, managed agents, and robotics

### Deep Research preview model IDs

*Attribution: `rolling-2026-04-21` (2026-04-21).*

Use `deep-research-preview-04-2026` for research streamed to a client UI or `deep-research-max-preview-04-2026` for more comprehensive automated context gathering and synthesis. Both previews support collaborative planning, visualizations, MCP server integration, and File Search. [Deep Research documentation](https://ai.google.dev/gemini-api/docs/deep-research)

### Managed Agents and Antigravity public previews

*Attribution: `rolling-2026-05-19` (2026-05-19).*

**Recorded 2026-05-19:** Deploy stateful agents that run in isolated, hosted Linux sandboxes. [Managed Agents quickstart](https://ai.google.dev/gemini-api/docs/managed-agents-quickstart)

**Recorded 2026-05-19:** Use `antigravity-preview-05-2026` to select the general-purpose managed agent in public preview. It can write and execute code, manage files, and browse the web inside its sandbox. [Antigravity Agent guide](https://ai.google.dev/gemini-api/docs/antigravity-agent)

### Managed agent model selection

*Attribution: `gemini-3.6` (2026-07-21); `gemini-3.7` (2026-12-01); `latest-model` (2026-12-01).*

`antigravity-preview-05-2026` runs on `gemini-3.8-flash` by default.
The Antigravity SDK also defaults to `gemini-3.8-flash`.
Use `agent_config` to select the underlying model for a managed agent request.
[Managed agent update](https://ai.google.dev/gemini-api/docs/latest-model#updated-antigravity-agent)

### Robotics ER 2 public preview endpoints

*Attribution: `rolling-2026-07-30` (2026-07-30).*

Use `gemini-robotics-er-2-preview` for spatial reasoning, code execution, multi-step tool orchestration, finding moments in video, progress classification, and multi-robot coordination, or use `gemini-robotics-er-2-streaming-preview` for real-time text output in a bidirectional Live API session. Both endpoints accept text, image, video, and audio inputs and support blocking function calls for physical robot actions. [Robotics overview](https://ai.google.dev/gemini-api/docs/robotics-overview) · [Robotics streaming guide](https://ai.google.dev/gemini-api/docs/robotics-streaming)

### Robotics 1.6 preview replacement

*Attribution: `model-deprecations` (2026-12-01).*

Migrate requests using `gemini-robotics-er-1.6-preview` to `gemini-robotics-er-2-preview`. [Robotics model schedule](https://ai.google.dev/gemini-api/docs/deprecations#robotics-models)

### Robotics 1.5 and 1.6 preview lifecycle

*Attribution: `rolling-2026-04-14` (2026-04-14); `rolling-2026-07-30` (2026-07-30).*

**Recorded 2026-04-14:** Set the model ID to `gemini-robotics-er-1.6-preview` for robotics requests that need instrument reading. [Robotics documentation](https://ai.google.dev/gemini-api/docs/robotics-overview)

**Recorded 2026-04-14:** The API scheduled `gemini-robotics-er-1.5-preview` to shut down on April 30, 2026, at 9 a.m. PST. Migrate requests to `gemini-robotics-er-1.6-preview`. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

**Recorded 2026-07-30:** The API scheduled `gemini-robotics-er-1.6-preview` to shut down on August 31, 2026. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

## Regional availability

### Additional supported regions

*Attribution: `rolling-2025-02-19` (2025-02-19).*

As of February 19, 2025, the API and AI Studio are available in Kosovo, Greenland, and the Faroe Islands. [Supported regions](https://ai.google.dev/gemini-api/docs/available-regions)
