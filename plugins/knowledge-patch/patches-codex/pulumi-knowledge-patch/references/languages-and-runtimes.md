# Languages and Runtimes

## Runtime compatibility and toolchain migrations

### Node.js runtime compatibility (3.249.0-3.254.0)

The Node.js SDK requires Node.js 22 or later from 3.249.0 and supports pnpm 11 from 3.251.0. In 3.252.0, serialized function archives include dependency contents when using pnpm or symlinked workspace packages.

### Node.js and Go compatibility (3.160.0-3.181.0)

The Node.js SDK targets ES2020 from 3.163.0, supports Node.js 24 from 3.168.0, and requires at least Node.js 20 from 3.174.0. Generated Go programs target Go 1.23 from 3.160.0, and the Go SDK moves to Go 1.23 in 3.168.0.

### Node.js version pin in the early SDK (cli-changelog-part-004)

The 0.10.0 SDK requires Node.js 6.10.2 exactly. Version 0.11.3 lifts the pin and supports Node.js releases after 6.10.x that are Active LTS or Current.

### Python 3.14 support (3.199.0-3.214.0)

Python 3.14 support starts in 3.202.0. From 3.210.0, the SDK requires `grpcio>=1.75.1` on Python 3.14.

### Python interpreter compatibility (cli-changelog-part-002)

Python 3.12 support starts in 3.103.0, and 3.105.0 raises the minimum for the SDK and newly generated provider SDKs to Python 3.8. The SDK supports Python 3.13 from 3.137.0 and drops Python 3.8 support in 3.143.0.

### Python 3 migration and interpreter selection (cli-changelog-part-004)

Version 0.16.4 drops Python 2.7, requires Python 3.6 or later, and renames `pulumi.stack_output` to `pulumi.export`. Version 0.16.6 switches the launcher from `python` to `python3`, accepts `PULUMI_PYTHON_CMD` to select another executable, and stops installing dependencies by default when `pulumi new` creates a Python project.

### Go compatibility (3.214.1-3.228.0)

The Go Automation API supports Go 1.26 from 3.221.0. From 3.226.0, generated `go.mod` files target Go 1.25 for both programs and SDKs.

### Go compiler support (cli-changelog-part-001)

The Go SDK supports Go 1.27 from 3.260.0.

### Native Bun runtime (3.214.1-3.228.0)

Set `runtime: bun` to run a project or plugin under Bun from 3.226.0, which also adds debugger support. Version 3.227.0 bundles `pulumi-language-bun` and can run policy packs under Bun.

### Go imports for .NET code generation (3.214.1-3.228.0)

Version 3.220.0 deprecates `github.com/pulumi/pulumi/pkg/v3/codegen/dotnet`. Go callers of the .NET generator can migrate to `github.com/pulumi/pulumi-dotnet/pulumi-language-dotnet/v3/codegen`.

### Protobuf compatibility in Python (cli-changelog-part-001)

The Python SDK supports protobuf 6 from 3.219.0.

## Node.js modules, dependencies, and serialization

### Node.js module loading (3.182.0-3.198.0)

From 3.183.0, the Node.js runtime configures ESM automatically. Entrypoint resolution honors `package.json`’s `exports` from 3.184.0, and explicit Node.js `--import` or `--require` flags disable automatic ESM configuration from 3.186.0.

### Bun for Node.js dependencies (3.182.0-3.198.0)

From 3.187.0, Node.js projects can use Bun as their package manager.

### Node.js toolchain and mocks (3.229.0-3.248.0)

From 3.229.0, generated TypeScript config uses `nodenext` for `module` and `moduleResolution`, and the SDK accepts TypeScript 6 as a peer dependency. From 3.247.0, tests can retrieve registered resources from the Node.js mock monitor.

### Production-only Node.js dependency installation (3.249.0-3.254.0)

From 3.252.0, set the Node.js runtime option `production` to have `pulumi install` omit `devDependencies` with npm, pnpm, or Yarn.

```yaml
name: example
runtime:
  name: nodejs
  options:
    production: true
```

### Package manifests and local installs in Node.js projects (cli-changelog-part-001)

From 3.231.0, the Node.js runtime supports `package.yaml` when using pnpm. From 3.247.0, local SDKs can run their `postinstall` scripts under npm 12.

