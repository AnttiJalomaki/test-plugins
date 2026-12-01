# CLI and integrations

## Installation and onboarding

### Install from the shell on macOS and Windows

Run the installer from a shell on macOS or from PowerShell on Windows. [macOS installation](sources/ollama-readme-and-model-library.md#macos) · [Windows installation](sources/ollama-readme-and-model-library.md#windows)

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

```powershell
irm https://ollama.com/install.ps1 | iex
```

### First-run setup and shared onboarding

Starting in 0.34.2, running `ollama` for the first time offers sign-in or local use. On macOS and Windows, completing setup in the CLI or desktop app completes it for both. [Setup behavior](sources/2026-09-ollama-ollama-release-notes.md#v0342)

Version 0.40.1 removes the account step from first-run CLI setup. [Setup change](sources/2026-10-ollama-ollama-release-notes.md#v0401)

Attribution: `2026-09-ollama-ollama-release-notes`, `2026-10-ollama-ollama-release-notes`.

### Bare invocation and project context

Starting in 0.32.0, running `ollama` with no arguments opens the interactive agent for chat, coding, web search, and delegated work. In 0.32.1 and later, the agent receives your current working directory for project context.

In an interactive terminal, running `ollama` with no arguments opens the welcome launcher starting in 0.40.15. In a non-interactive shell, the same command prints help starting in 0.40.17. [Welcome launcher](sources/2026-11-ollama-ollama-release-notes.md#v04015) · [Non-interactive help](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `0.30-0.32`, `2026-11-ollama-ollama-release-notes`.

## Terminal input

### Accept a file completion

In the terminal UI, press Enter to accept the highlighted `@` file completion.

Attribution: `0.32.6`.

### Cancel multiline input

In 0.40.17 and later, press Ctrl+C or Ctrl+G to leave a multiline `"""` input block and resume entering commands or prompts. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Launch configuration and model selection

### Configure an integration for later use

In version 0.15 and later, `ollama launch` guides model selection and applies the integration settings. Add `--config` to apply the settings and start the tool later. [Launcher setup](sources/ollama-launch.md#one-command-setup) · [Configure only](sources/ollama-launch.md#configure-only)

```sh
ollama launch opencode --config
```

### Select an integration directly

The 0.32.0 launch menu shows only the most popular integrations. Run `ollama launch <integration>` with the integration name to select it directly.

Attribution: `0.30-0.32`.

### Deprecated models in the launcher

Starting in 0.32.0, `ollama launch` prompts before continuing with a deprecated agent model. In 0.32.1, choosing **Pick another model** opens the picker even when the deprecated model was specified with `--model`. [Affected tags](sources/ollama-0.32-release-notes.md#v0320)

Attribution: `0.30-0.32`.

### Usage credits for the launcher

Starting in 0.40.4, usage credits suffice to use `ollama launch`. [Launcher access](sources/2026-10-ollama-ollama-release-notes.md#v0404)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Launcher fallback after npm installation fails

Starting in 0.33.0, the affected launcher automatically falls back to `npx` when its global npm installation fails. The fallback supports Windows command shims. [Affected launcher](sources/ollama-0.33.0-releases.md#other-improvements)

Attribution: `0.33.0`.

### Set context length for coding integrations

Set the context length in the application settings to at least 64,000 tokens for coding integrations. At that setting, the launch guide’s local example requires about 23 GB of VRAM. Its hosted alternative offers the model’s full context length. [Model and hardware examples](sources/ollama-launch.md#get-started) · [Context recommendation](sources/ollama-launch.md#recommended-models-for-coding)

### Force a build from the integration launcher

Version 0.32.3 makes `--force-build` take effect for the agent desktop integration listed in the release notes. [Affected integration](sources/ollama-0.32-release-notes.md#v0323)

Attribution: `0.30-0.32`.

## Coding and assistant integrations

### Route the terminal client to the local server

Set the client's base URL and auth token in the environment, then pass an installed model's name as `--model`. The client can also use cloud model tags via the local server, and the setup guide recommends at least 32K tokens of context. [Terminal setup](sources/ollama-anthropic-api-compatibility.md#get-started)

```sh
export ANTHROPIC_BASE_URL=http://localhost:11434
export ANTHROPIC_AUTH_TOKEN=ollama
claude --model "$model"
```

### Launch Copilot CLI

The launcher supports Copilot CLI as a coding integration. [Supported coding integrations](sources/ollama-readme-and-model-library.md#coding)

### Connect a personal assistant to messaging services

Use `ollama launch openclaw` to set up a personal assistant that can connect to messaging services. [Messaging integration](sources/ollama-readme-and-model-library.md#ai-assistant)

### Additional coding integration targets

Starting in 0.32.11, select either of the two new coding integrations directly from the CLI using its launcher target. [Supported integrations](sources/_index-releases.md#v03211)

```sh
ollama launch dsh
ollama launch muse
```

### Token countdown system message

Version 0.33.0 disables the `tokens left` system message for the affected coding integration. [Affected integration](sources/_index-releases.md#improved-caching)

### Migration from the legacy coding CLI

Starting in 0.40.15, the integration launcher supports the successor to `kimi-cli` and offers to migrate existing `kimi-cli` setups. [Supported client and migration](sources/2026-11-ollama-ollama-release-notes.md#v04015)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Claude context, output, routing, and tools

### Context and compaction for coding integrations

Starting in 0.40.2, `ollama launch claude` uses the selected model’s full context length, and 0.40.7 clamps `CLAUDE_CODE_AUTO_COMPACT_WINDOW` to the client’s supported range. Starting in 0.40.9, the launcher passes cloud models’ context lengths and capabilities to coding integrations. [Full context](sources/2026-10-ollama-ollama-release-notes.md#v0402) · [Compaction range](sources/2026-10-ollama-ollama-release-notes.md#v0407) · [Cloud metadata](sources/2026-10-ollama-ollama-release-notes.md#v0409)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Selected model routing and output limits

Starting in 0.40.14, `ollama launch claude` applies the selected model’s output token limit, allowing cloud models to exceed the client’s previous 128K cap when the model allows it. Starting in 0.40.16, the launcher consistently routes the client to the selected model. [Output limit](sources/2026-11-ollama-ollama-release-notes.md#v04014) · [Model routing](sources/2026-11-ollama-ollama-release-notes.md#v04016)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Deferred MCP tool loading

Starting in 0.40.17, the client started by `ollama launch claude` can defer loading MCP tools until they are needed. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Codex model picker and routing

### Installed models in the coding CLI picker

Starting in 0.40.4, `ollama launch codex` includes locally installed models in its picker. Use `/model` inside the coding CLI to switch models. [Model picker](sources/2026-10-ollama-ollama-release-notes.md#v0404)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Routing check before integration setup

Starting in 0.40.14, `ollama launch codex` checks desktop routing before configuring the integration and reports an error if routing is unavailable. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04014)

Attribution: `2026-11-ollama-ollama-release-notes`.

## OpenCode and Pi configuration

### Launcher support for coding client v2

Starting in 0.40.12, `ollama launch opencode` supports version 2 of the coding client. [Launcher compatibility](sources/2026-10-ollama-ollama-release-notes.md#v04012)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Thinking options from model metadata

Starting in 0.40.17, `ollama launch opencode` configures the client’s thinking options from the selected model’s metadata. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Model selection and prompts in the terminal integration

Starting in 0.40.15, `ollama launch pi` populates the client’s model picker. Version 0.40.17 refreshes the list after sign-in and forwards prompt arguments. [Model picker](sources/2026-11-ollama-ollama-release-notes.md#v04015) · [Sign-in and arguments](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Desktop profiles and gateway

### Renamed desktop integration command

The renamed desktop integration uses `ollama launch chatgpt` in 0.32.0 and later. Add `--restore` to return to your usual profile.

```sh
ollama launch chatgpt
ollama launch chatgpt --restore
```

Attribution: `0.30-0.32`.

### ChatGPT Desktop setup on macOS

Starting in 0.34.0, configure the ChatGPT Desktop model integration from the macOS app. [Desktop setup](sources/2026-09-ollama-ollama-release-notes.md#use-ollama-models-in-chatgpt-desktop)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Restore the desktop profile

Starting in 0.40.17, `ollama launch chatgpt --restore` asks before switching an active profile and preserves existing settings and chat history. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Desktop disconnect recovery

Starting in 0.40.14, the app can retry failed disconnects from the desktop integration. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04014)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Desktop Apps deep link

In 0.34.2 and later on macOS and Windows, open `ollama://apps` to go directly to the desktop app’s Apps page. [Deep link](sources/2026-09-ollama-ollama-release-notes.md#v0342)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Desktop gateway integration

Version 0.33.0 lets the supported desktop client use the server as a third-party gateway. Starting in 0.33.2, in-flight gateway requests continue when the model catalog updates. [Gateway client](sources/ollama-0.33.0-releases.md#claude-desktop) · [Proxy behavior](sources/ollama-0.33.2-releases.md#whats-changed)

Attribution: `0.33.0`.

### Model names in the desktop gateway picker

Starting in 0.40.15, the desktop gateway client’s picker displays model names as registered on the server. [Affected desktop client](sources/2026-11-ollama-ollama-release-notes.md#v04015)

Attribution: `2026-11-ollama-ollama-release-notes`.
