# Multimodal processing and pipelines

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Chat templates and multimodal message inputs

### Audio sampling rate in chat templates (2026-09-huggingface-transformers-release-notes)

In 5.18.0, `apply_chat_template()` forwards the supplied `sampling_rate` to the processor call. [^source-1]

### Audio tracks in video chat inputs (4.51.0)

Processor chat templates can load the audio track from a video input for models that accept audio.

### BatchFeature tensor stacking (5.0.0)

`BatchFeature` can stack lists and nested lists of PyTorch tensors when converting features to tensors. [^source-2]

### Chat generation with multiple images (4.51.0)

`Llama4ForConditionalGeneration` accepts multiple images in a single chat turn. With a compatible instruction-tuned checkpoint and two image URLs, use `flex_attention` for the bfloat16 loading recipe and pass the tokenized chat template to `generate`.

```python
import torch
from transformers import AutoProcessor, Llama4ForConditionalGeneration

processor = AutoProcessor.from_pretrained(checkpoint)
model = Llama4ForConditionalGeneration.from_pretrained(
    checkpoint,
    attn_implementation="flex_attention",
    device_map="auto",
    torch_dtype=torch.bfloat16,
)
messages = [
    {"role": "user", "content": [
        {"type": "image", "url": first_image_url},
        {"type": "image", "url": second_image_url},
        {"type": "text", "text": "Compare these images."},
    ]},
]
inputs = processor.apply_chat_template(
    messages, add_generation_prompt=True, tokenize=True,
    return_dict=True, return_tensors="pt",
).to(model.device)
output = model.generate(**inputs, max_new_tokens=128)
answer = processor.batch_decode(output[:, inputs["input_ids"].shape[-1]:])[0]
```

### Custom chat-template prefilling (5.9.0)

`apply_chat_template()` can prefill custom fields such as `reasoning_content` and `thinking`. With a template that renders the field, put the partial response in that field on the final assistant message. [^source-3]

```python
messages = [
    {"role": "user", "content": "What is 2 + 2?"},
    {"role": "assistant", "reasoning_content": "Start by adding"},
]
```

### Image URL objects in multimodal chat (5.2.0)

A multimodal processor's `apply_chat_template()` accepts an image content item with a nested URL object. [^source-4]

```python
messages = [
    {
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": image_url}},
            {"type": "text", "text": "Describe this image."},
        ],
    }
]
inputs = processor.apply_chat_template(
    messages, tokenize=True, return_dict=True, return_tensors="pt"
)
```

### In-memory videos in chat templates (4.55.0)

Pass in-memory video directly as video content to a processor's `apply_chat_template()`. The input can be supplied without writing the video to a file. [^source-5]

### Multiple raw chat templates (4.52.1)

A checkpoint can save and load multiple chat templates as separate raw template files.

### PIL images in chat templates (4.57.0)

Processor `apply_chat_template()` handles PIL images when loading message content. [^source-6]

### String content in processor chat templates (5.7.0)

A processor's `apply_chat_template()` can handle a plain string as a message's `content`. [^source-7]

```python
prompt = processor.apply_chat_template(
    [{"role": "user", "content": "Hello"}], tokenize=False
)
```

### Tokenized chat-template result (5.0.0)

Tokenizing with `tokenizer.apply_chat_template()` now returns a `BatchEncoding` by default. Read `inputs["input_ids"]` for the IDs or unpack the encoding into `generate()` to pass the attention mask too. [^source-8]

```python
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt")
output = model.generate(**inputs)
```

### Unpadded multimodal token types (5.4.0)

Multimodal token-type inputs can be supplied as unpadded lists. [^source-9]

## Response parsing and tool schemas

### Integer tool arguments in parsed responses (2026-10-huggingface-transformers-release-notes)

In 5.20.0, `parse_response()` accepts whole-number floats such as `3.0` for tool arguments declared as integers. [^source-10]

### JSON schemas for methods (5.2.0)

`get_json_schema()` accepts instance methods, static methods, and class methods for tool definitions. [^source-11]

### Non-string choices in tool schemas (github-releases)

