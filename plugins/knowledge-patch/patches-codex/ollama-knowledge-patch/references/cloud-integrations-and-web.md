# Cloud, Integrations, and Web Tools

Source batches: `launch-and-model-library`, `0.30-0.32`, `0.33.0`, `2026-10-ollama-ollama-release-notes`, `releases`, `2026-11-ollama-ollama-release-notes`, `2026-09-ollama-ollama-release-notes`, `api-compatibility`, `cloud-agents-and-web-search`, `0.32.6`, `rest-api-and-faq`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Integration setup and model selection

### Configure an integration for later use

In version 0.15 and later, `ollama launch` guides model selection and applies the integration settings. Add `--config` to apply the settings and start the tool later. Launcher setup: `sources/ollama-launch.md#one-command-setup` · Configure only: `sources/ollama-launch.md#configure-only`

```sh
ollama launch opencode --config
```

### Select an integration directly

The 0.32.0 launch menu shows only the most popular integrations. Run `ollama launch <integration>` with the integration name to select it directly.

### Deprecated models in the launcher

Starting in 0.32.0, `ollama launch` prompts before continuing with a deprecated agent model. In 0.32.1, choosing **Pick another model** opens the picker even when the deprecated model was specified with `--model`. Affected tags: `sources/ollama-0.32-release-notes.md#v0320`

### Launcher fallback after npm installation fails

Starting in 0.33.0, the affected launcher automatically falls back to `npx` when its global npm installation fails. The fallback supports Windows command shims. Affected launcher: `sources/ollama-0.33.0-releases.md#other-improvements`

### Usage credits for the launcher

Starting in 0.40.4, usage credits suffice to use `ollama launch`. Launcher access: `sources/2026-10-ollama-ollama-release-notes.md#v0404`

### Launch Copilot CLI

The launcher supports Copilot CLI as a coding integration. Supported coding integrations: `sources/ollama-readme-and-model-library.md#coding`

### Additional coding integration targets

Starting in 0.32.11, select either of the two new coding integrations directly from the CLI using its launcher target. Supported integrations: `sources/_index-releases.md#v03211`

```sh
ollama launch dsh
ollama launch muse
```

### Connect a personal assistant to messaging services

Use `ollama launch openclaw` to set up a personal assistant that can connect to messaging services. Messaging integration: `sources/ollama-readme-and-model-library.md#ai-assistant`

### Force a build from the integration launcher

Version 0.32.3 makes `--force-build` take effect for the agent desktop integration listed in the release notes. Affected integration: `sources/ollama-0.32-release-notes.md#v0323`

### Installed models in the coding CLI picker

Starting in 0.40.4, `ollama launch codex` includes locally installed models in its picker. Use `/model` inside the coding CLI to switch models. Model picker: `sources/2026-10-ollama-ollama-release-notes.md#v0404`

Starting in 0.40.14, `ollama launch codex` checks desktop routing before configuring the integration and reports an error if routing is unavailable. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04014`

### Launcher support for coding client v2

Starting in 0.40.12, `ollama launch opencode` supports version 2 of the coding client. Launcher compatibility: `sources/2026-10-ollama-ollama-release-notes.md#v04012`

Starting in 0.40.17, `ollama launch opencode` configures the client’s thinking options from the selected model’s metadata. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Migration from the legacy coding CLI

Starting in 0.40.15, the integration launcher supports the successor to `kimi-cli` and offers to migrate existing `kimi-cli` setups. Supported client and migration: `sources/2026-11-ollama-ollama-release-notes.md#v04015`

### Model selection and prompts in the terminal integration

Starting in 0.40.15, `ollama launch pi` populates the client’s model picker. Version 0.40.17 refreshes the list after sign-in and forwards prompt arguments. Model picker: `sources/2026-11-ollama-ollama-release-notes.md#v04015` · Sign-in and arguments: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

## Desktop integrations and profile management

### Renamed desktop integration command

The renamed desktop integration uses `ollama launch chatgpt` in 0.32.0 and later. Add `--restore` to return to your usual profile.

