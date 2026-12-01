# Inference, Endpoints, and Spaces

## Dedicated endpoint deployment and operations

### Discover deployable endpoint hardware

*Source: `1.28.0`.*

`hf endpoints hardware` lists valid combinations of vendor, region, accelerator, instance type, and instance size. By default it shows hardware your namespace can deploy on, with the hourly price per replica and accelerator quota. The SDK returns the combinations as a flat list of `InferenceEndpointHardware` objects.

```bash
hf endpoints hardware --vendor "$VENDOR" --region "$REGION"
```

```python
from huggingface_hub import HfApi

hardware = HfApi().list_inference_endpoints_hardware()
```

### Engine-keyed images for endpoint creation and updates

*Source: `1.28.0`.*

Both `create_inference_endpoint` and `update_inference_endpoint` accept `custom_image` as a flat container dictionary with a top-level `url` or as a dictionary keyed by the API engine name, such as `vLLM`, `sGLang`, `tgi`, or `tei`. The client forwards dictionaries without a top-level `url` directly to the API, including engine-specific tuning options in the nested container fields.

```python
custom_image = {"vLLM": container_fields}
```

### Endpoint engine and parallelism flags

*Source: `1.28.0`.*

`hf endpoints deploy` and `hf endpoints update` accept `--engine`, `--tensor-parallel-size`, and `--data-parallel-size`. The update command also accepts `--custom-image`, `--health-route`, and `--port`. vLLM and SGLang default to one accelerator, so configure parallelism to use all allocated accelerators on a multi-accelerator instance. The API rejects the single-accelerator default on those instances.

```bash
hf endpoints deploy my-endpoint --repo "$MODEL_REPO" --framework custom \
  --vendor "$VENDOR" --region "$REGION" --accelerator gpu \
  --instance-type "$INSTANCE_TYPE" --instance-size x8 \
  --engine vllm --custom-image vllm/vllm-openai:v0.23.0 --tensor-parallel-size 8

hf endpoints update my-endpoint --tensor-parallel-size 4 --data-parallel-size 2
```

### Optional task in endpoint creation

*Source: `1.28.0`.*

When the task is unset, endpoint creation now omits `model.task` from the API request.

### Dedicated endpoint lifecycle

Creating or updating an endpoint can return before the new replicas are ready. Wait for the deployment to become ready and handle terminal failures before sending traffic. `scale_to_zero` preserves the configuration and lets an incoming request trigger a cold start. A paused endpoint requires an explicit resume.

### Dedicated endpoint exposure

Set the endpoint's public, protected, or private mode independently of the model repository's visibility. Configure callers with the application token or private network access required by the endpoint.

For the 2.0 change to the protected endpoint type, see [Python API removals](client-migration.md#python-api-removals-in-20).

### Credentials on returned inference endpoints

*Source: `2026-11-huggingface-hub-release-notes`.*

Inference endpoints returned by `HfApi` use the originating client's token for subsequent endpoint operations.

## Inference providers and chat routing

### DeepInfra inference tasks

*Source: `1.28.0`.*

The `deepinfra` inference provider now supports text-to-speech and feature extraction.

### Chat completion model eligibility

*Source: `2026-09-huggingface-hub-release-notes`.*

The `hf-inference` provider accepts models with a `text-generation` or `image-text-to-text` pipeline tag for chat completion, even without the `conversational` tag.

### Chat completions through the Hub router

*Source: `2026-11-huggingface-hub-release-notes`.*

With a Hub token and an explicit `provider`, `chat_completion` sends requests to the Hub router at `/v1/chat/completions` with `model` set to `org/model:provider`. Calls authenticated with a provider API key go directly to that provider.

## Space resources, builds, and authentication

### Space resource suggestions

`suggested_hardware` and `suggested_storage` in README front matter show resource recommendations when someone duplicates or configures a Space. Allocate hardware and persistent storage through the Space settings or Hub API.

### Space build preloads

Use `preload_from_hub` in README front matter to fetch selected Hub files during the build. Pin the source revision so a rebuild fetches the same files.

### Space OAuth

Enable OAuth in README front matter to provision the Space's OAuth client and callback configuration. Configure the app's server credentials separately for access to private Hub repositories.

```yaml
hf_oauth: true
```

### Space OAuth with PKCE

*Source: `2026-11-huggingface-hub-release-notes`.*

Space OAuth always uses S256 PKCE and runs as a public client with `token_endpoint_auth_method="none"` when `OAUTH_CLIENT_SECRET` is absent. Cookies are signed with a key derived from the Hub-injected `SPACE_SIGNING_SECRET`, which persists across restarts and replicas, and existing users must sign in again after upgrading.

### Space sleep and pause

Access wakes a sleeping Space and can incur a cold start. A paused Space requires an explicit restart. Hardware requests are asynchronous, so check the runtime state before relying on the requested hardware.

### Space visibility

*Source: `2026-11-huggingface-hub-release-notes`.*

Read `SpaceInfo.visibility` for a Space's visibility setting.

### Job and Space stage types

*Source: `2026-11-huggingface-hub-release-notes`.*

Handle both enum members and raw strings when reading `JobStatus.stage` or `SpaceRuntime.stage`.

## Jobs, scheduling, and metrics

### Scheduled job filters

*Source: `2026-09-huggingface-hub-release-notes`.*

`hf jobs scheduled ls` defaults to active jobs and accepts `--status active|suspended`, repeatable `-l`/`--label key=value`, and `--name NAME` as shorthand for `--label name=NAME`. In 1.30, `-f`/`--filter` becomes a no-op with a warning, and `HfApi.list_scheduled_jobs` gains a `labels` argument.

```bash
hf jobs scheduled ls --status suspended --name hourly-task --label env=prod
```

### Job metrics default to a snapshot

*Source: `2026-10-huggingface-hub-release-notes`.*

In 2.2.0, `hf jobs stats` and `HfApi.fetch_job_metrics` return the latest sample per job by default. Use `-f`/`--follow` or `follow=True` to stream until completion. For raw API metrics in CLI snapshots, use `--format json`, `--format agent`, or `--format quiet`.

```bash
hf jobs stats --follow "$JOB_ID"
```

### Job log streaming and queue status

*Source: `2026-10-huggingface-hub-release-notes`.*

`hf jobs run` reconnects to the log stream until the remote job reaches a final stage. Ctrl+C exits the CLI immediately and leaves the remote job running. In interactive terminals, `hf jobs run`, `hf jobs uv run`, and `hf jobs rerun` show the scheduling status and elapsed wait while the job is queued for hardware.

### Default job namespace

*Source: `2026-11-huggingface-hub-release-notes`.*

When `HfApi.list_jobs()` is called without a namespace, it resolves the namespace using that client instance.

## Experimental sandboxes and network policies

### Shared sandboxes

*Source: `2026-09-huggingface-hub-release-notes`.*

The Sandbox API and CLI are experimental. Share a sandbox only among workloads within the same trust boundary.

### Sandbox network policies

*Source: `2026-11-huggingface-hub-release-notes`.*

Pass `network="none"` to `Sandbox.create` or `pool.create` to block outbound connections while retaining volumes, or pass `network={"allow": [...]}` to allow specific CIDR ranges, IP addresses, or hostnames, with optional ports on individual addresses or hostnames. The policy covers every sandbox process, and creation raises `SandboxError` if the server cannot enforce it.

```bash
hf sandbox create --network none
hf sandbox create --network 10.0.0.0/8,huggingface.co:443
```
