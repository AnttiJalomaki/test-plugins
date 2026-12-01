# CLI, Wrapper, Tooling API, and Platforms

## Security and distribution verification

### Gradle 9.8 security update (2026-10-gradle-gradle-release-notes)

Upgrade from Gradle 9.8.0 to at least 9.8.1 for fixes to unauthenticated deserialization in worker-to-daemon and client-to-daemon communication. Gradle 9.8.1 also fixes repository disabling when an SSL connection cannot be established. [Gradle 9.8.1 release](https://github.com/gradle/gradle/releases/tag/v9.8.1)

### Distribution ZIP signatures (9.3.0)

Every distribution ZIP now has a detached ASCII-armored PGP signature (`.asc`) alongside its `.sha256` checksum. Use the published signing key to verify the downloaded ZIP against its signature. [Gradle signing keys](https://gradle.org/keys/)

## Version selection and Wrapper downloads

### Semantic Versioning and compatibility (9.0.0)

Gradle uses `MAJOR.MINOR.PATCH` from 9.0.0 onward. Version parsers that also consume older releases or their backports still need to accept legacy identifiers such as `8.5`. Internal APIs and `@Incubating` features can change in minor releases.

### Major-version release lookup (9.0.0)

Release automation can query Gradle’s version service for all versions on a major line.

```sh
curl https://services.gradle.org/versions/9
```

### Partial Wrapper versions (9.0.0-update-2)

Run the `wrapper` task with Gradle 9.0.0 or later to resolve a partial version to the latest release on that line. A major version selects across minor and patch releases, and a major-minor version selects within that minor line.

```sh
./gradlew wrapper --gradle-version=9
./gradlew wrapper --gradle-version=9.1
```

The `--gradle-version` option also accepts the `milestone` label.

### Wrapper settings on upgrade (2026-11-gradle-gradle-release-notes)

Starting with Gradle 9.9, the `wrapper` task preserves existing Wrapper settings when updating the Gradle version.

### Wrapper download authentication (9.4.0)

The Wrapper accepts Bearer tokens from system properties for distribution downloads and gives them precedence over Basic credentials. Both authentication methods support host-specific credentials.

### Wrapper download retries (9.5.0)

Distribution download retries are disabled by default. In `gradle/wrapper/gradle-wrapper.properties`, set `retries` to the maximum number of retry attempts and `retryBackOffMs` to the initial delay in milliseconds. The delay doubles on successive failures.

```properties
retries=3
retryBackOffMs=1000
```

### Stable Wrapper network timeout API (9.6.0)

`Wrapper.getNetworkTimeout()` is now stable and covered by Gradle's backward compatibility policy.

### Gradle source downloads from mirrors (9.4.1)

Gradle 9.4.1 fixes the hardcoded `services.gradle.org` URL in `SourceDistributionProvider` that could send Gradle source downloads to the public host in builds using a distribution mirror. [Gradle issue #27863](https://github.com/gradle/gradle/issues/27863)

## Console and invocation controls

### Non-interactive execution (9.6.0)

Pass `--non-interactive` to disable all interactive console prompts in CI or scripts.

```sh
./gradlew build --non-interactive
```

### Persistent non-interactive mode (9.6.1)

Set `org.gradle.console.interactive=false` in `gradle.properties` to disable interactive console prompts for builds that use that file. [Gradle issue #38270](https://github.com/gradle/gradle/issues/38270)

```properties
org.gradle.console.interactive=false
```

### Colored plain console (9.1.0)

Run `./gradlew build --console=colored` for plain logs with color highlighting.

### `NO_COLOR` support (9.6.0)

Set `NO_COLOR` to any non-empty value to suppress console colors while retaining other styling and rich console features such as progress bars.

```sh
NO_COLOR=1 ./gradlew build
```

### Build Scan server from the command line (9.5.0)

Pass `--develocity-url` to publish a Build Scan to a specified Develocity server for that invocation.

```sh
./gradlew --develocity-url https://develocity.example.com build
```

### Composite build dry runs (9.1.0)

`--dry-run` now skips scheduled tasks in included builds. Included builds can still run tasks as part of configuration.

### Target directory for `gradle init` (9.5.0)

Pass `--into` to initialize a project in a target directory. Gradle creates the directory if needed.

```sh
gradle init --type java-application --into my-new-project
```

## Task and project diagnostics

### Task graph inspection

(9.1.0) Run `./gradlew build --task-graph` to print a dependency tree and skip task execution. This incubating option identifies disabled tasks, finalizers, and tasks from included builds.

(9.4.0) `--task-graph` is now stable and covered by Gradle's backward compatibility policy.

### Project directories in the `projects` report (9.1.0)

Run `./gradlew projects` to see the root project directory and how subproject paths map to directories relative to that root, including subprojects with custom locations.

### Task provenance (9.5.0)

`help --task` shows the build script, settings script, or plugin that registered the task. Use `tasks --provenance` to see registration sources in the task list. Gradle also includes provenance in task failure messages where the failure is outside verification.

```sh
./gradlew help --task assemble
./gradlew tasks --provenance
```

### Integer task options (7.6.5)

Declare a command-line task option on a `Property<Integer>` getter. With the declaration below, pass the value as `./gradlew retryJob --retry-count=3`.

```java
@Option(option = "retry-count", description = "Maximum retry count")
public abstract Property<Integer> getRetryCount();
```

### Circular `shouldRunAfter` constraints (9.2.1)

Circular `shouldRunAfter` task ordering constraints no longer cause an `ArrayIndexOutOfBoundsException`. [Gradle issue #35522](https://github.com/gradle/gradle/issues/35522)

### Project report lifecycle (9.4.1)

Gradle 9.4.1 fixes the `Incorrect lifecycle state` failure that could occur when running `./gradlew projects`. [Gradle issue #37045](https://github.com/gradle/gradle/issues/37045)

### Terminal progress after interruption (9.4.1)

Gradle clears the native terminal progress bar when interrupted with `SIGINT`. [Gradle issue #37022](https://github.com/gradle/gradle/issues/37022)

## Daemon operation and platform compatibility

### Daemon JVM mismatch diagnostics (9.5.0)

Run the build with `--info` to see why Gradle rejected an existing daemon with an incompatible JVM. The log shows the requested and actual JVM contexts.

### Daemon bind address (9.5.0)

Set `GRADLE_DAEMON_BIND_ADDRESS` to bypass address auto-detection for client-to-daemon and daemon-to-daemon communication.

```sh
GRADLE_DAEMON_BIND_ADDRESS=192.168.1.10 ./gradlew build
```

### Daemon log retention (9.4.0)

On shutdown, the daemon automatically deletes daemon logs older than 14 days.

### Windows on ARM (9.2.0)

Gradle supports running builds on Windows ARM64 (AArch64), including in virtual machines. Both the default console mode and `--console=rich` use plain output on this platform.

### Startup on `arm32v7`, `ppc64le`, and `s390x` (9.2.1)

Gradle 9.2.1 restores startup on these architectures after a console regression in 9.2.0. [Gradle issue #35521](https://github.com/gradle/gradle/issues/35521)

### File watching with a custom project cache (9.7.1)

File system watching works with `--project-cache-dir` or `org.gradle.projectcachedir`, even when the cache directory is on a file system that cannot be watched.

```sh
./gradlew build --watch-fs --project-cache-dir /custom/path
```

### Out-of-memory regression after upgrading (9.5.1)

Gradle 9.5.1 fixes an out-of-memory regression that could affect builds upgraded from 9.4.1 to 9.5.0. [Gradle issue #37753](https://github.com/gradle/gradle/issues/37753)

## Tooling API clients and models

### Tooling API native access on Java 24 (8.14)

Enable native access at startup in the JVM hosting the Tooling API client when it runs on Java 24. The client uses JNI.

### Stable Tooling API streamed values (8.13.0)

The asynchronous build-action API is now stable. Register a `StreamedValueListener` through `BuildActionExecuter.setStreamedValueListener(...)` on the client and call `BuildController.send(Object)` in the build action.

### Isolated Tooling API build system properties (7.6.5)

`LongRunningOperation.withSystemProperties(Map)` supplies an isolated set of system properties to the build. Use it when the Tooling API client runs in a JVM with unrelated settings.

### Gradle DSL base-script model (8.14)

The `GradleDslBaseScriptModel` is available on the 8.14 line starting with 8.14.4.

### Independent Tooling API parallelism (9.4.0)

Set `org.gradle.tooling.parallel` in `gradle.properties` to control Tooling API actions such as IDE sync independently of task execution. When unset, it takes the value of `org.gradle.parallel`.

```properties
org.gradle.tooling.parallel=true
org.gradle.parallel=false
```

### Tooling API version and help output (9.4.0)

`BuildEnvironment.getVersionInfo()` returns the exact `gradle --version` text without starting a daemon. The new `org.gradle.tooling.model.build.Help` model returns the `gradle --help` text through `getRenderedText()`.

```java
String version = connection.getModel(BuildEnvironment.class).getVersionInfo();
String help = connection.getModel(Help.class).getRenderedText();
```

### Resilient Tooling API sync (9.7.1)

Use the incubating `BuildController.fetch(...)` to retrieve available tooling models with structured failures. A failing sync can still deliver discovered projects, resolved Kotlin DSL script classpaths and imports, and models for healthy included builds or `buildSrc` to intermediate result handlers before reporting the operation as failed.

### Relative project directories in the Tooling API (9.5.1)

Tooling API clients can use relative project directory paths again in Gradle 9.5.1. [Gradle issue #37797](https://github.com/gradle/gradle/issues/37797)