```sh
ollama launch chatgpt
ollama launch chatgpt --restore
```

Starting in 0.40.17, `ollama launch chatgpt --restore` asks before switching an active profile and preserves existing settings and chat history. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### ChatGPT Desktop setup on macOS

Starting in 0.34.0, configure the ChatGPT Desktop model integration from the macOS app. Desktop setup: `sources/2026-09-ollama-ollama-release-notes.md#use-ollama-models-in-chatgpt-desktop`

### Desktop gateway integration

Version 0.33.0 lets the supported desktop client use the server as a third-party gateway. Starting in 0.33.2, in-flight gateway requests continue when the model catalog updates. Gateway client: `sources/ollama-0.33.0-releases.md#claude-desktop` · Proxy behavior: `sources/ollama-0.33.2-releases.md#whats-changed`

Starting in 0.40.15, the desktop gateway client’s picker displays model names as registered on the server. Affected desktop client: `sources/2026-11-ollama-ollama-release-notes.md#v04015`

### Desktop Apps deep link

In 0.34.2 and later on macOS and Windows, open `ollama://apps` to go directly to the desktop app’s Apps page. Deep link: `sources/2026-09-ollama-ollama-release-notes.md#v0342`

### Desktop disconnect recovery

Starting in 0.40.14, the app can retry failed disconnects from the desktop integration. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04014`

## Coding context, routing, and tools

### Route the terminal client to the local server

Set the client's base URL and auth token in the environment, then pass an installed model's name as `--model`. The client can also use cloud model tags via the local server, and the setup guide recommends at least 32K tokens of context. Terminal setup: `sources/ollama-anthropic-api-compatibility.md#get-started`

```sh
export ANTHROPIC_BASE_URL=http://localhost:11434
export ANTHROPIC_AUTH_TOKEN=ollama
claude --model "$model"
```

### Set context length for coding integrations

Set the context length in the application settings to at least 64,000 tokens for coding integrations. At that setting, the launch guide’s local example requires about 23 GB of VRAM. Its hosted alternative offers the model’s full context length. Model and hardware examples: `sources/ollama-launch.md#get-started` · Context recommendation: `sources/ollama-launch.md#recommended-models-for-coding`

### Context and compaction for coding integrations

Starting in 0.40.2, `ollama launch claude` uses the selected model’s full context length, and 0.40.7 clamps `CLAUDE_CODE_AUTO_COMPACT_WINDOW` to the client’s supported range. Starting in 0.40.9, the launcher passes cloud models’ context lengths and capabilities to coding integrations. Full context: `sources/2026-10-ollama-ollama-release-notes.md#v0402` · Compaction range: `sources/2026-10-ollama-ollama-release-notes.md#v0407` · Cloud metadata: `sources/2026-10-ollama-ollama-release-notes.md#v0409`

Starting in 0.40.14, `ollama launch claude` applies the selected model’s output token limit, allowing cloud models to exceed the client’s previous 128K cap when the model allows it. Starting in 0.40.16, the launcher consistently routes the client to the selected model. Output limit: `sources/2026-11-ollama-ollama-release-notes.md#v04014` · Model routing: `sources/2026-11-ollama-ollama-release-notes.md#v04016`

### Deferred MCP tool loading

Starting in 0.40.17, the client started by `ollama launch claude` can defer loading MCP tools until they are needed. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Token countdown system message

Version 0.33.0 disables the `tokens left` system message for the affected coding integration. Affected integration: `sources/_index-releases.md#improved-caching`

## Hosted models and account access

### Run cloud models through the local server

Sign in with `ollama signin` and pull the full published cloud tag before calling the local chat API. Pass that same tag as `model` to `http://localhost:11434/api/chat` or to the Python or JavaScript chat client. Inference runs on the hosted service. Use `ollama signout` to stay signed out. Cloud model usage: `sources/ollama-cloud-models.md#usage-in-ollamas-api` and sign-in commands: `sources/ollama-cloud-models.md#signing-in-and-out`

Set `CLOUD_MODEL` to a published cloud model tag. Some published tags end in `-cloud` within the tag, such as `<model>:<size>-cloud`.

