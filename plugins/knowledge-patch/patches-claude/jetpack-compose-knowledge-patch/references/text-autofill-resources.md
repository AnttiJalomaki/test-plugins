# Text, Autofill, and Resources

Use the version labels in headings and prose to scope each migration. Source identifiers are attributions.

## Autofill and credentials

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

### Credential Manager text-field semantics (1.12.0)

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

### Semantic autofill (1.8.0)

*Source: `1.8.0`.*

Use Compose UI and Foundation 1.8 or later together for text autofill. Replace legacy autofill nodes with field semantics such as `Modifier.semantics { contentType = ContentType.Username }`, and use `LocalAutofillManager.current?.commit()` to prompt saving credentials at a chosen point in the flow.

### Typed semantic autofill (1.10.0)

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

## Editing, transformations, and IME integration

### Android keyboard types (1.12.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

`KeyboardOptions.keyboardType` can now request Android keyboard types for date, time, date and time, and signed decimal input.

### Custom platform text input (1.6–1.7)

*Source: `compose-foundation-releases-part-002`.*

Use `PlatformTextInputModifierNode.establishTextInputSession` when migrating an editor from `TextInputService` or `LocalTextInputService`. Use `InterceptPlatformTextInput` to intercept IME requests in low-level editor tests, replacing the prerelease `PlatformTextInputTestOverride`.

### Deleting text with an output transformation

*Source: `jetpack-compose-1.10.5-compose-foundation-releases-part-001`.*

