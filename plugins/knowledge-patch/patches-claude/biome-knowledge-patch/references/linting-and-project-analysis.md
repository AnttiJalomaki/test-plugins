# Linting and Project Analysis

## Replace and configure rule paths

### Early lint rule replacements

(biome-changelog-v1-part-002)

Version 1.0.0 removes `useCamelCase` in favor of `useNamingConvention` and leaves extra semicolons to the formatter after removing `complexity/noExtraSemicolon`. Version 1.2.0 removes `noConfusingArrow`, 1.3.0 renames `noExcessiveComplexity` to `noExcessiveCognitiveComplexity` and sets its default threshold to 15, and 1.4.0 deprecates `correctness/noNewSymbol` in favor of `correctness/noInvalidNewBuiltin`.

### Legacy rule names

(biome-changelog-v1-part-001)

Replace `nursery/useGroupedTypeImport` with `style/useImportType` in 1.6.0. Rename `noSemicolonInJsx` to `noSuspiciousSemicolonInJsx` in 1.6.3 and `noEvolvingAny` to `noEvolvingTypes` in 1.8.0.

### Deprecated lint rule paths

(1.9-guide)

- Replace `correctness/noInvalidNewBuiltin` with `correctness/noInvalidBuiltinInstantiation`.
- Replace `style/useSingleCaseStatement` with `correctness/noSwitchDeclarations`.
- Replace `suspicious/noConsoleLog` with `suspicious/noConsole`.

### Removed anchor rule

(2.3.0)

Replace `nursery/useAnchorHref` with `a11y/useValidAnchor`.

### Rules promoted from nursery

(1.7-guide)

Use the new group when configuring a promoted rule.

- `complexity` has `noExcessiveNestedTestSuites` and `noUselessTernary`.
- `correctness` has `useJsxKeyInIterable`.
- `performance` has `noBarrelFile` and `noReExportAll`.
- `style` has `noNamespaceImport` and `useNodeAssertStrict`.
- `suspicious` has `noDuplicateTestHooks`, `noExportsInTest`, `noFocusedTests`, `noSkippedTests`, and `noSuspiciousSemicolonInJsx`.

### Rules promoted from nursery

(1.8.0)

Update configurations that still use the nursery group for `useImportRestrictions`, `noNodejsModules`, `useArrayLiterals`, `noConstantMathMinMaxClamp`, or `noFlatMapIdentity`.

### Stable JavaScript rule paths

(1.9-guide)

Use the stable groups when configuring these newly stabilized rules.

- `a11y` has `noLabelWithoutControl`, `useFocusableInteractive`, and `useSemanticElements`.
- `complexity` has `noUselessStringConcat`, `noUselessUndefinedInitialization`, and `useDateNow`.
- `correctness` has `noUndeclaredDependencies`, `noUnusedFunctionParameters`, and `useImportExtensions`.
- `performance` has `useTopLevelRegex`.
- `style` has `noDoneCallback`, `noYodaExpression`, `useConsistentBuiltinInstantiation`, `useDefaultSwitchClause`, `useExplicitLengthCheck`, `useThrowNewError`, and `useThrowOnlyError`.
- `suspicious` has `noEvolvingTypes`, `noMisplacedAssertion`, `noReactSpecificProps`, `useErrorMessage`, and `useNumberToFixedDigitsArgument`.

### Rules promoted from nursery

(2.3.0)

Update rule configurations to use the stable groups.

- `correctness` now has `useImageSize` and `useQwikClasslist`.
- `security` now has `noSecrets`.
- `style` now has `useConsistentTypeDefinitions` and `useReactFunctionComponents`.
- `suspicious` now has `noNonNullAssertedOptionalChain`.

### Stable lint rule paths

(2.4-guide)

Update rule configurations that still use `nursery` for these promoted rules.

- `correctness` has `noUnresolvedImports`, `noVueReservedProps`, `noVueReservedKeys`, `noVueDataObjectDeclaration`, `noNextAsyncClientComponent`, `noVueDuplicateKeys`, `noVueSetupPropsReactivityLoss`, `useQwikMethodUsage`, and `useQwikValidLexicalScope`.
- `suspicious` has `noImportCycles`, `noDeprecatedImports`, `noReactForwardRef`, `noUnusedExpressions`, `noEmptySource`, `useDeprecatedDate`, and `noDuplicateDependencies`.
- `complexity` has `noUselessUndefined`, `useMaxParams`, and `noUselessCatchBinding`.
- `style` has `useConsistentArrowReturn` and `noJsxLiterals`.

### Rules promoted from nursery

(2.5-guide)

Update config keys and suppression categories to use the stable groups below. Four rules also changed names. `noFloatingClasses` became `noUnusedInstantiation`, `noMultiStr` became `noMultilineString`, `useFind` became `useArrayFind`, and `useSpread` became `useSpreadOverApply`.