```sh
ollama signin
ollama pull "$CLOUD_MODEL"
```

### Cloud-only models without a default tag

Running `ollama run <name>` offers `<name>:cloud` when the model is cloud-only and publishes no default tag.

### Register a Linux service key for hosted access

On a standard Linux service installation, the public key is at `/usr/share/ollama/.ollama/id_ed25519.pub`. Add it to the account's Keys settings to let that server pull private models or run hosted models. Key usage and registration: `sources/ollama-faq.md#where-can-i-find-my-ollama-public-key` · Public key paths: `sources/ollama-faq.md#where-the-ollama-public-key-lives`

### Disable cloud models and web search

Set `disable_ollama_cloud` in `~/.ollama/server.json` or set `OLLAMA_NO_CLOUD=1` in the server environment. Restart the server and look for `cloud disabled: true` in the logs. Local-only mode: `sources/ollama-faq.md#how-do-i-disable-ollamas-cloud-features`

```json
{
  "disable_ollama_cloud": true
}
```

## Search, fetch, and delegated work

### Use built-in search from the terminal client and its subagents

The terminal integration supports subagents with any hosted model. Explicitly ask the model to spawn subagents for work you want delegated. The Messages compatibility layer handles web searches for the main agent and its subagents, and cloud sign-in is sufficient to enable this search. Subagents and web search: `sources/ollama-claude-code-subagents-web-search.md`

```sh
ollama launch claude --model "$CLOUD_MODEL"
```

### Call the hosted web search API

Create an account API key and export it as `OLLAMA_API_KEY`. Search takes a `query` and returns a `results` array with `title`, `url`, and `content` in each entry. With Python or JavaScript client version 0.6.0 or later, use `ollama.web_search(query)` or `client.webSearch({ query })`, respectively. Web search setup: `sources/ollama-web-search.md#get-started`

```sh
curl https://ollama.com/api/web_search   -H "Authorization: Bearer $OLLAMA_API_KEY"   -H 'Content-Type: application/json'   -d '{"query":"PostgreSQL 18 release notes"}'
```

### Fetch page content by URL

The hosted fetch endpoint takes a `url` and returns one page as an object with `title`, `content`, and `links`. Use the same bearer authentication as search. The SDK calls are `ollama.web_fetch(url)` in Python and `client.webFetch({ url })` in JavaScript. Fetch examples: `sources/ollama-web-search.md#fetching-page-results`

```sh
curl https://ollama.com/api/web_fetch   -H "Authorization: Bearer $OLLAMA_API_KEY"   -H 'Content-Type: application/json'   -d '{"url":"https://www.postgresql.org/docs/18/release-18.html"}'
```

### Pass search and fetch helpers directly to chat

In Python, pass the imported callables as `tools=[web_search, web_fetch]` to `chat()`, including with a local tool-capable model. Append the assistant message to history, dispatch its tool calls, then send each result as a message with `role="tool"`, `tool_name` set to the called function name, and a string in `content`. Allow roughly 32,000 context tokens when possible because search and fetch can return thousands of tokens. Search agent example: `sources/ollama-web-search.md#building-a-search-agent`

### Expose search and fetch through MCP

Run the Python server script `web-search-mcp.py` over stdio with `uv run` and set `OLLAMA_API_KEY` in the server's environment. In the JSON settings shown in the source, configure an `mcpServers` entry with `"type": "stdio"` and the same command, arguments, and environment as the TOML example. MCP configuration: `sources/ollama-web-search.md#mcp-server-model-context-protocol-server`

```toml
[mcp_servers.web_search]
command = "uv"
args = ["run", "/path/to/web-search-mcp.py"]
env = { OLLAMA_API_KEY = "your_api_key_here" }
```

### Web search limit per response

Starting in 0.35.1, models using web search can perform up to ten searches per response, up from three. Release notes: `sources/2026-09-ollama-ollama-release-notes.md#v0351`

### Compressed cloud search results in chat

Starting in 0.40.14, `/api/chat` decodes compressed responses from cloud web search. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04014`
