# CLI, Testing, and Bundles

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## Bundle roots, paths, and signatures

### Local bundle roots and descriptor placement

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 roots a local bundle directory at the directory containing its exact `.manifest` file, even when it is below the path passed to OPA. Files above that directory are excluded, with warnings from `opa build` and `opa sign`.

For local tarballs, put `.manifest`, `.signatures.json`, and `patch.json` at the archive root. The bundle plugin still loads HTTP and OCI bundles and their persisted copies with misplaced descriptors, logging a warning at each load. Rebuild affected bundles with `opa build -b ./bundle`, using the extracted manifest directory, before a future release rejects them.

### Bundle signature paths

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 records file paths in `.signatures.json` relative to the bundle root, using `/` separators on every platform. Re-sign directory bundles signed with older versions of `opa sign` or `opa build -b` and update `--exclude-files-verify` patterns to match the new paths.

### Building and signing multiple bundles

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

When `opa build -b` merges bundles in OPA 1.23.0, it places each input's files under its supplied path and writes a new root manifest. Leading `..` segments become the directory names they refer to, and two bundles mapped to the same output path cause the build to fail.

`opa sign` with multiple bundle paths uses the same path prefixes. Sign the merged build separately so its new manifest is covered.

### Snapshot signatures and unsigned delta bundles

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

In OPA 1.21.3, a bundle or discovery `signing` block requires a signature on snapshot bundles. `signing.keyid` selects the verification key, and OPA warns at startup about bundles configured with top-level `keys` alone.

OPA 1.21.3 rejects delta bundles by default when signature verification is enabled. To keep accepting unsigned deltas, set `bundles.<name>.signing.allow_unsigned_delta_bundles` or `discovery.signing.allow_unsigned_delta_bundles` to `true`. Snapshot bundles still require signatures.

### Bundle signature filenames

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 requires the exact basename `.signatures.json` at any directory depth and rejects bundles with multiple such files. Re-sign affected bundles with 1.22.0 or later so the signature also covers ordinary files whose names end in `signatures.json`.

### Canonical signing of YAML data

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 canonicalizes `data.yml` for bundle signatures.

### Wasm module paths in bundle manifests

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 resolves manifest Wasm paths relative to the bundle base directory.

### Generated bundle manifests

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

Set `"generated": true` in the OPA 1.23.0 bundle manifest to load generated policies without source locations while retaining annotations.

```json
{"roots": ["authz"], "generated": true}
```

## Optimized builds, plans, and Wasm bundles

### Multi-term entrypoints for optimized bundles

*Source batch: 1.3.0.*

An optimized `opa build` requires each entrypoint path to contain at least two terms.

```sh
opa build -O 1 -e example/allow ./policy
```

### Package names and metadata in optimized bundles

*Source batch: 1.15.0.*

Starting in OPA 1.14.0, optimized builds preserve original package names containing special characters.

OPA 1.15.0 corrects metadata comment filtering during bundle optimization.

### Published schemas for IR plans and bundle manifests

*Source batch: 1.17.0.*

OPA 1.17.0 publishes JSON Schemas for IR plans and bundle manifests so tooling can validate either artifact.

### Index field in serialized IR

*Source batch: 1.17.0.*

OPA 1.17.0 serializes the `MakeNumberRefStmt` field as `index`. Readers of plans from older versions may also encounter `Index`.

### Plan bundle formats

*Source batch: 1.19.0.*

Use `opa build --target=plan --format` to choose between JSON and Protocol Buffers for a plan bundle.

```sh
opa build --target=plan --format=json --entrypoint=example/allow ./policy
```

### Rebuilding plan and Wasm bundles

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

In OPA 1.23.0, `opa build -t plan` replaces the plan carried in from input bundles, and `opa build -t wasm` replaces their Wasm resolvers.

### Preserve `print` statements in Wasm builds

*Source batch: 1.0.0.*

Use the print-preservation option in `opa build` when compiling a Wasm bundle that needs Rego `print` statements for debugging.

### Wasm evaluation of reference-head rules

*Source batch: 1.3.0.*

Rebuild affected Wasm bundles with 1.3.0 to pick up a planner fix for reference-head rules that could yield different results in Wasm and native evaluation.

### Package annotations in Wasm bundles

*Source batch: 1.19.0.*

Wasm builds now preserve Rego package annotations in the bundle.

### Per-module Rego versions in bundles

*Source batch: 1.18.0.*

OPA fixes per-module Rego version lookup and makes selection among overlapping `file_rego_versions` patterns more deterministic. Recheck which versions are selected for modules that match multiple patterns.

## Running and reporting tests

### Named parameterized tests and report counters

*Source batch: 1.2.0.*

Use a variable in a test rule's head, such as `test_concat[name]`, and bind it to a case name in the body. `opa test` reports each named case under the rule and fails the rule if any case fails.

```rego
package example_test

test_concat[name] if {
    some name, tc in {
        "empty + empty": {"a": [], "b": [], "want": []},
        "empty + filled": {"a": [], "b": [1, 2], "want": [1, 2]},
    }
    array.concat(tc.a, tc.b) == tc.want
}
```

*Source batch: 1.3.0.*