### Node.js toolchain selection during installation (cli-changelog-part-002)

Version 3.107.0 detects npm and Yarn workspaces and selects pnpm when it finds `pnpm-lock.yaml`. `pulumi install` detects pnpm workspaces from 3.121.0 and honors `.node-version` and `.nvmrc` from 3.131.0.

### TypeScript and ts-node dependencies (cli-changelog-part-002)

From 3.113.0, the Node.js SDK treats TypeScript and ts-node as optional peers and falls back to bundled versions. Declare TypeScript in the project’s dependencies or devDependencies if scripts need the `tsc` binary in `node_modules/.bin`.

### Switching to built-in TypeScript compilation (cli-changelog-part-004)

Upgrade both the CLI and `@pulumi/pulumi` to 0.15.0 to have `pulumi up` compile TypeScript on demand with or without a `tsconfig.json`. JavaScript takes precedence when both sources are present, so remove stale compiled output and obsolete `main`, `typings`, and build-script entries when migrating to direct TypeScript execution.

### Referencing imports from serialized functions (cli-changelog-part-004)

With 0.11.0, a deployed closure that needs a module at runtime should load it inside the function with `require()` or `await import()`, or capture a precomputed value. Version 0.15.0 supports capturing top-level imports and helpers defined in other files.

### Closure serialization on Node.js 25.2.0 (3.207.0)

The Node.js SDK supports closure serialization on Node.js 25.2.0.

### Multiple Node.js SDK versions in one program (cli-changelog-part-004)

From 0.12.0, a Node.js program can load multiple versions of `@pulumi/pulumi`, so its packages and their dependencies can declare SDK versions independently.

### Failing on Output-to-string coercion (cli-changelog-part-002)

From 3.99.0, set `PULUMI_ERROR_OUTPUT_STRING=1` to make the Node.js SDK throw when code tries to convert an `Output` to a string.

### Combining outputs with the Node.js iterable module (cli-changelog-part-004)

Version 0.16.4 adds an `iterable` module to `@pulumi/pulumi`. Its `toObject` and `groupBy` combinators assemble multiple `Output<T>` values into an object.

## Python tools, environments, and async execution

### Poetry and uv as Python toolchains (cli-changelog-part-002)

Poetry becomes a Python toolchain in 3.120.0. From 3.121.0, selecting Poetry can convert `requirements.txt` to `pyproject.toml`, and from 3.135.0 the runtime searches parent directories for `pyproject.toml` when using Poetry. The Python runtime adds uv in 3.139.0.

### Python tooling support with uv and Poetry (3.145.0)

With uv, the Python runtime can read `pulumi-plugin.json` and enumerate packages. Python dynamic providers work with both Poetry and uv.

### Python plugin virtual environments (3.145.0-3.159.0)

From 3.148.0, Python `RunPlugin` uses a virtual environment by default, and `pulumi package add` and `pulumi package link` honor the `virtualenv` runtime option. This release also supports pip 25.

### Python lockfile-aware toolchains (3.214.1-3.228.0)

From 3.226.0, the Python runtime reads Poetry and uv lockfiles to determine program dependencies. From 3.227.0, lockfile detection also informs which Python toolchain to use.

### Virtual environment paths with uv (3.255.0-3.258.0)

From 3.255.0, `UV_PROJECT_ENVIRONMENT` overrides the virtual environment path when Pulumi uses uv. For example, run `UV_PROJECT_ENVIRONMENT=.venv-infra pulumi install` in a project configured to use uv.

### Plugin discovery in uv workspaces (2026-09-pulumi-pulumi-release-notes)

From 3.264.0, Python plugin discovery uses the dependencies of the current uv workspace member.

### Installing Python plugins and policy packs with uv (2026-10-pulumi-pulumi-release-notes)

From 3.267.0, `pulumi install` supports uv-based Python plugins and policy packs whose `pyproject.toml` contains a `[build-system]` table.

### Native async Python entry points (3.249.0-3.254.0)

Use `pulumi.run` from 3.254.0 for a Python program with a natively awaited entry point that can return stack outputs.

### Inline async programs and asynchronous invokes in Python (cli-changelog-part-002)

