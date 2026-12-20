# Rules, Tests, and Integrations

## Custom rule APIs

### Deprecated rule context members
Version boundary: Removed in 10.0.0

Replace `context.getCwd()`, `getFilename()`, `getPhysicalFilename()`, and `getSourceCode()` with `context.cwd`, `context.filename`, `context.physicalFilename`, and `context.sourceCode`, respectively. Replace `context.parserOptions` with `context.languageOptions` or `context.languageOptions.parserOptions` as appropriate, and remove uses of `context.parserPath`, which has no replacement.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Deprecated `SourceCode` methods
Version boundary: Removed in 10.0.0

Replace `getTokenOrCommentBefore(node)` and `getTokenOrCommentAfter(node)` with `getTokenBefore(node, { includeComments: true })` and `getTokenAfter(node, { includeComments: true })`. Use `isSpaceBetween()` in place of `isSpaceBetweenTokens()` and remove uses of `getJSDocComment()`, which has no replacement.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Rule fixer text must be a string
Version boundary: Changed in 10.0.0

All `RuleFixer` methods that take a `text` argument now assert that it is a string.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Tokens and comments in `SourceCode#getText()`
Version boundary: Added in 10.12.0

Custom rules can pass a token or comment directly to `context.sourceCode.getText()`, for example `context.sourceCode.getText(comment)`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.12.0>

### Rule language compatibility
Version boundary: Added in 10.2.0

Rule authors can declare which languages a rule supports with `meta.languages`. The flat config key for selecting a language is `language`.

Source: <https://github.com/eslint/eslint/releases?page=2>

### Dialects in rule documentation metadata
Version boundary: unversioned, documented as of 2026-08-19

Rule documentation can declare supported dialects through `meta.docs.dialects`.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Types for code-path analysis
Version boundary: Added in 10.4.1

ESLint's TypeScript declarations include `CodePath` and `CodePathSegment` for rule authors working with code-path analysis.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Generator resumption in code-path analysis
Version boundary: Changed in 10.2.1

Code-path analysis models paths that resume execution after a generator yields.

Source: <https://github.com/eslint/eslint/releases?page=1>

## Parsers and scope analysis

### Scope manager global registration
Version boundary: Changed in 10.0.0

ESLint uses `ScopeManager#addGlobals()` to register globals, which affects parsers that provide their own scope manager.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### `Program.range` covers the entire source
Version boundary: Changed in 10.0.0

The `Program` node's range now includes leading and trailing comments and whitespace.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Bundled Espree and ESLint Scope types
Version boundary: Added in Espree 11.1.0 and ESLint Scope 9.1.0

`espree` and `eslint-scope` ship their own type definitions. Check for differences when migrating code that relied on `@types/espree` or `@types/eslint-scope`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### JSX identifiers are scope references
Version boundary: Changed in 10.0.0

A JSX tag such as `<Card />` counts as a reference to the `Card` binding. The reference counts as a use for `no-unused-vars` and can be reported by `no-undef` if `Card` is undefined.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

## Rule tests, formatters, and timing

### Diagnostic node-type fields
Version boundary: Removed in 10.0.0

Lint results no longer expose `LintMessage.nodeType`, and `RuleTester` error expectations no longer support `TestCaseError.type`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Assertion options for `RuleTester`
Version boundary: Added in 10.0.0

In `RuleTester#run()`'s `assertionOptions`, `requireMessage: true` requires an `errors` array of objects checking `message` or `messageId`, while `"message"` and `"messageId"` require the specified field. `requireLocation: true` requires `line` and `column` plus `endLine` and `endColumn` when the report includes them, and `requireData: true` requires `data` when the expected `messageId` references a message with placeholders.

```js
import { RuleTester } from "eslint";

const rule = {
  meta: { messages: { forbidden: "Unexpected debugger statement." } },
  create(context) {
    return {
      DebuggerStatement(node) {
        context.report({ node, messageId: "forbidden" });
      },
    };
  },
};

new RuleTester().run("no-debugger", rule, {
  valid: ["work();"],
  invalid: [{
    code: "debugger;",
    errors: [{
      messageId: "forbidden", line: 1, column: 1, endLine: 1, endColumn: 10,
    }],
  }],
  assertionOptions: { requireMessage: "messageId", requireLocation: true },
});
```

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Explicit color preference in custom formatters
Version boundary: Added in 10.0.0

The second argument to a formatter's `format()` method includes a `color` property when the CLI specifies a color preference. `--color` sets it to `true` and `--no-color` sets it to `false`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Optional parse timing
Version boundary: Changed in 10.11.0

The `TimePass` type and documentation allow `parse` to be absent.

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

## Core rule options and selectors

### Explicit `radix` settings
Version boundary: Deprecated in 10.0.0

The `radix` rule deprecates the explicit option values `"always"` and `"as-needed"`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Computed `Number.parseInt` and signed radixes
Version boundary: Changed in 10.7.0

