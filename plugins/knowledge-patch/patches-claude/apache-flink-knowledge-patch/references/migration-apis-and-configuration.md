# Migration, APIs, and Configuration

## Configuration and submission changes

### Clusters and job submissions require `config.yaml` (2.0-migration)

Flink removes the legacy `flink-conf.yaml` parser. Use the migration tool to convert an existing file to standard YAML in `config.yaml`. [Configuration migration tool](https://nightlies.apache.org/flink/flink-docs-release-2.0/zh/docs/deployment/config/#migration-tool)

### Java configuration uses typed options (2.0-migration)

Use `configuration.get(option)` and `configuration.set(option, value)` with a `ConfigOption<T>` in place of accessors such as `getInteger()` and `setLong()`. Direct execution environment setters such as `setRestartStrategy(...)` and `setStateBackend(...)` were removed in favor of configuration options.

### Legacy state, shuffle, and SQL settings are removed (2.0-migration)

Remove legacy keys such as `state.backend.type`, `state.backend.forst.remote-dir`, and `state.backend.rocksdb.checkpointdir` from migration configs. Flink also removes the `taskmanager.network.hybrid-shuffle.enable-new-mode`, `table.exec.legacy-transformation-uids`, and `table.exec.topn-cache-size` settings.

### Application mode replaces per-job deployment (2.0-migration)

Per-job deployment is removed and SQL Gateway can submit SQL jobs in application mode. For Kubernetes application submissions, replace `flink run-application` with `flink run -t kubernetes-application`.

### SQL Client submits updates from a file (2.0-migration)

`sql-client.sh` removes `-u` and `--update`. Put the update statement in a SQL file and submit it with `sql-client.sh -f update.sql`.

## Java lifecycle and runtime context

### Rich functions use `OpenContext` and direct runtime accessors (2.0-migration)

Override `open(OpenContext)` when initializing a `RichFunction`. `RuntimeContext.getExecutionConfig()` was removed, so call `createSerializer(...)`, `getGlobalJobParameters()`, or `isObjectReuseEnabled()` on the runtime context itself.

### Runtime context drops flat task and job getters (2.0.0)

`RuntimeContext` removes `getJobId()`, `getTaskName()`, `getTaskNameWithSubtasks()`, `getIndexOfThisSubtask()`, `getAttemptNumber()`, `getNumberOfParallelSubtasks()`, and `getMaxNumberOfParallelSubtasks()`.

### Java parameter utilities leave the `api.java.utils` package (2.0-migration)

The old `org.apache.flink.api.java.utils.ParameterTool` and `org.apache.flink.api.java.utils.MultipleParameterTool` classes are removed.

### Output formats receive lifecycle contexts (2.0-migration)

Implement `OutputFormat.open(OutputFormat.InitializationContext)` and `FinalizeOnMaster.finalizeGlobal(FinalizeOnMaster.FinalizationContext)` in place of their integer-argument overloads.

## Serialization and saved-state compatibility

### Collection serializers and Kryo change (2.0-migration)

Built-in serializers for `Map`, `List`, and `Set` are enabled by default, and Kryo moves to 5.6. Check that saved state from 1.x restores in 2.x before relying on it for an upgrade.

### Serializer implementations use `SerializerConfig` and snapshots (2.0-migration)

Implement `TypeInformation.createSerializer(SerializerConfig)`. Implement `TypeSerializerSnapshot.resolveSchemaCompatibility(TypeSerializerSnapshot<T> oldSnapshot)` to compare against the previous snapshot.

### Serializer registration drops legacy methods and keys (2.0.0)

`ExecutionConfig` and `StreamExecutionEnvironment` remove their legacy class and Kryo serializer registration methods. The `pipeline.default-kryo-serializers`, `pipeline.registered-kryo-types`, and `pipeline.registered-pojo-types` configuration keys are also removed.

## DataStream APIs, windows, and watermarks

### DataStream API V2 is experimental (2.0.0)

The 2.0 release includes partitioning, process functions, state, timers, watermarks, and window and join extensions in DataStream API V2. Treat the API as experimental when choosing an API for a new job.

### DataStream API V2 state lookup returns state directly (2.0-migration)

`StateManager.getState(declaration)` returns the state object directly. Value, list, map, reducing, and aggregating state use `org.apache.flink.api.common.state.v2` types, while broadcast state uses `org.apache.flink.api.common.state.BroadcastState`.

### DataStream keying drops positional and named field overloads (2.0.0)

`DataStream.keyBy(...)` drops the `int[]` and `String[]` overloads. Use a key selector to extract the key from each record.

### Windowed joins and co-groups use `apply(...)` (2.0.0)

Replace `with(...)` on windowed DataStream joins and co-groups with `apply(...)`. The `apply(...)` overloads return `SingleOutputStreamOperator<T>`.

### Stream time-characteristic setters and getters are removed (2.0.0)

`StreamExecutionEnvironment` drops `setStreamTimeCharacteristic(...)` and `getStreamTimeCharacteristic()`. The `TimeCharacteristic` enum is also removed.

### Custom window assigners use a parameterless default trigger (2.0-migration)

Implement `WindowAssigner.getDefaultTrigger()` without an execution environment parameter. The old `Time` overloads for window sizes, session gaps, and allowed lateness were removed.

### Custom watermark generators can use the input activity clock (2.0-migration)

`WatermarkGeneratorSupplier.Context.getInputActivityClock()` exposes the clock for measuring input activity. The two-argument `WatermarksWithIdleness(generator, timeout)` constructor was removed.

### DataStream process functions support asynchronous state (2.0.1)

DataStream jobs can use asynchronous state access in `process()` operators. [FLINK-37623](https://issues.apache.org/jira/browse/FLINK-37623)

### Async timeout callbacks avoid unintended retries (2.0.1)

Flink fixes a case where an async function's timeout callback could trigger an unintended retry. [FLINK-38082](https://issues.apache.org/jira/browse/FLINK-38082)

## Checkpoint, State Processor, and Table API changes

### Checkpoint storage and externalized checkpoint settings move to configuration (2.0.0)

`CheckpointConfig` drops its `setCheckpointStorage(...)`, `enableExternalizedCheckpoints(...)`, and `setExternalizedCheckpointCleanup(...)` methods. Use typed checkpointing options when configuring storage and externalized checkpoint retention.

### State Processor API removes raw string operator UID overloads (2.0-migration)

`SavepointReader` drops the string operator UID overloads for reading broadcast, keyed, list, and union state. `SavepointWriter.withOperator(...)` and `removeOperator(...)` also drop their string UID overloads.

### `OverWindow.getPreceding()` returns an optional expression (2.0.0)

Table API code inspecting an over window receives an `Optional<Expression>` from `getPreceding()` and must handle an absent bound.

### Catalog table creation and serialization drop legacy methods (2.0.0)

`CatalogTable` removes the positional `of(Schema, String, List<String>, Map<String, String>)` factory and its overload with a final `Long` argument. It also removes `CatalogTable.toProperties()`.

## Flink Agents API and declaration migration

### Flink Agents 0.3.0 API and configuration stability

Flink Agents 0.3.0 is a preview release. Its APIs and configuration options are experimental and may change incompatibly in later releases. [Flink Agents 0.3.0 announcement](https://flink.apache.org/2026/06/19/apache-flink-agents-0.3.0-release-announcement/)

### Action listeners use event type strings (Flink Agents 0.3.0)

In Java, replace `@Action(listenEvents = {InputEvent.class})` with `@Action(listenEventTypes = {InputEvent.EVENT_TYPE})`. In Python, replace `@action(InputEvent)` with `@action(InputEvent.EVENT_TYPE)`.

### Chat calls separate prompt arguments from model parameters (Flink Agents 0.3.0)

Replace `chat(messages, params)` with `chat(messages, promptArgs, modelParams)` in Java, and `chat(messages, **kwargs)` with `chat(messages, prompt_args, **kwargs)` in Python. The connection-layer parameter is now named `modelParams`.

### `ChatModelSetup` requires a model name (Flink Agents 0.3.0)

Set an explicit model name in any chat model setup that previously relied on the default.

### YAML agent declarations (Flink Agents 0.3.0)

Python and Java agents can declare chat model connections, prompts, tools, and vector stores in YAML and reference action functions implemented in code. The published JSON Schema enables editor validation and autocompletion. [YAML schema](https://github.com/apache/flink-agents/blob/release-0.3/docs/yaml-schema.json)