`opa test` now includes parameterized cases in its report counters. The non-verbose summary lists only failed subtests.

### Parallel tests by default

*Source batch: 1.6.0.*

`opa test` runs tests in parallel by default, with one worker per available CPU core. Set `--parallel=1` to run tests sequentially.

```sh
opa test . --parallel=1
```

### Test failures in benchmark mode

*Source batch: 1.2.0.*

`opa test --bench` now accounts for failing Rego tests in benchmark-mode results.

### Fail when no Rego tests run

*Source batch: 1.12.0.*

In 1.10.0 and later, `opa test --fail-on-empty` exits with an error when no tests run, including when a `-r` filter matches no test names.

```sh
opa test --fail-on-empty -r 'test_allow' ./policy
```

### Strict built-in errors in tests

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

Use `opa test --strict-builtin-errors ./policy` in OPA 1.23.0 to surface built-in evaluation errors during tests.

### Sort JSON test results by duration

*Source batch: 1.13.0.*

`opa test` supports sorting by duration in JSON output, so consumers of structured test reports can order results by runtime.

### Source lines in pretty test reports

*Source batch: 1.15.0.*

OPA 1.14.0 adds the line number beside the test file in pretty `opa test` output.

### Streaming test results

*Source batch: 1.17.0.*

Starting in OPA 1.16.0, `opa test` streams test-case results during the run.

### Coverage ranges and tracked expressions

*Source batch: 1.18.0.*

`opa test --coverage` reports source ranges and tracks coverage for inline rule heads and conjunction expressions. Refresh coverage baselines and check tooling that reads the report.

## Formatting source

### Compatibility imports and standard input

*Source batch: 1.0.0.*

The formatter preserves existing `rego.v1` and `future.keywords` imports when formatting in Rego v1 mode.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 applies `--drop-v0-imports` to piped or redirected Rego source, as in `opa fmt --drop-v0-imports < policy.rego`.

### String contents during formatting

*Source batch: 1.4.0.*

`opa fmt` fixes cases where formatting changed the contents of string literals. If an earlier formatter changed a literal, format again from the original source.

### Preserve unchanged files during formatting

*Source batch: 1.13.0.*

`opa fmt -w` preserves a file's modification time when its contents already match the formatter's output.

### Formatting expressions with `with`

*Source batch: 1.18.0.*

`opa fmt` preserves a `with` clause after a comment in an object value and keeps a lone `with` on the closing-bracket line of a multiline expression.

### Single-item collection formatting in 1.18.2

*Source batch: 1.18.0.*

OPA 1.18.2 preserves whether a single-item array, object, or set occupies one line or multiple lines in the source. Use 1.18.2 or later to avoid the extra line breaks introduced by the 1.18.0 formatter.

## Checking, inspection, and dependency reports

### Bundle data and rule conflicts

*Source batch: 1.6.0.*

`opa check --bundle` reports an error when JSON or YAML data in the bundle conflicts with a virtual document defined by a Rego rule.

### Structured errors from `opa check`

*Source batch: 1.19.0.*

`opa check` reports individual structured errors when they are wrapped together.

### Annotation locations and labels in inspection output

*Source batch: 1.6.0.*

Annotations included in `opa inspect` JSON output now carry their source locations.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

In OPA 1.23.0, `opa inspect -a ./bundle` includes labels in its annotation output.

### Dependency reports include more references

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

In OPA 1.21.0, `opa deps` includes references from `else` bodies and reference bindings whose variables are unused.

### Capabilities file included in 1.4.2

*Source batch: 1.4.0.*

Use OPA 1.4.2 to obtain `capabilities/v1.4.1.json`, which was missing from the 1.4.1 release.

## CLI execution, debugger, and REPL

### Decision IDs in `opa exec` output

*Source batch: 1.2.0.*

`opa exec` includes the decision ID in its output so callers can match a result to its decision log entry.

### Plugin shutdown in `opa exec`

*Source batch: 1.9.0.*

Starting in 1.7.0, `opa exec` stops plugins before exiting.

### Restored `opa exec` flags

*Source batch: 1.9.0.*

OPA 1.8.0 restores `--fail-non-empty` and `--stdin-input`, which were dropped in 1.7.0.

### Evaluation errors on stderr

*Source batch: 1.9.0.*

`opa eval` writes evaluation errors to stderr. Scripts that capture stdout can read normal evaluation output and collect errors separately.

### Ignore files during bundle evaluation

*Source batch: 1.12.0.*

Starting in 1.11.0, `opa eval` accepts `--ignore` together with `--bundle`.

```sh
opa eval --bundle ./bundle --ignore 'draft.rego' 'data.example.allow'
```

### YAML input in the debugger

*Source batch: 1.0.0.*

The debugger can load a YAML input fixture directly.

### Debugger query stack frames

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

The debugger adds a `query` stack-trace framing mode in OPA 1.21.0.

### REPL paste and history

*Source batch: 1.19.0.*

The interactive REPL inserts bracketed pastes literally, including tabs, and uses a plain line reader for non-terminal input. On first load it migrates existing history in place to JSON Lines, using `~/.opa_history` by default or the path passed to `--history`.
