# Build, Runtime, and State

- [Composition locals, effects, and remembered values](#composition-locals-effects-and-remembered-values)
- [Composition, recomposition, and node lifecycle](#composition-recomposition-and-node-lifecycle)
- [Dependencies, compiler, and build requirements](#dependencies-compiler-and-build-requirements)
- [Diagnostics, inspection, and tracing](#diagnostics-inspection-and-tracing)
- [Retention and saved state](#retention-and-saved-state)
- [Snapshot state and observation](#snapshot-state-and-observation)

## Composition locals, effects, and remembered values

### Captured values in local composables (1.0.0-beta04)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Local composable functions no longer skip based on their own parameters in this release. A parameterless local composable now updates when a parameter it captures from its enclosing composable changes. [Local composable change](https://android-review.googlesource.com/#/q/I5648a5f11c89e71c6b8c748f111c47bcafee9178)

### Composable default arguments (0.1.0-dev15)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Compose subscribes to state read by a composable expression in a default argument. When an argument is omitted, changes to state read by that default can now invalidate the composition. [Compiler behavior change](https://android-review.googlesource.com/#/q/I607560574d83b4b6c1e68ff72cc4124c5f8c2602)

### Composable property delegates (1.5.0-alpha02)

*Source: `compose-runtime-releases-part-002`.*

Declare a delegate's `getValue` operator `@Composable` when reading the delegated property needs to call composable APIs, such as a composition local's `current` getter.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.compositionLocalOf
import kotlin.reflect.KProperty

private val LocalScale = compositionLocalOf { 1 }

private object ScaleDelegate {
    @Composable
    operator fun getValue(receiver: Any?, property: KProperty<*>): Int = LocalScale.current
}

@Composable
fun currentScale(): Int {
    val scale by ScaleDelegate
    return scale
}
```

### Composable property getters (1.0.0-alpha09)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Move `@Composable` from the property declaration to the getter when the getter calls composable APIs. [Getter annotation change](https://android-review.googlesource.com/#/q/Id91977f2583b81d3e4e51bbf120cfaf943be25d5)

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.compositionLocalOf

private val LocalScale = compositionLocalOf { 1 }

val currentScale: Int
    @Composable get() = LocalScale.current
```

### Composition locals after moving content (1.6.0)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

Movable content now reads the correct composition-local values after it moves to a different provider. Earlier builds could supply the wrong values after a move. [Movable content fix](https://android-review.googlesource.com/#/q/I99bccb7c7ef6b60ea07512c1c4d25399f9dec58f)

### Computed composition locals (1.7.0 and 1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Use `providesComputed` to derive a local from other locals and read those values through `currentValue` inside the lambda. In 1.13.0-alpha01, `staticCompositionLocalWithComputedDefaultOf { LocalBaseScale.currentValue * 2 }` computes its fallback and uses static composition-local behavior when a value is provided.

```kotlin
val LocalBaseScale = staticCompositionLocalOf { 1 }
val LocalScale = staticCompositionLocalOf { 1 }

@Composable
fun ScaledContent(content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalScale providesComputed { LocalBaseScale.currentValue * 2 },
        content = content,
    )
}
```

### Default for a single composition local (1.7.0-alpha06 and 1.8.0-alpha06)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

The single-value provider now honors `providesDefault` correctly. `CompositionLocalProvider(LocalScale providesDefault 2) { Content() }` keeps the ancestor's value when `LocalScale` is already provided. [1.7 fix](https://android-review.googlesource.com/#/q/Ie91e0e0106aedafb03850a9a1bdf560bc0960d55) · [1.8 fix](https://android-review.googlesource.com/c/platform/frameworks/support/+/3318540)

### Effect cleanup ordering (1.9.0 and 1.10.0-alpha04)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

Runtime 1.9.0 fixes cases where `RememberObserver.onForgotten()` and `DisposableEffect` cleanup ran out of order. Runtime 1.10.0-alpha04 also corrects the order when a value is remembered between a composable call and a conditional group that can leave composition. [1.9.0 callback fix](https://android-review.googlesource.com/#/q/Ic1c9127c3faf980e373eaa2c162a6cc49d55ff28) · [1.10.0-alpha04 callback fix](https://android-review.googlesource.com/#/q/I453f64705cc4dd092c14f0027d837b00760b80f7)

### Flow collection dispatcher (0.1.0-dev17)

*Source: `compose-runtime-releases-part-002`.*

`Flow.collectAsState()` inherits its default dispatcher from the composition. Supply `context` explicitly if collection must use a particular dispatcher.

### Host-default composition locals

*Source: `1.11.0`.*

Use `compositionLocalWithHostDefaultOf` to fall back to a host-provided value such as an Android view tag. Custom hosts can supply values through `LocalHostDefaultProvider` and `HostDefaultProvider`, and `HostDefaultKey` is now an interface so a key can implement several lookup mechanisms.

### Inherited ambient values (1.0.0-alpha07)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Use `provideDefault` to supply a fallback from a nested provider only when an ancestor has supplied no value for that ambient. [Fallback provider API](https://android-review.googlesource.com/#/q/Id663500276ad2ec3e5a5b1310a81efbf3acc0842)

### Initial LiveData value (1.4.0)

*Source: `compose-runtime-releases-part-002`.*

`observeAsState(initial)` uses an initialized `LiveData`'s current value on the first composition. The `initial` argument is the fallback for an uninitialized source.

### Initial values for RxJava 2 state (1.0.0-alpha07)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Pass an explicit initial value to `subscribeAsState`, such as `observable.subscribeAsState(initial = emptyList())` for an `Observable<List<T>>`. Alpha07 removes the deprecated overloads that omitted the initial value. [RxJava 2 adapter change](https://android-review.googlesource.com/#/q/Idb72f5d9df0562cdfe1c0e77d89f228e9e01e857)

### Keyed side effects (1.12.0)

*Source: `compose-runtime-releases-part-001`.*

Use `SideEffect(documentId) { onDocumentOpened(documentId) }` to run a synchronous effect after successful composition on first entry and when the key changes.

### Layout node deactivation before effect disposal (1.5.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

When a layout node deactivates, its deactivation callbacks run before `DisposableEffect` cleanup. [Callback order change](https://android-review.googlesource.com/#/q/I5957617e9f15af8d581b5cf304f5312bba310169)

### Legacy effect timing (1.0.0-alpha02)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Replace `onPreCommit` with `onCommit` on this alpha. Both `onCommit` and `onActive` now run in the same Choreographer frame as the composition commit. [Effect timing change](https://android-review.googlesource.com/#/q/I70403eea442a7a003f08e7b1d19e44e0134ea077)

### Migrating legacy effects (1.0.0-alpha06 to alpha11)

*Source: `compose-runtime-releases-part-002`.*

Migrate `onCommit` without keys to `SideEffect` and keyed `onCommit` with cleanup to `DisposableEffect`, which requires `onDispose`. Replace `LaunchedTask` with `LaunchedEffect` and provide an explicit key, using `Unit` when the coroutine should start once per entry into composition.

### Remember callbacks within one paused apply (1.9.0)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

When applying paused work, Runtime suppresses paired `onRemembered` and `onForgotten` callbacks for values that would enter and leave composition in that same apply. [Remember callback fix](https://android-review.googlesource.com/#/q/I570b2436b95c7f8fb88a6f9824dbb9b8bccbc0fa)

### Remember observer order around local overrides (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

In `GapComposer`, Runtime fixes cases where an observer remembered after a `withCompositionLocal` block received `onForgotten()` before observers inside the block. [Observer ordering fix](https://android-review.googlesource.com/#/q/I4d54cb4f4bded090d77b65ead27b60ef455c487c)

### Remember observer registration (1.6.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Return the `RememberObserver` itself from the `remember` calculation when its cleanup depends on composition lifecycle callbacks. Runtime 1.6.0 dispatches those callbacks only for observers stored as remembered values. [Observer lifecycle change](https://android-review.googlesource.com/#/q/I9ef6f7f45b623079f0f394c7ba4943554fc29263)

### Remembered object lifecycle (1.0.0-alpha11)

*Source: `compose-foundation-releases-part-003`.*

Replace `CompositionLifecycleObserver` with `RememberObserver` and migrate `onEnter` and `onLeave` to `onRemembered` and `onForgotten`. Callbacks now follow each remembered reference, and `onAbandoned` lets you release resources created before the object entered composition.

### Remembered values after movable groups (1.9.0-alpha01)

*Source: `jetpack-compose-1.9.1-compose-runtime-releases-part-001`.*

Runtime preserves `remember` values when recomposing an elided group that follows a movable group. This fixes unexpected state resets when that recomposition reruns a `remember` initializer. [Remembered value fix](https://android-review.googlesource.com/#/q/I62cab3671fb6bf567e9f2c66996638247a8021f0)

### Remembering movable content in composition (1.9.0-alpha04)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

Compose lint now checks calls to `movableContentOf` made during composition. Use `remember { movableContentOf { Content() } }` to keep the same movable lambda across recompositions. [Movable content lint](https://android-review.googlesource.com/#/q/I2738d6889fdf3aea8a6017d30c8a8f53c7915e9d)

### Returning values from composition local providers (1.10.0 and 1.13.0-alpha02)

*Source: `compose-runtime-releases-part-001`.*

Use `withCompositionLocal(LocalScale provides 2) { LocalScale.current }` to return a result from a composition local override. In 1.13.0-alpha02, `withLocalRetainedValuesStore` lets content return a result from a retained values store override.

### Returns from remember calculations (1.3.0-beta03)

*Source: `compose-runtime-releases-part-002`.*

The lambdas passed to `remember` and `rememberCoroutineScope` are now `crossinline`. Move a return from the enclosing function before the call, or use a labeled return if it should return a value from the lambda.

### RxJava on JVM

*Source: `1.10.0`.*

The `runtime-rxjava2` and `runtime-rxjava3` artifacts now publish a JVM target for use outside Android.

### Shortening vararg remember keys (1.12.0-beta01)

*Source: `compose-runtime-releases-part-001`.*

Recompile affected code to pick up the fix for `remember(*keys)` returning a stale value when the new array is a shorter prefix of the old one.

## Composition, recomposition, and node lifecycle

### Accessing nodes after composition (1.0.0-alpha10)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

The runtime creates and initializes composition nodes during the apply-changes phase, after composable functions finish. Move work that needs the initialized nodes into `SideEffect`. [Apply phase change](https://android-review.googlesource.com/#/q/I018dab05a0486e8db663aea39a7546aa73142c11)

### Applier position after moving root content (1.10.0-alpha02)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

When movable content changes a composition's root node, Runtime dispatches the pending `Applier.up()` so subsequent operations start from the correct parent. [Applier fix](https://android-review.googlesource.com/#/q/I7c5835bab1e6565813567c985f574907cc1d4d56) · [Follow-up fix](https://android-review.googlesource.com/#/q/I47b70ec2f90273a55aa7d794a58280cf513b66ff)

### Apply observers and newly created state (1.12.0-beta01)

*Source: `compose-runtime-releases-part-001`.*

Snapshot apply observers now receive notifications when one snapshot creates a state object and a concurrent snapshot modifies it before the creating snapshot is applied.

### Awaiting composition

*Source: `1.10.0`.*

Use `awaitOrScheduleNextCompositionEnd()` to wait for the recomposer to finish composing the current frame. When idle, it schedules a frame and waits for that frame's composition to finish.

### Build tools and lifecycle observers (1.0.0)

*Source: `compose-ui-releases-part-003`.*

With Android Studio Bumblebee Canary 4 or AGP `7.1.0-alpha04` or `7.1.0-alpha05`, `DefaultLifecycleObserver.onCreate` can fail with `AbstractMethodError`. The release notes give `minSdkVersion 24` as a temporary workaround for those tool versions.

### Cancelling a frame wait during dispatch (1.9.0-alpha02)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

Runtime fixes a deadlock that could affect Molecule when a suspended `FrameClock.withFrameNanos` call was cancelled while the clock dispatched a frame. [Frame cancellation fix](https://android-review.googlesource.com/#/q/I89cab8e3eab14ed9a85b36e151f11b5f526a01fd)

### Cancelling paused composition

*Source: `1.9.0`.*

Dispose the composition after cancelling paused work because reusing it throws. Use `isApplied` and `isCancelled` to inspect the paused work, and expect `onAbandoned` on its remember observers when it is cancelled.

### CheckResult deprecation

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

Remove direct references to the deprecated Compose Runtime `CheckResult` API. [Deprecation](https://android-review.googlesource.com/#/q/I329342171d0e1081acaf7929a82895b9c985c71e)

### Composable reflection (1.3.0 to 1.4.0)

*Source: `compose-runtime-releases-part-002`.*

Use `ComposableMethod` for reflective invocation of composable methods. From 1.4.0, read `ComposableMethod.parameterTypes` to inspect the composable's parameter types.

### Compose 1.13 upgrade requirements

*Source: `2026-11-jetpack-compose-release-notes-supplement-1`.*

Use Compose BOM `2026.11.01` for the stable 1.13 core modules. This upgrade requires Kotlin 2.2 or newer and `compileSdk` 37.1. [Release notes](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)

```kotlin
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
}
```

### Composition registration observers (1.8–1.9)

*Source: `compose-runtime-releases-part-001`.*

Tooling can observe compositions as they are registered with a recomposer. Starting in 1.9, the registration callback runs before initial composition, so tooling can attach observers for the first pass.

### Concurrent recomposition (1.0.0-beta01)

*Source: `compose-runtime-releases-part-002`.*

A host running its own recomposer can use the experimental `runRecomposeConcurrentlyAndApplyChanges` API to recompose invalidated compositions off the main frame loop.

### Custom applier disposal

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004` (2020-07-22).*

Implement `Applier.clear()` to clear the applier's tree when the composition is disposed.

### Custom applier insertion and batches (1.0.0-alpha07 to 1.5.0-beta01)

*Source: `compose-runtime-releases-part-002`.*

Move the old `insert()` implementation to `insertTopDown()` or `insertBottomUp()` according to when the tree should attach a node, and leave the other hook empty. Use `onBeginChanges()` and `onEndChanges()` to bracket batched tree updates, and expect `onEndChanges()` during composition disposal from 1.5.0-beta01.

### Custom composition contexts (1.0.0-alpha11 to beta01)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Replace `compositionReference()` with `rememberCompositionReference()` in alpha11 and migrate the `CompositionReference` type to `CompositionContext` in alpha12. In beta01, drop the old `key` argument when creating a `Composition`. [Reference API change](https://android-review.googlesource.com/#/q/I583a8efa6e3d3bc303792b825b948b3722ada103) · [Context rename](https://android-review.googlesource.com/#/q/I53fcb2d87d57c95c293108bf80e54c7d17064f24) · [Composition API change](https://android-review.googlesource.com/#/q/I99b7de8ea0fb5d73a0ee4667a65e35d976383831)

### Custom node initialization

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

In a custom node updater, pass the initial value directly to `Updater.init(value, block)` to avoid capturing it in the initializer. The inline overload of `Updater.set` is deprecated. [Updater API changes](https://android-review.googlesource.com/#/q/Id679eefb099cbf45c00ba01338af5c1cfa2f8782)

```kotlin
import androidx.compose.runtime.Updater

fun Updater<StringBuilder>.initializeText(text: String) {
    init(text) { initialText -> append(initialText) }
}
```

### Custom node lifecycle (1.4.0)

*Source: `compose-runtime-releases-part-002`.*

Implement `ComposeNodeLifecycleCallback` on a custom composition node to receive lifecycle notifications for the node itself.

### Custom state factories (1.5.0-beta01)

*Source: `compose-runtime-releases-part-002`.*

Annotate a custom state factory with `@StateFactoryMarker` when callers should use `remember` to keep its result across recompositions.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.snapshots.StateFactoryMarker

@StateFactoryMarker
fun counterState() = mutableStateOf(0)

@Composable
fun rememberCounterState() = remember { counterState() }
```

### Deactivated-node crash in pausable composition

*Source: `jetpack-compose-1.10.6-compose-runtime-releases-part-001`.*

Compose Runtime 1.10.6 fixes the pausable composition crash reported as `Apply is called on deactivated node`. [Deactivated-node fix](https://android-review.googlesource.com/#/q/I880c073ea4ea5d479c1aee99a9cbc3321e010c31)

### Disposal of offscreen lazy items (1.0.0-beta07)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

`LazyColumn` and `LazyRow` can keep up to two previously visible items composed after they scroll offscreen, delaying item disposal. [Lazy item lifetime change](https://android-review.googlesource.com/#/q/Ie5555c9a7031dc9bd31f452a0ed9b28d8a337f5f)

### Duplicate pauses of a recomposition scope (1.9.1)

*Source: `jetpack-compose-1.9.0-compose-runtime-releases-part-001`.*

Pausable composition prevents the same recompose scope from being paused twice. [Scope pause fix](https://android-review.googlesource.com/#/q/I060b2aa9277722351543c8873b52f7dad872a06c)

### Empty base methods (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Omit the `super` call when overriding a Compose method marked `@EmptySuper`. [Override annotation](https://android-review.googlesource.com/#/q/Id407ba2271cefe08c55717409ca22dbf23922c9e)

### Exceptions from recomposition (1.6.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

The recomposition loop now rethrows exceptions it previously swallowed. [Exception propagation change](https://android-review.googlesource.com/#/q/I93d0b31d3d4a4b0298db5d604572761fad143464)

### Exceptions in pausable composition (1.8.0-beta02)

*Source: `jetpack-compose-1.8.0-compose-runtime-releases-part-001`.*

Pausable composition now rethrows exceptions it catches while composing, so callers driving paused work receive the failure. [Exception propagation fix](https://android-review.googlesource.com/#/q/Ib01c8e75f9c32638fc658bf0ad9df01e103d8e89)

### Explicit recomposition

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004` (2020-07-22).*

Replace `Recompose` with `MutableState` updates for ordinary recomposition. Call `invalidate` to explicitly recompose the current scope.

### Immediate recomposition in Molecule (1.9.0-alpha04)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

Runtime fixes missed recompositions when Molecule runs with `RecompositionMode.Immediate`. [Immediate recomposition fix](https://android-review.googlesource.com/#/q/I9f3a9b3d879aef23a73eb4110f2efed6cca81dfa)

### Invalidations during movable content transfers (1.9.0 and 1.9.5)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

Runtime 1.9.0 fixes cases where an invalidation that arrived during a move could trigger recomposition at the old location. Runtime 1.9.5 transfers the moving scope's pending invalidations before removing it from the slot table. [Recomposition location fix](https://android-review.googlesource.com/#/q/Icd2fa594f8e701b98b7241bf3279c3a92861099d) · [Invalidation transfer fix](https://android-review.googlesource.com/#/q/I9d1230d2fc2ff52f9e041b4d42bb6d3d86fd1d80)

### Lifecycle order in pausable composition (1.9.0)

*Source: `jetpack-compose-1.11.2-compose-runtime-releases-part-001`.*

When a node is deactivated and reused during pausable composition, the runtime guarantees `onDeactivate()` runs before `onReuse()`. [Callback ordering fix](https://android-review.googlesource.com/#/q/I996e45fe97e2edbcceb776cf2fff009fe1b6ad8a)

### Lifecycle owner import (1.7.0-alpha05)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Import `androidx.lifecycle.compose.LocalLifecycleOwner` from `androidx.lifecycle:lifecycle-runtime-compose`. This lets modules that use the composition local get it from Lifecycle. [Lifecycle owner move](https://android-review.googlesource.com/#/q/I6c41b92eb6aaab67e7d733dfe3fe0b429b46becf)

### Logging captured composition exceptions (1.10.0-alpha03)

*Source: `jetpack-compose-1.9.1-compose-runtime-releases-part-001`.*

Compose Runtime now logs exceptions it captures during composition. Look in the runtime log for the exception when diagnosing a captured composition failure. [Exception logging](https://android-review.googlesource.com/#/q/I47d789b046af1019114a965dc8b7b8950481094e)

### Movable content disposal before the recomposer goes idle (1.9.0-alpha02)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

When paused composition discards movable content during `resume()`, the recomposer now processes the pending discard before reporting that it is idle. [Disposal fix](https://android-review.googlesource.com/#/q/Ie54168320625f09c9390d542caa625f1f0d1d896)

### Movable content exception (1.11.2 and 1.12.0-alpha03)

*Source: `jetpack-compose-1.11.2-compose-runtime-releases-part-001`.*

These releases fix a rare exception when using movable content. [Runtime fix](https://android-review.googlesource.com/#/q/Ic478fb977ff8d650caa481f33ad0a2f0fa4c9671)

### Nested movable content with the experimental slot table (1.12.0-beta02)

*Source: `jetpack-compose-1.11.4-compose-runtime-releases-part-001`.*

Runtime 1.12.0-beta02 fixes an `ArrayIndexOutOfBoundsException` that could occur with nested `movableContentOf` when the experimental slot table was enabled. [Runtime fix](https://android-review.googlesource.com/#/q/I85daf75aa5dd28409289dcee04ad49a808e0da3e)

### Node release order (1.6.1 and 1.7.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Node `onRelease` callbacks follow the same disposal ordering as `RememberObserver.onForgotten` callbacks. [Release callback ordering](https://android-review.googlesource.com/#/q/I0429d56ae6d02406fbc6f062d1c1ca040030ab09)

### Observing and closing a recomposer (1.0.0-alpha12 to 1.1.0-alpha06)

*Source: `compose-runtime-releases-part-002`.*

Use `Recomposer.close()` to keep recomposing until composition child coroutines finish, and migrate `shutDown()` to `cancel()`. To observe an individual recomposer, migrate `state` to `currentState`, which exposes its status as a `StateFlow`.

### Observing recomposition causes (1.9.0-beta01)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

The experimental composition observer APIs expose more detail about what triggered a recomposition. Tooling can capture those causes alongside recomposition events. [Composition observer changes](https://android-review.googlesource.com/#/q/I32b6ac0ac3c4c584e03c755a1651b28882ae4a37)

### Opting into the experimental slot table (1.11.0 to 1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Set `ComposeRuntimeFlags.isLinkBufferComposerEnabled = true` to opt in app-wide, including dependencies. Minified builds also need to set the assumption in the app's ProGuard rules. Starting in 1.13.0-alpha01, use the method form with parentheses.

```proguard
-assumevalues public class androidx.compose.runtime.ComposeRuntimeFlags {
    static boolean isLinkBufferComposerEnabled() return true;
}
```

### Parent links for subcompositions (1.8.0-alpha07)

*Source: `jetpack-compose-1.8.0-compose-runtime-releases-part-001`.*

Layout inspection tools can now use a Runtime tooling API to associate a subcomposition with its parent when the two compositions lack a bridging node. [Subcomposition tooling API](https://android-review.googlesource.com/#/q/I4ce3da156737b5f18b5d9a8fffc73542a988b9cc)

### Pausable subcomposition

*Source: `1.8.0`.*

Use `PausableComposition` to build a subcomposition across multiple work intervals and apply it once composition is complete. Pausing requires compiler support.

### Pending state after a composition failure (1.8.0-beta01)

*Source: `jetpack-compose-1.8.0-compose-runtime-releases-part-001`.*

If composition throws an `Error` or another `Throwable` outside the `Exception` hierarchy, Runtime now avoids the secondary `Pending composition has not been applied` failure. [Composition failure fix](https://android-review.googlesource.com/#/q/I356be5d99df41138be790275807544b2d717050c)

### Positional Material button colors (1.0.0-beta01)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

`ButtonDefaults.buttonColors()` reordered parameters of the same type, so existing positional calls can compile with different colors. Use named arguments such as `ButtonDefaults.buttonColors(backgroundColor = fill, contentColor = textColor)`. [Material API changes](https://android-review.googlesource.com/#/q/I1cc669dfec6194e13843879823bfdc97f98a7d20)

### Recomposition before subcomposition removal (1.5.0)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

Runtime skips recomposing a subcomposition that is about to be removed. Use disposal callbacks for work that needs to run when the subcomposition leaves. [Subcomposition removal change](https://android-review.googlesource.com/#/q/Ieeb9919897a9f9b4274ddc77e66608a673cd1112)

### Recomposition during an active composition pass (1.9.1)

*Source: `jetpack-compose-1.9.0-compose-runtime-releases-part-001`.*

The recomposer skips a composition while that composition is already composing. [Recomposition scheduling fix](https://android-review.googlesource.com/#/q/Iacb01dfc10a13ebe30e9594fa430b0e2f56bca49)

### Recomposition in stopped Android windows (1.5.0)

*Source: `compose-runtime-releases-part-001`.*

After `ON_STOP`, a window's recomposer continues to process state changes. Calls to `withFrameNanos`, including animation ticks, suspend while the window is stopped.

### Recomposition with the experimental slot table (1.12.0-alpha03 to beta01)

*Source: `jetpack-compose-1.11.2-compose-runtime-releases-part-001`.*

With the experimental slot table enabled, alpha03 fixes unexpected recalculation of default arguments that could cause test timeouts. Beta01 also fixes cases where composables invalidated during composition were skipped. [Default argument fix](https://android-review.googlesource.com/#/q/I783dcb968d5af58fe2cfcbb7b7bb8d1dcc158709) · [Invalidation fix](https://android-review.googlesource.com/#/q/Ie29fe654c682ea4307d411104dcb5bfa87017b18)

### Repeatable composable targets (1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Apply multiple `@ComposableTarget` annotations to a declaration that supports more than one target.

### Repeated calls to movable content (1.2.0 to 1.3.0)

*Source: `compose-runtime-releases-part-002`.*

Each invocation of the same `movableContentOf` lambda has its own state and nodes. When calls leave and enter, Compose hands off state and nodes from the first leaving calls to the entering calls in call order and disposes any unclaimed state. From 1.3.0, content can also move into and out of `SubcomposeLayout`.

### Required frame clocks (1.0.0-beta03)

*Source: `compose-foundation-releases-part-003`.*

Supply a `MonotonicFrameClock` in the coroutine context for `withFrameNanos` and `Recomposer.runRecomposeAndApplyChanges`. Both throw `IllegalStateException` when the clock is missing, and `DefaultMonotonicFrameClock` is deprecated.

### Resuming a paused composition on another thread (1.10.0-alpha03)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

Runtime fixes pending notifications getting out of sync when `resume()` runs on a worker thread and the main thread recomposes on the next frame. [Notification fix](https://android-review.googlesource.com/#/q/Ie5f178c03e698aa112b5d531284b0cad7ea7e28c)

### Reusable subcompositions (1.6.0)

*Source: `compose-runtime-releases-part-001`.*

Use `ReusableComposition.deactivate()` to remove observations while preserving nodes. Call `setContent` to reactivate the composition.

### Reusing nodes across content changes (1.0.0-beta07 to 1.2.0)

*Source: `compose-runtime-releases-part-002`.*

`ReusableContent(key)` can keep nodes emitted by `ReusableComposeNode` when the key changes while discarding remembered state from the previous content. Use `ReusableContentHost(active = false)` to deactivate reusable content and forget its remembered values, which also runs disposable-effect cleanup.

### Root reuse crash in pausable composition

*Source: `jetpack-compose-1.10.6-compose-runtime-releases-part-001`.*

Compose Runtime 1.10.6 fixes the pausable composition crash reported as `Cannot disable reuse from root if it was caused by other groups`. [Reuse fix](https://android-review.googlesource.com/#/q/I474b541e9da5a7e9c182f0c0c1bae0e4f0f42c47)

### Runtime API removals and renames

*Source: `1.11.0`.*

Update custom `RetainedValuesStore` implementations and callers from `getExitedValueOrDefault` to `consumeExitedValueOrDefault`. Migrate callers of the removed experimental concurrent recomposition API to regular recomposition.

### Saving nullable mutable state (1.13.0-alpha02)

*Source: `compose-runtime-releases-part-001`.*

`rememberSerializable` adds overloads for `MutableState<T?>`, so a serializable state value can start at or transition to `null`.

### State changes while a composition is paused (1.9.0)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

When a paused composition resumes while reusing content, Runtime now recomposes scopes whose state reads were invalidated during the pause. [Pausable state reuse fix](https://android-review.googlesource.com/#/q/I441d17b0bcca7b7073347a9b7cea89333cff2c93)

### Subcomposition invalidation timing (1.7.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Changes to composable lambdas invalidate their subcompositions in the same frame. [Invalidation timing](https://android-review.googlesource.com/#/q/I56bfb6fa98f05744587461158f933877aa8f64d4)

### System dark theme (0.1.0-dev16)

*Source: `compose-foundation-releases-part-003`.*

`isSystemInDarkTheme()` follows the system dark theme setting. On versions before Android 10 it now ignores battery saver, so toggling battery saver alone leaves the theme result unchanged.

### Virtual-node updates in pausable composition (1.9.0)

*Source: `jetpack-compose-1.8.0-compose-runtime-releases-part-001`.*

`OffsetApplier` now implements the `apply()` operation used by pausable composition. Applying paused work can update virtual nodes that previously caused an exception. [Offset applier fix](https://android-review.googlesource.com/#/q/Idbf314adbd64254dd4a4eb4e3a897930ece407c7)

### Wasm identity hash codes

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

Compose Runtime on Wasm now computes identity hash codes. Earlier builds returned `0` for every object. [Identity hash fix](https://android-review.googlesource.com/#/q/I9d70c347a3324037b036c0b7b87279700c3fa679)

### Window-scoped recomposition (1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

`AbstractComposeView` gets a window-scoped recomposer tied to the window's `ViewTreeLifecycleOwner`; recomposition and `withFrameNanos` animation ticks pause while the host lifecycle is stopped. Replace process-level observation through `Recomposer.current()` with `Recomposer.runningRecomposers`, a `StateFlow` of read-only `RecomposerInfo` values.

## Dependencies, compiler, and build requirements

### Alpha and beta BOM artifacts

*Source: `bom-versioning`.*

For prerelease testing, `androidx.compose:compose-bom-alpha` selects the newest alpha, beta, release candidate, or stable version of each Compose library. `androidx.compose:compose-bom-beta` selects from beta, release candidate, and stable versions, so either BOM can select a stable version when it is the newest eligible release.

```kotlin
dependencies {
    implementation(platform("androidx.compose:compose-bom-beta:2026.06.00"))
    implementation("androidx.compose.ui:ui")
}
```

### Android and Kotlin requirements

*Source: `1.10.0`.*

Compose 1.10 raises the Android minimum SDK from 21 to 23. Use Kotlin Gradle plugin 2.0.0 or later to consume artifacts built with Kotlin 2.0.

### Android build requirements (1.5.0-alpha23 to alpha24)

*Source: `compose-material3-releases-part-001`.*

Material 3 alpha23 dropped its direct `compileSdk 37` requirement. Alpha24 moved its Compose dependencies to 1.12.0-beta01, so check the build requirements of the resolved Compose versions too.

### Applier target annotations (1.2.0)

*Source: `compose-runtime-releases-part-002`.*

For a custom applier, define an annotation marked with `@ComposableTargetMarker` and apply it to the composables that call `ComposeNode` or `ReusableComposeNode` and to their composable lambda parameter types. A file-level target such as `@file:androidx.compose.ui.UiComposable` supplies the default applier for composables in the file, and a declaration can explicitly name a different target.

### Benchmark minimum SDK (1.13.0-alpha01 release notes)

*Source: `jetpack-compose-1.8.3-compose-ui-releases-part-001`.*

`androidx.benchmark` now requires Android API 24 or higher. Run benchmarks using the updated library on API 24+ devices or emulators. [Benchmark minimum SDK change](https://android-review.googlesource.com/#/q/Ic2a8500af8a2bf092fcc1b27d9a599aa5f3b81d7)

### Binary compatibility (1.0.0-alpha12 and beta01)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Recompile libraries when upgrading across these releases. Alpha12 changes compiler-facing types, and beta01 moves top-level declarations between JVM file classes while preserving their Kotlin call syntax. [Alpha12 compiler change](https://android-review.googlesource.com/#/q/I3b9229969aa70138bc57f5e8498602f5b2dba1e6) · [Beta01 API moves](https://android-review.googlesource.com/#/q/I99b7de8ea0fb5d73a0ee4667a65e35d976383831)

### Compiler compatibility with Runtime 1.0 (1.1.0-alpha03)

*Source: `compose-runtime-releases-part-002`.*

The Compose compiler from this release can compile against Compose Runtime 1.0, allowing a compiler upgrade while keeping the existing runtime.

### Compiler plugin classpath without a version catalog

*Source: `compose-compiler-setup`.*

If the root build script supplies the Compose Compiler Gradle plugin through `buildscript`, add its plugin marker artifact to the classpath. Use the same version as the project's Kotlin plugin.

```kotlin
// Root build.gradle.kts
buildscript {
    dependencies {
        classpath("org.jetbrains.kotlin.plugin.compose:org.jetbrains.kotlin.plugin.compose.gradle.plugin:2.3.21")
    }
}
```

### Composable binary compatibility (1.0.0-alpha02)

*Source: `compose-ui-releases-part-004`.*

Recompile Compose libraries with the alpha02 compiler plugin before using them with this release. The composable calling convention changed, so existing library binaries are incompatible.

### Composable contract annotations (1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

Replace `@ComposableContract(restartable = false)` with `@NonRestartableComposable`, `readonly = true` with `@ReadOnlyComposable`, and `preventCapture = true` with `@DisallowComposableCalls`. Remove `@ComposableContract(tracked = true)`.

### Compose 1.12 Android build requirements

*Source: `compiler-toolchain`, `compose-animation-releases-part-001`.*

Starting with Compose 1.12.0, Android projects must use `compileSdk = 37`. Compose 1.12 requires Android Gradle Plugin 9.2.0 or later.

### Compose lint requirements

*Source: `1.9.0`.*

Compose lint checks require AGP 8.8.2 or newer on the command line and Android Studio Ladybug or newer in the IDE. With older AGP, set `android.experimental.lint.version=8.8.2` in `gradle.properties` to upgrade lint independently.

### ConstraintLayout dependency (0.1.0-dev16 to 1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

Migrate `ConstraintSet2` to `ConstraintSet` after removal of the old DSL in dev16. In alpha12, move from `androidx.compose.foundation.layout.ConstraintLayout` to `androidx.constraintlayout.compose.ConstraintLayout` and add `implementation("androidx.constraintlayout:constraintlayout-compose:1.0.0-alpha01")`.

### Desktop artifact removal (1.7.1)

*Source: `compose-foundation-releases-part-001`, `jetpack-compose-1.7.8-compose-animation-releases-part-001`, `jetpack-compose-1.7.8-compose-runtime-releases-part-001`, `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

Foundation and Compose Animation remove their `-desktop` artifacts in 1.7.1. Remove direct dependencies on Compose UI artifacts and `androidx.compose.runtime` artifacts ending in `-desktop` when upgrading to 1.7.1. The added `-jvmStubs` and `-linuxx64Stubs` artifacts are placeholders.

[Artifact changes](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.7.1) [Runtime 1.7.1](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.7.1) [Compose UI 1.7.1 release notes](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.7.1)

### Frame clock dependencies (1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

Replace the deprecated `runtime-dispatch` dependency with Compose Runtime for `MonotonicFrameClock` and Compose UI for `AndroidUiDispatcher`.

### JSpecify nullness

*Source: `1.8.0`.*

Compose UI uses JSpecify type-use annotations. Enable strict Kotlin checking with `-Xjspecify-annotations=strict`, which is the default from Kotlin 2.1.

### Library resource visibility (1.0.0-alpha11)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Resources in a Compose library without explicit public resource declarations now default to private. Use resources the library explicitly exposes when updating XML or code references. [Resource visibility change](https://android-review.googlesource.com/#/q/Ia1dcca1ad5c65c1ab90b97c22589e7392161fd62)

### Lifecycle dependency in runtime-saveable (1.9.0-alpha03)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

`androidx.compose.runtime:runtime-saveable` now transitively depends on `androidx.lifecycle:lifecycle-runtime-compose`. [Dependency change](https://android-review.googlesource.com/#/q/I53228e5401011b619ac4cab06b2fa9cbadda6d09)

### Lint and unary updates in produceState

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

Lint now recognizes unary updates such as `value++` as writes to `value` inside `produceState`. [Lint fix](https://android-review.googlesource.com/#/q/I1c7c9aaf2aac3371cfb58868cdddfc83d22f3806)

### Lint checks for remembered state and requesters (1.9.0)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

Foundation lint checks now flag creating `TextFieldState`, `FocusRequester`, and `BringIntoViewRequester` in composition without remembering them. Use `rememberTextFieldState()` for the field and `remember { FocusRequester() }` or `remember { BringIntoViewRequester() }` for the requesters. [Text field state](https://android-review.googlesource.com/#/q/I53d749ff2b2cad5e02c8f87940a36656d6437467) · [Focus requester](https://android-review.googlesource.com/#/q/I6bf911348f006b4f04fe2c5633aba0a060ec4fd1) · [Bring-into-view requester](https://android-review.googlesource.com/#/q/Ibfba6998dc6916bf409d8f4d6b142d715f89c29f)

### Material Icons dependency

*Source: `material3-1.4.0`.*

Declare `material-icons-core` explicitly if your build previously received it through Material 3. To use Material Symbols, import the icons you need as vector drawable XML resources.

### Multiplatform runtime artifact

*Source: `1.9.0`.*

The AndroidX Maven repository publishes `androidx.compose.runtime:runtime` for desktop, iOS, and additional native targets.

### Parsing compiler source information (1.9.0-beta01)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

Compose tooling can use the Runtime parser to decode source information emitted by the Compose compiler. [Source information parser](https://android-review.googlesource.com/#/q/Iceaf954bf1d09a8ada7b908ceb2909c7f4652819)

### Primitive state lint inspection (1.5.0)

*Source: `compose-runtime-releases-part-001`.*

Set `warning "AutoboxingStateCreation"` in the module's `android { lint { … } }` block in Groovy to surface suggestions to use primitive state factories. The inspection defaults to informational.

### Runtime Android SDK requirement (1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Compose Runtime drops its `compileSdk = 37` requirement in this release. Check the build requirements of the other resolved Compose artifacts separately.

### Runtime Tracing dependency floor (Runtime Tracing 1.0.0-alpha05)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

`runtime-tracing` pins its dependencies on Compose Runtime and Tracing Perfetto to the lowest supported stable versions. This fixes an implicit Runtime upgrade when adding tracing to an app. [Runtime Tracing 1.0.0-alpha05](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.0.0-alpha05)

### Runtime annotations

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004` (2020-07-22).*

Replace `@Untracked` with `@ComposableContract(tracked = false)` and migrate `@Pivotal` to `key`. Use the vararg `key` overload.

### Saveable state artifact (1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

Replace `androidx.compose.runtime:runtime-saved-instance-state` with `androidx.compose.runtime:runtime-saveable`. Switch `rememberSavedInstanceState()` to `rememberSaveable()` and import the saver APIs from `androidx.compose.runtime.saveable`.

### Standalone runtime annotations

*Source: `1.9.0`.*

Depend on `androidx.compose.runtime:runtime-annotation:1.9.0` to use `@Stable`, `@Immutable`, and `@StableMarker` in modules that lack a runtime dependency. Use `@FrequentlyChangingValue` to flag direct reads of frequently changing values in composition, and `@RememberInComposition` to flag calls whose results should be remembered.

### Text modules and locale imports

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004` (2020-07-22).*

Change the dependencies `ui-text` and `ui-android-text` to `ui-text-core` and `ui-text-android`, respectively. Import `Locale` and `LocaleList` from `androidx.ui.intl`.

## Diagnostics, inspection, and tracing

### Benchmark measurement pauses (1.9.0-alpha01 notes)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

Replace `runWithTimingDisabled { resetInput() }` with `runWithMeasurementDisabled { resetInput() }` in benchmark measurement blocks. The block pauses all collected metrics, including timing. [Benchmark API rename](https://android-review.googlesource.com/#/q/I9e23b0dfcff18f162ca0d2517734f3038870b59c)

### Composition inspection in tooling (1.0.0-alpha09 to beta01)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

Migrate tooling that reads `SlotTable`, `SlotReader`, or `SlotWriter` to `CompositionData` and `CompositionGroup`. In beta01, import both from `androidx.compose.runtime.tooling`. [Tooling API replacement](https://android-review.googlesource.com/#/q/I31a9ca6a7e5bbf162c984394dffd7a25b059315a) · [Package move](https://android-review.googlesource.com/#/q/I99b7de8ea0fb5d73a0ee4667a65e35d976383831)

### Composition key hashes (1.9.0)

*Source: `compose-runtime-releases-part-001`.*

Replace deprecated `currentCompositeKeyHash` with `currentCompositeKeyHashCode`. The wider hash reduces collisions between unrelated groups.

### Composition tracing at cold start (Runtime Tracing 1.0.0-alpha04)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Add `androidx.compose.runtime:runtime-tracing` for detailed composable events in a compatible trace tool. Starting in `1.0.0-alpha04`, AndroidX Benchmark and Android Studio Hedgehog Beta 2 can capture these events from app startup with compatible Tracing Perfetto dependencies. [Runtime Tracing release notes](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.0.0-alpha04)

```kotlin
implementation("androidx.compose.runtime:runtime-tracing:1.0.0-beta01")
```

### Composition tree tooling (1.0.0-alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Add the `androidx.compose.ui:ui-tooling-data` dependency for custom tooling that calls `CompositionData.asTree()`. That API and its related helpers are experimental in their new module. [Tooling module move](https://android-review.googlesource.com/#/q/Ic95b89456b04b25ef41b8157a72511d10aca09cc)

### Diagnostic Compose stack traces

*Source: `1.9.0`.*

`setDiagnosticStackTraceEnabled` now requires experimental opt-in. Compose stack traces are also supported for work launched by `LaunchedEffect` and `rememberCoroutineScope`.

### Diagnostic stack traces in nested subcompositions (1.10.0-alpha01)

*Source: `jetpack-compose-1.9.0-compose-runtime-releases-part-001`.*

Compose diagnostic stack traces now include frames that could be omitted when an error occurs inside multiple nested subcompositions. [Nested stack trace fix](https://android-review.googlesource.com/#/q/I98c6ffd441e8ac999a11c9bcfd902411ba37055f)

### Diagnostic stack traces with the experimental slot table (1.12.0-alpha03)

*Source: `jetpack-compose-1.9.4-compose-runtime-releases-part-001`.*

Runtime 1.12.0-alpha03 fixes cases where the experimental slot table produced empty or incomplete diagnostic Compose stack traces. [Diagnostic trace fix](https://android-review.googlesource.com/#/q/I3918cccbbcd4c9539582cdbcaea659a19fb84e22)

### Effect work in runtime traces (1.12.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Verbose Compose Runtime traces now include work performed by `DisposableEffect` and `SideEffect`. [Effect tracing](https://android-review.googlesource.com/#/q/Ie451f3df34dc893a480cc0e37163c3963e8c528f)

### Function-level key metadata (1.9.0-alpha01)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

`FunctionKeyMeta` now allows `AnnotationTarget.FUNCTION`, so tooling that reads this metadata can encounter it on function declarations. [Annotation target change](https://android-review.googlesource.com/#/q/I080216a2fde1be6d5f189608645e061a96fb83e6)

### Group-key stack traces

*Source: `1.10.0`.*

Enable `ComposeStackTraceMode.GroupKeys` to get Compose stack traces in minified builds. The Compose compiler Gradle plugin generates the corresponding ProGuard mapping starting with Kotlin 2.3.0.

### JVM names for hot-reload methods (1.9.0-beta02)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

Runtime removes Kotlin name mangling from its hot-reload methods. Update reflective tooling that looks up those methods by their previous JVM names. [Hot-reload method change](https://android-review.googlesource.com/#/q/Ic56a3142f763b01a14b29e1cc20937622efd21eb)

### Layout inspection with the experimental slot table (1.11.0-alpha05)

*Source: `jetpack-compose-1.9.4-compose-runtime-releases-part-001`.*

With the experimental slot table enabled, tooling can display composables that were previously omitted and associate affected subcompositions with their correct parents. [Composition hierarchy fix](https://android-review.googlesource.com/#/q/I7178e2d75c6a4a1767980781aa4028d495637a3d)

### Live Edit after a subcomposition error (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.1-compose-runtime-releases-part-001`.*

A parent composition continues observing state changes when a subcomposition fails during Live Edit, including when the failing subcomposition is removed. [State observation fix](https://android-review.googlesource.com/#/q/I63fb5e04a2d34eab3b79c2fefa97118ff204da25) · [Subcomposition removal fix](https://android-review.googlesource.com/#/q/I3717cdfbd23927aa66a023c5dc9e30133e0f8153)

### Node-based diagnostic stack traces (1.9.0)

*Source: `jetpack-compose-1.9.0-compose-runtime-releases-part-001`.*

Compose Runtime exposes a composition local for attaching a diagnostic Compose stack trace based on a node's location in the composition. [Node stack trace API](https://android-review.googlesource.com/#/q/Ie0bdaffb43a46328057c31e7fc9db51a80789b5e)

### Perfetto trace API rename (Runtime Tracing 1.0.0-alpha04)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

Replace imports of `androidx.tracing.perfetto.Trace` with `androidx.tracing.perfetto.PerfettoSdkTrace` in direct Perfetto SDK integrations. [Perfetto SDK rename](https://android-review.googlesource.com/#/q/I44af824893288c17c792369058132cca3ac61f1b)

### Recomposer errors in tooling (1.11.0)

*Source: `compose-runtime-releases-part-001`.*

Use the experimental `RecomposerInfo.errorState` API to inspect errors captured by a recomposer.

### Recomposition invalidation tracing (1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Use `RecompositionTracer` to record the flow of invalidations that trigger recomposition.

### Release-build diagnostics

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

`DiagnosticComposeException` now includes a stack trace in release builds. [Release stack trace change](https://android-review.googlesource.com/#/q/Ib76cba026417427c9bb7eac21b3b3e3a942ae956)

### Scope identity for tooling

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

Tooling that tracks individual recomposition scopes can check whether a scope implements `IdentifiableRecomposeScope`. [Scope identity API](https://android-review.googlesource.com/#/q/Idd5e0a03388fbc5776b28548b4a3f47206d899b8)

### Stack traces without source information

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

In Compose Runtime 1.11.0, explicitly select `ComposeStackTraceMode.GroupKeys` to get group-key stack traces when runtime source information is unavailable. [Stack trace change](https://android-review.googlesource.com/#/q/If371286516f3e0cffecca02926084ea63d2793e5)

### Tooling feature flags

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

`ComposeToolingFlags` provides permanent controls for tooling features that carry a runtime performance cost. [Tooling flags API](https://android-review.googlesource.com/#/q/I878638c78c6989b55a69b92e4e715dbf108f1d03)

## Retention and saved state

### Changes to rememberSaveable inputs (1.0.0-beta04)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

When a `rememberSaveable` input changes during recomposition, the initializer supplies a fresh value. Beta04 fixes a case where the old value was restored instead. [Saveable state fix](https://android-review.googlesource.com/#/q/I1b1108e2d8f141887a46e781d4fe04a0d84cd09c)

### Custom retention stores

*Source: `1.10.0`.*

Install a store with `LocalRetainedValuesStoreProvider`, which manages retention as the content enters and leaves composition. Use `RetainedValuesStoreRegistry.ProvideChildRetainedValuesStore` when a host needs to manage separate stores for its children.

```kotlin
val store = retainManagedRetainedValuesStore()
if (active) {
    LocalRetainedValuesStoreProvider(store) { content() }
}
```

### Exited-value fallback rename (1.10.0-beta01)

*Source: `jetpack-compose-1.9.4-compose-runtime-releases-part-001`.*

When updating custom retention code to 1.10.0-beta01, replace `RetainedValuesStore.getExitedValueOrDefault` with `RetainedValuesStore.getExitedValueOrElse`. [Fallback API rename](https://android-review.googlesource.com/#/q/If9653ebe8d634c1cfb6e255cc7f82bb295965cf9)

### Failed restoration with a state saver (1.6.0-alpha02)

*Source: `jetpack-compose-1.9.1-compose-runtime-releases-part-001`.*

With `rememberSaveable(stateSaver = …)`, a `null` result from the saver's `restore` call for a saved value now causes `rememberSaveable` to rerun its initializer. [State restoration fix](https://android-review.googlesource.com/#/q/Ie51f499a7e2996cf509dbb340131f6b5a40fcf9c)

### FunctionKeyMeta retention

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

`FunctionKeyMeta` now uses `AnnotationRetention.BINARY`. Tooling that consumes this metadata can read it from compiled class files. [Retention change](https://android-review.googlesource.com/#/q/I53495e8be92aa7ff3da40474ff21342f05820d7a)

### Multiplatform saveable-state lifecycle checks (1.9.0-beta01)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

On Compose Multiplatform, Runtime's saveable-state integration uses `LifecycleRegistry` in unsafe mode, which disables its main-thread checks. [Lifecycle registry change](https://android-review.googlesource.com/#/q/Icee87874a5b186f5947d9fe97dd2ff67061359b3)

### Observable saved-state keys (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Read `holder.keys` on a `SaveableStateHolder` to observe which keys it holds, and call `holder.removeState(key)` to remove an entry. A navigation host can use this to prune state for removed destinations.

### Renamed retention scopes (1.10.0-beta01)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

Migrate early retention API calls from `RetainScope` to `RetainedValuesStore` and from `RetainScopeHolder` to `RetainedValuesStoreRegistry`. Replace `RetainScopeHolder.RetainScopeProvider` with `RetainedValuesStoreRegistry.ProvideChildRetainedValuesStore`. [Retention API rename](https://android-review.googlesource.com/#/q/Idf23a7b7c1ede2e4f980b97b391364891f6261e4)

### Repeated saved-state keys (0.1.0-dev17)

*Source: `compose-ui-releases-part-004`.*

`savedInstanceState()` allows multiple registrations under the same key, including calls inside a loop. Update custom `UiSavedStateRegistry` implementations to support repeated keys.

### Retained values

*Source: `1.10.0`.*

Use `retain { … }` for in-memory objects that should survive a configuration change on Android. The store retains both the value and its keys, so keep short-lived references such as an Activity out of the keys and mark types that should never be retained with `@DoNotRetain`.

### Retention effects

*Source: `1.10.0`.*

Use `RetainedEffect` when cleanup should follow the lifetime of the retained value, even if its composable leaves composition. Implement `RetainObserver.onUnused()` to clean up an object created during a composition that never retained it.

### Retention for collapsing content (1.10.0-alpha04)

*Source: `jetpack-compose-1.9.4-compose-runtime-releases-part-001`.*

Use `RetainedContentHost` with `retainControlledRetainScope` to keep retained values for content that can temporarily leave composition, such as a collapsing pane. These preview APIs manage the pane's retention scope as it disappears and returns. [Retention host APIs](https://android-review.googlesource.com/#/q/If81f63ae07c9080dc05bd3c5c5b99372a34b0766)

### Retention preview migration

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

Replace `ControlledRetainedValuesStore` with `ManagedRetainedValuesStore`, `RetainedValuesStoreProvider` with `RetainedValuesStoreRegistry`, and `isKeepingExitedValues` with `isRetainingExitedValues`. Custom stores now implement the `RetainedValuesStore` interface, and callers should remove manual calls to `startRetainingExitedValues()` and `stopRetainingExitedValues()`. [Store API changes](https://android-review.googlesource.com/#/q/If3c2f6af591234cc185e38263fa5671c72ff5813) · [Property rename](https://android-review.googlesource.com/#/q/I660bfbab80322e06092195fbc5e02fec10b19fdb)

### Saveable snapshot collections

*Source: `1.9.0`.*

On Android, `SnapshotStateList` and `SnapshotStateSet` are parcelable. They can now be saved directly with `rememberSaveable`.

### Saveable state holder migration (1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

Import `SaveableStateHolder` from `androidx.compose.runtime.saveable` in place of `RestorableStateHolder`, and call `SaveableStateProvider` in place of `RestorableStateProvider` (formerly `withRestorableState`). Drop the holder's generic key type and experimental opt-in. The provider takes its key as `Any`.

### Saveable state scoping

*Source: `1.9.0`.*

Remove the deprecated custom `key` argument from `rememberSaveable` to use positional scoping and avoid accidental reuse or loss of state, especially in nested lazy layouts.

### Saved-state registry owner

*Source: `1.9.0`.*

`SaveableStateHolder.SaveableStateProvider` supplies a `LocalSavedStateRegistryOwner` to its content. Import `androidx.savedstate.compose.LocalSavedStateRegistryOwner`, as its Compose UI counterpart is deprecated.

### Serializable saved state

*Source: `1.9.0`.*

For an `@Serializable` class `Draft`, use `val draft = rememberSerializable { Draft() }` in a composable. Use the overload that takes a `KSerializer` to select a serializer explicitly.

### Unregistering saved-state providers (1.0.0-alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Keep the `SaveableStateRegistry.Entry` returned by `registry.registerProvider("status") { "ready" }` and call `entry.unregister()` when removing the provider. The registry's `unregisterProvider` method was removed. [Registry entry lifecycle](https://android-review.googlesource.com/#/q/Ic42741cecc67ce93cc097f01f7196110e2fff09d)

## Snapshot state and observation

### Computed state in Runtime 1.13.0

*Source: `2026-11-jetpack-compose-release-notes`.*

Use `computedStateOf` for a cheap calculation over other state. Observers invalidate when the calculated result changes, and each `value` read runs the calculation again, so use `derivedStateOf` when repeated reads benefit from caching or the result needs stable identity.

```kotlin
val listState = rememberLazyListState()
val showScrollToTop by remember(listState) {
    computedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

### Concurrent snapshotFlow collection

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

Compose Runtime 1.11.0 fixes a deadlock that could occur when two `snapshotFlow` instances ran concurrently on separate threads. [Deadlock fix](https://android-review.googlesource.com/#/q/Ib43399d4417111af8385f3865ff2e6606f9acfdd)

### Default mutation policy (0.1.0-dev16)

*Source: `compose-runtime-releases-part-002`.*

`mutableStateOf()`, `ambientOf()`, and `savedInstanceStateOf()` switch to `structuralEqualityPolicy()`, so equal values are treated as the same update. Pass `policy = referentialEqualityPolicy()` to preserve identity-based change detection.

### Initial records for custom snapshot state (1.7.0)

*Source: `jetpack-compose-1.11.4-compose-runtime-releases-part-001`.*

When implementing a custom snapshot state object, use `Snapshot.isInSnapshot` to detect creation inside a snapshot and `Snapshot.PreexistingSnapshotId` for the initial record that other snapshots can read before the creating snapshot is applied. [Snapshot state change](https://android-review.googlesource.com/#/q/I84a17f3cb84c7335a93b759b9eff908c487e83a8)

### Mutation policies for produced state (1.13.0-alpha01)

*Source: `compose-runtime-releases-part-001`.*

Pass a `SnapshotMutationPolicy` to `produceState()` or `Flow.collectAsState()` to control which updates count as changes and how concurrent snapshot writes merge.

### Nested derived state in snapshotFlow (1.7.0-alpha07)

*Source: `jetpack-compose-1.8.2-compose-runtime-releases-part-001`.*

`snapshotFlow` observes state reads across nested snapshots correctly, so changes to a dependency of nested `derivedStateOf` values can trigger an emission. [Snapshot read observation fix](https://android-review.googlesource.com/#/q/Idf1380c80ff9d651a930391c833ef3e403765afa)

### Nested derived state invalidation

*Source: `jetpack-compose-1.11.0-compose-runtime-releases-part-001`.*

A `derivedStateOf` that reads another `derivedStateOf` now invalidates when a dependency of the inner state changes. Earlier builds could leave the outer value stale. [Invalidation fix](https://android-review.googlesource.com/#/q/Ia7981a9d88d0f27c1420946b12bf435fb62308e2)

### Pending snapshot apply notifications (1.5.0)

*Source: `jetpack-compose-1.11.4-compose-runtime-releases-part-001`.*

Read `Snapshot.isApplyObserverNotificationPending` to check whether apply observer notifications are pending. [Snapshot API](https://android-review.googlesource.com/#/q/I672a5c268230bfa1603341dd3327733faca5ca2a)

### Random access for snapshot state lists (1.6.0-alpha07)

*Source: `jetpack-compose-1.8.3-compose-runtime-releases-part-001`.*

`SnapshotStateList` now implements `RandomAccess`, so list utilities that check this interface can use their indexed path with lists created by `mutableStateListOf()`. [Random access API change](https://android-review.googlesource.com/#/q/I5210ca5c0f490619381ecf93ac0b1ccb03071e36)

### Saving all elements of a snapshot state set (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.2-compose-runtime-releases-part-001`.*

On Android, `SnapshotStateSet.writeToParcel()` now writes every element. Previous builds could save only the first element, leaving a restored set incomplete. [Parcel fix](https://android-review.googlesource.com/#/q/I64f4c91903ddb920bb624149bf6fa0b9f12383da)

### Shared snapshotFlow observation

*Source: `1.11.0`.*

The experimental `snapshotFlow(manager = …)` overload lets multiple flows share a `SnapshotFlowManager` and register fewer snapshot apply observers.

### Snapshot apply notification timing (1.4.0)

*Source: `compose-runtime-releases-part-002`.*

During a recomposer frame, snapshot apply notifications are sent after the recomposer finishes applying changes. Code observing those notifications can see the changes already applied to the composition.

### Snapshot apply notifications

*Source: `1.11.0`.*

`Snapshot.sendApplyNotifications()` now waits for the required apply notifications to be sent before returning.

### Snapshot context in coroutines (1.2.0)

*Source: `compose-runtime-releases-part-002`.*

Use `withContext(snapshot.asContextElement()) { … }` when suspending work should run in a particular snapshot. For manual entry, save the value returned by `snapshot.unsafeEnter()` and pass it to `snapshot.unsafeLeave(previous)` in `finally`.

### Snapshot identifiers

*Source: `1.8.0`.*

Replace `Snapshot.id` with `Snapshot.snapshotId`. Its `SnapshotId` type is platform-specific and uses a `Long` on JVM. Convert it with `toLong()` or `toInt()` if you need arithmetic.

### Snapshot merge inputs

*Source: `jetpack-compose-1.10.0-compose-runtime-releases-part-001`.*

With more than two pending mutable snapshots, a custom `SnapshotMutationPolicy.merge` now receives the correct `previous` value. It could previously receive a later state value in that case. [Snapshot merge change](https://android-review.googlesource.com/#/q/I527b56bcfc9f423e5f862f460e78260a9da47844)

### Snapshot observer hooks

*Source: `1.8.0`.*

Rename `SnapshotObserver` overrides from `onCreating` to `onPreCreate` and from `onDisposing` to `onPreDispose`.

### Snapshot state list iterator removal (1.9.0)

*Source: `jetpack-compose-1.7.8-compose-runtime-releases-part-001`.*

After `previous()` on a `SnapshotStateList` list iterator, `remove()` now removes the element that `previous()` returned, matching `ArrayList`. [Iterator removal fix](https://android-review.googlesource.com/#/q/I05ab7c8d15a88652badb021fc65c4fb103556788)

### Visibility of newly created snapshot state (1.7.0)

*Source: `compose-runtime-releases-part-001`.*

Other snapshots, including the global snapshot, can immediately read a newly created object's initial state. For `mutableStateOf` this is the supplied value, and for snapshot lists and maps it is empty. Writes in the creating snapshot become visible when that snapshot is applied.
