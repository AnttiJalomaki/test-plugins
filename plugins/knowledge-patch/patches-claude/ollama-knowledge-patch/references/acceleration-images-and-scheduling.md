# Acceleration, images, and scheduling

## Release and platform compatibility

### Withdrawn 0.32.2 release

Version 0.32.2 was withdrawn. Use 0.32.3 or later.

Attribution: `0.30-0.32`.

### JetPack 5 support removed

Version 0.40.18 drops JetPack 5 support from the llama.cpp backend. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04018)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Vulkan acceleration by default

Version 0.30 enables Vulkan GPU acceleration by default on supported hardware.

Attribution: `0.30-0.32`.

### Expanded CUDA hardware support

Version 0.32.3 adds CUDA support on Windows ARM64 and enables B200 accelerators with CUDA 12.

Attribution: `0.30-0.32`.

### CUDA 13.5 for Windows on ARM

Version 0.40.16 adds CUDA 13.5 support on Windows on ARM. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04016)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Model loading on integrated GPUs

Version 0.40.17 resolves the Vulkan `Failed to allocate pinned memory` load error on integrated GPUs. It also lets partially offloaded models allocate their KV cache on Windows integrated GPUs. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Prebuilt dependencies for source builds

Starting in 0.40.17, source builds can use prebuilt MLX-C and XGrammar binaries. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

## MLX selection, model inputs, and weight formats

### Automatic MLX selection on ARM-based Macs