From 3.104.0, Python Automation API inline programs can be async functions. The Python SDK adds `invoke_async` in 3.109.0.

### Dependency cycles in Python (cli-changelog-part-002)

From 3.95.0, the Python runtime raises `RuntimeError` when it detects a dependency cycle. Setting `PULUMI_ERROR_ON_DEPENDENCY_CYCLES=False` restores the previous behavior, which can hang on a cycle.

### Typed object keys in Python stack outputs (cli-changelog-part-001)

From 3.260.0, Python serializes typed object stack outputs using their wire-format property names, such as camelCase. Consumers of the exported object should read those keys.

## Generated SDK types, dependencies, and metadata

### Generated SDK compatibility (3.145.0-3.159.0)

Generated .NET provider SDKs return to targeting .NET 6 in 3.153.0. Version 3.157.0 raises the generated Node.js SDK's `@types/node` dependency from 14 to 18.

### Generated Node.js SDKs (3.182.0-3.198.0)

From 3.190.0, generated Node.js SDKs target ES2020, and generated local SDKs include TypeScript as a regular dependency.

### PEP 440 specifiers in generated Python SDKs (3.207.0)

Python SDK generation now accepts the full range of PEP 440 version specifiers for dependency constraints.

### Scalar provider-method results (3.160.0-3.181.0)

Node.js adds `callSingle` and Python adds SDK support for scalar provider-method results in 3.171.0, followed by Go in 3.172.0. From 3.174.0, Python SDK generation also handles non-object method results.

### Output-only generated functions (3.199.0-3.214.0)

From 3.214.0, provider SDK generation supports the `OutputStyleOnly` function flag, which emits only the output-style variant.

### Non-object function results (3.199.0-3.214.0)

Generated SDK functions support non-object return types in Python from 3.200.0 and in Go from 3.201.0. This applies to standalone function invokes.

### Plain resource method results (cli-changelog-part-002)

From 3.95.0, Go, Node.js, and Python SDK generation supports resource methods with `plain: true` outputs. These methods can return preconfigured explicit providers as plain values for use by callers.

### Generated Python union types (cli-changelog-part-001)

From 3.259.0, generated Python SDKs type constant properties as `Literal[value]`. The SDK resolves discriminated unions by tag from 3.260.0 and can match members without constant properties by their wire shape from 3.261.0. Generated Python output types preserve the union members for both scalar and sequence properties from 3.261.0.

### Generated Python objects as inputs (cli-changelog-part-001)

From 3.261.0, generated Python classes-and-dicts input types accept the corresponding generated output object type alongside the `Args` class and `TypedDict`. This lets you pass a resource's typed object output to a compatible resource input without a type checker error.

### Schema defaults on generated function inputs (cli-changelog-part-001)

From 3.260.0, generated Python and Node.js functions apply schema defaults to their inputs.

### Building Python SDKs with pyproject.toml (cli-changelog-part-002)

From 3.81.0, opting into `pyproject.toml` generation yields a standalone file that can be built with `python -m build .`. Generated SDKs using this option omit `setup.py`.

### Generated Python license metadata (2026-11-pulumi-pulumi-release-notes)

From 3.277.0, generated Python SDKs emit the license as an SPDX string in `pyproject.toml`.

## Go values, build behavior, and API migrations

### Go property iteration and secret checks (2026-11-pulumi-pulumi-release-notes)

In 3.278.0, `property.Map.All`, `property.Map.AllStable`, and `property.Array.All` return `iter.Seq2`. Iterate with `for key, value := range properties.AllStable() { fmt.Println(key, value) }`, and rename calls to `property.Value.Secret()` to `IsSecret()`.

### Go property values and paths (3.160.0-3.181.0)

Go's `property.Value` is immutable from 3.161.0, which also adds `property.Path` for representing paths into property values. From 3.168.0, use `property.Map.Delete` to remove a key.

### Nil property maps in Go (3.198.0)

`MarshalProperties` and `UnmarshalProperties` now return `nil` for `nil` inputs, preserving the distinction between absent and empty property maps across RPC conversion.

### Go input interface fields (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, the Go SDK can marshal outputs and immediately available values into fields typed as input interfaces such as `pulumi.StringInput`.

