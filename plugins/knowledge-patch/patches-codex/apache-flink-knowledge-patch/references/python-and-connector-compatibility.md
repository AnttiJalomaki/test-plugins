# Python and Connector Compatibility

## PyFlink runtime, packaging, and configuration

### PyFlink Python compatibility (Flink 2.1-migration)

PyFlink adds support for Python 3.12 and drops support for Python 3.8. [FLINK-37823](https://issues.apache.org/jira/browse/FLINK-37823) [FLINK-37776](https://issues.apache.org/jira/browse/FLINK-37776)

### YAML configuration and flat keys

*Flink 1.20.2.*

PyFlink can load Flink's newer YAML-based configuration. [FLINK-37505](https://issues.apache.org/jira/browse/FLINK-37505)

*Flink 1.20.3.*

PyFlink can load Flink YAML configuration written with flat keys. [FLINK-38143](https://issues.apache.org/jira/browse/FLINK-38143)

### Python CLI options in session mode (Flink 1.20.4)

Flink applies Python CLI options when submitting a PyFlink job to an existing session cluster. [FLINK-37266](https://issues.apache.org/jira/browse/FLINK-37266)

### Shipped virtual environments in PyFlink thread mode (Flink 1.20.4)

PyFlink jobs running in thread mode can use a virtual environment shipped as a `venv.zip` archive. [FLINK-38585](https://issues.apache.org/jira/browse/FLINK-38585)

### PyFlink source distribution naming (Flink 1.20.4)

The PyFlink source archive uses a PyPI-compatible filename. Update build scripts that expect the source archive filename to start with `apache-flink`. [FLINK-38590](https://issues.apache.org/jira/browse/FLINK-38590)

### Pemja dependency versions

*Flink 1.20.3.*

Flink 1.20.3 upgrades the PyFlink dependency `pemja` to `0.5.5`. [FLINK-38332](https://issues.apache.org/jira/browse/FLINK-38332)

*Flink 1.20.4.*

PyFlink upgrades its `pemja` dependency to `0.5.6`. [FLINK-38951](https://issues.apache.org/jira/browse/FLINK-38951)

*Flink 2.0.2.*

PyFlink upgrades its `pemja` dependency to `0.5.7`. [FLINK-39534](https://issues.apache.org/jira/browse/FLINK-39534)

### PyFlink with no `pkg_resources` (Flink 2.0.2)

PyFlink fixes a `ModuleNotFoundError` that could occur when `pkg_resources` was absent. [FLINK-39052](https://issues.apache.org/jira/browse/FLINK-39052)

## PyFlink expressions, CSV schemas, and asynchronous functions

### PyFlink timestamp conversion accepts expressions (Flink 2.0.1)

PyFlink's `to_timestamp_ltz` accepts expressions such as a column containing epoch milliseconds. [FLINK-38319](https://issues.apache.org/jira/browse/FLINK-38319)

```python
from pyflink.table.expressions import col, to_timestamp_ltz

table.select(to_timestamp_ltz(col("epoch_ms"), 3))
```

### PyFlink CSV builder chaining (Flink 1.20.4)

`CsvSchemaBuilder.set_null_value(...)` returns the builder, so a configured `builder` can set the null marker and build the schema in one chain. [FLINK-38797](https://issues.apache.org/jira/browse/FLINK-38797)

```python
schema = builder.set_null_value("NULL").build()
```

### Asynchronous DataStream functions and invocation

*Flink 2.2-migration.*

PyFlink DataStream jobs can call external services asynchronously, cap concurrent requests, and retry transient failures. [FLINK-38190](https://issues.apache.org/jira/browse/FLINK-38190)

*Flink 2.2.0.*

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

## Connector APIs and format compatibility

### Legacy connectors need Flink 2-compatible releases (Flink 2.0.0)

Connectors built on `SourceFunction`, `SinkFunction`, or Sink V1 need a Flink 2-compatible release. The connector plan lists Kafka, Paimon, JDBC, and Elasticsearch for releases immediately after Flink 2.0.0.

### Lookup connectors can request input partitioning (Flink 2.0-migration)

A lookup connector can tell the planner how to distribute the input stream before the lookup join. This lets a connector direct records to the task where its lookup cache can be reused.

### Pluggable batching for asynchronous sinks (Flink 2.1-migration)

Asynchronous sinks can use a custom strategy to decide how to batch writes. [FLINK-37298](https://issues.apache.org/jira/browse/FLINK-37298)

### Rate limits for DataStream scan sources (Flink 2.2-migration)

Connector developers can implement the `RateLimiter` interface to limit the rate of requests from DataStream scan sources. [FLINK-38497](https://issues.apache.org/jira/browse/FLINK-38497)

### Runtime source split balancing (Flink 2.2-migration)

A source connector's `SplitEnumerator` can use the runtime distribution of splits to balance new assignments across readers. [FLINK-38564](https://issues.apache.org/jira/browse/FLINK-38564)

### Protobuf Editions and optional field presence (Flink 2.2-migration)

Flink upgrades `protobuf-java` from 3.21.7 to 4.32.1 with a `parquet-protobuf` compatibility patch, supporting `edition = "2023"` and `edition = "2024"` alongside existing proto2 and proto3 schemas. Proto3 optional field presence can now be checked with `protobuf.read-default-values` disabled. [FLINK-38547](https://issues.apache.org/jira/browse/FLINK-38547)

### Ignoring CDC JSON parse errors preserves valid data (Flink 1.20.2)

This release fixes unexpected data loss when `ignore-parse-errors` is enabled for Debezium, Canal, Maxwell, or Ogg JSON. [FLINK-36549](https://issues.apache.org/jira/browse/FLINK-36549)

## Connector and companion project distributions

### Connector releases by Flink runtime (downloads-and-release-history)

Use the connector release that lists your Flink runtime minor. The compatibility ranges in this downloads listing extend through Flink 2.2.x. [Connector downloads](https://flink.apache.org/downloads/#apache-flink-connectors)

- **2.1.x and 2.2.x** — JDBC 4.1.0 and Kafka 5.0.0. Flink 2.2.x also lists HTTP 1.0.0.
- **2.0.x** — AWS 6.0.1, Elasticsearch 4.0.0, JDBC 4.0.0, and Kafka 4.0.1.
- **1.20.x** — AWS 5.1.0, Hive 3.0.0, JDBC 3.4.0, Kafka 3.4.0, and Pulsar 4.2.0.
- **1.19.x and 1.20.x** — Kudu 2.0.0, MongoDB 2.0.0, and Prometheus 1.0.0.
- **1.18.x through 1.20.x** — Elasticsearch 3.1.0.
- **1.18.x and 1.19.x** — Cassandra 3.2.0, Google Cloud Pub/Sub 3.1.0, HBase 4.0.0, and OpenSearch 1.2.0 or 2.0.0.
- **1.16.x and 1.17.x** — RabbitMQ 3.0.1.

### Flink CDC 3.6.0 binaries by runtime (downloads-and-release-history)

Choose `flink-cdc-3.6.0-1.20-bin.tar.gz` for Flink 1.20.x or `flink-cdc-3.6.0-2.2-bin.tar.gz` for Flink 2.2.x. For older runtimes, the listings cover 1.19.x and 1.20.x with CDC 3.3.0 through 3.5.0, 1.17.x through 1.20.x with CDC 3.2.1, and 1.16.x through 1.19.x with CDC 3.1.1. [CDC downloads](https://flink.apache.org/downloads/#apache-flink-cdc)

### Stateful Functions 3.3.0 runtime and local testing (downloads-and-release-history)

Stateful Functions 3.3.0 lists Flink 1.16.2 as its compatible runtime. Use `org.apache.flink:statefun-sdk:3.3.0` to develop Java functions and add `org.apache.flink:statefun-flink-harness:3.3.0` to run them locally in an IDE. [Stateful Functions downloads](https://flink.apache.org/downloads/#apache-flink-stateful-functions-330) [Maven dependencies](https://flink.apache.org/downloads/#apache-flink-stateful-functions-1)

### Flink ML runtime and Maven modules (downloads-and-release-history)

Flink ML 2.3.0 targets Flink 1.17.x, and Flink ML 2.2.0 targets Flink 1.15.x. In the `org.apache.flink` Maven group, use `flink-ml-lib` for built-in algorithms, `flink-ml-core` for custom algorithms, and add `flink-ml-iteration` for custom algorithms that require iteration. [Flink ML downloads](https://flink.apache.org/downloads/#apache-flink-ml) [Maven dependencies](https://flink.apache.org/downloads/#apache-flink-ml-1)

### CDC transforms can invoke AI models (Flink 2.0.0)

Flink CDC 3.3 supports invoking chat and embedding models from `Transform` expressions while processing database change events.

## Flink Agents runtimes and cross-language integration

### Flink 2.3 is the default distribution (Flink Agents 0.3.1)

Flink Agents 0.3.1 adds a distribution for Flink 2.3 and makes it the default. [#856](https://github.com/apache/flink-agents/pull/856)

### Flink Agents Java distribution JARs (downloads-and-release-history)

For Agents 0.3.1 on Flink 1.20, 2.0, 2.1, or 2.2, use `flink-agents-dist-flink-<major.minor>-0.3.1.jar` with the matching runtime, for example `flink-agents-dist-flink-2.2-0.3.1.jar`. Agents 0.2.1 publishes the same four runtime variants, and Agents 0.1.1 publishes `flink-agents-dist-0.1.1.jar` for Flink 1.20.x. [Agents downloads](https://flink.apache.org/downloads/#apache-flink-agents)

### Python 3.12 support (Flink Agents 0.3.0)

Flink Agents supports Python 3.12.

### Cross-language actions (Flink Agents 0.3.0)

A Python agent can run Java actions and a Java agent can run Python actions. Functions, `FunctionTool` instances, and events are unified across the runtimes.

### Asynchronous cross-language resources (Flink Agents 0.3.0)

Cross-language resources support asynchronous execution.

### Agent Skills (Flink Agents 0.3.0)

Both the Python and Java APIs support discovering and loading Agent Skills on demand, including their bundled prompts, tools, and resources.

### Python configuration access during worker startup (Flink Agents 0.3.1)

Using Python `AgentConfigOptions` during Pemja worker initialization no longer starts the PyFlink gateway. [#866](https://github.com/apache/flink-agents/issues/866)

### Java tool parameters may omit descriptions (Flink Agents 0.3.1)

Python can build a model from a Java tool schema when a parameter has no description. [#913](https://github.com/apache/flink-agents/issues/913)
