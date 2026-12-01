# Google Gen AI SDK migration

Use this reference for language-specific SDK types, installation, streaming, and media handling.

## Java

### Java SDK public preview

_Source: `rolling-2025-02-06`._

The Gen AI SDK for Java is available in public preview.

### Java Maven dependency

_Source: `genai-sdk-migration-update-2`._

Replace the legacy `generativeai` artifact with `com.google.genai:google-genai`. The migration guide uses version `1.67.0` of the generally available SDK. [Installation](https://ai.google.dev/gemini-api/docs/migrate#install-sdk)

```xml
<dependency>
  <groupId>com.google.genai</groupId>
  <artifactId>google-genai</artifactId>
  <version>1.67.0</version>
</dependency>
```

### Java interaction output text

_Source: `genai-sdk-migration-update-2`._

On a returned interaction, `outputText()` gives an `Optional<String>`. Supply a fallback if the response contains no text. [Text generation](https://ai.google.dev/gemini-api/docs/migrate#text)

```java
String text = interaction.outputText().orElse("");
```

## Go

### Inline image parts in Go

_Source: `genai-sdk-migration`._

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

_Source: `genai-sdk-migration`._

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

_Source: `genai-sdk-migration-update-2`._

In `genai.GenerateContentConfig`, `Temperature`, `TopP`, `TopK`, `PresencePenalty`, and `FrequencyPenalty` take `*float32` values. Use a float pointer for `TopK` even when the value is a whole number. [Generation configuration](https://ai.google.dev/gemini-api/docs/migrate#configuration)

```go
config := &genai.GenerateContentConfig{
    Temperature: genai.Ptr[float32](0.5),
    TopK:        genai.Ptr[float32](2),
}
```

### Go chat creation and message parts

_Source: `genai-sdk-migration`._

Create a chat with `client.Chats.Create`. Pass `nil, nil` for default config and empty history, then send text as a `genai.Part` value.

```go
chat, err := client.Chats.Create(ctx, model, nil, nil)
if err != nil {
    log.Fatal(err)
}
response, err := chat.SendMessage(ctx, genai.Part{Text: "Give me an example."})
```

### Go generation stream iteration

_Source: `genai-sdk-migration-update-2`._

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

## JavaScript and TypeScript

### TypeScript and JavaScript SDK public preview

_Source: `rolling-2025-03-11`._

The Gen AI SDK for TypeScript and JavaScript is available in public preview. [SDK documentation](https://googleapis.github.io/js-genai)

### JavaScript schema type literals

_Source: `genai-sdk-migration`._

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

## Python and context caching

### Python SDK general availability

_Source: `rolling-2025-02-05`._

The Gen AI SDK for Python is generally available.

### Discover cache-capable models in Python

_Source: `genai-sdk-migration`._

Inspect `supported_actions` on the models returned by `client.models.list()`. The action string for explicit cache creation is `createCachedContent`.

```python
for model in client.models.list():
    if "createCachedContent" in (model.supported_actions or []):
        print(model.name)
```

### Context caching for 2.0 Flash

_Source: `rolling-2025-04-16`._

Context caching is available for `gemini-2.0-flash`, so repeated generation requests can reuse cached input. [Model documentation](https://ai.google.dev/gemini-api/docs/models#gemini-2.0-flash)

### Python image generation options and bytes

_Source: `genai-sdk-migration-update-2`._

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