### Go output JSON marshaling (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, output resolution preserves unexported struct fields, so `JSONMarshal` supports custom marshalers that read them.

### Go logging migration (3.229.0-3.248.0)

With the switch to `slog` in 3.232.0, test a verbosity guard with `logging.V(level).Enabled()`.

### Moved Go helpers (3.249.0-3.254.0)

In 3.254.0, `RetrieveGitFolder` moves to the `gitutil` package and the template helpers move from `workspace` to `pkg/cmd/pulumi/templates`.

### Go build output path (cli-changelog-part-003)

From 3.39.0, the Go runtime compiles with `go build` by default. Set `PULUMI_GO_USE_RUN=true` to select `go run`. From 3.40.2, set `buildTarget` under the Go runtime options in `Pulumi.yaml` to write the compiled binary to a fixed location.

```yaml
name: example
runtime:
  name: go
  options:
    buildTarget: ./example-bin
```

### Prebuilt Go programs (2026-11-pulumi-pulumi-release-notes)

From 3.275.0, a prebuilt Go program can run on a host without the Go toolchain.

### Go Cloud API type aliases (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, the update status, update result, and API capability types in `apitype` are aliases of their Cloud SDK counterparts.

## Outputs and program introspection

### Deferred outputs in Go (3.145.0)

Go programs can create a deferred output before its backing output is available and resolve it later with that output. Go program generation also supports deferred outputs.

### SDK project and resource introspection (3.145.0-3.159.0)

From 3.153.0, .NET, Go, Java, Node.js, Python, and YAML programs can look up the project root. Starting in 3.158.0, Go and Python can also retrieve a resource's runtime name and type token.

### SDK resource and enum type metadata (3.160.0-3.181.0)

Python resource classes expose the static `pulumi_type` property from 3.163.0, and `pulumi.type_token` is available as a decorator from 3.165.0, with type-token decoration on resources and enums from 3.166.0. In Node.js, `pulumi.resourceName(resource)` and `pulumi.resourceType(resource)` retrieve the runtime name and type token from 3.165.0.

### Undecryptable stack-reference outputs (3.160.0-3.181.0)

From 3.171.0, a `StackReference` omits outputs that fail to decrypt. Code consuming those outputs should handle them as missing.

### Missing Python stack outputs (3.199.0-3.214.0)

From 3.208.0, an optional Python `StackReference` lookup treats a nonexistent output as missing instead of raising.

### Awaiting Go outputs in component providers (cli-changelog-part-003)

From 3.41.1, the Go SDK exposes `UnsafeAwaitOutput` for advanced cases such as a component provider that decides whether to create a child resource based on an output.

### Organization lookups in programs (cli-changelog-part-003)

Version 3.39.0 adds organization lookup to Node.js and Python, with the fallback string `"organization"` from 3.40.2. The same release adds `Deployment.OrganizationName` in .NET and `Context.Organization` in Go.

### .NET input collection initializers (cli-changelog-part-003)

From 3.21.0, `InputList<T>` and `InputMap<T>` initializers append values that implicitly convert to the collection type. For example, `new InputList<string> { "a", Output.Create("b"), new[] { "c", "d" } }` combines a literal, an output, and an array.

## Mocks, integration tests, and type checking

### Parameterized packages in Node.js tests (3.181.0)

Node.js programs can use parameterized packages when running under SDK mocks.

### Resources and exports in tests (3.182.0-3.198.0)

Go tests can retrieve registered resources from the mock monitor and inspect stack exports through `GetCurrentExportMap` from 3.195.0. Python tests can retrieve registered resources from the mock monitor from 3.198.0.

### Mocking resource transforms (cli-changelog-part-001)

From 3.260.0, SDK tests can mock transforms in Go, Node.js, and Python.

### Integration test runtimes and npm (cli-changelog-part-001)

`integration.ProgramTest` recognizes the `hcl` and `pcl` runtimes from 3.238.0 and can run Node.js tests with npm from 3.249.0.

### Python SDK type checking (2026-11-pulumi-pulumi-release-notes)

From 3.274.1, `pulumi.runtime.test` preserves decorated function argument types. Indexing a Python `Output` preserves its element type and checks the key type.
