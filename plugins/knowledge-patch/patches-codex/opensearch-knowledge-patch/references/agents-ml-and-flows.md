# Agents, ML Commons, and Flows

## Models, connectors, inference, and ML metrics

### Converse connector system prompts

(3.8.0) Converse connectors now pass `system_prompt` to the remote model.

### Embedding pooling

(3.6.0) Use `LAST_TOKEN` for decoder-only embedding models that represent the input with their final token, or `NONE` when the model already returns a pooled embedding.

### Experimental ML batch prediction

(ersion-history) ML Commons 2.16.0 adds an experimental Batch Predict API for submitting predictions together.

### Function calling through ML Commons

(3.1.0-update-2) Existing ML Commons LLM interfaces support function calling for tool invocation.

### Hidden model connector validation

(3.1.0-update-2) Hidden models are exempt from the ML Commons trusted connector check.

### Linear regression optimizer

(2.19.0) The ML Commons linear regression algorithm now uses Adagrad by default.

### ML Commons API compatibility

(3.0.0-update-2) The ML Commons index-listing tool uses `/_list/indices` for index discovery. The ML Commons batch-ingestion REST API is deprecated.

### ML Commons connector actions

(3.5.0) Connectors accept custom action names and support `PUT` and `DELETE` alongside existing HTTP methods. One connector can define several operations against the same REST service.

### ML Commons metrics

(3.1.0) ML Commons integrates with the metrics framework and supports OpenTelemetry-compatible runtime instrumentation and scheduled collection of state metrics.

### ML Commons request handling

(3.1.0) Model registration permits an unnamed inline connector, and validation preserves values declared as strings in the schema. The ML inference search request processor parses nested JSON objects when updating a query.

### ML connector failure behavior

(3.8.0-update-2) ML Commons returns HTTP 429 when it times out acquiring a connection from its pool and retries transient HTTP errors across remote services. Model and local-regex guardrails now fail closed.

### ML connector request controls

(3.7.0) Connector action headers can reference prediction parameters, for example `"headers": {"X-Trace-Id": "${parameters.trace_id}"}` with `{"parameters": {"trace_id": "request-42"}}` in the prediction request. All outbound connector request paths enforce `trusted_connector_endpoints_regex`.

### ML connector timeouts

(3.6.0) The defaults for `connection_timeout` and `read_timeout` are now 30 seconds.

### ML inference output transforms

(3.3.0) ML inference processing supports mean pooling and a passthrough postprocessing function. Use mean pooling when an inference output needs to be reduced to a single embedding.

### ML inference search processor failures

(2.19.1) The search pipeline now honors `ignore_failure` on `ml_inference` processors. Set it to `true` to let the pipeline continue when the processor fails.

### ML processor chains

(3.3.0) Attach processor chains to models and tools to transform inputs and outputs in order. Chains support operations such as JSONPath filtering, regular expressions, conditions, and iteration over arrays.

### Numeric values in ML inference templates

(3.6.0-update-2) ML inference query template substitution preserves numeric types.

### Pretrained embedding model metadata

(3.1.0-update-2) ML Commons adds space type mappings for pretrained embedding models and an `additional_config` field to the model configuration.

### Remote model deployment recovery

(3.2.0-update-2) Automatic deployment can run for remote models in a partially deployed state.

### Search-time inference inputs

(2.19.0) The ML inference search request extension supplies additional model inputs with each search request. Use it when the inference processor needs request-specific data beyond the fields it reads from the query.

### Semantic caching for LangChain

(ersion-history) OpenSearch 2.14.0 can serve as a semantic cache for LangChain applications.

### Sparse embedding formats

(3.2.0-update-2) ML Commons sparse encoding and tokenization accept the `TOKEN_ID` embedding format.

### Text2Spark PPL data source type

(3.1.0-update-2) The PPL tool includes the data source type in its request body for Text2Spark PPL.

## Agent execution, tools, query planning, and memory

### Agent context hooks

(3.5.0) Configure hooks to truncate, summarize, or apply a sliding window to context at different stages of agent execution. This controls how much context the agent sends to the language model.

