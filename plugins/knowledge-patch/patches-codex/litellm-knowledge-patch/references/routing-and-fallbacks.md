# Routing, Rate Limits, and Fallbacks

## Deployment limits and filtering

### Deployment rate limit migration

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `enable_pre_call_checks` no longer filters deployments by RPM. Add `enforce_model_rate_limits` to `router_settings.optional_pre_call_checks` to retain a hard deployment RPM cap. The same check now supports daily deployment limits through `rpd` and `tpd`.

### Strict deployment rate limits

Source: `proxy-load-balancing`; separate input/output token-limit support also
appears in `1.93.0`.

Add `enforce_model_rate_limits` to `router_settings.optional_pre_call_checks` to enforce a deployment's `rpm` and `tpm` values before sending requests upstream. RPM is enforced at the configured ceiling, while TPM is checked against tokens counted after completed calls, so a call can push usage over the cap before the next call is blocked.

```yaml
model_list:
  - model_name: chat
    litellm_params:
      model: azure/chat-primary
      api_base: os.environ/CHAT_API_BASE
      api_key: os.environ/CHAT_API_KEY
    rpm: 60
    tpm: 90000

router_settings:
  optional_pre_call_checks: [enforce_model_rate_limits]
```

Rejections return HTTP `429` with `Retry-After: 60`. Set `redis_host`, `redis_port`, and `redis_password` under `router_settings` to share the counters across proxy replicas. For separate input and output token limits, the deployment fields are `itpm` and `otpm`.

### Tokens-per-minute accounting

`general_settings.token_rate_limit_type` selects `total`, `input`, or `output` tokens for rate-limit counting. The v3 limiter reserves tokens before calling the provider by default, and `LITELLM_TPM_TOKEN_RESERVATION_ENABLED=false` switches to post-call enforcement from actual usage.

### Pre-call context limits

Set `router_settings.enable_pre_call_checks: true` to skip deployments whose input limit the prompt exceeds. Set `model_info.max_input_tokens` to override a deployment’s limit and use `litellm_settings.context_window_fallbacks` to route `ContextWindowExceededError` to a larger model group.

```yaml
router_settings:
  enable_pre_call_checks: true
litellm_settings:
  context_window_fallbacks: [{primary: [long-context]}]
```

For deployments with an `azure/` model identifier, set `model_info.base_model` to the underlying model’s catalog identifier so the router can look up its context limit.

### Region metadata for pre-call filtering

Enable `router_settings.enable_pre_call_checks` and label deployments with `litellm_params.region_name`, for example `region_name: eu`. The router can infer regions for Vertex AI, Bedrock, and watsonx.ai from deployment parameters, and Azure inference requires `litellm.enable_preview = True`.

### Explicit request routing tags

With tag filtering enabled, `tag_routing_prefix: "route:"` makes a request tag such as `route:eu` match the deployment tag `eu` directly, bypassing inference from the known deployment tag vocabulary. `tag_filtering_match_any: true` accepts a deployment with any requested routing tag, and `false` requires all of them.

```yaml
router_settings:
  enable_tag_filtering: true
  tag_routing_prefix: "route:"
  tag_filtering_match_any: true
```

### Request priority

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, send `x-litellm-priority: 2` to set the scheduling priority for a request. Set `router_settings.default_priority` for requests without an explicit priority.

### Async deployment concurrency

Set `litellm_params.max_parallel_requests` to cap in-flight async calls for one deployment, overriding `Router(default_max_parallel_requests=...)`. When no parallel cap is set, the router uses deployment `rpm` or derives the cap from `tpm`.

## Groups, strategies, and deployment selection

### Per-model-group routing strategies

Use `router_settings.routing_groups` to apply a strategy and optional `routing_strategy_args` to selected request model names.

```yaml
router_settings:
  routing_groups:
    - group_name: interactive
      models: [chat]
      routing_strategy: least-busy
```

Use the `group_name` as the request's `model` to route across all member deployments. The group has its own entry in `/v1/models` and its own key or team grant, and the group name keys spend logs, fallbacks, and `model_group_retry_policy`.

```yaml
router_settings:
  routing_groups:
    - group_name: chat-pool
      models: [chat-fast, chat-quality]
      routing_strategy: least-busy
```

Each model may belong to one routing group, `default` is reserved, and a group name must be distinct from existing model names and aliases. Group selection uses the model name after the pre-routing hook, and updates via `Router.update_settings(routing_groups=...)` or the proxy's `/config/update` rebuild per-group strategy state.

### Hidden model-group aliases

