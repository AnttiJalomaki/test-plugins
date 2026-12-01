# Tokenizers, processors, and multimodal inputs

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Tokenizer migration, encoding, and serialization

### Chinese word segmentation dependency

*4.57.0.*

The Chinese word segmentation path that previously depended on `jieba` now uses `rjieba`.

### Custom token type IDs

*5.0.0; release section: `7-deprecated--modified-features`.*

Implement `create_token_type_ids_from_sequences()` directly on a custom tokenizer subclass if it needs to generate token type IDs. The base class implementation was removed.

### Decoding spaces after tokenizer conversion

*5.4.0.*

Conversion for the affected tokenizer sets `clean_up_tokenization_spaces=False`, preserving tokenization spaces during decoding.

### Entity marker tokenization

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, the affected entity-aware tokenizers normalize markers such as `<ent>` while keeping them intact as special tokens. Decoding uses ordinary vocabulary-token spacing and drops these markers with `skip_special_tokens=True`.

### Fast BPE decoding preserves spacing

*5.7.0.*

Fast byte-pair encoding tokenizers now skip `clean_up_tokenization()` when decoding, preserving the decoded spacing.

### Image-text tokenizer defaults

*5.1.0.*

`Siglip2Tokenizer` applies the text preprocessing defaults used during training.

### Native Tekken tokenization

*5.15.0.*

`AutoTokenizer.from_pretrained()` can now load checkpoints with Tekken-format tokenizers natively.

### SentencePiece Unigram compatibility

*5.3.0.*

The vLLM tokenizer fallback for Transformers 5 now handles SentencePiece Unigram tokenizers with a precompiled character map.

### Special token access

*5.0.0; release section: `7-deprecated--modified-features`.*

Use `special_tokens_map` for named tokens, `extra_special_tokens` for additional tokens (including values passed as `additional_special_tokens`), and `all_special_tokens` for both. Access `AddedToken` objects through `_special_tokens_map` or `_extra_special_tokens` when migrating from `special_tokens_map_extended` or `all_special_tokens_extended`.

### Tokenizer backends

*5.0.0; release section: `backend-architecture-changes-moving-away-from-the-slowfast-tokenizer-separation`, `defining-a-tokenizers-outside-of-the-existing-backends`.*

`AutoTokenizer.from_pretrained()` selects among `TokenizersBackend` (preferred), `SentencePieceBackend`, `PythonBackend`, and `MistralCommonBackend` based on available files and dependencies. Model-specific implementations use `tokenization_<model>.py`, and custom Python tokenizers can subclass `PythonBackend`, the successor to `PreTrainedTokenizer`.

### Tokenizer class name resolution

*5.4.0.*

`AutoTokenizer` strips `Fast` only when it appears at the end of a class name. Class names containing `Fast` elsewhere keep that part of the name during resolution.

### Tokenizer encoding and decoding

*5.0.0; release section: `2-simplified-decoding-api`, `3-unified-encoding-api`.*

`encode_plus()` is deprecated in favor of `tokenizer(...)`, and `decode()` now handles single sequences and encoded batches, as in `tokenizer.decode(tokenizer.encode(["hello", "world"]))`. Migrate `batch_decode()` calls to `decode()` and decode generated sequences individually if they are held in a nested Python list.

### Tokenizer method removals

*5.0.0; release section: `7-deprecated--modified-features`.*

Replace `as_target_tokenizer()`, `_switch_to_input_mode()`, and `_switch_to_target_mode()` with `tokenizer(text_target=targets)`. `sanitize_special_tokens()` and `parse_response()` were removed from the base API, while `prepare_for_model()`, `build_inputs_with_special_tokens()`, and `truncate_sequences()` now belong to `PythonBackend`.

### Tokenizer padding argument removal

*4.52.1.*

Tokenizer calls no longer accept the deprecated `pad_to_max_length` argument.

### Tokenizer serialization

*5.0.0; release section: `5-removed-legacy-configuration-file-saving`.*

New saves put special tokens in `tokenizer_config.json` and added tokens in `tokenizer.json`. `added_tokens_decoder` is saved only when `tokenizer.json` is absent, and loading still accepts older `special_tokens_map.json` and `added_tokens.json` files.

### Trainable tokenizer initialization

*5.0.0; release section: `1-direct-tokenizer-initialization-with-vocab-and-merges`.*

`LlamaTokenizer()` starts with an untrained tokenizer, and the constructor also accepts in-memory `vocab` and `merges`. Load vocabulary files with `from_pretrained()` when migrating code that passed `vocab_file` to the constructor.

