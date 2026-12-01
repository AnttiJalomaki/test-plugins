# Cloud models and web tools

## Hosted inference and account access

### Run cloud models through the local server

Sign in with `ollama signin` and pull the full published cloud tag before calling the local chat API. Pass that same tag as `model` to `http://localhost:11434/api/chat` or to the Python or JavaScript chat client. Inference runs on the hosted service. Use `ollama signout` to stay signed out. [Cloud model usage](sources/ollama-cloud-models.md#usage-in-ollamas-api) and [sign-in commands](sources/ollama-cloud-models.md#signing-in-and-out)

Set `CLOUD_MODEL` to a published cloud model tag. Some published tags end in `-cloud` within the tag, such as `<model>:<size>-cloud`.

```sh
ollama signin
ollama pull "$CLOUD_MODEL"
```

### Cloud-only models without a default tag

Running `ollama run <name>` offers `<name>:cloud` when the model is cloud-only and publishes no default tag.

Attribution: `0.32.6`.

### Register a Linux service key for hosted access

On a standard Linux service installation, the public key is at `/usr/share/ollama/.ollama/id_ed25519.pub`. Add it to the account's Keys settings to let that server pull private models or run hosted models. [Key usage and registration](sources/ollama-faq.md#where-can-i-find-my-ollama-public-key) · [Public key paths](sources/ollama-faq.md#where-the-ollama-public-key-lives)

### Cancellation of remote generation

Starting in 0.40.7, disconnecting the client also cancels the request on the hosted service when the server routes it to a remote model. [Remote cancellation](sources/2026-10-ollama-ollama-release-notes.md#v0407)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Built-in search and delegated work

### Use built-in search from the terminal client and its subagents

The terminal integration supports subagents with any hosted model. Explicitly ask the model to spawn subagents for work you want delegated. The Messages compatibility layer handles web searches for the main agent and its subagents, and cloud sign-in is sufficient to enable this search. [Subagents and web search](sources/ollama-claude-code-subagents-web-search.md)

```sh
ollama launch claude --model "$CLOUD_MODEL"
```

### Web search limit per response

Starting in 0.35.1, models using web search can perform up to ten searches per response, up from three. [Release notes](sources/2026-09-ollama-ollama-release-notes.md#v0351)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Compressed cloud search results in chat

Starting in 0.40.14, `/api/chat` decodes compressed responses from cloud web search. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04014)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Search, fetch, and tool loops

### Call the hosted web search API

Create an account API key and export it as `OLLAMA_API_KEY`. Search takes a `query` and returns a `results` array with `title`, `url`, and `content` in each entry. With Python or JavaScript client version 0.6.0 or later, use `ollama.web_search(query)` or `client.webSearch({ query })`, respectively. [Web search setup](sources/ollama-web-search.md#get-started)

```sh
curl https://ollama.com/api/web_search   -H "Authorization: Bearer $OLLAMA_API_KEY"   -H 'Content-Type: application/json'   -d '{"query":"PostgreSQL 18 release notes"}'
```

### Fetch page content by URL

The hosted fetch endpoint takes a `url` and returns one page as an object with `title`, `content`, and `links`. Use the same bearer authentication as search. The SDK calls are `ollama.web_fetch(url)` in Python and `client.webFetch({ url })` in JavaScript. [Fetch examples](sources/ollama-web-search.md#fetching-page-results)

```sh
curl https://ollama.com/api/web_fetch   -H "Authorization: Bearer $OLLAMA_API_KEY"   -H 'Content-Type: application/json'   -d '{"url":"https://www.postgresql.org/docs/18/release-18.html"}'
```

### Pass search and fetch helpers directly to chat

In Python, pass the imported callables as `tools=[web_search, web_fetch]` to `chat()`, including with a local tool-capable model. Append the assistant message to history, dispatch its tool calls, then send each result as a message with `role="tool"`, `tool_name` set to the called function name, and a string in `content`. Allow roughly 32,000 context tokens when possible because search and fetch can return thousands of tokens. [Search agent example](sources/ollama-web-search.md#building-a-search-agent)

### Expose search and fetch through MCP

Run the Python server script `web-search-mcp.py` over stdio with `uv run` and set `OLLAMA_API_KEY` in the server's environment. In the JSON settings shown in the source, configure an `mcpServers` entry with `"type": "stdio"` and the same command, arguments, and environment as the TOML example. [MCP configuration](sources/ollama-web-search.md#mcp-server-model-context-protocol-server)

```toml
[mcp_servers.web_search]
command = "uv"
args = ["run", "/path/to/web-search-mcp.py"]
env = { OLLAMA_API_KEY = "your_api_key_here" }
```

## Disable cloud features

### Disable cloud models and web search

Set `disable_ollama_cloud` in `~/.ollama/server.json` or set `OLLAMA_NO_CLOUD=1` in the server environment. Restart the server and look for `cloud disabled: true` in the logs. [Local-only mode](sources/ollama-faq.md#how-do-i-disable-ollamas-cloud-features)

```json
{
  "disable_ollama_cloud": true
}
```