- `correctness` gains `noBeforeInteractiveScriptOutsideDocument` and `noUnusedInstantiation`. Recommended additions are `noDuplicateAttributes`, `noDuplicateArgumentNames`, `noDuplicateInputFieldNames`, `noDuplicateVariableNames`, `noDuplicateEnumValueNames`, `useLoneAnonymousOperation`, and `useInlineScriptId` (Next.js domain). The recommended Vue additions are `noVueVIfWithVFor`, `useVueValidVBind`, `useVueValidVElse`, `useVueValidVElseIf`, `useVueValidVHtml`, `useVueValidVIf`, `useVueValidVOn`, `useVueValidVText`, `useVueValidTemplateRoot`, `useVueValidVCloak`, `useVueValidVOnce`, `useVueValidVPre`, and `useVueVForKey`.
- `suspicious` gains `noShadow`, `noUnnecessaryConditions`, `noParametersOnlyUsedInRecursion`, `noUnknownAttribute`, `useArraySortCompare`, `noForIn`, `noDuplicatedSpreadProps`, `noEqualsToNull`, `noReturnAssign`, `noNestedPromises`, `noLeakedRender`, `noDuplicateGraphqlOperationName`, and `useRequiredScripts`. Recommended additions are `noProto`, `noDuplicateEnumValues`, `noDeprecatedMediaType`, `noUndeclaredEnvVars` (Turborepo domain), and `noVueArrowFuncInWatch` (Vue domain).
- `style` gains `useVueDefineMacrosOrder`, `noIncrementDecrement`, `noContinue`, `useSpreadOverApply`, `noTernary`, `noMultilineString`, `noMultiAssign`, `noExcessiveClassesPerFile`, `noExcessiveLinesPerFile`, `noVueOptionsApi`, `useErrorCause`, `useConsistentEnumValueType`, `useConsistentMethodSignatures`, `useGlobalThis`, `useDestructuring`, `noHexColors`, `useConsistentGraphqlDescriptions`, `noRootType`, `useLoneExecutableDefinition`, and `useInputName`. Recommended Vue additions are `useVueMultiWordComponentNames`, `useVueHyphenatedAttributes`, `useVueConsistentVBindStyle`, and `useVueConsistentVOnStyle`.
- `complexity` gains `useArrayFind`, `noRedundantDefaultExport`, `noUselessReturn`, and `noDivRegex`.
- `performance` gains `noSyncScripts`, `noJsxPropsBind`, and `useVueVapor`.
- `security` gains `noScriptUrl`, which is recommended.
- `a11y` gains `noAmbiguousAnchorText`, which is recommended.

## Find added rules

### New nursery rules

(1.7-guide)

The 1.7 nursery includes these rule IDs. Nursery rules are exempt from semantic versioning.

- `nursery/noConstantMathMinMaxClamp`
- `nursery/noDoneCallback`
- `nursery/noDuplicateElseIf`
- `nursery/noEvolvingTypes`
- `nursery/noFlatMapIdentity`
- `nursery/noMisplacedAssertion`

### Lint rules added in 1.7.2 and 1.7.3

(1.7.0)

1.7.2 adds `noUselessUndefinedInitialization`, `nursery/noReactSpecificProps`, `nursery/useArrayLiterals`, `nursery/useDefaultSwitchClause`, and the initially misspelled `nursery/useConsistentBuiltinInstatiation`. In 1.7.3 use `nursery/useConsistentBuiltinInstantiation` and look for the new `nursery/noUselessStringConcat` and `nursery/useExplicitLengthCheck` rules.

### New nursery rules

(1.8.0)

- JavaScript and accessibility rules include `useDateNow`, `useErrorMessage`, `useThrowOnlyError`, `useImportExtensions`, `useNumberToFixedDigitsArgument`, `useThrowNewError`, `useTopLevelRegex`, `noYodaExpression`, `noUnusedFunctionParameters`, and `useSemanticElements`.
- CSS rules include `noCssEmptyBlock`, `noDuplicateAtImportRules`, `noDuplicateFontNames`, `noDuplicateSelectorsKeyframeBlock`, `noImportantInKeyframe`, `noInvalidPositionAtImportRule`, `noUnknownFunction`, `noUnknownMediaFeatureName`, `noUnknownProperty`, `noUnknownPseudoElement`, `noUnknownUnit`, `noUnmatchableAnbSelector`, and `useGenericFontNames`.
- 1.8.2 adds `noSubstr`, `useConsistentCurlyBraces`, `useValidAutocomplete`, and `noShorthandPropertyOverrides`. 1.8.3 adds `useDeprecatedReason` and `noExportedImports`.

### New nursery rules

(1.9-guide)

CSS gains `noDuplicateCustomProperties`, `noUnknownPseudoClass`, and `noValueAtRule` in the `nursery` group. `nursery/noIrregularWhitespace` covers both CSS and JavaScript.

The JavaScript and TypeScript additions to `nursery` include `noCommonJs`, `noDynamicNamespaceImportAccess`, `noEnum`, `noRestrictedTypes`, `noSecrets`, `noUselessEscapeInRegex`, `useConsistentMemberAccessibility`, and `useTrimStartEnd`.

### Additional lint rules and a CSS rule rename

(1.9.0)

- 1.9.0 adds `nursery/useAriaPropsSupportedByRole` and `nursery/useStrictMode`. Replace `nursery/noUnknownSelectorPseudoElement` with `nursery/noUnknownPseudoElement`.
- 1.9.1 adds `nursery/noProcessEnv`.
- 1.9.2 adds `nursery/noMissingVarFunction` and `nursery/useComponentExportOnlyModules` for React Refresh-compatible component exports.
- 1.9.3 adds `noDescendingSpecificity`, `noNestedTernary`, `noTemplateCurlyInString`, and `noOctalEscape`.
- 1.9.4 adds `useGuardForIn`, `noDocumentCookie`, `noDocumentImportInPage`, `noDuplicateProperties`, `noHeadElement`, `noHeadImportInDocument`, `noImgElement`, `noUnknownTypeSelector`, `useAtIndex`, `noUselessStringRaw`, `nursery/useCollapsedIf`, `useGoogleFontDisplay`, and `useExportsLast`.

### New lint rules

(2.1.0)

Biome 2.1 adds rules for implicit coercion and unified type signatures, along with `noAlert`, `noMagicNumbers`, `noMisusedPromises`, `noUnassignedVariables`, and `useReadonlyClassProperties`.

### Additional lint rules

(2.4.0)

