# CLI, Testing, and Formatting

## Select compatibility and migrate source

### CLI compatibility selection

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 introduces `--compatible=<version>` for selecting a Rego compatibility version on the CLI.

### Rewrite legacy policies for Rego v1

*Source batch: `1-announcement`.*

Use the OPA 1.0 formatter with `--v0-v1` to migrate legacy policies to Rego v1 syntax. `--write` updates the policy files in place.

```sh
opa fmt --write --v0-v1 ./policy
```

### Import and reserved-name checks are compilation defaults

*Source batch: `1.0-migration`.*

OPA 1.0 rejects imports that shadow one another and reserves `input` and `data` against rule declarations and variable assignments. Use strict checking when validating against both Rego versions to catch these errors on the v0 side of the migration.

```sh
opa check --v0-v1 --strict ./policy
```

### Rego v0 mode for `opa parse`

*Source batch: `1.6.0`.*

Pass `--v0-compatible` to `opa parse` to parse a module that uses legacy Rego syntax.

```sh
opa parse --v0-compatible legacy.rego
```

## Format policies

### Compatibility imports in formatted modules

*Source batch: `1.0.0`.*

The formatter preserves existing `rego.v1` and `future.keywords` imports when formatting in Rego v1 mode.

### String contents during formatting

*Source batch: `1.4.0`.*

`opa fmt` fixes cases where formatting changed the contents of string literals. If an earlier formatter changed a literal, format again from the original source.

### Preserve unchanged files during formatting

*Source batch: `1.13.0`.*

`opa fmt -w` preserves a file's modification time when its contents already match the formatter's output.

### Formatting expressions with `with`

*Source batch: `1.18.0`.*

`opa fmt` preserves a `with` clause after a comment in an object value and keeps a lone `with` on the closing-bracket line of a multiline expression.

### Single-item collection formatting in 1.18.2

*Source batch: `1.18.0`.*

OPA 1.18.2 preserves whether a single-item array, object, or set occupies one line or multiple lines in the source. Use 1.18.2 or later to avoid the extra line breaks introduced by the 1.18.0 formatter.

### Drop compatibility imports when formatting stdin

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 applies `--drop-v0-imports` to piped or redirected Rego source, as in `opa fmt --drop-v0-imports < policy.rego`.

## Write and run tests

### Named parameterized tests and reporting

*Source batch: `1.2.0`.*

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

*Source batch: `1.3.0`.*

`opa test` now includes parameterized cases in its report counters. The non-verbose summary lists only failed subtests.

### Test failures in benchmark mode

*Source batch: `1.2.0`.*

`opa test --bench` now accounts for failing Rego tests in benchmark-mode results.

### Parallel tests by default

*Source batch: `1.6.0`.*

`opa test` runs tests in parallel by default, with one worker per available CPU core. Set `--parallel=1` to run tests sequentially.

```sh
opa test . --parallel=1
```

### Fail when no Rego tests run

*Source batch: `1.12.0`.*

In 1.10.0 and later, `opa test --fail-on-empty` exits with an error when no tests run, including when a `-r` filter matches no test names.

```sh
opa test --fail-on-empty -r 'test_allow' ./policy
```

### Strict built-in errors in tests

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

Use `opa test --strict-builtin-errors ./policy` in OPA 1.23.0 to surface built-in evaluation errors during tests.

### Sort JSON test results by duration

*Source batch: `1.13.0`.*

`opa test` supports sorting by duration in JSON output, so consumers of structured test reports can order results by runtime.

### Source lines in pretty test reports

*Source batch: `1.15.0`.*

OPA 1.14.0 adds the line number beside the test file in pretty `opa test` output.

### Streaming test results

*Source batch: `1.17.0`.*

Starting in OPA 1.16.0, `opa test` streams test-case results during the run.

### Coverage ranges and tracked expressions

*Source batch: `1.18.0`.*

`opa test --coverage` reports source ranges and tracks coverage for inline rule heads and conjunction expressions. Refresh coverage baselines and check tooling that reads the report.

## Validate bundles and inspect policy metadata

### Bundle data and rule conflicts

*Source batch: `1.6.0`.*

`opa check --bundle` reports an error when JSON or YAML data in the bundle conflicts with a virtual document defined by a Rego rule.

### Annotation locations in JSON inspection output

*Source batch: `1.6.0`.*

Annotations included in `opa inspect` JSON output now carry their source locations.

### Label metadata in bundle inspection

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

In OPA 1.23.0, `opa inspect -a ./bundle` includes labels in its annotation output.

### Structured errors from `opa check`

*Source batch: `1.19.0`.*

`opa check` reports individual structured errors when they are wrapped together.

### Dependency reports include more references

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

In OPA 1.21.0, `opa deps` includes references from `else` bodies and reference bindings whose variables are unused.

## Debug policies and use the REPL

### YAML input in the debugger

*Source batch: `1.0.0`.*

The debugger can load a YAML input fixture directly.

### Debugger query stack frames

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

The debugger adds a `query` stack-trace framing mode in OPA 1.21.0.

### REPL paste and history

*Source batch: `1.19.0`.*

The interactive REPL inserts bracketed pastes literally, including tabs, and uses a plain line reader for non-terminal input. On first load it migrates existing history in place to JSON Lines, using `~/.opa_history` by default or the path passed to `--history`.

### Evaluation cancellation and timeout diagnostics

*Source batch: `1.0.0`.*

The `eval_cancel_error` diagnostic distinguishes explicit cancellation from an evaluation timeout.

### Stack traces in evaluation errors

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 includes stack traces in topdown evaluation errors.

## Run CLI automation

### Decision IDs in `opa exec` output

*Source batch: `1.2.0`.*

`opa exec` includes the decision ID in its output so callers can match a result to its decision log entry.

### Plugin shutdown in `opa exec`

*Source batch: `1.9.0`.*

Starting in 1.7.0, `opa exec` stops plugins before exiting.

### Restored `opa exec` flags

*Source batch: `1.9.0`.*

OPA 1.8.0 restores `--fail-non-empty` and `--stdin-input`, which were dropped in 1.7.0.

### Evaluation errors on stderr

*Source batch: `1.9.0`.*

`opa eval` writes evaluation errors to stderr. Scripts that capture stdout can read normal evaluation output and collect errors separately.

### Ignore files during bundle evaluation

*Source batch: `1.12.0`.*

Starting in 1.11.0, `opa eval` accepts `--ignore` together with `--bundle`.

```sh
opa eval --bundle ./bundle --ignore 'draft.rego' 'data.example.allow'
```
