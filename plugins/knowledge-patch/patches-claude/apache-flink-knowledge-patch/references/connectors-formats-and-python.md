# Connectors, Formats, and Python

## Connector and format API migration

### Legacy connectors need Flink 2-compatible releases (2.0.0)

Connectors built on `SourceFunction`, `SinkFunction`, or Sink V1 need a Flink 2-compatible release. The connector plan lists Kafka, Paimon, JDBC, and Elasticsearch for releases immediately after Flink 2.0.0.

### File sources drop the legacy record format (2.0.0)

`FileRecordFormat` and `FileSource.forRecordFileFormat(...)` are removed. Several common legacy row schemas are also gone, including `JsonRowSerializationSchema`, `JsonRowDeserializationSchema`, `CsvRowSerializationSchema`, `CsvRowDeserializationSchema`, and `AvroRowDeserializationSchema`.

### Sink V2 writers receive `WriterInitContext` (2.0-migration)

Implement `Sink.createWriter(WriterInitContext)` for Sink V2. The old `Sink.InitContext` overload and the `StatefulSink` and `TwoPhaseCommittingSink` interfaces are removed.

### Table connector providers require context and type information (2.0-migration)

`DataStreamScanProvider.produceDataStream(...)` and `DataStreamSinkProvider.consumeDataStream(...)` now take `ProviderContext` as their first argument. Implement projection pushdown through `applyProjection(int[][], DataType)` and supply the produced data type.

### Source readers drop queue-taking constructors (2.0-migration)

The constructors that accept a `FutureCompletingBlockingQueue` were removed from `SourceReaderBase`, `SingleThreadMultiplexSourceReaderBase`, `SplitFetcherManager`, and `SingleThreadFetcherManager`.

## Lookup distribution, source assignment, and sink batching

### Lookup connectors can request input partitioning (2.0-migration)

A lookup connector can tell the planner how to distribute the input stream before the lookup join. This lets a connector direct records to the task where its lookup cache can be reused.

### Rate limits for DataStream scan sources (2.2-migration)