- In 2.4.5, `nursery/useNullishCoalescing` catches `||` fallbacks on potentially nullish operands, and `nursery/useArraySome` prefers `.some()` for existence checks such as `filter(...).length > 0` and also covers ES2025 iterator helpers. `nursery/useNamedCaptureGroup` and `nursery/useUnicodeRegex` check regex literals and `RegExp` constructors for named groups and the `u` or `v` flag, respectively.
- In 2.4.7, `nursery/useImportsFirst` requires imports before other statements.
- In 2.4.9, `nursery/noInlineStyles` flags inline styles in HTML, JSX, and `React.createElement` calls. `useConsistentMethodSignatures` gains an unsafe fix that converts between method and property signatures.
- In 2.4.10, `nursery/noImpliedEval` flags string arguments to timer functions, and `nursery/noUnsafePlusOperands` flags `+` and `+=` with object-like, `symbol`, `unknown`, or `never` operands, or with a mix of `number` and `bigint`.

## Set severities, fix policy, groups, and domains

### Disable recommended rules in one group

(1.7.0)

Set the group's `all` to `false` to disable its recommended rules with the top-level `recommended` setting set to `true` or omitted.

```json
{ "linter": { "rules": { "recommended": true, "suspicious": { "all": false } } } }
```

### Lint presets and overrides

(biome-changelog-v1-part-001)

Starting in 1.5.3, a lint override enables the recommended preset only when the override requests it. In 1.6.4, an explicitly enabled rule can run even when its group's `recommended` or `all` is `false`.

```json
{ "linter": { "rules": { "suspicious": { "all": false, "noDebugger": "error" } } } }
```

### Lint settings for an entire group

(2.0-guides)

A group under `linter.rules` accepts `"on"` to enable its rules at their individual default severities, `"off"` to disable the group, or `"info"`, `"warn"`, or `"error"` to assign a uniform severity. On stable builds, use `nursery: { "recommended": true }` to opt into recommended nursery rules even when the top-level recommended set is enabled.

```json
{ "linter": { "rules": { "a11y": "warn", "nursery": { "recommended": true } } } }
```

### Per-rule fix policy

(1.8.0)

Set `fix` alongside a rule's `level` to classify its code action as `safe` or `unsafe`, or set it to `none` to suppress the action.

```json
{ "linter": { "rules": { "style": { "useTemplate": { "level": "warn", "fix": "safe" } } } } }
```

### Informational lint severity

(1.8.0)

A rule can use `"info"` as its severity, for example `"noDebugger": "info"`. Informational diagnostics leave the exit status unaffected, including when `--error-on-warnings` is set.

### Dependency-activated lint domains

(2.0-guides)

Set a domain under `linter.domains` to `"recommended"` for its recommended rules outside the nursery, `"all"` for all of its rules including nursery rules, or `"none"` to disable it. Declared dependencies can activate domains automatically. For example, `react` activates with React 16 or newer, `next` with Next.js 14 or newer, `vue` with Vue 3 or newer, and `test` with `jest` ≥26, `mocha` ≥8, `ava` ≥2, or `vitest` ≥1. The test domain recognizes globals such as `describe`, `it`, and `expect`. The `playwright` domain activates with `@playwright/test` ≥1 and recognizes `test` and `expect`. React and Solid domain rules can conflict.

```json
{ "linter": { "domains": { "react": "recommended", "solid": "none" } } }
```

### React-domain rule membership

(2.3.0)

Automatic enablement for these rules now depends on the React domain being enabled explicitly or on React being detected in the nearest `package.json`. The domain's recommended rules now include `correctness/noChildrenProp`, `security/noDangerouslySetInnerHtml`, `security/noDangerouslySetInnerHtmlWithChildren`, and `suspicious/noArrayIndexKey`. The domain also includes `correctness/noReactPropAssignments` and `style/useComponentExportOnlyModules`.

### Type-domain membership

(2.4-guide)

The `types` domain now includes `useArraySortCompare`, `useAwaitThenable`, `useFind`, `useRegexpExec`, `noUnnecessaryConditions`, and `noMisusedPromises`.

### Lint groups and automatic domain activation

(2.4.0)

From 2.4.7, dependency detection can activate domains even when `linter.domains` is configured. From 2.4.9, setting a whole group such as `linter.rules.correctness` to `"error"` enables its domain-specific rules only if the corresponding domain or the individual rule is also enabled.

### Additional lint rule options

(2.5-guide)

New options include `noUnusedVariables.ignore`, `useIterableCallbackReturn.allowImplicit`, `noUndeclaredDependencies.bundleDependencies`, and `noImplicitCoercions.allowDoubleNegation`. `useNumericSeparators` also gains grouping options.

## Scan projects and infer types

### Project and type-aware lint rules

(2.0-guides)

The `project` domain enables module-graph analysis for rules such as `noPrivateImports`. The `types` domain also enables type inference. Use `"types": "all"` to try its nursery rules, such as `noFloatingPromises`, or enable the rule you need individually.

```json
{ "linter": { "domains": { "project": "recommended", "types": "all" } } }
```

### Type-aware linting and scanning

(2.0.0)

JavaScript and TypeScript projects can run type-aware lint rules without installing the `typescript` package. By default, the scanner only discovers nested configuration files. Enabling project rules triggers indexing of project files and dependencies in `node_modules`.

### Package-local manifests in monorepos

(2.0.0)

Lint rules that read `package.json` use the manifest of the package that contains the file being linted.

### Scanner scope for targeted runs

(2.1.0)

With project rules disabled, the scanner uses the requested files and directories, or the working directory for a run without path arguments, to limit the scan. With project rules enabled, the scanner covers the entire project.

### Broader promise inference

(2.1.0)

`noFloatingPromises` can now flag promises from reachable logical and ternary branches and arrays of promises returned by `map` with an async callback. Type inference also covers getters, call signatures, and comma expressions.

```js
true && Promise.reject("reachable"); // Reported
false && Promise.reject("unreachable"); // Skipped
const condition = Math.random() > 0.5;
condition ? Promise.reject("possible") : null; // Reported
[1, 2, 3].map(async (x) => x + 1); // Reported
```

### Type inference for errors and indexed calls

