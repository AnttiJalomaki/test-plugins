# Structured Outputs

## Request configuration and schemas

### Format migration and endpoint compatibility

Attribution: `claude-5-migration`, `structured-outputs`, `structured-outputs-update-2`.

Move the existing format specification from the deprecated `output_format` field to `output_config.format`.

```python
output_config = {"format": format_spec}
```

Generally available structured-output requests can omit the `structured-outputs-2025-11-13` beta header. The API still accepts it during the transition.

On Bedrock, use the Messages API endpoint for structured-output requests to the 4.7 release.

Remove assistant-message prefills when sending `output_config.format`, including on targets that otherwise accept prefills.

### Raw schema constraints and string formats

Attribution: `structured-outputs-update-2`.

For JSON outputs and strict tool inputs, set `additionalProperties: false` on every object and use `minItems` with `0` or `1` as the only array size constraint. Use primitive values in `enum` and local, nonrecursive `$ref` references outside `allOf` to avoid HTTP 400.

The supported string formats are `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, and `uuid`. For `pattern`, use anchored or partial matching with groups, character classes, and simple quantifiers, and avoid backreferences, lookaround, word boundaries, and large repetition ranges.

```json
{
  "type": "object",
  "properties": {
    "code": {"type": "string", "pattern": "^[A-Z]{2}\\d{4}$"}
  },
  "required": ["code"],
  "additionalProperties": false
}
```

### SDK schema helpers and simplification

Attribution: `structured-outputs`.

For typed JSON Schema literals in TypeScript, use `jsonSchemaOutputFormat(schema)`. Java derives a schema with `outputConfig(Invoice.class)`, C# does so with the generic `Create<Invoice>` overload, and Go supports struct-derived schemas on the beta API.

Ruby accepts an SDK `BaseModel` subclass as `output_config: {format: Invoice}`. PHP accepts a `StructuredOutputModel` implementation's class string as `outputConfig: ['format' => Invoice::class]`.

Python, TypeScript, Ruby, and PHP simplify schemas for the API, as do C# and Go when deriving schemas from native types. The helpers remove unsupported constraints such as `minimum`, `maximum`, `minLength`, and `maxLength`, carry constraint information into descriptions where applicable, set `additionalProperties: false` on objects, and filter unsupported string formats before validating the response against the original schema.

### Decode JSON in the CLI

Attribution: `structured-outputs`.

Pass the request as YAML on standard input and use the GJSON `@fromstr` modifier to decode the text block before selecting object fields.

```sh
ant messages create --format yaml   --transform 'content.#(type=="text").text|@fromstr|{name,email}'   < request.yaml
```

## Validation, limits, and data handling

### Property order and string value casing

Attribution: `structured-outputs`.

Required properties appear before optional properties in structured JSON objects. Each group follows the order of the schema's `properties` entries.

Both JSON outputs and strict tool inputs can vary the capitalization of string `enum` and `const` values and finish with an ordinary stop reason. Compare values case-insensitively and use allowed values that remain distinct after case folding.

### Request-wide limits and compilation failures

Attribution: `structured-outputs`.

One request can contain up to 20 strict tools, 24 optional parameters, and 16 parameters using `anyOf` or a `type` array such as `["string", "null"]`. Count optional parameters and unions across the final-output schema and all strict tool schemas, with every field omitted from `required` counted as optional.

The combined complexity of nested objects, optional fields, unions, and tools can trigger HTTP 400 with `Schema is too complex for compilation.` even within the explicit limits. Compilation also has a 180-second timeout.

### Schema scope, citations, and token counting

Attribution: `structured-outputs`, `structured-outputs-update-2`.

The final-output schema constrains direct response text. Enabling citations with `output_config.format` returns HTTP 400.

JSON output adds a system prompt that counts toward billed input tokens. Use the token-counting endpoint with structured outputs to count input tokens without compiling the schema.

### Prompt-cache invalidation and schema retention

Attribution: `structured-outputs`.

Changing `output_config.format` invalidates the conversation's prompt cache.

On requests eligible for zero data retention, the API can still cache schemas for up to 24 hours after their last use. Keep protected health information in message content and out of schema definitions, including property names and `enum`, `const`, and `pattern` values.
