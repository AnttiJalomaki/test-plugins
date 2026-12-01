# Models, Imports, and Modelfiles

Source batches: `2026-09-ollama-ollama-release-notes`, `modelfile`, `0.33.0`, `0.30-0.32`, `modelfile-import-and-quantization`, `import-and-quantization`, `2026-10-ollama-ollama-release-notes`, `releases`, `model-library`, `0.32.9`, `2026-11-ollama-ollama-release-notes`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Creation changes and Modelfile declarations

### Deprecated typical sampling parameter

Remove `typical_p` when creating new models in 0.34.1 or later. Existing GGUF models retain support, and starting in 0.35.0, requests that send the parameter log a warning and continue. Model creation: `sources/2026-09-ollama-ollama-release-notes.md#v0341` · Request handling: `sources/2026-09-ollama-ollama-release-notes.md#v0350`

### Safetensors creation on MLX and GGUF conversion

In 0.34.1, Safetensors creation with `ollama create` on MLX becomes stable. For GGUF builds, use `llama.cpp` tooling for Safetensors conversion and quantization before importing the GGUF. Creation changes: `sources/2026-09-ollama-ollama-release-notes.md#v0341`

### Minimum runtime version

Add `REQUIRES` to a Modelfile to declare the minimum runtime version the model needs. Use a valid release version. Modelfile reference: `sources/_index-modelfile.md#requires`

```dockerfile
REQUIRES 0.14.0
```

### Declare capabilities in Modelfiles

Starting in 0.35.1, use `CAPABILITY` in a Modelfile to declare what a model supports. The declarations survive creation from GGUF or Safetensors, model inheritance, and Modelfile export. Capability declarations: `sources/2026-09-ollama-ollama-release-notes.md#v0351`

### GGUF parameter defaults

Starting in 0.33.3, the server honors parameter defaults defined in the GGUF model for parameters left unset. Release notes: `sources/ollama-0.33.3-releases.md#whats-changed`

### Repetition penalty defaults to disabled

The documented `repeat_penalty` default is `1.0`, which disables the penalty. Set a higher value to penalize repeated tokens. Parameter reference: `sources/_index-modelfile.md#valid-parameters-and-values`

```dockerfile
PARAMETER repeat_penalty 1.1
```

### Speculative draft token limit

`draft_num_predict` caps the number of speculative draft tokens per step, and `0` disables drafting. Separate draft models default to `4`, and embedded multi-token prediction (MTP) tensors require an explicit value. Parameter reference: `sources/_index-modelfile.md#valid-parameters-and-values`

```dockerfile
PARAMETER draft_num_predict 4
```

## Importing, adapting, quantizing, and publishing

### Import a GGUF directory

In a Modelfile, `FROM` can point to a local directory containing GGUF files. Pass that Modelfile to `ollama create` to register the model.

```dockerfile
FROM ./gguf-model/
```

```sh
ollama create -f Modelfile my-model
```

### Tool calling with imported GGUF models

An imported GGUF model retains tool calling when the model supports it. Check for `tools` in the output of `ollama show` before using the model with an integration that needs tool calls.

```sh
ollama show my-model
ollama launch openclaw --model my-model
```

### Import fused Safetensors weights

For a supported architecture, import a fine-tuned model directly from Safetensors after merging its fine-tuned weights into the base model. Save this Modelfile beside the merged weights and run `ollama create fused-model` from that directory. Safetensors import and supported architectures: `sources/ollama-import-and-quantization.md#importing-a-model-from-safetensors-weights`

```dockerfile
FROM .
```

### Resolve local paths from the Modelfile

Relative paths for a GGUF file in `FROM` and for adapter weights in `ADAPTER` are resolved from the directory containing the Modelfile. With the file below, `ollama create my-model -f ./build/Modelfile` looks for both GGUF files in `./build/`. GGUF path: `sources/ollama-modelfile-reference.md#build-from-a-gguf-file` and adapter path: `sources/ollama-modelfile-reference.md#adapter`

```dockerfile
FROM ./base.gguf
ADAPTER ./tune.gguf
```

