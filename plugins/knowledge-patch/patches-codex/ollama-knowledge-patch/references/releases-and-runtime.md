# Releases and Runtime Operations

Source batches: `0.30-0.32`, `2026-11-ollama-ollama-release-notes`, `launch-and-model-library`, `2026-10-ollama-ollama-release-notes`, `2026-09-ollama-ollama-release-notes`, `0.32.6`, `model-scheduling`, `rest-api-and-faq`, `0.33.0`, `releases`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Release hazards, installation, and rollback

### Withdrawn 0.32.2 release

Version 0.32.2 was withdrawn. Use 0.32.3 or later.

### JetPack 5 support removed

Version 0.40.18 drops JetPack 5 support from the llama.cpp backend. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04018`

### Install from the shell on macOS and Windows

Run the installer from a shell on macOS or from PowerShell on Windows. macOS installation: `sources/ollama-readme-and-model-library.md#macos` · Windows installation: `sources/ollama-readme-and-model-library.md#windows`

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

```powershell
irm https://ollama.com/install.ps1 | iex
```

### Background model upgrades and rollback

In 0.40.2, the first run of a previously downloaded model upgrades it in the background for the llama.cpp backend, retaining its original copy for rollback. Version 0.40.3 pauses background upgrades. Upgrade and backup cleanup: `sources/2026-10-ollama-ollama-release-notes.md#model-upgrades` · Upgrade pause: `sources/2026-10-ollama-ollama-release-notes.md#v0403`

To reclaim disk space, remove the `ggml` backup manifests by digest only for models that also have a `llamacpp` manifest. After removing the backups, re-pull the affected models if downgrading below 0.40. Cleanup procedure: `sources/2026-10-ollama-ollama-release-notes.md#model-upgrades`

```sh
curl -fsS http://localhost:11434/api/tags | jq -r '.models[].name' |
while IFS= read -r model; do
  curl -fsS http://localhost:11434/api/show --json "$(jq -cn --arg model "$model" '{model: $model}')" |
    jq -r 'select(any(.manifests[]?; .runner == "llamacpp")) | .manifests[] | select(.runner == "ggml") | .digest'
done | sort -u |
while IFS= read -r digest; do ollama rm "$digest"; done
```

### Prebuilt dependencies for source builds

Starting in 0.40.17, source builds can use prebuilt MLX-C and XGrammar binaries. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

## CLI entry points and terminal input

### Interactive agent at the bare CLI

In 0.32.0, running `ollama` with no arguments opened the interactive agent for chat, coding, web search, and delegated work. In 0.32.1 and later, the agent receives your current working directory for project context.

In an interactive terminal, running `ollama` with no arguments opens the welcome launcher starting in 0.40.15. In a non-interactive shell, the same command prints help starting in 0.40.17. Welcome launcher: `sources/2026-11-ollama-ollama-release-notes.md#v04015` · Non-interactive help: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### First-run CLI setup

In 0.34.2, running `ollama` for the first time offered sign-in or local use. On macOS and Windows, completing setup in the CLI or desktop app completes it for both. Setup behavior: `sources/2026-09-ollama-ollama-release-notes.md#v0342`

Version 0.40.1 removes the account step from first-run CLI setup. Setup change: `sources/2026-10-ollama-ollama-release-notes.md#v0401`

### Accept a file completion

In the terminal UI, press Enter to accept the highlighted `@` file completion.

### Cancel multiline input

In 0.40.17 and later, press Ctrl+C or Ctrl+G to leave a multiline `"""` input block and resume entering commands or prompts. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

## Memory placement, context, and concurrency

### Model placement and memory reporting

For models implemented in the new engine, the new scheduler is enabled by default and measures exact memory requirements before loading to determine GPU placement. For those models, the memory usage reported by `ollama ps` matches the corresponding readings in `nvidia-smi`. Scheduling behavior: `sources/ollama-new-model-scheduling.md` and supported models: `sources/ollama-new-model-scheduling.md#supported-models`

### Override the context window default

The FAQ lists a 4,096-token default and documents `OLLAMA_CONTEXT_LENGTH` as the server-wide override. In an interactive session, use `/set parameter num_ctx 8192` to change the window for that session. Context window settings: `sources/ollama-faq.md#how-can-i-specify-the-context-window-size`

```sh
OLLAMA_CONTEXT_LENGTH=8192 ollama serve
```

### Size memory for parallel requests

`OLLAMA_NUM_PARALLEL` defaults to `1` per model, and the allocated context scales with this setting times the configured context length. If a request needs a model that cannot fit in available memory, new requests queue in order until the server can free enough memory by unloading idle models. Concurrent requests: `sources/ollama-faq.md#how-does-ollama-handle-concurrent-requests`

Version 0.40.15 enables concurrent requests for recurrent and vision GGUF models. Version 0.40.17 adds concurrent serving on ARM-based Macs. GGUF support: `sources/2026-11-ollama-ollama-release-notes.md#v04015` · Mac support: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Configure Flash Attention and K/V cache precision