```python
from transformers import LlamaTokenizer

blank = LlamaTokenizer()
tokenizer = LlamaTokenizer(
    vocab={"<unk>": 0, "<s>": 1, "</s>": 2, "h": 3, "i": 4, "hi": 5},
    merges=[("h", "i")],
)
```

## Tokenizer and processor loading

### Image processor backend detection

*4.56.0.*

Read the image processor's `is_fast` attribute to check whether it uses the fast implementation.

### Loading legacy image processors

*5.3.0.*

`from_dict()` works with older repository-provided image processor classes that omit `valid_kwargs`.

### Multimodal processor token IDs

*5.10.3.*

The vLLM compatibility patch corrects how `ProcessorMixin` handles `image_token_ids`, `video_token_ids`, and `audio_token_ids`.

### OCR tokenizer class selection

*5.8.0.*

Tokenizer loading now accounts for the incorrect tokenizer class in the affected OCR checkpoint's Hub metadata.

### Processor defaults

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, processing defaults move to the processor class. Check class attributes when overriding defaults in a custom processor.

### Processor loading options

*5.4.0.*

`AutoProcessor.from_pretrained()` now forwards Hub keyword arguments when loading a processor.

### Tokenizer class selection for reasoning checkpoints

*5.7.0.*

A class-resolution change was reverted so `AutoTokenizer.from_pretrained()` loads the expected tokenizer class for the affected reasoning checkpoints.

### Tokenizer mapping for distilled reasoning checkpoints

*5.8.0.*

The affected distilled checkpoints now resolve to the tokenizer mapping for their underlying text backbone.

### Tokenizer post-processing on checkpoint load

*github-releases.*