### Agent conversation memory

(3.5.0) Agents can persist intermediate tool reasoning with the conversation context in OpenSearch, making it available for follow-up requests.

### Agent execution controls

(3.0.0-update-2) ML Commons exempts agent execution from its circuit breaker. ReAct agents accept a user-specified maximum iteration count.

### Agent memory retrieval and hooks

(3.6.0) Use semantic or hybrid search to retrieve long-term agentic memory. All memory types accept a `messages` array, context managers can process structured messages in a post-memory hook, and AG-UI agents accept chat history.

(3.7.0) Use `_semantic_search` or `_hybrid_search` with plain text to query long-term memory using the container's embedding model. Scope retrieval by namespace, tags, or filters.

### Agent settings and partial updates

(3.2.0-update-2) Agents support date and time injection, and plan-execute-reflect agents expose a message history limit. Agent updates can patch either the `llm` or `memory` fields partially.

### Agent tool contracts

(3.7.0) `AbstractRetrieverTool` supports `input_schema`, and `VectorDBTool` accepts per-call parameter overrides for function calling and agentic search.

### Agent tools for search and metrics

(3.6.0) Use `SearchAroundTool` to retrieve documents around a selected document and `MetricChangeAnalysisTool` to compare baseline and selected time ranges by percentile. `LogPatternAnalysisTool` accepts filters to scope analysis to specific services.

### Agent updates and execution progress

(3.1.0) Update an existing agent's model ID, workflow tools, or prompts with the Update Agent API. Plan-execute-reflect agents return conversation memory early so callers can track progress during execution.

### Agentic memory containers and sessions

(3.2.0-update-2) Experimental in this release. ML Commons adds APIs to create and delete memory containers and to add, get, search, update, and delete memory. Agentic memory and container deletion have separate feature flags.

(version-history) The Agentic Memory APIs reach general availability in OpenSearch 3.3.0.

(3.3.0) Agentic memory is enabled by default and supports semantic facts, user preferences, and conversation summaries. Use the Create Session API to start a session, use message IDs to identify working-memory messages, and choose whether to delete stored memories when deleting a container.

### Agentic search availability and planning

(3.2.0-update-2) Experimental in this release. Agentic search is disabled by default. When enabled, pair the agentic query clause with the agentic query translator search request processor to turn a natural-language request into OpenSearch DSL.

(3.3.0) Agentic search is generally available and can be configured in AI Search Flows. Conversational agents can use `QueryPlanningTool` with a custom search template and carry memory across searches.

(3.6.0) `QueryPlanningTool` accepts aliases, wildcard index patterns, and a custom fallback query. Set an embedding model ID in the agentic query translator processor to generate neural queries.

### Agentic search index selection

(3.5.0) If `ListIndexTool` returns an explicit index, agentic search targets that index.

### Asynchronous agent execution

(3.0.0) ML Commons can execute agents asynchronously and accepts custom prompts for agents.

### Conversational V2 registration and inference

(3.6.0) Experimental in this release. Register a `conversational_v2` agent in one call that creates the connector, registers the model, configures the agent, and maps parameters. The unified input accepts plain text, multimodal content blocks, and conversation history.

(3.7.0) Unified agent registration and the `conversational_v2` agent type graduate from experimental to production-ready.

(3.7.0-update-2) Conversational V2 agents apply `model_parameters` supplied in their inference configuration.

### Conversational-agent tool inputs

(2.19.0) Conversational agents can pass action inputs generated by the language model as tool execution parameters, including parameters for search tools.

### Direct tool execution and scratch pads

(3.2.0-update-2) ML Commons adds an Execute Tool API for invoking a tool directly and a query-planning tool with a default system prompt. Tool calls support output filtering.

(3.3.0) The Execute Tool feature is enabled by default. Agents can use `WriteToScratchPad` and `ReadFromScratchPad` to keep intermediate results for later steps.

### Experimental agentic memory retention

