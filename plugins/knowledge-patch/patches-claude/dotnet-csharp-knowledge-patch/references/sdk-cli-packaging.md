# SDK, CLI, Packaging, Testing, and Containers

## Restore, package feeds, and pruning

### Legacy NuGet restore input (`10.0-guides`)

`dotnet restore` drops support for `project.json`. Migrate those package references to an SDK-style project file.

### HTTP feeds in package commands (`10.0-guides`)

HTTP feed warnings are errors in `dotnet package list` and `dotnet package search`. Use an HTTPS feed URL to avoid those failures.

### Framework package pruning (`10.0`)

When a project targets .NET 10 or later, package pruning is enabled for all of its target frameworks. Framework-supplied packages can disappear from `.deps.json` and affected direct references get `PrivateAssets="all"` and `IncludeAssets="none"`. Set `<RestoreEnablePackagePruning>false</RestoreEnablePackagePruning>` to disable pruning.

### Minimum NuGet package publication age

Set a source's minimum package publication age with `--min-publish-age-hours` on `dotnet nuget add source` or `dotnet nuget update source`. For example, `dotnet nuget update source nuget.org --min-publish-age-hours 24` updates an existing source named `nuget.org`.

## CLI interaction, logs, schemas, and completions

### CLI log streams (`10.0-guides`)

`dotnet` sends logs unrelated to command results to stderr, and `dotnet watch` sends its logs there too. Capture stderr if scripts collect those logs.

### Interactive CLI defaults (`10.0`)

The CLI permits prompts by default in interactive terminals, including credential prompts. Pass `--interactive false` to disable prompting.

### CLI schema (`10.0`)

Run `dotnet clean --cli-schema` to obtain the command's argument, option, and subcommand definitions as JSON. The option also works on subcommands.

### Native shell completions (`10.0`)

Generate a native completion script with `dotnet completions script SHELL`. For example, add `dotnet completions script pwsh | Out-String | Invoke-Expression` to a PowerShell profile.

## SDK, IDE, workloads, and build execution

### SDKs that include runtime 10.0.11 (`10.0.11`)

SDK versions `10.0.400`, `10.0.303`, and `10.0.111` include runtime `10.0.11`.

### Visual Studio version on Windows (`10.0.11`)

The release recommends installing the latest update to Visual Studio 18.9 on Windows.

### Default workload configuration (`10.0-guides`)

The SDK defaults to workload sets mode. Scripts that depend on loose manifests must select that mode explicitly.

### Target framework constants in MSBuild evaluation (`10.0-guides`)

Target framework constants in `DefineConstants` are unavailable during project evaluation. Use target framework properties for evaluation-time conditions that previously tested those constants.

### .NET tasks under .NET Framework MSBuild (`10.0`)

Visual Studio 2026 and `msbuild.exe` can run .NET tasks out of process through `TaskHostFactory`. To keep tasks in process under `dotnet` MSBuild, use the factory only for `MSBuildRuntimeType` equal to `Full` and use the standard declaration for `Core`. Tasks that use a Host Object require in-process execution.

```xml
<UsingTask TaskName="MyTask" AssemblyFile="MyTask.dll" Runtime="NET" TaskFactory="TaskHostFactory" />
```

### CLI and build server defaults

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

The Native AOT CLI and MSBuild build server are enabled by default. Leaving `DOTNET_CLI_USE_MSBUILD_SERVER` unset allows the CLI to use the server.

### CLI telemetry export

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

CLI telemetry uses OpenTelemetry. Any standard `OTEL_EXPORTER_OTLP_*` environment variable activates the OTLP exporter.

## Tool packaging and execution

### Platform-specific tools and portable fallback (`10.0`)

`dotnet pack` can produce platform-specific tool packages that the CLI selects by runtime identifier. Include `<RuntimeIdentifiers>linux-x64;win-x64;any</RuntimeIdentifiers>` in the tool project to also ship a framework-dependent portable DLL for other platforms with a compatible runtime.

### One-shot tool version selection (`10.0`)