In 0.40.0, architectures supported by the MLX runtime use it automatically on ARM-based Macs, so regular model tags work with `ollama pull` and `ollama run` for supported chat models. The release also adds MLX support for the decision and embedding models listed in the notes. [MLX defaults and supported models](sources/2026-09-ollama-ollama-release-notes.md#v0400)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Run the original MLX preview

The MLX preview in 0.19 requires an ARM-based Mac with more than 32 GB of unified memory for the `:35b-a3b-coding-nvfp4` build. Pass the full identifier to `ollama run` or select it with `--model` when launching an integration. [Preview setup and model identifier](sources/ollama-mlx-preview.md#get-started)

### Import NVFP4 weights with MLX

The MLX engine on ARM-based Macs can import and run compatible model-optimized NVFP4 weights prepared for datacenter deployment. [NVFP4 support](sources/ollama-mlx-performance.md#higher-quality-responses-with-nvfp4)

### MLX model load timeout

Starting in 0.32.1, MLX text model loading honors `OLLAMA_LOAD_TIMEOUT`.

Attribution: `0.30-0.32`.

### Structured output on MLX

Starting in 0.33.1, MLX-backed models support structured-output requests. [Release notes](sources/ollama-0.33.1-releases.md#whats-changed)

Attribution: `0.33.0`.

### Image and audio input on MLX

Version 0.33.3 enables image and audio inputs on MLX for the model family listed in the release notes. [Supported model](sources/ollama-0.33.3-releases.md#whats-changed)

Attribution: `0.33.0`.

### Vision model support on MLX

Version 0.34.3 adds MLX support on ARM-based Macs for the vision family listed in the release notes. [Supported vision family](sources/2026-09-ollama-ollama-release-notes.md#v0343)

Attribution: `2026-09-ollama-ollama-release-notes`.

### MLX support for an additional model variant

Use 0.33.1 or later to run the variant listed in the release notes on the MLX backend. [Supported variant](sources/_index-releases.md#v0331)

## Speculative decoding and draft limits

### Automatic multi-token prediction on MLX

On ARM-based Macs, the supported `:12b-mlx` build uses multi-token prediction by default in 0.31 or later and tunes the draft length automatically. If you previously downloaded the model, run `ollama pull <model>:12b-mlx` again with the supported model name to get the updated build. [Supported model and tag](sources/ollama-0.31-multi-token-prediction.md#get-started)

Attribution: `0.30-0.32`.

### Speculative draft token limit

`draft_num_predict` caps the number of speculative draft tokens per step, and `0` disables drafting. Separate draft models default to `4`, and embedded multi-token prediction (MTP) tensors require an explicit value. [Parameter reference](sources/_index-modelfile.md#valid-parameters-and-values)

```dockerfile
PARAMETER draft_num_predict 4
```

### Speculative decoding draft support

Starting in 0.40.7, llama-server infers the speculative draft model type automatically. Version 0.40.12 adds DFlash2 draft model support to the MLX backend. [Draft type inference](sources/2026-10-ollama-ollama-release-notes.md#v0407) · [MLX draft support](sources/2026-10-ollama-ollama-release-notes.md#v04012)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Memory, placement, and concurrent requests

### Model placement and memory reporting

For models implemented in the new engine, the new scheduler is enabled by default and measures exact memory requirements before loading to determine GPU placement. For those models, the memory usage reported by `ollama ps` matches the corresponding readings in `nvidia-smi`. [Scheduling behavior](sources/ollama-new-model-scheduling.md) and [supported models](sources/ollama-new-model-scheduling.md#supported-models)

### Size memory for parallel requests

`OLLAMA_NUM_PARALLEL` defaults to `1` per model, and the allocated context scales with this setting times the configured context length. If a request needs a model that cannot fit in available memory, new requests queue in order until the server can free enough memory by unloading idle models. [Concurrent requests](sources/ollama-faq.md#how-does-ollama-handle-concurrent-requests)

### Expanded parallel request support

Version 0.40.15 enables concurrent requests for recurrent and vision GGUF models. Version 0.40.17 adds concurrent serving on ARM-based Macs. [GGUF support](sources/2026-11-ollama-ollama-release-notes.md#v04015) · [Mac support](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Configure Flash Attention and K/V cache precision

Flash Attention is automatic when the backend and devices support it, and `OLLAMA_FLASH_ATTENTION=1` or `=0` forces it on or off. With Flash Attention enabled, `OLLAMA_KV_CACHE_TYPE` applies to all models and accepts `f16` (default), `q8_0` (about half the cache memory), or `q4_0` (about a quarter). [Flash Attention controls](sources/ollama-faq.md#how-can-i-enable-flash-attention) · [K/V cache settings](sources/ollama-faq.md#how-can-i-set-the-quantization-type-for-the-kv-cache)

```sh
OLLAMA_FLASH_ATTENTION=1 OLLAMA_KV_CACHE_TYPE=q8_0 ollama serve
```

## Experimental image generation

### Experimental image generation

Experimental image generation is temporarily unavailable in 0.32.6. Use 0.32.5 for workflows that depend on it.

Attribution: `0.32.6`.

### Generate images from the CLI

On macOS releases that include experimental image generation, pass a prompt after the full image model identifier, including the `x/` namespace used by the published models. The CLI saves images in the shell's working directory and shows an inline preview in terminals that support image rendering. [CLI example and model identifiers](sources/ollama-image-generation.md#models)

```sh
ollama run "$IMAGE_MODEL" "A bird on a branch"
```

### Configure image generation interactively

In an interactive image-model session, use `/set width` and `/set height` to set the output dimensions. The step count defaults to the model's recommended value, and the session supports seeds for reproducibility and negative prompts. [Image generation settings](sources/ollama-image-generation.md#configuration)

```text
/set width 1024
/set height 768
```

### Generate images through the native API

On releases that expose experimental image generation, send an installed image model to `POST /api/generate` with optional `width`, `height`, and `steps` fields. In the streamed response, read `completed` and `total` for progress, then base64-decode `image` from the final object with `done: true`. [Image generation parameters](sources/ollama-rest-api.md#parameters) · [Streamed response example](sources/ollama-rest-api.md#image-generation-experimental)

```sh
jq -n --arg model "$IMAGE_MODEL" \
  '{model: $model, prompt: "A bird on a branch", width: 1024, height: 768}' |
  curl -fsS http://localhost:11434/api/generate --json @-
```

## Image input, embeddings, and speech

### WebP image input

Starting in 0.32.14, the server converts WebP images for the `llama-server` backend so clients can submit WebP input directly. [Release notes](sources/_index-releases.md#v03214)

### Multimodal embeddings on llama-server

Version 0.40.4 adds multimodal embedding support through the llama-server backend, including loading multimodal embedding models configured with small context windows. [Backend support](sources/2026-10-ollama-ollama-release-notes.md#v0404)

Attribution: `2026-10-ollama-ollama-release-notes`.

### macOS speech output

Starting in 0.40.11, `ollama run` on macOS can play audio generated from text or from a chat model’s reply. Set `SPEECH_MODEL` to the speech tag in the notes. Applications can stream speech audio through `/v1/audio/speech`. [Speech model and usage](sources/2026-10-ollama-ollama-release-notes.md#speech)

```sh
ollama run "$SPEECH_MODEL" "Your report is ready."
```

Attribution: `2026-10-ollama-ollama-release-notes`.

## Model selection: tools, reasoning, and structured output

### Function calling below one billion parameters

The library offers a 270M model fine-tuned specifically for function calling. A separate tool-capable family lists 350M, 1B, and 3B variants. [270M function-calling model](https://ollama.com/library/functiongemma) · [Tool-capable family](https://ollama.com/library/granite4)

### On-device reasoning with tools

The library lists a 1.2B on-device model with thinking and tool calling. An 8B edge model also supports both capabilities and uses 1B active parameters. [1.2B model](https://ollama.com/library/lfm2.5-thinking) · [8B model](https://ollama.com/library/lfm2.5)

### Structured JSON with tool calling

The library describes two families in 3B, 8B, and 30B sizes that support structured JSON output and tool use. The newer family description also lists thinking. [Earlier family](https://ollama.com/library/granite4.1) · [Newer family](https://ollama.com/library/granite4.2)

### Judge prompts and responses against harm criteria

An 8B safety model evaluates prompts and responses against specified harm criteria. The library lists tool calling and thinking for this model. [8B safety judge](https://ollama.com/library/granite4.1-guardian)

### Chat, thinking, and tools for the newly supported model family

Version 0.32.3 adds chat, thinking, and tool calling for the 2.1 model family named in the release notes. Version 0.32.4 adds support for that family on Mac GPUs via MLX. [Model family](sources/ollama-0.32-release-notes.md#v0323)

Attribution: `0.30-0.32`.

### Run the newly supported 30B mixture-of-experts model

Version 0.32.9 adds support for the architecture used by the 30B mixture-of-experts model with 3B active parameters. Pass the library identifier shown in the release notes to `ollama run`. [Release notes](sources/ollama-0.32.9-releases.md)

## Model selection: documents, vision, translation, and embeddings

### Vision and audio in the same model family

The library lists vision, audio, tool calling, and thinking as family capabilities, with E2B, E4B, 12B, 26B, and 31B size options. Check the individual tag for the input modalities you need. [Multimodal family](https://ollama.com/library/gemma4)

### Document OCR

The library has a vision model for OCR on complex documents and a separate 3B vision model for token-efficient OCR. [Complex-document OCR](https://ollama.com/library/glm-ocr) · [3B OCR model](https://ollama.com/library/deepseek-ocr)

### Extract data from document graphics

A 2B vision model is designed to extract content from tables, charts, infographics, plots, and diagrams. [Visual document model](https://ollama.com/library/granite3.2-vision)

### Dedicated translation across 55 languages

The library lists a dedicated translation family covering 55 languages, with 4B, 12B, and 27B variants and a vision capability badge. [Translation family](https://ollama.com/library/translategemma)

### English and multilingual text embeddings

In this text-embedding family, the 30M model is English-only and the 278M model is multilingual. [Embedding family](https://ollama.com/library/granite-embedding)

### Compact image and video understanding

The library lists a 1B model for image and video understanding. A separate 8B entry describes single-image, multi-image, and high-frame-rate video understanding. [1B vision model](https://ollama.com/library/minicpm-v4.6) · [8B vision model](https://ollama.com/library/minicpm-v4.5)

### Local multimodal models on Linux and Windows

Version 0.40.12 adds a 1.7B text model with 256K context plus vision, audio, and multimodal variants on Apple silicon. Version 0.40.13 extends that family to Linux and Windows, including text-to-speech in the audio and multimodal variants. The audio variant also supports speech recognition and translation in 18 languages. [Model tags and modalities](sources/2026-10-ollama-ollama-release-notes.md#liquid-ai-lfm3) · [Linux and Windows support](sources/2026-10-ollama-ollama-release-notes.md#lfm3-on-linux-and-windows)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Local 26B multimodal model on ARM-based Macs

Version 0.40.17 adds a 26B model with 5.4B active parameters, about 20 GB of memory use on a Mac, and support for text, images, tool calls, and thinking. This release supports the model exclusively on ARM-based Macs. [Model tag and platform support](sources/2026-11-ollama-ollama-release-notes.md#inkling-2-mini)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Model selection: context and instruction handling

### Long context in smaller models

The library lists a tool-capable family with 128K context in both 2B and 8B sizes. A separate extended-context entry advertises over one million tokens for its 8B variant. [128K family](https://ollama.com/library/granite3.3) · [Extended-context 8B model](https://ollama.com/library/llama3-gradient)

### Million-token hosted models

Two cloud entries advertise one-million-token context windows and list both tool calling and thinking. The multimodal entry also lists vision. [Multimodal cloud model](https://ollama.com/library/minimax-m3) · [Cloud reasoning model](https://ollama.com/library/deepseek-v4-flash)

### Platform support for the 262K-context coding model

The 40B coding model with 262K context and multi-turn tool use runs on macOS starting in 0.40.8 and on Linux and Windows starting in 0.40.9. [Model tag and context](sources/2026-10-ollama-ollama-release-notes.md#recursive-flint) · [Linux and Windows support](sources/2026-10-ollama-ollama-release-notes.md#flint-on-linux-and-windows)

Attribution: `2026-10-ollama-ollama-release-notes`.

### YaRN long-context scaling

Version 0.40.15 adds support for models using YaRN long-context scaling in the two families listed in the release notes. [Supported families](sources/2026-11-ollama-ollama-release-notes.md#v04015)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Standard and MLX tags for the 27B model

Version 0.32.12 adds the 27B model in standard and MLX builds. Use the MLX tag on ARM-based Macs and set `MODEL` to the family identifier shown in the release notes. [Model identifier and tags](sources/_index-releases.md#v03212)

```sh
ollama run "${MODEL}:27b"
ollama run "${MODEL}:27b-mlx"
```

### Developer instructions for the 27B model

The 27B model introduced in 0.32.12 supports developer instructions starting in 0.32.13. [Release notes](sources/_index-releases.md#v03213)

### System messages after the first message

The affected model family's renderer accepts system messages later in the conversation starting in 0.32.14. Version 0.32.15 normalizes those messages for the 27B model introduced in 0.32.12. [Renderer change](sources/_index-releases.md#v03214) · [Normalization change](sources/_index-releases.md#v03215)