Aliases configured in `router_settings.model_group_alias` appear in `/v1/models`, `/v1/model/info`, and `/v1/model_group/info` by default. Use a mapping with `model` and `hidden: true` to keep an alias callable while omitting it from all three endpoints.

```yaml
router_settings:
  model_group_alias:
    chat-legacy: {model: chat, hidden: true}
```

### Deployment priority tiers

Set `litellm_params.order` on deployments in the same model group to try lower values first, with the routing strategy choosing among deployments at the same order. Each tier gets its own retries before the router moves to the next tier, and configured model-group fallbacks run after all tiers are exhausted.

```yaml
model_list:
  - model_name: chat
    litellm_params:
      model: azure/chat-primary
      api_base: os.environ/CHAT_API_BASE
      api_key: os.environ/CHAT_API_KEY
      order: 1
  - model_name: chat
    litellm_params:
      model: azure/chat-secondary
      api_base: os.environ/CHAT_API_BASE
      api_key: os.environ/CHAT_API_KEY
      order: 2
```

An upstream HTTP `429` puts the failed deployment on cooldown immediately. If every deployment in the first tier is on cooldown, retries can select from the next tier directly.

### Team-scoped deployment groups

Set `model_info.team_id` and `model_info.team_public_model_name` on each sibling deployment and use the public model name in requests so routing and priority tiers apply across the siblings. Removing obsolete `model_aliases` entries for that public name from the team record also restores routing across the group.

### Team-scoped routing with legacy aliases

Set `LITELLM_ENABLE_TEAM_STALE_ALIAS_BYPASS=true` to allow a public model name to route across its team-scoped sibling deployments when a legacy team alias points it at one `model_name_<team_id>_<uuid>` deployment. The flag defaults to off.

### Explicit weights for deployment selection

Set `litellm_params.weight` on deployments in the same model group to control how often the default `simple-shuffle` strategy picks each one. With two eligible deployments weighted `9` and `1`, the router picks the first about 90% of the time.

### Async usage-based routing

Use `usage-based-routing-v2` to select the deployment with the lowest token usage in the current minute. The async strategy filters deployments that exceed their configured `rpm` or `tpm` limits.

```yaml
router_settings:
  routing_strategy: usage-based-routing-v2
```

### Prices for cost-based routing

Set `litellm_params.input_cost_per_token` and `litellm_params.output_cost_per_token` to supply custom prices for `cost-based-routing`. A deployment with neither custom nor catalog prices is assigned a cost of `$1` for selection.

The async `cost-based-routing` strategy picks the lowest-cost healthy deployment that is within its configured `rpm` and `tpm` limits.

### Latency routing window and buffer

For `latency-based-routing`, `ttl` sets the latency averaging window in seconds, and `lowest_latency_buffer` admits deployments within a fraction of the lowest measured latency. A buffer of `0.5` admits deployments up to 50% slower than the fastest option.

```yaml
router_settings:
  routing_strategy: latency-based-routing
  routing_strategy_args:
    ttl: 60
    lowest_latency_buffer: 0.5
```

### Custom deployment selectors

Subclass `CustomRoutingStrategyBase` and register the instance with `router.set_custom_routing_strategy()` to choose a deployment directly. Implement `get_available_deployment` for sync calls and `async_get_available_deployment` for async calls, returning an entry from the configured router's `model_list`.

```python
from litellm.router import CustomRoutingStrategyBase

class PickFirst(CustomRoutingStrategyBase):
    def get_available_deployment(self, model, messages=None, input=None,
                                 specific_deployment=False, request_kwargs=None):
        return next(d for d in router.model_list if d["model_name"] == model)

    async def async_get_available_deployment(self, model, messages=None, input=None,
                                             specific_deployment=False, request_kwargs=None):
        return self.get_available_deployment(model)

router.set_custom_routing_strategy(PickFirst())
```

### SDK routing plugins

Pass a `plugins` list to the SDK router, where each plugin implements `async def run(context: RoutingContext) -> RoutingContext`. Plugins can narrow `candidate_models` or attach `signals` for later plugins and the routing decision, and removing every candidate raises an error.

### Silent traffic mirroring

Traffic mirroring sends a copy of production requests to a secondary model for evaluation. The router collects the secondary response in the background and returns the primary response as usual.

### Kubernetes pod discovery

Source batch: `2026-11-litellm-release-notes-1`.

The v1.109.0 router can discover pods behind a Kubernetes headless Service used as a deployment's `api_base` and distribute requests across the pods.

### Async-only clients and unlisted models

Pass `RouterGeneralSettings(async_only_mode=True)` as `router_general_settings` to initialize only async clients. Setting `pass_through_all_models=True` on that object forwards requests for models outside `model_list` to the async completion or embedding API, and both flags default to `False`.