(3.8.0-update-2) Disabled by default, memory retention policies can delete expired sessions, long-term memories, and history using age or count limits. Set cluster defaults or configure individual memory containers, and use the API's `pinned` field for entries that should be retained.

### ML Commons index-listing tool

(breaking-changes) Update agent definitions to use `ListIndexTool` because 3.0 removes `CatIndexTool`.

### Plan, execute, and reflect agents

(3.0.0-update-2) The experimental plan-execute-reflect agent breaks a task into steps and can revise its plan as it evaluates the results.

## MCP and agent streaming

### Experimental AG-UI streaming

(3.5.0) The Agent-User Interaction protocol exposes agent interactions as a stream of events for client applications. Enable the experimental feature to use it.

### Experimental inference streaming

(3.3.0) Remote model prediction and agent execution can stream partial responses over Server-Sent Events. Enable the experimental streaming feature before using these APIs.

### External MCP tools

(3.8.0-update-2) Flow and Conversational Flow agents can connect to external MCP servers. The new REST API lists tools on a connected external server, and an MCP connector can override the tool descriptions presented to the model.

### gRPC ML streaming

(3.8.0-update-2) Use `PredictModelStream` to stream remote model predictions and `ExecuteAgentStream` to stream agent execution over gRPC. Both methods return output incrementally.

### MCP server management and transports

(3.0.0) Experimental in this release. OpenSearch can run an MCP server with session management and a configurable message endpoint. MCP integration is disabled by default.

(3.1.0) Experimental in this release. The MCP server exposes APIs to list and update tools and persists them across node and cluster restarts. The MCP client can use a custom SSE endpoint.

(3.3.0) ML Commons MCP servers support Streamable HTTP with OpenSearch role-based access control and deprecate the standalone SSE transport. MCP connectors support Streamable HTTP for connections to external MCP servers.

## Flow Framework, AI Search Flows, Assistant, and Launchpad

### Agentic search in AI Search Flows

(3.4.0) The redesigned flow editor can configure an agent with a single model, connect it to external MCP servers, attach a search template, and set up conversational memory. It also supplies response filters for flow agents when possible.

### Agentic search in the flow editor

(3.7.0-update-2) The Dashboards flow editor supports index aliases, an embedding model ID, and a fallback query for `QueryPlanningTool` when configuring agentic search.

### AI Search Flows

(3.0.0-update-2) The Flow Framework interface in Dashboards is now called **AI Search Flows**. It includes a preset that combines retrieval-augmented generation with hybrid search and supports optional model inputs.

### Assistant agent prerequisite

(3.0.0-update-2) Dashboards hides the Assistant entry when the `data2summary` agent is absent. The `os_insight` agent is removed.

### Dashboards Assistant administration

(3.1.0-update-2) The Dashboards admin UI has a setting that controls all Assistant features.

### Dashboards investigation and Assistant

(3.4.0-update-2) Enabling the Dashboards investigation feature flag disables the Assistant chatbot. Assistant summaries in Discover can include log patterns.

### Data summary with log patterns

(3.1.0-update-2) Flow Framework provides a data-summary agent template that uses log patterns.

### Flow Framework operations

(3.1.0) Flow Framework thread pool sizes are configurable. AI Search Flows adds a semantic search template for sparse encoders.

### Flow Framework provisioning and input

(3.0.0) Provisioning can be throttled per tenant. The Dashboards workflow editor expects ingestion input in JSON Lines format, with one JSON document per line.

### OpenSearch Launchpad

(3.6.0) Give Launchpad sample documents and describe the search application you want. It provisions a local search stack and a working UI and can integrate with an IDE.

### Text to Visualization from Discover

(3.1.0-update-2) Text to Visualization can use the time range from the current context. Discover blocks the launch when the PPL query fails or returns no results.

### Workflow editor navigation

(3.1.0-update-2) In AI Search Flows, use the left panel to navigate the workflow form and the inspector panel to preview results.

### Workflow provisioning

(2.19.0) Flow Framework supports synchronous provisioning. The `WorkflowRequest` type drops `useCase` and `defaultParams`.
