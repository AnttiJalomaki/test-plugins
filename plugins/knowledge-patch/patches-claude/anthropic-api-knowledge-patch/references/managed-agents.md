# Managed Agents

## Agent and session configuration

### Repository-managed resources

Attribution: `platform-release-notes`.

With `ant` 1.30.0 or later, describe agents, environments, skills, memory stores, and deployments in files, run `ant apply`, and approve the printed plan. Commit the generated `claude-lock.json` so later runs, including CI, update the same resources.

### Model effort, inference geography, and session overrides

Attribution: `platform-release-notes`, `2026-08-01-2026-08-19`.

Set `effort` inside the agent's `model` object at creation.

Set `inference_geo` inside the `model` object when creating an agent, or override the agent's geography for a single session.

Pass `agent` with `type: "agent_with_overrides"` at session creation to replace the model, system prompt, tools, MCP servers, or skills for that session. Active sessions also support updates to their tool and MCP server configurations.

### Agent update concurrency

Attribution: `platform-release-notes`.

Include `version` in an agent update for optimistic concurrency and handle HTTP 409 when it differs from the current version. Omit the field for an unconditional update.

### Session creation and seed events

Attribution: `platform-release-notes`.

Pass up to 50 `user.message` and `user.define_outcome` events in `initial_events` on `POST /v1/sessions`. A nonempty array starts the agent loop in the creation call.

### Session spend caps

Attribution: `2026-08-01-2026-08-19`.

Set a budget on a session or on a deployment to cap each session's spend at public list rates. At the cap, the session pauses with `budget_reached` before starting another model request, and changing or removing the budget resumes it.

### Advisors and dynamic background workflows

Attribution: `2026-08-01-2026-08-19`, `2026-10-anthropic-api-release-notes`.

Add an entry with `"type": "advisor"` to the agent's `multiagent` roster and specify a model at least as capable as the agent's own. The primary thread can consult that model mid-turn.

With the `managed-agents-2026-04-01` beta header, enable agent-authored workflows that run in the background. Set `multiagent` on the agent and follow `workflow_run.*` events on the session's event stream.

```json
{"multiagent": {"type": "multiagent_20261001", "workflows": {"type": "enabled"}}}
```

### Skills from mounted repositories

Attribution: `2026-08-01-2026-08-19`.

Put skills in `.claude/skills` at the root of a GitHub repository mounted by a session. The session discovers those skills at startup and makes them available to the agent for that session.

### Fast-mode agent and fallback updates

Attribution: `2026-11-anthropic-api-release-notes`.

To keep an agent on `claude-opus-4-8`, send a replacement `model` object that omits `speed` and repeats the settings you want to keep, then use the newly created agent version. Review the fallback entry's `speed` if fast-mode requests can still fall back to Opus 4.8. [Fast-mode fallback settings](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#falling-back-from-fast-mode)

## Tools, networking, and credentials

### Managed web tool configuration

Attribution: `platform-release-notes`.

Set `allowed_domains` or `blocked_domains` on the named tool entry in the `agent_toolset_20260401` `configs` array. The optional `type` identifies the per-tool configuration type, with `max_content_tokens` for `web_fetch` and `user_location` for `web_search`.

```json
{"name": "web_search", "allowed_domains": ["example.org"]}
```

### Limited cloud networking and domain validation

Attribution: `2026-10-anthropic-api-release-notes`.

In Managed Agents cloud environments with `limited` networking, `web_fetch` returns `url_not_allowed` and `web_search` drops results for hosts outside `allowed_hosts`. Both tools require an `allowed_hosts` match even when `allow_package_managers` or `allow_mcp_servers` is enabled.

Under `limited` networking, creating or updating a session returns HTTP 400 if an enabled web tool's `allowed_domains` includes a host outside `allowed_hosts`. An entry of `example.com` matches only that exact host, so list `docs.example.com` explicitly or use a `*.` wildcard entry to cover subdomains.