Transformers 5.16.0 applies the tokenizer post-processor override when loading the affected checkpoint, correcting invalid text generation. [Tokenizer loading, #47988](https://github.com/huggingface/transformers/pull/47988)

### Tokenizer resolution with `mistral-common`

*5.12.1.*

With `mistral-common` installed, `AutoTokenizer.from_pretrained()` now correctly resolves the tokenizer for checkpoints that use this backend.

### Tokenizer selection for legacy checkpoints

*5.2.0.*

`AutoTokenizer.from_pretrained()` drops directory-name inference for configs without `model_type`. Set the correct `model_type` in the checkpoint's `config.json` if it depended on that fallback.

## Chat templates and multimodal messages

### Audio sampling rate in chat templates

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, `apply_chat_template()` forwards the supplied `sampling_rate` to the processor call.

### Audio tracks in video chat inputs

*4.51.0.*

Processor chat templates can load the audio track from a video input for models that accept audio.

### Custom chat-template prefilling

*5.9.0.*

`apply_chat_template()` can prefill custom fields such as `reasoning_content` and `thinking`. With a template that renders the field, put the partial response in that field on the final assistant message.

```python
messages = [
    {"role": "user", "content": "What is 2 + 2?"},
    {"role": "assistant", "reasoning_content": "Start by adding"},
]
```

### Image URL objects in multimodal chat

*5.2.0.*

A multimodal processor's `apply_chat_template()` accepts an image content item with a nested URL object.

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

### In-memory videos in chat templates

*4.55.0.*

Pass in-memory video directly as video content to a processor's `apply_chat_template()`. The input can be supplied without writing the video to a file.

### Multiple raw chat templates

*4.52.1.*

A checkpoint can save and load multiple chat templates as separate raw template files.

### PIL images in chat templates

*4.57.0.*

Processor `apply_chat_template()` handles PIL images when loading message content.

### String content in processor chat templates

*5.7.0.*

A processor's `apply_chat_template()` can handle a plain string as a message's `content`.

```python
prompt = processor.apply_chat_template(
    [{"role": "user", "content": "Hello"}], tokenize=False
)
```

### Tokenized chat-template result

*5.0.0; release section: `4-apply_chat_template-returns-batchencoding`.*

Tokenizing with `tokenizer.apply_chat_template()` now returns a `BatchEncoding` by default. Read `inputs["input_ids"]` for the IDs or unpack the encoding into `generate()` to pass the attention mask too.

```python
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt")
output = model.generate(**inputs)
```

### Unpadded multimodal token types

*5.4.0.*

Multimodal token-type inputs can be supplied as unpadded lists.

## Images and feature post-processing

### Annotation format rename

*5.1.0.*

Use `AnnotationFormat` in code that imported or referenced the removed `AnnotionFormat` spelling.

### BatchFeature tensor stacking

*5.0.0; release section: `core-performance`.*

`BatchFeature` can stack lists and nested lists of PyTorch tensors when converting features to tensors.

### Center cropping

*4.57.0.*

Fast image preprocessing now matches the slow implementation's `center_crop` behavior.

### Fast image preprocessing coverage

*4.55.0.*

Fast image processors now cover a keypoint detector, a semantic segmentation family, and three vision-language variants.

### Fast image preprocessing on CPU and CUDA

*4.52.1.*

The newly supported fast image processors use torch and torchvision transforms and can preprocess images on either CPU or CUDA.

### Fixed-budget vision preprocessing and video masks

*5.5.0; release section: `gemma4`.*

The vision processor preserves the image’s aspect ratio while resizing both dimensions to multiples of 48 and fitting one of the supported budgets per image (70, 140, 280 by default, 560, or 1,120 soft tokens). Leave ImageNet normalization off because the patch embedding scales pixel values to `[-1, 1]`.

*5.5.0.*

The same vision model now applies its vision mask to video inputs.

### Image decoding

*2026-10-huggingface-transformers-release-notes.*

The image decoding path moves to `torchcodec` in 5.20.0.

### Image resize rounding

*5.1.0.*

`JanusImageProcessor` rounds fractional resize dimensions to the nearest integer. This can change the pixels produced by existing preprocessing calls.

### Image resizing on CUDA

*5.15.1.*

CUDA image resizing falls back to bicubic when Lanczos interpolation is requested.

### Padded box prompts in segmentation

*5.6.0.*

The affected segmentation processor now returns `input_boxes_labels` for batches containing box prompts padded with `None`.

### Pillow-backed image processors

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, `AutoImageProcessor` can load Pillow-backed processors in an environment with Pillow alone.

*5.5.0.*

PIL-backed image processors can load and run in environments without `torchvision`.

### Private multimodal processor helpers

*5.15.0.*

Several multimodal processors removed private helpers, including `_is_url` and `_build_image_tokens`. Replace direct imports of those helpers in downstream code.

### Removed image patch indices

*5.16.0.*

`FuyuProcessor` drops `image_patch_indices` from its output. Remove reads of that key from downstream preprocessing. [Processor contract, #47924](https://github.com/huggingface/transformers/pull/47924)

### Segmentation label output key

*5.1.0.*

Read `labels` from the fast image processor's `reduce_label` output. The previous key was `label`.

### Semantic segmentation logits

*5.13.0.*

Semantic segmentation post-processing can return logits for downstream scoring.

### Unified image processor backends

*5.4.0.*

Migrate imports from the removed `transformers.image_processing_utils_fast` module to `transformers.image_processing_utils`, which provides the unified image processor utilities. Full-path imports of model-specific fast image processors remain supported.

## Video and audio preprocessing

### Base64 audio input

*5.13.0; release section: `significant-community-contributions`.*

`load_audio()` accepts base64-encoded audio strings.

### Deterministic audio features

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, set `sample=False` when extracting audio features in the affected speech synthesis and transcription integrations to disable VAE sampling.

### Five-dimensional video batches

*5.1.0.*

`make_batched_video()` accepts five-dimensional arrays containing a batch of videos.

### Frame counts for short videos

*5.16.0.*

If `num_frames` exceeds the number of frames in the video, sampling warns and returns all available frames. [Frame sampling, #48074](https://github.com/huggingface/transformers/pull/48074)

### Optional and multiple audio inputs

*5.15.0.*

The affected speech recognition processor accepts prompts with no audio and prompts with multiple audio clips.

### Per-frame video pixel cap

*5.16.0.*

The affected video processor adds the opt-in `cap_pixels_per_frame` option for limiting pixels per frame. [Video processor option, #48071](https://github.com/huggingface/transformers/pull/48071)

### Separate video processors

*4.52.1.*

Video preprocessing now has a dedicated processor class. Use the video processor when working directly with a checkpoint's video preprocessing component.

### Speech feature masks

*4.57.0.*

When `WhisperFeatureExtractor` returns an attention mask, its length now matches the time dimension of the extracted features.

### Speech-to-text dithering

*4.50.0.*

`Speech2TextFeatureExtractor` exposes a dithering option to add noise before extracting speech features.

### Video input device placement

*5.15.1.*

Video inputs for the affected multimodal checkpoint now move to the model's device during inference.

### Video metadata

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, supply one metadata entry per video when passing video metadata to a processor. The video processing path covered by this change rejects `return_metadata=False`.

## Multimodal position IDs

### Three-dimensional vision-language position IDs

*5.3.0.*

Affected vision-language models now use a shared convention for 3D `position_ids`. Upgrade their processors alongside the models and update any code that constructs those IDs manually.
