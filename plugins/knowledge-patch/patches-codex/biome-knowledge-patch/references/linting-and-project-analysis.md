# Linting and Project Analysis

- [Rule paths and migrations](#rule-paths-and-migrations)
- [Project scanning, types, and dependency resolution](#project-scanning-types-and-dependency-resolution)
- [React, hooks, and TanStack Query](#react-hooks-and-tanstack-query)
- [Naming, imports, and declarations](#naming-imports-and-declarations)
- [Arrays, collections, loops, and expressions](#arrays-collections-loops-and-expressions)
- [DOM, styles, runtime access, and databases](#dom-styles-runtime-access-and-databases)
- [Tests and Playwright](#tests-and-playwright)

## Rule paths and migrations

### Removed and renamed rules

(1.9-guide)

- Replace `correctness/noInvalidNewBuiltin` with `correctness/noInvalidBuiltinInstantiation`.
- Replace `style/useSingleCaseStatement` with `correctness/noSwitchDeclarations`.
- Replace `suspicious/noConsoleLog` with `suspicious/noConsole`.

(2.3.0) Replace `nursery/useAnchorHref` with `a11y/useValidAnchor`.

Replace `nursery/useGroupedTypeImport` with `style/useImportType` in 1.6.0. Rename `noSemicolonInJsx` to `noSuspiciousSemicolonInJsx` in 1.6.3 and `noEvolvingAny` to `noEvolvingTypes` in 1.8.0.

Version 1.0.0 removes `useCamelCase` in favor of `useNamingConvention` and leaves extra semicolons to the formatter after removing `complexity/noExtraSemicolon`. Version 1.2.0 removes `noConfusingArrow`, 1.3.0 renames `noExcessiveComplexity` to `noExcessiveCognitiveComplexity` and sets its default threshold to 15, and 1.4.0 deprecates `correctness/noNewSymbol` in favor of `correctness/noInvalidNewBuiltin`.

### Stable rule groups

(2.5-guide) Update config keys and suppression categories to use the stable groups below. Four rules also changed names. `noFloatingClasses` became `noUnusedInstantiation`, `noMultiStr` became `noMultilineString`, `useFind` became `useArrayFind`, and `useSpread` became `useSpreadOverApply`.

- `correctness` gains `noBeforeInteractiveScriptOutsideDocument` and `noUnusedInstantiation`. Recommended additions are `noDuplicateAttributes`, `noDuplicateArgumentNames`, `noDuplicateInputFieldNames`, `noDuplicateVariableNames`, `noDuplicateEnumValueNames`, `useLoneAnonymousOperation`, and `useInlineScriptId` (Next.js domain). The recommended Vue additions are `noVueVIfWithVFor`, `useVueValidVBind`, `useVueValidVElse`, `useVueValidVElseIf`, `useVueValidVHtml`, `useVueValidVIf`, `useVueValidVOn`, `useVueValidVText`, `useVueValidTemplateRoot`, `useVueValidVCloak`, `useVueValidVOnce`, `useVueValidVPre`, and `useVueVForKey`.
- `suspicious` gains `noShadow`, `noUnnecessaryConditions`, `noParametersOnlyUsedInRecursion`, `noUnknownAttribute`, `useArraySortCompare`, `noForIn`, `noDuplicatedSpreadProps`, `noEqualsToNull`, `noReturnAssign`, `noNestedPromises`, `noLeakedRender`, `noDuplicateGraphqlOperationName`, and `useRequiredScripts`. Recommended additions are `noProto`, `noDuplicateEnumValues`, `noDeprecatedMediaType`, `noUndeclaredEnvVars` (Turborepo domain), and `noVueArrowFuncInWatch` (Vue domain).
- `style` gains `useVueDefineMacrosOrder`, `noIncrementDecrement`, `noContinue`, `useSpreadOverApply`, `noTernary`, `noMultilineString`, `noMultiAssign`, `noExcessiveClassesPerFile`, `noExcessiveLinesPerFile`, `noVueOptionsApi`, `useErrorCause`, `useConsistentEnumValueType`, `useConsistentMethodSignatures`, `useGlobalThis`, `useDestructuring`, `noHexColors`, `useConsistentGraphqlDescriptions`, `noRootType`, `useLoneExecutableDefinition`, and `useInputName`. Recommended Vue additions are `useVueMultiWordComponentNames`, `useVueHyphenatedAttributes`, `useVueConsistentVBindStyle`, and `useVueConsistentVOnStyle`.
- `complexity` gains `useArrayFind`, `noRedundantDefaultExport`, `noUselessReturn`, and `noDivRegex`.
- `performance` gains `noSyncScripts`, `noJsxPropsBind`, and `useVueVapor`.
- `security` gains `noScriptUrl`, which is recommended.
- `a11y` gains `noAmbiguousAnchorText`, which is recommended.

(2.4-guide) Update rule configurations that still use `nursery` for these promoted rules.

- `correctness` has `noUnresolvedImports`, `noVueReservedProps`, `noVueReservedKeys`, `noVueDataObjectDeclaration`, `noNextAsyncClientComponent`, `noVueDuplicateKeys`, `noVueSetupPropsReactivityLoss`, `useQwikMethodUsage`, and `useQwikValidLexicalScope`.
- `suspicious` has `noImportCycles`, `noDeprecatedImports`, `noReactForwardRef`, `noUnusedExpressions`, `noEmptySource`, `useDeprecatedDate`, and `noDuplicateDependencies`.
- `complexity` has `noUselessUndefined`, `useMaxParams`, and `noUselessCatchBinding`.
- `style` has `useConsistentArrowReturn` and `noJsxLiterals`.

(2.3.0) Update rule configurations to use the stable groups.

- `correctness` now has `useImageSize` and `useQwikClasslist`.
- `security` now has `noSecrets`.
- `style` now has `useConsistentTypeDefinitions` and `useReactFunctionComponents`.
- `suspicious` now has `noNonNullAssertedOptionalChain`.

(1.9-guide) Use the stable groups when configuring these newly stabilized rules.

- `a11y` has `noLabelWithoutControl`, `useFocusableInteractive`, and `useSemanticElements`.
- `complexity` has `noUselessStringConcat`, `noUselessUndefinedInitialization`, and `useDateNow`.
- `correctness` has `noUndeclaredDependencies`, `noUnusedFunctionParameters`, and `useImportExtensions`.
- `performance` has `useTopLevelRegex`.
- `style` has `noDoneCallback`, `noYodaExpression`, `useConsistentBuiltinInstantiation`, `useDefaultSwitchClause`, `useExplicitLengthCheck`, `useThrowNewError`, and `useThrowOnlyError`.
- `suspicious` has `noEvolvingTypes`, `noMisplacedAssertion`, `noReactSpecificProps`, `useErrorMessage`, and `useNumberToFixedDigitsArgument`.

(1.8.0) Update configurations that still use the nursery group for `useImportRestrictions`, `noNodejsModules`, `useArrayLiterals`, `noConstantMathMinMaxClamp`, or `noFlatMapIdentity`.

(1.7-guide) Use the new group when configuring a promoted rule.

- `complexity` has `noExcessiveNestedTestSuites` and `noUselessTernary`.
- `correctness` has `useJsxKeyInIterable`.
- `performance` has `noBarrelFile` and `noReExportAll`.
- `style` has `noNamespaceImport` and `useNodeAssertStrict`.
- `suspicious` has `noDuplicateTestHooks`, `noExportsInTest`, `noFocusedTests`, `noSkippedTests`, and `noSuspiciousSemicolonInJsx`.

### Additional rule availability

(2.4.0)

- In 2.4.5, `nursery/useNullishCoalescing` catches `||` fallbacks on potentially nullish operands, and `nursery/useArraySome` prefers `.some()` for existence checks such as `filter(...).length > 0` and also covers ES2025 iterator helpers. `nursery/useNamedCaptureGroup` and `nursery/useUnicodeRegex` check regex literals and `RegExp` constructors for named groups and the `u` or `v` flag, respectively.
- In 2.4.7, `nursery/useImportsFirst` requires imports before other statements.
- In 2.4.9, `nursery/noInlineStyles` flags inline styles in HTML, JSX, and `React.createElement` calls. `useConsistentMethodSignatures` gains an unsafe fix that converts between method and property signatures.
- In 2.4.10, `nursery/noImpliedEval` flags string arguments to timer functions, and `nursery/noUnsafePlusOperands` flags `+` and `+=` with object-like, `symbol`, `unknown`, or `never` operands, or with a mix of `number` and `bigint`.

(2.1.0) Biome 2.1 adds rules for implicit coercion and unified type signatures, along with `noAlert`, `noMagicNumbers`, `noMisusedPromises`, `noUnassignedVariables`, and `useReadonlyClassProperties`.

(1.9.0)

- 1.9.0 adds `nursery/useAriaPropsSupportedByRole` and `nursery/useStrictMode`. Replace `nursery/noUnknownSelectorPseudoElement` with `nursery/noUnknownPseudoElement`.
- 1.9.1 adds `nursery/noProcessEnv`.
- 1.9.2 adds `nursery/noMissingVarFunction` and `nursery/useComponentExportOnlyModules` for React Refresh-compatible component exports.
- 1.9.3 adds `noDescendingSpecificity`, `noNestedTernary`, `noTemplateCurlyInString`, and `noOctalEscape`.
- 1.9.4 adds `useGuardForIn`, `noDocumentCookie`, `noDocumentImportInPage`, `noDuplicateProperties`, `noHeadElement`, `noHeadImportInDocument`, `noImgElement`, `noUnknownTypeSelector`, `useAtIndex`, `noUselessStringRaw`, `nursery/useCollapsedIf`, `useGoogleFontDisplay`, and `useExportsLast`.

(1.9-guide) CSS gains `noDuplicateCustomProperties`, `noUnknownPseudoClass`, and `noValueAtRule` in the `nursery` group. `nursery/noIrregularWhitespace` covers both CSS and JavaScript.

The JavaScript and TypeScript additions to `nursery` include `noCommonJs`, `noDynamicNamespaceImportAccess`, `noEnum`, `noRestrictedTypes`, `noSecrets`, `noUselessEscapeInRegex`, `useConsistentMemberAccessibility`, and `useTrimStartEnd`.

(1.8.0)

- JavaScript and accessibility rules include `useDateNow`, `useErrorMessage`, `useThrowOnlyError`, `useImportExtensions`, `useNumberToFixedDigitsArgument`, `useThrowNewError`, `useTopLevelRegex`, `noYodaExpression`, `noUnusedFunctionParameters`, and `useSemanticElements`.
- CSS rules include `noCssEmptyBlock`, `noDuplicateAtImportRules`, `noDuplicateFontNames`, `noDuplicateSelectorsKeyframeBlock`, `noImportantInKeyframe`, `noInvalidPositionAtImportRule`, `noUnknownFunction`, `noUnknownMediaFeatureName`, `noUnknownProperty`, `noUnknownPseudoElement`, `noUnknownUnit`, `noUnmatchableAnbSelector`, and `useGenericFontNames`.
- 1.8.2 adds `noSubstr`, `useConsistentCurlyBraces`, `useValidAutocomplete`, and `noShorthandPropertyOverrides`. 1.8.3 adds `useDeprecatedReason` and `noExportedImports`.

**Lint rules added in 1.7.2 and 1.7.3** (1.7.0) 1.7.2 adds `noUselessUndefinedInitialization`, `nursery/noReactSpecificProps`, `nursery/useArrayLiterals`, `nursery/useDefaultSwitchClause`, and the initially misspelled `nursery/useConsistentBuiltinInstatiation`. In 1.7.3 use `nursery/useConsistentBuiltinInstantiation` and look for the new `nursery/noUselessStringConcat` and `nursery/useExplicitLengthCheck` rules.

(1.7-guide) The 1.7 nursery includes these rule IDs. Nursery rules are exempt from semantic versioning.

- `nursery/noConstantMathMinMaxClamp`
- `nursery/noDoneCallback`
- `nursery/noDuplicateElseIf`
- `nursery/noEvolvingTypes`
- `nursery/noFlatMapIdentity`
- `nursery/noMisplacedAssertion`

### Additional lint rule options

(2.5-guide) New options include `noUnusedVariables.ignore`, `useIterableCallbackReturn.allowImplicit`, `noUndeclaredDependencies.bundleDependencies`, and `noImplicitCoercions.allowDoubleNegation`. `useNumericSeparators` also gains grouping options.

## Project scanning, types, and dependency resolution

### Project and type analysis

(2.0-guides) The `project` domain enables module-graph analysis for rules such as `noPrivateImports`. The `types` domain also enables type inference. Use `"types": "all"` to try its nursery rules, such as `noFloatingPromises`, or enable the rule you need individually.

```json
{ "linter": { "domains": { "project": "recommended", "types": "all" } } }
```

(2.0.0) JavaScript and TypeScript projects can run type-aware lint rules without installing the `typescript` package. By default, the scanner only discovers nested configuration files. Enabling project rules triggers indexing of project files and dependencies in `node_modules`.

(2.1.0) With project rules disabled, the scanner uses the requested files and directories, or the working directory for a run without path arguments, to limit the scan. With project rules enabled, the scanner covers the entire project.

(2.4-guide) The `types` domain now includes `useArraySortCompare`, `useAwaitThenable`, `useFind`, `useRegexpExec`, `noUnnecessaryConditions`, and `noMisusedPromises`.

### Scanner exclusions

(2.0-guides) Files excluded from direct processing can still be indexed when an included file imports them and a project-domain rule is enabled. This can include `.d.ts` files and `package.json` manifests in `node_modules`. The scanner can also discover nested `biome.json` and `.gitignore` files through ordinary excludes. Prefix a glob with `!!` in `files.includes` to exclude it from scanning as well. `files.experimentalScannerIgnores` takes literal path segments such as `"dist"` and excludes matching paths from indexing and type inference.

```json
{ "files": { "includes": ["**", "!**/generated", "!!**/dist"] } }
```

### Package-local manifests in monorepos

(2.0.0) Lint rules that read `package.json` use the manifest of the package that contains the file being linted.

### TypeScript base URL resolution

(2.3.0) Biome now honors `compilerOptions.baseUrl` in `tsconfig.json` when resolving imports.

### pnpm catalog resolution

(2.5-guide) Set `javascript.resolver.experimentalPnpmCatalogs` to `true` to resolve dependencies from default and named pnpm catalogs.

```json
{ "javascript": { "resolver": { "experimentalPnpmCatalogs": true } } }
```

### Import resolution and cycle detection

(2.4.0) In 2.4.5, `noUnresolvedImports` recognizes `node:` built-ins, package `typings` entries, and aliased and namespace re-exports. In 2.4.8, the resolver selects the more specific matching package `exports` pattern, such as `./features/*` over `./*`.

From 2.4.6, `noImportCycles` excludes `node_modules` from cycle detection.

### Bun runtime imports

(2026-09-biomejs-biome-release-notes) Biome 2.5.12's `noUnresolvedImports` recognizes `bun`, `bun:bundle`, `bun:ffi`, `bun:jsc`, `bun:sqlite`, and `bun:test` as runtime built-ins. Enable `nursery/noBunModules` to forbid imports of Bun built-ins in code that needs to run elsewhere.

```json
{ "linter": { "rules": { "nursery": { "noBunModules": "error" } } } }
```

### Dependency declarations and imports

(1.9.0) `noUndeclaredDependencies` accepts self-imports by package name. In 1.9.1 it recognizes DefinitelyTyped type imports and `bun` imports and exempts `@/` imports. In 1.9.3 it recognizes bare Node.js built-ins such as `fs`. `noNodejsModules` exempts type-only imports and dependencies whose names happen to match a Node.js built-in.

For `noUndeclaredDependencies`, 1.6.0 exempts imports with protocols such as `node:`, `bun:`, `jsr:`, and `https:`. Version 1.6.1 recognizes declared packages in subpath imports such as `@mui/material/Button`, 1.6.2 accepts `peerDependencies` and `optionalDependencies` and skips `declare module` statements, and 1.9.4 accepts dependency names containing dots.

(1.7.0) `useNodejsImportProtocol`, `useNodeAssertStrict`, `noRestrictedImports`, and `noNodejsModules` skip `declare module` statements.

### Replaceable dependencies

(2.5-guide) `noRestrictedDependencies` uses the e18e replacement data to flag dependencies with native or lighter alternatives or that are deprecated.

### Dependency license policy in 2.4.9

(2.4.0) Enable `nursery/noUntrustedLicenses` to flag invalid dependency licenses and enforce a project policy. `options.allow` and `options.deny` take license lists, with `deny` taking precedence. `requireOsiApproved` and `requireFsfLibre` require OSI approval and FSF libre classification, respectively.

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

### Promise and call inference

(2.1.0) `noFloatingPromises` can now flag promises from reachable logical and ternary branches and arrays of promises returned by `map` with an async callback. Type inference also covers getters, call signatures, and comma expressions.

```js
true && Promise.reject("reachable"); // Reported
false && Promise.reject("unreachable"); // Skipped
const condition = Math.random() > 0.5;
condition ? Promise.reject("possible") : null; // Reported
[1, 2, 3].map(async (x) => x + 1); // Reported
```

(2.5.3) Type-aware linting now has better inference for `Error(...)`, `new Error(...)`, and indexed function calls such as `handlers[0]()`. It treats `Error#stack` as optional.

(2026-09-biomejs-biome-release-notes) `noFloatingPromises` can detect unhandled chains from imports in a module cycle when the export's type is nonrecursive. It accepts a statement such as `await getPromise()` even when an overload returns a promise alias, and still flags an awaited array of promises whose elements remain unhandled.

(2026-11-biomejs-biome-release-notes) `noFloatingPromises` detects unhandled promises returned by generic class methods, such as an unawaited `factory.create<Promise<void>>()`.

### Returning values typed as `any`

(2026-10-biomejs-biome-release-notes) `nursery/noUnsafeReturn` flags returns of values typed as `any`, including a direct `return JSON.parse(text)`.

### Optional chaining in TypeScript expressions

(2.5.3) `noUnsafeOptionalChaining` now reports unsafe chains wrapped in `as`, `satisfies`, angle-bracket type assertions, and instantiation expressions. For example, it flags `new (value?.constructor as Constructor)()`.

### Unreachable default values

(2026-11-biomejs-biome-release-notes) `nursery/noUselessDefaultAssignment` uses type information to flag a default on a value that cannot be `undefined`, as in `function greet({ name = "friend" }: { name: string }) {}`.

## React, hooks, and TanStack Query

### Classic React runtime imports

(1.7-guide) Set `javascript.jsxRuntime` to `"reactClassic"` to exempt React imports from `noUnusedImports` and `useImportType`.

```json
{
  "javascript": { "jsxRuntime": "reactClassic" }
}
```

### React 19 support

(2.3.0) Biome 2.3 supports React 19.

### React-domain rule membership

(2.3.0) Automatic enablement for these rules now depends on the React domain being enabled explicitly or on React being detected in the nearest `package.json`. The domain's recommended rules now include `correctness/noChildrenProp`, `security/noDangerouslySetInnerHtml`, `security/noDangerouslySetInnerHtmlWithChildren`, and `suspicious/noArrayIndexKey`. The domain also includes `correctness/noReactPropAssignments` and `style/useComponentExportOnlyModules`.

### Hook dependencies and custom hooks

In 1.0.0, hook entries for `useExhaustiveDependencies` and `useHookAtTopLevel` switch from positional tuples to named fields such as `{ "name": "useMyEffect", "closureIndex": 0, "dependenciesIndex": 1 }` in `options.hooks`. In 1.3.3, `useHookAtTopLevel` deprecates its hook list and identifies hooks by React's naming convention.

Biome 1.6.0 lets `useExhaustiveDependencies` treat selected return positions from a custom hook as stable. Here the setter at index 1 can be omitted from dependency arrays. Configure React hook names as custom hooks when they reach your code through a source other than React.

```json
{
  "linter": {
    "rules": {
      "correctness": {
        "useExhaustiveDependencies": {
          "level": "error",
          "options": { "hooks": [{ "name": "useMyState", "stableResult": [1] }] }
        }
      }
    }
  }
}
```

(1.7-guide) `useExhaustiveDependencies` now checks Preact hooks.

(1.7.0) `useExhaustiveDependencies` exempts recursive calls and detects missing dependencies declared with function declarations. In 1.7.3 it also recognizes some dependencies that change on every render.

(1.8.0) `useExhaustiveDependencies` accepts suppression comments that target a specific dependency and reports duplicate entries in dependency arrays.

(1.9.0) In 1.9.3, `correctness/useExhaustiveDependencies` accepts `reportUnnecessaryDependencies: false` to suppress reports for listed but unused dependencies. That option defaults to `true`. Set `reportMissingDependenciesArray: true` to report hooks with an omitted dependency array.

```json
{ "options": { "reportUnnecessaryDependencies": false, "reportMissingDependenciesArray": true } }
```

### Hook placement and exceptions

(2.4-guide) `correctness/useHookAtTopLevel` now reports hooks called at module scope or in ordinary functions or methods outside components and hooks. Function expressions, including arrows used in tests, are exempt from the latter check. Set `options.ignore` to function names such as `["useCustomUtility"]` to exempt functions with hook-like names.

### React value names

(2026-09-biomejs-biome-release-notes) `nursery/useReactNamingConvention` requires names like `ThemeContext` for `createContext` results. A `useId` result must be named `id` or end in `Id`, and a `useRef` result must be named `ref` or end in `Ref`.

### React Native platform colors

(2026-10-biomejs-biome-release-notes) `nursery/useReactNativeValidPlatformColors` requires color values to appear directly in `PlatformColor()` and `DynamicColorIOS()` calls, as in `PlatformColor("labelColor")`.

### TanStack Query dependencies and options

(2026-10-biomejs-biome-release-notes) The new `tanstackQuery` domain contains `nursery/noTanstackQueryRestDestructuring`. The rule flags rest destructuring and object spread on query results because these read every property and subscribe the component to every result change.

```json
{ "linter": { "domains": { "tanstackQuery": "all" } } }
```

(2026-11-biomejs-biome-release-notes) `nursery/useTanstackQueryExhaustiveDependencies` checks that the query key includes values used by the query function. For example, `queryFn: () => fetchTodo(todoId)` needs a key such as `["todo", todoId]`.

(2026-11-biomejs-biome-release-notes) `nursery/useTanstackQueryMutationPropertyOrder` requires `onMutate` to precede `onError` and `onSettled` in `useMutation` options so the later callbacks can infer its result type.

## Naming, imports, and declarations

### Naming conventions

(1.8.0) `style/useNamingConvention` accepts `options.conventions`. This convention requires an underscore prefix and a camelCase name for private class members.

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

(1.7.0) `useFilenamingConvention` accepts a leading `+`, as used by SvelteKit and Vike. `useNamingConvention` accepts PascalCase local and top-level variables, and preserves names in shorthand object destructuring such as `const { Strange_Style } = obj`.

(1.9.0) `useFilenamingConvention` accepts catch-all route filenames such as `[...slug].js` and `[[...slug]].js` with alphanumeric parameter names. It accepts purely numeric names and names made of single-case letters such as `안녕하세요`. In 1.9.2, a digit prefix is treated as lowercase for case checks, and configured formats also apply to extensions. In 1.9.4, `export { A as Button }` allows the filename `Button` based on the exported name.

Biome 1.6.0 adds `options.requireAscii` to `useNamingConvention` and `useFilenamingConvention`. This check is off by default in v1.

```json
{ "level": "warn", "options": { "requireAscii": true } }
```

Custom `useNamingConvention` conventions can target abstract classes starting in 1.9.0 and readonly index signatures starting in 1.9.4.

In 1.1.2, `useNamingConvention` accepts PascalCase import namespaces such as `import * as React from "react"`. It rejects CONSTANT_CASE export namespaces such as `export * as MY_NAMESPACE from "./lib.js"`.

### Import extension options

(2.4-guide) Set `options.extensionMappings` on `correctness/useImportExtensions` to map a source file extension to the extension required in imports. For example, `{ "ts": "js" }` requires `.js` specifiers for TypeScript files.

**Import extension suggestions in 1.8.3** (1.8.0) Set `options.suggestedExtensions` on `nursery/useImportExtensions` to control the extensions the rule suggests.

### Unused declarations and parameters

(1.9.0) `noUnusedVariables` now checks TypeScript declaration files with imports or exports. Starting in 1.9.3, `noUnusedFunctionParameters` allows omitted bindings alongside an object rest binding, as in `function f({ a, ...rest }) { return rest; }`. `noDuplicateObjectKeys` checks JSON and JSONC, and `noUndeclaredVariables` recognizes Svelte 5 runes in `.svelte`, `.svelte.js`, and `.svelte.ts` files.

(2.1.0) Set `ignoreRestSiblings` on `noUnusedFunctionParameters` to allow unused bindings alongside an object rest binding in a destructured parameter.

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

In 1.2.0, `noUnusedVariables` skips all TypeScript declaration files. In regular source files, self-writes such as `count++` or a self-reference such as `interface I { next(): I }` do not by themselves make a declaration used. In 1.3.0, the rule also checks unused type parameters.

(2026-09-biomejs-biome-release-notes) `noUnusedVariables` treats every declaration in a merged interface as used when the interface is referenced. A reference to a merged namespace also counts as a use of the associated value declaration.

### TypeScript overload exceptions

(2.4-guide) Set `options.ignoreDifferentlyNamedParameters` or `options.ignoreDifferentJsDoc` to `true` on `useUnifiedTypeSignatures` to exempt overloads with differing parameter names or JSDoc comments, respectively.

### Empty interfaces with a base type

In 1.5.0, `noEmptyInterface` allows an empty interface with an `extends` clause. This lets a module augmentation reuse members from another interface with a declaration such as `interface ExistingInterface extends Extension {}`.

### Decorated constructors and fix safety

In 1.1.2, `noUselessConstructor` exempts decorated classes and constructors with decorated parameters. Starting in 1.2.0, removing a constructor through this rule requires unsafe fixes.

### Literal property keys

(1.7.0) `useLiteralKeys` leaves object properties like `{ ["__proto__"]: null }` computed, preserving the ordinary property semantics.

Starting in 1.8.1, `useLiteralKeys` leaves quoted member names such as `{ "prop": 0 }` to the formatter's `javascript.formatter.quoteProperties` setting.

### Consistent indexable object type syntax

(2026-11-biomejs-biome-release-notes) `nursery/useConsistentIndexedObjectStyle` defaults to requiring `Record<K, V>` for types with arbitrary keys, including equivalents written as index signatures or mapped types.

## Arrays, collections, loops, and expressions

### Array-rule receiver checks

(2026-11-biomejs-biome-release-notes) `noArrayForEach`, `noArraySortForMinMax`, `noBooleanSortComparator`, `noNegatedArrayPredicate`, `noReturnArrayPush`, and `useIteratorZip` now skip receivers known to be nonarrays, including `new Collection()` and variables typed as `Map` or `Set`. A local alias such as `type Set<T> = T[]` is analyzed as the declared array type.

### Deleting array elements

(2026-11-biomejs-biome-release-notes) `nursery/noArrayDelete` uses type information to flag `delete items[index]` on arrays. Its `splice()` fix is unsafe because it shifts indexes where `delete` would leave a hole.

### Mutation immediately after initialization

(2026-11-biomejs-biome-release-notes) `nursery/noImmediateMutation` flags arrays, objects, sets, and maps mutated in the statement immediately following creation. It also reports assignments immediately following an uninitialized declaration.

### Redundant Set copies

(2026-11-biomejs-biome-release-notes) `nursery/noUselessSetConstruction` flags copied receivers, arguments, or results of Set methods, such as `new Set(selected).union(other)`, `selected.union(new Set(other))` when `other` is a Set, and `new Set(selected.union(other))`.

### Iteration callbacks

(2.4-guide) Set `options.checkForEach` to `false` on `useIterableCallbackReturn` to allow `forEach()` callbacks to return values while keeping the rule's other checks.

In 1.5.0, `noForEach` reports callbacks with zero or one parameter. It allows callbacks with an index parameter, such as `items.forEach((item, index) => visit(item, index))`.

### Documenting array flattening depth

(2026-10-biomejs-biome-release-notes) `nursery/noMagicArrayFlatDepth` flags numeric literal depths other than `1` in `.flat()`. An explanatory comment inside the call parentheses allows the literal, as in `rows.flat(/* sections and rows */ 2)`.

### Using the result of `push` or `unshift`

(2026-10-biomejs-biome-release-notes) `nursery/noReturnArrayPush` flags uses of the length returned by both `push()` and `unshift()`, including `return items.push(item)`.

### Parallel array iteration

(2026-10-biomejs-biome-release-notes) `nursery/useIteratorZip` flags `for` loops that use the index only to access the corresponding items in multiple arrays and suggests `Iterator.zip()`.

### Unmodified loop conditions

(2026-09-biomejs-biome-release-notes) `nursery/noUnmodifiedLoopCondition` flags condition variables that the loop never changes, such as `node` in `while (node) { process(node); }`.

### Early loop continuation

(2026-11-biomejs-biome-release-notes) `nursery/useEarlyContinue` flags an `if` that wraps the remaining statements in a loop body and suggests an early `continue` for the inverse condition.

### Explicit length checks

(2026-09-biomejs-biome-release-notes) `useExplicitLengthCheck` exempts value-producing `||` fallbacks and optional chains. It withholds fixes for value-producing `&&` checks and unsafe negations.

### Nested min and max calls

(2026-09-biomejs-biome-release-notes) `nursery/useFlatMathMinMax` offers a fix that flattens nested calls to the same method, such as `Math.max(Math.max(a, b), c)` into `Math.max(a, b, c)`.

### Modern Math APIs

(2026-09-biomejs-biome-release-notes) `nursery/useModernMathApis` reports patterns with direct Math API equivalents, such as `Math.sqrt(a * a + b * b)` for `Math.hypot(a, b)`.

### Bind calls without a receiver dependency

(2026-11-biomejs-biome-release-notes) `nursery/noUselessBind` flags `.bind()` on arrow functions and on functions whose bodies never use `this`.

### Receiver checks outside classes

(2026-09-biomejs-biome-release-notes) `nursery/noThisOutsideOfClass` flags `this` outside class members. TypeScript functions with an explicit receiver parameter, such as `function getName(this: Person) { return this.name; }`, are allowed.

### Repeated outcomes in nested ternaries

(2026-11-biomejs-biome-release-notes) `nursery/noUselessNestedTernary` flags nested ternaries that repeat an outer outcome, such as `a ? (b ? c : d) : d`, which can be written as `a && b ? c : d`.

### Null-literal policy

(2026-10-biomejs-biome-release-notes) `nursery/noNull` suggests `undefined` for uses of the `null` literal and allows strict comparisons such as `value === null`.

### Lint rule options for domains and loose equality

(1.9.0) Set `a11y/noBlankTarget`'s `options.allowDomains` to a list such as `["example.com", "example.org"]` to exempt those domains. `suspicious/noDoubleEquals` allows loose comparisons with `null` by default. Set `options.ignoreNull` to `false` to report those comparisons too.

## DOM, styles, runtime access, and databases

### Receiver exceptions for DOM query linting

(2.5.3) Set `options.ignore` on `useDomQuerySelector` to an array of receiver identifiers. This rule configuration exempts calls such as `legacyDom.getElementById("panel")`.

```json
{
  "level": "warn",
  "options": { "ignore": ["legacyDom"] }
}
```

### Canvas copies drawn onto another canvas

(2026-11-biomejs-biome-release-notes) `nursery/noCanvasToImage` recognizes canvas-to-image conversions and pixel-by-pixel copies that only feed another canvas. Pass the original canvas directly to `drawImage()`.

### Self-closing JSX elements

Biome 1.9.3 lets `useSelfClosingElements` exempt native HTML elements. Set `options.ignoreHtmlElements` to keep empty elements such as `<script></script>` paired while still checking custom components.

```json
{ "level": "warn", "options": { "ignoreHtmlElements": true } }
```

### Anchor content supplied by a component

(2.5.1) `useAnchorContent` accepts empty JSX anchors passed as render prop values, such as `render={<a href="/docs" />}`, where the receiving component supplies the anchor’s children.

### Utility class sorting and conflicts

**Tailwind variant sorting in 1.8.3** (1.8.0) `useSortedClasses` handles known variants and dynamic variants such as `has-[.custom-class]`. Arbitrary variants sort after known ones. Screen variants such as `sm:` and `max-md:` are unsupported in this release.

Version 1.6.4 extends `useSortedClasses` to object property members.

(2026-11-biomejs-biome-release-notes) `nursery/noTailwindConflictingClasses` reports utilities that set the same CSS properties on one element, such as `className="flex grid"`.

### Bracket access to process environment variables

(2.5.3) `noProcessEnv` now reports bracket access such as `process["env"]` and `env["NODE_ENV"]` when `env` is imported from `node:process`.

### Path and URL concatenation

(2026-10-biomejs-biome-release-notes) `nursery/noPathConcat` flags strings joined to `__dirname`, `__filename`, `import.meta.dirname`, `import.meta.filename`, or `import.meta.url` to construct a path or URL.

### Drizzle ORM lint rules in 2.4.8

(2.4.0) `noDrizzleUpdateWithoutWhere` and `noDrizzleDeleteWithoutWhere` flag Drizzle update and delete calls that omit a `.where()` clause.

### Interpolation in Node SQLite statements

(2026-11-biomejs-biome-release-notes) `nursery/noUnsafeSqliteInterpolation` flags template interpolation and tagged templates passed to `exec()` or `prepare()` on a `node:sqlite` database.

## Tests and Playwright

### Assertion placement and test APIs

(1.7.0) `noMisplacedAssertion` accepts chained suite and test calls such as `test.each([])()`. In 1.7.1 it also accepts assertions inside Testing Library's `waitFor` callback.

In 1.7.2 the rule exempts the static `expect` methods `any`, `anything`, `closeTo`, `arrayContaining`, `objectContaining`, `stringContaining`, `stringMatching`, `extend`, `addEqualityTesters`, and `addSnapshotSerializer`.

(2026-09-biomejs-biome-release-notes) `noMisplacedAssertion` recognizes `@fast-check/vitest`'s curried `test.prop(...)(...)` calls, including variants such as `test.concurrent.prop` and `test.skip.prop`. The formatter can break their arguments across lines using the layout for `test.each`.

**Mocha test globals in 2.4.3** (2.4.0) The `test` domain now recognizes Mocha's BDD and TDD globals including `context`, `specify`, `suite`, `setup`, `teardown`, `suiteSetup`, `suiteTeardown`, `run`, `xcontext`, `xdescribe`, `xit`, and `xspecify`.

(2026-11-biomejs-biome-release-notes) `noIdenticalTestTitle`, `useTestHooksOnTop`, and `useTestHooksInOrder` recognize suite forms such as `describe.skipIf(condition)("title", fn)` and `test.describe.serial()`. `nursery/useValidTestTitle` also validates titles in conditional tests and tagged-template `test.each` tables.

### Playwright policies

**Playwright lint rules in 2.4.2** (2.4.0) The nursery adds Playwright-specific rules for test APIs. For skipped tests and `.fixme`, use `suspicious/noSkippedTests`, which also covers `test.describe`, `test.step`, and bracket notation.

- `noPlaywrightElementHandle` and `noPlaywrightEval` flag element handles and `page.$eval()` or `page.$$eval()` calls, respectively.
- `noPlaywrightMissingAwait` and `noPlaywrightUselessAwait` check async and sync API calls, respectively. From 2.4.5, shared matchers such as `toBeVisible()` are checked for a Playwright page or locator so jest-dom assertions can use the same matcher without `await`.
- `noPlaywrightForceOption`, `noPlaywrightNetworkidle`, and `noPlaywrightPagePause` flag forced interactions, `waitUntil: "networkidle"`, and `page.pause()`.
- `noPlaywrightWaitForNavigation`, `noPlaywrightWaitForSelector`, and `noPlaywrightWaitForTimeout` flag the corresponding wait methods. `usePlaywrightValidDescribeCallback` requires a synchronous `test.describe()` callback.

(2026-10-biomejs-biome-release-notes) `nursery/noPlaywrightNthMethods` flags Playwright locators that select by position with `.first()`, `.last()`, or `.nth()`.

### Test assertion rules in 2.4.2

(2.4.0) `nursery/noConditionalExpect` flags conditional `expect()` assertions, and `nursery/useExpect` requires an assertion in the test. Starting in 2.4.5, Vitest's `assert`, `assertType`, and `expectTypeOf` count as assertions. From 2.4.9, a standalone asymmetric matcher or utility call such as `expect.stringContaining()` or `expect.extend()` is insufficient.

### Imported Jest and Vitest test APIs

(2026-11-biomejs-biome-release-notes) `nursery/noTestGlobals` flags Jest and Vitest APIs used as globals. Import those APIs in files where you enable this policy.

### Jasmine globals in Jest

(2026-11-biomejs-biome-release-notes) `nursery/noJasmineGlobals` flags Jasmine APIs such as `spyOn()`, `fail()`, `pending()`, and `jasmine` in Jest tests because the default Jest runner omits them.

### Test setup and teardown hooks

(2026-11-biomejs-biome-release-notes) `nursery/noTestHooks` flags setup and teardown hooks such as `beforeEach()` and `afterAll()`.

### Returns from test bodies

(2026-11-biomejs-biome-release-notes) `nursery/noReturnInTest` belongs to the `test` domain and flags `return` statements directly in test functions, including a returned assertion.

### Top-level test suites

(2026-11-biomejs-biome-release-notes) `nursery/useTopLevelDescribe` requires tests and hooks to be inside a `describe` block. Set `options.maxTopLevelDescribes` to limit the number of outermost suites in a file.

### Suite titles derived from imports

(2026-11-biomejs-biome-release-notes) `nursery/useDescribeFunctionTitle` flags a `describe()` title written as a string that matches an import's name or as the import's `.name` property. It suggests passing the imported value itself.

### Once-only assertion matchers

(2026-11-biomejs-biome-release-notes) `nursery/noExpectToHaveBeenCalledOnce` belongs to the `test` domain and suggests `toHaveBeenCalledTimes(1)` or `toBeCalledTimes(1)` in place of the corresponding `Once()` matcher.

### Equality assertions with boolean intermediates

(2026-11-biomejs-biome-release-notes) `nursery/useExpectEqualityMatcher` flags checks that put `===` or `!==` inside `expect()` and assert on the boolean. Write `expect(total).toBe(10)` to retain both values in the failure output.

### Length assertions

(2026-11-biomejs-biome-release-notes) `nursery/useExpectToHaveLength` flags comparisons of `.length` using `toBe()`, `toEqual()`, or `toStrictEqual()` and suggests `toHaveLength()`.

### Strict deep equality in tests

(2026-11-biomejs-biome-release-notes) `nursery/useExpectToStrictEqual` suggests `toStrictEqual()` for `toEqual()` assertions so an omitted property and one explicitly set to `undefined` compare differently.
