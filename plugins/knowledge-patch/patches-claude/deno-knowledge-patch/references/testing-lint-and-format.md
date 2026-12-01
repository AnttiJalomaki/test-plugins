# Testing, Coverage, Linting, and Formatting

Use the batch attributions beside each topic for version-specific behavior.

## Test execution, snapshots, and selection

### Accessing the active Node test context

(2.9.2) Import `getTestContext` from `node:test` and call it in a helper running within a test to retrieve the active test's context without passing it through each call. [Release change](https://github.com/denoland/deno/pull/35678)

### Additional Node test APIs

(2.8.0) `node:test` supports Node-compatible TAP output and `test.expectFailure`. Its mock APIs include `mock.getter()`, `mock.setter()`, and `mockImplementation()` on a mock function’s `.mock` context.

### Deno test declarations in scripts

(2.9.0) `Deno.test` sub-methods such as `Deno.test.each` are no-ops under `deno run`. [Release change](https://github.com/denoland/deno/pull/35344)

### Dependency-aware test selection

(2.9-guide) Use `deno test --changed` for uncommitted changes, `deno test --changed=origin/main` for changes since branching, or `deno test --related=src/util.ts` for tests that depend on a specific file. Selection follows imports across workspace members, with a full run when a lockfile, config, import map, or `package.json` changes.

### Documentation code examples

(2.8.3) `deno test --doc` forwards permission flags from the source file's shebang to its documentation tests.

(2.8.3) `deno test --doc` picks up fenced code examples inside Markdown blockquotes.

(2.9.1) Deno strips the leading `>` quote markers when extracting code blocks from JSDoc blockquotes. [Release change](https://github.com/denoland/deno/pull/34866)

### Grouping and assertions in Node tests

(2.3.0) Deno's `node:test` supports basic `suite()` and `describe()` groups. The test context exposes assertions through `t.assert`.

```js
import { describe, test } from "node:test";

describe("arithmetic", () => {
  test("addition", (t) => t.assert.strictEqual(1 + 2, 3));
});
```

### Native test lifecycle hooks

(2.5-guide) `Deno.test.beforeAll()` and `Deno.test.afterAll()` run once, while `Deno.test.beforeEach()` and `Deno.test.afterEach()` run around each test.

```ts
let count = 0;
Deno.test.beforeEach(() => { count = 0; });
Deno.test("starts at zero", () => {
  if (count++ !== 0) throw new Error("Expected zero");
});
```

### Nested Node tests

(2.9.0) Calling the imported `test()` inside a running `node:test` test registers a subtest of that test. [Release change](https://github.com/denoland/deno/pull/35406)

### Node assertion call tracking

(2.4.0-update-2) Import `CallTracker` from `node:assert` to verify that functions were called the expected number of times. [Release change](https://github.com/denoland/deno/pull/29271)

### Node assertion messages

(2026-10-deno-release-notes) Deno's Node compatibility layer supports assertion message functions and format arguments. [Release change](https://github.com/denoland/deno/pull/36944)

### Node test controls

(2.9-guide) `node:test` supports `mock.module()`, `mock.timers`, `t.assert.fileSnapshot()`, and `TestContext.runOnly()`. Unhandled rejections and exceeded timeouts now fail tests.

### Node test hooks and skips

(2.4-guide) Deno implements `before()` and `after()` from `node:test` and supports `t.skip()`, `t.todo()`, and `t.assert.ok()` on its test context.

### Node test mocks and resets

(2.7-guide) The `node:test` mock API is now available in Deno.

(2.8.3) Use `mock.property(object, "name", replacement)` from `node:test` to replace an object property in a test.

(2.9.0) `node:test` mock timers also control `AbortSignal.timeout()`. [Release change](https://github.com/denoland/deno/pull/35474)

(2.9.1-update-2) `mock.reset()` in `node:test` resets mock timers along with the other mocks. [Release change](https://github.com/denoland/deno/pull/35588)

(2026-10-deno-release-notes) In `node:test`, `mock.reset()` now restores the original implementations of methods replaced by `mock.method()`. [Release change](https://github.com/denoland/deno/pull/36886)

### Node test reporters

(2.8.2) The `node:test/reporters` built-in is available to programs that use the Node test runner.

### Parameterized tests

(2.9-guide) `Deno.test.each(cases)(name, fn)` registers an independently filterable test per case and also works as `Deno.test.only.each` or `Deno.test.ignore.each`. Name templates support `%#` for the index, printf-style placeholders for arguments spread from array rows, and `$key` or `$key.nested` for object rows passed as one argument.

```ts
import { assertEquals } from "jsr:@std/assert";

Deno.test.each([[1, 2, 3], [2, 3, 5]])("add(%i, %i) = %i", (a, b, sum) => {
  assertEquals(a + b, sum);
});
```

### Per-test timeouts

(2.8-guide) Pass a millisecond limit to `Deno.test()`, as in `Deno.test("request completes", { timeout: 500 }, checkRequest)`, to fail that test if it exceeds the limit.

### Tags on Node tests

(2.9.5) Pass a `tags` array to label a test from `node:test`, as in `test("smoke", { tags: ["smoke"] }, () => {})`. [Release change](https://github.com/denoland/deno/pull/36292)

### Test process exits

(2.8.2) A top-level `Deno.exit()` in a test module no longer terminates the entire test runner. An exit inside a test with `sanitizeExit: false` aborts the run with a diagnostic.

### Test retries and repeats

(2.9-guide) Use `deno test --retry=2` for up to two extra attempts on failure (a pass after retry is reported as flaky), or `deno test --repeats=5` for five extra runs that must all pass. A per-test option such as `Deno.test({ name: "check", retry: 0, fn: check })` overrides the CLI for that test.

### Test sanitizers are opt-in

(2.8-guide) `Deno.test()` now defaults both `sanitizeOps` and `sanitizeResources` to `false`. Enable them per test with `{ sanitizeOps: true, sanitizeResources: true }`, per module with `Deno.test.sanitizer({ ops: true, resources: true })`, or project-wide under `test` in `deno.json`.

### Test sharding

(2.9-guide) Run `deno test --shard=2/3` for the second of three balanced groups of test files. Shards are 1-based, assigned before shuffling, and an empty shard exits successfully.

### Test snapshots

(2.9-guide) Inside `Deno.test()`, `t.assertSnapshot()` compares a value with a snapshot in `__snapshots__/<test file>.snap` without requesting filesystem permissions for that path. Use `deno test --update-snapshots` or `deno test -u` to regenerate snapshots, pruning stale entries on a full update run.

```ts
Deno.test("status", async (t) => {
  await t.assertSnapshot({ status: "ok" });
});
```

## Coverage and benchmarks

### Coverage gates

(2.9-guide) Use `deno coverage --threshold=90 coverage/` or `deno test --coverage --coverage-threshold=90` to make a coverage shortfall fail the command. For separate percentages per metric set `{"coverage": {"thresholds": {"lines": 90, "branches": 80, "functions": 90}}}` in `deno.json`.

### Coverage ignore directives

(2.3-guide) Put `// deno-coverage-ignore` before the line to omit, or `// deno-coverage-ignore-file` at the top of a file to omit it entirely. Bracket a block with the start and stop directives to omit its lines and branches.

```js
// deno-coverage-ignore-start
if (Deno.args.includes("--verbose")) {
  console.log("Verbose logging enabled");
}
// deno-coverage-ignore-stop
```

### Coverage reports and accounting

(2.3-guide) `deno test --coverage` generates a report when the tests finish. Use `deno test --coverage --coverage-raw-data-only` to collect only raw coverage data, and set `DENO_COVERAGE_DIR` to choose where coverage data is stored.

(2.4-guide) Run `deno run --coverage main.ts` followed by `deno coverage` to report coverage for a script. Set `DENO_COVERAGE_DIR` to collect coverage from Deno subprocesses that inherit it.

(2.6-guide) Coverage includes code executed in workers and excludes blob URLs. JUnit XML reports omit ANSI escape codes.

(2.8-guide) `deno coverage` adds a function-coverage column to the text summary and reports function coverage in HTML.

(2.9.0-update-2) Coverage reports merge observations for the same module loaded with different URL query strings or fragments. [Release change](https://github.com/denoland/deno/pull/35354)

(2.9.2) A branch-junction line counts as covered when either arm executes, which can affect line coverage thresholds. [Release change](https://github.com/denoland/deno/pull/35858)

(2.1.0-update-2) Deno omits comment-only lines from coverage reports. [Release change](https://github.com/denoland/deno/pull/25939)

### Empty benchmark suites

(2.2.0) Run `deno bench --permit-no-files` to let a benchmark job succeed when discovery finds no benchmark files.

### Exact benchmark iteration counts

(2.2-guide) Set `warmup` and `n` on a benchmark to choose the exact numbers of unmeasured warmup runs and measured runs, respectively.

```ts
Deno.bench({ warmup: 1_000, n: 100_000 }, () => {
  new URL("./foo.js", import.meta.url);
});
```

### Explicit watch paths for formatting, linting, and benchmarks

(2.9.2) `deno fmt`, `deno lint`, and `deno bench` accept paths in `--watch`. For example, use `deno fmt --watch=src/` to watch `src/`. [Release change](https://github.com/denoland/deno/pull/35720)

### Markdown report tables

(2.4-guide) `deno bench` and `deno coverage` print Markdown-compatible tables.

## Lint rules and plugins

### Checked files in lint JSON

(2.1.0) The output of `deno lint --json` includes the list of files the linter checked, including files with no diagnostics.

### Empty formatter and linter inputs

(2.3-guide) `deno fmt --permit-no-files` and `deno lint --permit-no-files` succeed when discovery finds no files.

### Formatter and linter ignores

(2.1-guide) `deno fmt` and `deno lint` skip files listed in `.gitignore`. Put `# deno-fmt-ignore-file` at the top of a YAML file to exempt it from formatting.

### JSX and React lint rule tags

(2.2-guide) Add `jsx` and `react` to `lint.rules.tags` to enable checks such as `jsx-key` and `react-rules-of-hooks`. For example, use `"lint": {"rules": {"tags": ["recommended", "jsx", "react"]}}` to include Deno’s recommended rules.

### Lint plugins

(2.2-guide) The unstable lint plugin API loads local JavaScript or TypeScript modules and `jsr:` or `npm:` packages through `lint.plugins`, as in `"lint": {"plugins": ["./lint-plugin.ts"]}`. The default export defines a name and a rules map, and each rule’s `create(context)` returns AST visitors keyed by node type or CSS-like selectors.

```ts
export default {
  name: "project",
  rules: {
    "no-foo": {
      create(context) {
        return {
          'VariableDeclarator[id.name="foo"]'(node) {
            context.report({ node, message: "Choose a more descriptive name" });
          },
        };
      },
    },
  },
} satisfies Deno.lint.Plugin;
```

(2.2.0) An unstable lint plugin can supply multiple edits in one diagnostic's fix. This lets a rule apply related changes together.

(2.2.0) Calling `Deno.lint.runPlugin()` from a script launched with `deno run` now throws.

(2.3-guide) Use `.<field>` in a lint plugin selector to match a node by its field on the parent. For example, `VariableDeclarator > Identifier.id` selects the identifier in a declarator's `id` field.

(2.4-guide) A lint visitor can read top-level comments through `Program` node’s `comments` property. Use `context.sourceCode.getAllComments()` for every comment, or `getCommentsBefore(node)`, `getCommentsAfter(node)`, and `getCommentsInside(node)` on `context.sourceCode` for comments relative to a node.

(2.6-guide) Lint plugins have access to `env` and `read` permissions, so rules can read environment variables and files.

### Lint rule listing

(2.2-guide) `deno lint --rules` lists all available rules and marks those enabled by the current configuration. With `--json`, the listing links to each rule’s documentation page in place of embedding Markdown.

### Manifest-declared imports

(2.5-guide) The new `workspace` lint set applies automatically when Deno discovers `deno.json` or `package.json`. Its `no-import-prefix` rule flags inline `npm:`, `jsr:`, and `https:` specifiers, so declare the dependency in a manifest and import by its bare name.

### Node global lint rules

(2.8-guide) `no-process-global` and `no-node-globals` are opt-in. To keep flagging Node-only globals in portable code, set `{"lint": {"rules": {"include": ["no-process-global", "no-node-globals"]}}}` in `deno.json`.

### Versioned imports

(2.5-guide) The default `recommended` lint set includes `no-unversioned-import`, which requires a version requirement in direct `npm:` and `jsr:` imports, such as `npm:chalk@5`.

## Formatting

### Additional formatter options

(2.3-guide) The `fmt` settings in `deno.json` accept `bracePosition`, `jsx.bracketPosition`, `jsx.forceNewLinesSurroundingContent`, `jsx.multiLineParens`, `newLineKind`, `nextControlFlowPosition`, `operatorPosition`, `quoteProps`, `singleBodyPosition`, `spaceAround`, `spaceSurroundingProperties`, `trailingCommas`, `typeLiteral.separatorKind`, and `useBraces`.

```json
{
  "fmt": {
    "quoteProps": "asNeeded",
    "useBraces": "always",
    "trailingCommas": "always"
  }
}
```

### EditorConfig formatting

(2.9-guide) `deno fmt` fills in formatting settings from `.editorconfig` before falling back to built-in defaults. CLI flags take precedence over `deno.json`, which takes precedence over `.editorconfig`.

(2.9.6) `deno fmt` applies `.editorconfig` when reading from stdin, including with `deno fmt --ext=ts -`. [Release change](https://github.com/denoland/deno/pull/36267)

### Formatting without a project configuration

(2.5.0) With no paths and no configuration file, `deno fmt` asks for confirmation in an interactive terminal. Use `deno fmt .` to explicitly format the current directory in CI and other noninteractive runs.

### JSON trailing commas

(2.8.3) The JSON formatter in `deno fmt` has a trailing-comma setting. [Formatter configuration](https://github.com/denoland/deno/pull/33383)

### Markup and stylesheet formatting

(2.9-guide) `deno fmt` now formats HTML by default and drops indented `.sass` support. Markup, CSS, and SQL formatters change only whitespace and pass malformed input through.

### Named imports and exports formatting

(2.5-guide) Setting `"fmt": {"spaceSurroundingProperties": false}` in `deno.json` now removes spaces inside named import and export braces, for example `import {foo} from "bar";`. The setting defaults to `true`.

(2.9-guide) Set `{"fmt": {"sortNamedImports": "maintain", "sortNamedExports": "caseSensitive"}}` in `deno.json` to control the order of named specifiers within each statement. Both settings accept `"maintain"`, `"caseSensitive"`, and the default `"caseInsensitive"`.

### SQL formatting

(2.1-guide) `deno fmt --unstable-sql query.sql` formats SQL files. For project-wide opt-in, set `"unstable": ["fmt-sql"]` in `deno.json`. Put `-- deno-fmt-ignore-file` at the top of a SQL file to exempt it.

### Stop formatting checks at the first failure

(2.7-guide) `deno fmt --check --fail-fast` stops at the first file that needs formatting.

### Tagged-template formatting

(2.3-guide) `deno fmt` formats CSS and HTML inside tagged templates such as `styled.div` and `html`. Formatting `sql` templates requires `--unstable-sql`.

### TypeScript in Astro inline scripts

(2.9.2) `deno fmt` formats inline scripts in `.astro` files as TypeScript. [Release change](https://github.com/denoland/deno/pull/35852)

### UTF-8 byte order marks in formatted files

(2.4.0) `deno fmt` removes a leading UTF-8 byte order mark when formatting a file.

### XML, SVG, and Mustache formatting

(2.4-guide) `deno fmt` discovers and formats `.xml` and `.svg` files by default. Enable `.mustache` formatting with `deno fmt --unstable-component` or set `"unstable": ["fmt-component"]` in `deno.json`.

(2.9.5) Use `deno fmt --ext=xml - < input.xml` to format XML from stdin, or set `--ext=svg` for SVG. [Release change](https://github.com/denoland/deno/pull/36149)
