# Rules, Tests, and Integrations

## Migrate and use integration APIs

### Legacy Node.js APIs are removed

*Source batch: `10.0.0`.*

`loadESLint()` always returns `ESLint`, and `new Linter({ configType: "eslintrc" })` throws. `Linter` drops `defineParser()`, `defineRule()`, `defineRules()`, and `getRules()`. The `eslint/use-at-your-own-risk` entry point drops `LegacyESLint` and `FileEnumerator`, and its `shouldUseFlatConfig()` always returns `true`.

### Programmatic bulk suppressions

*Source batch: `10.2.0`.*

ESLint 10.1.0 exposes bulk suppressions through its Node.js API, so scripts and integrations can use them directly.

### `ESLint.CalculatedConfig` type

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.16.0 exposes `ESLint.CalculatedConfig` for the configuration returned by `ESLint#calculateConfigForFile()`.

```ts
import { ESLint } from "eslint";

const config: ESLint.CalculatedConfig | undefined =
  await new ESLint().calculateConfigForFile("src/index.js");
```

### Explicit color preference in custom formatters

*Source batch: `10.0.0`.*

Read `context.color` from the second argument to the formatter’s `format(results, context)` method. ESLint sets it to `true` for `--color` and `false` for `--no-color`.

### Optional parse timing

*Source batch: `2026-09-eslint-release-notes`.*

ESLint's `TimePass` type now makes `parse` optional. Consumers of timing statistics should handle passes with no parse timing.

## Update custom rule context, source access, and fixes

### Removed rule context members

*Source batch: `10.0.0`.*

Replace `context.getCwd()`, `context.getFilename()`, `context.getPhysicalFilename()`, and `context.getSourceCode()` with `context.cwd`, `context.filename`, `context.physicalFilename`, and `context.sourceCode`. Use `context.languageOptions` or `context.languageOptions.parserOptions` in place of `context.parserOptions`. ESLint removes `context.parserPath` without a replacement.

### Removed SourceCode methods

*Source batch: `10.0.0`.*

Replace `getTokenOrCommentBefore()` and `getTokenOrCommentAfter()` with `getTokenBefore()` and `getTokenAfter()` using `{ includeComments: true }`, and replace `isSpaceBetweenTokens()` with `isSpaceBetween()`. ESLint removes `getJSDocComment()` without a replacement.

### Tokens and comments in `SourceCode#getText()`

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.12.0 accepts tokens and comments as the first argument to `SourceCode#getText()`. For example, `context.sourceCode.getText(comment)` returns the comment text with its delimiters.

### Rule fixes require string text

*Source batch: `10.0.0`.*

All `RuleFixer` methods that take a text argument now validate that it is a string. Convert computed values to strings before passing them to a fixer.

### Program range includes surrounding text

*Source batch: `10.0.0`.*

The `Program` AST node’s range spans the entire source, including leading and trailing comments and whitespace. A fix that replaces the full `Program` range now replaces those characters too.

## Declare languages and integrate scope and code paths

### Rule language compatibility

*Source batch: `10.2.0`.*

Custom rules can declare which languages they support through `meta.languages`. Use the same language identifiers that flat config selects with `language`, such as `json/json`.

```js
export default {
  meta: { languages: ["json/json"] },
  create() {
    return {};
  },
};
```

### Dialect documentation in rule metadata

*Source batch: `10.8.1`.*

Use `meta.docs.dialects` to document the dialects a rule supports. ESLint documents this field as of 10.2.1.

### Scope manager global registration

*Source batch: `10.0.0`.*

ESLint uses `ScopeManager#addGlobals()` to register globals. If a custom parser supplies its own scope manager, check that it implements this method.

### JSX identifiers are scope references

*Source batch: `10.0.0`.*

Using `<Card />` counts as a reference to `Card`, so `no-unused-vars` recognizes an import used only in JSX and `no-undef` can report a missing binding.

### Code path types for custom rules

*Source batch: `10.8.1`.*

ESLint 10.4.1 adds the missing `CodePath` and `CodePathSegment` definitions for TypeScript consumers of the code-path API.

### Generator resumption in code-path analysis

*Source batch: `10.8.1`.*

ESLint 10.2.1 models paths where a generator resumes after `yield`. Custom rules using code-path events can observe this flow.

## Update rule tests and diagnostic consumers

### Diagnostic node-type fields are removed

*Source batch: `10.0.0`.*

Update lint-result consumers that read `LintMessage.nodeType` and remove `type` from expected `RuleTester` errors. ESLint 10 removes both fields.

### Stricter RuleTester assertions

*Source batch: `10.0.0`.*

Pass `assertionOptions` alongside `valid` and `invalid` in the third argument to `RuleTester#run()`. `requireMessage: true` requires each expected error to specify `message` or `messageId`, while `"message"` and `"messageId"` require the specified property. `requireLocation: true` requires `line` and `column` plus the end coordinates when the report provides them, and `requireData: true` requires `data` for a `messageId` whose template has placeholders.