### Prior URL context for managed fetch

Attribution: `2026-10-anthropic-api-release-notes`.

`web_fetch` returns `url_not_in_prior_context` unless the URL already appeared in eligible session context, such as a user message, search result, or earlier fetched page. To fetch a URL found in an attachment, system prompt, agent output, or sandbox or MCP tool result, pass it in the text of a `user.message` event.

### Server-evaluated tool permissions

Attribution: `2026-09-anthropic-api-release-notes`.

Set the managed agent permission policy to `auto` for server evaluation of each agent or MCP tool call. The server runs the call, denies it, or pauses for approval, and `agent.tool_use` and `agent.mcp_tool_use` events report `evaluation` alongside `evaluated_permission`.

### Tool result spillover

Attribution: `platform-release-notes`.

Outputs over 100,000 characters from `agent_toolset` or MCP tools are written to a sandbox file. The result passed to the model contains a truncated preview and the path to the full output.

### Vault credentials

Attribution: `platform-release-notes`.

Vaults can inject environment variable credentials for programs running in a sandbox, and `injection_location` controls egress substitution in headers, the body, or both. Vaults can refresh `mcp_oauth` credentials in the background.

## Events, pagination, and deployments

### Session and thread event previews

Attribution: `platform-release-notes`.

Use `event_deltas[]` on `GET /v1/sessions/{session_id}/events/stream` to receive `event_start` and `event_delta` previews before the complete `agent.message`. The same query parameter works on `GET /v1/sessions/{session_id}/threads/{thread_id}/stream` for previews limited to that thread.

### Pagination and filters

Attribution: `platform-release-notes`.

Pass `prev_page` from `GET /v1/sessions` as the next request's `page` to move backward. Session lists support filtering by status, and event lists support filtering by type and creation time.

### Lifecycle webhooks

Attribution: `platform-release-notes`.

Subscribe to session, vault, agent, environment, memory-store, deployment, and deployment-run lifecycle events. Read `session_thread_id` on `session.thread_*` events to identify the affected thread.

### Scheduled deployments

Attribution: `platform-release-notes`, `2026-10-anthropic-api-release-notes`.

Configure a deployment with a cron schedule to start managed sessions without a separate scheduler.

Managed Agents scheduled deployments are available on the IAM-authenticated platform API hosted on AWS.

## Memory and Dreams

### Memory-store headers and pagination migration

Attribution: `release-lifecycle`, `platform-release-notes`.

If your code sets `betas` explicitly on memory-store calls, replace `managed-agents-2026-04-01` with `agent-memory-2026-07-22` in that list. The SDKs send the new header on memory-store calls starting with Python 0.116.0, TypeScript 0.110.0, Go 1.56.0, Java 2.48.0, Ruby 1.55.0, PHP 0.36.0, C# 12.35.0, and CLI 1.16.0. The old header adopted the new memory-list behavior on July 22, 2026.

For `GET /v1/memory_stores/{memory_store_id}/memories`, restart pagination when moving to `agent-memory-2026-07-22` because older cursors are incompatible. The order is server-defined, `order_by` and `order` are ignored, `depth` accepts only `0`, `1`, or omission, and `path_prefix` must end in `/` and matches whole path segments.

### Self-hosted memory mounts

Attribution: `platform-release-notes`.

Attach memory stores to self-hosted sessions and specify their `mount_path`. The Python, TypeScript, and Go SDK workers download the stores to those paths and sync changes back.

### Memory consolidation and supported Dreams targets

Attribution: `platform-release-notes`, `2026-10-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

Request access to Dreams and send `dreaming-2026-04-21` on dream endpoints. A dream combines an existing memory store and past session transcripts into a reorganized output memory store.

The Dreams research preview accepts `claude-opus-5-5`, `claude-fable-5-1`, and `claude-sonnet-5-5`.

The Dreams research preview accepts `claude-fable-5-2`.