### Safetensors adapter compatibility

Prefer a Safetensors adapter trained without QLoRA because fine-tuning frameworks use different quantization methods. Set `FROM` to the exact base model used for fine-tuning and `ADAPTER` to the directory containing the adapter weights. Safetensors adapter import: `sources/_index-import-and-quantization.md#importing-a-fine-tuned-adapter-from-safetensors-weights`

### GGUF adapters with Safetensors base weights

A GGUF adapter can use a Safetensors weights directory as its base. `FROM` can also name a model or point to a GGUF file, provided it identifies the same base used for fine-tuning. GGUF adapter import: `sources/_index-import-and-quantization.md#importing-a-gguf-based-model-or-adapter`

```dockerfile
FROM ./base-weights
ADAPTER ./fine-tune.gguf
```

### Quantization formats for model creation

The import guide documents `q8_0`, `q4_K_S`, and `q4_K_M` for `ollama create --quantize` when the Modelfile references FP16 or FP32 weights. Supported quantizations: `sources/_index-import-and-quantization.md#supported-quantizations`

```sh
ollama create --quantize q4_K_S my-model
```

### GGUF two-bit format

Version 0.40.6 recognizes `q2_0` as a GGUF tensor type and file type. GGUF types: `sources/2026-10-ollama-ollama-release-notes.md#v0406`

### Public key setup for model publishing

Before publishing with `ollama push`, add your local public key in your account’s Keys settings. The settings page shows where to find the public key. Publishing setup: `sources/_index-import-and-quantization.md#sharing-your-model-on-ollamacom`

## Inspecting capabilities, thinking, and templates

### Discover a model’s thinking controls

Starting in 0.34.3, `ollama show` reports the model’s thinking levels and default, and `/api/show` returns them as `thinking.values` and `thinking.default`. Set `MODEL` to the model you want to inspect. CLI and API examples: `sources/2026-09-ollama-ollama-release-notes.md#v0343`

```sh
ollama show "$MODEL"
curl -fsS http://localhost:11434/api/show --json "{\"model\":\"$MODEL\"}"
```

### Inspect renderer, parser, and chat template source

Starting in 0.40.7, `ollama show` reports a model’s renderer, parser, and chat template provenance. Read the same values from `renderer`, `parser`, and `template_source` in the `POST /api/show` response. Model metadata: `sources/2026-10-ollama-ollama-release-notes.md#v0407`

### Decision model capability reporting

Starting in 0.35.1, `ollama show` and the model list report `decision` as the sole capability for decision models. Clients can use this to route them to decision requests. Capability reporting: `sources/2026-09-ollama-ollama-release-notes.md#v0351`

### Standard and MLX tags for the 27B model

Version 0.32.12 adds the 27B model in standard and MLX builds. Use the MLX tag on ARM-based Macs and set `MODEL` to the family identifier shown in the release notes. Model identifier and tags: `sources/_index-releases.md#v03212`

```sh
ollama run "${MODEL}:27b"
ollama run "${MODEL}:27b-mlx"
```

The 27B model introduced in 0.32.12 supports developer instructions starting in 0.32.13. Release notes: `sources/_index-releases.md#v03213`

### System messages after the first message

The affected model family's renderer accepts system messages later in the conversation starting in 0.32.14. Version 0.32.15 normalizes those messages for the 27B model introduced in 0.32.12. Renderer change: `sources/_index-releases.md#v03214` · Normalization change: `sources/_index-releases.md#v03215`

## Model selection for tools, reasoning, and long context

### Function calling below one billion parameters

