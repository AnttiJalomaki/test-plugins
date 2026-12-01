# Templating, Values, and Conditionals

## Trust and conditional evaluation

### Trust in templates and conditionals

Source batch: `2.19-2.20`.

2.19 evaluates template strings only when tagged as trusted, so plugins must apply or preserve trust and `allow_unsafe_lookups` is ignored. Rewrite nested templates as single expressions and remove delimiters from conditions unless a whole-value template resolves to a trusted literal expression string.

### Broken conditional compatibility

Source batch: `2.19-2.20`.

2.19 makes non-boolean conditions errors by default. `ALLOW_BROKEN_CONDITIONALS` downgrades those errors to deprecation warnings and treats literal null or empty-string conditions as true.

### Task conditional failures

Source batch: `2.21.2`.

Errors evaluating task conditions such as `when`, `until`, or `failed_when` produce a descriptive task failure, preserve the task result, and can be handled with `ignore_errors`. A failure in `break_when` also preserves the loop structure and completed item results.

### Conditional result fields

Source batch: `2.21.2`.

A task using `break_when` or `changed_when` always gets the corresponding `break_when_result` or `changed_when_result` key. If evaluation fails and masks an existing exception, the result records it in `break_when_suppressed_exception` or `changed_when_suppressed_exception`.

### Error handling across loop items

Source batch: `2.21.2`.

A templated `ignore_errors` or `ignore_unreachable` that evaluates to true for any loop item applies to the whole task. Invalid `ignore_errors` values are treated as false.

## Null, omitted, and undefined values

### Null values in templates and module arguments

Source batch: `2.19-2.20`.

In 2.19, a single native expression can produce `None` and `DEFAULT_NULL_REPRESENTATION` is ignored. From 2.19.1, null nodes within a multi-node template render as empty text and a module argument declared as `str` receives an empty string for `None`.

### Omitted values in loops and plugins

Source batch: `2.19-2.20`.

2.19 removes `omit` from parent containers as soon as they are templated, so reapply it at the task argument with `mode: "{{ item.mode | default(omit) }}"`. Plugins calling `Templar.template()` must catch `AnsibleValueOmittedError` when the entire result is omitted, and serialization fails if unresolved `omit` sentinels remain.

### Undefined values in custom Jinja plugins

Source batch: `2.19-2.20`.

2.19 propagates undefined inputs through filters, tests, and lookups unless the plugin opts in to receiving markers, and `DEFAULT_UNDEFINED_VAR_BEHAVIOR` is ignored. Plugins retrieving values with `environment.getitem` must opt in or handle `MarkerError` and return the marker.

## Mutation and bitwise operations

### Template mutation and bitwise methods

Source batch: `2.19-2.20`.

2.19's sandbox allows `list.append` and `dict.update` and explicitly permits bitwise methods such as `{{ flags.__and__(4) }}`. In 2.20, passing a container created in a Jinja `set` or `with` block to a method passes a copy, so mutations must be returned to survive.

## JSON and vaulted YAML serialization

### JSON serialization profiles

Source batch: `2.19-2.20`.

In 2.19, `from_json`, `to_json`, and `to_nice_json` accept `profile` and default to `tagless`. Replace the deprecated module utility `json_dump` with `json.dumps` using an encoder class from `ansible.module_utils.common.json.get_encoder` as `cls`.

### Rendering vaulted values as YAML

Source batch: `2.21.2`.

`to_yaml` and `to_nice_yaml` again decrypt vaulted values when rendering by default, so their output can contain plaintext secrets. Use the `vault_behavior` argument to control the rendering.

## Managed file text

### Runtime customization of ansible_managed

Source batch: `2.19-2.20`.

2.19 lets a regular `ansible_managed` variable control the text used by both the template action and lookup. Set it in inventory or play variables to migrate off the deprecated `DEFAULT_MANAGED_STR`.