`radix` checks computed calls such as `Number["parseInt"]("10")` and reports invalid signed numeric radixes such as `-2` in `parseInt("10", -2)`.

Source: <https://github.com/eslint/eslint/releases?page=1>

### TypeScript `this` parameters in `max-params`
Version boundary: Added in 10.0.0

Use `"max-params": ["error", { max: 2, countThis: "never" }]` to exclude any TypeScript `this` parameter when counting parameters. The new `countThis` option supersedes the deprecated `countVoidThis`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Duplicate flags in `no-invalid-regexp` options
Version boundary: Changed in 10.0.0

The rule's array of extra allowed flags must contain unique entries.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Custom error classes in `preserve-caught-error`
Version boundary: Added in 10.7.0

Use `"preserve-caught-error": ["error", { errorClassNames: ["AppError"] }]` to have the rule check your custom error class when it verifies that a newly thrown error preserves the caught error.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Constructor callbacks in `max-nested-callbacks`
Version boundary: Added in 10.7.0

The rule has an option that controls whether callbacks passed to constructors count toward the nesting limit.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Relational checks and built-in calls in `no-constant-binary-expression`
Version boundary: Changed in 10.6.0

Use `"no-constant-binary-expression": ["error", { checkRelationalComparisons: true }]` to enable checks of relational comparisons. The rule also recognizes built-in `Symbol()` and `BigInt()` calls in its constant-expression analysis.

Source: <https://github.com/eslint/eslint/releases?page=1>

### `:is()` alias in AST selectors
Version boundary: unversioned, documented as of 2026-08-19

Use `:is()` as an alias for `:matches()` to match any of several AST selectors. This config reports both `for…in` and `for…of` loops.

```js
export default [{
  rules: {
    "no-restricted-syntax": ["error", ":is(ForInStatement, ForOfStatement)"],
  },
}];
```

Source: <https://github.com/eslint/eslint/releases?page=2>

## Language and scope checks

### Default `globalThis` shadowing check
Version boundary: Changed in 10.0.0

When enabled with default options, `no-shadow-restricted-names` now reports bindings that shadow `globalThis`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### `Array.fromAsync` callback returns
Version boundary: Changed in 10.0.0

`array-callback-return` now checks the mapping callback passed to `Array.fromAsync()` for missing returns.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Browser `self` in `no-implied-eval`
Version boundary: Changed in 10.0.0

`no-implied-eval` now covers calls through `self`, such as `self.setTimeout("tick()", 0)`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### `Temporal` in ES2026
Version boundary: Added in 10.2.0

`Temporal` is included in the ES2026 globals. `no-obj-calls` now reports calls such as `Temporal()`.

Source: <https://github.com/eslint/eslint/releases?page=2>

### `globalThis` in `no-obj-calls`
Version boundary: Changed in 10.13.0

`no-obj-calls` reports calls to the global `globalThis`, such as `globalThis()`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.13.0>

### Meta-properties in identifier rules
Version boundary: Changed in 10.8.1

`id-denylist` and `id-match` skip names in meta-properties such as `import.meta` and `new.target`.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Sequence expressions in `for-direction`
Version boundary: Changed in 10.4.0

`for-direction` checks sequence expressions in loop updates. For example, it can report `i--` in an update of `i--, j++` when the loop condition is `i < 10`.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Labeled continues in `no-unsafe-finally`
Version boundary: Changed in 10.11.0

`no-unsafe-finally` reports a labeled `continue` that jumps from a `finally` block to a loop outside that block.

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

### `yield*` in `no-unsafe-optional-chaining`
Version boundary: Changed in 10.13.0

`no-unsafe-optional-chaining` checks `yield*` operands. It can report `yield* obj?.items` because optional chaining can supply `undefined` where `yield*` needs an iterable.

Source: <https://github.com/eslint/eslint/releases/tag/v10.13.0>

### Type assertions in `no-invalid-this`
Version boundary: Changed in 10.15.0

`no-invalid-this` accounts for TypeScript type assertions when checking uses of `this`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Type assertions on callees in `no-invalid-this`
Version boundary: Changed in 10.16.0

`no-invalid-this` also handles TypeScript type assertions on the callee of a call expression.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

### Inline type imports in `no-shadow`
Version boundary: Changed in 10.15.0

`no-shadow` considers the `type` modifier on individual import specifiers, such as `type Widget` in `import { createWidget, type Widget } from "./widgets.js"`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Type-only import-equals declarations in `no-shadow`
Version boundary: Changed in 10.16.0

`no-shadow` accounts for type-only TypeScript import-equals declarations such as `import type Widget = require("./widget.js")`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

### References inside IIFEs in `no-use-before-define`
Version boundary: Changed in 10.13.0

`no-use-before-define` can report references inside immediately invoked function expressions, such as the reference to `value` in `(() => value)(); const value = 1;`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.13.0>

### Heritage clauses and qualified types in `no-use-before-define`
Version boundary: Changed in 10.16.0

`no-use-before-define` handles TypeScript heritage clauses and qualified type names when checking references before their declarations.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