The library offers a 270M model fine-tuned specifically for function calling. A separate tool-capable family lists 350M, 1B, and 3B variants. [270M function-calling model](https://ollama.com/library/functiongemma) · [Tool-capable family](https://ollama.com/library/granite4)

### On-device reasoning with tools

The library lists a 1.2B on-device model with thinking and tool calling. An 8B edge model also supports both capabilities and uses 1B active parameters. [1.2B model](https://ollama.com/library/lfm2.5-thinking) · [8B model](https://ollama.com/library/lfm2.5)

### Run the newly supported 30B mixture-of-experts model

Version 0.32.9 adds support for the architecture used by the 30B mixture-of-experts model with 3B active parameters. Pass the library identifier shown in the release notes to `ollama run`. Release notes: `sources/ollama-0.32.9-releases.md`

### Chat, thinking, and tools for the newly supported model family

Version 0.32.3 adds chat, thinking, and tool calling for the 2.1 model family named in the release notes. Version 0.32.4 adds support for that family on Mac GPUs via MLX. Model family: `sources/ollama-0.32-release-notes.md#v0323`

### Long context in smaller models

The library lists a tool-capable family with 128K context in both 2B and 8B sizes. A separate extended-context entry advertises over one million tokens for its 8B variant. [128K family](https://ollama.com/library/granite3.3) · [Extended-context 8B model](https://ollama.com/library/llama3-gradient)

### Million-token hosted models

Two cloud entries advertise one-million-token context windows and list both tool calling and thinking. The multimodal entry also lists vision. [Multimodal cloud model](https://ollama.com/library/minimax-m3) · [Cloud reasoning model](https://ollama.com/library/deepseek-v4-flash)

### Structured JSON with tool calling

The library describes two families in 3B, 8B, and 30B sizes that support structured JSON output and tool use. The newer family description also lists thinking. [Earlier family](https://ollama.com/library/granite4.1) · [Newer family](https://ollama.com/library/granite4.2)

### Judge prompts and responses against harm criteria

An 8B safety model evaluates prompts and responses against specified harm criteria. The library lists tool calling and thinking for this model. [8B safety judge](https://ollama.com/library/granite4.1-guardian)

### Platform support for the 262K-context coding model

The 40B coding model with 262K context and multi-turn tool use runs on macOS starting in 0.40.8 and on Linux and Windows starting in 0.40.9. Model tag and context: `sources/2026-10-ollama-ollama-release-notes.md#recursive-flint` · Linux and Windows support: `sources/2026-10-ollama-ollama-release-notes.md#flint-on-linux-and-windows`

### YaRN long-context scaling

Version 0.40.15 adds support for models using YaRN long-context scaling in the two families listed in the release notes. Supported families: `sources/2026-11-ollama-ollama-release-notes.md#v04015`

## Model selection for documents, vision, audio, and embeddings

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

Version 0.40.12 adds a 1.7B text model with 256K context plus vision, audio, and multimodal variants on Apple silicon. Version 0.40.13 extends that family to Linux and Windows, including text-to-speech in the audio and multimodal variants. The audio variant also supports speech recognition and translation in 18 languages. Model tags and modalities: `sources/2026-10-ollama-ollama-release-notes.md#liquid-ai-lfm3` · Linux and Windows support: `sources/2026-10-ollama-ollama-release-notes.md#lfm3-on-linux-and-windows`

### Local 26B multimodal model on ARM-based Macs

Version 0.40.17 adds a 26B model with 5.4B active parameters, about 20 GB of memory use on a Mac, and support for text, images, tool calls, and thinking. This release supports the model exclusively on ARM-based Macs. Model tag and platform support: `sources/2026-11-ollama-ollama-release-notes.md#inkling-2-mini`

## Decision model variants and platforms

### Decision model behavior on MLX

Version 0.40.4 adds MLX support on Apple silicon for the decision model family listed in the notes. For the other affected model listed there, the MLX runner now clips overlong decision states. Affected decision models: `sources/2026-10-ollama-ollama-release-notes.md#v0404`

### Audio input for decision models

Version 0.40.12 adds 2B decision models on Apple silicon with text and image input. Select the audio-capable variant to evaluate audio as well. Decision variants and platform support: `sources/2026-10-ollama-ollama-release-notes.md#d1-decision-models`

### Text and image decision models on ARM-based Macs

Version 0.40.15 adds a decision model family with 9B, 35B, and 27B vision variants on ARM-based Macs. All accept text, and the 35B and 27B variants also accept images. Model tags and modalities: `sources/2026-11-ollama-ollama-release-notes.md#autotrust-decision-models`