Foundation 1.10.5 fixes an `IndexOutOfBoundsException` that could occur when deleting text in a `BasicTextField` configured with an `OutputTransformation`. [Release note fix](https://android-review.googlesource.com/#/q/I20ee17de095ffb2c598267bd7b1450651d2ce1f1)

### Directional keys in state-based text fields (1.9.0-beta02)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-001`.*

Directional keys on affected hardware keyboards and TV remotes now move the cursor within the field. Earlier builds could move focus to another composable during editing. [D-pad navigation fix](https://android-review.googlesource.com/#/q/Ie1922b03e8ec24a0b0d35995e407a3bcd09400a0)

### Duplicate input with output transformations (1.11.0-beta01)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

`BasicTextField` fixes duplicate character insertion that could occur with some IMEs when an `OutputTransformation` was active. [IME insertion fix](https://android-review.googlesource.com/#/q/I9fdc0a0b7e74197b0141c49bb8750d59d8b956d3)

### IME extracted-text updates (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

`BasicTextField` now sends extracted-text updates when the IME requests them. [Extracted text fix](https://android-review.googlesource.com/#/q/I746fad07c1c04e6a8a4dc11bcd2973982760c0e4)

### IME options and actions (1.7)

*Source: `compose-foundation-releases-part-002`.*

Migrate `autoCorrect` to nullable `autoCorrectEnabled` and use `showKeyboardOnFocus` to control whether focus alone requests the keyboard in a state-based field. Chained `InputTransformation`s merge keyboard options field by field, and `BasicTextField(state)` and `BasicSecureTextField` use `onKeyboardAction` with a `KeyboardActionHandler` that receives the default action as a callback.

### Keyboard after toggling read-only mode (1.5.1)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

A focused read-only field keeps the software keyboard closed. Changing `readOnly` to `false` while the field is still focused can open the keyboard without a second focus request. [Keyboard behavior fix](https://android-review.googlesource.com/#/q/I34a19a80d8f44b10f23db0ca0dd7b43b69311c7c)

### Language hints for the IME (1.7.0-alpha04 to alpha07)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Pass `KeyboardOptions(hintLocales = LocaleList("fr-FR"))` to suggest a preferred language to the keyboard. In alpha07, use `LocaleList.Empty` when supplying an empty list to the now non-null `ImeOptions.hintLocales`. [Non-null IME locale list](https://android-review.googlesource.com/#/q/Ic5bc4e784d61b40ebc69778758515eb240c01e20)

### Material and Foundation text fields (0.1.0-dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Migrate Material `FilledTextField` calls to Material `TextField`. Migrate calls to the old Foundation `TextField` to `BaseTextField` to retain the Foundation component. [Text field renames](https://android-review.googlesource.com/#/q/Ia62420a7a2231c02b6874a9a2867bf786a397ed3)

### Private Android IME options (1.6)

*Source: `compose-ui-releases-part-002`.*

`PlatformImeOptions` is a concrete class. Pass `KeyboardOptions(platformImeOptions = PlatformImeOptions(privateImeOptions = "example.option"))` to send a private option string to the Android IME.

### Resizing a state-based text field (1.9)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

The `BasicTextField(state = ...)` overload keeps the cursor scrolled into view when the field changes size. [Cursor visibility on resize](https://android-review.googlesource.com/#/q/I0eb41276b627d49889d3aedb11b58ba4d2ec0b74)

### Rich content in text fields (1.7)

*Source: `compose-foundation-releases-part-002`.*

Use `Modifier.contentReceiver` on a state-based text field to handle rich content from the IME or clipboard paste. Inspect the received media type and return the unhandled items so the field or a parent can process them.

```kotlin
val receiveImages = Modifier.contentReceiver { content ->
    if (content.hasMediaType(MediaType.Image)) {
        content.consume { item -> item.uri?.let(onImageUri) ?: false }
    } else {
        content
    }
}
```

### Secure text fields (1.9.0)

*Source: `1.9.0`.*

`TextObfuscationMode.RevealLastTyped` honors Android's `TEXT_SHOW_PASSWORD` setting. `BasicSecureTextField` also accepts a hoisted `ScrollState` for its internal field.

### Stable platform text input interception (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Remove experimental opt-ins used solely for `InterceptPlatformTextInput` or `PlatformTextInputInterceptor`. [Text input API stabilization](https://android-review.googlesource.com/#/q/Id27842e2858644a33822066cda0c05cfd62fa017)

### State-based input transformations (1.7)

*Source: `compose-foundation-releases-part-002`.*

Implement `InputTransformation.transformInput` with `TextFieldBuffer` as its receiver and read `originalText` and `originalSelection` there. To replace the prerelease `valueAsFlow()` API, observe the state with `snapshotFlow { state.text to state.selection }`.

### Stylus handwriting joins and splits (1.7.0-alpha07)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

`BasicTextField` handles the `JoinOrSplit` handwriting gesture. `ViewConfiguration` exposes the line margin used for handwriting gestures. [Handwriting gesture support](https://android-review.googlesource.com/#/q/Ie6e13b41cc82da1fd3c9ecc7ac34c3ff88dfa235)

### Text field composition ranges (1.0.0-alpha08)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Supply the IME composition range when creating a `TextFieldValue` because `composition` becomes read-only. The type now accepts invalid selection ranges without raising the previous exception. [TextFieldValue change](https://android-review.googlesource.com/#/q/I4a67592c05ab384ad5614cccf50ad6e79be52b55)

### Text field decorators that omit the inner field (1.8.1)

*Source: `jetpack-compose-1.8.1-compose-foundation-releases-part-001`.*

`BasicTextField` no longer crashes when its `TextFieldDecorator` skips calling `innerTextField`, such as when a conditional branch hides the editor. [Decorator crash fix](https://android-review.googlesource.com/#/q/I2638c2cffea1ac5f4bd8ce105cdfc79a2503f0ab)

### Text field style restoration (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

`TextFieldState` now saves and restores text styling. `AnnotatedString.Annotation.Saver` is also public for saving an annotation independently.

### Text input edit commands (1.0.0-alpha10)

*Source: `compose-foundation-releases-part-003`.*

Replace `EditOperation` with `EditCommand`, append `Command` to concrete operation names, and call `applyTo` in place of `process`. Rename `InputEventListener` to `InputEventCallback`.

### Text rendered during transforms (1.4.0-alpha04)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Use `TextStyle(textMotion = TextMotion.Animated)` for text that will be scaled, translated, or rotated during an animation. The default motion policy is `TextMotion.Static`. [Text motion API](https://android-review.googlesource.com/#/q/I24dd75e606184220ed3eebc3c80f84d5c977c14c)

### Text-field height calculation (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

The `isBasicTextFieldHeighInLinesOptimizationEnabled` flag defaults to enabled. Set it to `false` to test the previous height calculation if a field with minimum or maximum line limits changes size after upgrading. [Height calculation flag](https://android-review.googlesource.com/#/q/Idffaeae4572fb2a657968561ea27357ab3a3ace4)

### Text-field observer registration (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Provide a background executor through `LocalTextFieldContentObserverRegistrationExecutor` to move a text field's implicit Android `ContentObserver` registration to a background thread. [Observer executor](https://android-review.googlesource.com/#/q/Ib4fa6b39ec15bea7f6e2a425600bc62f6c709ad5)

### Text-field value migration (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Migrate `androidx.ui.foundation.TextFieldValue` and `androidx.ui.input.EditorValue` to `androidx.ui.input.TextFieldValue`. The `TextField`, `FilledTextField`, and `CoreTextField` overloads taking the old types are deprecated.

### Transliteration suggestions (1.11.0)

*Source: `1.11.0`.*

Use `InputTextSuggestionState` to distinguish transliteration states when replacement suggestions are available. `TextCompositionRange` tracks the composing text, with `null` indicating there is no active composition.

### Undo for programmatic text edits (1.9.0)

*Source: `1.9.0`.*

Each `TextFieldState.edit { ... }` now creates a standalone undo entry. Call `state.undoState.clearHistory()` after the edit if it should also reset the undo stack.

### Untransformed text semantics (1.8.0)

*Source: `1.8.0`.*

`SemanticsProperties.InputText` exposes the text field value before output transformation. Autofill saves this input value, which matters when a field displays formatting such as separators.

### Visual transformations and offset mappings (1.0.0-alpha10 to alpha11)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Rename `OffsetMap` to `OffsetMapping` and `identityOffsetMap` to `OffsetMapping.Identity`. Alpha11 makes `VisualTransformation` a functional interface and renames `TransformedText.transformedText` to `text`. [Offset mapping migration](https://android-review.googlesource.com/#/q/I0bdf3e90ac4a1d8e6e2a3c5762f51016561f2da8) · [Functional interface](https://android-review.googlesource.com/#/q/I3bba482675b65f234f5d46676f1e70853b21c051) · [Transformed text change](https://android-review.googlesource.com/#/q/Ie672ad03d475ce6a9bf21b8c74a431592b01040b)

```kotlin
val unchanged = VisualTransformation { input -> TransformedText(input, OffsetMapping.Identity) }
```

## Fonts and resources

### Android system font weights (1.2.0-alpha08)

*Source: `compose-ui-releases-part-003`.*

`FontFamily.SansSerif` uses available system weights on Android API 21–28, where it previously supported only weights 400 and 700. For example, `FontWeight.Medium` can now resolve to the system medium face on those versions.

### Device-installed fonts in a fallback chain (1.2.0-alpha07)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Use `Font(DeviceFontFamilyName("sans-serif-condensed"))` in a `FontFamily` to try an Android system-installed font by name as part of font fallback. [Device font descriptor](https://android-review.googlesource.com/#/q/I30468e48564fb9891e17cbee8bdb4026df0daf89)

### Downloadable fonts declared in XML (1.2.0-alpha04)

*Source: `compose-ui-releases-part-003`.*

When a font resource refers to downloadable-font XML, opt into asynchronous loading with `Font(resId, loadingStrategy = FontLoadingStrategy.Async)`.

### Downloadable variable fonts (1.12.0)

*Source: `1.12.0`.*

The downloadable-font `Font` overload accepts `FontVariation.Settings` and uses the default GMS certificates when you omit provider configuration.

```kotlin
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontVariation
import androidx.compose.ui.text.googlefonts.Font
import androidx.compose.ui.text.googlefonts.GoogleFont

val fontFamily = FontFamily(
    Font(
        googleFont = GoogleFont("Google Sans Flex"),
        variationSettings = FontVariation.Settings(FontVariation.weight(900))
    )
)
```

### EmojiCompat in Compose text (1.4.0)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`Text`, `TextField`, and `Paragraph` use EmojiCompat automatically when it is configured. Use `PlatformParagraphStyle` to customize that behavior for individual text. [EmojiCompat integration](https://android-review.googlesource.com/#/q/Ibf6f9f9d37c6280fe1b051269b127f0dfb1d6b6a)

### Font padding default (1.6.0)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Compose UI omits the legacy extra font padding above the first line and below the last line by default. To preserve the previous text layout, set `platformStyle` on the text style or in theme typography. [Default change](https://android-review.googlesource.com/#/q/21d806ccda067df1e0e90cb7a4ff489d7e11a71d)

```kotlin
Text("Label", style = TextStyle(platformStyle = PlatformTextStyle(includeFontPadding = true)))
```

### Font resolvers in custom text layout (1.2.0-alpha03)

*Source: `compose-ui-releases-part-003`.*

Pass a `FontFamily.Resolver` when constructing `Paragraph` or `MultiParagraph` directly and read it from `TextLayoutResult.layoutInput.fontFamilyResolver` in place of `resourceLoader`. `FontFamily.Resolver.resolve()` returns `State<Any>`, so treat the resolved typeface as a value that can change after asynchronous loading.

### Font scaling for inline placeholders (1.10.0-beta01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Android text layout now applies nonlinear font scaling to font-scaled inline placeholder dimensions on devices that use it. [Placeholder sizing](https://android-review.googlesource.com/#/q/Id2ead31ea5f608657561eff3748b75abf21b73af)

### Font variation settings (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Read `Font.variationSettings` through the `Font` interface, where it defaults to `FontVariation.Empty`. Use `FontVariation.Settings.merge` to combine settings collections or override individual axes.

### Fonts from assets, files, and descriptors (1.0.0-beta06)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Android's `Font()` factories accept an asset, a file, or a file descriptor. For a font file already on disk, construct `FontFamily(Font(file))`. [Android font sources](https://android-review.googlesource.com/#/q/I5d3825e6120f68e7fac8f88c6b69662018175650)

### Line-height trimming and font padding (1.2.0-beta01)

*Source: `compose-ui-releases-part-003`.*

Migrate `LineHeightBehavior` to `LineHeightStyle` and pass both `alignment` and `trim`. This beta turns Android font padding back on by default, so disable it explicitly for first-line or last-line trimming to take effect.

```kotlin
val style = TextStyle(
    lineHeight = 24.sp,
    platformStyle = PlatformTextStyle(includeFontPadding = false),
    lineHeightStyle = LineHeightStyle(
        alignment = LineHeightStyle.Alignment.Center,
        trim = LineHeightStyle.Trim.Both
    )
)
```

### Nonlinear font scaling (1.6.0-alpha06)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

When the system font scale exceeds 100%, Compose grows smaller text more than already-large text. Specify line heights in `sp` so Compose can preserve their intended proportion to the font size. [Font scaling change](https://android-review.googlesource.com/#/q/I115181d1e91dff483c68aeb781e7cae4609e73d4)

### Numeric font weights (0.1.0-dev15)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Construct custom weights directly, for example with `FontWeight(450)`. `FontWeight` is no longer a data class, and weight interpolation can return intermediate values between the predefined weights. [Public constructor](https://android-review.googlesource.com/#/q/Id6b1fb0dbda69497b113344ecb1f3b384d060bf9) · [Interpolation](https://android-review.googlesource.com/#/q/I521c21831d2cd979be98d133668fa5229ba61b08)

### Preloading font families (1.2)

*Source: `compose-foundation-releases-part-002`.*

Use the suspending `FontFamily.Resolver.preload(fontFamily)` in place of the old blocking `Typeface(FontFamily)` or `fontResource(FontFamily)` calls. Get a resolver from `LocalFontFamilyResolver.current` in a composable or `createFontFamilyResolver(context)` outside composition.

### Resource font fallback (1.8.0)

*Source: `1.8.0`.*

When loading a resource font fails, Compose uses the default font. A load failure no longer throws during measurement.

### Stable resource font APIs (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Remove experimental opt-ins used solely for the `Font` factory that accepts `variationSettings`, `ResourceFont.loadingStrategy`, or `ResourceFont.copy()`. [Font factory](https://android-review.googlesource.com/#/q/I183f286dd05c6168540c66bdd85fba81978e4f62) · [ResourceFont APIs](https://android-review.googlesource.com/#/q/I40d84ded5582ecec104d59123524eeed9bace484)

### Text modules and locale imports (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Change the dependencies `ui-text` and `ui-android-text` to `ui-text-core` and `ui-text-android`, respectively. Import `Locale` and `LocaleList` from `androidx.ui.intl`.

### Variation axes for device fonts (1.3.0-rc01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Fonts loaded by `DeviceFontFamilyName` now use the platform typeface's settings for the `wght` and `ital` axes by default. Supply variation settings explicitly if the text requires particular axis values. [Device font defaults](https://android-review.googlesource.com/#/q/Ia7a6db95a402e7528d977ec67b4ed3992bdb7a5d)

## Selection, annotations, links, and context menus

### Annotated text-field state (1.0.0-alpha11 to beta06)

*Source: `compose-foundation-releases-part-003`.*

`TextFieldValue` accepts an `AnnotatedString` from alpha11, with multi-style editing still pending in that release. `TextFieldValue.Saver` gains support for saving the annotated value in beta06.

### AnnotatedString builders (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Convert a builder with `annotatedString(builder)` in place of `AnnotatedString(builder)`. Migrate `AnnotatedString.Item` to `AnnotatedString.Range` and `addAnnotationString` to `addStringAnnotation`.

### Bulleted lists in annotated text (1.9.0)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

Use `withBulletList` and `withBulletListItem` in an `AnnotatedString` builder to render a bulleted list as one text value. [AnnotatedString bullet list API](https://android-review.googlesource.com/#/q/I1d066d3df73999bd3c771b72982fe8bbccc822ae)

```kotlin
import androidx.compose.ui.text.*

val packingList = buildAnnotatedString {
    withBulletList {
        withBulletListItem { append("Pack a charger") }
        withBulletListItem { append("Bring a notebook") }
    }
}
```

### Clipboard warning when opening a text toolbar (1.9.0-beta02)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

Foundation removes a spurious “Clipboard pasted” warning when `BasicTextField` opens its text toolbar for the first time. [Text toolbar fix](https://android-review.googlesource.com/#/q/I5fda2582663a8ce74f4f6b0d03452994f9695e7c)

### Context menus and smart selection (1.9.0)

*Source: `1.9.0`.*

Customize text-field right-click menus with `Modifier.appendTextContextMenuComponents` and `Modifier.filterTextContextMenuComponents`. Use `ProcessTextKey` to identify Android `PROCESS_TEXT` items and `LocalTextClassifierCoroutineContext` to set the coroutine context for smart selection in menus and toolbars.

### Copying across text composables (1.9.0)

*Source: `1.9.0`.*

Copying a selection that spans multiple `Text` composables in a `SelectionContainer` now inserts a newline between their text.

### Custom text context menu providers (1.9.0)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Supply a `TextContextMenuProvider` through `LocalTextContextMenuDropdownProvider` or `LocalTextContextMenuToolbarProvider` to replace the dropdown or selection toolbar implementation. [Public provider APIs](https://android-review.googlesource.com/#/q/I1b7b0fd6744fbae808a3e142cca4ad53bd3731f1)

### Disabling Android smart selection (1.9.0)

*Source: `jetpack-compose-1.8.1-compose-foundation-releases-part-001`.*

Set `ComposeFoundationFlags.isSmartSelectionEnabled = false` to disable smart selection in Compose text context menus and selection toolbars. [Smart selection flag](https://android-review.googlesource.com/#/q/I1dbaa65e254cc11c1217d2c8ff551c92f7f642f6)

### Double-tap text selection (1.10.0)

*Source: `1.10.0`.*

`SelectionContainer` and the value-based `BasicTextField(value, onValueChange)` overload now select a word on double-tap.

### Dragging a text selection (1.12.0-alpha03 and beta01)

*Source: `compose-foundation-releases-part-001`.*

`SelectionContainer` can scroll automatically when selection is dragged beyond the viewport. Mouse selection can also start in the empty space between selectable text composables.

### Hoisted text selection (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Supply `SelectionState` to `SelectionContainer` to observe selected text and update the selection programmatically.

### Link annotations in text (1.7.7)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Foundation 1.7.7 fixes an index-out-of-bounds crash and a case of infinite recomposition in text with link annotations. [Index fix](https://android-review.googlesource.com/#/q/6b1682b753b1496ba7e65e91dfefbb6f13172143) · [Recomposition fix](https://android-review.googlesource.com/#/q/c0a6a8c46d1a6dfcdbde84e68a3f75a96418eabe)

### Links in annotated text (1.7)

*Source: `compose-ui-releases-part-002`.*

Replace `ClickableText` and `UrlAnnotation` with `Text` or `BasicText` displaying an `AnnotatedString` with `LinkAnnotation` ranges. Pass `TextLinkStyles` to the annotation or to `AnnotatedString.fromHtml` for default, focused, hovered, and pressed styles.

```kotlin
Text(AnnotatedString.fromHtml("<a href=\"https://example.com\">Details</a>"))
```

### Multiline link hit targets (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Links use a zero minimum touch target size so the hit regions of multiline links follow their text more closely. Set `ComposeFoundationFlags.isLinkMinimumTouchTargetSizeZeroEnabled = false` to restore minimum target expansion.

### Opt-in text selection (1.0.0-alpha04)

*Source: `compose-ui-releases-part-004`.*

Compose stops wrapping the root in a `SelectionContainer`. Wrap the specific content readers should be able to select, as in `SelectionContainer { Text("Selectable text") }`.

### Selection controls after replacing text state (1.8.1)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

The text toolbar and selection handles remain available when a state-based text field switches to a different `TextFieldState` instance. [Selection controls fix](https://android-review.googlesource.com/#/q/I8068a9f18f9834421f7e3aca4bba47df333384a2)

### Selection toolbar updates (1.12.0-alpha01 and beta01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

The selection toolbar can stay visible when selection handles share the same vertical position, such as a selection ending on an empty line. Beta01 also fixes updates to the toolbar's position and actions. [Handle alignment](https://android-review.googlesource.com/#/q/I391d2f7d91999f24e6a2d1781c5a80cfb56f8d0a) · [Toolbar updates](https://android-review.googlesource.com/#/q/Ib25668aa15122fe0c26fc0b00fa5aedb3a47b318)

### Text context menus in dialogs (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Opening a text context menu now works for text fields and selectable text inside a `Dialog`. [Dialog context menus](https://android-review.googlesource.com/#/q/I21461d5d0659676c4b18370dc3db57e3f43e8a6e)

### Text selection during concurrent edits (1.13.0-alpha01)

*Source: `jetpack-compose-1.9.4-compose-foundation-releases-part-001`.*

When a concurrent text update shortens the text, Compose constrains the selection to the current text length. [Selection bounds fix](https://android-review.googlesource.com/#/q/I64fd7fdcf6549976c0764a831abd27d70d83d4ec)

### Text selection menus after a locale switch (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-001`.*

Text selection context menus refresh their labels after an in-app locale switch when the activity handles the change itself through `android:configChanges`. [Locale update fix](https://android-review.googlesource.com/#/q/Ic910be4a0688615a5eaa438fd338e1b49278bd41)

## Text layout, styling, and measurement

### Android Typeface wrapper (1.0.0-alpha08)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Wrap a native Android typeface with `typeface(android.graphics.Typeface.DEFAULT)`. Migrate calls from `typefaceFromFontFamily()` to `typeface()` for Compose font families as well. [Typeface API change](https://android-review.googlesource.com/#/q/I52ab713f851011796d0a0437e62693a7e762701a)

### Autosizing with ellipsis (1.8.1)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

With `BasicText`, combining `TextAutoSize` and `TextOverflow.Ellipsis` can choose a larger fitting font size than in 1.8.0, which could undersize the text. [Autosize fix](https://android-review.googlesource.com/#/q/I1e1d8710f8719edb229d4826da746d195875590b)

### BasicText graphics layers (1.8.0)

*Source: `1.8.0`.*

`BasicText` dropped its implicit graphics layer and the flag that restored it. Use `BasicText("Title", modifier = Modifier.graphicsLayer())` when drawing depends on that layer.

### Character ranges inside a rectangle (1.7)

*Source: `compose-ui-releases-part-002`.*

Use `Paragraph.getRangeForRect` or `MultiParagraph.getRangeForRect` to find the text range covered by a rectangle, with a `TextInclusionStrategy` to decide which text qualifies. The result is a non-null `TextRange`, and a custom inclusion strategy implements `isIncluded`.

### Drawing text into a fixed area (1.4.0-alpha04)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Use `size = Size(widthPx, heightPx)` in `DrawScope.drawText` calls that supplied `maxSize = IntSize(...)`. The new argument defaults to `Size.Unspecified`. [Text drawing dimensions](https://android-review.googlesource.com/#/q/Icd27ddc109548e76c7bc4fba08fb9dfc174afa40)

### Ellipsis within a height limit (1.2.0-alpha08 to beta01)

*Source: `compose-ui-releases-part-003`.*

`Paragraph` and `MultiParagraph` accept `Constraints` in alpha08, when `maxHeight` still has no effect. Beta01 can ellipsize text when the available height fits only some of its lines.

### Ellipsized line boundaries (0.1.0-dev16)

*Source: `compose-ui-releases-part-004`.*

Replace `getLineEllipsisOffset` and `getLineEllipsisCount` with `getLineVisibleEnd` for the visible end and `getLineEnd` for the full line end. Use `isLineEllipsized(lineIndex)` when checking whether ellipsis occurred.

### Ellipsized text inspection (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Use `TextLayoutResult.getEllipsisOffset` and `getEllipsisCount` to inspect where text was ellipsized and how much was omitted.

### Foundation text artifact (1.0.0-alpha07 to alpha12)

*Source: `compose-foundation-releases-part-003`.*

Replace the `androidx.compose.foundation:foundation-text` dependency with `androidx.compose.foundation:foundation` from alpha08, keeping the text package imports. Replace `CoreText` and `CoreTextField` with `BasicText` and `BasicTextField` before the core APIs are removed from the public surface in alpha12.

### Horizontal text movement during overscroll (1.13.0-alpha01)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Foundation corrects horizontal text shifting during Android overscroll. Set `AndroidComposeFoundationFlags.isOverscrollPixelRoundingEnabled = false` to restore the previous behavior. [Overscroll rounding flag](https://android-review.googlesource.com/#/q/Ica169e97b7238c355bd12dcce1df4b12da7bc6fe)

### Inline content in opposite-direction text (1.11.0-beta01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Inline content follows its text position when layout and text directions differ, such as left-to-right text in a right-to-left layout. [Inline placement change](https://android-review.googlesource.com/#/q/I09789979bbcda98fbc248337fe24f788b55be01f)

### Inline content on the last ellipsized line (1.9.4)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

When multiline text is ellipsized, inline content whose placeholder precedes the ellipsis on the last visible line now renders. Earlier builds could drop that content. [Inline content fix](https://android-review.googlesource.com/#/q/I76aaf69b402e3efd8e7c759fc4ba0e082882a85e)

### Invalid paragraph offsets (1.6.0-alpha01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

`Paragraph` methods that previously raised `AssertionError` on an out-of-bounds offset now raise `IllegalArgumentException`, matching `MultiParagraph`. Update exception handling and assertions in custom text layout code. [Exception change](https://android-review.googlesource.com/#/q/I549d3ec936afbd941361690d1f16fadc4998670a)

### Marquee timing (1.4–1.7)

*Source: `compose-foundation-releases-part-002`.*

Use `repeatDelayMillis` for the delay between iterations of `basicMarquee` in 1.7, with defaults on `MarqueeDefaults`. Marquee animation continues even when Android system animations are disabled.

### Minimum intrinsic text height (1.8)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Text's reported minimum intrinsic height now respects `minLines`. Parent layouts measuring intrinsic height receive at least the height required for that many lines. [Intrinsic measurement](https://android-review.googlesource.com/#/q/I225f910dcbff2292d045ffac0750544d4601eeba)

### Paragraph annotations (1.8.0)

*Source: `1.8.0`.*

When constructing `Paragraph` or `ParagraphIntrinsics` directly, pass the full list of annotations for the text. `AnnotatedString` merges paragraph styles with identical ranges, and for nested ranges it splits the outer range at the inner boundaries and merges the styles within the inner range.

### Paragraph paint overrides (0.1.0-dev17)

*Source: `compose-ui-releases-part-004`.*

Pass color, shadow, or text decoration to `Paragraph.paint` to change those attributes while reusing the laid-out paragraph. For a color-only change, use `paragraph.paint(canvas, color = Color.Red)`.

### Paragraph width (1.0.0-alpha04)

*Source: `compose-ui-releases-part-004`.*

Pass the width directly when constructing a `Paragraph`. Remove the `ParagraphConstraints` wrapper around the width.

### Reading line-height style settings (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Custom text layout code can read `LineHeightStyle.Alignment.topRatio` and query which edges to trim with `LineHeightStyle.Trim.isTrimFirstLineTop()` and `LineHeightStyle.Trim.isTrimLastLineBottom()`. [Public line-height style accessors](https://android-review.googlesource.com/#/q/I84f62b48e93f8ec56b7a070977ac8b5f4a342be3)

### Replacing part of pasted text (1.7.8)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Foundation 1.7.8 fixes a `BasicTextField` crash when an `InputTransformation` replaces only part of the pasted text. This lets a paste filter rewrite a substring while preserving the rest. [Paste transformation fix](https://android-review.googlesource.com/#/q/I73702a6ff3274bec6ea66cd7729aacd1437bb19a)

### Scrolling the cursor into view (1.12.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Moving the cursor beyond the visible area of a scrollable text field now scrolls the cursor back into view. [Cursor scrolling](https://android-review.googlesource.com/#/q/If694c0325af3704dda197b33f027946fcc69e658)

### Secure text obfuscation (1.12.0-beta01)

*Source: `compose-foundation-releases-part-001`.*

`BasicSecureTextField` now defaults to `TextObfuscationMode.System`, the new name for `Default`. Use `System` to honor Android’s password visibility preference. `RevealLastTyped` now always reveals the last typed character.

### Soft wrapping in paragraph intrinsics (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

The new `ParagraphIntrinsics` factory overload accepts `softWrap`. Pass `softWrap = false` when computing intrinsics for a layout that disables soft wrapping. [Paragraph intrinsics overload](https://android-review.googlesource.com/#/q/I66ca486f47acab3254bb7a41d6c8c3f271d73d49)

### Style query ranges (1.12.0-beta01)

*Source: `compose-foundation-releases-part-001`.*

Pass a `TextRange` to `getSpanStyles` and `getParagraphStyles` in place of separate start and end arguments, as in `getSpanStyles(TextRange(start, end))`. Style queries tolerate out-of-bounds ranges.

### Styling displayed text (1.9.0)

*Source: `1.9.0`.*

Call `TextFieldBuffer.addStyle` within an `OutputTransformation` to style displayed text. Pass the transformation as `outputTransformation = boldOutput` on a state-based text field.

```kotlin
val boldOutput = OutputTransformation {
    if (length > 0) addStyle(SpanStyle(fontWeight = FontWeight.Bold), 0, length)
}
```

### Text alignment after a minimum-width change (1.8.1)

*Source: `jetpack-compose-1.8.1-compose-foundation-releases-part-001`.*

`BasicText` updates text placement when the incoming minimum width changes and `textAlign` is non-default. A centered label now repositions when its minimum width changes while its text stays the same. [Text placement fix](https://android-review.googlesource.com/#/q/I77a9635afe19b45cbf286924f9b5e1c79258a7f1)

### Text API opt-ins (1.0.0-beta08)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Use `@OptIn(ExperimentalTextApi::class)` for `AnnotatedString.withAnnotation` and the `TextUnit` constructor that takes a `TextUnitType`. Both formerly used `ExperimentalComposeApi`. [Opt-in change](https://android-review.googlesource.com/#/q/I0cd0a64f5e0bf4cd082d479711c014162f27c763)

### Text auto sizing (1.8.0)

*Source: `1.8.0`.*

Replace removed `AutoSize` overloads with `TextAutoSize`. Use `BasicText("Title", autoSize = TextAutoSize.StepBased(12.sp, 24.sp))` to choose a fitting size from a range, or implement `TextAutoSize` for a custom sizing policy.

### Text direction (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

`TextDirectionAlgorithm` becomes `TextDirection`, with `Content` added and the `Force` values removed; the former resolved `TextDirection` type becomes `ResolvedTextDirection`. Default text direction now follows `LayoutDirection` directly, so RTL layout defaults to RTL text.

### Text overflow handled by the layout (1.0.0-alpha05)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Use `Text(overflow = TextOverflow.None, text = label)` to make text report its actual size to layout and leave overflow handling to the caller. [Overflow mode](https://android-review.googlesource.com/#/q/I175c9163a70ed35e4390b10848f143ed30ed2bf3)

### Text style parsing (1.10.0)

*Source: `1.10.0`.*

The `valueOf` functions on `TextDirection`, `TextAlign`, `Hyphens`, and `FontSynthesis` now throw `IllegalArgumentException` for unrecognized values. Validate strings from persisted or external configuration before parsing them.

### Themed text and Foundation text (1.0.0-alpha07)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Replace `foundation.Text` with `material.Text` for text that reads theme defaults, or use `androidx.compose.foundation.BasicText` with explicit styling. Move imports of `AmbientTextStyle`, `AmbientContentColor`, and `ProvideTextStyle` from Foundation to Material when using the Material theme. [Text migration](https://android-review.googlesource.com/#/q/If64cbdd89497f171edfd1b4de907123f73279e8d) · [Theming API migration](https://android-review.googlesource.com/#/q/I74accf7166eaca28e9e2d14402ed08d80f8625ab)

### Tight line height (1.10.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Use `LineHeightStyle.Mode.Tight` to honor a requested line height even when the resulting line can clip taller glyphs.

### Unexpected line wrapping on Android 15 (1.7.x)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Compose Foundation 1.7 can wrap text unexpectedly in rare cases on Android API 35. The release notes identify the 1.8 line for the fix. [Android 15 wrapping issue](https://issuetracker.google.com/391378120)

### Unspecified paragraph style values (1.6)

*Source: `compose-ui-releases-part-002`.*

Use `TextAlign.Unspecified`, `TextDirection.Unspecified`, `Hyphens.Unspecified`, and `LineBreak.Unspecified` where custom style code used `null`. The corresponding parameters and properties in `TextStyle` and `ParagraphStyle` became non-null.

### Unspecified text style values

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Use `BaselineShift.Unspecified` to leave the shift unset and `isSpecified` to check for explicit values on `Hyphens`, `LineBreak`, `TextAlign`, and `TextDirection`. `TextDecoration` also provides `valueOf()` for deserialization. [Text style API changes](https://android-review.googlesource.com/#/q/I8d44cb45591118b5f8b0074f347cbd1d23a94501)

### Visible text line end (1.0.0-alpha08)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Replace `TextLayoutResult.getLineVisibleEnd(lineIndex)` with `getLineEnd(lineIndex, visibleEnd = true)` to keep retrieving the end of the visible line. [Line-end parameter](https://android-review.googlesource.com/#/q/I732828f8e4ffad3b36e116910e787628a0472c1f)
