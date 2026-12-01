# Model and task integrations

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Text generation architectures and checkpoints

### Base text generation with prefix attention (5.9.0)

Use raw text prompts with the new autoregressive base checkpoint. Its prefix attention is bidirectional for instruction tokens and causal for response tokens. [^source-1]

### Byte-level text checkpoints (4.57.0)

The new byte-level integration encodes input as UTF-8 byte IDs without a learned vocabulary. A separately trained entropy model determines the patch boundaries used by the main transformer. [^source-2]

### Compact long-context text checkpoint (5.1.0)

The new 1.96-billion-parameter text checkpoint supports a 128K-token context and exposes `use_deterministic` for consistent execution. [^source-3] [^source-4]

### Dense 4B text checkpoint with latent attention (5.13.0)

The newly supported dense 4B checkpoint uses multi-head latent attention to compress its KV cache. [^source-5]

### Dense and mixture-of-experts architecture support (4.51.0)

The `Qwen3` and `Qwen3MoE` architectures are available in 4.51.0. Their pretrained checkpoints were still pending when this version shipped.

### Dense text checkpoint support (4.54.0)

Native support for the new text family covers its dense 0.3B base checkpoint. [^source-6]

### Differentially private text checkpoint (4.57.0)

The pretrained 1B text checkpoint uses 1,024-token sequences. Its differential privacy guarantee is ε ≤ 2.0 and δ ≤ 1.1 × 10⁻¹⁰ for sequences after sampling and packing. [^source-7]

### Domain experts at inference time (4.57.0)

The new mixture-of-experts text checkpoints support including or excluding independently trained domain experts at inference time without further training. [^source-8]

### Encoder-decoder checkpoint variants (4.53.0)

The new sequence-to-sequence family includes checkpoints with different encoder and decoder sizes. Pretrained variants are available with either PrefixLM or UL2 objectives, alongside instruction-tuned variants. [^source-9]

### Flash and Pro mixture-of-experts checkpoints (5.8.0)

Transformers can load both the Flash and Pro checkpoints and the pretrained Base variant of each. [^source-10]

### Hybrid-attention mixture-of-experts checkpoints (5.9.0)

Transformers can load the new long-context text checkpoint, which combines sliding-window and full attention with shared and routed experts. [^source-11]

### Long-context checkpoints with unused draft weights (2026-09-huggingface-transformers-release-notes)

The new 1M-token MoE integration in 5.17.0 ignores the checkpoint's multi-token prediction weights at load time. Use ordinary generation with these checkpoints in Transformers. [^source-12]

### Long-context mixture-of-experts checkpoint (5.13.0)

The newly supported Flash text checkpoint accepts up to 256K tokens of context. [^source-13]

### Long-context text checkpoints (4.57.0)

The new shortcut-connected mixture-of-experts checkpoints support contexts up to 128K tokens. [^source-14]

### Mixture-of-experts checkpoint with compressed convolutional attention (5.13.0)

Transformers adds native support for the text checkpoint with compressed convolutional attention and 760M active parameters out of 8.4B total. [^source-15]

### Mixture-of-experts text checkpoints with variable query heads (5.7.0)

The new causal language-model family supports different query-head counts across decoder layers while keeping a common KV-cache shape. Its sigmoid router balances experts without an auxiliary load-balancing loss. [^source-16]

### Multilingual mixture-of-experts checkpoint (5.1.0)

Native support includes a multilingual mixture-of-experts checkpoint with 236 billion total parameters and 23 billion active during inference. [^source-17]

### Native hybrid Flash checkpoint loading (2026-10-huggingface-transformers-release-notes)

In 5.20.0, load the new hybrid Flash text checkpoint with `BailingHybridForCausalLM` without enabling `trust_remote_code`. [^source-18]

### Sliding-window text checkpoints (5.15.0)

Transformers adds native support for both the dense and mixture-of-experts variants with sliding-window attention. [^source-19]

### Sparse attention for long-context text generation (5.2.0)

The new long-context mixture-of-experts text architecture has native support and uses sparse attention. [^source-20]

### Two generations of text checkpoints (5.15.0)