(2.5.3)

Type-aware linting now has better inference for `Error(...)`, `new Error(...)`, and indexed function calls such as `handlers[0]()`. It treats `Error#stack` as optional.

### Promise linting in cycles and with await

(2026-09-biomejs-biome-release-notes)

`noFloatingPromises` can detect unhandled chains from imports in a module cycle when the export's type is nonrecursive. It accepts a statement such as `await getPromise()` even when an overload returns a promise alias, and still flags an awaited array of promises whose elements remain unhandled.

### Promise returns from generic class methods

(2026-11-biomejs-biome-release-notes)

`noFloatingPromises` detects unhandled promises returned by generic class methods, such as an unawaited `factory.create<Promise<void>>()`.

## Resolve imports and enforce dependency policy

### TypeScript ambient modules

(1.7.0)

`useNodejsImportProtocol`, `useNodeAssertStrict`, `noRestrictedImports`, and `noNodejsModules` skip `declare module` statements.

### Dependency linting

(1.9.0)

`noUndeclaredDependencies` accepts self-imports by package name. In 1.9.1 it recognizes DefinitelyTyped type imports and `bun` imports and exempts `@/` imports. In 1.9.3 it recognizes bare Node.js built-ins such as `fs`. `noNodejsModules` exempts type-only imports and dependencies whose names happen to match a Node.js built-in.

### Dependency declarations and package specifiers

(biome-changelog-v1-part-001)

For `noUndeclaredDependencies`, 1.6.0 exempts imports with protocols such as `node:`, `bun:`, `jsr:`, and `https:`. Version 1.6.1 recognizes declared packages in subpath imports such as `@mui/material/Button`, 1.6.2 accepts `peerDependencies` and `optionalDependencies` and skips `declare module` statements, and 1.9.4 accepts dependency names containing dots.

### Import extension suggestions in 1.8.3

(1.8.0)

Set `options.suggestedExtensions` on `nursery/useImportExtensions` to control the extensions the rule suggests.

### Import extension mappings

(2.4-guide)

Set `options.extensionMappings` on `correctness/useImportExtensions` to map a source file extension to the extension required in imports. For example, `{ "ts": "js" }` requires `.js` specifiers for TypeScript files.

### TypeScript base URL resolution

(2.3.0)

Biome now honors `compilerOptions.baseUrl` in `tsconfig.json` when resolving imports.

### Import resolution and cycle detection

(2.4.0)

In 2.4.5, `noUnresolvedImports` recognizes `node:` built-ins, package `typings` entries, and aliased and namespace re-exports. In 2.4.8, the resolver selects the more specific matching package `exports` pattern, such as `./features/*` over `./*`.

From 2.4.6, `noImportCycles` excludes `node_modules` from cycle detection.

### pnpm catalog resolution

(2.5-guide)

Set `javascript.resolver.experimentalPnpmCatalogs` to `true` to resolve dependencies from default and named pnpm catalogs.

```json
{ "javascript": { "resolver": { "experimentalPnpmCatalogs": true } } }
```

### Bun runtime imports

(2026-09-biomejs-biome-release-notes)

Biome 2.5.12's `noUnresolvedImports` recognizes `bun`, `bun:bundle`, `bun:ffi`, `bun:jsc`, `bun:sqlite`, and `bun:test` as runtime built-ins. Enable `nursery/noBunModules` to forbid imports of Bun built-ins in code that needs to run elsewhere.

```json
{ "linter": { "rules": { "nursery": { "noBunModules": "error" } } } }
```

### Dependency license policy in 2.4.9

(2.4.0)

Enable `nursery/noUntrustedLicenses` to flag invalid dependency licenses and enforce a project policy. `options.allow` and `options.deny` take license lists, with `deny` taking precedence. `requireOsiApproved` and `requireFsfLibre` require OSI approval and FSF libre classification, respectively.

```json
{
  "linter": { "rules": { "nursery": {
    "noUntrustedLicenses": {
      "level": "error",
      "options": { "allow": ["MIT"], "deny": ["AGPL-3.0-only"], "requireOsiApproved": true }
    }
  } } }
}
```

### Replaceable dependencies

(2.5-guide)

`noRestrictedDependencies` uses the e18e replacement data to flag dependencies with native or lighter alternatives or that are deprecated.

## Configure names, filenames, and classes

### Filename and variable naming

(1.7.0)

`useFilenamingConvention` accepts a leading `+`, as used by SvelteKit and Vike. `useNamingConvention` accepts PascalCase local and top-level variables, and preserves names in shorthand object destructuring such as `const { Strange_Style } = obj`.

### Custom naming conventions

(1.8.0)

`style/useNamingConvention` accepts `options.conventions`. This convention requires an underscore prefix and a camelCase name for private class members.

```json
{
  "linter": {
    "rules": {
      "style": {
        "useNamingConvention": {
          "level": "error",
          "options": {
            "conventions": [
              { "selector": { "kind": "classMember", "modifiers": ["private"] },
                "match": "_(.*)", "formats": ["camelCase"] }
            ]
          }
        }
      }
    }
  }
}
```

### Filename conventions

(1.9.0)

`useFilenamingConvention` accepts catch-all route filenames such as `[...slug].js` and `[[...slug]].js` with alphanumeric parameter names. It accepts purely numeric names and names made of single-case letters such as `안녕하세요`. In 1.9.2, a digit prefix is treated as lowercase for case checks, and configured formats also apply to extensions. In 1.9.4, `export { A as Button }` allows the filename `Button` based on the exported name.

### ASCII-only names

(biome-changelog-v1-part-001)

Biome 1.6.0 adds `options.requireAscii` to `useNamingConvention` and `useFilenamingConvention`. This check is off by default in v1.

```json
{ "level": "warn", "options": { "requireAscii": true } }
```

### Naming convention selectors

(biome-changelog-v1-part-001)

