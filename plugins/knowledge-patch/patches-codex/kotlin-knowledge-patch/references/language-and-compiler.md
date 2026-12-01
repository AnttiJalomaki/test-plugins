# Language and compiler

[Skill index](../SKILL.md)

## Context, properties, and destructuring

### Context parameters and receiver migration

(2.4.0) Context parameters are stable in Kotlin 2.4.0 and no longer require the preview compiler flag at language version 2.4.

(2.3-tooling-guide) Kotlin 2.3.20 removes support for experimental context receivers. Migrate the declarations to context parameters. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#breaking-changes-and-deprecations)

(2.2-language-guide) Enable `-Xcontext-parameters` and remove `-Xcontext-receivers` because the flags are mutually exclusive. Use `with` to supply a nearer receiver when two compatible values at the same scope make a call ambiguous. [Guide](https://kotlinlang.org/docs/whatsnew22.html#preview-of-context-parameters) · [KEEP](https://github.com/Kotlin/KEEP/blob/context-parameters/proposals/context-parameters.md#extended-resolution-algorithm)

```kotlin
context(prefix: String)
fun label(name: String): String = "$prefix$name"

fun main() {
    println(with("Hi, ") { label("Ada") })
}
```

### Contextual properties (2.2-language-guide)

Declare context parameters on the whole property and implement it with explicit, computed accessors. Contextual properties disallow backing fields, initializers, and delegation. [KEEP](https://github.com/Kotlin/KEEP/blob/context-parameters/proposals/context-parameters.md#declarations-with-context-parameters)

### Context-parameter overload resolution (2.3-tooling-guide)

A context parameter no longer makes an overload more specific in Kotlin 2.3.20. If two overloads differ only by context parameters, a call can become ambiguous when the required context is available, so give the overloads distinct names where needed. The standard library now provides six `kotlin.context` overloads, down from 22. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#changes-to-overload-resolution-for-context-parameters)

### Context-sensitive name lookup

(2.2-language-guide) With `-Xcontext-sensitive-resolution`, an explicit return type, variable type, or parameter type can resolve an unqualified enum entry, as in `fun state(): State = READY` for `enum class State { READY }`. The preview also uses the subject of `when` and type information for sealed hierarchy checks and casts, and it excludes functions, parameterized properties, and extension properties. [Guide](https://kotlinlang.org/docs/whatsnew22.html#preview-of-context-sensitive-resolution)

(2.3-language-guide) The experimental lookup now includes sealed and enclosing supertypes of the contextual type. The compiler warns if context-sensitive lookup makes a type operator or equality check ambiguous, for example when an imported class clashes with a contextual name. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#changes-to-context-sensitive-resolution)

### Explicit backing fields

(2.4.0) Explicit backing fields are stable in Kotlin 2.4.0 and no longer require the preview compiler flag at language version 2.4.

(2.3-language-guide) Enable `-Xexplicit-backing-fields` to give a property a backing field with a more specific type than its public type. Within the backing field's private scope, Kotlin smart-casts property access to the field's type. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#explicit-backing-fields)

```kotlin
val names: List<String>
    field = mutableListOf<String>()

fun addName(name: String) {
    names.add(name)
}
```

### Name-based destructuring

(2.3-tooling-guide) Set `-Xname-based-destructuring=only-syntax` to enable explicit property matching while keeping existing parentheses positional. Use `name-mismatch` to warn about positional names that differ from data-class properties, or `complete` to make short-form parentheses match by name and use square brackets for positions. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#name-based-destructuring)

```kotlin
data class User(val name: String, val email: String)

fun show(user: User) {
    (val address = email, val username = name) = user
    val [first, second] = user
    println("$username <$address> ($first, $second)")
}
```

(2026-09-jetbrains-kotlin-release-notes) Short-form name-based destructuring also works with multi-field value classes when name-based matching is enabled. The compiler removed the old multi-field `@JvmInline` form. [KT-86018](https://youtrack.jetbrains.com/issue/KT-86018) [KT-86849](https://youtrack.jetbrains.com/issue/KT-86849)

### Collection literals and companion operators (2026-09-jetbrains-kotlin-release-notes)

With `-Xcollection-literals`, collection literals can resolve to an `of` operator in a companion block. The fallback to `List` applies only when the expected type is a supertype of `List`. [KT-85535](https://youtrack.jetbrains.com/issue/KT-85535) [KT-84295](https://youtrack.jetbrains.com/issue/KT-84295) [KT-86482](https://youtrack.jetbrains.com/issue/KT-86482)

## Control flow, lambdas, and contracts

### Nested type aliases and data-flow exhaustiveness

(2.3-language-guide) Nested type aliases and data-flow-based exhaustiveness checks for `when` are stable in Kotlin 2.3.0. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#stable-features)

(2.2-tooling-guide) Enable `-Xdata-flow-based-exhaustiveness` to let a `when` expression count cases ruled out by preceding checks and early returns. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#data-flow-based-exhaustiveness-checks-for-when-expressions)

```kotlin
enum class Mode { ON, OFF }

fun enabled(mode: Mode): Boolean {
    if (mode == Mode.OFF) return false
    return when (mode) { Mode.ON -> true }
}
```

### Negated type checks in when (2.3.0)

Kotlin 2.3.10 fixes a `NoWhenBranchMatchedException` that could occur in a `when` with an `!is` check when a non-sealed class sits between types in the hierarchy. [KT-82841](https://youtrack.jetbrains.com/issue/KT-82841)

### Overloads for regular and suspend lambdas (2.2-tooling-guide)

In Kotlin 2.2.20, use `-language-version 2.3` to preview the new overload rule. For overloads `fun runBlock(block: () -> Int)` and `fun runBlock(block: suspend () -> Int)`, `runBlock { 42 }` selects the regular overload and `runBlock(suspend { 42 })` selects the suspend overload. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#improved-overload-resolution-for-lambdas-with-suspend-function-types)

### Returns in expression-bodied functions (2.2-tooling-guide)

With `-language-version 2.3`, an explicitly typed expression-bodied function can return early, as in `fun label(s: String?): String = (s ?: return "unknown").trim()`. Add explicit return types to existing expression bodies that use a nonlocal return inside an inline lambda or a nested expression, since those implicit-type cases are deprecated at language version 2.3. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-return-statements-in-expression-bodies-with-explicit-return-types)

### Reified exception types (2.2-tooling-guide)

With `-Xallow-reified-type-in-catch`, an `inline fun <reified E : Throwable>` can use `catch (e: E)` to catch the exception type chosen by its caller. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-reified-types-in-catch-clauses)

### Contracts for generic types, accessors, and operators (2.2-tooling-guide)

Add `-Xallow-contracts-on-more-functions` and opt in to `ExperimentalContracts` to use generic type assertions in contracts and to declare contracts in property accessors. The same flag enables contracts in `invoke`, `contains`, `rangeTo`, `rangeUntil`, `componentN`, `iterator`, `unaryPlus`, `unaryMinus`, `not`, `inc`, and `dec`. [Generic assertions](https://kotlinlang.org/docs/whatsnew2220.html#support-for-generics-in-contract-type-assertions) · [Accessors and operators](https://kotlinlang.org/docs/whatsnew2220.html#support-for-contracts-inside-property-accessors-and-specific-operator-functions)

### Contracts for conditionally non-null results (2.2-tooling-guide)

Enable `-Xallow-condition-implies-returns-contracts` and opt in to both `ExperimentalContracts` and `ExperimentalExtendedContracts`. A contract can tell the compiler that a nullable return type is non-null when the caller can prove a condition on an argument. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-the-returnsnotnull-function-in-contracts)

```kotlin
import kotlin.contracts.*

@OptIn(ExperimentalContracts::class, ExperimentalExtendedContracts::class)
fun clean(value: String?): String? {
    contract { (value != null) implies (returnsNotNull()) }
    return value?.trim()
}
```

### Conditions guaranteed inside lambdas (2.2-tooling-guide)

Enable `-Xallow-holdsin-contract` and opt in to `ExperimentalContracts` and `ExperimentalExtendedContracts`. In `contract { condition holdsIn block }`, a caller's condition such as `input is String` is available for smart casts inside the lambda, provided the implementation enforces it on every invocation. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-holdsin-keyword)

### Unused return value checker (2.3-language-guide)

Enable the experimental checker with `-Xreturn-value-checker=check` to warn about discarded results from marked APIs, including much of the standard library, or use `-Xreturn-value-checker=full` to treat every file being compiled as marked. Mark classes with `@MustUseReturnValues` or files with `@file:MustUseReturnValues`, and exempt functions with `@IgnorableReturnValue`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#unused-return-value-checker)

```kotlin
fun computeValue(): Int = 42

fun main() {
    val _ = computeValue() // Discard this result explicitly.
}
```

## Type checking and API restrictions

### Projected type aliases in constructors and supertypes (2.2-language-guide)

K2 rejects constructor calls and supertypes written through aliases that expand to projected types such as `Base<out Number>`. Use the original class with a valid type argument, such as `Base<Number>`, at the constructor or supertype site. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#prohibit-constructor-call-and-inheritance-on-type-aliases-with-variance-in-expanded-types-in-k2)

### Inaccessible type arguments in expressions (2.2-language-guide)

K2 now reports an error for expression types with generic arguments the compiler cannot see through indirect dependencies. Put the defining dependency on the compilation classpath when a call exposes such a type. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#prohibit-inaccessible-generic-types-from-indirect-dependencies)

### Inferred upper-bound checks

(2.3-language-guide) Kotlin 2.3.0 reports `UPPER_BOUND_VIOLATED` for implicit type arguments that violate upper bounds in type-alias cases. Check the inferred arguments against the expanded type's bounds when migrating affected calls. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#report-upper-bound-constraint-violation-errors-for-inferred-types-with-typealiases)

(2.3.0) Kotlin 2.3.21 postpones the compiler check named `DontIgnoreUpperBoundViolatedOnImplicitArguments`. [KT-85405](https://youtrack.jetbrains.com/issue/KT-85405)

### Intersection types inferred for reified parameters (2.3-language-guide)

The compiler now rejects an inferred intersection type for a `reified` type parameter. Supply an explicit type argument that satisfies the function's bounds. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#prohibit-reified-type-parameters-from-being-inferred-as-intersection-types)

### Expected types for reified calls in lambdas (2.4.10)

Kotlin 2.4.10 propagates the expected type to an inline call with a reified type parameter inside a lambda with an Elvis (`?:`) expression. [KT-86728](https://youtrack.jetbrains.com/issue/KT-86728)

### Published functional interfaces in K2 (2.2.0)

Kotlin 2.2.21 fixes the `NON_PUBLIC_CALL_FROM_PUBLIC_INLINE` diagnostic when public inline code uses an internal `fun interface` marked with `@PublishedApi`. [KT-80936](https://youtrack.jetbrains.com/issue/KT-80936)

### Stable subclass opt-in (language-roadmap)

`@SubclassOptInRequired` is stable as of Kotlin 2.1.0. Use it when extending or implementing an API requires an opt-in while ordinary use of the API is unrestricted. [KT-54617](https://youtrack.jetbrains.com/issue/KT-54617)

## Annotations and compiler integration

### Default annotation use-site targets (2.2-language-guide)

Enable `-Xannotation-default-target=param-property` to apply an untargeted annotation to the applicable constructor parameter and to the Kotlin property, falling back to the backing field when the property target is inapplicable. Use an explicit site such as `@param:Email`, or select `-Xannotation-default-target=first-only` for the previous project-wide behavior. [Guide](https://kotlinlang.org/docs/whatsnew22.html#new-defaulting-rules-for-use-site-annotation-targets)

### Property annotation propagation to JVM records (2.2-language-guide)

Enable `-Xannotation-target-all` and use `@all:Positive val age: Int` on a `@JvmRecord` constructor property to propagate the annotation to applicable property, getter, backing field, and constructor parameter sites, plus the record component when the annotation supports Java's `RECORD_COMPONENT`. Declare that target with `java.lang.annotation.Target` alongside Kotlin's `@Target` and keep their overlapping targets consistent to avoid the new compiler warning. [Guide](https://kotlinlang.org/docs/whatsnew22.html#improved-support-for-annotating-jvm-records)

### Constants in nested Java annotations (2.4.10)

A `const val` used in an array argument of a nested Java annotation compiles in cases that previously threw `IllegalStateException: No value for annotation parameter`. [KT-86939](https://youtrack.jetbrains.com/issue/KT-86939)

### Analysis API type construction (2026-09-jetbrains-kotlin-release-notes)

Analysis API clients can construct function types and change a `KaFunctionType`'s return type through the type-building API. [KT-66566](https://youtrack.jetbrains.com/issue/KT-66566) [KT-85037](https://youtrack.jetbrains.com/issue/KT-85037) [KT-65912](https://youtrack.jetbrains.com/issue/KT-65912)

## Compiler modes and diagnostics

### Removed language-version modes (2.3-language-guide)

`-language-version=1.8` is an error on every target, and `-language-version=1.9` is available only on JVM. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#drop-support-in-language-version-for-1-8-and-1-9)

### Experimental language version (2026-09-jetbrains-kotlin-release-notes)

The compiler accepts `-language-version 2.6` for experimenting with that language version. [KT-85667](https://youtrack.jetbrains.com/issue/KT-85667)

### Per-diagnostic warning levels (2.2-language-guide)

Use `-Xwarning-level=UNCHECKED_CAST:error` to promote an individual warning, `:disabled` to suppress it, or `:warning` to emit it even under `-Werror` or `-nowarn`. `:warning` can also enable an individual `-Wextra` check. [Guide](https://kotlinlang.org/docs/whatsnew22.html#kotlin-compiler-unified-management-of-compiler-warnings)

### Compiler option warnings (2026-09-jetbrains-kotlin-release-notes)

The CLI warns about removed arguments, including the removed `-Xklib-normalize-absolute-path` option. It also warns when a compiler argument attempts to disable a stable language feature. [KT-86473](https://youtrack.jetbrains.com/issue/KT-86473) [KT-85591](https://youtrack.jetbrains.com/issue/KT-85591) [KT-86202](https://youtrack.jetbrains.com/issue/KT-86202)

### Machine-readable compiler option schema (2.2-tooling-guide)

Use `org.jetbrains.kotlin:kotlin-compiler-arguments-description` to read compiler options, descriptions, and version metadata from a code representation or JSON. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-common-schema-for-kotlin-compiler-options)