## Complexity routing

### Complexity-based auto routing

Source batch: `1.93.0`.

Keyword overrides can select a complexity tier, and the router can match keywords semantically. It also supports custom technical keywords, an optional LLM classifier, and per-decision routing logs.

### Complexity-router session affinity

Source batch: `1.97.0`.

Session affinity defaults to off for the complexity router. Operators can enable it in the dashboard.

### Complexity classification controls

Source batch: `1.97.0`.

Operators can rename the four complexity tiers, configure the reminder marker pair, and replace the LLM classifier’s system prompt.

### Auto-router keyword matching

Source batch: `1.97.0`.

`keyword_tier_rules` can match Chinese, Japanese, and Korean keywords in text without regex word boundaries. The dashboard now rejects empty keyword rules.

### Auto-router setup

Source batch: `1.97.0`.

Use **Test Routing** in the creation form to check routing. The form matches preset model IDs against the underlying model IDs of deployments.

### Wildcard license grants for the auto router

Source batch: `2026-09-litellm-release-notes`.

In v1.101.1, a wildcard license grants the `auto_router` feature, so deployments with that license can use auto routing.

### Decision-based auto-router setup

Source batch: `2026-10-litellm-release-notes`.

Starting in v1.104.3, the Admin UI can configure a decision-based auto-router.

### Fallbacks after complexity routing

Source batch: `2026-11-litellm-release-notes-2`.

In v1.110.3, a complexity-routed request can use the selected model's fallbacks when that model is on cooldown.

## Fallbacks, retries, and cooldowns

### Fallback target validation

Source batch: `2026-11-litellm-release-notes-1`.

Starting in v1.109.0, router initialization rejects string-valued fallback targets. Change `fallbacks: [{chat: backup}]` to `fallbacks: [{chat: [backup]}]`, even for a single target.

### Retry and cooldown scope

The proxy applies `num_retries` within each model group before moving to the next fallback. `request_timeout` sets the call timeout in seconds, and a deployment enters cooldown for `cooldown_time` when its failures in a minute exceed `allowed_fails`.

```yaml
litellm_settings:
  num_retries: 3
  request_timeout: 10
  allowed_fails: 3
  cooldown_time: 30
```

### Retry count precedence

The proxy resolves `num_retries` from the `x-litellm-num-retries` header, request body, deployment's `litellm_params`, then `litellm_settings`, in descending priority. The router fixes the provider SDK's `max_retries` at `0`, so use `num_retries: 0` to disable router retries and `retry_after` to set the minimum retry delay in seconds.

### Exception-specific retry and cooldown policies

Set `router_settings.retry_policy` to choose retry counts by exception type and `router_settings.allowed_fails_policy` to choose failure thresholds by exception type. A deployment's `model_info.allowed_fails_policy` replaces the entire router-wide policy for that deployment.

```yaml
router_settings:
  retry_policy:
    TimeoutErrorRetries: 2
  allowed_fails_policy:
    InternalServerErrorAllowedFails: 5
```

### Deployment cooldown overrides

Set `model_info.allowed_fails` and `model_info.cooldown_time` to override the router defaults of three failures and five seconds for one deployment, or use `cooldown_time: 0` to disable cooldown for it. `litellm_params.cooldown_time` also works and has lower priority than `model_info.cooldown_time`, while `router_settings.disable_cooldowns: true` disables cooldowns globally.

### Cooldown for a lone deployment

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, a model group with one deployment and no configured fallback stays in rotation when it reaches the router's `allowed_fails` threshold.

### Weighted retries within a model group

Set `router_settings.enable_weighted_failover: true` with `routing_strategy: simple-shuffle` to reselect among other deployments in the same model group after a retryable failure, using their weights before falling back to other groups. It defaults to off.

Weighted failover excludes all deployments that have already failed in the async request chain, caps failover hops with `max_fallbacks` (default `5`), and selects peers within the current `order` tier. Synchronous requests use the regular fallback path, and context-window and content-policy failures use their dedicated fallback paths.

### Error-specific and default routes

Use `content_policy_fallbacks` to route `ContentPolicyViolationError` to a separate backup group. A model-specific fallback mapping takes precedence over `default_fallbacks`.

```yaml
litellm_settings:
  content_policy_fallbacks: [{primary: [policy-backup]}]
  default_fallbacks: [backup]
```

### Fallbacks on local rate limits

Source batch: `1.93.0`.

A rate-limit error raised by the gateway can now trigger a configured fallback before the request reaches an upstream provider.

### Request-specific fallback inputs