Custom `useNamingConvention` conventions can target abstract classes starting in 1.9.0 and readonly index signatures starting in 1.9.4.

### Import and export namespace naming

(biome-changelog-v1-part-002)

In 1.1.2, `useNamingConvention` accepts PascalCase import namespaces such as `import * as React from "react"`. It rejects CONSTANT_CASE export namespaces such as `export * as MY_NAMESPACE from "./lib.js"`.

### Tailwind variant sorting in 1.8.3

(1.8.0)

`useSortedClasses` handles known variants and dynamic variants such as `has-[.custom-class]`. Arbitrary variants sort after known ones. Screen variants such as `sm:` and `max-md:` are unsupported in this release.

### Utility classes in object members

(biome-changelog-v1-part-001)

Version 1.6.4 extends `useSortedClasses` to object property members.

### Conflicting Tailwind utilities

(2026-11-biomejs-biome-release-notes)

`nursery/noTailwindConflictingClasses` reports utilities that set the same CSS properties on one element, such as `className="flex grid"`.

## Analyze unused bindings, interfaces, and overloads

### Linting TypeScript, JSON, and Svelte

(1.9.0)

`noUnusedVariables` now checks TypeScript declaration files with imports or exports. Starting in 1.9.3, `noUnusedFunctionParameters` allows omitted bindings alongside an object rest binding, as in `function f({ a, ...rest }) { return rest; }`. `noDuplicateObjectKeys` checks JSON and JSONC, and `noUndeclaredVariables` recognizes Svelte 5 runes in `.svelte`, `.svelte.js`, and `.svelte.ts` files.

### Rest siblings in function parameters

(2.1.0)

Set `ignoreRestSiblings` on `noUnusedFunctionParameters` to allow unused bindings alongside an object rest binding in a destructured parameter.

```json
{
  "linter": {
    "rules": {
      "correctness": {
        "noUnusedFunctionParameters": {
          "level": "warn",
          "options": { "ignoreRestSiblings": true }
        }
      }
    }
  }
}
```

### TypeScript overload exceptions

(2.4-guide)

Set `options.ignoreDifferentlyNamedParameters` or `options.ignoreDifferentJsDoc` to `true` on `useUnifiedTypeSignatures` to exempt overloads with differing parameter names or JSDoc comments, respectively.

### Unused bindings in early 1.x

(biome-changelog-v1-part-002)

In 1.2.0, `noUnusedVariables` skips all TypeScript declaration files. In regular source files, self-writes such as `count++` or a self-reference such as `interface I { next(): I }` do not by themselves make a declaration used. In 1.3.0, the rule also checks unused type parameters.

### TypeScript declaration merging

(2026-09-biomejs-biome-release-notes)

`noUnusedVariables` treats every declaration in a merged interface as used when the interface is referenced. A reference to a merged namespace also counts as a use of the associated value declaration.

### Empty interfaces with a base type

(biome-changelog-v1-part-002)

In 1.5.0, `noEmptyInterface` allows an empty interface with an `extends` clause. This lets a module augmentation reuse members from another interface with a declaration such as `interface ExistingInterface extends Extension {}`.

### Decorated constructors and fix safety

(biome-changelog-v1-part-002)

In 1.1.2, `noUselessConstructor` exempts decorated classes and constructors with decorated parameters. Starting in 1.2.0, removing a constructor through this rule requires unsafe fixes.

## Check expressions, callbacks, and runtime APIs

### Computed prototype keys

(1.7.0)

`useLiteralKeys` leaves object properties like `{ ["__proto__"]: null }` computed, preserving the ordinary property semantics.

### Quoted property names

(biome-changelog-v1-part-001)

Starting in 1.8.1, `useLiteralKeys` leaves quoted member names such as `{ "prop": 0 }` to the formatter's `javascript.formatter.quoteProperties` setting.

### Lint rule options for domains and loose equality

(1.9.0)

Set `a11y/noBlankTarget`'s `options.allowDomains` to a list such as `["example.com", "example.org"]` to exempt those domains. `suspicious/noDoubleEquals` allows loose comparisons with `null` by default. Set `options.ignoreNull` to `false` to report those comparisons too.

### Self-closing JSX elements

(biome-changelog-v1-part-001)

Biome 1.9.3 lets `useSelfClosingElements` exempt native HTML elements. Set `options.ignoreHtmlElements` to keep empty elements such as `<script></script>` paired while still checking custom components.

```json
{ "level": "warn", "options": { "ignoreHtmlElements": true } }
```

### forEach callback returns

(2.4-guide)

Set `options.checkForEach` to `false` on `useIterableCallbackReturn` to allow `forEach()` callbacks to return values while keeping the rule's other checks.

### Indexed forEach callbacks

(biome-changelog-v1-part-002)

In 1.5.0, `noForEach` reports callbacks with zero or one parameter. It allows callbacks with an index parameter, such as `items.forEach((item, index) => visit(item, index))`.

### Optional chaining in TypeScript expressions

(2.5.3)

`noUnsafeOptionalChaining` now reports unsafe chains wrapped in `as`, `satisfies`, angle-bracket type assertions, and instantiation expressions. For example, it flags `new (value?.constructor as Constructor)()`.

### Bracket access to process environment variables

(2.5.3)

`noProcessEnv` now reports bracket access such as `process["env"]` and `env["NODE_ENV"]` when `env` is imported from `node:process`.

### Receiver exceptions for DOM query linting

(2.5.3)

Set `options.ignore` on `useDomQuerySelector` to an array of receiver identifiers. This rule configuration exempts calls such as `legacyDom.getElementById("panel")`.

```json
{
  "level": "warn",
  "options": { "ignore": ["legacyDom"] }
}
```

### Drizzle ORM lint rules in 2.4.8

(2.4.0)

