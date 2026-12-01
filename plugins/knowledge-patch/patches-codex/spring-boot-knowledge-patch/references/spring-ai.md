# Spring AI

## Dependencies and ingestion

### GA dependency and upgrade recipe

**spring-ai-1.0.0:** Import `org.springframework.ai:spring-ai-bom:1.0.0` from Maven Central in Maven's `<dependencyManagement>` with type `pom` and scope `import`. An OpenRewrite recipe can apply many of the code changes needed when upgrading to GA. [Migration recipe](https://github.com/arconia-io/arconia-migrations/blob/main/docs/spring-ai.md)

### Vector-store ingestion sources

**spring-ai-1.0.0:** Use pluggable `DocumentReader` adapters to bring data from web pages, Kafka, MongoDB, or JDBC sources into the vector-store ETL pipeline for chunking, metadata enrichment, and embedding.

## Memory, evaluation, and telemetry

### Persistent and semantic chat memory

**spring-ai-1.0.0:** `MessageWindowChatMemory` keeps a sliding window of recent messages and delegates persistence to a `ChatMemoryRepository`. Repository implementations are available for JDBC, Cassandra, and Neo4j. Use `VectorStoreChatMemoryAdvisor` to retrieve semantically similar past messages by vector search.

### Answer evaluation

**spring-ai-1.0.0:** Use `RelevancyEvaluator` to check a response against the user question and retrieved context with a customizable judging prompt. Use `FactCheckingEvaluator` to check whether a supplied document supports a claim.

### AI request telemetry

**spring-ai-1.0.0:** Spring AI's Micrometer instrumentation covers model latency, input and output token counts, tool calls, and retrievals. Micrometer Tracing provides spans for the steps of a model interaction.

## MCP tools and authorization

### MCP client and server starters

**spring-ai-1.0.0:** Add `spring-ai-starter-mcp-client` to auto-configure a client that consumes tools over stdio or HTTP Server-Sent Events. For a server, use the `spring-ai-starter-mcp-server` starter family to expose `@Tool` methods, with stdio or HTTP Server-Sent Events transport.

### MCP authorization

**spring-ai-1.0.0:** Use Spring Security and Spring Authorization Server for OAuth 2 authorization of MCP requests. [MCP authorization guide](https://spring.io/blog/2025/05/19/spring-ai-mcp-client-oauth2)
