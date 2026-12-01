# Deployment

## Graph exports and Agent Server persistence

### Graph exports and runtime persistence

Agent Server loads an exported `CompiledGraph` once per container at startup and calls an exported factory each time it needs the graph, allowing per-run customization. Leave the checkpointer and store unset in graph code so the server can inject the deployment's configured backends at runtime.

### Agents built with other frameworks

Use the LangGraph Functional API or the `deployments-wrap-sdk` package to deploy agents built with other frameworks on Agent Server.

### Persistence backends

PostgreSQL always stores assistants, threads, runs, and cron jobs, and is the default backend for checkpoints and cross-thread memory. You can move checkpoints to MongoDB or a custom checkpointer and use a custom store for cross-thread memory.

### Checkpoint durability

The default `async` durability mode writes checkpoints after each graph step. Use `exit` to persist only the final state.

## Queues, processes, and worker capacity

### Task queue storage

PostgreSQL holds pending runs in the durable task queue. Redis handles ephemeral signaling, cancellation, and streaming pub/sub between API servers and workers.

### Separate API and queue workers

Self-hosted deployments default to single-host mode, where the API server manages the task queue. Enable a dedicated queue worker pool to scale API servers by request volume and workers by pending run count.

```yaml
queue:
  enabled: true
```

### Distributed runtime

For high-concurrency deployments, the distributed runtime separates the API from the queue and runs graph orchestration and execution in separate processes.

### Worker concurrency

In single-host and split deployments, each worker executes up to `N_JOBS_PER_WORKER` runs concurrently (default `10`), and the queue allows at most one executing run per thread. Keep at least one worker listening to the task queue so pending runs can execute.

## Cloud deployment and JavaScript targets

### Repository-backed cloud deployment

Under **Deployments → + New Deployment**, select the app's public or private repository. Use **Add new account** for the first connection or to link a previously unconnected private repository. After submitting, open **Deployment details** and copy **API URL** for SDK or REST calls. [Repository host](https://github.com/)

### JavaScript deployment targets

JavaScript agents can run on Next.js, SvelteKit, Nuxt, Workers, and Deno Deploy with the [Agent Streaming Protocol](https://github.com/langchain-ai/agent-protocol/tree/main/streaming).

## Streaming without a thread

### Threadless deployment streams

Pass `None` in Python or `null` in JavaScript as the first argument to `client.runs.stream` to stream a run without creating a thread. For REST, send the graph name from `langgraph.json` as `assistant_id` to `POST /runs/stream` and authenticate with a LangSmith API key.

```bash
curl -N "${DEPLOYMENT_URL}/runs/stream" \
  -H "X-Api-Key: ${LANGSMITH_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data '{"assistant_id":"agent","input":{"messages":[{"role":"human","content":"Hello"}]},"stream_mode":"updates"}'
```
