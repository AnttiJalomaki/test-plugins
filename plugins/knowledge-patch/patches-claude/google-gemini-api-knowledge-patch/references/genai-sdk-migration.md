# Google Gen AI SDK Migration

## SDK availability and Java setup

### Python SDK general availability

*Attribution: `rolling-2025-02-05` (2025-02-05).*

The Gen AI SDK for Python is generally available.

### Java SDK public preview

*Attribution: `rolling-2025-02-06` (2025-02-06).*

The Gen AI SDK for Java is available in public preview.

### TypeScript and JavaScript SDK public preview

*Attribution: `rolling-2025-03-11` (2025-03-11).*

The Gen AI SDK for TypeScript and JavaScript is available in public preview. [SDK documentation](https://googleapis.github.io/js-genai)

### Java Maven dependency

*Attribution: `genai-sdk-migration-update-2` (2026-12-01).*

Replace the legacy `generativeai` artifact with `com.google.genai:google-genai`. The migration guide uses version `1.67.0` of the generally available SDK. [Installation](https://ai.google.dev/gemini-api/docs/migrate#install-sdk)

```xml
<dependency>
  <groupId>com.google.genai</groupId>
  <artifactId>google-genai</artifactId>
  <version>1.67.0</version>
</dependency>
```

### Java interaction output text

*Attribution: `genai-sdk-migration-update-2` (2026-12-01).*

On a returned interaction, `outputText()` gives an `Optional<String>`. Supply a fallback if the response contains no text. [Text generation](https://ai.google.dev/gemini-api/docs/migrate#text)

```java
String text = interaction.outputText().orElse("");
```

## Go input, configuration, chat, and streaming

### Inline image parts in Go

*Attribution: `genai-sdk-migration` (2026-12-01).*

Pass mixed text and image inputs as `[]*genai.Content`. Put the raw image bytes and MIME type in a `genai.Blob` on the image part.

```go
parts := []*genai.Part{
    {Text: "Describe this image."},
    {InlineData: &genai.Blob{Data: jpegBytes, MIMEType: "image/jpeg"}},
}
contents := []*genai.Content{{Parts: parts}}
response, err := client.Models.GenerateContent(ctx, model, contents, nil)
```

### Go generation config field types

*Attribution: `genai-sdk-migration` (2026-12-01).*

Move generation settings from model setters to the per-call `*genai.GenerateContentConfig`. Use `genai.Ptr[int32]` for `Seed` and assign `MaxOutputTokens` directly.

```go
response, err := client.Models.GenerateContent(ctx, model, genai.Text("Write a short summary."),
    &genai.GenerateContentConfig{
        Seed:            genai.Ptr[int32](42),
        MaxOutputTokens: 128,
    },
)
```

### Go sampling and penalty field types

*Attribution: `genai-sdk-migration-update-2` (2026-12-01).*

In `genai.GenerateContentConfig`, `Temperature`, `TopP`, `TopK`, `PresencePenalty`, and `FrequencyPenalty` take `*float32` values. Use a float pointer for `TopK` even when the value is a whole number. [Generation configuration](https://ai.google.dev/gemini-api/docs/migrate#configuration)

```go
config := &genai.GenerateContentConfig{
    Temperature: genai.Ptr[float32](0.5),
    TopK:        genai.Ptr[float32](2),
}
```

### Go chat creation and message parts

*Attribution: `genai-sdk-migration` (2026-12-01).*

Create a chat with `client.Chats.Create`. Pass `nil, nil` for default config and empty history, then send text as a `genai.Part` value.

```go
chat, err := client.Chats.Create(ctx, model, nil, nil)
if err != nil {
    log.Fatal(err)
}
response, err := chat.SendMessage(ctx, genai.Part{Text: "Give me an example."})
```

### Go generation stream iteration

*Attribution: `genai-sdk-migration-update-2` (2026-12-01).*

`client.Models.GenerateContentStream` yields `(response, error)` pairs in a `range` loop. Check the error on each iteration. [Streaming](https://ai.google.dev/gemini-api/docs/migrate#streaming)

```go
for chunk, err := range client.Models.GenerateContentStream(
    ctx, model, genai.Text("Write a short poem."), nil,
) {
    if err != nil {
        log.Fatal(err)
    }
    if len(chunk.Candidates) == 0 || chunk.Candidates[0].Content == nil {
        continue
    }
    for _, part := range chunk.Candidates[0].Content.Parts {
        fmt.Print(part.Text)
    }
}
```

## JavaScript generation schemas

### JavaScript schema type literals

*Attribution: `genai-sdk-migration` (2026-12-01).*

In JavaScript, `config.responseSchema` accepts lowercase strings for schema types. Set `responseMimeType` alongside the schema.

```javascript
const response = await ai.models.generateContent({
  model,
  contents: "List three common herbs.",
  config: {
    responseMimeType: "application/json",
    responseSchema: { type: "array", items: { type: "string" } },
  },
});
console.log(response.text);
```

## Python caching and image generation

### Discover cache-capable models in Python

*Attribution: `genai-sdk-migration` (2026-12-01).*

Inspect `supported_actions` on the models returned by `client.models.list()`. The action string for explicit cache creation is `createCachedContent`.

```python
for model in client.models.list():
    if "createCachedContent" in (model.supported_actions or []):
        print(model.name)
```

### Python image generation options and bytes

*Attribution: `genai-sdk-migration-update-2` (2026-12-01).*

Use the uppercase option values in `types.GenerateImagesConfig`. The generated image bytes are in `generated_images[i].image.image_bytes`. [Image generation](https://ai.google.dev/gemini-api/docs/migrate#generate-images)

```python
from pathlib import Path
from google.genai import types

response = client.models.generate_images(
    model=model,
    prompt="A lighthouse in fog",
    config=types.GenerateImagesConfig(
        number_of_images=1,
        safety_filter_level="BLOCK_LOW_AND_ABOVE",
        person_generation="ALLOW_ADULT",
    ),
)
for i, generated in enumerate(response.generated_images or []):
    Path(f"image-{i}.png").write_bytes(generated.image.image_bytes)
```
