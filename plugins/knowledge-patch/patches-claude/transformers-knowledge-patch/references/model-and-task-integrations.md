# Model and task integrations

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Text generation and language architectures

### Base text generation with prefix attention

*5.9.0; release section: `hrm-text`.*

Use raw text prompts with the new autoregressive base checkpoint. Its prefix attention is bidirectional for instruction tokens and causal for response tokens.

### Byte-level text checkpoints

*4.57.0; release section: `blt`.*

The new byte-level integration encodes input as UTF-8 byte IDs without a learned vocabulary. A separately trained entropy model determines the patch boundaries used by the main transformer.

### Compact long-context text checkpoint

*5.1.0; release section: `youtu-llm`.*

The new 1.96-billion-parameter text checkpoint supports a 128K-token context and exposes `use_deterministic` for consistent execution.

### Dense 4B text checkpoint with latent attention

*5.13.0; release section: `minicpm3`.*

The newly supported dense 4B checkpoint uses multi-head latent attention to compress its KV cache.

### Dense and mixture-of-experts architecture support

*4.51.0.*

The `Qwen3` and `Qwen3MoE` architectures are available in 4.51.0. Their pretrained checkpoints were still pending when this version shipped.

### Dense text checkpoint support

*4.54.0; release section: `ernie-45`.*

Native support for the new text family covers its dense 0.3B base checkpoint.

### Differentially private text checkpoint

*4.57.0; release section: `vault-gemma`.*

The pretrained 1B text checkpoint uses 1,024-token sequences. Its differential privacy guarantee is ε ≤ 2.0 and δ ≤ 1.1 × 10⁻¹⁰ for sequences after sampling and packing.

### Domain experts at inference time

*4.57.0; release section: `flex-olmo`.*

The new mixture-of-experts text checkpoints support including or excluding independently trained domain experts at inference time without further training.

### Edge checkpoint loading

*5.15.0; release section: `cosmos3-edge`.*

The new Edge checkpoint can be loaded natively in Transformers.

### Encoder-decoder checkpoint variants

*4.53.0; release section: `encoder-decoder-gemma`.*

The new sequence-to-sequence family includes checkpoints with different encoder and decoder sizes. Pretrained variants are available with either PrefixLM or UL2 objectives, alongside instruction-tuned variants.

### Flash and Pro mixture-of-experts checkpoints

*5.8.0; release section: `deepseek-v4`.*

Transformers can load both the Flash and Pro checkpoints and the pretrained Base variant of each.

### Hybrid sparse and linear attention checkpoints

*5.16.0; release section: `qwen4-exp`.*

Transformers adds native support for hybrid text and multimodal checkpoints that combine block-sparse attention with gated linear attention.

### Hybrid-attention mixture-of-experts checkpoints

*5.9.0; release section: `cohere2moe`.*

Transformers can load the new long-context text checkpoint, which combines sliding-window and full attention with shared and routed experts.

### Long-context checkpoints with unused draft weights

*2026-09-huggingface-transformers-release-notes; release section: `hyv4`.*

The new 1M-token MoE integration in 5.17.0 ignores the checkpoint's multi-token prediction weights at load time. Use ordinary generation with these checkpoints in Transformers.

### Long-context mixture-of-experts checkpoint

*5.13.0; release section: `mimo-v2-flash`.*

The newly supported Flash text checkpoint accepts up to 256K tokens of context.

### Long-context text checkpoints

*4.57.0; release section: `longcat-flash`.*

The new shortcut-connected mixture-of-experts checkpoints support contexts up to 128K tokens.

### Mixture-of-experts checkpoint with compressed convolutional attention

*5.13.0; release section: `zaya`.*

Transformers adds native support for the text checkpoint with compressed convolutional attention and 760M active parameters out of 8.4B total.

### Mixture-of-experts text checkpoints with variable query heads

*5.7.0; release section: `laguna`.*

The new causal language-model family supports different query-head counts across decoder layers while keeping a common KV-cache shape. Its sigmoid router balances experts without an auxiliary load-balancing loss.

### Multilingual mixture-of-experts checkpoint

*5.1.0; release section: `exaone-moe`.*