Both generations of the newly integrated checkpoint family can be loaded natively. [First generation, #46867](https://github.com/huggingface/transformers/pull/46867) [Second generation, #47528](https://github.com/huggingface/transformers/pull/47528)

## Encoders, embeddings, retrieval, and classification

### Dense and late-interaction document retrieval (2026-09-huggingface-transformers-release-notes)

The 5.17.0 retriever accepts text queries and documents as text or page screenshots. Use multi-vector embeddings for MeanMaxSim scoring or mean-pooled embeddings for cosine similarity. [^source-21]

### Detection and masking of personal information (5.6.0)

The new bidirectional token classifier detects personally identifiable information for masking. It predicts eight privacy-related categories per token and decodes contiguous spans. [^source-22]

### Encoder loading with AutoModel (5.1.0)

`AutoModel` can now load `T5Gemma2Encoder` for encoder-only inference. [^source-23]

### Long-context bidirectional text encoders (2026-10-huggingface-transformers-release-notes)

The new encoder family in 5.20.0 accepts sequences up to 32,768 tokens. The 150M and 380M checkpoints support masked language modeling and fine-tuning, and a separate 150M checkpoint provides text embeddings. [^source-24]

### Multi-vector document retrieval (5.3.0)

The retrieval integration embeds text queries and document page images as multiple vectors and compares them to score pages against a query. [^source-25]

### Multilingual encoder (5.3.0)

The new bidirectional text encoder accepts sequences up to 8,192 tokens and covers European and other widely spoken languages. [^source-26]

### Multimodal embeddings with truncatable dimensions (2026-10-huggingface-transformers-release-notes)

The new 5.19.0 encoder embeds text, images, audio, and video, including mixed inputs, into the same 768-dimensional space. Embeddings support truncation to 512, 256, or 128 dimensions, and unused vision or audio towers can be disabled at load time. [^source-27]

### Native long-context retrieval encoders (2026-09-huggingface-transformers-release-notes)

Transformers 5.18.0 adds a native encoder for the `gte-*-v1.5`, `gte-multilingual-*`, `gte-en-mlm-*`, and `snowflake-arctic-embed-m-v2.0` checkpoint families. [^source-28]

### Native long-context text embeddings (5.5.0)

The newly built-in embedding encoder accepts up to 8,192 tokens and uses task-specific instruction prefixes for search, clustering, and classification. [^source-29]

### Question answering with ModernBERT (4.51.0)

`ModernBertForQuestionAnswering` adds a span-prediction head for extractive question answering.

### Sequence classification for hybrid vision-language checkpoints (5.3.0)

The hybrid vision-language family introduced in 5.2 now supports sequence classification. [^source-30]

### Sequence classification heads (5.6.0)

The affected text checkpoint family gains `ForSequenceClassification` heads for assigning labels to whole sequences. [^source-31]

### Single-token decision scoring (2026-11-huggingface-transformers-release-notes)

In 5.23.0, use the experimental `pipeline("decision", model=checkpoint)` or the checkpoint model's `decide()` method to score single-token labels at the final prompt token. For the new decision head, the checkpoint includes `head.safetensors` and `judge_config.json`. [^source-32]

### Task-specific multilingual embeddings (5.4.0)

The new embedding integration accepts inputs up to 8,192 tokens and includes five built-in LoRA adapters for tasks such as retrieval and classification. [^source-33]

### Token classification (4.57.0)

The new `DeepseekV3ForTokenClassification` class adds a token classification head for the causal language model family. [^source-34]

### Vision-language document encoding (5.3.0)

The new vision-language encoder combines a bidirectional text encoder with an image encoder to represent documents containing both text and images. [^source-35]

### Visual document retrieval (4.53.0)

The document retrieval integration takes page images and produces multi-vector embeddings that capture layout alongside text. Rank documents against a query using late-interaction similarity scores. [^source-36]

## Vision-language and multimodal generation

### Additional vision-language architecture (5.13.0)

Transformers adds native checkpoint loading for the vision-language architecture listed in the release notes. [^source-37]

### Base multimodal model loading (5.6.0)

The affected multimodal family's Thinker component can now load as a base model with no generation head. [^source-38]

### Dense multimodal checkpoint (5.15.0)

Transformers supports the new dense 30B multimodal checkpoint with a 2B vision encoder and a 28B text decoder. [^source-39]

### Edge checkpoint loading (5.15.0)

The new Edge checkpoint can be loaded natively in Transformers. [^source-40]

### Hybrid sparse and linear attention checkpoints (5.16.0)

Transformers adds native support for hybrid text and multimodal checkpoints that combine block-sparse attention with gated linear attention. [^source-41]

### Hybrid vision-language checkpoints (5.2.0)

The new vision-language family has native support for its dense and mixture-of-experts variants. The 397B checkpoint combines linear attention with sparse experts. [^source-42]

### Inkling multimodal checkpoints (5.14.0)

Inkling accepts text, image, and audio inputs and generates text. It has 975B total parameters and 41B active parameters. [^source-43]

### Joint text, image, video, and audio reasoning (2026-09-huggingface-transformers-release-notes)

The new hybrid multimodal integration in 5.18.0 uses `<image>`, `<video>`, and `<audio>` context tokens. Audio requires a checkpoint with the optional sound encoder. [^source-44]

### Long-context vision-language checkpoint (5.8.0)

The new vision-language checkpoint accepts image and text inputs and supports up to 256K tokens of context. [^source-45]

### Multimodal generation with a shared context budget (2026-10-huggingface-transformers-release-notes)

The new 5.20.0 MoE integration shares a 1,048,576-token context across text, image, audio, and video inputs and generates text. It supports BF16 and NVFP4 checkpoints. [^source-46]

### Multimodal instruction and reasoning (5.4.0)

The new mixture-of-experts integration handles instruction following and reasoning in one model, accepts text and images, and supports a 256K-token context. [^source-47]

### Multimodal mixture-of-experts support (4.57.0)

Transformers adds native support for the multimodal mixture-of-experts family. [^source-48]

### Native support for the multimodal Flash checkpoint (github-releases)

Transformers 5.16.1 adds native support for the 320B multimodal Flash checkpoint, which uses 18B active parameters and combines sparse and linear attention. [Checkpoint documentation](https://huggingface.co/docs/transformers/main/en/model_doc/glm5_next)

### Native-resolution image input (4.57.0)

The new lightweight vision-language integration processes images up to 512 × 512 pixels at native resolution. It tiles larger images, and the 1.6B variant also receives a downscaled thumbnail of the whole image. [^source-49]

### Reasoning effort for long-context vision-language generation (2026-10-huggingface-transformers-release-notes)

The new 5.22.0 MoE checkpoint accepts text and images with a 1M-token context. Its per-request `reasoning_effort` accepts `"low"`, `"medium"`, and `"high"` (the default). [^source-50]

### Selecting text or image output (4.52.1)

The new unified vision-language integration accepts text and images as inputs. Select a single output modality for each generation call. [^source-51]

### Shared multimodal architecture (5.13.0)

The 2.5, 2.6, and 2.7 versions of the multimodal checkpoint family use one native architecture for text and visual inputs. [^source-52]

### Spatial positions for sliced images (2026-10-huggingface-transformers-release-notes)

The 4.7 vision-language integration in 5.20.0 supports 4× and 16× visual downsampling. Its canvas M-RoPE preserves spatial relationships across slices of an image and temporal order across video frames. [^source-53]

### Specialized text and vision-language checkpoints (5.16.0)

Transformers adds native support for the base architecture used by these small, specialized text and vision-language checkpoints. [^source-54]

### Text generation from multimodal inputs (4.53.0)

The new checkpoint family generates text from text, images, video, or audio. For the image-text pipeline, place `<image_soft_token>` in the prompt where the supplied image belongs. [^source-55]

```python
import torch
from transformers import pipeline

generate = pipeline(
    "image-text-to-text", model=checkpoint, torch_dtype=torch.bfloat16, device="cuda"
)
output = generate(image_url, text="<image_soft_token> Describe this image.")
```

### Video inputs and thinking tokens (2026-09-huggingface-transformers-release-notes)

The new vision-language integration in 5.18.0 accepts video as well as images and text, and supports `<think>...</think>` tokens. [^source-56]

### Vision-language architecture availability (4.53.0)

One new vision-language architecture shipped ahead of its pretrained checkpoints. [^source-57]

### Vision-language generation with built-in draft layers (5.16.0)

The new sparse vision-language integration supports aspect-ratio-dependent image tiling. For checkpoints with multi-token prediction layers, use `model.generate(**inputs, use_mtp=True)` to enable speculative decoding. [^source-58]

### Visual question answering and document understanding (4.55.0)

The new vision-language integration supports image captioning, visual question answering, and interpreting documents and charts. [^source-59]

## Document layout, OCR, tables, and charts

### Chart-to-table conversion (5.4.0)

Transformers adds native support for converting chart images into tables. [^source-60]

### Document image classifiers (5.4.0)

The new document classifiers have variants for page orientation, table classification, and text-line orientation. The same family adds a CPU-oriented backbone for image classification and downstream vision tasks. [^source-61] [^source-62]

### Document image rectification (5.4.0)

The rectification integration corrects skew and perspective distortion in either a single document image or a batch. [^source-63]

### Document layout and reading order (5.1.0)

The new document layout integration predicts region masks and reading order in a single pass. [^source-64]

### Formula and table recognition (5.8.0)

The standard and Plus large variants support image-to-text recognition of mathematical formulas and table structures in document and scene images. [^source-65]

### Multi-page OCR with region boxes (2026-10-huggingface-transformers-release-notes)

The new 5.20.0 OCR integration can transcribe multiple pages and return region bounding boxes. Use the `gundam` mode for dynamic cropping into 640 × 640 tiles or `base` for one 1024 × 1024 view. [^source-66]

### Multilingual OCR detection (5.4.0)

The new mobile and server detectors locate text regions, including rotated and curved text, in documents and scene images. [^source-67] [^source-68]

### Multilingual OCR recognition (5.4.0)

The new mobile and server recognizers read Simplified Chinese, Traditional Chinese, English, and Japanese, including handwriting and vertical text. [^source-69] [^source-70]

### Multimodal document OCR (5.1.0)

The new OCR integration supports complex page layouts. For a two-stage workflow, detect page regions with the layout model and run recognition on those regions in parallel. [^source-71]

### Ordered document layout detection (5.3.0)

The new document layout integration detects and classifies page elements, then uses a separate pointer network to predict their reading order. [^source-72]

### Prompt-driven document analysis (5.6.0)

Provide a page image and a task prompt for structured parsing, table extraction, chart interpretation, document question answering, or key information extraction. The new integration can generate structured layout information before the final output. [^source-73]

### Structured extraction from chart and table images (5.8.0)

The new document checkpoint extracts charts as CSV, summaries, or code and tables as JSON, HTML, or OTSL. It also supports semantic key-value extraction. [^source-74]

### Structured transcription from images (4.56.0)

Use task-specific prompts to choose between text blocks with image coordinates and Markdown that preserves document structure. [^source-75]

### Table structure and position recognition (5.6.0)

Two new lightweight variants recognize table structure in document images and natural scenes. They recover the table structure alongside positional information. [^source-76]

### Table structure recognition (5.4.0)

The table recognition integration provides separately trained weights for tables with and without visible ruling lines. [^source-77]

## Vision encoders, detection, segmentation, and matching

### Encoder-only image segmentation (4.54.0)

The new encoder-only mask architecture supports inference through the image segmentation pipeline. [^source-78] [^source-79]

### Full text embeddings for prompted segmentation (5.9.0)

For the three affected text-prompted segmentation architectures, replace pooled text encoder outputs supplied as `text_embeds` with the full text embeddings. [^source-80]

### General-purpose video encoder (5.13.0)

The new video encoder provides reusable video representations for downstream video understanding tasks. [^source-81]

### Local feature matching and native loading

**Local image feature matching (4.53.0).**

Pair the new matcher with a keypoint detector to obtain local correspondences between two images for tasks such as homography or relative pose estimation. [^source-82]

**Native keypoint matcher loading (5.5.0).**

When loading the local feature matcher introduced in 4.53, remove `trust_remote_code=True` and use the built-in model loader. [^source-83]

### Online video segmentation (5.4.0)

The new video segmentation integration propagates object queries between frames, allowing online segmentation without a separate tracking module. [^source-84]

### Point and box prompts for high-quality segmentation (4.52.1)

The new high-quality segmentation integration accepts 2D points and bounding boxes. Multiple points on one image can prompt a single mask, and fine-tuning support is pending. [^source-85]

### Prompted vision tasks (4.56.0)

The new native vision integration selects captioning, object detection, or segmentation through text task prompts. [^source-86]

### Real-time object detection checkpoints (5.7.0)

The new object detector comes in eight sizes from X through Atto. Larger variants adapt single-scale backbone output into multiscale features, while the lightest variants use pruned backbones. [^source-87]

### Satellite canopy height estimation (5.4.0)

The new canopy mapping integration estimates forest canopy height at meter-scale resolution from optical satellite images. [^source-88]

### Semi-dense image matching (4.54.0)

The new semi-dense matcher accepts an image pair directly and finds pixel correspondences. [^source-89]

### Text-prompted segmentation with a compact encoder (5.6.0)

The new segmentation variant accepts text prompts through a compact text encoder and uses the original image encoder. [^source-90]

### TIPSv2 checkpoints (5.14.0)

Transformers adds native checkpoint support for TIPSv2 and TIPSv2 DPT. [^source-91] [^source-92]

### Variable-resolution vision backbone (5.13.0)

The new vision backbone accepts varying image resolutions and returns both an image-level `summary` embedding and dense spatial `features`. [^source-93]

### Video encoding (4.53.0)

A new video encoder supports motion understanding and human action anticipation. [^source-94]

### Zero-shot object grounding (4.55.0)

The new grounding and detection integration supports zero-shot object detection and can run checkpoints from both collections listed in the release notes. [^source-95]

## Speech recognition, translation, alignment, and diarization

### Audio inference with vLLM (5.6.0)

The affected audio models now support inference with vLLM on Transformers 5. [^source-96]

### Audio-language checkpoint loading (5.9.0)

Transformers can now load checkpoints from the next generation of the audio-language model family identified in the release notes. [^source-97]

### CTC speech recognition (4.57.0)

`ParakeetForCTC` is available for automatic speech recognition with CTC training loss and greedy CTC decoding. [^source-98]

### Encoder-only speech transcription (5.16.0)

The new CTC checkpoints transcribe speech with a single forward pass followed by greedy CTC decoding. [^source-99]

### English and multilingual streaming speech recognition (5.13.0)

Two new 600M-parameter speech recognition architectures support streaming and batch transcription with punctuation and capitalization. Choose the multilingual or English checkpoint as needed, and use 80, 160, 560, or 1120 ms chunks with cached encoder context for streaming. [^source-100] [^source-101]

### Joint transcription and speaker diarization (2026-10-huggingface-transformers-release-notes)

The new 5.20.0 audio integration accepts hotword prompts and returns time-aligned speaker labels with the transcript as `[start][S01]text[end]` segments. Its processor chunks long audio into windows. [^source-102]

### Long-form audio input (4.54.0)

The new audio integration offers a dedicated transcription mode with automatic language detection. It accepts up to 30 minutes for transcription or 40 minutes for audio understanding, which includes question answering and summarization. [^source-103]

### Long-form speech recognition (5.3.0)

The new integration transcribes up to 60 minutes of continuous audio and produces speaker labels and timestamps in the same pass. Its audio tokenizers operate at 24 kHz, and it supports custom hotwords and code-switching across more than 50 supported languages. [^source-104]

### Maximum speech input positions (5.13.0)

The affected speech recognition config exposes `max_source_positions` so inference engines can read the limit directly. [^source-105]

### Multilingual speech recognition checkpoints (2026-11-huggingface-transformers-release-notes)

The 5.24.0 speech recognition integration covers more than 1,600 languages with greedy CTC and autoregressive transcription variants. The autoregressive variant accepts a language code such as `"eng_Latn"` to guide transcription. [^source-106]

### Prompted speech transcription with speaker annotations (5.8.0)

Supply audio and a text prompt to request a transcript, speaker annotations, or word-level timestamps. [^source-107]

### Selecting transcription or speech translation (2026-09-huggingface-transformers-release-notes)

In 5.17.0, `CanaryProcessor` selects the task through the decoder prompt. Set `source_lang` and `target_lang` to the same language for transcription or to different languages for translation. [^source-108]

### Speech recognition with hotwords and punctuation (2026-09-huggingface-transformers-release-notes)

The new 5.17.0 recognizer supports Chinese, English, and Japanese, accepts hotword hints, and emits punctuation directly. [^source-109]

### Speech recognition, forced alignment, and hotwords

**Multilingual speech recognition and forced alignment (5.13.0).**

The new speech recognizer can detect the input language automatically. Its companion forced aligner accepts audio and a transcript to produce word timestamps, including for transcripts generated by a different recognizer. [^source-110]

**Speech recognition hotwords (5.15.0).**

The multilingual recognizer introduced alongside a forced aligner now parses hotword hints during transcription. [Hotword support, #47111](https://github.com/huggingface/transformers/pull/47111)

### Streaming diarization and preceding audio context

**Streaming speaker diarization (2026-09-huggingface-transformers-release-notes).**

The 5.18.0 diarization integration handles up to eight speakers in first-arrival order, with a configurable input buffer from 80 ms to 30.4 s and output frame resolution in multiples of 10 ms. Use chunked inference for audio of arbitrary duration. [^source-111]

**Left context in streaming diarization (2026-10-huggingface-transformers-release-notes).**

In 5.22.0, the streaming diarization integration supports left context, so inference on a chunk can incorporate preceding audio. [^source-112]

### Streaming speech recognition (5.1.0)

The speech recognition integration adds a streaming variant for incremental audio input. [^source-113]

### Streaming speech transcription (4.53.0)

The streaming speech-to-text integration offers an English/French checkpoint and a separate English-only checkpoint. [^source-114]

### Streaming transcription from live audio (5.2.0)

The speech recognition family previously supported for complete recordings now has a dedicated real-time checkpoint. Feed it successive chunks of incoming audio for incremental transcription. [^source-115]

### Token-and-duration transducer speech recognition (5.9.0)

The speech-recognition family with CTC support now also accepts token-and-duration transducer checkpoints. [^source-116]

## Speech synthesis, music, and audio codecs

### Acoustic tokenization for long-form speech synthesis (5.2.0)

The long-form speech synthesis integration adds a continuous acoustic tokenizer. It extracts acoustic features to use alongside the separate semantic features. [^source-117]

### Audio codec with non-causal attention (5.13.0)

The newly supported audio codec uses non-causal attention. [^source-118] [^source-119]

### Dialogue synthesis with audio conditioning (4.53.0)

The dialogue synthesis integration accepts a transcript that includes nonverbal sounds such as laughter and coughing. Supply reference audio to condition the generated voice and tone. [^source-120]

### Long-form music understanding (5.5.0)

The new audio-language integration accepts recordings up to 20 minutes long and uses a shared encoder for speech, sound, and music. [^source-121]

### Long-form speech synthesis with multiple speakers (2026-09-huggingface-transformers-release-notes)

Transformers 5.17.0 can synthesize long-form speech with multiple speakers using the new text-to-speech integration. [^source-122]

### Multi-speaker synthesis and its audio tokenizer

**Multi-speaker audio generation (5.3.0).**

The audio generation integration supports single- and multi-speaker synthesis and can use reference voices for zero-shot voice cloning. [^source-123]

**Audio tokenization at 25 frames per second (5.3.0).**

The accompanying audio tokenizer encodes 24 kHz speech, music, and sound effects at 25 frames per second. [^source-124]

### Semantic audio tokenization (4.56.0)

The new audio codec represents semantic content alongside acoustic information when tokenizing audio for an audio language model. [^source-125]

### Single-codebook audio round trips (2026-09-huggingface-transformers-release-notes)

The new speech codec in 5.17.0 takes 16 kHz audio, emits 50 tokens per second from a single codebook, and decodes to 24 kHz audio. [^source-126]

### Single-codebook audio tokenization (2026-11-huggingface-transformers-release-notes)

The 5.24.0 codec integration encodes 24 kHz mono audio into discrete tokens at 40 or 75 tokens per second, depending on the checkpoint. Use `WavTokenizerModel` for encoding and reconstruction or `WavTokenizerEncoderModel` for encoding alone. [^source-127]

## Proteins, forecasting, and robotics

### Protein classification and structure prediction (5.16.0)

Transformers adds a protein sequence encoder that can be used for sequence or residue classification and a folding model for predicting protein structures. [^source-128]

### Protein function question answering (4.54.0)

The new protein-language integration accepts protein sequence and structure information together with a text question to generate answers about protein function. [^source-129]

### Robot manipulation from vision and language (5.4.0)

The new robotics integration takes visual observations and language instructions and generates actions for manipulation tasks. [^source-130]

### Zero-shot quantile forecasting (5.3.0)

The new version of the pretrained time-series model forecasts without dataset-specific training and supports continuous quantile prediction for probabilistic forecasts. [^source-131]

## Evidence locators

[^source-1]: Base checkpoint, #46025: `sources/transformers-5.9.0-release.md#hrm-text`.
[^source-2]: Tokenizer and patcher: `sources/transformers-4.57.0-release.md#blt`.
[^source-3]: Checkpoint integration: `sources/transformers-5.1.0-release.md#youtu-llm`.
[^source-4]: Deterministic option, #43759: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-5]: Checkpoint support, #41116: `sources/transformers-5.13.0-github-releases.md#minicpm3`.
[^source-6]: Supported variant: `sources/transformers-4.54.0-release.md#ernie-45`.
[^source-7]: Sequence length and privacy unit: `sources/transformers-4.57.0-release.md#vault-gemma`.
[^source-8]: Checkpoint family: `sources/transformers-4.57.0-release.md#flex-olmo`.
[^source-9]: Encoder-decoder family: `sources/transformers-4.53.0-release.md#encoder-decoder-gemma`.
[^source-10]: Supported checkpoints: `sources/transformers-5.8.0-release.md#deepseek-v4`.
[^source-11]: Checkpoint support, #46115: `sources/transformers-5.9.0-release.md#cohere2moe`.
[^source-12]: Checkpoint support, #48473: `sources/2026-09-huggingface-transformers-release-notes.md#hyv4`.
[^source-13]: Checkpoint support, #45144: `sources/transformers-5.13.0-github-releases.md#mimo-v2-flash`.
[^source-14]: Context limit: `sources/transformers-4.57.0-release.md#longcat-flash`.
[^source-15]: Checkpoint support, #45862: `sources/transformers-5.13.0-github-releases.md#zaya`.
[^source-16]: Text model integration, #45673: `sources/transformers-5.7.0-release.md#laguna`.
[^source-17]: Checkpoint integration: `sources/transformers-5.1.0-release.md#exaone-moe`.
[^source-18]: Native loading, #49446: `sources/2026-10-huggingface-transformers-release-notes.md#ling-30`.
[^source-19]: Checkpoint support, #47179: `sources/transformers-5.15.0-github-releases.md#granitemoeswa--graniteswa`.
[^source-20]: Text integration, #43858: `sources/transformers-5.2.0-release.md#glm-5---glmmoedsa`.
[^source-21]: Retriever, #47992: `sources/2026-09-huggingface-transformers-release-notes.md#neomme`.
[^source-22]: Privacy filtering integration, #45580: `sources/transformers-5.6.0-release.md#openai-privacy-filter`.
[^source-23]: Encoder loading, #43559: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-24]: Encoder variants, #49596: `sources/2026-10-huggingface-transformers-release-notes.md#ultrabert`.
[^source-25]: Document retrieval: `sources/transformers-5.3.0-release.md#colmodernvbert`.
[^source-26]: Encoder support: `sources/transformers-5.3.0-release.md#eurobert`.
[^source-27]: Multimodal encoder, #49364: `sources/2026-10-huggingface-transformers-release-notes.md#embeddinggemma2`.
[^source-28]: Checkpoint coverage, #48416: `sources/2026-09-huggingface-transformers-release-notes.md#gte`.
[^source-29]: Encoder integration, #43067: `sources/transformers-5.5.0-release.md#nomicbert`.
[^source-30]: Classification support, #44406: `sources/transformers-5.3.0-release.md#bugfixes-and-improvements`.
[^source-31]: Classification heads, #45551: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-32]: Decision pipeline, #50054: `sources/2026-11-huggingface-transformers-release-notes.md#jev`.
[^source-33]: Embedding integration: `sources/transformers-5.4.0-release.md#jina-embeddings-v3`.
[^source-34]: Task support, #40641: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-35]: Document encoder: `sources/transformers-5.3.0-release.md#modernvbert`.
[^source-36]: Document retrieval integration: `sources/transformers-4.53.0-release.md#colqwen2`.
[^source-37]: Architecture support, #46417: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-38]: Base model loading, #45457: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-39]: Checkpoint support: `sources/transformers-5.15.0-github-releases.md#meta-muse-glimmer`.
[^source-40]: Checkpoint support, #47181: `sources/transformers-5.15.0-github-releases.md#cosmos3-edge`.
[^source-41]: Model integration: `sources/transformers-5.16.0-github-releases.md#qwen4-exp`.
[^source-42]: Vision-language integration, #43830: `sources/transformers-5.2.0-release.md#qwen35-qwen35-moe`.
[^source-43]: Model support, #47347: `sources/transformers-5.14.0-github-releases.md#new-model-additions`.
[^source-44]: Multimodal inputs, #46509: `sources/2026-09-huggingface-transformers-release-notes.md#nemotronh-omni`.
[^source-45]: Vision-language integration: `sources/transformers-5.8.0-release.md#exaone-45`.
[^source-46]: Checkpoint support, #49644: `sources/2026-10-huggingface-transformers-release-notes.md#muse-spark-open`.
[^source-47]: Multimodal integration: `sources/transformers-5.4.0-release.md#mistral4`.
[^source-48]: Integration, #41025: `sources/transformers-4.57.0-release.md#qwen3-omni-moe`.
[^source-49]: Image preprocessing: `sources/transformers-4.57.0-release.md#lfm2-vl`.
[^source-50]: Generation settings: `sources/2026-10-huggingface-transformers-release-notes.md#recommended-settings`.
[^source-51]: Generation integration: `sources/transformers-4.52.1-release.md#janus`.
[^source-52]: Checkpoint support, #45630: `sources/transformers-5.13.0-github-releases.md#kimik-25-26-and-27`.
[^source-53]: Visual positions, #48979: `sources/2026-10-huggingface-transformers-release-notes.md#minicpm-v-47`.
[^source-54]: Model integration: `sources/transformers-5.16.0-github-releases.md#coherecompass`.
[^source-55]: Supported checkpoints: `sources/transformers-4.53.0-release.md#gemma3n`.
[^source-56]: Model inputs, #44314: `sources/2026-09-huggingface-transformers-release-notes.md#hyperclovax-vision-v2`.
[^source-57]: Architecture release status: `sources/transformers-4.53.0-release.md#glm-41v`.
[^source-58]: Model integration and generation option: `sources/transformers-5.16.0-github-releases.md#step3p7`.
[^source-59]: Supported checkpoint: `sources/transformers-4.55.0-release.md#command-a-vision`.
[^source-60]: Chart conversion, #43767: `sources/transformers-5.4.0-release.md#parallelization`.
[^source-61]: Classifier variants: `sources/transformers-5.4.0-release.md#pplcnet`.
[^source-62]: CPU backbone: `sources/transformers-5.4.0-release.md#pplcnetv3`.
[^source-63]: Document rectification integration: `sources/transformers-5.4.0-release.md#uvdoc`.
[^source-64]: Layout integration: `sources/transformers-5.1.0-release.md#pp-doclayoutv3`.
[^source-65]: Recognition integration: `sources/transformers-5.8.0-release.md#pp-formulanet`.
[^source-66]: OCR modes, #46836: `sources/2026-10-huggingface-transformers-release-notes.md#unlimitedocr`.
[^source-67]: Mobile detector: `sources/transformers-5.4.0-release.md#pp-ocrv5_mobile_det`.
[^source-68]: Server detector: `sources/transformers-5.4.0-release.md#pp-ocrv5_server_det`.
[^source-69]: Mobile recognizer: `sources/transformers-5.4.0-release.md#pp-ocrv5_mobile_rec`.
[^source-70]: Server recognizer: `sources/transformers-5.4.0-release.md#pp-ocrv5_server_rec`.
[^source-71]: OCR integration: `sources/transformers-5.1.0-release.md#glmocr`.
[^source-72]: Layout analysis: `sources/transformers-5.3.0-release.md#pp-doclayoutv2`.
[^source-73]: Document analysis integration, #45280: `sources/transformers-5.6.0-release.md#qianfanocr`.
[^source-74]: Document extraction integration: `sources/transformers-5.8.0-release.md#granite4vision`.
[^source-75]: Document transcription modes: `sources/transformers-4.56.0-release.md#kosmos-25`.
[^source-76]: Table recognition integration, #45532: `sources/transformers-5.6.0-release.md#slanet`.
[^source-77]: Table recognition integration: `sources/transformers-5.4.0-release.md#slanext`.
[^source-78]: Segmentation architecture: `sources/transformers-4.54.0-release.md#eomt`.
[^source-79]: Pipeline compatibility: `sources/transformers-4.54.0-release.md#breaking-changes`.
[^source-80]: Breaking change, #45922: `sources/transformers-5.9.0-release.md#breaking-changes`.
[^source-81]: Encoder support, #39895: `sources/transformers-5.13.0-github-releases.md#videoprism`.
[^source-82]: Feature matching integration: `sources/transformers-4.53.0-release.md#lightglue`.
[^source-83]: Feature matcher migration, #45122: `sources/transformers-5.5.0-release.md#breaking-changes`.
[^source-84]: Video segmentation integration: `sources/transformers-5.4.0-release.md#videomt`.
[^source-85]: Segmentation integration: `sources/transformers-4.52.1-release.md#sam-hq`.
[^source-86]: Supported tasks: `sources/transformers-4.56.0-release.md#florence-2`.
[^source-87]: Detector integration, #44339: `sources/transformers-5.7.0-release.md#deimv2`.
[^source-88]: Canopy mapping integration: `sources/transformers-5.4.0-release.md#chmv2`.
[^source-89]: Matching integration: `sources/transformers-4.54.0-release.md#efficient-loftr`.
[^source-90]: Segmentation integration, #44320: `sources/transformers-5.6.0-release.md#sam3-litetext`.
[^source-91]: TIPSv2: `sources/transformers-5.14.0-github-releases.md#tipsv2`.
[^source-92]: TIPSv2 DPT: `sources/transformers-5.14.0-github-releases.md#tipsv2-dpt`.
[^source-93]: Backbone outputs, #46425: `sources/transformers-5.13.0-github-releases.md#radio`.
[^source-94]: Video encoder: `sources/transformers-4.53.0-release.md#v-jepa-2`.
[^source-95]: Supported checkpoint collections: `sources/transformers-4.55.0-release.md#mm-grounding-dino`.
[^source-96]: Audio compatibility, #45326: `sources/transformers-5.6.0-release.md#audio`.
[^source-97]: Checkpoint support, #44830: `sources/transformers-5.9.0-release.md#audio`.
[^source-98]: Speech recognition integration: `sources/transformers-4.57.0-release.md#parakeet`.
[^source-99]: Speech model integration: `sources/transformers-5.16.0-github-releases.md#granitespeech5`.
[^source-100]: Multilingual checkpoint, #46565: `sources/transformers-5.13.0-github-releases.md#nemotron-35-asr`.
[^source-101]: English checkpoint, #46332: `sources/transformers-5.13.0-github-releases.md#nemotronasrstreaming`.
[^source-102]: Transcript format, #48386: `sources/2026-10-huggingface-transformers-release-notes.md#moss-transcribe-diarize`.
[^source-103]: Audio input limits: `sources/transformers-4.54.0-release.md#voxtral`.
[^source-104]: Speech recognition: `sources/transformers-5.3.0-release.md#vibevoice-asr`.
[^source-105]: Config field, #46472: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-106]: Speech recognition variants, #43265: `sources/2026-11-huggingface-transformers-release-notes.md#omnilingual-asr`.
[^source-107]: Speech integration: `sources/transformers-5.8.0-release.md#granitespeechplus`.
[^source-108]: Decoder prompt, #46825: `sources/2026-09-huggingface-transformers-release-notes.md#canary`.
[^source-109]: Speech recognition, #46180: `sources/2026-09-huggingface-transformers-release-notes.md#fun-asr-nano`.
[^source-110]: Transcription and alignment, #43838: `sources/transformers-5.13.0-github-releases.md#qwen3-asr`.
[^source-111]: Diarization, #49056: `sources/2026-09-huggingface-transformers-release-notes.md#nemotron-3-diarization`.
[^source-112]: Diarization context, #49283: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements-2`.
[^source-113]: Streaming support, #43702: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-114]: Transcription checkpoints: `sources/transformers-4.53.0-release.md#kyutai-speech-to-text`.
[^source-115]: Streaming checkpoint, #43769: `sources/transformers-5.2.0-release.md#voxtralrealtime`.
[^source-116]: Transducer integration, #44171: `sources/transformers-5.9.0-release.md#new-model-additions`.
[^source-117]: Acoustic tokenizer, #43400: `sources/transformers-5.2.0-release.md#vibevoice-acoustic-tokenizer`.
[^source-118]: Codec support, #44178: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-119]: Attention, #46963: `sources/transformers-5.13.0-github-releases.md#attention`.
[^source-120]: Dialogue synthesis integration: `sources/transformers-4.53.0-release.md#dia`.
[^source-121]: Audio-language integration, #43538: `sources/transformers-5.5.0-release.md#musicflamingo`.
[^source-122]: Synthesis integration, #40546: `sources/2026-09-huggingface-transformers-release-notes.md#vibevoice`.
[^source-123]: Audio generation: `sources/transformers-5.3.0-release.md#higgs-audio-v2`.
[^source-124]: Audio tokenizer: `sources/transformers-5.3.0-release.md#higgs-audio-v2-tokenizer`.
[^source-125]: Audio tokenization: `sources/transformers-4.56.0-release.md#x-codec`.
[^source-126]: Codec input and output, #47143: `sources/2026-09-huggingface-transformers-release-notes.md#neucodec`.
[^source-127]: Codec input and modes, #47662: `sources/2026-11-huggingface-transformers-release-notes.md#wavtokenizer`.
[^source-128]: Model integrations: `sources/transformers-5.16.0-github-releases.md#esmc-and-esmfold2`.
[^source-129]: Supported inputs: `sources/transformers-4.54.0-release.md#evolla`.
[^source-130]: Robotics integration: `sources/transformers-5.4.0-release.md#pi0`.
[^source-131]: Forecasting support: `sources/transformers-5.3.0-release.md#timesfm25`.