Connector developers can implement the `RateLimiter` interface to limit the rate of requests from DataStream scan sources. [FLINK-38497](https://issues.apache.org/jira/browse/FLINK-38497)

### Runtime source split balancing (2.2-migration)

A source connector's `SplitEnumerator` can use the runtime distribution of splits to balance new assignments across readers. [FLINK-38564](https://issues.apache.org/jira/browse/FLINK-38564)

### Pluggable batching for asynchronous sinks (2.1-migration)

Asynchronous sinks can use a custom strategy to decide how to batch writes. [FLINK-37298](https://issues.apache.org/jira/browse/FLINK-37298)

### Sink context drops empty target-column arrays (1.20.1)

Flink no longer returns a zero-length array from `DynamicTableSink.Context.getTargetColumns()` when connectors inspect the target columns of an insert.

## Data formats and Paimon procedures

### Ignoring CDC JSON parse errors preserves valid data (1.20.2)

This release fixes unexpected data loss when `ignore-parse-errors` is enabled for Debezium, Canal, Maxwell, or Ogg JSON. [FLINK-36549](https://issues.apache.org/jira/browse/FLINK-36549)

### Protobuf Editions and optional field presence (2.2-migration)

Flink upgrades `protobuf-java` from 3.21.7 to 4.32.1 with a `parquet-protobuf` compatibility patch, supporting `edition = "2023"` and `edition = "2024"` alongside existing proto2 and proto3 schemas. Proto3 optional field presence can now be checked with `protobuf.read-default-values` disabled. [FLINK-38547](https://issues.apache.org/jira/browse/FLINK-38547)

### Paimon maintenance procedures accept named arguments (2.0.0)

Run Paimon compaction and manage snapshots, branches, and tags with Flink SQL `CALL` procedures. Named arguments let you supply any subset of the optional parameters.

## PyFlink configuration, packaging, and dependencies

### YAML configuration and flat keys

**1.20.2.**

PyFlink can load Flink's newer YAML-based configuration. [FLINK-37505](https://issues.apache.org/jira/browse/FLINK-37505)

**1.20.3.**

PyFlink can load Flink YAML configuration written with flat keys. [FLINK-38143](https://issues.apache.org/jira/browse/FLINK-38143)

### PyFlink Python compatibility (2.1-migration)

PyFlink adds support for Python 3.12 and drops support for Python 3.8. [FLINK-37823](https://issues.apache.org/jira/browse/FLINK-37823) [FLINK-37776](https://issues.apache.org/jira/browse/FLINK-37776)

### Pemja dependency versions

**1.20.3.**

Flink 1.20.3 upgrades the PyFlink dependency `pemja` to `0.5.5`. [FLINK-38332](https://issues.apache.org/jira/browse/FLINK-38332)

**1.20.4.**

PyFlink upgrades its `pemja` dependency to `0.5.6`. [FLINK-38951](https://issues.apache.org/jira/browse/FLINK-38951)

**2.0.2.**

PyFlink upgrades its `pemja` dependency to `0.5.7`. [FLINK-39534](https://issues.apache.org/jira/browse/FLINK-39534)

### Python CLI options in session mode (1.20.4)

Flink applies Python CLI options when submitting a PyFlink job to an existing session cluster. [FLINK-37266](https://issues.apache.org/jira/browse/FLINK-37266)

### Shipped virtual environments in PyFlink thread mode (1.20.4)

PyFlink jobs running in thread mode can use a virtual environment shipped as a `venv.zip` archive. [FLINK-38585](https://issues.apache.org/jira/browse/FLINK-38585)

### PyFlink source distribution naming (1.20.4)

The PyFlink source archive uses a PyPI-compatible filename. Update build scripts that expect the source archive filename to start with `apache-flink`. [FLINK-38590](https://issues.apache.org/jira/browse/FLINK-38590)

### PyFlink with no `pkg_resources` (2.0.2)

PyFlink fixes a `ModuleNotFoundError` that could occur when `pkg_resources` was absent. [FLINK-39052](https://issues.apache.org/jira/browse/FLINK-39052)

## PyFlink expressions, CSV, and asynchronous functions

### PyFlink timestamp conversion accepts expressions (2.0.1)

PyFlink's `to_timestamp_ltz` accepts expressions such as a column containing epoch milliseconds. [FLINK-38319](https://issues.apache.org/jira/browse/FLINK-38319)

```python
from pyflink.table.expressions import col, to_timestamp_ltz

table.select(to_timestamp_ltz(col("epoch_ms"), 3))
```

### PyFlink CSV builder chaining (1.20.4)

`CsvSchemaBuilder.set_null_value(...)` returns the builder, so a configured `builder` can set the null marker and build the schema in one chain. [FLINK-38797](https://issues.apache.org/jira/browse/FLINK-38797)

```python
schema = builder.set_null_value("NULL").build()
```

### Asynchronous DataStream functions and invocation

**2.2-migration.**

PyFlink DataStream jobs can call external services asynchronously, cap concurrent requests, and retry transient failures. [FLINK-38190](https://issues.apache.org/jira/browse/FLINK-38190)

**2.2.0.**

Implement `AsyncFunction.async_invoke` as a coroutine that returns a list of output records, and override `timeout` to return fallback records. Use `AsyncDataStream.unordered_wait` to emit results as requests complete. [FLINK-38190](https://issues.apache.org/jira/browse/FLINK-38190)

```python
import asyncio

from pyflink.common import Time, Types
from pyflink.datastream import AsyncDataStream, AsyncFunction, StreamExecutionEnvironment


class AsyncEcho(AsyncFunction[str, str]):
    async def async_invoke(self, value):
        await asyncio.sleep(0.01)
        return [value]

    def timeout(self, value):
        return [f"Timed out: {value}"]


env = StreamExecutionEnvironment.get_execution_environment()
source = env.from_collection(["hello"], type_info=Types.STRING())
AsyncDataStream.unordered_wait(
    data_stream=source,
    async_function=AsyncEcho(),
    timeout=Time.seconds(1),
    capacity=10,
    output_type=Types.STRING(),
).print()
env.execute()
```

## Flink Agents language interoperability and resources

### Cross-language actions (Flink Agents 0.3.0)

A Python agent can run Java actions and a Java agent can run Python actions. Functions, `FunctionTool` instances, and events are unified across the runtimes.

### Asynchronous cross-language resources (Flink Agents 0.3.0)

Cross-language resources support asynchronous execution.

### Agent Skills (Flink Agents 0.3.0)

Both the Python and Java APIs support discovering and loading Agent Skills on demand, including their bundled prompts, tools, and resources.

### Python 3.12 support (Flink Agents 0.3.0)

Flink Agents supports Python 3.12.

### Python configuration access during worker startup (Flink Agents 0.3.1)

Using Python `AgentConfigOptions` during Pemja worker initialization no longer starts the PyFlink gateway. [#866](https://github.com/apache/flink-agents/issues/866)

### Java tool parameters may omit descriptions (Flink Agents 0.3.1)

Python can build a model from a Java tool schema when a parameter has no description. [#913](https://github.com/apache/flink-agents/issues/913)

## Flink Agents model calls, prompts, and integrations

### Vector stores accept precomputed embeddings and unified filters (Flink Agents 0.3.0)

The `embedding_model` argument is optional. If you omit it, pass precomputed embeddings, and use the unified `filters` DSL to filter queries.

### Chat action retry intervals (Flink Agents 0.3.0)

Chat actions can configure the interval between retries.

### Model and vector store integrations (Flink Agents 0.3.0)

Bedrock supports chat and embeddings, and chat integrations now include Azure and the Responses API. New vector-store integrations include managed OpenSearch, S3 Vectors, Milvus, and Mem0. [Integration list](https://flink.apache.org/2026/06/19/apache-flink-agents-0.3.0-release-announcement/#expanded-ecosystem-integrations)

### Prompt substitution preserves replacement values (Flink Agents 0.3.1)

Placeholder-like text inside a replacement value remains literal. The rendered prompt is independent of the order of substitutions. [#907](https://github.com/apache/flink-agents/issues/907)

### Tool-use responses can omit text (Flink Agents 0.3.1)

The chat integration accepts `tool_use` responses that contain no text block. [Affected integration](https://github.com/apache/flink-agents/issues/914)

## Connector and ecosystem artifacts by runtime

### Connector releases by Flink runtime

Use the connector release that lists your Flink runtime minor. The compatibility ranges in this downloads listing extend through Flink 2.2.x. [Connector downloads](https://flink.apache.org/downloads/#apache-flink-connectors)

- **2.1.x and 2.2.x** — JDBC 4.1.0 and Kafka 5.0.0. Flink 2.2.x also lists HTTP 1.0.0.
- **2.0.x** — AWS 6.0.1, Elasticsearch 4.0.0, JDBC 4.0.0, and Kafka 4.0.1.
- **1.20.x** — AWS 5.1.0, Hive 3.0.0, JDBC 3.4.0, Kafka 3.4.0, and Pulsar 4.2.0.
- **1.19.x and 1.20.x** — Kudu 2.0.0, MongoDB 2.0.0, and Prometheus 1.0.0.
- **1.18.x through 1.20.x** — Elasticsearch 3.1.0.
- **1.18.x and 1.19.x** — Cassandra 3.2.0, Google Cloud Pub/Sub 3.1.0, HBase 4.0.0, and OpenSearch 1.2.0 or 2.0.0.
- **1.16.x and 1.17.x** — RabbitMQ 3.0.1.

### Flink CDC 3.6.0 binaries by runtime

Choose `flink-cdc-3.6.0-1.20-bin.tar.gz` for Flink 1.20.x or `flink-cdc-3.6.0-2.2-bin.tar.gz` for Flink 2.2.x. For older runtimes, the listings cover 1.19.x and 1.20.x with CDC 3.3.0 through 3.5.0, 1.17.x through 1.20.x with CDC 3.2.1, and 1.16.x through 1.19.x with CDC 3.1.1. [CDC downloads](https://flink.apache.org/downloads/#apache-flink-cdc)

### Flink Agents Java distribution JARs

For Agents 0.3.1 on Flink 1.20, 2.0, 2.1, or 2.2, use `flink-agents-dist-flink-<major.minor>-0.3.1.jar` with the matching runtime, for example `flink-agents-dist-flink-2.2-0.3.1.jar`. Agents 0.2.1 publishes the same four runtime variants, and Agents 0.1.1 publishes `flink-agents-dist-0.1.1.jar` for Flink 1.20.x. [Agents downloads](https://flink.apache.org/downloads/#apache-flink-agents)

### Stateful Functions 3.3.0 runtime and local testing

Stateful Functions 3.3.0 lists Flink 1.16.2 as its compatible runtime. Use `org.apache.flink:statefun-sdk:3.3.0` to develop Java functions and add `org.apache.flink:statefun-flink-harness:3.3.0` to run them locally in an IDE. [Stateful Functions downloads](https://flink.apache.org/downloads/#apache-flink-stateful-functions-330) [Maven dependencies](https://flink.apache.org/downloads/#apache-flink-stateful-functions-1)

### Flink ML runtime and Maven modules

Flink ML 2.3.0 targets Flink 1.17.x, and Flink ML 2.2.0 targets Flink 1.15.x. In the `org.apache.flink` Maven group, use `flink-ml-lib` for built-in algorithms, `flink-ml-core` for custom algorithms, and add `flink-ml-iteration` for custom algorithms that require iteration. [Flink ML downloads](https://flink.apache.org/downloads/#apache-flink-ml) [Maven dependencies](https://flink.apache.org/downloads/#apache-flink-ml-1)

### Pre-bundled Hadoop JARs and checksums

The pre-bundled Hadoop 2.8.3, 2.7.5, 2.6.5, and 2.4.1 JARs use the Maven artifact `org.apache.flink:flink-shaded-hadoop-2-uber` and append `-10.0` to the Hadoop version, for example `2.8.3-10.0`. The linked checksum sidecars end in `.jar.sha1` and use SHA-1. [Additional components](https://flink.apache.org/downloads/#additional-components)