`noDrizzleUpdateWithoutWhere` and `noDrizzleDeleteWithoutWhere` flag Drizzle update and delete calls that omit a `.where()` clause.

### Unmodified loop conditions

(2026-09-biomejs-biome-release-notes)

`nursery/noUnmodifiedLoopCondition` flags condition variables that the loop never changes, such as `node` in `while (node) { process(node); }`.

### Receiver checks outside classes

(2026-09-biomejs-biome-release-notes)

`nursery/noThisOutsideOfClass` flags `this` outside class members. TypeScript functions with an explicit receiver parameter, such as `function getName(this: Person) { return this.name; }`, are allowed.

### Nested min and max calls

(2026-09-biomejs-biome-release-notes)

`nursery/useFlatMathMinMax` offers a fix that flattens nested calls to the same method, such as `Math.max(Math.max(a, b), c)` into `Math.max(a, b, c)`.

### Modern Math APIs

(2026-09-biomejs-biome-release-notes)

`nursery/useModernMathApis` reports patterns with direct Math API equivalents, such as `Math.sqrt(a * a + b * b)` for `Math.hypot(a, b)`.

### Explicit length checks

(2026-09-biomejs-biome-release-notes)

`useExplicitLengthCheck` exempts value-producing `||` fallbacks and optional chains. It withholds fixes for value-producing `&&` checks and unsafe negations.

### Path and URL concatenation

(2026-10-biomejs-biome-release-notes)

`nursery/noPathConcat` flags strings joined to `__dirname`, `__filename`, `import.meta.dirname`, `import.meta.filename`, or `import.meta.url` to construct a path or URL.

### Returning values typed as `any`

(2026-10-biomejs-biome-release-notes)

`nursery/noUnsafeReturn` flags returns of values typed as `any`, including a direct `return JSON.parse(text)`.

### Null-literal policy

(2026-10-biomejs-biome-release-notes)

`nursery/noNull` suggests `undefined` for uses of the `null` literal and allows strict comparisons such as `value === null`.

### Mutation immediately after initialization

(2026-11-biomejs-biome-release-notes)

`nursery/noImmediateMutation` flags arrays, objects, sets, and maps mutated in the statement immediately following creation. It also reports assignments immediately following an uninitialized declaration.

### Bind calls without a receiver dependency

(2026-11-biomejs-biome-release-notes)

`nursery/noUselessBind` flags `.bind()` on arrow functions and on functions whose bodies never use `this`.

### Unreachable default values

(2026-11-biomejs-biome-release-notes)

`nursery/noUselessDefaultAssignment` uses type information to flag a default on a value that cannot be `undefined`, as in `function greet({ name = "friend" }: { name: string }) {}`.

### Repeated outcomes in nested ternaries

(2026-11-biomejs-biome-release-notes)

`nursery/noUselessNestedTernary` flags nested ternaries that repeat an outer outcome, such as `a ? (b ? c : d) : d`, which can be written as `a && b ? c : d`.

### Redundant Set copies

(2026-11-biomejs-biome-release-notes)

`nursery/noUselessSetConstruction` flags copied receivers, arguments, or results of Set methods, such as `new Set(selected).union(other)`, `selected.union(new Set(other))` when `other` is a Set, and `new Set(selected.union(other))`.

### Consistent indexable object type syntax

(2026-11-biomejs-biome-release-notes)

`nursery/useConsistentIndexedObjectStyle` defaults to requiring `Record<K, V>` for types with arbitrary keys, including equivalents written as index signatures or mapped types.

### Early loop continuation

(2026-11-biomejs-biome-release-notes)

`nursery/useEarlyContinue` flags an `if` that wraps the remaining statements in a loop body and suggests an early `continue` for the inverse condition.

### Interpolation in Node SQLite statements

(2026-11-biomejs-biome-release-notes)

`nursery/noUnsafeSqliteInterpolation` flags template interpolation and tagged templates passed to `exec()` or `prepare()` on a `node:sqlite` database.

### Canvas copies drawn onto another canvas

(2026-11-biomejs-biome-release-notes)

`nursery/noCanvasToImage` recognizes canvas-to-image conversions and pixel-by-pixel copies that only feed another canvas. Pass the original canvas directly to `drawImage()`.

## Check arrays and iteration

### Documenting array flattening depth

(2026-10-biomejs-biome-release-notes)

`nursery/noMagicArrayFlatDepth` flags numeric literal depths other than `1` in `.flat()`. An explanatory comment inside the call parentheses allows the literal, as in `rows.flat(/* sections and rows */ 2)`.

### Using the result of `push` or `unshift`

(2026-10-biomejs-biome-release-notes)

`nursery/noReturnArrayPush` flags uses of the length returned by both `push()` and `unshift()`, including `return items.push(item)`.

### Parallel array iteration

(2026-10-biomejs-biome-release-notes)

`nursery/useIteratorZip` flags `for` loops that use the index only to access the corresponding items in multiple arrays and suggests `Iterator.zip()`.

### Array-rule receiver checks

(2026-11-biomejs-biome-release-notes)

`noArrayForEach`, `noArraySortForMinMax`, `noBooleanSortComparator`, `noNegatedArrayPredicate`, `noReturnArrayPush`, and `useIteratorZip` now skip receivers known to be nonarrays, including `new Collection()` and variables typed as `Map` or `Set`. A local alias such as `type Set<T> = T[]` is analyzed as the declared array type.

### Deleting array elements

(2026-11-biomejs-biome-release-notes)

`nursery/noArrayDelete` uses type information to flag `delete items[index]` on arrays. Its `splice()` fix is unsafe because it shifts indexes where `delete` would leave a hole.

## Check CSS classes, declarations, and selectors

### CSS class checks across stylesheets and importing components

(2.5-guide)

`nursery/noUnusedClasses` uses the project graph to flag CSS classes unused in HTML-like or JSX files. `nursery/noUndeclaredClasses` checks `class` and `className` against stylesheets and `<style>` blocks, recognizes `:global()`, and shows the import tree it checked when reporting a missing class.