Native support includes a multilingual mixture-of-experts checkpoint with 236 billion total parameters and 23 billion active during inference.

### Native hybrid Flash checkpoint loading

*2026-10-huggingface-transformers-release-notes; release section: `ling-30`.*

In 5.20.0, load the new hybrid Flash text checkpoint with `BailingHybridForCausalLM` without enabling `trust_remote_code`.

### Sliding-window text checkpoints

*5.15.0; release section: `granitemoeswa--graniteswa`.*

Transformers adds native support for both the dense and mixture-of-experts variants with sliding-window attention.

### Sparse attention for long-context text generation

*5.2.0; release section: `glm-5---glmmoedsa`.*

The new long-context mixture-of-experts text architecture has native support and uses sparse attention.

### Specialized text and vision-language checkpoints

*5.16.0; release section: `coherecompass`.*

Transformers adds native support for the base architecture used by these small, specialized text and vision-language checkpoints.

### Two generations of text checkpoints

*5.15.0.*

Both generations of the newly integrated checkpoint family can be loaded natively. [First generation, #46867](https://github.com/huggingface/transformers/pull/46867) [Second generation, #47528](https://github.com/huggingface/transformers/pull/47528)

## Text encoders, embeddings, retrieval, and classification

### Dense and late-interaction document retrieval

*2026-09-huggingface-transformers-release-notes; release section: `neomme`.*

The 5.17.0 retriever accepts text queries and documents as text or page screenshots. Use multi-vector embeddings for MeanMaxSim scoring or mean-pooled embeddings for cosine similarity.

### Detection and masking of personal information

*5.6.0; release section: `openai-privacy-filter`.*

The new bidirectional token classifier detects personally identifiable information for masking. It predicts eight privacy-related categories per token and decodes contiguous spans.

### Encoder loading with AutoModel

*5.1.0.*

`AutoModel` can now load `T5Gemma2Encoder` for encoder-only inference.

### Long-context bidirectional text encoders

*2026-10-huggingface-transformers-release-notes; release section: `ultrabert`.*

The new encoder family in 5.20.0 accepts sequences up to 32,768 tokens. The 150M and 380M checkpoints support masked language modeling and fine-tuning, and a separate 150M checkpoint provides text embeddings.

### Multi-vector document retrieval

*5.3.0; release section: `colmodernvbert`.*

The retrieval integration embeds text queries and document page images as multiple vectors and compares them to score pages against a query.

### Multilingual encoder

*5.3.0; release section: `eurobert`.*

The new bidirectional text encoder accepts sequences up to 8,192 tokens and covers European and other widely spoken languages.

### Multimodal embeddings with truncatable dimensions

*2026-10-huggingface-transformers-release-notes; release section: `embeddinggemma2`.*

The new 5.19.0 encoder embeds text, images, audio, and video, including mixed inputs, into the same 768-dimensional space. Embeddings support truncation to 512, 256, or 128 dimensions, and unused vision or audio towers can be disabled at load time.

### Native long-context retrieval encoders

*2026-09-huggingface-transformers-release-notes; release section: `gte`.*

Transformers 5.18.0 adds a native encoder for the `gte-*-v1.5`, `gte-multilingual-*`, `gte-en-mlm-*`, and `snowflake-arctic-embed-m-v2.0` checkpoint families.

### Native long-context text embeddings

*5.5.0; release section: `nomicbert`.*

The newly built-in embedding encoder accepts up to 8,192 tokens and uses task-specific instruction prefixes for search, clustering, and classification.

### Question answering with ModernBERT

*4.51.0.*

`ModernBertForQuestionAnswering` adds a span-prediction head for extractive question answering.

### Sequence classification heads

*5.6.0.*

The affected text checkpoint family gains `ForSequenceClassification` heads for assigning labels to whole sequences.

### Task-specific multilingual embeddings

*5.4.0; release section: `jina-embeddings-v3`.*

The new embedding integration accepts inputs up to 8,192 tokens and includes five built-in LoRA adapters for tasks such as retrieval and classification.

### Token classification

*4.57.0.*

The new `DeepseekV3ForTokenClassification` class adds a token classification head for the causal language model family.

### Vision-language document encoding

*5.3.0; release section: `modernvbert`.*

The new vision-language encoder combines a bidirectional text encoder with an image encoder to represent documents containing both text and images.

### Visual document retrieval

*4.53.0; release section: `colqwen2`.*

The document retrieval integration takes page images and produces multi-vector embeddings that capture layout alongside text. Rank documents against a query using late-interaction similarity scores.

## Vision-language and multimodal generation

### Additional vision-language architecture

*5.13.0.*

Transformers adds native checkpoint loading for the vision-language architecture listed in the release notes.

### Base multimodal model loading

*5.6.0.*

The affected multimodal family's Thinker component can now load as a base model with no generation head.

### Batched audio generation

*5.15.0.*

Both affected generations of the multimodal audio-output family can generate audio for a batch of prompts in one call.

### Batched image generation

*5.1.0.*

The affected image-generation model accepts batches with more than one example.

### Chat generation with multiple images

*4.51.0.*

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

### Dense multimodal checkpoint

*5.15.0; release section: `meta-muse-glimmer`.*

Transformers supports the new dense 30B multimodal checkpoint with a 2B vision encoder and a 28B text decoder.

### Hybrid vision-language checkpoints

*5.2.0; release section: `qwen35-qwen35-moe`.*

The new vision-language family has native support for its dense and mixture-of-experts variants. The 397B checkpoint combines linear attention with sparse experts.

### Image size input for multimodal generation

*5.1.0.*

The affected vision-language generation model accepts `image_sizes` as an input argument.

### Inkling multimodal checkpoints

*5.14.0.*

Inkling accepts text, image, and audio inputs and generates text. It has 975B total parameters and 41B active parameters.

### Joint text, image, video, and audio reasoning

*2026-09-huggingface-transformers-release-notes; release section: `nemotronh-omni`.*

The new hybrid multimodal integration in 5.18.0 uses `<image>`, `<video>`, and `<audio>` context tokens. Audio requires a checkpoint with the optional sound encoder.

### Long-context vision-language checkpoint

*5.8.0; release section: `exaone-45`.*

The new vision-language checkpoint accepts image and text inputs and supports up to 256K tokens of context.

### Multimodal generation with a shared context budget

*2026-10-huggingface-transformers-release-notes; release section: `muse-spark-open`.*

The new 5.20.0 MoE integration shares a 1,048,576-token context across text, image, audio, and video inputs and generates text. It supports BF16 and NVFP4 checkpoints.

### Multimodal instruction and reasoning

*5.4.0; release section: `mistral4`.*

The new mixture-of-experts integration handles instruction following and reasoning in one model, accepts text and images, and supports a 256K-token context.

### Multimodal mixture-of-experts support

*4.57.0; release section: `qwen3-omni-moe`.*

Transformers adds native support for the multimodal mixture-of-experts family.

### Native support for the multimodal Flash checkpoint

*github-releases.*

Transformers 5.16.1 adds native support for the 320B multimodal Flash checkpoint, which uses 18B active parameters and combines sparse and linear attention. [Checkpoint documentation](https://huggingface.co/docs/transformers/main/en/model_doc/glm5_next)

### Native-resolution image input

*4.57.0; release section: `lfm2-vl`.*

The new lightweight vision-language integration processes images up to 512 × 512 pixels at native resolution. It tiles larger images, and the 1.6B variant also receives a downscaled thumbnail of the whole image.

### Reasoning effort for long-context vision-language generation

*2026-10-huggingface-transformers-release-notes; release section: `recommended-settings`.*

The new 5.22.0 MoE checkpoint accepts text and images with a 1M-token context. Its per-request `reasoning_effort` accepts `"low"`, `"medium"`, and `"high"` (the default).

### Restored image generation

*github-releases.*

Transformers 5.16.0 restores image generation for the affected multimodal checkpoint family. [Image generation, #47948](https://github.com/huggingface/transformers/pull/47948)

### Selecting text or image output

*4.52.1; release section: `janus`.*

The new unified vision-language integration accepts text and images as inputs. Select a single output modality for each generation call.

### Sequence classification for hybrid vision-language checkpoints

*5.3.0.*

The hybrid vision-language family introduced in 5.2 now supports sequence classification.

### Shared multimodal architecture

*5.13.0; release section: `kimik-25-26-and-27`.*

The 2.5, 2.6, and 2.7 versions of the multimodal checkpoint family use one native architecture for text and visual inputs.

### Spatial positions for sliced images

*2026-10-huggingface-transformers-release-notes; release section: `minicpm-v-47`.*

The 4.7 vision-language integration in 5.20.0 supports 4× and 16× visual downsampling. Its canvas M-RoPE preserves spatial relationships across slices of an image and temporal order across video frames.

### Text generation from multimodal inputs

*4.53.0; release section: `gemma3n`.*

The new checkpoint family generates text from text, images, video, or audio. For the image-text pipeline, place `<image_soft_token>` in the prompt where the supplied image belongs.

```python
import torch
from transformers import pipeline

generate = pipeline(
    "image-text-to-text", model=checkpoint, torch_dtype=torch.bfloat16, device="cuda"
)
output = generate(image_url, text="<image_soft_token> Describe this image.")
```

### Video inputs and thinking tokens

*2026-09-huggingface-transformers-release-notes; release section: `hyperclovax-vision-v2`.*

The new vision-language integration in 5.18.0 accepts video as well as images and text, and supports `<think>...</think>` tokens.

### Vision-language architecture availability

*4.53.0; release section: `glm-41v`.*

One new vision-language architecture shipped ahead of its pretrained checkpoints.

### Vision-language generation with built-in draft layers

*5.16.0; release section: `step3p7`.*

The new sparse vision-language integration supports aspect-ratio-dependent image tiling. For checkpoints with multi-token prediction layers, use `model.generate(**inputs, use_mtp=True)` to enable speculative decoding.

### Visual question answering and document understanding

*4.55.0; release section: `command-a-vision`.*

The new vision-language integration supports image captioning, visual question answering, and interpreting documents and charts.

## Speech recognition, translation, and diarization

### Audio inference with vLLM

*5.6.0.*

The affected audio models now support inference with vLLM on Transformers 5.

### CTC speech recognition

*4.57.0; release section: `parakeet`.*

`ParakeetForCTC` is available for automatic speech recognition with CTC training loss and greedy CTC decoding.

### Encoder-only speech transcription

*5.16.0; release section: `granitespeech5`.*

The new CTC checkpoints transcribe speech with a single forward pass followed by greedy CTC decoding.

### English and multilingual streaming speech recognition

*5.13.0; release section: `nemotron-35-asr`, `nemotronasrstreaming`.*

Two new 600M-parameter speech recognition architectures support streaming and batch transcription with punctuation and capitalization. Choose the multilingual or English checkpoint as needed, and use 80, 160, 560, or 1120 ms chunks with cached encoder context for streaming.

### Joint transcription and speaker diarization

*2026-10-huggingface-transformers-release-notes; release section: `moss-transcribe-diarize`.*

The new 5.20.0 audio integration accepts hotword prompts and returns time-aligned speaker labels with the transcript as `[start][S01]text[end]` segments. Its processor chunks long audio into windows.

### Left context in streaming diarization

*2026-10-huggingface-transformers-release-notes.*

In 5.22.0, the streaming diarization integration supports left context, so inference on a chunk can incorporate preceding audio.

### Long-form audio input

*4.54.0; release section: `voxtral`.*

The new audio integration offers a dedicated transcription mode with automatic language detection. It accepts up to 30 minutes for transcription or 40 minutes for audio understanding, which includes question answering and summarization.

### Long-form speech recognition

*5.3.0; release section: `vibevoice-asr`.*

The new integration transcribes up to 60 minutes of continuous audio and produces speaker labels and timestamps in the same pass. Its audio tokenizers operate at 24 kHz, and it supports custom hotwords and code-switching across more than 50 supported languages.

### Maximum speech input positions

*5.13.0.*

The affected speech recognition config exposes `max_source_positions` so inference engines can read the limit directly.

### Multilingual speech recognition and forced alignment

*5.13.0; release section: `qwen3-asr`.*

The new speech recognizer can detect the input language automatically. Its companion forced aligner accepts audio and a transcript to produce word timestamps, including for transcripts generated by a different recognizer.

### Multilingual speech recognition checkpoints

*2026-11-huggingface-transformers-release-notes; release section: `omnilingual-asr`.*

The 5.24.0 speech recognition integration covers more than 1,600 languages with greedy CTC and autoregressive transcription variants. The autoregressive variant accepts a language code such as `"eng_Latn"` to guide transcription.

### Prompted speech transcription with speaker annotations

*5.8.0; release section: `granitespeechplus`.*

Supply audio and a text prompt to request a transcript, speaker annotations, or word-level timestamps.

### Selecting transcription or speech translation

*2026-09-huggingface-transformers-release-notes; release section: `canary`.*

In 5.17.0, `CanaryProcessor` selects the task through the decoder prompt. Set `source_lang` and `target_lang` to the same language for transcription or to different languages for translation.

### Speech recognition hotwords

*5.15.0.*

The multilingual recognizer introduced alongside a forced aligner now parses hotword hints during transcription. [Hotword support, #47111](https://github.com/huggingface/transformers/pull/47111)

### Speech recognition with hotwords and punctuation

*2026-09-huggingface-transformers-release-notes; release section: `fun-asr-nano`.*

The new 5.17.0 recognizer supports Chinese, English, and Japanese, accepts hotword hints, and emits punctuation directly.

### Streaming speaker diarization

*2026-09-huggingface-transformers-release-notes; release section: `nemotron-3-diarization`.*

The 5.18.0 diarization integration handles up to eight speakers in first-arrival order, with a configurable input buffer from 80 ms to 30.4 s and output frame resolution in multiples of 10 ms. Use chunked inference for audio of arbitrary duration.

### Streaming speech recognition

*5.1.0.*

The speech recognition integration adds a streaming variant for incremental audio input.

### Streaming speech transcription

*4.53.0; release section: `kyutai-speech-to-text`.*

The streaming speech-to-text integration offers an English/French checkpoint and a separate English-only checkpoint.

### Streaming transcription from live audio

*5.2.0; release section: `voxtralrealtime`.*

The speech recognition family previously supported for complete recordings now has a dedicated real-time checkpoint. Feed it successive chunks of incoming audio for incremental transcription.

### Token-and-duration transducer speech recognition

*5.9.0.*

The speech-recognition family with CTC support now also accepts token-and-duration transducer checkpoints.

### Transcription progress callback

*4.55.0.*

Speech transcription now supports a callback for monitoring progress during decoding.

## Audio synthesis, understanding, and codecs

### Acoustic tokenization for long-form speech synthesis

*5.2.0; release section: `vibevoice-acoustic-tokenizer`.*

The long-form speech synthesis integration adds a continuous acoustic tokenizer. It extracts acoustic features to use alongside the separate semantic features.

### Audio codec with non-causal attention

*5.13.0.*

The newly supported audio codec uses non-causal attention.

### Audio-language checkpoint loading

*5.9.0.*

Transformers can now load checkpoints from the next generation of the audio-language model family identified in the release notes.

### Dialogue synthesis with audio conditioning

*4.53.0; release section: `dia`.*

The dialogue synthesis integration accepts a transcript that includes nonverbal sounds such as laughter and coughing. Supply reference audio to condition the generated voice and tone.

### Long-form music understanding

*5.5.0; release section: `musicflamingo`.*

The new audio-language integration accepts recordings up to 20 minutes long and uses a shared encoder for speech, sound, and music.

### Long-form speech synthesis with multiple speakers

*2026-09-huggingface-transformers-release-notes; release section: `vibevoice`.*

Transformers 5.17.0 can synthesize long-form speech with multiple speakers using the new text-to-speech integration.

### Multi-speaker synthesis and its audio tokenizer

*5.3.0; release section: `higgs-audio-v2`.*

The audio generation integration supports single- and multi-speaker synthesis and can use reference voices for zero-shot voice cloning.

*5.3.0; release section: `higgs-audio-v2-tokenizer`.*

The accompanying audio tokenizer encodes 24 kHz speech, music, and sound effects at 25 frames per second.

### Per-call speaking rate

*5.3.0.*

The speech synthesis model accepts `speaking_rate` as an optional forward argument, so successive calls can use different rates.

```python
output = model(**inputs, speaking_rate=1.2)
```

### Semantic audio tokenization

*4.56.0; release section: `x-codec`.*

The new audio codec represents semantic content alongside acoustic information when tokenizing audio for an audio language model.

### Single-codebook audio round trips

*2026-09-huggingface-transformers-release-notes; release section: `neucodec`.*

The new speech codec in 5.17.0 takes 16 kHz audio, emits 50 tokens per second from a single codebook, and decodes to 24 kHz audio.

### Single-codebook audio tokenization

*2026-11-huggingface-transformers-release-notes; release section: `wavtokenizer`.*

The 5.24.0 codec integration encodes 24 kHz mono audio into discrete tokens at 40 or 75 tokens per second, depending on the checkpoint. Use `WavTokenizerModel` for encoding and reconstruction or `WavTokenizerEncoderModel` for encoding alone.

## Vision, detection, segmentation, and matching

### Encoder-only image segmentation

*4.54.0; release section: `eomt`.*

The new encoder-only mask architecture supports inference through the image segmentation pipeline.

### Full text embeddings for prompted segmentation

*5.9.0.*

For the three affected text-prompted segmentation architectures, replace pooled text encoder outputs supplied as `text_embeds` with the full text embeddings.

### General-purpose video encoder

*5.13.0; release section: `videoprism`.*

The new video encoder provides reusable video representations for downstream video understanding tasks.

### Image-guided object detection queries

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, `embed_image_query()` selects the box with the highest objectness score. Existing reference images can produce different query embeddings and detections.

### Keypoint-matching visualization

*4.55.0.*

Use `visualize_keypoint_matching()` to display matched points. The previous `plot_keypoint_matching()` method is deprecated.

### Local image feature matching

*4.53.0; release section: `lightglue`.*

Pair the new matcher with a keypoint detector to obtain local correspondences between two images for tasks such as homography or relative pose estimation.

### Native keypoint matcher loading

*5.5.0.*

When loading the local feature matcher introduced in 4.53, remove `trust_remote_code=True` and use the built-in model loader.

### Online video segmentation

*5.4.0; release section: `videomt`.*

The new video segmentation integration propagates object queries between frames, allowing online segmentation without a separate tracking module.

### Point and box prompts for high-quality segmentation

*4.52.1; release section: `sam-hq`.*

The new high-quality segmentation integration accepts 2D points and bounding boxes. Multiple points on one image can prompt a single mask, and fine-tuning support is pending.

### Prompted vision tasks

*4.56.0; release section: `florence-2`.*

The new native vision integration selects captioning, object detection, or segmentation through text task prompts.

### Real-time object detection checkpoints

*5.7.0; release section: `deimv2`.*

The new object detector comes in eight sizes from X through Atto. Larger variants adapt single-scale backbone output into multiscale features, while the lightest variants use pruned backbones.

### Satellite canopy height estimation

*5.4.0; release section: `chmv2`.*

The new canopy mapping integration estimates forest canopy height at meter-scale resolution from optical satellite images.

### Semi-dense image matching

*4.54.0; release section: `efficient-loftr`.*

The new semi-dense matcher accepts an image pair directly and finds pixel correspondences.

### Text-prompted segmentation with a compact encoder

*5.6.0; release section: `sam3-litetext`.*

The new segmentation variant accepts text prompts through a compact text encoder and uses the original image encoder.

### TIPSv2 checkpoints

*5.14.0; release section: `tipsv2`, `tipsv2-dpt`.*

Transformers adds native checkpoint support for TIPSv2 and TIPSv2 DPT.

### Variable-resolution vision backbone

*5.13.0; release section: `radio`.*

The new vision backbone accepts varying image resolutions and returns both an image-level `summary` embedding and dense spatial `features`.

### Video encoding

*4.53.0; release section: `v-jepa-2`.*

A new video encoder supports motion understanding and human action anticipation.

### Zero-shot object grounding

*4.55.0; release section: `mm-grounding-dino`.*

The new grounding and detection integration supports zero-shot object detection and can run checkpoints from both collections listed in the release notes.

## Documents, OCR, charts, and tables

### Chart-to-table conversion

*5.4.0.*

Transformers adds native support for converting chart images into tables.

### Document image classifiers

*5.4.0; release section: `pplcnet`, `pplcnetv3`.*

The new document classifiers have variants for page orientation, table classification, and text-line orientation. The same family adds a CPU-oriented backbone for image classification and downstream vision tasks.

### Document image rectification

*5.4.0; release section: `uvdoc`.*

The rectification integration corrects skew and perspective distortion in either a single document image or a batch.

### Document layout, reading order, and two-stage OCR

*5.1.0; release section: `pp-doclayoutv3`.*

The new document layout integration predicts region masks and reading order in a single pass.

*5.1.0; release section: `glmocr`.*

The new OCR integration supports complex page layouts. For a two-stage workflow, detect page regions with the layout model and run recognition on those regions in parallel.

### Formula and table recognition

*5.8.0; release section: `pp-formulanet`.*

The standard and Plus large variants support image-to-text recognition of mathematical formulas and table structures in document and scene images.

### Multi-page OCR with region boxes

*2026-10-huggingface-transformers-release-notes; release section: `unlimitedocr`.*

The new 5.20.0 OCR integration can transcribe multiple pages and return region bounding boxes. Use the `gundam` mode for dynamic cropping into 640 × 640 tiles or `base` for one 1024 × 1024 view.

### Multilingual OCR detection

*5.4.0; release section: `pp-ocrv5_mobile_det`, `pp-ocrv5_server_det`.*

The new mobile and server detectors locate text regions, including rotated and curved text, in documents and scene images.

### Multilingual OCR recognition

*5.4.0; release section: `pp-ocrv5_mobile_rec`, `pp-ocrv5_server_rec`.*

The new mobile and server recognizers read Simplified Chinese, Traditional Chinese, English, and Japanese, including handwriting and vertical text.

### Ordered document layout detection

*5.3.0; release section: `pp-doclayoutv2`.*

The new document layout integration detects and classifies page elements, then uses a separate pointer network to predict their reading order.

### Prompt-driven document analysis

*5.6.0; release section: `qianfanocr`.*

Provide a page image and a task prompt for structured parsing, table extraction, chart interpretation, document question answering, or key information extraction. The new integration can generate structured layout information before the final output.

### Structured extraction from chart and table images

*5.8.0; release section: `granite4vision`.*

The new document checkpoint extracts charts as CSV, summaries, or code and tables as JSON, HTML, or OTSL. It also supports semantic key-value extraction.

### Structured transcription from images

*4.56.0; release section: `kosmos-25`.*

Use task-specific prompts to choose between text blocks with image coordinates and Markdown that preserves document structure.

### Table structure and position recognition

*5.6.0; release section: `slanet`.*

Two new lightweight variants recognize table structure in document images and natural scenes. They recover the table structure alongside positional information.

### Table structure recognition

*5.4.0; release section: `slanext`.*

The table recognition integration provides separately trained weights for tables with and without visible ruling lines.

## Time series, proteins, and robotics

### Protein classification and structure prediction

*5.16.0; release section: `esmc-and-esmfold2`.*

Transformers adds a protein sequence encoder that can be used for sequence or residue classification and a folding model for predicting protein structures.

### Protein function question answering

*4.54.0; release section: `evolla`.*

The new protein-language integration accepts protein sequence and structure information together with a text question to generate answers about protein function.

### Robot manipulation from vision and language

*5.4.0; release section: `pi0`.*

The new robotics integration takes visual observations and language instructions and generates actions for manipulation tasks.

### Time-series auto-model import

*4.53.0.*

The time-series prediction auto class is now importable from the package root.

```python
from transformers import AutoModelForTimeSeriesPrediction
```

### Zero-shot quantile forecasting

*5.3.0; release section: `timesfm25`.*

The new version of the pretrained time-series model forecasts without dataset-specific training and supports continuous quantile prediction for probabilistic forecasts.