## Function and object checks

### Global built-in exemptions in `new-cap`
Version boundary: Changed in 10.11.0

`new-cap` exempts built-ins only when the reference resolves to the global built-in. A local binding that shadows a built-in name is subject to the rule's capitalization checks.

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

### Astral letters in `new-cap`
Version boundary: Changed in 10.12.0

`new-cap` applies its capitalization checks to Unicode letters outside the Basic Multilingual Plane, such as the lowercase Deseret letter in `new 𐐨()`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.12.0>

### Prototype properties in `prefer-object-spread`
Version boundary: Changed in 10.11.0

`prefer-object-spread` ignores `__proto__` properties when checking `Object.assign()` calls for conversion to object spread.

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

### Quoted constructor names in `object-shorthand`
Version boundary: Changed in 10.11.0

With `ignoreConstructors: true`, `object-shorthand` also exempts quoted constructor names, such as `"Widget"` in `{ "Widget": function () {} }`.

```js
export default [{
  rules: {
    "object-shorthand": ["error", "always", { ignoreConstructors: true }],
  },
}];
```

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

### Prototype properties in `object-shorthand`
Version boundary: Changed in 10.11.0

`object-shorthand` skips `__proto__` properties. The `__proto__: value` form in an object literal can set its prototype.

Source: <https://github.com/eslint/eslint/releases/tag/v10.11.0>

### Methods using `super` in `object-shorthand`
Version boundary: Changed in 10.14.0

`object-shorthand` withholds an autofix when rewriting a method that uses `super` would produce invalid code.

Source: <https://github.com/eslint/eslint/releases/tag/v10.14.0>

### Property descriptors in `func-name-matching`
Version boundary: Changed in 10.14.0

`func-name-matching` accounts for property descriptors when checking whether function names match their properties.

Source: <https://github.com/eslint/eslint/releases/tag/v10.14.0>

### Inferred names in `func-names`
Version boundary: Changed in 10.15.0

With `"as-needed"`, `func-names` accounts for `__proto__` properties and assignment targets when deciding whether a function needs an explicit name.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Descriptor keys in `accessor-pairs`
Version boundary: Changed in 10.15.0

`accessor-pairs` recognizes string-literal and computed keys in property descriptors, such as `"get"` and `["set"]`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

## Core rule diagnostic locations

### Diagnostic locations for core rules
Version boundary: Changed in 10.5.0

`no-with` reports at the `with` keyword, and `max-depth` reports at the relevant keyword. `max-lines-per-function`, `max-nested-callbacks`, and `max-statements` report at the function head.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Diagnostic location in `default-case`
Version boundary: Changed in 10.15.0

`default-case` reports at the head of the `switch` statement.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

## Autofixes and suggestions

### `no-var` autofix behavior
Version boundary: Changed in 10.1.0

`no-var` can autofix declarations in TypeScript module blocks. It withholds the fix when a variable is used before its declaration.

Source: <https://github.com/eslint/eslint/releases?page=2>

### `require()` calls in `one-var`
Version boundary: unversioned, documented as of 2026-10-30

With `separateRequires: true`, `one-var` matches any `require()` call in the declarations it checks, including calls with a variable argument such as `require(moduleName)`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.12.0>

### Combined `no-var` and `one-var` autofixes
Version boundary: Changed in 10.13.0

When `no-var` and `one-var` autofix together, ESLint avoids producing a redeclared `let` binding.

Source: <https://github.com/eslint/eslint/releases/tag/v10.13.0>

### Inline type imports in `no-useless-rename` autofixes
Version boundary: Changed in 10.15.0

When removing a redundant import alias such as `type Widget as Widget`, the autofix preserves the inline `type` modifier.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Generic callbacks in `prefer-arrow-callback` autofixes
Version boundary: Changed in 10.15.0

The autofix preserves TypeScript type parameters when converting a generic function callback to an arrow function.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Suggestions in `no-compare-neg-zero`
Version boundary: Added in 10.7.0

`no-compare-neg-zero` can offer suggestions for reported comparisons against negative zero.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Suggestions for unused private class members
Version boundary: Added in 10.3.0

`no-unused-private-class-members` can offer suggestions for reported private members.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Suggestions for `super` in `no-prototype-builtins`
Version boundary: Changed in 10.15.0

`no-prototype-builtins` withholds its suggestion for reported calls on `super`, such as `super.hasOwnProperty(key)`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

### Suggestions in `no-new-native-nonconstructor`
Version boundary: Added in 10.16.0

`no-new-native-nonconstructor` can offer suggestions when it reports `new` on a native function that cannot be constructed, such as `new Symbol()`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

### Nullish comparison suggestions in `eqeqeq`
Version boundary: Added in 10.16.0

For a loose null comparison such as `value == null`, `eqeqeq` can suggest strict comparisons against both `null` and `undefined`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

### Suggestions in `no-eq-null`
Version boundary: Added in 10.16.0

`no-eq-null` can offer suggestions for reported loose comparisons with `null`.

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>