`dotnet tool exec dotnetsay@0.1.0 "Hello"` pins the package version for a one-shot invocation. Without a pin, the CLI uses the version from a nearby tool manifest when present and otherwise selects the latest version. It prompts before downloading a tool that is unavailable locally.

## File-based apps, formatting, and launch arguments

### Extensionless file-based apps (`10.0`)

An executable C# file can start with `#!/usr/bin/env dotnet` and run directly from the shell even when its filename has no `.cs` extension. For example, save the shebang and C# code to `hello`, run `chmod +x hello`, then invoke `./hello`.

### File-based app directive values and metadata

The .NET 11 SDK supports quoted `#:property` values. It also supports appending `Name=Value` item metadata to `#:package`, `#:project`, and `#:ref` directives.

```csharp
#:property AssemblyTitle="Sample App"
#:package Newtonsoft.Json@13.0.3 PrivateAssets=all
System.Console.WriteLine("Hello");
```

The .NET 10 SDK disallows double quotes in file-level directives (`10.0-guides`). Use an unquoted value for a property such as `TargetFramework`.

```csharp
#:property TargetFramework=net10.0
System.Console.WriteLine("Hello");
```

### File-based app includes

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Add `#:include` directives to the entry file to include additional C# source files or reference compiled DLLs. For example, with `Helpers.cs` and `libs/MyLib.dll` relative to the entry file, use these directives.

```csharp
#:include ./Helpers.cs
#:include ./libs/MyLib.dll
System.Console.WriteLine("Hello");
```

### Formatting file-based apps

`dotnet format` supports file-based apps.

### Folder-mode editor configuration

In folder mode, `dotnet format` discovers `.editorconfig` files only in ancestor directories of the files included in the run.

### MSBuild properties in launch-profile arguments

`dotnet run` expands MSBuild properties in the launch profile's `commandLineArgs` value. For example, set it to `"--mode $(Configuration)"` to pass the build configuration to the app.

## Solution filters and watch workflows

### Solution-filter editing

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Use `dotnet sln` to create and edit `.slnf` solution filters.

### Watch workflows

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`dotnet watch` integrates with Aspire app hosts, recovers automatically from crashes, and supports device selection for MAUI and mobile projects.

### Browser refresh for static Blazor pages

`dotnet watch` automatically refreshes the browser for statically server-rendered Blazor pages that use WebAssembly or Auto interactivity.

## Test execution, templates, and coverage

### Native code coverage (`10.0-guides`)

`EnableDynamicNativeInstrumentation` now defaults to `false`. Set it to `true` in the coverage configuration if the run needs dynamic native instrumentation.

### Test run controls

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`dotnet test` supports run-level `--timeout` and `--maximum-failed-tests` limits, `--use-current-runtime`, and runner selection through `DOTNET_TEST_RUNNER`.

### Test discovery and project selection

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`dotnet test` accepts traversal projects and exclusion patterns in `--test-modules`. `--list-tests` supports JSON output.

### Test template runner selection

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

The built-in xUnit v3 template defaults to Microsoft.Testing.Platform. The NUnit template can opt in through `--test-runner`.

### Device and desktop platform tests

`dotnet test` runs Android, iOS, macOS, and Mac Catalyst test projects with device selection. Create these projects using the `androidtest`, `iostest`, `macostest`, and `maccatalysttest` templates.

### Per-module test results

Use `dotnet test --results-directory-layout per-module` to organize test artifacts by module.

## Container publishing

### Console container publishing (`10.0`)

Console projects can run `dotnet publish /t:PublishContainer` with container support enabled by default. To override format selection based on the base image and target architectures, set `<ContainerImageFormat>OCI</ContainerImageFormat>` or use `Docker` as the value.

### Local container runtimes

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

SDK container publishing checks `wslc` on Windows and `container` on macOS before Docker and Podman. Podman supports multi-architecture builds through SDK container publishing.

### Reproducible container image digests

Set `SOURCE_DATE_EPOCH` when publishing containers with the SDK to produce reproducible image digests.
