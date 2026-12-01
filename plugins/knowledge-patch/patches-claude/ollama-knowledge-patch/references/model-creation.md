# Model creation, import, and quantization

## Deprecation, upgrades, and rollback

### Deprecated typical sampling parameter

Remove `typical_p` when creating new models in 0.34.1 or later. Existing GGUF models retain support, and starting in 0.35.0, requests that send the parameter log a warning and continue. [Model creation](sources/2026-09-ollama-ollama-release-notes.md#v0341) · [Request handling](sources/2026-09-ollama-ollama-release-notes.md#v0350)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Background model upgrades and rollback

In 0.40.2, the first run of a previously downloaded model upgrades it in the background for the llama.cpp backend, retaining its original copy for rollback. Version 0.40.3 pauses background upgrades. [Upgrade and backup cleanup](sources/2026-10-ollama-ollama-release-notes.md#model-upgrades) · [Upgrade pause](sources/2026-10-ollama-ollama-release-notes.md#v0403)

To reclaim disk space, remove the `ggml` backup manifests by digest only for models that also have a `llamacpp` manifest. After removing the backups, re-pull the affected models if downgrading below 0.40. [Cleanup procedure](sources/2026-10-ollama-ollama-release-notes.md#model-upgrades)

```sh
curl -fsS http://localhost:11434/api/tags | jq -r '.models[].name' |
while IFS= read -r model; do
  curl -fsS http://localhost:11434/api/show --json "$(jq -cn --arg model "$model" '{model: $model}')" |
    jq -r 'select(any(.manifests[]?; .runner == "llamacpp")) | .manifests[] | select(.runner == "ggml") | .digest'
done | sort -u |
while IFS= read -r digest; do ollama rm "$digest"; done
```

Attribution: `2026-10-ollama-ollama-release-notes`.

## Safetensors and GGUF imports

### Safetensors creation on MLX and GGUF conversion

In 0.34.1, Safetensors creation with `ollama create` on MLX becomes stable. For GGUF builds, use `llama.cpp` tooling for Safetensors conversion and quantization before importing the GGUF. [Creation changes](sources/2026-09-ollama-ollama-release-notes.md#v0341)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Import fused Safetensors weights

For a supported architecture, import a fine-tuned model directly from Safetensors after merging its fine-tuned weights into the base model. Save this Modelfile beside the merged weights and run `ollama create fused-model` from that directory. [Safetensors import and supported architectures](sources/ollama-import-and-quantization.md#importing-a-model-from-safetensors-weights)

```dockerfile
FROM .
```

### Import a GGUF directory

In a Modelfile, `FROM` can point to a local directory containing GGUF files. Pass that Modelfile to `ollama create` to register the model.

```dockerfile
FROM ./gguf-model/
```

```sh
ollama create -f Modelfile my-model
```

Attribution: `0.30-0.32`.

### Tool calling with imported GGUF models

An imported GGUF model retains tool calling when the model supports it. Check for `tools` in the output of `ollama show` before using the model with an integration that needs tool calls.

```sh
ollama show my-model
ollama launch openclaw --model my-model
```

Attribution: `0.30-0.32`.

## Adapters and local paths

### Safetensors adapter compatibility

Prefer a Safetensors adapter trained without QLoRA because fine-tuning frameworks use different quantization methods. Set `FROM` to the exact base model used for fine-tuning and `ADAPTER` to the directory containing the adapter weights. [Safetensors adapter import](sources/_index-import-and-quantization.md#importing-a-fine-tuned-adapter-from-safetensors-weights)

### GGUF adapters with Safetensors base weights

A GGUF adapter can use a Safetensors weights directory as its base. `FROM` can also name a model or point to a GGUF file, provided it identifies the same base used for fine-tuning. [GGUF adapter import](sources/_index-import-and-quantization.md#importing-a-gguf-based-model-or-adapter)

```dockerfile
FROM ./base-weights
ADAPTER ./fine-tune.gguf
```

### Resolve local paths from the Modelfile

Relative paths for a GGUF file in `FROM` and for adapter weights in `ADAPTER` are resolved from the directory containing the Modelfile. With the file below, `ollama create my-model -f ./build/Modelfile` looks for both GGUF files in `./build/`. [GGUF path](sources/ollama-modelfile-reference.md#build-from-a-gguf-file) and [adapter path](sources/ollama-modelfile-reference.md#adapter)

```dockerfile
FROM ./base.gguf
ADAPTER ./tune.gguf
```

## Quantization formats

### Quantization formats for model creation

The import guide documents `q8_0`, `q4_K_S`, and `q4_K_M` for `ollama create --quantize` when the Modelfile references FP16 or FP32 weights. [Supported quantizations](sources/_index-import-and-quantization.md#supported-quantizations)

```sh
ollama create --quantize q4_K_S my-model
```

### GGUF two-bit format

Version 0.40.6 recognizes `q2_0` as a GGUF tensor type and file type. [GGUF types](sources/2026-10-ollama-ollama-release-notes.md#v0406)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Creation through the API

### Import model files by digest

For a GGUF file or a Safetensors directory, upload each file to the local server with `POST /api/blobs/<digest>` using the raw bytes as the body, then send a filename-to-digest map as `files` in `POST /api/create`. Include the config and tokenizer files for Safetensors and use the same map format in `adapters` for LoRA files. [Create a model](sources/_index-rest-api.md#create-a-model) · [Upload a blob](sources/_index-rest-api.md#push-a-blob)

```sh
checksum=$(sha256sum model.gguf) &&
digest="sha256:${checksum%% *}" &&
curl -fsS --data-binary @model.gguf "http://localhost:11434/api/blobs/$digest" &&
curl -fsS http://localhost:11434/api/create --json @- <<JSON
{"model":"my-gguf-model","files":{"model.gguf":"$digest"},"stream":false}
JSON
```

### Check whether a model file is already uploaded

`HEAD /api/blobs/<digest>` checks the local server and returns `200` for a stored blob or `404` for a missing one. Uploads return `201` when the blob is created and `400` if the bytes fail the SHA-256 digest check. [Check a blob](sources/_index-rest-api.md#check-if-a-blob-exists) · [Upload a blob](sources/_index-rest-api.md#push-a-blob)

### Select a renderer and parser when creating a model

On `POST /api/create`, the optional string fields `renderer` and `parser` select the model's named prompt renderer and response parser. [Create request fields](sources/_index-rest-api.md#parameters-2)

## Modelfile requirements, capabilities, and defaults

### Minimum runtime version

Add `REQUIRES` to a Modelfile to declare the minimum runtime version the model needs. Use a valid release version. [Modelfile reference](sources/_index-modelfile.md#requires)

```dockerfile
REQUIRES 0.14.0
```

### Declare capabilities in Modelfiles

Starting in 0.35.1, use `CAPABILITY` in a Modelfile to declare what a model supports. The declarations survive creation from GGUF or Safetensors, model inheritance, and Modelfile export. [Capability declarations](sources/2026-09-ollama-ollama-release-notes.md#v0351)

Attribution: `2026-09-ollama-ollama-release-notes`.

### GGUF parameter defaults

Starting in 0.33.3, the server honors parameter defaults defined in the GGUF model for parameters left unset. [Release notes](sources/ollama-0.33.3-releases.md#whats-changed)

Attribution: `0.33.0`.

### Repetition penalty defaults to disabled

The documented `repeat_penalty` default is `1.0`, which disables the penalty. Set a higher value to penalize repeated tokens. [Parameter reference](sources/_index-modelfile.md#valid-parameters-and-values)

```dockerfile
PARAMETER repeat_penalty 1.1
```

## Publishing models

### Public key setup for model publishing

Before publishing with `ollama push`, add your local public key in your account’s Keys settings. The settings page shows where to find the public key. [Publishing setup](sources/_index-import-and-quantization.md#sharing-your-model-on-ollamacom)