In 5.14.0, `get_json_schema()` can process docstring choices with non-string values, such as numbers. [Schema generation, #47072](https://github.com/huggingface/transformers/pull/47072)

### Processor response parsing (5.5.0)

Processors expose `parse_response()` for parsing generated responses with a response schema. The response parsing spec again supports regular-expression substitutions. [^source-12]

### Python-style tool-call parsing (2026-11-huggingface-transformers-release-notes)

In 5.24.0, response parsing supports the `python-call-list` content parser. The `unquoted_keys` parser also handles bare keys with surrounding whitespace. [^source-13]

### Response parsing transformations (5.16.0)

Response parsing supports path transforms and joining repeated values. [Parser changes, #47648](https://github.com/huggingface/transformers/pull/47648)

### Response schema persistence (5.3.0)

`response_schema` survives saving and reloading. [^source-14]

### Streaming chat response parsing (5.13.0)

Chat parsing can operate incrementally as a generated response streams in. [^source-15]

### Tool schemas for container annotations (2026-09-huggingface-transformers-release-notes)

In 5.18.0, `get_json_schema()` retains item types and enum values in unions involving `list`, `dict`, and `Literal`. Bare `list` and `tuple` annotations map to arrays, and bare `dict` maps to an object. [^source-16]

### Tool schemas for enums (2026-11-huggingface-transformers-release-notes)

In 5.23.0, `get_json_schema()` supports `Enum` annotations and raises on unsupported custom classes. In 5.24.0, it also accepts argument types in parentheses in docstrings. [^source-17] [^source-18]

## Processor loading and image preprocessing

### Backbone feature selection on reload (5.2.0)

`TimmBackbone` preserves the configured `out_features` across save and load. [^source-19]

### Center cropping (4.57.0)

Fast image preprocessing now matches the slow implementation's `center_crop` behavior. [^source-20]

### Fast image preprocessing coverage (4.55.0)

Fast image processors now cover a keypoint detector, a semantic segmentation family, and three vision-language variants. [^source-21]

### Fast image preprocessing on CPU and CUDA (4.52.1)

The newly supported fast image processors use torch and torchvision transforms and can preprocess images on either CPU or CUDA. [^source-22]

### Fixed-budget image preprocessing and video masks

**Fixed-budget image preprocessing (5.5.0).**

The vision processor preserves the image’s aspect ratio while resizing both dimensions to multiples of 48 and fitting one of the supported budgets per image (70, 140, 280 by default, 560, or 1,120 soft tokens). Leave ImageNet normalization off because the patch embedding scales pixel values to `[-1, 1]`. [^source-23]

**Vision attention masks for video (5.5.0).**

The same vision model now applies its vision mask to video inputs. [^source-24]

### Image decoding (2026-10-huggingface-transformers-release-notes)

The image decoding path moves to `torchcodec` in 5.20.0. [^source-25]

### Image processor backend detection (4.56.0)

Read the image processor's `is_fast` attribute to check whether it uses the fast implementation. [^source-26]

### Image resize rounding (5.1.0)

`JanusImageProcessor` rounds fractional resize dimensions to the nearest integer. This can change the pixels produced by existing preprocessing calls. [^source-27]

### Image resizing on CUDA (5.15.1)

CUDA image resizing falls back to bicubic when Lanczos interpolation is requested. [^source-28]

### Image-guided object detection queries (2026-10-huggingface-transformers-release-notes)

In 5.19.0, `embed_image_query()` selects the box with the highest objectness score. Existing reference images can produce different query embeddings and detections. [^source-29]

### Image-text tokenizer defaults (5.1.0)

`Siglip2Tokenizer` applies the text preprocessing defaults used during training. [^source-30]

### Keypoint-matching visualization (4.55.0)

Use `visualize_keypoint_matching()` to display matched points. The previous `plot_keypoint_matching()` method is deprecated. [^source-31]

### Loading legacy image processors (5.3.0)

`from_dict()` works with older repository-provided image processor classes that omit `valid_kwargs`. [^source-32]

### Padded box prompts in segmentation (5.6.0)

The affected segmentation processor now returns `input_boxes_labels` for batches containing box prompts padded with `None`. [^source-33]

### PIL and Pillow processor dependencies

**PIL-backed image processors (5.5.0).**

PIL-backed image processors can load and run in environments without `torchvision`. [^source-34]

**Image processor loading with Pillow (2026-09-huggingface-transformers-release-notes).**

In 5.18.0, `AutoImageProcessor` can load Pillow-backed processors in an environment with Pillow alone. [^source-35]

### Processor defaults (2026-11-huggingface-transformers-release-notes)

In 5.23.0, processing defaults move to the processor class. Check class attributes when overriding defaults in a custom processor. [^source-36]

### Processor loading options (5.4.0)

`AutoProcessor.from_pretrained()` now forwards Hub keyword arguments when loading a processor. [^source-37]

### Removed image patch indices (5.16.0)

`FuyuProcessor` drops `image_patch_indices` from its output. Remove reads of that key from downstream preprocessing. [Processor contract, #47924](https://github.com/huggingface/transformers/pull/47924)

### Segmentation label output key (5.1.0)

Read `labels` from the fast image processor's `reduce_label` output. The previous key was `label`. [^source-38]

### Semantic segmentation logits (5.13.0)

Semantic segmentation post-processing can return logits for downstream scoring. [^source-39]

### Temporal rotary scaling for still images (5.6.0)

The affected vision-language model now skips temporal RoPE scaling for still images. [^source-40]

### Three-dimensional vision-language position IDs (5.3.0)

Affected vision-language models now use a shared convention for 3D `position_ids`. Upgrade their processors alongside the models and update any code that constructs those IDs manually. [^source-41]

### Unified image processor backends (5.4.0)

Migrate imports from the removed `transformers.image_processing_utils_fast` module to `transformers.image_processing_utils`, which provides the unified image processor utilities. Full-path imports of model-specific fast image processors remain supported. [^source-42] [^source-43]

## Video processing and metadata

### Five-dimensional video batches (5.1.0)

`make_batched_video()` accepts five-dimensional arrays containing a batch of videos. [^source-44]

### Frame counts for short videos (5.16.0)

If `num_frames` exceeds the number of frames in the video, sampling warns and returns all available frames. [Frame sampling, #48074](https://github.com/huggingface/transformers/pull/48074)

### Per-frame video pixel cap (5.16.0)

The affected video processor adds the opt-in `cap_pixels_per_frame` option for limiting pixels per frame. [Video processor option, #48071](https://github.com/huggingface/transformers/pull/48071)

### Separate video processors (4.52.1)

Video preprocessing now has a dedicated processor class. Use the video processor when working directly with a checkpoint's video preprocessing component.

### Video input device placement (5.15.1)

Video inputs for the affected multimodal checkpoint now move to the model's device during inference. [^source-45]

### Video metadata (2026-11-huggingface-transformers-release-notes)

In 5.23.0, supply one metadata entry per video when passing video metadata to a processor. The video processing path covered by this change rejects `return_metadata=False`. [^source-46]

## Audio features and processor inputs

### Base64 audio input (5.13.0)

`load_audio()` accepts base64-encoded audio strings. [^source-47]

### Deterministic audio features (2026-11-huggingface-transformers-release-notes)

In 5.23.0, set `sample=False` when extracting audio features in the affected speech synthesis and transcription integrations to disable VAE sampling. [^source-48]

### Optional and multiple audio inputs (5.15.0)

The affected speech recognition processor accepts prompts with no audio and prompts with multiple audio clips. [^source-49]

### Per-call speaking rate (5.3.0)

The speech synthesis model accepts `speaking_rate` as an optional forward argument, so successive calls can use different rates. [^source-50]

```python
output = model(**inputs, speaking_rate=1.2)
```

### Speech feature masks (4.57.0)

When `WhisperFeatureExtractor` returns an attention mask, its length now matches the time dimension of the extracted features. [^source-51]

### Speech pipeline word timestamps (4.54.0)

The affected speech-recognition pipeline now interprets each timestamp token as the end of the associated token when computing word-level timestamps. [^source-52]

### Speech recognition pipeline arguments (5.1.0)

`num_frames` has been removed from the automatic speech recognition pipeline. [^source-53]

### Speech-to-text dithering (4.50.0)

`Speech2TextFeatureExtractor` exposes a dithering option to add noise before extracting speech features.

### Transcription progress callback (4.55.0)

Speech transcription now supports a callback for monitoring progress during decoding. [^source-54]

## Pipeline inputs, generation, and scoring

### Automatic pipeline precision (4.53.0)

Pipelines now default to automatic dtype selection when loading a checkpoint. Pass an explicit `torch_dtype` to request a fixed precision. [^source-55]

### Batched audio generation (5.15.0)

Both affected generations of the multimodal audio-output family can generate audio for a batch of prompts in one call. [^source-56]

### Batched image generation (5.1.0)

The affected image-generation model accepts batches with more than one example. [^source-57]

### Classification pipeline scoring (2026-11-huggingface-transformers-release-notes)

In 5.23.0, image, video, and audio classification pipelines honor the checkpoint's `problem_type`. Audio classification returns raw scores for regression, sigmoid scores for multi-label classification, and softmax scores otherwise. [^source-58] [^source-59]

### Empty processor options in multimodal pipelines (5.16.0)

Multimodal pipelines honor an explicit `processor_kwargs={}`. [Processor overrides, #48044](https://github.com/huggingface/transformers/pull/48044)

### Image classification from arrays and tensors (5.13.0)

The `image-classification` pipeline accepts NumPy arrays and tensors as image inputs. [^source-60]

### Image size input for multimodal generation (5.1.0)

The affected vision-language generation model accepts `image_sizes` as an input argument. [^source-61]

### Image-text inference batches (4.57.0)

Image-text inference supports batches with more than one example. [^source-62]

### Image-text pipeline post-processing (4.50.0)

The `image-text-to-text` pipeline accepts keyword arguments for post-processing the generated output.

### Multimodal pipeline inputs and tensor returns (2026-11-huggingface-transformers-release-notes)

In 5.24.0, the any-to-any pipeline accepts media-only inputs, and multimodal pipelines accept string assistant prefills. When a multimodal pipeline returns tensors for a chat, `input_text` contains the input messages. [^source-63]

### Multimodal processor token IDs (5.10.3)

The vLLM compatibility patch corrects how `ProcessorMixin` handles `image_token_ids`, `video_token_ids`, and `audio_token_ids`. [^source-64]

### Pipeline code revision pinning (2026-10-huggingface-transformers-release-notes)

In 5.22.0, `pipeline()` forwards `code_revision` to every loader it invokes. Set it to the desired remote-code revision when pinning a pipeline's code. [^source-65]

### Pipeline generation defaults (5.16.0)

`model.generation_config` takes precedence over pipeline defaults when both supply a generation setting. [Configuration precedence, #47953](https://github.com/huggingface/transformers/pull/47953)

### Pipeline task changes (5.3.0)

The pipeline cleanup affects `question-answering`, `visual-question-answering`, and `image-to-image`. Review calls using those task IDs when upgrading to 5.3 and migrate affected calls to the updated task or replacement pipeline. [^source-66]

### Restored image generation (github-releases)

Transformers 5.16.0 restores image generation for the affected multimodal checkpoint family. [Image generation, #47948](https://github.com/huggingface/transformers/pull/47948)

### Stop sequences in the image-to-text generation pipeline (github-releases)

The `image-text-to-text` pipeline handles `stop_sequence` correctly in 5.15.0. [Pipeline stop handling, #47032](https://github.com/huggingface/transformers/pull/47032)

## Evidence locators

[^source-1]: Audio preprocessing, #48794: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-2]: Tensor stacking, #42750: `sources/transformers-5.0.0-release.md#core-performance`.
[^source-3]: Custom prefilling, #45896: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-4]: Image URL support, #43786: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-5]: Video input support, #39494: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-6]: Image loading fix, #40622: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-7]: String content, #45605: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-8]: Chat-template return type: `sources/transformers-5.0.0-release.md#4-apply_chat_template-returns-batchencoding`.
[^source-9]: Multimodal inputs, #44563: `sources/transformers-5.4.0-release.md#bugfixes-and-improvements`.
[^source-10]: Argument parsing, #49547: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-11]: Method support, #43968: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-12]: Processor method, #45143 and substitutions, #45166: `sources/transformers-5.5.0-release.md#bugfixes-and-improvements`.
[^source-13]: Content parsers, #50619 and #50917: `sources/2026-11-huggingface-transformers-release-notes.md#chat-templates-parsing-and-serving`.
[^source-14]: Schema persistence, #44282: `sources/transformers-5.3.0-release.md#bugfixes-and-improvements`.
[^source-15]: Streaming parser, #45847: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-16]: Schema generation, #49136 and #49145: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-17]: Enum annotations, #50583: `sources/2026-11-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-18]: Docstring types, #50745: `sources/2026-11-huggingface-transformers-release-notes.md#chat-templates-parsing-and-serving`.
[^source-19]: Feature selection serialization, #43886: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-20]: Crop change, #40856: `sources/transformers-4.57.0-release.md#breaking-changes`.
[^source-21]: Supported processors, #37804, #37024, #39739: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-22]: Supported processors: `sources/transformers-4.52.1-release.md#fast-image-processors`.
[^source-23]: Image preprocessing: `sources/transformers-5.5.0-release.md#gemma4`.
[^source-24]: Video mask, #45185: `sources/transformers-5.5.0-release.md#vision`.
[^source-25]: Image decoder, #47963: `sources/2026-10-huggingface-transformers-release-notes.md#generation`.
[^source-26]: Image processor attribute, #39603: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-27]: Resize change, #43187: `sources/transformers-5.1.0-release.md#breaking-changes`.
[^source-28]: Release notes, #48026: `sources/transformers-releases-through-5.15.1.md`.
[^source-29]: Query selection, #49200: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-30]: Tokenizer defaults, #43101: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-31]: Method rename, #39830: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-32]: Image processor compatibility, #44245: `sources/transformers-5.3.0-release.md#vision`.
[^source-33]: Padded box prompts, #45171: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-34]: Dependency change, #45045: `sources/transformers-5.5.0-release.md#vision`.
[^source-35]: Image backend resolution, #48616: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-36]: Class defaults, #49089: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-37]: Hub arguments, #44710: `sources/transformers-5.4.0-release.md#bugfixes-and-improvements`.
[^source-38]: Output key change, #43527: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-39]: Logit output, #46163: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-40]: Still image handling, #45330: `sources/transformers-5.6.0-release.md#vision`.
[^source-41]: Position ID migration, #43972: `sources/transformers-5.3.0-release.md#breaking-changes`.
[^source-42]: Backend migration: `sources/transformers-5.4.0-release.md#breaking-changes`.
[^source-43]: Import compatibility: `sources/transformers-5.4.0-release.md#vision`.
[^source-44]: Video batching, #43486: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-45]: Release notes, #47896: `sources/transformers-releases-through-5.15.1.md`.
[^source-46]: Metadata validation, #50060: `sources/2026-11-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-47]: Audio loading, #46694: `sources/transformers-5.13.0-github-releases.md#significant-community-contributions`.
[^source-48]: Audio feature sampling, #50179: `sources/2026-11-huggingface-transformers-release-notes.md#audio`.
[^source-49]: Processor inputs, #47483: `sources/transformers-5.15.0-github-releases.md#audio`.
[^source-50]: Speaking rate, #43283: `sources/transformers-5.3.0-release.md#bugfixes-and-improvements`.
[^source-51]: Feature extractor change, #39221: `sources/transformers-4.57.0-release.md#breaking-changes`.
[^source-52]: Timestamp correction: `sources/transformers-4.54.0-release.md#breaking-changes`.
[^source-53]: Removed argument, #43546: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-54]: Supported transcription model, #37483: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-55]: Breaking changes: `sources/transformers-4.53.0-release.md#breaking-changes`.
[^source-56]: Batched generation, #47186: `sources/transformers-5.15.0-github-releases.md#generation`.
[^source-57]: Batch support, #43342: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-58]: Image and video, #50582: `sources/2026-11-huggingface-transformers-release-notes.md#vision`.
[^source-59]: Audio, #50329: `sources/2026-11-huggingface-transformers-release-notes.md#audio`.
[^source-60]: Pipeline inputs, #46573: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-61]: Image-size input, #43678: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-62]: Batch support, #36682: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-63]: Pipeline I/O, #50856, #50679 and #50816: `sources/2026-11-huggingface-transformers-release-notes.md#pipelines`.
[^source-64]: Processor token IDs, #46500: `sources/transformers-5.10.3-github-releases.md#patch-release-v5104`.
[^source-65]: Revision forwarding, #49832: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements-2`.
[^source-66]: Pipeline cleanup, #43325: `sources/transformers-5.3.0-release.md#breaking-changes`.
