# Semantics, Accessibility, and Testing

- [Autofill and credential semantics](#autofill-and-credential-semantics)
- [Previews and inspection](#previews-and-inspection)
- [Semantics and accessibility](#semantics-and-accessibility)
- [UI testing, scheduling, and input injection](#ui-testing-scheduling-and-input-injection)

## Autofill and credential semantics

### Autofill debug logging defaults off (1.12.0-alpha01)

*Source: `jetpack-compose-1.9.1-compose-ui-releases-part-001`.*

In this alpha, autofill input events are no longer logged by default. Enable logging through `ComposeView.setAutofillDebugEnabled` when debugging autofill. [Logging default change](https://android-review.googlesource.com/#/q/I5b43001bbfabccdf922094bca7c2d6f64b51987f)

### Autofill highlight brush

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Provide `LocalAutofillHighlightBrush` around a field or subtree to customize the highlight shown after successful autofill. [Autofill highlight API](https://android-review.googlesource.com/#/q/I52329ea7905c1a0a2db56caa36f4b9d53f3dd0d9)

```kotlin
CompositionLocalProvider(
    LocalAutofillHighlightBrush provides SolidColor(Color(0x334285F4))
) {
    BasicTextField(state = rememberTextFieldState())
}
```

### Autofill highlight color (1.8)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

Provide a `Color` through `LocalAutofillHighlightColor` around the fields whose successful autofill highlight you want to customize. [Highlight color API](https://android-review.googlesource.com/#/q/I0e05bc47c50ff04a873169ab69dfc79f9ecc0579)

```kotlin
CompositionLocalProvider(LocalAutofillHighlightColor provides Color(0x334285F4)) {
    BasicTextField(state = rememberTextFieldState())
}
```

### Credential Manager text-field semantics

*Source: `1.12.0`.*

On Android API 34 and newer, a text field can participate in Credential Manager autofill by setting the `credentialRequest` semantics property to a `CredentialRequestData` containing the request and its callback.

```kotlin
BasicTextField(
    value = value,
    onValueChange = onValueChange,
    modifier = Modifier.semantics {
        if (Build.VERSION.SDK_INT >= 34) {
            credentialRequest = CredentialRequestData(request, callback)
        }
    }
)
```

### Disabling and observing autofill (1.12)

*Source: `compose-ui-releases-part-001`.*

Set `contentDataType = ContentDataType.None` in a node’s semantics to suppress its Compose autofill events. Use `AutofillManager.AutofillCallback` to observe events after the built-in debug logging hooks were removed.

### Explicit autofill requests (1.8)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

In the 1.8 autofill API, `AutofillManager` is an interface and `requestAutofill` moved outside it. Eligible text fields can also request autofill through the text toolbar. [Manager interface](https://android-review.googlesource.com/#/q/I8491407de5699bf7273b9f88bda11cc438e2fd62) · [Request migration](https://android-review.googlesource.com/#/q/Id1929e5264d1a4a86b937236ee9357529f79fc71) · [Toolbar action](https://android-review.googlesource.com/#/q/Ie6a4c0542737d76d603a925f85c389c81eb49747)

### Long text sent to Android Autofill (1.11.0-alpha03)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Compose truncates overlong text before sending it to the Android Autofill service, so the service can receive a shorter value than the field contains. [Autofill truncation](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.11.0-alpha03)

### Semantic autofill

*Source: `1.8.0`.*

Use Compose UI and Foundation 1.8 or later together for text autofill. Replace legacy autofill nodes with field semantics such as `Modifier.semantics { contentType = ContentType.Username }`, and use `LocalAutofillManager.current?.commit()` to prompt saving credentials at a chosen point in the flow.

### Typed semantic autofill

*Source: `1.10.0`.*

Use `fillableData` and `onFillData` for custom fields in place of the deprecated text-only `onAutofillText` action. `FillableData.createFrom(value)` supports text, toggle values, list indices, and dates in milliseconds.

```kotlin
fun Modifier.autofillDate(dateMillis: Long, onDateChanged: (Long) -> Unit) = semantics {
    fillableData = FillableData.createFrom(dateMillis)
    onFillData { data ->
        onDateChanged(data.dateMillisValue)
        true
    }
}
```

### Untransformed text semantics

*Source: `1.8.0`.*

`SemanticsProperties.InputText` exposes the text field value before output transformation. Autofill saves this input value, which matters when a field displays formatting such as separators.

## Previews and inspection

### Activity APIs in previews (1.0.0-rc01)

*Source: `compose-ui-releases-part-003`.*

`@Preview` provides `LocalActivityResultRegistryOwner` and `LocalOnBackPressedDispatcherOwner`, so composables that register `rememberLauncherForActivityResult()` or `BackHandler` can render in previews.

### Inspection of inline lambda parameters (1.10.0-alpha05)

*Source: `jetpack-compose-1.9.4-compose-ui-releases-part-001`.*

The Compose inspector shows fields for inline parameters in lambdas generated by Kotlin 2.2.20. Earlier builds could omit those fields. [Inspector fix](https://android-review.googlesource.com/#/q/I9855d6dfaccd8127eb658fb2871965a09502c2e9)

### Media query values in previews (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.3-compose-ui-releases-part-001`.*

A `PreviewParameterProvider` can now supply media query values such as `Posture` and `PointerPrecision` without crashing Compose Preview. [Preview parameter fix](https://android-review.googlesource.com/#/q/Ic8f920992acb07e68bde7a4b7038850e73275cc9)

### Modifier properties in inspection tools (1.7.0-alpha03)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Replace the deprecated `Modifier.inspectable` wrapper with an `inspectableProperties()` override on the custom `ModifierNodeElement` that supplies the properties. [Inspection migration](https://android-review.googlesource.com/#/q/Ib323690cdea8d9d4739496b95c6be7909dce7d2f)

### Preview parameter labels

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Override `PreviewParameterProvider.getDisplayName(index)` to label each preview instance with a name derived from its sample data. [Preview labels](https://android-review.googlesource.com/#/q/I19bdfbff9392179ebb9d033bcfb11d124c0f366e)

```kotlin
import androidx.compose.ui.tooling.preview.PreviewParameterProvider

class StatusPreviewParameters : PreviewParameterProvider<String> {
    private val samples = listOf("Draft", "Published")

    override val values = samples.asSequence()

    override fun getDisplayName(index: Int): String = samples[index]
}
```

### Virtual nodes in layout inspection (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

Layout inspection code can read `LayoutInfo.isVirtual` to identify virtual layout nodes. [LayoutInfo property](https://android-review.googlesource.com/#/q/I3e5cdcd0437b1bdb54bb2a12302dcb99421fe218)

### Wrapped previews (1.11–1.12)

*Source: `compose-ui-releases-part-001`.*

Use `@PreviewWrapper` to wrap a preview in custom setup, such as a composition-local provider. From 1.12.0-alpha03, apply that annotation to a multipreview annotation class to share the wrapper across its previews.

## Semantics and accessibility

### Accessibility action labels (1.0.0-alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Pass a `String` label to `AccessibilityAction` or `CustomAccessibilityAction` where code previously supplied a `CharSequence`. `AccessibilityAction` now accepts a null callback. [Action signature change](https://android-review.googlesource.com/#/q/I0dc82f11f78ebe89be161727feed53e1c2390b72)

### Accessibility for inline content (1.7.6)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Accessibility services can discover inline content embedded in text starting in Foundation 1.7.6. [Accessibility fix](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.7.6)

### Accessibility scroll actions and ranges (1.0.0-alpha03)

*Source: `compose-ui-releases-part-004`.*

Remove the forward and backward scroll semantics actions from custom controls. Use the new `steps` field in `AccessibilityRangeInfo` to expose the steps of a discrete range.

### Accessibility scrolling and semantics

*Source: `1.11.0`.*

The Android show-on-screen accessibility action can scroll enclosing nested scrollers to bring a target into view. Accessibility services can also see off-screen children of partially visible merging semantics nodes inside scroll containers, and `TextEntryKey` semantics maps to `AccessibilityNodeInfo.isTextEntryKey`.

### Accessibility semantics names (1.0.0-alpha08 to alpha09)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

In alpha08, rename the `semantics` argument `mergeAllDescendants` to `mergeDescendants`. In alpha09, replace `accessibilityLabel` with `contentDescription` and `accessibilityValue` with `stateDescription`. [Merge argument](https://android-review.googlesource.com/#/q/Ib625016bd3bbe4349c2870ba68ad52d76a0d372a) · [Description properties](https://android-review.googlesource.com/#/q/I250f2d41e139d4838b0b3706f18b56fcc4f515bd)

### Accessible scroll actions (1.0.0-beta05)

*Source: `compose-foundation-releases-part-003`.*

Android accessibility actions for forward, backward, and directional scrolling now move by one screen in the requested direction. Code that needs to scroll to an endpoint can issue an explicit scroll to that position.

### Background color semantics (1.13.0-alpha02)

*Source: `compose-foundation-releases-part-001`.*

`Modifier.background(color)` now exposes its color through the `BackgroundColor` semantics property.

### Collection accessibility semantics (1.0.0-beta06)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Set `collectionInfo` on a custom collection and `collectionItemInfo` on each child so accessibility services can announce the collection size and each item's position. [Collection semantics](https://android-review.googlesource.com/#/q/Id54ef37379e14e41ac52782b40e29de54f95eed0)

```kotlin
Column(Modifier.semantics { collectionInfo = CollectionInfo(rowCount = 1, columnCount = 1) }) {
    BasicText("Result", Modifier.semantics {
        collectionItemInfo = CollectionItemInfo(rowIndex = 0, rowSpan = 1, columnIndex = 0, columnSpan = 1)
    })
}
```

### Custom semantics merging (0.1.0-dev17)

*Source: `compose-ui-releases-part-004`.*

`SemanticsPropertyKey` accepts a `mergePolicy` for `mergeAllDescendants` and defaults to the parent value when present. To take the child's value instead, define `val labelKey = SemanticsPropertyKey<String>("Label", mergePolicy = { _, child -> child })`.

### Dropdown accessibility role (1.4.0)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Set `Modifier.semantics { role = Role.DropdownList }` on a custom dropdown control to get TalkBack focus behavior like an Android `Spinner`. [Dropdown role](https://android-review.googlesource.com/#/q/I177e52da7f2e3c1f9b3d6848bf08a42995b6fb6e)

### Espresso scoping for hybrid UIs

*Source: `1.12.0`.*

Pass an Espresso `ViewInteraction` to `onRootWithViewInteraction` to restrict Compose node queries to the matched View hierarchy. This lets a test target a repeated Compose tag inside a specific View row.

```kotlin
import androidx.compose.ui.test.junit4.onRootWithViewInteraction

val row = onView(allOf(withId(R.id.row), hasDescendant(withText("Item #5"))))
composeTestRule.onRootWithViewInteraction(row)
    .onNodeWithTag("fav_icon")
    .performClick()
```

### Exact matching of raw text input (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Pass `includeInputText = true` to `hasTextExactly` or `assertTextEquals` to include raw input text alongside displayed text in the exact comparison.

### Graphics layer shape semantics flag (1.12.0-alpha01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Remove overrides of the retired `isGraphicsLayerShapeSemanticsEnabled` flag. [Flag cleanup](https://android-review.googlesource.com/#/q/I44be05e25252a75049ff1ac45eb76f27e160cab9)

### Grid keyboard and accessibility traversal (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Keyboard focus and accessibility traversal follow the Grid's visual Z-shaped placement order, even when children are composed in a different order. [Grid traversal](https://android-review.googlesource.com/#/q/I122a8ef9905023f5fc6944dca2f6a72280b85475)

### Hiding merging semantics children (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Use the experimental `AndroidComposeUiFlags.isPropagateHideFromAccessibilityToMergingChildrenEnabled` flag to control whether `hideFromAccessibility` propagates to merging children. [Accessibility flag](https://android-review.googlesource.com/#/q/Ie41ffbb2b8effa431a286ae3a0e35cac94a50b3d)

### IME actions in editor semantics (1.6)

*Source: `compose-ui-releases-part-002`.*

Define a custom editor’s action with `onImeAction` and supply its `ImeAction` there in place of setting the old `imeAction` property separately. Update semantics key references from `SemanticsActions.PerformImeAction` to `SemanticsActions.OnImeAction`.

### IME replacement announcements (1.12.0-beta01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

With the `TextAttribute` overloads of `commitText()` and `setComposingText()`, Android accessibility services can announce whether a suggested replacement is selected on API 37 and later. Earlier Android versions retain their existing spoken feedback. [IME compatibility change](https://android-review.googlesource.com/#/q/I90e3d069dd377326b72516fd1c5a8dc8c4734660)

### Merged text semantics (1.0.0-beta08)

*Source: `compose-foundation-releases-part-003`.*

Read `SemanticsProperties.ContentDescription` and `SemanticsProperties.Text` as lists. Merging preserves the individual descriptions and text values as separate entries, so update custom matchers that expected a single concatenated value.

### Page actions for accessibility (1.4.0-alpha03)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Android exposes the `PageUp`, `PageDown`, `PageLeft`, and `PageRight` semantics actions to accessibility services on API 29 and later. [Page actions](https://android-review.googlesource.com/#/q/Ida4ab069a2c7f8d2fc06bf20555c611f4a360728)

### Pager semantics for accessibility (1.8)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Foundation adds `Role.Carousel` so accessibility services can treat pagers like lists. [Pager semantics](https://android-review.googlesource.com/#/q/Id354b132da03348aaa68da0dd8459d4528438018)

### Progress range semantics (1.0.0-alpha11 to alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

In alpha11, replace `AccessibilityRangeInfo` with `ProgressBarRangeInfo` and `stateDescriptionRange` with `progressBarRangeInfo`. In alpha12, publish `progressBarRangeInfo = ProgressBarRangeInfo.Indeterminate` for progress with no known completion fraction. [Range renames](https://android-review.googlesource.com/#/q/Id31487aa7cbddf4d3d163999afae458cdab4dc8a) · [Indeterminate progress](https://android-review.googlesource.com/#/q/I6fe052ba60861d64f31963507ff11e95f3331d89)

### Querying and waiting for nested semantics (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Use `onDescendants()` to query the entire subtree of a selected semantics node. For polling, migrate to the `waitUntilNodeCount`, `waitUntilAtLeastOneExists`, `waitUntilExactlyOneExists`, and `waitUntilDoesNotExist` overloads that accept `useUnmergedTree` and set it to `true` when the target is exposed only in that tree.

### Removing a semantics property (1.7.0-alpha02)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Use the semantics receiver's `unset()` to remove an individual property added in the same modifier chain. [Semantics property removal](https://android-review.googlesource.com/#/q/I8c583e571956d1501f4df7312a4c60edae0a1bc0)

### Resolved alpha in semantics (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

`SemanticsProperties` exposes the resolved alpha of a layout node for tests, accounting for the opacity of its ancestors.

### Scroll range semantics (1.0.0-alpha11 to alpha12)

*Source: `compose-foundation-releases-part-003`.*

Replace `AccessibilityScrollState` with `ScrollAxisRange` and set `horizontalScrollAxisRange` or `verticalScrollAxisRange`. In alpha12, pass lambdas for the current and maximum values, as in `Modifier.semantics { verticalScrollAxisRange = ScrollAxisRange({ state.value.toFloat() }, { state.maxValue.toFloat() }) }`.

### Scroll viewport length in accessibility (1.7.0-alpha04)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Expose `SemanticsActions.GetScrollViewportLength` on a custom scroll container to report its visible scroll extent to accessibility services. Foundation scrollable lists implement this action. [Viewport action](https://android-review.googlesource.com/#/q/Ic5fa297df4613636529e12037a0b7d03bcacc534)

### Semantics bounds and accessibility extras

*Source: `1.9.0`.*

Custom `SemanticsModifierNode` implementations can set `isImportantForBounds` to `false` to exclude that node from semantics bounds calculations. Use the Android-specific `SemanticsPropertyKey` factory to expose properties through `AccessibilityNodeInfo.getExtras()`.

### Semantics processing on a view’s handler (1.11.0-beta01)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

Compose schedules Android semantics processing on the host view’s `handler`. Semantics updates can run on that handler when the view uses a non-main looper. [Semantics dispatch change](https://android-review.googlesource.com/#/q/I671c3184af463668f930d8696fd1dad8733c2ebe)

### Semantics tree structure

*Source: `1.9.0`.*

`background`, `border`, and `graphicsLayer` can add semantics nodes, so tests using `onChild`, `onParent`, or `onSibling` can reach a different node. Locate the target by its own `testTag` or use a matcher such as `onNode(hasAnyAncestor(hasText("ancestor")) and hasText("target"))`.

### Single-value semantics

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004` (2020-07-22).*

Set single-value semantics properties by calling them, as in `Modifier.semantics { hidden() }`. This replaces the earlier `hidden = true` assignment.

### TalkBack focus indicator after resuming (1.9.0-alpha04)

*Source: `jetpack-compose-1.9.1-compose-ui-releases-part-001`.*

When TalkBack is enabled while a Compose app is in the background, the focus indicator now draws after returning to the app. [Focus indicator fix](https://android-review.googlesource.com/#/q/Ifd12a124dc56036a06136583a75fb142a76de3d3)

### TalkBack order in merged traversal groups (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Compose updates TalkBack navigation order within merged traversal groups. Set `AndroidComposeUiFlags.isTraversalGroupSortingEnabled = false` to restore the previous order if a screen depends on it. [Traversal sorting change](https://android-review.googlesource.com/#/q/I5ae095f25b46bf51f8eee0bb6b431a59650b6229)

### TalkBack traversal order (1.5.0)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Migrate the `isContainer` semantics property to `isTraversalGroup`. Set `Modifier.semantics { traversalIndex = -1f }` on a member that should be visited before siblings with larger traversal indices. [Traversal groups](https://android-review.googlesource.com/#/q/I121f64d7e7be332c41a1fbf10a70ef1ec14ce0dc) · [Traversal index](https://android-review.googlesource.com/#/q/I9a81b4acf33c355c1142e28e6fd94788f7937cec)

### Text colors in Android accessibility (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Android accessibility services inspecting a `Text` composable can now read its text colors from `AccessibilityNodeInfo.ExtraRenderingInfo`. [Text rendering info](https://android-review.googlesource.com/#/q/I11c9428b30d35780735514f15847a9aa33c92fad)

### Text edits through semantics (1.4.0-rc01)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`BasicTextField` now applies the `SetText` semantics action through the same buffer update path as IME input. `performTextClearance`, `performTextReplacement`, and `performTextSelection` use semantics actions, so a custom editor needs to expose the corresponding actions for those test helpers. [Text semantics and test changes](https://android-review.googlesource.com/#/q/I0807d73975224ac5bf02fc232c1ab615f76c1c7d)

### Text field character limits in accessibility (1.7.0-alpha03)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Publish the enforced character limit of a custom text field with `Modifier.semantics { maxTextLength = 140 }` so accessibility services can read it. [Maximum text length](https://android-review.googlesource.com/#/q/I24d9f6b2aa6f1e94b67847464314480dd80e8245)

### Text field hints in accessibility (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Set the `hintText` semantics property for a custom text field’s hint. Android exposes it through `AccessibilityNodeInfo.hintText`.

### Text translation semantics (1.6.0)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Update translation integrations from `OriginalText` to `TextSubstitution`. Compose exposes translation through semantics properties and actions. [Translation semantics](https://android-review.googlesource.com/#/q/I4a6bc0e167389b8604135d05fbcae7b3cebab0d1) · [Substitution rename](https://android-review.googlesource.com/#/q/Ifa5a8d6a2efd776c384642d9148dbf40b23eb6e3)

### Toggle state accessibility events (1.11.0-alpha05)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Android accessibility services receive `CONTENT_CHANGE_TYPE_CHECKED` when Compose's toggleable semantics property changes. [Checked state events](https://android-review.googlesource.com/#/q/I6ac64bd51c781e596678ed33546de8a4dd1ddb31)

## UI testing, scheduling, and input injection

### Accessibility test dependencies

*Source: `1.8.0`.*

For `enableAccessibilityChecks()`, add `androidx.compose.ui:ui-test-junit4-accessibility` when calling it on a test rule, or `androidx.compose.ui:ui-test-accessibility` when using `ComposeUiTest` directly. Migrate accessibility checks that used the removed experimental `GlobalAssertions` API to `enableAccessibilityChecks()`.

### Accessibility visibility assertions

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Use `isHiddenFromAccessibility()` in UI tests, for example `composeRule.onNodeWithTag("decorative").assert(isHiddenFromAccessibility())`. Remove uses of the alpha02 `isInHiddenAccessibilitySubtree()` matcher, which was removed in alpha03. [New matchers](https://android-review.googlesource.com/#/q/I9f5a1e1b68eead720c37a1eaed91777e00cd5a0c) · [Matcher removal](https://android-review.googlesource.com/#/q/I4476c0328a3f9584b49baa9c313052edb632962a)

### Animation clock controls in UI tests (1.0.0-alpha06 to 1.0.0-alpha08)

*Source: `compose-animation-releases-part-002`.*

`ComposeTestRule` enables transitions in alpha06 and drops the option to enable a blinking cursor. In alpha08, `TestAnimationClock` and its time controls become experimental.

### Combining input modalities in tests (1.1.0-beta03)

*Source: `compose-ui-releases-part-003`.*

Use the `touch { … }` and `mouse { … }` receiver blocks inside `performMultiModalInput` in place of `MultiModalInjectionScope.Touch` and `.Mouse`. Remove calls to `InjectionScope.flush()` and `dispose()`, since `perform*Input` now dispatches queued events and closes the scope at the end.

### Compose UI test configuration (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Migrate the v2 `create*ComposeRule`, `run*ComposeUiTest`, and `AndroidComposeUiTestEnvironment` overloads that take individual options to `ComposeUiTestConfig` from `androidx.compose.ui.test`. Calls that use the default configuration start each Android test in `InputMode.Touch`, so set `inputMode` explicitly for tests that expect keyboard focus.

```kotlin
import androidx.compose.ui.input.InputMode
import androidx.compose.ui.test.ComposeUiTestConfig
import androidx.compose.ui.test.junit4.v2.createComposeRule

val composeRule = createComposeRule(ComposeUiTestConfig(inputMode = InputMode.Keyboard))
```

### Compose UI testing v2

*Source: `1.11.0`.*

Import `create*ComposeRule` from `androidx.compose.ui.test.junit4.v2` or `run*ComposeUiTest` from `androidx.compose.ui.test.v2`. These entry points default to `StandardTestDispatcher`, so use the shared `TestCoroutineScheduler` to run queued work before assertions that depend on it.

### Compose UI tests on Robolectric (1.0.0-beta09)

*Source: `compose-ui-releases-part-003`.*

This release adds Robolectric support for Compose tests with limited rendering. Keep bitmap creation, `captureToImage()`, font measurement assertions, and `waitUntil { … }` calls that need main-thread progress on an Android device or emulator for this version.

### Compose test rule types (1.0.0-alpha11)

*Source: `compose-foundation-releases-part-003`.*

Use `ComposeContentTestRule` when a helper calls `setContent`. Use `createEmptyComposeRule()` when the test launches its own activity, for example through `ActivityScenario.launch`.

### Compose test scheduling

*Source: `1.10.0`.*

Pass `effectContext = StandardTestDispatcher()` to `createComposeRule`, `createAndroidComposeRule`, `createEmptyComposeRule`, or `runComposeUiTest` to queue effects on the test scheduler. Call `mainClock.runCurrent()` to run tasks due at the current virtual time. The rule overloads are stable and default to `EmptyCoroutineContext`, which uses the usual unconfined dispatcher.

### Configuration overrides in UI tests (1.7)

*Source: `compose-ui-releases-part-002`.*

Wrap content under test with `DeviceConfigurationOverride` to vary its available size, locale, layout direction, font scale, or theme. For example, `DeviceConfigurationOverride(DeviceConfigurationOverride.FontScale(1.5f)) { Text("Label") }` exercises enlarged text within the test content.

### Cursor rendering in tests (1.8)

*Source: `compose-foundation-releases-part-001`.*

Provide `false` for `LocalCursorBlinkEnabled` when text-field cursor drawing would affect a screenshot test.

```kotlin
CompositionLocalProvider(LocalCursorBlinkEnabled provides false) {
    BasicTextField(value = "Draft", onValueChange = {})
}
```

### Custom accessibility actions in UI tests (1.7.0-beta01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

Replace `performCustomAccessibilityActionLabelled` with `performCustomAccessibilityActionWithLabel` for an exact label and `performCustomAccessibilityActionWhere` with `performCustomAccessibilityActionWithLabelMatching` for a label predicate. [Test helper renames](https://android-review.googlesource.com/#/q/I5387fb9656bffdc8d6f08991ccf90d4b2d40a1e7)

### Custom test idling strategy (1.0.0-beta09)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Test frameworks can call `AndroidComposeTestRule.setIdlingStrategyFactory()` before the test starts to supply their own strategy for waiting for Compose to become idle. [Test idling strategy](https://android-review.googlesource.com/#/q/I608fa541ffd0bfff6b847e873843df0701425529)

### Default pointer in touch tests (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

For a single-pointer touch test, omit the pointer ID when updating the position with `updatePointerBy(delta = Offset(20f, 0f))`. [Default pointer ID](https://android-review.googlesource.com/#/q/I99f30e8b64425f544fac51c24a641a52b3b523d8)

### Final scroll position in UI tests (1.9.0-beta01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

`performScrollToNode` now reaches targets it previously missed, and it can leave the container at a different offset. Check screenshot baselines and assertions that assume an exact final scroll position after this action. [Scroll-to-node change](https://android-review.googlesource.com/#/q/I2c8a1ac37b4f14814f65697d397091749129caca)

### Focus for text-input test actions (1.5.0-alpha02)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

`performTextInput` and related actions require an enabled field and request focus through semantics. If a custom editor relies on a click handler to gain focus, expose a focus action or focus the editor explicitly before typing. [Focus request](https://android-review.googlesource.com/#/q/I6ed05394845155b1a7335e341ed3548a322f04f5) · [Enabled requirement](https://android-review.googlesource.com/#/q/Iab328b75f5705a7b26778bc47998c13a0549c49c)

### Geometry assertion tolerance (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Pass `tolerance` to size, touch-size, and root-position assertions such as `assertWidthIsEqualTo` and `assertPositionInRootIsEqualTo` when comparing measurements across densities.

### Idling resource imports (1.12.0-alpha03)

*Source: `compose-ui-releases-part-001`.*

`registerIdlingResource` and `unregisterIdlingResource` moved to extension functions. Import the extensions when migrating calls that previously resolved as members.

### Indexed scrolling in tests (1.0.0-beta06)

*Source: `compose-foundation-releases-part-003`.*

Use `performScrollToIndex(index)` or `performScrollToKey(key)` on the lazy container's `SemanticsNodeInteraction`. The container exposes `SemanticsActions.ScrollToIndex` for the scroll itself and `SemanticsProperties.IndexForKey` for resolving stable keys to indices.

### Indirect touch events in cross-module tests (1.9.0-beta01)

*Source: `jetpack-compose-1.9.0-compose-ui-releases-part-001`.*

Tests in a separate module can construct an `IndirectTouchEvent` to exercise indirect touch handling. [Test event construction](https://android-review.googlesource.com/#/q/I22e4caba5d68a869f5c63a715f517cae659e9e79)

### Infinite animations in tests (1.0.0-alpha12)

*Source: `compose-animation-releases-part-002`.*

`Animation.isInfinite` and `VectorizedAnimationSpec.isInfinite` let animation runners identify work that will never finish on its own. `ComposeTestRule` installs the `InfiniteAnimationPolicy` coroutine context element so it can intercept infinite animations during tests and avoid waiting for them indefinitely.

### Input and UI mode overrides in tests

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

`DeviceConfigurationOverride` can set keyboard type and visibility, navigation type and visibility, touchscreen configuration, and UI mode type for the content under test. [Configuration overrides](https://android-review.googlesource.com/#/q/I282f0e65200637c02636d6e385d8ca4fde97b974)

### Internal testing hooks (1.0.0-alpha04)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Remove direct references to `rootAnimationClockFactory`, `transitionsEnabled`, `blinkingCursorEnabled`, and `textInputServiceFactory` when upgrading. These hooks became internal. [Testing API visibility](https://android-review.googlesource.com/#/q/I554ebefac18b216d51e387e5fd1c3a735fde9500)

### JUnit 4 retries (1.12.0-beta01)

*Source: `compose-ui-releases-part-001`.*

Standard JUnit 4 retry rules now work with `AndroidComposeTestRule`. Each attempt gets a fresh test environment and coroutine scope.

### JUnit 4 test module (1.0.0-alpha07 to alpha08)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Use the new `ui-test-junit4` artifact for JUnit 4 Compose tests and migrate `androidx.ui.test` imports to `androidx.compose.ui.test`. Alpha08 removes the old `ui-test` module and its stubs. [JUnit module](https://android-review.googlesource.com/#/q/Ib91f8a6792d8852427cc0dff99a40086c00b8ce4) · [Test package move](https://android-review.googlesource.com/#/q/I9ffdb165d49e8d136b58cc4e32599a4a1d5b169e) · [Old module removal](https://android-review.googlesource.com/#/q/I3a7cbbe376d0542955983fb09afd2dc37be7647e)

### Layout and draw failures in UI tests (1.9.0-alpha01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

Compose UI tests can report uncaught exceptions from composable layout or drawing as test failures without crashing the runner and ending the suite. [Test failure reporting](https://android-review.googlesource.com/#/q/I9928b954c197d7295faeea252cf87733d092ed17)

### Layout passes while UI tests advance to idle (1.4)

*Source: `compose-ui-releases-part-002`.*

Android Compose UI tests now lay out each frame while advancing to idle, including inside `waitForIdle()`. Control frame advancement explicitly when asserting intermediate layout animation positions.

### Long screenshots in scroll containers (1.7.0-alpha06 to alpha07)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Alpha06 adds Android scroll capture for Compose scroll containers behind `ComposeFeatureFlag_LongScreenshotsEnabled`. Alpha07 removes the opt-in flag and fixes sticky header rendering in long screenshots of `LazyColumn`. [Scroll capture](https://android-review.googlesource.com/#/q/I2b0552d34c530b127d64ac58f48a0fa399b3edde) · [Flag removal](https://android-review.googlesource.com/#/q/I28648d10fcd1293913a289ea21e64611248693a6) · [Sticky headers](https://android-review.googlesource.com/#/q/I8d239dddc5301c16a76b348edfab482adcdd157d)

### Main-thread semantics click callbacks (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Semantics click callbacks must now run on the Android main thread. If a UI test invokes the callback directly, invoke it inside `composeRule.runOnIdle`. [Click callback change](https://android-review.googlesource.com/#/q/I78f6551c0d99aac4a51b708a9c40b99062c765f3)

### Main-thread test synchronization (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Compose test actions, assertions, and synchronization calls such as `waitForIdle()` and `runOnIdle()` can now run from main-thread callbacks.

### Manual frame-clock tests (1.0.0-alpha02)

*Source: `compose-animation-releases-part-002`.*

Use `runWithManualClock` in place of `runBlocking` when a test needs a `ManualFrameClock`. Advance it on `TestUiDispatcher.Main` and inspect `hasAwaiters` to see whether a coroutine is waiting for another frame.

```kotlin
@Test
fun advancesFrameClock() = runWithManualClock { clock ->
    withContext(TestUiDispatcher.Main) {
        clock.advanceClock(1000L)
    }
}
```

### Manual synchronization in UI tests (1.12)

*Source: `compose-ui-releases-part-001`.*

Use `hasPendingWork()` to check for work without waiting or advancing the clock. Use `runWhenIdle` or its suspending counterpart `awaitAndRunWhenIdle` to synchronize once before a block of operations, or `runWithoutImplicitWait` when the test controls synchronization itself.

### Matching editable text in tests (1.0.0-alpha12)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

`hasText()` now matches both the field's input and its label, hint, or placeholder. Match the `EditableText` semantics property to target the input specifically. [Text matcher change](https://android-review.googlesource.com/#/q/Iab8030e3c98f05bd6f0ffaf203b8c15acab513bb) · [Editable text semantics](https://android-review.googlesource.com/#/q/I8e07ab8a8f29d5c2a31fb1c979e099303083a38f)

```kotlin
onNode(SemanticsMatcher.expectValue(SemanticsProperties.EditableText, AnnotatedString("Alice")))
```

### Mouse buttons in UI tests (1.7.0-alpha08)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

`MouseInjectionScope` accepts a `button` argument on `click()`, `doubleClick()`, `tripleClick()`, and `longClick()`. Each defaults to `MouseButton.Primary`. [Mouse injection API change](https://android-review.googlesource.com/#/q/I31a23e6819a82b5513db3731dce3bf8cd7587d69)

```kotlin
composeRule.onNodeWithTag("file").performMouseInput {
    click(button = MouseButton.Secondary)
}
```

### Partial gestures in tests (0.1.0-dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Replace `SemanticsNodeInteraction.performPartialGesture` with `performGesture` when migrating legacy gesture tests. [Gesture API removal](https://android-review.googlesource.com/#/q/Id9b628ebe475c8a067118320b26a7b2461e98129)

### Read-only text semantics and tests (1.7)

*Source: `compose-foundation-releases-part-002`.*

`SemanticsProperties.IsEditable` is a Boolean that text fields always report, including for read-only fields. Test calls to `performTextInput`, `performTextReplacement`, and `performTextClearance` now fail with an assertion error on read-only fields.

### Rule-free UI tests (1.2.0-beta01)

*Source: `compose-ui-releases-part-003`.*

Opt in to `ExperimentalTestApi` and use `runComposeUiTest { … }` for a test without a JUnit rule, or `runAndroidComposeUiTest { … }` when the test needs the Android activity. In this beta, helpers defined as extensions on `ComposeUiTest` are unavailable on `ComposeTestRule` and `ComposeContentTestRule`.

### Screenshot capture and redraw timeout (1.12–1.13)

*Source: `compose-ui-releases-part-001`.*

In 1.12, `captureToImage()` can capture a popup or dialog together with its anchor in a single bitmap. In 1.13.0-alpha01 it accepts `timeoutMillis` for redraws, defaulting to 2,000 milliseconds.

### Semantics IDs in tests

*Source: `1.8.0`.*

Replace `interaction.semanticsId()` with `interaction.fetchSemanticsNode().id`.

### Stable Compose UI test APIs (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

`ComposeUiTest`, `ComposeTestRule`, and the `waitUntil` variants are stable. Remove opt-ins that were needed only for these APIs. [Test API stabilization](https://android-review.googlesource.com/#/q/Iaec777f6d138a876a9e94c96537081c52a10257d)

### Stable keyboard and rotary test input (1.11.0-alpha02)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

`MultiModalInjectionScope`, `performKeyInput`, `performRotaryScrollInput`, and the underlying key and rotary injection APIs no longer require experimental opt-in. [Input API stabilization](https://android-review.googlesource.com/#/q/Ie8bbc60afddb304113b0e9c35d1a39f010c242df)

### State restoration tests

*Source: `1.10.0`.*

`StateRestorationTester` always uses platform state encoding. Savers tested on Android must produce values that can be parcelled, just as they must for app state restoration.

### Stylus hover in UI tests (1.11.0-alpha03)

*Source: `jetpack-compose-1.8.2-compose-ui-releases-part-001`.*

Compose UI tests now dispatch injected stylus hover events correctly, so tests can observe hover behavior triggered by a stylus. [Stylus hover dispatch](https://android.googlesource.com/platform/frameworks/support/+/9ca9bc91f311069bbaf6f591d65ad8fb5943b8b6)

### Suspending Compose UI tests

*Source: `1.9.0`.*

The experimental `runComposeUiTest` now accepts a suspend test block, so suspending calls can run within that block.

### TalkBack touch exploration hit testing (1.11.0-beta01)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

The `isSkipNonImportantSemanticsNodesHitTestEnabled` flag controls whether semantics hit testing skips non-important nodes during TalkBack touch exploration. [Semantics hit testing](https://android-review.googlesource.com/#/q/I2933f69e8eb092c4707d4f03b7344af754b8ebac)

### Temporary input-mode override for device tests (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Set `AndroidComposeUiTestFlags.isInputModeSetForDeviceTests = false` to temporarily preserve the device’s existing input mode at the start of each test while migrating a suite. [Input mode flag](https://android-review.googlesource.com/#/q/Idc4ddba595fdc7cfc86e382bff45e20e812f6f0a)

### Test activity theme

*Source: `1.8.0`.*

The activity supplied by `ui-test-manifest` now uses `Theme.Material.Light.NoActionBar`. For a custom theme with `ComposeContentTestRule.setContent`, remove that dependency and declare `ComponentActivity` with your theme in the test app's manifest.

### Test failure handling (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Use `TestFailurePolicy` and `TestFailureHandler` with `ComposeUiTestConfig` to handle test failures and access the context for failure artifacts.

### Test frame callback ordering

*Source: `compose-animation-releases-part-001`.*

Since Compose 1.4, a Compose test rule runs all `withFrameNanos` callbacks before resuming the suspended callers, matching normal Compose frame behavior. Put work that must run during the frame inside the callback, or use `TestMonotonicFrameClock(onPerformTraversals = …)` to run a traversal between the callbacks and resumption.

### Test queries and actions (0.1.0-dev15 to 1.0.0-alpha03)

*Source: `compose-ui-releases-part-004`.*

In dev15, migrate `findXYZ` to `onNodeXYZ`, `doXYZ` to `performXYZ`, and `runOnIdleCompose` to `runOnIdle`. In alpha03, switch from global finders to calls on `ComposeTestRule`, such as `composeTestRule.onNodeWithTag("details").performClick()`, and move `createAndroidComposeRule` and `AndroidInputDispatcher` imports from `androidx.ui.test.android` to `androidx.ui.test`.

### Testing transformed text selection

*Source: `1.9.0`.*

`performTextInputSelection` is stable. Pass `relativeToOriginal = true` to use offsets in the original text, or `false` to use offsets in the displayed text.

### Timing injected gestures (1.1.0-alpha02 to alpha06)

*Source: `compose-ui-releases-part-003`.*

Injected gestures initialize event time from `MainTestClock`. In alpha06, the default interval between events becomes 16 ms, and touch and mouse helpers derive long-press and double-tap durations from `InjectionScope.viewConfiguration`.

### Trackpad testing

*Source: `1.11.0`.*

Use `SemanticsNodeInteraction.performTrackpadInput` or `MultiModalInjectionScope.trackpad` to inject trackpad gestures. Set `delayMillis` on `panEnd` or `scaleEnd` to control when the ending event is sent.

### UI test idle exception handling (1.1.0-beta04)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

`ComposeNotIdleException` now extends `Exception`. A generic `catch (e: Exception)` around a test action can catch idle timeouts after upgrading. [Exception hierarchy change](https://android-review.googlesource.com/#/q/I9c217e174dbdeb96ef97ebcf840ef300a4dd9276)

### Unused semantics finder results (1.10.0-alpha01)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

Semantics node finders and selectors are annotated with `@CheckResult`. Use the returned interaction in an assertion or action when the test needs to verify or exercise the match. [Finder and selector annotations](https://android-review.googlesource.com/#/q/I6f86e14a50de6cc72d71b5872fad78bda7706072)

### Updating pointer positions in tests (1.1.0-alpha04)

*Source: `compose-ui-releases-part-003`.*

Migrate from `performGesture` to `performTouchInput` and rename `movePointerTo` and `movePointerBy` to `updatePointerTo` and `updatePointerBy`. After a position update without `move()`, `down()` emits a move at the current event time, while `up()` carries the changed positions in the release event itself.

### Vertical mouse-wheel injection (1.2.0-beta01)

*Source: `compose-ui-releases-part-003`.*

On Android, positive vertical `MouseInjectionScope.scroll` deltas now scroll down. Flip the sign in tests that relied on the earlier direction.

### Visibility assertions in UI tests (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

`SemanticsNodeInteraction.isDisplayed()` and `isNotDisplayed()` now have `@CheckResult`. Use `assertIsDisplayed()` or `assertIsNotDisplayed()` to fail a test on a visibility mismatch, and use the Boolean queries when visibility drives branching. [Result annotation](https://android-review.googlesource.com/#/q/I1b447087e19fde4f9a64dd462e68bb21d14d463a)
