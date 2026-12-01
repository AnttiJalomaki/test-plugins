# Structured Outputs

Interactions uses top-level `response_format`; see [Interactions API](interactions-api.md) for typed output formats and the schema cutover.

## Define schemas and combine them with tools

### Recursive response schemas

*Attribution: `structured-outputs` (2026-12-01).*

Use `"$ref": "#"` to reference the root of `response_format.schema` from within that schema. For a tree, put the reference in the child array's `items` so each child has the same shape as its parent.

```json
{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "children": {"type": "array", "items": {"$ref": "#"}}
  },
  "required": ["name", "children"]
}
```

### Response schema keywords

*Attribution: `structured-outputs` (2026-12-01).*

Use `anyOf` for alternative object shapes and a type array such as `{"type": ["string", "null"]}` for a nullable field. The supported subset includes `prefixItems` for tuple positions, boolean or schema-valued `additionalProperties`, numeric `enum` values for `number` and `integer`, and string formats such as `date-time`, `date`, and `time`.

### Schema-constrained responses with tools

*Attribution: `structured-outputs` (2026-12-01); `structured-outputs-update-2` (2026-12-01); `function-calling` (2026-12-01).*

In preview on third-generation models, use built-in tools such as `google_search` and `url_context` together with a schema-constrained final response. Add the tool entries alongside the request's `response_format`.

```json
{"tools": [{"type": "google_search"}, {"type": "url_context"}]}
```

Code Execution and File Search also support a schema-constrained final response on third-generation models. [Structured outputs with tools](https://ai.google.dev/gemini-api/docs/structured-output#tools)

Third-generation models support custom function calling with a schema-constrained final response. Send the top-level `response_format` alongside `tools`.

## Stream and validate responses

### Streamed JSON fragments

*Attribution: `structured-outputs` (2026-12-01).*

Structured JSON supports `stream: true`. Concatenate the text from `step.delta` events with `delta.type` set to `"text"` and parse the completed JSON document once all its fragments have arrived.

### Recursive Pydantic schemas in Python

*Attribution: `structured-outputs-update-2` (2026-12-01).*

Interactions accepts a recursive Pydantic model's `model_json_schema()` directly, including its generated `$defs` and local references. Use the same model to validate the returned JSON. [Recursive Pydantic example](https://ai.google.dev/gemini-api/docs/structured-output#recursive)

```python
from pydantic import BaseModel, Field

class Node(BaseModel):
    name: str
    children: list["Node"] = Field(default_factory=list)

interaction = client.interactions.create(
    model=model_id,
    input="Describe a small organization as a tree.",
    response_format={
        "type": "text",
        "mime_type": "application/json",
        "schema": Node.model_json_schema(),
    },
)
tree = Node.model_validate_json(interaction.output_text)
```

### Validate JavaScript responses with Zod

*Attribution: `structured-outputs-update-2` (2026-12-01).*

Pass the JSON Schema object to the request and use `z.fromJSONSchema()` to build a Zod validator from the same object. Validate the parsed response with that validator. [JavaScript example](https://ai.google.dev/gemini-api/docs/structured-output#recipe)

```javascript
import * as z from "zod";

const validator = z.fromJSONSchema(jsonSchema);
const result = validator.parse(JSON.parse(interaction.output_text));
```

### Structured response format in Java

*Attribution: `structured-outputs-update-2` (2026-12-01).*

Wrap a `TextResponseFormat` with `ResponseFormat.of(...)` and `CreateModelInteractionResponseFormat.of(...)`, then pass the result to `CreateModelInteraction.builder().responseFormat(...)`. The text format builder accepts the JSON Schema as a `Map<String, Object>`. [Java example](https://ai.google.dev/gemini-api/docs/structured-output#recipe)

```java
import com.google.genai.gaos.models.interactions.CreateModelInteractionResponseFormat;
import com.google.genai.gaos.models.interactions.ResponseFormat;
import com.google.genai.gaos.models.interactions.TextResponseFormat;
import java.util.List;
import java.util.Map;

Map<String, Object> schema = Map.of(
    "type", "object",
    "properties", Map.of("status", Map.of("type", "string")),
    "required", List.of("status"));
var format = CreateModelInteractionResponseFormat.of(
    ResponseFormat.of(TextResponseFormat.builder().schema(schema).build()));
```
