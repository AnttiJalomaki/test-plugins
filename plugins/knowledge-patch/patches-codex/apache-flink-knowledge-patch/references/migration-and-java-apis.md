# Migration and Java APIs

## Configuration and command migration

### Clusters and job submissions require `config.yaml` (Flink 2.0-migration)

Flink removes the legacy `flink-conf.yaml` parser. Use the migration tool to convert an existing file to standard YAML in `config.yaml`. [Configuration migration tool](https://nightlies.apache.org/flink/flink-docs-release-2.0/zh/docs/deployment/config/#migration-tool)

### Java configuration uses typed options (Flink 2.0-migration)

Use `configuration.get(option)` and `configuration.set(option, value)` with a `ConfigOption<T>` in place of accessors such as `getInteger()` and `setLong()`. Direct execution environment setters such as `setRestartStrategy(...)` and `setStateBackend(...)` were removed in favor of configuration options.

### Legacy state, shuffle, and SQL settings are removed (Flink 2.0-migration)

Remove legacy keys such as `state.backend.type`, `state.backend.forst.remote-dir`, and `state.backend.rocksdb.checkpointdir` from migration configs. Flink also removes the `taskmanager.network.hybrid-shuffle.enable-new-mode`, `table.exec.legacy-transformation-uids`, and `table.exec.topn-cache-size` settings.

### SQL Client submits updates from a file (Flink 2.0-migration)

`sql-client.sh` removes `-u` and `--update`. Put the update statement in a SQL file and submit it with `sql-client.sh -f update.sql`.

## Java runtime and DataStream APIs

### Java 11 is the minimum and Java 17 is the default (Flink 2.0.0)

Flink switches the default and recommended Java version from 11 to 17 for Docker images and source builds. Java 21 is officially supported, and support for Java 8 ends.

### Rich functions use `OpenContext` and direct runtime accessors (Flink 2.0-migration)

Override `open(OpenContext)` when initializing a `RichFunction`. `RuntimeContext.getExecutionConfig()` was removed, so call `createSerializer(...)`, `getGlobalJobParameters()`, or `isObjectReuseEnabled()` on the runtime context itself.

### Runtime context drops flat task and job getters (Flink 2.0.0)

`RuntimeContext` removes `getJobId()`, `getTaskName()`, `getTaskNameWithSubtasks()`, `getIndexOfThisSubtask()`, `getAttemptNumber()`, `getNumberOfParallelSubtasks()`, and `getMaxNumberOfParallelSubtasks()`.

### Windowed joins and co-groups use `apply(...)` (Flink 2.0.0)

Replace `with(...)` on windowed DataStream joins and co-groups with `apply(...)`. The `apply(...)` overloads return `SingleOutputStreamOperator<T>`.

### Stream time-characteristic setters and getters are removed (Flink 2.0.0)

`StreamExecutionEnvironment` drops `setStreamTimeCharacteristic(...)` and `getStreamTimeCharacteristic()`. The `TimeCharacteristic` enum is also removed.

### DataStream keying drops positional and named field overloads (Flink 2.0.0)

`DataStream.keyBy(...)` drops the `int[]` and `String[]` overloads. Use a key selector to extract the key from each record.

### Java parameter utilities leave the `api.java.utils` package (Flink 2.0-migration)

The old `org.apache.flink.api.java.utils.ParameterTool` and `org.apache.flink.api.java.utils.MultipleParameterTool` classes are removed.

### Custom window assigners use a parameterless default trigger (Flink 2.0-migration)

Implement `WindowAssigner.getDefaultTrigger()` without an execution environment parameter. The old `Time` overloads for window sizes, session gaps, and allowed lateness were removed.

### DataStream API V2 is experimental (Flink 2.0.0)

The 2.0 release includes partitioning, process functions, state, timers, watermarks, and window and join extensions in DataStream API V2. Treat the API as experimental when choosing an API for a new job.

### DataStream API V2 state lookup returns state directly (Flink 2.0-migration)

`StateManager.getState(declaration)` returns the state object directly. Value, list, map, reducing, and aggregating state use `org.apache.flink.api.common.state.v2` types, while broadcast state uses `org.apache.flink.api.common.state.BroadcastState`.

### Async timeout callbacks avoid unintended retries (Flink 2.0.1)

Flink fixes a case where an async function's timeout callback could trigger an unintended retry. [FLINK-38082](https://issues.apache.org/jira/browse/FLINK-38082)

## Serialization and state API migration

### Collection serializers and Kryo change (Flink 2.0-migration)

Built-in serializers for `Map`, `List`, and `Set` are enabled by default, and Kryo moves to 5.6. Check that saved state from 1.x restores in 2.x before relying on it for an upgrade.

### Serializer implementations use `SerializerConfig` and snapshots (Flink 2.0-migration)

Implement `TypeInformation.createSerializer(SerializerConfig)`. Implement `TypeSerializerSnapshot.resolveSchemaCompatibility(TypeSerializerSnapshot<T> oldSnapshot)` to compare against the previous snapshot.

### Serializer registration drops legacy methods and keys (Flink 2.0.0)

`ExecutionConfig` and `StreamExecutionEnvironment` remove their legacy class and Kryo serializer registration methods. The `pipeline.default-kryo-serializers`, `pipeline.registered-kryo-types`, and `pipeline.registered-pojo-types` configuration keys are also removed.

### Checkpoint storage and externalized checkpoint settings move to configuration (Flink 2.0.0)

`CheckpointConfig` drops its `setCheckpointStorage(...)`, `enableExternalizedCheckpoints(...)`, and `setExternalizedCheckpointCleanup(...)` methods. Use typed checkpointing options when configuring storage and externalized checkpoint retention.

### State Processor API removes raw string operator UID overloads (Flink 2.0-migration)

`SavepointReader` drops the string operator UID overloads for reading broadcast, keyed, list, and union state. `SavepointWriter.withOperator(...)` and `removeOperator(...)` also drop their string UID overloads.

## Source, sink, and output format implementations

### Sink V2 writers receive `WriterInitContext` (Flink 2.0-migration)

Implement `Sink.createWriter(WriterInitContext)` for Sink V2. The old `Sink.InitContext` overload and the `StatefulSink` and `TwoPhaseCommittingSink` interfaces are removed.

### Output formats receive lifecycle contexts (Flink 2.0-migration)

Implement `OutputFormat.open(OutputFormat.InitializationContext)` and `FinalizeOnMaster.finalizeGlobal(FinalizeOnMaster.FinalizationContext)` in place of their integer-argument overloads.

### Table connector providers require context and type information (Flink 2.0-migration)

`DataStreamScanProvider.produceDataStream(...)` and `DataStreamSinkProvider.consumeDataStream(...)` now take `ProviderContext` as their first argument. Implement projection pushdown through `applyProjection(int[][], DataType)` and supply the produced data type.

### Source readers drop queue-taking constructors (Flink 2.0-migration)

The constructors that accept a `FutureCompletingBlockingQueue` were removed from `SourceReaderBase`, `SingleThreadMultiplexSourceReaderBase`, `SplitFetcherManager`, and `SingleThreadFetcherManager`.

### File sources drop the legacy record format (Flink 2.0.0)

`FileRecordFormat` and `FileSource.forRecordFileFormat(...)` are removed. Several common legacy row schemas are also gone, including `JsonRowSerializationSchema`, `JsonRowDeserializationSchema`, `CsvRowSerializationSchema`, `CsvRowDeserializationSchema`, and `AvroRowDeserializationSchema`.

### Sink context drops empty target-column arrays (Flink 1.20.1)

Flink no longer returns a zero-length array from `DynamicTableSink.Context.getTargetColumns()` when connectors inspect the target columns of an insert.

## Table API metadata and catalogs

### `OverWindow.getPreceding()` returns an optional expression (Flink 2.0.0)

Table API code inspecting an over window receives an `Optional<Expression>` from `getPreceding()` and must handle an absent bound.

### Catalog table creation and serialization drop legacy methods (Flink 2.0.0)

`CatalogTable` removes the positional `of(Schema, String, List<String>, Map<String, String>)` factory and its overload with a final `Long` argument. It also removes `CatalogTable.toProperties()`.

### Primary-key positions index physical columns (Flink 1.20.2)

`ResolvedSchema.getPrimaryKeyIndexes()` computes column positions against the physical schema. [FLINK-37557](https://issues.apache.org/jira/browse/FLINK-37557)

### SQL column lists map to `DescriptorType` (Flink 2.1.1)

Flink converts the planner's `COLUMN_LIST` type to `DescriptorType` when producing a Flink logical type. Extensions that inspect column-list argument types can handle them as `DescriptorType`. [FLINK-38149](https://issues.apache.org/jira/browse/FLINK-38149)

### Read column types from `ResolvedSchema` (Flink 2.1.2)

Reading the type of a column obtained from `ResolvedSchema` works in cases that previously reported `Method getDataType does not exist`. [FLINK-39242](https://issues.apache.org/jira/browse/FLINK-39242)

## Flink Agents API migration and stability

### Flink Agents 0.3.0 API and configuration stability (release-announcements)

Flink Agents 0.3.0 is a preview release. Its APIs and configuration options are experimental and may change incompatibly in later releases. [Flink Agents 0.3.0 announcement](https://flink.apache.org/2026/06/19/apache-flink-agents-0.3.0-release-announcement/)

### Action listeners use event type strings (Flink Agents 0.3.0)

In Java, replace `@Action(listenEvents = {InputEvent.class})` with `@Action(listenEventTypes = {InputEvent.EVENT_TYPE})`. In Python, replace `@action(InputEvent)` with `@action(InputEvent.EVENT_TYPE)`.

### Chat calls separate prompt arguments from model parameters (Flink Agents 0.3.0)

Replace `chat(messages, params)` with `chat(messages, promptArgs, modelParams)` in Java, and `chat(messages, **kwargs)` with `chat(messages, prompt_args, **kwargs)` in Python. The connection-layer parameter is now named `modelParams`.

### `ChatModelSetup` requires a model name (Flink Agents 0.3.0)

Set an explicit model name in any chat model setup that previously relied on the default.