Flash Attention is automatic when the backend and devices support it, and `OLLAMA_FLASH_ATTENTION=1` or `=0` forces it on or off. With Flash Attention enabled, `OLLAMA_KV_CACHE_TYPE` applies to all models and accepts `f16` (default), `q8_0` (about half the cache memory), or `q4_0` (about a quarter). Flash Attention controls: `sources/ollama-faq.md#how-can-i-enable-flash-attention` · K/V cache settings: `sources/ollama-faq.md#how-can-i-set-the-quantization-type-for-the-kv-cache`

```sh
OLLAMA_FLASH_ATTENTION=1 OLLAMA_KV_CACHE_TYPE=q8_0 ollama serve
```

### Change context shift without reloading

Starting in 0.40.17, changing the context shift setting takes effect without a model reload. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Runaway repetition threshold

Starting in 0.34.1, the runaway repetition detector requires 100 repeated tokens, reducing false positives on output such as OCR transcriptions. Release notes: `sources/2026-09-ollama-ollama-release-notes.md#v0341`

## GPU backends and platform support

### Vulkan acceleration by default

Version 0.30 enables Vulkan GPU acceleration by default on supported hardware.

### Expanded CUDA hardware support

Version 0.32.3 adds CUDA support on Windows ARM64 and enables B200 accelerators with CUDA 12.

Version 0.40.16 adds CUDA 13.5 support on Windows on ARM. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04016`

### Model loading on integrated GPUs

Version 0.40.17 resolves the Vulkan `Failed to allocate pinned memory` load error on integrated GPUs. It also lets partially offloaded models allocate their KV cache on Windows integrated GPUs. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Automatic MLX selection on ARM-based Macs

In 0.40.0, architectures supported by the MLX runtime use it automatically on ARM-based Macs, so regular model tags work with `ollama pull` and `ollama run` for supported chat models. The release also adds MLX support for the decision and embedding models listed in the notes. MLX defaults and supported models: `sources/2026-09-ollama-ollama-release-notes.md#v0400`

### Automatic multi-token prediction on MLX

On ARM-based Macs, the supported `:12b-mlx` build uses multi-token prediction by default in 0.31 or later and tunes the draft length automatically. If you previously downloaded the model, run `ollama pull <model>:12b-mlx` again with the supported model name to get the updated build. Supported model and tag: `sources/ollama-0.31-multi-token-prediction.md#get-started`

### MLX model load timeout

Starting in 0.32.1, MLX text model loading honors `OLLAMA_LOAD_TIMEOUT`.

### Structured output on MLX

Starting in 0.33.1, MLX-backed models support structured-output requests. Release notes: `sources/ollama-0.33.1-releases.md#whats-changed`

### Image and audio input on MLX

Version 0.33.3 enables image and audio inputs on MLX for the model family listed in the release notes. Supported model: `sources/ollama-0.33.3-releases.md#whats-changed`

### Vision model support on MLX

Version 0.34.3 adds MLX support on ARM-based Macs for the vision family listed in the release notes. Supported vision family: `sources/2026-09-ollama-ollama-release-notes.md#v0343`

### MLX support for an additional model variant

Use 0.33.1 or later to run the variant listed in the release notes on the MLX backend. Supported variant: `sources/_index-releases.md#v0331`

### Speculative decoding draft support

Starting in 0.40.7, llama-server infers the speculative draft model type automatically. Version 0.40.12 adds DFlash2 draft model support to the MLX backend. Draft type inference: `sources/2026-10-ollama-ollama-release-notes.md#v0407` · MLX draft support: `sources/2026-10-ollama-ollama-release-notes.md#v04012`

### Multimodal embeddings on llama-server

Version 0.40.4 adds multimodal embedding support through the llama-server backend, including loading multimodal embedding models configured with small context windows. Backend support: `sources/2026-10-ollama-ollama-release-notes.md#v0404`

### WebP image input

Starting in 0.32.14, the server converts WebP images for the `llama-server` backend so clients can submit WebP input directly. Release notes: `sources/_index-releases.md#v03214`

## Proxy and browser access

### Set the upstream Host header for a loopback server

When forwarding to the loopback-bound server, set the upstream `Host` header to `localhost:11434`. Use `proxy_set_header Host localhost:11434;` in the reverse proxy configuration or set the header when opening a tunnel. Reverse proxy: `sources/ollama-faq.md#how-can-i-use-ollama-with-a-proxy-server` · Tunnel flags: `sources/ollama-faq.md#how-can-i-use-ollama-with-ngrok` · Alternative tunnel flags: `sources/ollama-faq.md#how-can-i-use-ollama-with-cloudflare-tunnel`

```sh
ngrok http 11434 --host-header="localhost:11434"
cloudflared tunnel --url http://localhost:11434 --http-host-header="localhost:11434"
```

### Allow browser extension origins

Add the extension origin to the server's comma-separated `OLLAMA_ORIGINS` setting. The wildcards below allow every extension from the three listed browser schemes. Allowed origins: `sources/ollama-faq.md#how-can-i-allow-additional-web-origins-to-access-ollama`

```sh
OLLAMA_ORIGINS='chrome-extension://*,moz-extension://*,safari-web-extension://*' ollama serve
```