Pass `fallbacks` to `Router.completion()` or in the proxy request body, using `extra_body` with the OpenAI client. Entries can be model-group names or objects with a `model` and fallback-specific request inputs such as `messages` and `temperature`.

```json
{"fallbacks": [{"model": "backup", "messages": [{"role": "user", "content": "Summarize in one sentence."}]}]}
```

### Exact deployment targets

To reach a deployment even when its model group is in cooldown, set the deployment’s `model_info.id` and use that ID as the fallback target. The router skips the target’s cooldown check, and `x-litellm-model-id` identifies the serving deployment.

```yaml
litellm_settings:
  fallbacks: [{primary: [emergency-deployment-id]}]
```

### Wildcard deployment targets

With a wildcard deployment such as `azure/*` in `model_list`, specify the concrete match in the fallback list, for example `fallbacks: [{primary: [azure/chat-backup]}]` under `litellm_settings`.

### Fallback model permissions

Set `general_settings.enforce_fallback_model_access: true` to run a router-configured fallback only if the caller's key, team, and project can use its model. When that check excludes every fallback, the proxy returns the primary error. SDK callers can supply an async `fallback_access_check(model, request_kwargs, llm_router)` predicate to skip individual cross-model targets.

### Disable fallbacks for a request or key

Send `{"disable_fallbacks": true}` as a field in a request body to suppress fallbacks for that call. To suppress them for a virtual key, set `{"metadata": {"disable_fallbacks": true}}` in `POST /key/generate`.

### Test flags on proxy requests

Since v1.85.0, the proxy strips `mock_testing_fallbacks`, `mock_testing_context_fallbacks`, and `mock_testing_content_policy_fallbacks` from incoming requests. Use these flags in direct `Router` tests and trigger actual provider errors in a non-production environment to verify proxy fallbacks.

### Content-policy fallbacks during Responses streaming

Source batch: `2026-09-litellm-release-notes`.

In v1.100.2, a `content_policy_violation` that arrives after a Responses API stream has started can trigger a configured `content_policy_fallbacks` route.

### Streaming fallback boundaries

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, a Chat Completions stream interrupted after partial output can continue on a configured fallback. On `/v1/responses`, v1.110.2 stops retrying after output reaches the client, including reasoning output, and prevents a second response from starting on a fallback group.

### Empty or truncated agent streams

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.16, empty or truncated SageMaker and Bedrock agent streams fail with HTTP `502`, allowing configured retries and fallbacks to run.

## Affinity, sessions, and response caching

### Router affinity checks

Enable `deployment_affinity`, `session_affinity`, `responses_api_deployment_check`, or `encrypted_content_affinity` via `router_settings.optional_pre_call_checks`, and set `deployment_affinity_ttl_seconds` at startup to change the user-key-to-deployment mapping lifetime from its 3600-second default. `model_group_affinity_config` selects deployment, session, or Responses deployment checks by model group, and groups without an entry use the global configuration.

```yaml
router_settings:
  optional_pre_call_checks: [deployment_affinity]
  model_group_affinity_config:
    chat: [session_affinity]
```

### Session ID scope

The proxy also accepts `x-litellm-trace-id` and `x-<vendor>-session-id` as session headers. A pin is scoped to the model group and session ID, plus the virtual key or authenticated JWT user on the proxy, and a session pin takes priority over a caller pin.

### Handling missing session IDs

Set `general_settings.missing_session_id: generate` to give each LLM request without a session ID one ID shared by its trace, spend log, and logging callbacks, or set it to `reject` to return HTTP `400`. This policy applies to LLM routes, and clients can supply their own session ID with `x-litellm-session-id` or `metadata.session_id`.

### Session pin recovery

Each request refreshes the pin's idle TTL, and Redis shares pins across proxy replicas. Since v1.97.0, if the pinned deployment is cooling down or has left the group, the router selects a healthy peer and keeps the original pin so the session can return when that deployment is available.

### Session repinning after failover

Source batch: `2026-11-litellm-release-notes-1`.

Version v1.109.0 adds opt-in session repinning. After a successful failover, subsequent turns can stay with the replacement deployment.

### Encrypted Responses across upstream keys

For Responses API deployments with different upstream API keys, use distinct `model_info.id` values. With `encrypted_content_affinity` enabled, follow-ups that resubmit encrypted reasoning items return to the deployment whose key can decrypt them, while other requests continue to load balance.

### Cross-group response caching

Enable `cache_responses` and pass `caching_groups` as a list of tuples of model aliases so equivalent calls across those aliases can share cached responses. For a Redis response cache, pass options that require typed values through `cache_kwargs`.

```python
router = Router(model_list=model_list, cache_responses=True,
                caching_groups=[("chat-primary", "chat-backup")])
```
