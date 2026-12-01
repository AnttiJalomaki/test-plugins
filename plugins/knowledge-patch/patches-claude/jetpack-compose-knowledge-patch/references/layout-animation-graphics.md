# Layout, Animation, and Graphics

Use the version labels in headings and prose to scope each migration. Source identifiers are attributions.

## Animations, lookahead, and shared transitions

### Animated vector repeat behavior

*Source: `compose-animation-releases-part-001`.*

`AnimatedImageVector` honors `repeatCount` and `repeatMode` from the animator resource as of Compose 1.2. The animated-vector APIs in `androidx.compose.animation:animation-graphics` are stable in Compose 1.8.

### Animated vector resources (1.0.0-beta01 and rc01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

In beta01, load an `<animated-vector>` resource as an `AnimatedImageVector` with `animatedVectorResource` and render it with `painterFor`. RC01 temporarily removes `AnimatedImageVector` during the module reorganization, so callers of the beta API need to account for its absence when upgrading to that release. [Beta API](https://android-review.googlesource.com/#/q/I8ea919f97faf6a45183065e2948a169063f17c8a) · [RC removal](https://android-review.googlesource.com/#/q/I419062b1b225003ee594f4d8522b11bb024144d6)

### AnimatedContent helper receivers (1.5.0)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

When migrating an older `AnimatedContentScope` extension used in `transitionSpec`, change its receiver to `AnimatedContentTransitionScope<S>`. `AnimatedContentScope` is the receiver for the content lambda. [Transition scope rename](https://android-review.googlesource.com/#/q/Iaf54e341fb897868b6bfa90d4ef81faa75b17ed5) · [Content lambda receiver](https://android-review.googlesource.com/#/q/Ic39aee09d77a905e538a101264dc352e1fecbfc0)

### AnimatedContent size continuity (1.8.0)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

`AnimatedContent` starts a size animation from its current displayed size and refreshes the target size when its transition is recreated. [Current size tracking](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.8.0-alpha03) · [Target size refresh](https://issuetracker.google.com/372512085)

### Animating targets supplied after initialization

*Source: `compose-animation-releases-part-001`.*

Use `DeferredTargetAnimation` for a size or position target that first becomes known during layout. It is stable in Compose 1.12, which removes `ExperimentalAnimatableApi`. Compose 1.13.0-alpha01 also exposes its current animated value for direct reads.

### Animation play time (1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

Replace `Uptime` with `Long` for animation time and supply elapsed play time in nanoseconds when sampling an animation. Tween and keyframe configuration still uses millisecond durations and delays.

### Animation spec behavior (1.11.0)

*Source: `1.11.0`.*

`InfiniteRepeatableSpec` now rejects zero-duration cycles. A custom `AnimationSpec` passed to `animateFloatAsState` can now control its own visibility threshold.

### Animation specs in the legacy transition DSL (0.1.0-dev15)

*Source: `compose-animation-releases-part-002`.*

Replace `AnimationBuilder` with `AnimationSpec` in top-level calls and pass parameters directly to `tween` and `spring` in the transition DSL. Tween and keyframe durations and delays take `Int` values.

```kotlin
val spec = tween<Float>(250, 50)
```

### Bounds transform interface

*Source: `jetpack-compose-1.10.0-compose-animation-releases-part-001`.*

Compose 1.10 aligns `BoundsTransform` with `SizeTransform`. To customize the spec for `sharedBounds`, pass a `BoundsTransform` lambda that receives the initial and target rectangles and returns a finite animation spec. [Interface change](https://android-review.googlesource.com/#/q/Ia46f29ba82f8f8c32610792d7f8a4be4f29f754d)

```kotlin
val boundsTransform = BoundsTransform { _, _ ->
    tween<Rect>(durationMillis = 300)
}
```

### Captured exit animations (1.13.0-alpha01)

*Source: `compose-animation-releases-part-001`.*

Use `CapturedAnimatedVisibility` when child composition should be disposed immediately on exit. The exit animation plays back the last rendered frame from a `GraphicsLayer`.

### Child transition completion (1.7.0-beta06)

*Source: `jetpack-compose-1.8.2-compose-animation-releases-part-001`.*

Compose Animation 1.7.0-beta06 fixes cases where a child `Transition` remained unfinished after its parent completed. [Completion fix](https://android.googlesource.com/platform/frameworks/support/+/dc42216d1b941eadc40e3851da60564a3d6882a4)

### Child transition interruptions

*Source: `jetpack-compose-1.9.0-compose-animation-releases-part-001`.*

Compose Animation 1.9.0 fixes interruption handling for child transitions created with `createChildTransition`. Compose Animation 1.8.0-rc01 fixes an earlier case where a child transition was incorrectly marked as interrupted. [Interruption handling](https://android-review.googlesource.com/#/q/8aed52d) · [Incorrect interruption status](https://android-review.googlesource.com/#/q/3fa2ce1b70708aceeb46456ff240b7024e8cbd59)

### Combining enter and exit transitions and binary compatibility

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`; `2026-11-jetpack-compose-release-notes`.*

Replace `EnterTransition.with` calls with `togetherWith` when upgrading to Animation 1.13.0. In an `AnimatedContent` transition spec, use `transitionSpec = { fadeIn() togetherWith fadeOut() }`. In 1.13.0-alpha01, the deprecated `EnterTransition.with` is retained with `DeprecationLevel.HIDDEN` so already compiled callers can still link to it.

[Compatibility change](https://android-review.googlesource.com/#/q/I712145adfcbf90868fdffa667e5c21d29bd911e1)

### Conditional style animation endpoints (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

When a style animation enters or leaves a state where a property is set conditionally, the endpoint for the state that omits it is the property's default value. [Style animation defaults](https://android-review.googlesource.com/#/q/I8e41d5b3242b3afb7d51ed134fdf2e2331e06a21)

### Container-fit scale transitions (1.6.0-beta03)

*Source: `jetpack-compose-1.8.3-compose-animation-releases-part-001`.*

Compose Animation removed `scaleInToFitContainer` and `scaleOutToFitContainer` from `AnimatedContentTransitionScope` in 1.6.0-beta03. Update any transition specs that still call these APIs from the 1.6 alphas. [Compose Animation 1.6.0-beta03 release notes](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.6.0-beta03)

### Coroutine-based animated values (1.0.0-alpha10 to 1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

Migrate `AnimatedValue` and `AnimatedFloat` to `Animatable`, which cancels the running animation when a new one starts. In alpha12, call `snapTo` and `stop` from a coroutine because those functions are suspending.

### Crossfade keys and child transitions

*Source: `compose-animation-releases-part-001`.*

Use `Transition.Crossfade(contentKey = { it.id })` for states whose content identity is their ID. The key controls whether to crossfade and identifies the content for save and restore. `Transition.Crossfade` and `createChildTransition` graduate to stable APIs in 1.13.0-alpha01.

### Detecting lookahead in intrinsic measurement (1.6.0-alpha01)

*Source: `jetpack-compose-1.8.3-compose-animation-releases-part-001`.*

`IntrinsicMeasureScope.isLookingAhead` tells custom layouts whether an intrinsic size query is part of the lookahead pass. Read the same property in `MeasureScope` when the layout's normal measure logic also needs to distinguish the passes. [Measurement scope change](https://android-review.googlesource.com/#/q/I7a8122bf09752d7afb6ace1a0b397a2632708e95)

### Easing output beyond the endpoints (1.7.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

Overshooting and undershooting easing curves can now produce progress values outside `0f..1f`. Animations that use those curves can move past their endpoints. [Easing change](https://android-review.googlesource.com/#/q/I38747d944b9fc437c77174ccba67beaa6fc7a8fc)

### Enter and exit animation specs (1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

Use `animationSpec` for the spec parameter when migrating named arguments. Enter and exit transition factories now require a `FiniteAnimationSpec`, so an `InfiniteRepeatableSpec` cannot drive either phase.

### Enter and exit transition configuration (1.13.0-alpha01)

*Source: `compose-animation-releases-part-001`.*

`EnterExitTransitionConfig` is public in this alpha, so callers can refer to the configuration type for `EnterTransition` and `ExitTransition`.

### First render before drawing in the shared transition overlay

*Source: `jetpack-compose-1.8.0-compose-animation-releases-part-001`.*

A shared element draws in its original layout at least once before it can draw in the transition overlay. [Shared element overlay fix](https://issuetracker.google.com/371802474)

### Fractional keyframes (1.3.0)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

Use `atFraction` in `keyframes` to tie a keyframe to a fraction of `durationMillis` so it moves when the duration changes. [Fractional timing API](https://android-review.googlesource.com/#/q/I20c7687134349bcd9a07a18bd4523b24b7f121d6)

```kotlin
val spec = keyframes<Float> {
    durationMillis = 400
    0.6f atFraction 0.5f
}
```

### Holding outgoing AnimatedContent

*Source: `compose-animation-releases-part-001`.*

Use `ExitTransition.KeepUntilTransitionsFinished` in an `AnimatedContent` transition spec to keep the outgoing content until both enter and exit transitions finish. This replaces the prerelease name `ExitTransition.Hold` in Compose 1.6.

```kotlin
AnimatedContent(
    targetState = expanded,
    transitionSpec = { fadeIn() togetherWith ExitTransition.KeepUntilTransitionsFinished },
) { isExpanded ->
    Text(if (isExpanded) "Expanded" else "Collapsed")
}
```

### Inactive elements in lookahead debugging

*Source: `compose-animation-releases-part-001`.*

Compose 1.12 adds `inactiveElementColor` to `LookaheadAnimationVisualDebugging` so inactive elements can use a distinct debug color.

### Inspecting child animations in an infinite transition (1.4.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

Read `InfiniteTransition.animations` to inspect its child animation states. The list and the `InfiniteTransition.TransitionAnimationState` type are public. [Infinite transition API](https://android-review.googlesource.com/#/q/I366825fb1f87ae8b2816645e9852174cb6f31cdd)

### Interrupted AnimatedContent exits

*Source: `jetpack-compose-1.11.0-compose-animation-releases-part-001`.*

Compose Animation 1.11.0 handles interruptions to `AnimatedContent` when a child's exit animation has already finished and the parent transition is still running. [Interruption fix](https://android-review.googlesource.com/#/q/ad9b4f2)

### Intrinsic sizing in a shared transition layout

*Source: `jetpack-compose-1.8.0-compose-animation-releases-part-001`.*

When `SharedTransitionLayout` is the lookahead root, intrinsic size queries use the lookahead pass. An ancestor using `IntrinsicSize.Min` or `IntrinsicSize.Max` reads the target layout's intrinsic measurements. [Intrinsic query fix](https://android-review.googlesource.com/#/q/a07d12c83d22ec5ba6f200dc25af9c60d61339b2)

### Keyframe arcs and repeating splines

*Source: `compose-animation-releases-part-001`.*

Arc and spline keyframes are stable in Compose 1.8. Use `using` in place of `with` in the keyframe builder, and pass `periodicBias` to `keyframesWithSpline` to match the first and last velocities when the animation repeats.

```kotlin
val loop = infiniteRepeatable(
    animation = keyframesWithSpline<Offset>(periodicBias = 0.5f) {
        durationMillis = 1_000
        Offset.Zero at 0
        Offset(80f, 40f) at 500
        Offset.Zero at 1_000
    },
)
```

### Lazy item caching during lookahead (1.13.0-alpha02)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Cached items are kept around only outside the lookahead pass. Set `isKeepAroundDuringLookaheadDisabled = false` to retain them during lookahead as well. [Lookahead cache behavior](https://android-review.googlesource.com/#/q/I110e9ddcebde92b244ee11d7af426bd3c9165a31)

### Lazy item placement animations (1.13.0-alpha01 and alpha02)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Remove overrides of `isSkipItemPlacementAnimationFixEnabled` in alpha01. In alpha02, enabling `isLazyLayoutItemAnimatorVisibleBoundsFixEnabled` makes lazy lists and grids calculate their visible index bounds before placement animations run. [Removed flag](https://android-review.googlesource.com/#/q/I890f38fc47af56a25e406ce7e62b6b1f596d6395) · [Visible bounds flag](https://android-review.googlesource.com/#/q/I5615036dfe93817912cdd87822973084dff37e99)

### Legacy transition state (0.1.0-dev15 to 0.1.0-dev16)

*Source: `compose-animation-releases-part-002`.*

In dev15, read the `TransitionState` returned by `Transition` because the child lambda no longer receives it. In dev16, supply the state type explicitly when calling `transitionDefinition<T>`.

### Lookahead animation debugging (1.11.0)

*Source: `1.11.0`.*

Use `LookaheadAnimationVisualDebugging` or `CustomizedLookaheadAnimationVisualDebugging` with `LookaheadAnimationVisualDebugConfig` to inspect target bounds and motion paths for `Modifier.animateBounds` and shared elements. The visualization can also show the number of matches and whether a shared transition is active.

### Lookahead approach callback migration

*Source: `compose-animation-releases-part-001`.*

Compose 1.7 removes `intermediateLayout` in favor of `Modifier.approachLayout` and stabilizes `ApproachLayoutModifierNode`. When migrating from the former `isMeasurementApproachComplete` and `isPlacementApproachComplete` callbacks, invert their results for `isMeasurementApproachInProgress` and `isPlacementApproachInProgress`.

### Lookahead bounds animation (1.8.0)

*Source: `1.8.0`.*

Use `Modifier.animateBounds` inside a `LookaheadScope` to animate changes in size and position. Lazy grids and pagers now participate in lookahead and use its results for scrolling and item animation targets.

```kotlin
LookaheadScope {
    Box(Modifier.animateBounds(this).size(if (expanded) 96.dp else 48.dp))
}
```

### Lookahead for layouts with unconditional slots (1.5.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

A `SubcomposeLayout` that always composes the same slots can participate in lookahead by default. This includes layouts such as `Scaffold` and `BoxWithConstraints`. [Subcomposition support](https://android-review.googlesource.com/#/q/Id84c8357e63905ea09b07acee91094489eb04402)

### Lookahead scope coordinates

*Source: `compose-animation-releases-part-001`.*

In Compose 1.10, call `lookaheadScope.lookaheadScopeCoordinates(sourceCoordinates)` to obtain the scope's `LayoutCoordinates` from source coordinates. In 1.11, wait until the shared transition root has been placed before querying shared bounds.

### Manual transforms during a deferred transition

*Source: `compose-animation-releases-part-001`.*

In Compose 1.12, pass `mutableTransform` to `AnimatedVisibility` or `AnimatedContent` to manipulate the content's visual properties during the deferred phase, for example during predictive back. Set `permitTransformDuringDeferredTransition` in `SharedContentConfig` to control whether a shared element follows its parent container's transform during that phase.

### Nullable Crossfade initial state (0.1.0-dev15)

*Source: `compose-animation-releases-part-002`.*

`Crossfade` can start at `null`, so a nullable model can represent the initial empty screen and then animate to loaded content.

### Observing total transition duration (1.7.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

Use `snapshotFlow { transition.totalDurationNanos }` to observe changes to the transition's total duration. [Duration observation](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.7.0-beta05)

### Out-of-range keyframe timestamps (1.7.0)

*Source: `jetpack-compose-1.8.1-compose-animation-releases-part-001`.*

A timestamp outside the animation duration no longer causes `KeyframesSpec` to throw `IllegalStateException`. [Keyframe timestamp fix](https://android-review.googlesource.com/#/q/I341b862ed2c5acb92ec596e5d4cb0445c5663ad6)

### Path-based easing

*Source: `compose-animation-releases-part-001`.*

Compose 1.6 supports a custom easing curve through `PathEasing`. Pass it to a spec such as `tween` to map elapsed time to animation progress along a path.

```kotlin
val eased = tween<Float>(
    easing = PathEasing(Path().apply {
        moveTo(0f, 0f)
        lineTo(0.4f, 0.2f)
        cubicTo(0.6f, 0.4f, 0.8f, 1f, 1f, 1f)
    }),
)
```

### Pausable composition with lookahead animation (1.10.1 and 1.11.0-alpha03)

*Source: `jetpack-compose-1.8.2-compose-ui-releases-part-001`.*

Compose UI 1.10.1 and 1.11.0-alpha03 fix a crash when pausable composition is used with animation in `LookaheadScope`. [Pausable composition fix](https://android-review.googlesource.com/#/q/I7e64960ec594e7fbe8a8345b9061d40bf5b440ab)

### Placement animation during grid scrolling

*Source: `jetpack-compose-1.8.0-compose-animation-releases-part-001`.*

In a `LazyGrid`, `Modifier.animateBounds` accounts for the grid's motion frame of reference so scroll movement no longer triggers incorrect placement animations. [LazyGrid placement fix](https://android-review.googlesource.com/#/q/16193b6f5334f219c6dc4a8aac96fd257a91767d)

### Public shared transition defaults

*Source: `jetpack-compose-1.10.0-compose-animation-releases-part-001`.*

The defaults used by `sharedElement`, `sharedBounds`, and `renderInSharedTransitionOverlay` are now public. Custom modifiers that delegate to these APIs can reuse the library defaults. [Public defaults change](https://android-review.googlesource.com/#/q/Id23cc7f8e55f83d2128ff6e51de754e659923a15)

### Remembering deferred transitions (1.13.0-alpha01)

*Source: `compose-animation-releases-part-001`.*

For a `DeferredTransitionState`, replace `rememberTransition(state)` with `rememberDeferredTransition(state)`.

### Resetting a transition with a new state (1.9.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

Supplying a new `TransitionState` instance resets the transition. [State replacement fix](https://android-review.googlesource.com/#/q/57820ab)

### Scroll during shared transitions (1.9.0)

*Source: `1.9.0`.*

Scrolling a container now applies its delta directly to a transitioning shared element, so the element moves with the scroll during the transition.

### Sealed transitions (1.12.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

`Transition` is now a sealed class. Use `DeferredTransition` as the parameter type for helpers that specifically require a deferred transition. [Transition API change](https://android-review.googlesource.com/#/q/Iecb8fdf7370d37cc404b3fdab272e768044a5212)

### Seekable transition completion (1.12.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

`SeekableTransitionState` processes animation completion before composition. [Completion ordering](https://android-review.googlesource.com/#/q/1bf9dcf)

### Seekable transition migration (1.7.0–1.7.2)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

Replace the old fractional `snapTo` call with `seekTo`. The new `snapTo(targetState)` goes straight to the destination. Starting in 1.7.2, an idle seekable transition no longer updates its play time. [API change](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.7.0) · [Idle playback change](https://android.googlesource.com/platform/frameworks/support/+/c2e6e7e61424d6883b7fd280785521ed22f42eca)

```kotlin
suspend fun previewOpen(state: SeekableTransitionState<Boolean>) {
    state.seekTo(fraction = 0.5f, targetState = true)
}

suspend fun openImmediately(state: SeekableTransitionState<Boolean>) {
    state.snapTo(targetState = true)
}
```

### Seekable transitions and background snapshot updates

*Source: `compose-animation-releases-part-001`.*

Starting in Compose 1.11, `SeekableTransitionState` handles updates made through an off-thread `Snapshot.withMutableSnapshot` on the UI thread.

### Seekable transitions with a shorter duration (1.8.1)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

If a duration change leaves the elapsed play time past the new end, `SeekableTransitionState` finishes the animation. [Duration change handling](https://android-review.googlesource.com/#/q/fbcdf7b)

### Shared bounds and overlay migration (1.10.0)

*Source: `1.10.0`.*

Replace `ScaleToBounds` with `scaleToBounds` when specifying the resize mode. Remove the `clipInOverlayDuringTransition` argument from `renderInSharedTransitionOverlay`.

### Shared bounds resize modes (1.7.0)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

Use `sharedBounds(resizeMode = …)` when migrating from `scaleInSharedContentToBounds` or `scaleOutSharedContentToBounds`. In 1.7, `ScaleToBounds` scales the measured content, while `RemeasureToBounds` measures it against the animated bounds so content such as text can reflow during the transition. [Resize mode API](https://android-review.googlesource.com/#/q/I0d41aa7395b84f0232c1c64281e95f693526faa9)

```kotlin
@OptIn(ExperimentalSharedTransitionApi::class)
@Composable
fun SharedTransitionScope.SharedTitle(visibilityScope: AnimatedVisibilityScope) {
    BasicText(
        text = "Title",
        modifier = Modifier.sharedBounds(
            sharedContentState = rememberSharedContentState(key = "title"),
            animatedVisibilityScope = visibilityScope,
            resizeMode = SharedTransitionScope.ResizeMode.RemeasureToBounds,
        ),
    )
}
```

### Shared content detachment before first placement

*Source: `jetpack-compose-1.10.3-compose-animation-releases-part-001`.*

Upgrade to Compose Animation 1.10.3 to fix a crash when a shared content node detaches before the shared transition root is first placed. [Crash fix](https://android-review.googlesource.com/#/q/121310e)

### Shared element argument name

*Source: `compose-animation-releases-part-001`.*

In Compose 1.8, migrate named arguments on `Modifier.sharedElement` from `state` to `sharedContentState`.

### Shared element configuration (1.10.0)

*Source: `1.10.0`.*

Use `SharedContentConfig` to enable or disable a shared element dynamically, accounting for an in-progress transition or supplying fallback target bounds if the target leaves composition. The factory overload that took an enablement lambda was removed, and the transition can now start with the velocity of the gesture that triggered it.

### Shared element overlay cleanup (1.9.0)

*Source: `jetpack-compose-1.8.1-compose-animation-releases-part-001`.*

Compose removes shared elements from the overlay when the transition finishes. [Overlay cleanup fix](https://android-review.googlesource.com/#/q/35f359d)

### Shared transition activity (1.11.0)

*Source: `1.11.0`.*

`SharedTransitionScope.isTransitionActive` is true only while a matched shared element is animating. Base any separate tracking of ordinary enter and exit animations on their own state.

### Shared transition lookahead (1.10.0)

*Source: `1.10.0`.*

Shared transitions are stable. In a `SharedTransitionScope`, use `Modifier.skipToLookaheadPosition()` to place a layout at its target position during the animation. Both this modifier and `Modifier.skipToLookaheadSize()` skip by default only while a shared transition is active.

### Shared transition placeholder naming

*Source: `jetpack-compose-1.10.0-compose-animation-releases-part-001`.*

The `PlaceHolderSize` APIs were renamed in 1.10. When migrating code that sets a custom placeholder size, update references to the type and to the `placeHolderSize` named argument. [Placeholder API changes](https://android-review.googlesource.com/#/q/I037d819a9edbf03b3bf788223afd4272a783f9ae)

### Size animation alignment in RTL (1.7.5)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

`Modifier.animateContentSize` now respects right-to-left layout direction when aligning the content. With `Alignment.TopStart`, the content aligns to the right edge in RTL. [Alignment fix](https://android-review.googlesource.com/#/q/Idae6b6255bb15b0f366b2737e68131f2db733bcb)

### Size animation in reused lazy-list items (1.7.0)

*Source: `jetpack-compose-1.8.1-compose-animation-releases-part-001`.*

`Modifier.animateContentSize` resets its animation state when a lazy list reuses an item, so the reused item starts sizing from its own content. [Lazy-list reset fix](https://android-review.googlesource.com/#/q/I070512423d2c358326c50fae32ed0696d6fe9193)

### Stable deferred transitions in Animation 1.13.0

*Source: `2026-11-jetpack-compose-release-notes`.*

Remove experimental opt-ins used solely for `DeferredTransitionState`, `rememberDeferredTransition`, `DeferredAnimatedContent`, `DeferredAnimatedVisibility`, or `TransformScope`.

### Starting animations with caller-managed shared-element visibility (1.9.1)

*Source: `jetpack-compose-1.8.2-compose-animation-releases-part-001`.*

If a shared-element animation fails to start when your code manages visibility, Compose Animation 1.9.1 fixes initialization for `Modifier.sharedElementWithCallerManagedVisibility`. [Initialization fix](https://android-review.googlesource.com/#/q/fa29de5)

### State-driven transitions (1.0.0-alpha09 to 1.0.0-alpha11)

*Source: `compose-animation-releases-part-002`.*

Migrate the deprecated `TransitionDefinition`-based API to `updateTransition`, which supports adding child animations dynamically and computing their targets from state. Alpha11 supports a separate initial state and adds tooling labels for the transition and its children.

```kotlin
val state = remember { MutableTransitionState(false) }
state.targetState = expanded
val transition = updateTransition(state, label = "Expand")
val width by transition.animateDp(label = "Width") { if (it) 160.dp else 80.dp }
```

### Target sizes in lookahead (1.6.0)

*Source: `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

`Modifier.animateContentSize` and `AnimatedVisibility` report their target size during the lookahead pass. This lets a parent calculate its destination layout while the child is still animating. [Lookahead integration](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.6.0-alpha01)

### Unmatched shared content and placeholder size (1.8.0)

*Source: `jetpack-compose-1.7.8-compose-animation-releases-part-001`.*

Shared content skips its `placeHolderSize` policy when there is no matching shared element. [Placeholder sizing](https://android.googlesource.com/platform/frameworks/support/+/77c0160158470a9899b4d8050c535603ee79b581)

### Veil transitions and opt-in removal

*Source: `1.10.0`; `jetpack-compose-1.12.0-compose-animation-releases-part-001`.*

In Compose 1.10.0, use `unveilIn` and `veilOut` for the enter and exit transitions of `AnimatedVisibility` or `AnimatedContent` when a layer in front of the content should animate as it appears or disappears. In 1.13.0-alpha01, remove experimental opt-ins used solely for `unveilIn` and `veilOut`.

[Veil API stabilization](https://android-review.googlesource.com/#/q/I9e3a3441119894f6c82c1be32c43890991b42490)

### Zero-duration seekable transitions

*Source: `2026-11-jetpack-compose-release-notes`.*

Zero-duration or interrupted animations in `SeekableTransitionState` can now proceed without the `IllegalArgumentException` caused by a `NaN` fraction.

## Coordinates, rulers, and visibility observation

### Bounds of rotated or skewed layouts (1.9.0-rc01)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

`onLayoutRectChanged` now reports corrected coordinates for rotated or skewed layouts. Use those coordinates to position UI relative to the transformed layout. [Transformed layout coordinates](https://android-review.googlesource.com/#/q/Ic64e9841c227af8e32e06164b4c12d2a2a575bd9)

### Bounds tracking across reattachment

*Source: `jetpack-compose-1.10.0-compose-animation-releases-part-001`.*

`Modifier.sharedElement` can continue tracking bounds if its node detaches and reattaches during a shared transition.

### Child positioning callbacks (0.1.0-dev16 to dev17)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Move a parent’s `onChildPositioned` callback to `Modifier.onPositioned` on the child being observed. Migrate custom `OnChildPositionedModifier` implementations to `OnPositionedModifier` on that child before dev17 removes the old APIs. [Child positioning change](https://android-review.googlesource.com/#/q/I4522e2cd4a0edb08fd36212eacf19d2895ae87f7)

### Derived layout rulers (1.9.0)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

Use `DerivedRuler` to calculate one layout ruler from another. `PlacementScope` also implements `Density`, so code inside a placement block can convert dp with `roundToPx()`. [Ruler and placement APIs](https://android-review.googlesource.com/#/q/I658bc9f5e707d2b74b51790ff7541c10448e4c9b)

### First-visibility callbacks (1.11.0)

*Source: `1.11.0`.*

`Modifier.onFirstVisible()` is deprecated because an item can trigger it again when it scrolls back into view. Use `Modifier.onVisibilityChanged()` and store whether the item has already been visible for as long as your use case requires.

### FlexBox configuration composition (1.12.0-beta01 to 1.13.0-alpha02)

*Source: `compose-foundation-releases-part-001`.*

Layer configurations with `baseConfig.then(overrides)` for both `FlexBoxConfig` and `FlexConfig`. With wrapping enabled, `maxItemsInEachLine` caps the number of items on a line. As FlexBox graduates to stable, remove `ExperimentalFlexBoxApi` and update pixel-based `FlexConfigScope` property references to use the `Px` suffix.

### Global positioning callbacks (1.0.0-alpha05 to beta08)

*Source: `compose-foundation-releases-part-003`.*

Replace `onPositioned` with `onGloballyPositioned` on the child whose position you need, and call `coordinates.positionInParent()` and `coordinates.boundsInParent()` as functions in beta01. In beta08, the release notes specify that `onGloballyPositioned` reports coordinates at its position in the modifier chain, so check its order relative to layout modifiers when upgrading to that release.

### Individually provided layout rulers (1.12.0-alpha03)

*Source: `compose-ui-releases-part-001`.*

Use `isRulerProvided` to indicate which rulers a layout may supply, and `rulerProvider` to compute their values. State read by `rulerProvider` updates ruler readers when it changes, so keep the unobserved `isRulerProvided` predicate optimistic.

### Layout bounds after an offset change (1.9.0-rc01)

*Source: `jetpack-compose-1.9.4-compose-ui-releases-part-001`.*

`Modifier.onLayoutRectChanged` reports current coordinates in cases where stale cached offsets previously produced incorrect bounds. [Offset invalidation fix](https://android-review.googlesource.com/#/q/Ibd4cd9fb7c1f288e56b449af9239fb93824ff243)

### Layout bounds and window size (1.8.0)

*Source: `1.8.0`.*

`Modifier.onLayoutRectChanged` reports a node's bounds relative to the root, window, and screen, with throttling and debouncing options. Use `LocalWindowInfo.current.containerSize` for the Compose window's content size in pixels.

### Layout bounds callback delivery (1.9.0-rc01 and 1.9.4)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

A newly inserted `Modifier.onLayoutRectChanged` receives an initial callback. In 1.9.4, layout changes that could drop notifications with a positive `debounceMillis` now deliver them. [Initial callback](https://android-review.googlesource.com/#/q/I9aa91eab487bc633e06a2124c5dddc86e3d80833) · [Debounce fix](https://android-review.googlesource.com/#/q/I1c204b382c94d08f02df664398355c7b542ed643)

### Layout coordinates and alignment lines (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `LayoutCoordinates.position` with `positionInParent` for parent-relative position, or use `parentCoordinates` and `childToLocal()` to convert between coordinate spaces. `providedAlignmentLines` is now a set, and values are read with `coordinates[line]`; querying a missing alignment line on a `Placeable` returns `AlignmentLine.Unspecified`.

### Layout occlusion queries (1.8)

*Source: `compose-ui-releases-part-002`.*

Call `RectInfo.calculateOcclusions()` on the value supplied by `Modifier.onLayoutRectChanged` to find content overlapping the observed bounds.

### Parent layout coordinates (1.0.0-alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Use `LayoutCoordinates.parentLayoutCoordinates` to preserve the old behavior of looking up the parent layout. `parentCoordinates` can now return the coordinates of a parent modifier in the same layout. [Parent coordinate change](https://android-review.googlesource.com/#/q/Idfbfd3012d88b8661b097cb50e4554f2b73f3b64)

### Rectangle dimensions and bounds (0.1.0-dev17 to 1.0.0-alpha04)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Replace `PxBounds` with `Rect` in dev17. In alpha04, migrate `RoundRect.longestSide` and `shortestSide` to `maxDimension` and `minDimension`, and calculate combined `Rect` bounds explicitly where code used the removed `join` or `expandToInclude` methods. [Bounds type](https://android-review.googlesource.com/#/q/I370384202fff3e5b147d42086f4350ab7fa830de) · [Geometry changes](https://android-review.googlesource.com/#/q/I8f5c738d1629b2cabd1b6e9fc8e8241dd06cfe2c)

### Scroll offsets in coordinate conversions (1.7)

*Source: `compose-foundation-releases-part-002`.*

Custom layouts that move children during scrolling can place them inside `withMotionFrameOfReferencePlacement`. Pass `includeMotionFrameOfReference = false` to `LayoutCoordinates.localPositionOf` when computing an animation target that should exclude these offsets.

### Shared-element positions during layout detachment

*Source: `jetpack-compose-1.11.0-compose-animation-releases-part-001`.*

Compose Animation 1.11.0 skips shared-element position lookups while `SharedTransitionLayout` is detached. [Position lookup fix](https://android-review.googlesource.com/#/q/I2a03554b3528abf628787091d3a7bede6c01a292)

### Size at a modifier's position (1.0.0-alpha11)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

`Modifier.onSizeChanged` reports the measured size at its position in the modifier chain. Place it before a padding modifier to observe the padded size, or after it to observe the size inside the padding. [Size callback change](https://android-review.googlesource.com/#/q/I36b78f445cf90b10f3df4ea6251bc19392bb7c11)

### Subcomposition slot reuse and retention (1.2.0-alpha03 to alpha08)

*Source: `compose-ui-releases-part-003`; `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Pass a `SubcomposeSlotReusePolicy` to `SubcomposeLayoutState` in place of `maxSlotsToRetainForReuse` to choose which slots can be retained. Starting in alpha08, `getSlotsToRetain()` receives a set-like collection: remove the candidate IDs to evict, retaining the others. The collection permits removing existing entries and forbids adding new ones.

[Reuse policy](https://android-review.googlesource.com/#/q/I52c4d0360cd987ce03504807312beabdbe410ab0) · [Slot set contract](https://android-review.googlesource.com/#/q/Icd314177f35c2ba05d1042454ca47834cf196e10)

### Visibility and bounds callbacks when large subtrees move (1.9.3)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

`onVisibilityChanged`, `onFirstVisible`, and `onLayoutRectChanged` now deliver callbacks when a large parent layout moves. Earlier versions could drop those callbacks if the moved layout had more than 170 descendants. [Callback delivery fix](https://android-review.googlesource.com/q/Ie34e70a9bee738334f11085075d795e04d4f2fdd)

### Visibility observation (1.10.0)

*Source: `1.10.0`.*

Use `Modifier.onVisibilityChanged` to observe visibility or delegate to `onVisibilityChangedNode()` in a custom modifier node. The first notification is for a visible layout, and losing visibility reports `false` even with a positive `minDurationMs`.

## Custom modifier nodes and measurement hooks

### Custom layout modifier types (0.1.0-dev15)

*Source: `compose-ui-releases-part-004`.*

Move implementations to the replacement `LayoutModifier` interface, introduced temporarily as `LayoutModifier2` before the old interface was removed. Use `MeasureResult` in place of `LayoutResult`.

### Custom layout nodes (1.10.0)

*Source: `1.10.0`.*

Implement `UnplacedAwareModifierNode` to be notified when a previously placed layout is no longer placed. Use `BeyondBoundsLayoutModifierNode` for beyond-bounds focus search, and `DelegatableNode.invalidateMeasurementForSubtree()` in place of `invalidateLayoutForSubtree()`.

### Custom modifier nodes (1.8.0)

*Source: `1.8.0`.*

Implement `onDensityChange()` or `onLayoutDirectionChange()` on a modifier node to update state cached from those values. Use `PointerInputModifierNode.touchBoundsExpansion` to expand the touch target of an individual pointer-input node.

### Custom node measurement callbacks (1.11.0)

*Source: `1.11.0`.*

Implement `MeasuredSizeAwareModifierNode` directly when a custom modifier node only needs `onRemeasured()`.

### Density scope migration (0.1.0-dev15)

*Source: `compose-ui-releases-part-004`.*

`Density` replaces the separate `DensityScope`. Read it with `DensityAmbient.current` in place of `ambientDensity()` and convert dimensions with `with(density) { 16.dp.toPx() }`.

### Host view and coordinates in modifier nodes (1.7)

*Source: `compose-ui-releases-part-002`.*

Call `DelegatableNode.requireView()` for the Android host or `requireLayoutCoordinates()` to read a node’s current coordinates without caching `onPlaced` results. Check `isAttached` before using previously saved coordinates, since they can detach independently of the node.

### Modifier node delegation (1.5)

*Source: `compose-ui-releases-part-002`.*

Use `DelegatingNode.delegate()` and `undelegate()` to install and remove child nodes such as `NestedScrollModifierNode`. Node interfaces are dispatched to the delegate implicitly unless the delegating node overrides them.

### Parent data modifiers (0.1.0-dev15)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Implement `ParentDataModifier.modifyParentData` explicitly when supplying parent data. The interface loses its default implementation, so remove the interface from modifiers that only inherited the default no-op method. [Parent data change](https://android-review.googlesource.com/#/q/I0deaa7c824bb5a127f6358894ff2131296c0cecb)

### Traversal through delegated modifier nodes (1.11–1.12)

*Source: `compose-ui-releases-part-001`.*

`findNearestAncestor` can now discover delegates of the same node kind. The `isTraversableDelegatesFixEnabled` compatibility flag was removed in 1.12.0-alpha01.

### Unplaced modifier node rename (1.10.0-beta01)

*Source: `jetpack-compose-1.9.3-compose-ui-releases-part-001`.*

Replace `UnplacedStateAwareModifierNode` from alpha04 with `UnplacedAwareModifierNode` when upgrading to beta01 or later. [Modifier node rename](https://android-review.googlesource.com/#/q/I6a551ec37d6ad1d6d6647e6a215a9f49ff5c0ed1)

### Virtual nodes in layout inspection (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

Layout inspection code can read `LayoutInfo.isVirtual` to identify virtual layout nodes. [LayoutInfo property](https://android-review.googlesource.com/#/q/I3e5cdcd0437b1bdb54bb2a12302dcb99421fe218)

## Drawing, graphics layers, colors, and shapes

### Android ColorLong conversion (1.9.0)

*Source: `1.9.0`.*

Convert with `toColorLong()` and `fromColorLong()`. Compose and Android use different IDs for some color spaces, so copying the packed bits can change the interpreted color space.

### Android graphics conversions (0.1.0-dev15 to dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Rename `toFrameworkRect()` and `toFrameworkRectF()` to `toAndroidRect()` and `toAndroidRectF()` in dev15. In dev16, remove the `nativeCanvas` override from custom Compose `Canvas` implementations because Android canvas access moved off the interface. [Rectangle conversions](https://android-review.googlesource.com/#/q/I86337019ca9440bde7202943bb6493a5b22ce7ca) · [Canvas interface](https://android-review.googlesource.com/#/q/I077bcdc5c027e5dbe865d56f49420ce4a70a4e44)

### Android paint interop (1.11.0)

*Source: `1.11.0`.*

Use `android.graphics.Paint` in Android code where you used the deprecated `androidx.compose.ui.graphics.NativePaint` alias. Use the `Paint.nativePaint` extension in place of `Paint.asFrameworkPaint()`.

### Blend mode availability (0.1.0-dev16)

*Source: `compose-ui-releases-part-004`.*

Check `mode.isSupported()` before applying a `BlendMode` when you need to supply a fallback. Availability depends on the device's Android API level and the corresponding framework or Porter-Duff support.

### Bounds callbacks during draw-only updates (1.8.2)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

`Modifier.onLayoutRectChanged` now honors its throttle interval when updates occur only during drawing. [Callback timing fix](https://android-review.googlesource.com/#/q/Ic3cb778685ee819da28da68fffe7ac9b5f749297)

### Clip paths around nested vector groups (1.12.0-beta01)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

In Android vector drawable resources, a parent `<clip-path>` now clips content in nested `<group>` elements. [Vector parsing fix](https://android-review.googlesource.com/#/q/Id4ea9691c41bf48ee1a30e828a6d895cffdda8ca)

### Composable vector content (1.2.0-alpha06)

*Source: `compose-ui-releases-part-003`.*

Use `@VectorComposable` in place of `@UiComposable` on composable content supplied to vector graphics APIs.

### Compositing and transforming shaders (1.9.0-alpha04)

*Source: `compose-ui-releases-part-001`.*

Use `CompositeShader` or `CompositeShaderBrush` to combine two shaders, and set `ShaderBrush.transform` to apply a transformation matrix to a brush’s shader.

### Creating a layer during child placement (1.0.0-alpha08 to alpha11)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Use `placeRelativeWithLayer` in a custom layout's placement block to create a layer for a child while retaining RTL-aware placement. From alpha11 the layer block implements `Density`, so it can convert a translation from dp to pixels. [Layer placement](https://android-review.googlesource.com/#/q/Ibd8f6bb03f391c3f1bbf13f659d79e3b57019a46) · [Layer density](https://android-review.googlesource.com/#/q/Ied528ab0f8c3cb058664ace248e93942ef374c74)

```kotlin
placeable.placeRelativeWithLayer(0, 0) {
    translationX = 8.dp.toPx()
}
```

### Custom drawing scopes (0.1.0-dev15 to 1.0.0-alpha08)

*Source: `compose-foundation-releases-part-003`.*

Implement `DrawModifier` with `override fun ContentDrawScope.draw()` and call `drawContent()` where the wrapped content belongs in the draw order. Replace `DrawScope.drawCanvas` with `drawIntoCanvas` in alpha04 and import `DrawModifier` from `androidx.compose.ui.draw` in alpha08.

### Custom painter scaling (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

A custom `Painter` must scale its drawing to the supplied `DrawScope.size`. Move any scaling formerly handled by `PainterModifier` into the painter.

### Custom shadow painters (1.9)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Use `DropShadowPainter` or `InnerShadowPainter` to draw a custom shadow through a painter. When migrating from the 1.9 alphas, use `Shadow` in place of `ShadowParams` and remove external implementations of the now-sealed `ShadowContext`. [Shadow painters](https://android-review.googlesource.com/#/q/I24f7a227d0bcb3886682ff05d6f77ca6d2a133bd) · [Parameter rename](https://android-review.googlesource.com/#/q/I11cca9bd6406196d010ab92d398426812919d6a3) · [Sealed context](https://android-review.googlesource.com/#/q/I3ce40f0d8f261362250238462ae7a409e91b1ea4)

### Decoding image bytes in common code (1.8.0-alpha02)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

Common code can decode encoded image bytes directly to an `ImageBitmap` with `bytes.decodeToImageBitmap()`. [Common image decoding API](https://android-review.googlesource.com/#/q/I83c21fee43d4df2d74831ea8c5e5cea4dd9d3520)

### Default image scaling (0.1.0-dev15)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

`Image` defaults to `ContentScale.Fit`, which can scale a painter up to fit larger bounds while preserving its aspect ratio. Pass `contentScale = ContentScale.Inside` to preserve the earlier scaling behavior. [Image scaling default](https://android-review.googlesource.com/#/q/I40ae3af9b6a2efc3d730ea0ba5f457a788eca1f7)

### Density and layout direction in painters (0.1.0-dev15)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Read `layoutDirection` from the `DrawScope` when drawing a custom `Painter`. The draw scope also implements `Density`, so drawing code can convert dimensions with `Dp.toPx()` in that scope. [Drawing scope changes](https://android-review.googlesource.com/#/q/I1798e4b2b325297c3b5394aa99be3db935e369b7)

### Draw-layer clipping (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `RepaintBoundary` with `DrawLayerModifier`. For `drawLayer`, use `shape` and `clip` in place of `outlineShape` and `clipToOutline`; `shape` is non-null and defaults to `RectangleShape`, and `clip` defaults to `false`. Replace `clipToBounds = true` with `clip = true` using the default shape.

### Draw-only visibility (1.11.0)

*Source: `1.11.0`.*

Use `Modifier.visible` to skip drawing content while keeping the space it occupies in the layout.

### Drawing insets (1.0.0-alpha04)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

In `DrawScope.inset`, rename named arguments `dx` and `dy` to `horizontal` and `vertical`. Use the single-argument overload for an equal inset on all four sides, as in `inset(8f) { drawRect(Color.Red) }`. [Drawing API changes](https://android-review.googlesource.com/#/q/If086a1610e1bff12482897852d45cba075dcb4a1)

### Drawing outside an offscreen layer (1.12.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Use `LayerOutsets` with `GraphicsLayer` or `Modifier.graphicsLayer` to extend the visual bounds beyond the measured size. This gives content such as shadows extra room when an offscreen buffer would otherwise clip it.

### DrawScope transform pivots (1.0.0-alpha04)

*Source: `compose-ui-releases-part-004`.*

Pass one `Offset` in place of separate x and y pivot parameters when rotating or scaling with `DrawScope` or `DrawTransform`. For example, inside a draw scope use `rotate(45f, Offset(8f, 4f)) { drawRect(Color.Red) }`.

### Graphics layer outline coordinates (1.7.0-alpha08)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

The `GraphicsLayer` outline APIs take floating-point geometry. Migrate integer geometry and replace the old `UnsetOffset` and `UnsetSize` sentinels with `Offset.Unspecified` and `Size.Unspecified`. [Outline API change](https://android-review.googlesource.com/#/q/I2fb03296a009ad4957a59905b97b6f21355cb8ba)

### Graphics layer shape semantics flag (1.12.0-alpha01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Remove overrides of the retired `isGraphicsLayerShapeSemanticsEnabled` flag. [Flag cleanup](https://android-review.googlesource.com/#/q/I44be05e25252a75049ff1ac45eb76f27e160cab9)

### Graphics layers on software canvases (1.7.0-beta04)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

The `GraphicsLayer` API dropped software rendering support. Use a hardware-accelerated drawing target for rendering that depends on a graphics layer. [Rendering support change](https://android.googlesource.com/platform/frameworks/support/+/35ddd8cb7873c11ccc56c73ad2e4ee4e96ae2b68)

### Graphics matrices (1.0.0-alpha02)

*Source: `compose-ui-releases-part-004`.*

Replace `Matrix4` with `Matrix` and remove uses of the rest of the deleted `vectormath` package.

### Image and vector rendering (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

The image data type is now `ImageAsset`; use `bitmap.asImageAsset()` for an Android `Bitmap`. Replace `DrawVector` with `VectorPainter`, render a `Painter` with `PaintBox` in place of the old `Image(Painter)` overload, and use `Vector` to display a `VectorAsset`.

### ImagePainter source rectangles (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Pass an optional source rectangle to `ImagePainter` to draw a subsection of the underlying `ImageAsset`.

### Matrix element order (1.0.0-alpha11)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Update code that copies raw Compose `Matrix` elements to use row-major order. The API also supplies index constants for conversions between matrix representations. [Matrix ordering change](https://android-review.googlesource.com/#/q/I432e61366431db5d7e00f8e9a2e1cdbf412dc6ce)

### Mesh gradient painter (1.12.0)

*Source: `1.12.0`.*

Replace `Modifier.meshGradient` with `Modifier.paint` and a `MeshGradientPainter`. A one-row, one-column mesh takes four corner vertices.

```kotlin
val painter = remember {
    MeshGradientPainter(rows = 1, columns = 1, hasBicubicColor = true) {
        setVertex(0, 0, Offset(0f, 0f), Color.Red)
        setVertex(0, 1, Offset(1f, 0f), Color.Blue)
        setVertex(1, 0, Offset(0f, 1f), Color.Green)
        setVertex(1, 1, Offset(1f, 1f), Color.Yellow)
    }
}
Box(Modifier.fillMaxSize().paint(painter))
```

### Mesh gradient renderer visibility (1.12.0-alpha03)

*Source: `jetpack-compose-1.9.3-compose-ui-releases-part-001`.*

`MeshGradientRenderer` became internal. Migrate prerelease code that used it directly to the public `MeshGradientPainter`. [Mesh gradient API change](https://android-review.googlesource.com/#/q/I2d170f2e93aed3b353eb0dd55a642d7dd243b253)

### Offsetting uniformly blurred inner shadows (1.9.0-beta03)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

A uniformly blurred inner shadow now moves when its offset changes. Screenshot baselines from earlier 1.9 builds can show the shadow at the wrong position. [Inner shadow offset fix](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.9.0-beta03)

### Painter modifiers on containers (1.1.0-alpha01)

*Source: `compose-ui-releases-part-003`.*

`Modifier.paint` now draws the wrapped content after drawing its painter. It can supply a background painter to a container such as `Box` while preserving the container’s children.

### Partially transparent vector fills (1.9.1)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

Single-color Android vector drawable resources now render correctly when `fillColor` is partially transparent. [Vector fill rendering](https://android-review.googlesource.com/#/q/I3b04195622a5c24dab6e7f4f201dc7c27092a3d5)

### Placing a child with an existing graphics layer (1.7.0-alpha06)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

A custom layout can supply a `GraphicsLayer` when placing a measured child. In the placement block, call `child.placeWithLayer(0, 0, layer)`. [Placement overload](https://android-review.googlesource.com/#/q/I1b22f3bcddefb2124f32d63aa34780026eae2475)

### Platform shader type (0.1.0-dev15)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Update `NativeShader` references to `Shader`. The platform shader type takes the name of the removed inline wrapper, so pass the shader directly where code previously wrapped it. [Shader type change](https://android-review.googlesource.com/#/q/I25e4db3d4f59899b6a7c59613e49ed093e76da2f)

### Progressive blur configuration and Android support

*Source: `2026-11-jetpack-compose-release-notes-supplement-1`; `2026-12-jetpack-compose-documentation`.*

Use the draw-phase `Modifier.blur { ... }` overload to configure a `BlurRadiusSpec` that varies blur across the content. The spec can use a linear or radial gradient or a custom AGSL `RuntimeShader`.

Pass a `BlurRadiusSpec` directly to `Modifier.blur` with optional `edgeTreatment` (defaults to `BlurredEdgeTreatment.Rectangle`) and `alpha` (defaults to `1f`, range `0..1`). In the configuration block, assign `blurRadiusSpec` to replace the default `BlurRadiusSpec.uniform(0.dp)`. Use the layer’s `size: DpSize` for gradient geometry and the scope’s `Density` methods for unit conversion.

```kotlin
val uniformBlur = Modifier.blur(BlurRadiusSpec.uniform(12.dp), alpha = 0.8f)

fun Modifier.blurWithSize(specForSize: (DpSize) -> BlurRadiusSpec): Modifier =
    blur {
        blurRadiusSpec = specForSize(size)
    }
```

Uniform specs require Android 12 (API 31), and spatially varying specs require Android 13 (API 33). The modifier has no effect below the applicable minimum. Leave room inside the layer bounds for the blur radius to avoid clipping. [Compose UI blur source](https://raw.githubusercontent.com/androidx/androidx/ac6d2ce3d991b07d9b981d616bddc6d3ab461eab/compose/ui/ui/src/commonMain/kotlin/androidx/compose/ui/draw/Blur.kt)

[Progressive blur](https://developer.android.com/develop/ui/compose/graphics/blur/overview#progressive-blur)

### Recording and replaying graphics layers (1.7)

*Source: `compose-ui-releases-part-002`.*

Create a layer with `rememberGraphicsLayer()`, record drawing into it, and replay it with `DrawScope.drawLayer`. Call the suspending `layer.toImageBitmap()` to capture the recorded content.

```kotlin
val layer = rememberGraphicsLayer()
Text("Label", Modifier.drawWithContent {
    layer.record { this@drawWithContent.drawContent() }
    drawLayer(layer)
})
```

### Recording child drawing into a graphics layer (1.8.0-beta01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

When a recording calls `ContentDrawScope.drawContent()`, use the `DrawScope` extension overload of `GraphicsLayer.record`. The member overload could throw a `NullPointerException` when recording child content this way. [Recording overload guidance](https://android-review.googlesource.com/#/q/I75fc026069666b61cdd7e5c377fa4da706f985d8)

### Rectangle geometry (0.1.0-dev17 to 1.0.0-alpha04)

*Source: `compose-ui-releases-part-004`.*

Replace `RRect` with `RoundRect` in dev17, then pass a `Radius` for each corner in alpha04. In alpha04, migrate `Rect.shift(offset)` to `Rect.translate(offset)` and read `RoundRect.center` as a property.

### Right-to-left corner shapes (1.0.0-alpha12)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Migrate left and right corner arguments on `RoundedCornerShape` and `CutCornerShape` to `start` and `end` for automatic RTL mirroring. Use `AbsoluteRoundedCornerShape` or `AbsoluteCutCornerShape` to keep corners on fixed physical sides. [Corner shape migration](https://android-review.googlesource.com/#/q/I61040b7bba950191361af89ff4c736ef6cb56235)

### Right-to-left mirroring of vector drawables (1.2.0)

*Source: `jetpack-compose-1.8.1-compose-animation-releases-part-001`.*

Set `android:autoMirrored="true"` on a vector drawable resource to have its `VectorPainter` flip it when the layout direction is right-to-left. [Vector mirroring support](https://android-review.googlesource.com/#/q/I79cd946811e9b06ff4186180c4f8eaa0dcdbc879)

### Rounded drawing geometry (1.0.0-alpha06)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Replace the geometry type `Radius` with `CornerRadius`, for example in `drawRoundRect(cornerRadius = CornerRadius(8f), color = Color.Red)` inside a draw scope. Negative corner radii are clamped to zero. [Corner radius change](https://android-review.googlesource.com/#/q/I130c7e1baadaf1b2f8e6c32f1af0d3702e2cee50)

### Rounded rectangle radii (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Pass one `Radius` to `DrawScope.drawRoundRect` in place of separate axis radii. Use `Radius(8f)` for equal radii or `Radius(8f, 4f)` for different horizontal and vertical radii.

### Shadows with changing shapes (1.11.0-beta01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

The block-scoped `Modifier.dropShadow` and `Modifier.innerShadow` overloads redraw when their `shape` argument changes. [Shadow redraw change](https://android-review.googlesource.com/#/q/Ida2622c84ff1a5098f71fb1e34aa6c140fd18ab5)

### Sibling draw order and shadows (0.1.0-dev15)

*Source: `compose-ui-releases-part-004`.*

Use `Modifier.zIndex()` to control draw order among siblings. The renamed `DrawLayerModifier.shadowElevation` controls the shadow, and `DrawShadow` takes elevation first with `RectangleShape` as the default shape.

### Size-aware gradient brushes (1.0.0-alpha09)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

A `ShaderBrush` creates its shader once the drawing size is available, so a gradient defined in composition can span the eventual drawing bounds. Replace the deprecated gradient constructors with factory methods on `Gradient`. [Gradient API change](https://android-review.googlesource.com/#/q/I511fc09bdeb4b41127de4a6b1e616688b10295f5)

### State-backed shape outlines (1.7)

*Source: `compose-ui-releases-part-002`.*

Read snapshot state inside a custom `Shape.createOutline()` when a graphics layer’s outline needs to track changing values. The layer observes those reads and invalidates the outline when they change.

### Theme colors in vector resources (1.9.0-rc01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Icons loaded with `painterResource` refresh theme-dependent colors when the system theme changes. [Theme refresh](https://android-review.googlesource.com/#/q/I85ea086649ec3fd9d9170dbdd3ae64630cc44651)

### Unset colors (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Use `Color.Unset` where nullable color parameters previously accepted `null`.

### Unspecified color sentinel (1.0.0-alpha05 to alpha08)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Replace `Color.Unset` with `Color.Unspecified` for an absent color. Alpha05 introduces the new name and alpha08 removes the old one. [Sentinel rename](https://android-review.googlesource.com/#/q/I9761102e79ade32812984466c020f2715065ac85) · [Deprecated name removal](https://android-review.googlesource.com/#/q/Ie9d0239f96922f1db769c38f6f970532a8f54ff3)

### Unspecified sizes in painters (1.0.0-alpha05)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

`Size.Unspecified` uses `Float.NaN` components in place of positive infinity. In custom painters, check for `Size.Unspecified` explicitly and handle other non-finite sizes separately. [Size sentinel change](https://android-review.googlesource.com/#/q/I95a7e394ef1bc64d4deca510a681c9dbf959b1c1)

### Vector converter imports (1.0.0-alpha09)

*Source: `compose-animation-releases-part-002`.*

Use `Dp.VectorConverter` and the other moved converters from `animation-core`. For example, import `androidx.compose.animation.core.VectorConverter` when constructing `Animatable(0.dp, Dp.VectorConverter)`.

### Vertices backed by primitive arrays (1.13.0-alpha02)

*Source: `compose-ui-releases-part-001`.*

Create `Vertices` directly from existing primitive arrays when geometry is already stored in that form.

### Visibility and bounds callbacks with graphics layers (1.9.2)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

`onVisibilityChanged` and `onLayoutRectChanged` now handle children placed with `placeWithLayer()` and changes to layer properties or removal. `onVisibilityChanged` also fires as expected when observed nodes detach or are reused. [Layer changes](https://android-review.googlesource.com/#/q/Ia05ac9e65e6e5608f1433eb275e9706097db1b11) · [Detachment and reuse](https://android-review.googlesource.com/#/q/Ic5ce20fc8f870019d15c4491214e585210742100)

### Wide color gamut (1.12.0)

*Source: `1.12.0`.*

On Android API 29 and newer, Compose preserves non-sRGB colors assigned to a `Paint` or `Shader`, including Adobe RGB and Display P3. Older API levels fall back to sRGB.

### Wrapping Android Paint (1.5)

*Source: `compose-ui-releases-part-002`.*

Replace `android.graphics.Paint.toComposePaint()` with `asComposePaint()` to wrap an existing framework paint. The Compose paint operates on the original instance.

## Layout containers, sizing, and placement

### Actual child measurement (1.0.0-beta01)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

`Placeable` exposes the child's actual measured size, which can fall outside the incoming constraints. Use `width` and `height` when the parent needs the dimensions coerced to those constraints. [Placeable measurement change](https://android-review.googlesource.com/#/q/Ib2729a2323f67d5e50248dbfa234394fb3d7ee71)

### Adaptive media queries (1.11–1.12)

*Source: `compose-ui-releases-part-001`.*

Opt in with `@ExperimentalMediaQueryApi` to use `mediaQuery` and `derivedMediaQuery` with `UiMediaScope` for window size, posture, and other device capabilities. From 1.12.0-alpha02, the queries can return a generic value, such as a layout configuration.

### Aligning siblings in a row (1.0.0-alpha06)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

In `RowScope`, migrate `alignWithSiblings` to `alignBy`. Use `Modifier.alignByBaseline()` to align text children by their first baselines. [Row alignment change](https://android-review.googlesource.com/#/q/I06503f2d4c9b7717c6bdee3bdb466e30f8a56d52)

### Alignment modifiers from another layout scope

*Source: `jetpack-compose-1.10.4-compose-foundation-releases-part-001`.*

Foundation 1.10.4 fixes incorrect child positioning when a reused modifier carries alignment from another layout scope, such as `ColumnScope.align` on a child of a `Row`. [Alignment fix](https://android-review.googlesource.com/q/commit:3479c6b12d81762b0b262a949ffe2b8c5410642f)

### Android velocity tracking (1.12.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Compose uses the Android framework’s velocity tracker by default. Set `AndroidComposeUiFlags.isFrameworkVelocityTrackerEnabled = false` if a gesture depends on the previous tracking behavior.

### Box layout migration (1.0.0-alpha04 to alpha11)

*Source: `compose-foundation-releases-part-003`.*

Replace `Stack` with `androidx.compose.foundation.layout.Box`, which overlays its children. Use `Column` for the old `foundation.Box` behavior, move decorations to modifiers, and set `propagateMinConstraints = true` when children need to receive the new `Box`'s incoming minimum constraints.

### Bring-into-view requests (1.2)

*Source: `compose-foundation-releases-part-002`.*

`BringIntoViewRequester.bringIntoView` suspends until the request is satisfied or interrupted, and a larger pending rectangle can satisfy a fully contained request. Requests also propagate to the hosting Android `View`.

### Callback clock interoperability (0.1.0-dev15 to 0.1.0-dev16)

*Source: `compose-animation-releases-part-002`.*

`ManualAnimationClock` exposes `hasObservers` and a `dispatchOnSubscribe` constructor option in dev15. In dev16, adapt a coroutine `MonotonicFrameClock` with `MonotonicFrameAnimationClock` when an older API still expects `AnimationClockObservable`.

### Constraint helper names (1.0.0-alpha10 to alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Replace `constraints.satisfiedBy(size)` with `constraints.isSatisfiedBy(size)` when testing a size in alpha10. In alpha12, replace `constraints.enforce(other)` with `constraints.constrain(other)` when fitting a second set of constraints within the first. [Size predicate rename](https://android-review.googlesource.com/#/q/I9cf5c5c15c90adaf95d91eef3da4d695733268e9) · [Constraint fitting rename](https://android-review.googlesource.com/#/q/I8b8ea7898b09ccaa411b9b6ef20a16523e8ba029)

### ConstraintLayout and MotionLayout deprecation

*Source: `2026-11-jetpack-compose-release-notes-supplement-1`.*

The November release deprecates the Compose `ConstraintLayout` and `MotionLayout` APIs from `androidx.constraintlayout:constraintlayout-compose`. [ConstraintLayout release notes](https://developer.android.com/jetpack/androidx/releases/constraintlayout)

### ConstraintLayout dependency (0.1.0-dev16 to 1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

Migrate `ConstraintSet2` to `ConstraintSet` after removal of the old DSL in dev16. In alpha12, move from `androidx.compose.foundation.layout.ConstraintLayout` to `androidx.constraintlayout.compose.ConstraintLayout` and add `implementation("androidx.constraintlayout:constraintlayout-compose:1.0.0-alpha01")`.

### ContentScale migration (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `ScaleFit` with `ContentScale` from `ui-core`. Map the old `FillMaxDimension` to `Crop`, `FillMinDimension` to `Fit`, and `Fit` to `Inside`.

### Cross-axis clipping in scroll containers (1.0.0-beta08)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

A scroll container now lets children draw into the cross-axis space needed for elevation shadows. For example, a card in a `LazyRow` can draw its shadow above and below the row. [Clipping fix](https://android-review.googlesource.com/#/q/Icb6356d8dac24720981caa6afe8785546a2e7847)

### Custom RGB grayscale transforms (1.11.0-alpha04)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Conversion between custom Compose and Android RGB color spaces now preserves custom grayscale transforms. [Color space conversion](https://android-review.googlesource.com/#/q/a2b7e44c1117c3851ac500d1f4a196445d5ebd45)

### Custom snap offset calculation (1.5.0-alpha04 to 1.6.0-alpha07)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Replace `calculateSnappingOffsetBounds` with `calculateSnappingOffset` and return the chosen offset from the provider. In the 1.6 alphas, remove the `Density` receiver and `shortSnapVelocityThreshold`, and use layout information to incorporate the former `SnapStepSize` into the approach or snap offset. [Snap offset](https://android-review.googlesource.com/#/q/I923a4f8fbfa08db31446a52fd9bb869e33daf9fd) · [Density receiver](https://android-review.googlesource.com/#/q/I153c358968d8f4bfec027f0568f29c887aa06d53) · [Step size](https://android-review.googlesource.com/#/q/If320cd680d318151d7c83f1f1df1878385c56078) · [Velocity threshold](https://android-review.googlesource.com/#/q/I65f6d577ecfb9ffbad9b2921f1cf1dcc813d24a6)

### Custom style scopes (1.12.0-alpha03)

*Source: `compose-foundation-releases-part-001`.*

The experimental Style API lets a component expose its own set of style properties. Helpers formerly declared on `StyleScope` are now extensions. Import the ones your style uses from `androidx.compose.foundation.styles` when migrating existing calls.

### Disabled nested click targets (1.0)

*Source: `compose-foundation-releases-part-002`.*

`Modifier.clickable(enabled = false)` blocks clicks from reaching the parent. This also applies to disabled clickable components such as buttons and cards.

### Dynamic offsets in pixels (1.0.0-alpha08 to alpha09)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Replace the `State`-based `offsetPx` overload with a lambda passed to `offset`. In alpha09 the lambda returns `IntOffset`, as in `Modifier.offset { IntOffset(xPx, yPx) }`. [Offset overload change](https://android-review.googlesource.com/#/q/Ic302174ef9cffa7ef806d1668f81cb89159363f2) · [Integer pixel offset](https://android-review.googlesource.com/#/q/Ic9ee5c05df4c89993ee19f19ddd327a986f21bc1)

### Fill modifiers inside FlexBox (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

`Modifier.fillMaxWidth()` and `Modifier.fillMaxHeight()` now affect FlexBox children without an explicit flex grow factor. [FlexBox sizing](https://android-review.googlesource.com/#/q/Ib0ac33b93b74242bde3a0597446aafe9fe1649ca)

### Finding the closest anchor in an empty set (1.10.0-alpha01)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

`DraggableAnchors.closestAnchor()` can now be called before any anchors are available without crashing. [Empty anchor lookup](https://android-review.googlesource.com/#/q/I4e646c562b0d2b3538230ec0474c02f296763a72)

### Fitting large layout constraints (1.7.0-alpha05)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Replace `restrictedConstraints()` with `Constraints.fitPrioritizingWidth(minWidth, maxWidth, minHeight, maxHeight)` or `Constraints.fitPrioritizingHeight(minWidth, maxWidth, minHeight, maxHeight)`. Choose the axis whose limits should take priority when the requested dimensions exceed the range that `Constraints` can represent. [Constraint factories](https://android-review.googlesource.com/#/q/I6d7fd3811fffff13b3343c5365290e73cb151bcb)

### FlexBox (1.11.0)

*Source: `1.11.0`.*

Configure direction, wrapping, and alignment with `FlexBoxConfig`, and set per-child growth and shrinkage with the function-based `Modifier.flex` DSL. Children that reach their minimum size can overflow the main axis, so apply `Modifier.clipToBounds()` to the container when you need clipping.

```kotlin
val growingChild = Modifier.flex { grow(1f) }
```

### FlexBox visual focus order (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Focus traversal follows the visual order of items when using reversed direction, reversed wrapping, or custom item order. [FlexBox focus](https://android-review.googlesource.com/#/q/I4cc617babd013201e187fdc287b82991b470828b)

### Flow layout deprecations (1.8.0)

*Source: `1.8.0`.*

`ContextualFlowRow` and `ContextualFlowColumn` are deprecated. Migrate to `FlowRow` or `FlowColumn` where ordinary wrapping suffices and use the overloads without `overflow`, which clip overflow.

### Forced layout measurement (0.1.0-dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Use `RemeasurementModifier` if a custom layout needs to remeasure synchronously, for example to measure new items during a scroll. Ordinary layout changes already trigger remeasurement automatically. [Synchronous remeasurement](https://android-review.googlesource.com/#/q/I5f33173ba1f76153139fa086fef4e2a86d010282)

### Frame rate modifier migration (1.9.0-beta01)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Use `Modifier.preferredFrameRate` in place of `Modifier.requestedFrameRate` and import the frame rate APIs from `androidx.compose.ui`. Remove uses of `FrameRateCategory.NoPreference`. [Modifier and category changes](https://android-review.googlesource.com/#/q/I2f9763092dbcff5fe06bda1fb514d4a5df1b9d21) · [Package change](https://android-review.googlesource.com/#/q/I8994e38b954940a3e5a7669b2828011e37d0e112)

### Gaps between implicit grid tracks (1.11.0-beta02)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

`Grid` now includes gaps between implicitly created rows or columns when measuring its total size. This prevents clipping when item placement creates extra tracks. [Implicit grid track sizing](https://android-review.googlesource.com/#/q/Ib9df849850b4ce1516cffbc63592d3f7b296bce7)

### Grid keyboard and accessibility traversal (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Keyboard focus and accessibility traversal follow the Grid's visual Z-shaped placement order, even when children are composed in a different order. [Grid traversal](https://android-review.googlesource.com/#/q/I122a8ef9905023f5fc6944dca2f6a72280b85475)

### Interpolation across types

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

`Interpolatable` allows values of different types to interpolate when one type can convert from the other. Compose uses it for brushes and shapes, and custom types can implement it too. [Interpolation interface](https://android-review.googlesource.com/#/q/I58eab524eadd08c41f1809a2815a6311ad179aee)

### Invalid sizes in custom layouts (1.6.1)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Measurement now fails at the layout that returns an abnormally large size. Check for `Constraints.Infinity` before using `maxWidth` or `maxHeight` as a measured dimension. [Measurement validation](https://android-review.googlesource.com/q/I339a906701f382f7e043be65de57af6b9838e695)

### Item size in custom Row and Column alignment

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Custom `Alignment.Vertical.align` implementations in a `Row` and `Alignment.Horizontal.align` implementations in a `Column` now receive the child's actual size where they previously received zero. [Alignment size change](https://android-review.googlesource.com/#/q/I3e460b688b02cce7b1d90ac0949aa185a96a88a3)

### Layout constraint units (1.0.0-alpha03)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

`DpConstraints` and APIs taking it are deprecated. For custom measurement, convert dimensions from `Dp` to pixels before passing them as integer `Constraints` bounds. [Constraint deprecation](https://android-review.googlesource.com/#/q/I90cdbe407ae8dd69badd26cd02bbb784ba10ba6a)

### Layout direction during measurement (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Read `layoutDirection` from the `Layout` measure scope instead of taking it as a lambda parameter. Intrinsic queries propagate direction through `IntrinsicMeasureScope`, and `Layout` and `LayoutModifier` can measure children with a different direction.

### Layout direction overrides (0.1.0-dev16)

*Source: `compose-ui-releases-part-004`.*

Read the direction from `LayoutDirectionAmbient.current` and provide an overridden ambient value for a subtree. This replaces the removed `Modifier.rtl` and `Modifier.ltr`.

### Layout identifiers and test tags (0.1.0-dev15 to dev16)

*Source: `compose-ui-releases-part-004`.*

Replace `Modifier.tag` with `Modifier.layoutId` for parent layout lookup. Replace the removed `TestTag` and `Semantics` composables with `Modifier.testTag` and `Modifier.semantics` on the component.

### Layout scope instances (1.0.0-beta04)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

The public instances of `RowScope`, `ColumnScope`, `BoxScope`, and `BoxWithConstraintsScope` were removed. Build scoped modifiers in the layout's content lambda or in a helper with the corresponding receiver, such as a `RowScope` helper that applies `Modifier.weight(1f)`. [Scope API change](https://android-review.googlesource.com/#/q/I4e83e38b3bb85be593288720e6b9cdbe0032bceb)

### Legacy Dp comparisons

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Set `ComposeUiUnitFlags.isDpCompareToChanged = false` to restore the earlier comparison behavior if existing code relies on how `Dp.Unspecified` sorts. [Comparison flag](https://android-review.googlesource.com/#/q/Ifa88bbc81f180694728ab8f4418a698c836330ba)

### Magnifier style migration (1.6.0-alpha06 to beta01)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`Modifier.magnifier` moves the `MagnifierStyle` settings onto the modifier as named arguments. In beta01, rename `clippingEnabled` to `clip` and omit `magnifierCenter` or pass `null` to use the default placement. [Stable magnifier API](https://android-review.googlesource.com/#/q/I83bec09bc5ec419cb007d6f1e1340fba99f122d6) · [Parameter changes](https://android-review.googlesource.com/#/q/I6aa66e52283bd467372b6a04132341642549f20d)

### Measurement policies (1.0.0-beta01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Migrate custom `Layout` implementations from `MeasureBlocks` to the `MeasurePolicy` functional interface. A policy that only implements measurement can use the `MeasurePolicy { measurables, constraints -> … }` lambda form. [Measure policy change](https://android-review.googlesource.com/#/q/Icab485f5b5965261ce9f9d696d4c225ec158f072)

### Minimum constraints in tooltip layouts (1.11.0-beta01)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Set `propagateMinConstraints = true` on `BasicTooltipBox` when its children need to inherit the box's incoming minimum constraints. [Tooltip constraints](https://android-review.googlesource.com/#/q/Ib145f4c9698cc6aec344235e3e03df494ff02409)

### Modifier properties in inspection tools (1.7.0-alpha03)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Replace the deprecated `Modifier.inspectable` wrapper with an `inspectableProperties()` override on the custom `ModifierNodeElement` that supplies the properties. [Inspection migration](https://android-review.googlesource.com/#/q/Ib323690cdea8d9d4739496b95c6be7909dce7d2f)

### Named Grid areas (1.12.0-beta01)

*Source: `compose-foundation-releases-part-001`.*

Declare each named area with `GridConfigurationScope.area()` and place its child with `Modifier.gridItem(area)`. This lets you move an area by changing the grid configuration. `Grid` and `Modifier.gridItem` become stable in 1.13.0-alpha02, so the grid opt-in can be dropped there.

### Non-lazy Grid (1.11.0)

*Source: `1.11.0`.*

Opt in with `@OptIn(ExperimentalGridApi::class)` to use `Grid`, define tracks in its `config` block using `GridConfigurationScope.constraints` when sizing depends on the available space, and place children with `Modifier.gridItem()`. `GridTrackSize.Auto` sizes from min-content to max-content, and a flexible `MinMax` track with an explicit minimum bypasses intrinsic measurement so it can contain a `LazyColumn` or `LazyRow`.

```kotlin
val flexibleTrack = GridTrackSize.MinMax(0.dp, 1.fr)
```

### Oversized spans in auto-placed Grid items (1.13.0-alpha01)

*Source: `jetpack-compose-1.9.4-compose-foundation-releases-part-001`.*

With track gaps in use, auto-placed items stay within the grid bounds even when their span exceeds the number of explicit tracks on the constrained axis. [Grid span fix](https://android-review.googlesource.com/#/q/I00ce095266c2eda5fd718b9ecf6c0ce939fb5508)

### Padding from alignment lines (0.1.0-dev15 to 1.0.0-alpha07)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Replace the `AlignmentLineOffset` composable with `Modifier.relativePaddingFrom`, renamed to `Modifier.paddingFrom` in alpha07. Use `Modifier.paddingFromBaseline(24.dp)` to place the first text baseline 24 dp from the top. [Alignment-line modifier](https://android-review.googlesource.com/#/q/I601076f5ba044b176e07115a1916cdee71083163) · [Padding API change](https://android-review.googlesource.com/#/q/I0440af2aea41e020cb581b9030522b7586fe952e)

### Padding value types (0.1.0-dev15 to 1.0.0-alpha03)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Migrate `EdgeInsets` to `InnerPadding` in dev15, then rename it to `PaddingValues` in alpha03. Pass the value to `Modifier.padding` to apply the supplied edges. [EdgeInsets rename](https://android-review.googlesource.com/#/q/I66165851232da7635a34b6bb3af7ef8dc38e3e3d) · [PaddingValues rename](https://android-review.googlesource.com/#/q/I195f122095b02ee49bf2ee0bc7f15f0339ca027f)

### PaddingValues arithmetic

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Use `+` and `-` to combine or adjust `PaddingValues` before applying the result with `Modifier.padding` or passing it as lazy layout content padding. [Padding operators](https://android-review.googlesource.com/#/q/I327e1036702074612ff4614490ea7c095a30708c)

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.ui.unit.dp

val base = PaddingValues(horizontal = 16.dp, vertical = 24.dp)
val roomier = base + PaddingValues(top = 8.dp)
val compact = base - PaddingValues(bottom = 8.dp)
```

### PaddingValues in styles (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Inside a `StyleScope`, pass an existing `PaddingValues` to `contentPadding(padding)` or `externalPadding(padding)`. This lets a component forward its padding and preserve separate edge values. [Style padding overloads](https://android-review.googlesource.com/#/q/I3a6cec53d43e4d22309bd37da4a02a16f2bd514b)

### Path hit testing (1.7)

*Source: `compose-ui-releases-part-002`.*

Use `path.contains(point)` or `PathHitTest` to test whether an `Offset` falls inside a path.

### Physical row arrangement (0.1.0-dev15 to 1.0.0-alpha08)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Use `AbsoluteArrangement` to keep a row's arrangement fixed in RTL layouts. In alpha08, migrate it to `Arrangement.Absolute`, as in `Row(horizontalArrangement = Arrangement.Absolute.Left) { /* children */ }`. [Absolute arrangement](https://android-review.googlesource.com/#/q/I3a1df99368838ce603137c77974763704c33ca57) · [Rename](https://android-review.googlesource.com/#/q/If26f210b1352608678ab175677fb8b54a631d0c9)

### Pixel types (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `IntPx`, `IntPxPosition`, and `IntPxSize` with `Int`, `IntOffset`, and `IntSize`; use `Offset` and `Size` for the former floating-point `PxPosition` and `PxSize`. The `Px` wrapper is removed, and the new `Constraints2` accepts integer pixel values.

### Placement scope values (1.0.0-alpha04)

*Source: `compose-ui-releases-part-004`.*

Capture the layout width and direction before entering a custom layout's placement block. Alpha04 removes access to `PlacementScope.parentWidth` and `PlacementScope.parentLayoutDirection` from that block.

### Premeasuring subcomposed children (1.2.0-alpha03)

*Source: `compose-ui-releases-part-003`.*

A custom `SubcomposeLayout` can hoist its state, precompose content for a slot ID, and now measure those precomposed children before the normal measure pass.

### Redistributing shrink space in FlexBox (1.11.0-beta02)

*Source: `jetpack-compose-1.9.4-compose-foundation-releases-part-001`.*

When a child reaches its minimum intrinsic size, `FlexBox` redistributes the remaining shrink space to siblings that can still shrink. [FlexBox shrink behavior](https://android-review.googlesource.com/#/q/Ief75108a72990e8cc369ffea557b9e454252cb58)

### Relative placement (0.1.0-dev17)

*Source: `compose-foundation-releases-part-003`.*

Replace `placeAbsolute` with `place` for physical coordinates. Migrate calls to the old `place` that should still mirror in RTL to `placeRelative`.

### Remeasurement callbacks (1.0.0-alpha04)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Use `OnRemeasuredModifier` to observe remeasurement or `Modifier.onSizeChanged { size -> reportSize(size) }` to observe changes to the measured size. [Measurement callbacks](https://android-review.googlesource.com/#/q/I657cf033de811e9279a2b2079933ca0bd89e5e60)

### Removed layout flags

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Remove assignments to `ComposeUiFlags.isRectTrackingEnabled` and `ComposeUiFlags.isOutOfFrameDeactivationEnabled` when upgrading. Out-of-frame deactivation is now unconditional. [Rectangle tracking flag](https://android-review.googlesource.com/#/q/Id78dfb5fb5b2dd2f786492cb455321240df5d704) · [Deactivation flag](https://android-review.googlesource.com/#/q/I421ed7766cc90874bf844029afaacf88c5dfa29c)

### Required and preferred sizing (1.0.0-beta01)

*Source: `compose-foundation-releases-part-003`.*

Replace the old `width`, `height`, and `size` with `requiredWidth`, `requiredHeight`, and `requiredSize` to preserve sizing that overrides incoming constraints. The former `preferredWidth`, `preferredHeight`, and `preferredSize` become `width`, `height`, and `size`, and `defaultMinSizeConstraints` becomes `defaultMinSize`.

### Reused layout content (1.4–1.6)

*Source: `compose-foundation-releases-part-002`.*

Override `Modifier.Node.onReset()` to clear item-specific node state before a layout is reused. Compose tests skip deactivated content that `SubcomposeLayout` retains for reuse, and `assertIsDeactivated()` can verify that state explicitly.

### Root layout sizing (0.1.0-dev15)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

The first layout in `activity.setContent` can be smaller than the activity and sits at the top left. Apply `Modifier.fillMaxSize()` to the root to preserve the previous full-screen sizing. [Root measurement change](https://android-review.googlesource.com/#/q/Ie88a713401b8d1db32acf421f2612121bd1d23f6)

### Signed zero in Dp comparisons (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

Comparisons and equality checks involving a `Dp` created from `-0.0f` now follow the corresponding floating-point operations. [Dp comparison fix](https://android-review.googlesource.com/#/q/I7dbcfdfc5aed8ce26536adbd990029c5f3e67b18)

### Spacing for overflowing RTL rows (1.11.0-beta02)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

`Row` with `Arrangement.spacedBy` now positions and spaces overflowing children correctly in RTL layouts. [RTL row spacing fix](https://android-review.googlesource.com/#/q/I44e5314948787b0c6bcba0c7a7ddac33a1819e67)

### Sticky headers with pinned items or empty content (1.9.0-beta02 and beta03)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-001`.*

Beta02 fixes sticky headers that failed to stick when a pinned item was present. Beta03 fixes a separate lazy-grid regression triggered by empty header content. [Pinned item fix](https://android-review.googlesource.com/#/q/I9198dc5afb50bb8704113f8ba3aa89b3a652a6ac) · [Empty header fix](https://android-review.googlesource.com/#/q/e3e3400084c77a22c8adc0ba313610f97b6763e8)

### Style state from composable parameters (1.11.0)

*Source: `1.11.0`.*

With the experimental Style API, use `rememberUpdatedStyleState` when initializing a `StyleState` from changing component parameters such as `enabled`.

### Trackpad pinch input (1.12.0-beta01)

*Source: `compose-ui-releases-part-001`.*

Compose reinterprets trackpad pinches as mouse events with scale factors by default. To restore the earlier dispatch behavior, set `ComposeUiFlags.isTrackpadPinchReinterpretationEnabled = false`.

### Unspecified Dp comparisons (1.10.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Relational comparisons with `Dp.Unspecified` return `false`, and `compareTo(Dp.Unspecified)` returns zero. Check for an unspecified dimension explicitly before using it as a bound or sorting it.

### Weighted children that wrap content (1.0.0-beta06)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

A child with `weight(1f, fill = false)` can take less than its allocated space without forcing its `Row` or `Column` to fill the available main-axis space. Set an explicit fill modifier on the parent if it should occupy that space. [Weight measurement change](https://android-review.googlesource.com/#/q/Ied94da682f4cf6ead5b91e06ba08904c1a349b9f)

### WithConstraints receiver (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

The trailing lambda now receives a scope exposing `constraints`, `layoutDirection`, and the four minimum and maximum dimensions in `Dp`. For example, `WithConstraints { Text("Available width: $maxWidth") }` reads the width from the receiver.
