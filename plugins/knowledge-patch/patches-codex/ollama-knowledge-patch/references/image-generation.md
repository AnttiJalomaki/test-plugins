# Image Generation and MLX

Source batches: `0.32.6`, `image-generation-and-mlx`, `api-compatibility`, `rest-api-and-faq`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Experimental availability and CLI configuration

### Experimental image generation

Experimental image generation is temporarily unavailable in 0.32.6. Use 0.32.5 for workflows that depend on it.

### Generate images from the CLI

On macOS releases that include experimental image generation, pass a prompt after the full image model identifier, including the `x/` namespace used by the published models. The CLI saves images in the shell's working directory and shows an inline preview in terminals that support image rendering. CLI example and model identifiers: `sources/ollama-image-generation.md#models`

```sh
ollama run "$IMAGE_MODEL" "A bird on a branch"
```

### Configure image generation interactively

In an interactive image-model session, use `/set width` and `/set height` to set the output dimensions. The step count defaults to the model's recommended value, and the session supports seeds for reproducibility and negative prompts. Image generation settings: `sources/ollama-image-generation.md#configuration`

```text
/set width 1024
/set height 768
```

## Image generation API requests and decoding

### Decode experimental image-generation responses

On releases that expose `/v1/images/generations`, use a `size` string such as `"1024x1024"` and set `response_format` to `"b64_json"`, the only supported format. Decode the image from `data[0].b64_json` and omit `n`, `quality`, and `style`. Image generation request fields: `sources/ollama-openai-compatibility.md#v1imagesgenerations-experimental`

```json
{
  "model": "local-image-model",
  "prompt": "A bird on a branch",
  "size": "1024x1024",
  "response_format": "b64_json"
}
```

### Generate images through the native API

On releases that expose experimental image generation, send an installed image model to `POST /api/generate` with optional `width`, `height`, and `steps` fields. In the streamed response, read `completed` and `total` for progress, then base64-decode `image` from the final object with `done: true`. Image generation parameters: `sources/ollama-rest-api.md#parameters` · Streamed response example: `sources/ollama-rest-api.md#image-generation-experimental`

```sh
jq -n --arg model "$IMAGE_MODEL" \
  '{model: $model, prompt: "A bird on a branch", width: 1024, height: 768}' |
  curl -fsS http://localhost:11434/api/generate --json @-
```

## MLX preview and optimized weights

### Run the original MLX preview

The MLX preview in 0.19 requires an ARM-based Mac with more than 32 GB of unified memory for the `:35b-a3b-coding-nvfp4` build. Pass the full identifier to `ollama run` or select it with `--model` when launching an integration. Preview setup and model identifier: `sources/ollama-mlx-preview.md#get-started`

### Import NVFP4 weights with MLX

The MLX engine on ARM-based Macs can import and run compatible model-optimized NVFP4 weights prepared for datacenter deployment. NVFP4 support: `sources/ollama-mlx-performance.md#higher-quality-responses-with-nvfp4`