```js
ruleTester.run("no-identifiers", rule, {
  valid: ["42"],
  invalid: [{
    code: "foo",
    errors: [{
      messageId: "forbidden", data: { name: "foo" },
      line: 1, column: 1, endLine: 1, endColumn: 4
    }]
  }],
  assertionOptions: { requireMessage: "messageId", requireLocation: true, requireData: true }
});
```

### More precise locations for core rule diagnostics

*Source batch: `10.8.1`.*

In ESLint 10.5.0, `no-with` points to the `with` keyword and `max-depth` reports on keywords. `max-lines-per-function`, `max-nested-callbacks`, and `max-statements` report at the function header, which affects assertions and consumers that use diagnostic locations.

### Diagnostic location in `default-case`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 points the diagnostic for a missing `default` case at the `switch` header.

## Configure presets, limits, and error checks

### Expanded recommended preset

*Source batch: `10.0.0`.*

The recommended preset enables additional rules, so projects that use it can see new diagnostics after upgrading.

### Duplicate flags in no-invalid-regexp are rejected

*Source batch: `10.0.0`.*

The rule’s option schema now requires unique items in the configured flags array. Remove duplicate entries to keep the configuration valid.

### Ignore TypeScript this parameters in max-params

*Source batch: `10.0.0`.*

The new `countThis` option supersedes deprecated `countVoidThis`. Set `countThis: "never"` to exclude any TypeScript `this` parameter from the count.

```js
export default [{ rules: { "max-params": ["error", { max: 2, countThis: "never" }] } }];
```

### Constructor callbacks in `max-nested-callbacks`

*Source batch: `10.8.1`.*

ESLint 10.7.0 adds an option that controls whether callbacks passed to constructors count toward the nesting limit.

### Custom error class names in `preserve-caught-error`

*Source batch: `10.8.1`.*

ESLint 10.7.0 adds `errorClassNames` to configure the constructor names checked when a catch block throws an error without preserving the caught value as its `cause`.

```js
export default [{
  rules: { "preserve-caught-error": ["error", { errorClassNames: ["DomainError"] }] },
}];
```

### `radix` options and diagnostics

*Source batch: `10.0.0`.*

The `radix` rule deprecates its explicit `"always"` and `"as-needed"` option values.

*Source batch: `10.8.1`.*

In ESLint 10.7.0, `radix` checks `Number["parseInt"](...)` and reports invalid signed numeric radixes. For example, `Number["parseInt"]("10", +1)` is now reported.

## Check references, bindings, and function names

### globalThis shadowing is reported by default

*Source batch: `10.0.0`.*

`no-shadow-restricted-names` now reports bindings that shadow `globalThis` with its default settings.

### Naming rules skip meta-properties

*Source batch: `10.8.1`.*

In ESLint 10.8.1, `id-denylist` and `id-match` skip grammar-defined names in meta-properties such as `import.meta` and `new.target`.

### `no-use-before-define`: IIFEs and TypeScript types

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.13.0 checks references inside immediately invoked function expressions. For example, the rule reports `value` in `(() => value)(); const value = 1;`.

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.16.0 accounts for TypeScript heritage clauses and qualified type names, as in `interface Child extends Namespace.Parent {}`.

### Type-only imports in `no-shadow`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 distinguishes type and value bindings in mixed imports such as `import { type Widget, createWidget } from "./widgets.js";`. ESLint 10.16.0 also recognizes type-only import-equals declarations such as `import type Widget = require("./widget");`.

### Type assertions in `no-invalid-this`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 accounts for TypeScript type assertions when checking whether `this` has a valid binding. ESLint 10.16.0 extends this handling to assertions on callees.

### `new-cap`: global bindings and astral letters

*Source batch: `2026-09-eslint-release-notes`.*

The built-in exemptions apply only when the name resolves to the global binding. With the default `capIsNew` setting, `Number("42")` can now be reported if a local parameter named `Number` shadows the global.

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.12.0 applies capitalization checks to letters outside the Basic Multilingual Plane. With the default rule options, `𐐀widget()` and `new 𐐨widget()` can now be reported.

### Inferred names in `func-names`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 takes `__proto__` properties and assignment targets into account when deciding whether a function needs an explicit name under `"as-needed"`.

### Property descriptors in `func-name-matching`

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.14.0 updates function name matching for property descriptors, including `value` functions in definitions such as `Object.defineProperty(obj, "run", { value: function run() {} })`.

### `require()` calls in `one-var`

*Source batch: `2026-10-eslint-release-notes`.*

The ESLint 10.12.0 documentation clarifies that `separateRequires: true` applies to any `require()` call, including `require(name)`.

## Check object properties and preserve their semantics

### `object-shorthand`: constructors, prototypes, and `super`

*Source batch: `2026-09-eslint-release-notes`.*

