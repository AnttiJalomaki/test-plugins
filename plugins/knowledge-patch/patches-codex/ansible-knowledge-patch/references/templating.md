# Templating, Values, and Conditionals

## Template trust and conditional compatibility

### Trust in templates and conditionals

2.19 evaluates template strings only when tagged as trusted, so plugins must apply or preserve trust and `allow_unsafe_lookups` is ignored. Rewrite nested templates as single expressions and remove delimiters from conditions unless a whole-value template resolves to a trusted literal expression string.

(Batch `2.19-2.20`.)

### Broken conditional compatibility

2.19 makes non-boolean conditions errors by default. `ALLOW_BROKEN_CONDITIONALS` downgrades those errors to deprecation warnings and treats literal null or empty-string conditions as true.

(Batch `2.19-2.20`.)

## Null, omitted, and undefined values

### Null values in templates and module arguments

In 2.19, a single native expression can produce `None` and `DEFAULT_NULL_REPRESENTATION` is ignored. From 2.19.1, null nodes within a multi-node template render as empty text and a module argument declared as `str` receives an empty string for `None`.

(Batch `2.19-2.20`.)

### Omitted values in loops and plugins

2.19 removes `omit` from parent containers as soon as they are templated, so reapply it at the task argument with `mode: "{{ item.mode | default(omit) }}"`. Plugins calling `Templar.template()` must catch `AnsibleValueOmittedError` when the entire result is omitted, and serialization fails if unresolved `omit` sentinels remain.

(Batch `2.19-2.20`.)

### Undefined values in custom Jinja plugins

2.19 propagates undefined inputs through filters, tests, and lookups unless the plugin opts in to receiving markers, and `DEFAULT_UNDEFINED_VAR_BEHAVIOR` is ignored. Plugins retrieving values with `environment.getitem` must opt in or handle `MarkerError` and return the marker.

(Batch `2.19-2.20`.)

### First-found lookup inputs

In 2.19, templated `files` or `paths` lists discard individual undefined entries with a warning and still try the remaining candidates. Pass lists explicitly, since splitting paths on commas, semicolons, or colons is deprecated.

(Batch `2.19-2.20`.)

## Mutation and serialization

### Template mutation and bitwise methods

2.19's sandbox allows `list.append` and `dict.update` and explicitly permits bitwise methods such as `{{ flags.__and__(4) }}`. In 2.20, passing a container created in a Jinja `set` or `with` block to a method passes a copy, so mutations must be returned to survive.

(Batch `2.19-2.20`.)

### JSON serialization profiles

In 2.19, `from_json`, `to_json`, and `to_nice_json` accept `profile` and default to `tagless`. Replace the deprecated module utility `json_dump` with `json.dumps` using an encoder class from `ansible.module_utils.common.json.get_encoder` as `cls`.

(Batch `2.19-2.20`.)

### Rendering vaulted values as YAML

`to_yaml` and `to_nice_yaml` again decrypt vaulted values when rendering by default, so their output can contain plaintext secrets. Use the `vault_behavior` argument to control the rendering.

(Batch `2.21.2`.)