(2.5)

`nursery/noUndeclaredClasses` can follow the files that import a component, including transitive importers. If `App.jsx` imports both `app.css` and `Page.jsx`, and `Page.jsx` imports `Button.jsx`, the rule can resolve a class used in `Button.jsx` to its definition in `app.css`.

### Sass partial resolution

(2026-11-biomejs-biome-release-notes)

`noUnusedClasses` follows Sass `@use`, `@forward`, and `@import` through partials, index files, and import-only files. For example, a component importing `styles.scss` can use a class from `_card.scss` when `styles.scss` contains `@use "card"`.

### Known exceptions for CSS names

(2.4-guide)

Set `options.ignore` to an array of names on `noUnknownProperty`, `noUnknownFunction`, `noUnknownPseudoClass`, or `noUnknownPseudoElement` to accept names specific to your project.

### CSS compatibility and duplicate selectors

(2.4.0)

In 2.4.7, `nursery/useBaseline` checks CSS properties, values, at-rules, media conditions, functions, and pseudo-selectors against the configured Web Platform Baseline tier. In 2.4.9, `nursery/noDuplicateSelectors` detects equivalent selector lists in the same at-rule context, including a flat selector and its nested equivalent.

### CSS declaration block boundaries

(2026-09-biomejs-biome-release-notes)

`noDuplicateProperties` treats declarations inside a nested block at-rule separately from declarations in its parent. `noShorthandPropertyOverrides` compares declarations within each block, including `@keyframes` and `@page` blocks, and skips `@supports` feature queries.

### Repeated CSS selector specificity

(2026-09-biomejs-biome-release-notes)

`style/noDescendingSpecificity` can flag a selector that follows a more specific selector with the same tail, even when a less specific selector with that tail appeared earlier.

### CSS shorthand override coverage

(2026-10-biomejs-biome-release-notes)

`noShorthandPropertyOverrides` recognizes logical borders, corner shapes, and the `position-try`, `text-box`, and `transition-behavior` override relationships.

### Specificity with nested selectors

(2026-10-biomejs-biome-release-notes)

`noDescendingSpecificity` compares the resolved targets of nested selectors, so it can match a nested selector against its explicit equivalent. It emits one diagnostic when a parent selector list expands the same nested selector more than once.

### SCSS nested property names

(2026-10-biomejs-biome-release-notes)

`noUnknownProperty` checks the emitted CSS name of a nested SCSS property. It accepts `border: { radius: 4px; }` as `border-radius` and flags `font: { color: red; }` as `font-color`.

### Minimum CSS timing

(2026-10-biomejs-biome-release-notes)

`nursery/noShortTimeValues` flags animation and transition times below `options.minimum` in milliseconds. It starts reporting once you set `minimum`.

```json
{ "linter": { "rules": { "nursery": {
  "noShortTimeValues": { "level": "warn", "options": { "minimum": 100 } }
} } } }
```

### CSS layers nested under the same name

(2026-10-biomejs-biome-release-notes)

`nursery/noSelfNestedLayer` flags `@layer components` inside another `@layer components` because the inner declaration creates `components.components`.

### CSS color lightness notation

(2026-10-biomejs-biome-release-notes)

`nursery/useConsistentLightnessNotation` defaults to percentages for the lightness of `lab()`, `lch()`, `oklab()`, and `oklch()`, so it can fix `oklch(0.85 0.17 88)` to `oklch(85% 0.17 88)`. Use the rule's `notation` option to enforce numeric lightness.

### Duplicate CSS selector matching

(2026-11-biomejs-biome-release-notes)

`noDuplicateSelectors` recognizes reordered compounds such as `.c:is(.a .b)` and `:is(.a .b).c` as equivalent. It also detects repeated attribute selectors with percentage strings such as `[data-progress="50%"]`.

## Check structured data, encodings, and file inputs

### JSON lint rules in 2.4.7

(2.4.0)

`nursery/noTopLevelLiterals` requires an object or array at the root of a JSON document. `nursery/noEmptyObjectKeys` flags empty property names.

### Unicode byte order marks

(2026-10-biomejs-biome-release-notes)

`nursery/useConsistentUnicodeBom` fixes leading byte order marks in JavaScript, TypeScript, JSON, CSS, GraphQL, HTML, and Markdown. It forbids a BOM by default, and ESLint migration carries over the `unicode-bom` option.

```json
{ "linter": { "rules": { "nursery": {
  "useConsistentUnicodeBom": { "level": "warn", "options": { "bom": "always" } }
} } } }
```

### Boolean YAML keys

(2026-10-biomejs-biome-release-notes)

`nursery/noYamlBooleanKeys` reports a boolean key such as `true: enabled`. Quote the key as `"true": enabled` to make it a string.

### File input accept values

(2026-09-biomejs-biome-release-notes)

`nursery/noInvalidFileInputAccept` checks literal `accept` values on file inputs in JSX and HTML and normalizes common mistakes such as `<input type="file" accept="image/jpg" />`.

## Check tests and assertions

### Test assertion placement

(1.7.0)

`noMisplacedAssertion` accepts chained suite and test calls such as `test.each([])()`. In 1.7.1 it also accepts assertions inside Testing Library's `waitFor` callback.

In 1.7.2 the rule exempts the static `expect` methods `any`, `anything`, `closeTo`, `arrayContaining`, `objectContaining`, `stringContaining`, `stringMatching`, `extend`, `addEqualityTesters`, and `addSnapshotSerializer`.

### Playwright lint rules in 2.4.2

(2.4.0)

The nursery adds Playwright-specific rules for test APIs. For skipped tests and `.fixme`, use `suspicious/noSkippedTests`, which also covers `test.describe`, `test.step`, and bracket notation.