With `ignoreConstructors: true`, ESLint 10.11.0 applies the constructor exemption to quoted property names such as `"Widget": function () {}`.

*Source batch: `2026-09-eslint-release-notes`.*

The rule now skips reports on `__proto__` properties. For example, replacing `{ __proto__: __proto__ }` with `{ __proto__ }` would turn a prototype setter into an own property.

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.14.0 avoids autofixes that would expand a method using `super` into a function expression, where that use of `super` would be invalid.

### Prototype properties in `prefer-object-spread`

*Source batch: `2026-09-eslint-release-notes`.*

The rule now skips `__proto__` properties when suggesting object spread. Moving an entry such as `__proto__: proto` into a different object literal can change which object gets that prototype.

### Descriptor keys in `accessor-pairs`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 recognizes quoted and computed keys such as `"set"` and `["get"]` in property descriptors when checking for matching accessors.

### Suggestions for `super` in `no-prototype-builtins`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 withholds the replacement suggestion for calls such as `super.hasOwnProperty(key)`.

## Check calls, comparisons, and control flow

### `no-obj-calls`: `Temporal` and `globalThis`

*Source batch: `10.2.0`.*

ES2026 globals now include `Temporal`. With `no-obj-calls` enabled, a call such as `Temporal()` produces a diagnostic.

```js
export default [{
  languageOptions: { ecmaVersion: 2026 },
  rules: { "no-obj-calls": "error" },
}];
```

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.13.0 adds `globalThis` to the built-in objects checked by `no-obj-calls`, so `globalThis()` now produces a diagnostic when the rule is enabled.

### Array.fromAsync callback return checks

*Source batch: `10.0.0`.*

`array-callback-return` now checks the mapping callback passed to `Array.fromAsync()`.

### Browser self calls covered by no-implied-eval

*Source batch: `10.0.0`.*

`no-implied-eval` now checks calls through `self`, such as `self.setTimeout("run()", 0)`.

### Relational checks and built-in calls in `no-constant-binary-expression`

*Source batch: `10.8.1`.*

ESLint 10.6.0 adds `checkRelationalComparisons` to enable checks for constant results from relational comparisons. The rule also recognizes `Symbol()` and `BigInt()` calls in its analysis.

```js
export default [{
  rules: { "no-constant-binary-expression": ["error", { checkRelationalComparisons: true }] },
}];
```

### Sequence expressions in `for-direction`

*Source batch: `10.8.1`.*

ESLint 10.4.0 checks comma-separated loop updates. It can flag `for (let i = 0; i < 10; tick(), i--) {}` because the update moves `i` away from the stopping condition.

### Labeled continues in `no-unsafe-finally`

*Source batch: `2026-09-eslint-release-notes`.*

The rule now reports a labeled `continue` that exits a `finally` block, since the jump can override a pending return or throw. For example, `continue outer` is reported when `outer` labels a loop enclosing the `try...finally`.

### `yield*` in `no-unsafe-optional-chaining`

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.13.0 reports cases such as `yield* source?.items` inside a generator. If the optional chain returns `undefined`, delegation fails because there is no iterable.

## Apply TypeScript fixes

### no-var autofixes

*Source batch: `10.2.0`.*

ESLint 10.1.0 can autofix `var` declarations inside TypeScript module and namespace blocks (`TSModuleBlock` nodes). The rule withholds the fix when code uses the variable before its declaration.

### Type-only imports in `no-useless-rename` autofixes

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 preserves the inline `type` modifier when removing a redundant import alias. For example, it fixes `import { type Widget as Widget } from "./widget.js";` to `import { type Widget } from "./widget.js";`.

### Generic callbacks in `prefer-arrow-callback` autofixes

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 preserves TypeScript type parameters when converting a generic function expression to an arrow function.

## Use editor suggestions and removal edits

### Suggestions for unused private class members

*Source batch: `10.8.1`.*

In ESLint 10.3.0, `no-unused-private-class-members` offers editor suggestions on its diagnostics.

### Suggestions for comparisons against negative zero

*Source batch: `10.8.1`.*

In ESLint 10.7.0, `no-compare-neg-zero` offers editor suggestions on its diagnostics.

### Suggestions in `no-new-native-nonconstructor`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.16.0 offers editor suggestions for reports such as `new Symbol()`.

### Nullish comparison suggestions in `eqeqeq`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.16.0 can suggest explicit strict comparisons against both `null` and `undefined` for a loose null check. For example, `value == null` can become `value === null || value === undefined`.

### Suggestions in `no-eq-null`

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.16.0 offers editor suggestions for loose comparisons with `null` reported by this rule.

### Removal edits preserve statement boundaries

*Source batch: `10.8.1`.*

ESLint 10.8.1 accounts for automatic semicolon insertion in the `no-unused-labels` autofix and the `removeVar` suggestion from `no-unused-vars`. Applying these edits preserves statement boundaries that could otherwise change when code is removed.