- `noPlaywrightElementHandle` and `noPlaywrightEval` flag element handles and `page.$eval()` or `page.$$eval()` calls, respectively.
- `noPlaywrightMissingAwait` and `noPlaywrightUselessAwait` check async and sync API calls, respectively. From 2.4.5, shared matchers such as `toBeVisible()` are checked for a Playwright page or locator so jest-dom assertions can use the same matcher without `await`.
- `noPlaywrightForceOption`, `noPlaywrightNetworkidle`, and `noPlaywrightPagePause` flag forced interactions, `waitUntil: "networkidle"`, and `page.pause()`.
- `noPlaywrightWaitForNavigation`, `noPlaywrightWaitForSelector`, and `noPlaywrightWaitForTimeout` flag the corresponding wait methods. `usePlaywrightValidDescribeCallback` requires a synchronous `test.describe()` callback.

### Test assertion rules in 2.4.2

(2.4.0)

`nursery/noConditionalExpect` flags conditional `expect()` assertions, and `nursery/useExpect` requires an assertion in the test. Starting in 2.4.5, Vitest's `assert`, `assertType`, and `expectTypeOf` count as assertions. From 2.4.9, a standalone asymmetric matcher or utility call such as `expect.stringContaining()` or `expect.extend()` is insufficient.

### Mocha test globals in 2.4.3

(2.4.0)

The `test` domain now recognizes Mocha's BDD and TDD globals including `context`, `specify`, `suite`, `setup`, `teardown`, `suiteSetup`, `suiteTeardown`, `run`, `xcontext`, `xdescribe`, `xit`, and `xspecify`.

### Property-based Vitest tests

(2026-09-biomejs-biome-release-notes)

`noMisplacedAssertion` recognizes `@fast-check/vitest`'s curried `test.prop(...)(...)` calls, including variants such as `test.concurrent.prop` and `test.skip.prop`. The formatter can break their arguments across lines using the layout for `test.each`.

### Playwright positional locators

(2026-10-biomejs-biome-release-notes)

`nursery/noPlaywrightNthMethods` flags Playwright locators that select by position with `.first()`, `.last()`, or `.nth()`.

### Imported Jest and Vitest test APIs

(2026-11-biomejs-biome-release-notes)

`nursery/noTestGlobals` flags Jest and Vitest APIs used as globals. Import those APIs in files where you enable this policy.

### Jasmine globals in Jest

(2026-11-biomejs-biome-release-notes)

`nursery/noJasmineGlobals` flags Jasmine APIs such as `spyOn()`, `fail()`, `pending()`, and `jasmine` in Jest tests because the default Jest runner omits them.

### Test setup and teardown hooks

(2026-11-biomejs-biome-release-notes)

`nursery/noTestHooks` flags setup and teardown hooks such as `beforeEach()` and `afterAll()`.

### Returns from test bodies

(2026-11-biomejs-biome-release-notes)

`nursery/noReturnInTest` belongs to the `test` domain and flags `return` statements directly in test functions, including a returned assertion.

### Top-level test suites

(2026-11-biomejs-biome-release-notes)

`nursery/useTopLevelDescribe` requires tests and hooks to be inside a `describe` block. Set `options.maxTopLevelDescribes` to limit the number of outermost suites in a file.

### Suite titles derived from imports

(2026-11-biomejs-biome-release-notes)

`nursery/useDescribeFunctionTitle` flags a `describe()` title written as a string that matches an import's name or as the import's `.name` property. It suggests passing the imported value itself.

### Once-only assertion matchers

(2026-11-biomejs-biome-release-notes)

`nursery/noExpectToHaveBeenCalledOnce` belongs to the `test` domain and suggests `toHaveBeenCalledTimes(1)` or `toBeCalledTimes(1)` in place of the corresponding `Once()` matcher.

### Equality assertions with boolean intermediates

(2026-11-biomejs-biome-release-notes)

`nursery/useExpectEqualityMatcher` flags checks that put `===` or `!==` inside `expect()` and assert on the boolean. Write `expect(total).toBe(10)` to retain both values in the failure output.

### Length assertions

(2026-11-biomejs-biome-release-notes)

`nursery/useExpectToHaveLength` flags comparisons of `.length` using `toBe()`, `toEqual()`, or `toStrictEqual()` and suggests `toHaveLength()`.

### Strict deep equality in tests

(2026-11-biomejs-biome-release-notes)

`nursery/useExpectToStrictEqual` suggests `toStrictEqual()` for `toEqual()` assertions so an omitted property and one explicitly set to `undefined` compare differently.

### Conditional and modifier-based test suites

(2026-11-biomejs-biome-release-notes)

`noIdenticalTestTitle`, `useTestHooksOnTop`, and `useTestHooksInOrder` recognize suite forms such as `describe.skipIf(condition)("title", fn)` and `test.describe.serial()`. `nursery/useValidTestTitle` also validates titles in conditional tests and tagged-template `test.each` tables.

## Check TanStack Query usage

### TanStack Query result destructuring

(2026-10-biomejs-biome-release-notes)

The new `tanstackQuery` domain contains `nursery/noTanstackQueryRestDestructuring`. The rule flags rest destructuring and object spread on query results because these read every property and subscribe the component to every result change.

```json
{ "linter": { "domains": { "tanstackQuery": "all" } } }
```

### TanStack Query key dependencies

(2026-11-biomejs-biome-release-notes)

`nursery/useTanstackQueryExhaustiveDependencies` checks that the query key includes values used by the query function. For example, `queryFn: () => fetchTodo(todoId)` needs a key such as `["todo", todoId]`.

### TanStack Query mutation callback order

(2026-11-biomejs-biome-release-notes)

`nursery/useTanstackQueryMutationPropertyOrder` requires `onMutate` to precede `onError` and `onSettled` in `useMutation` options so the later callbacks can infer its result type.
