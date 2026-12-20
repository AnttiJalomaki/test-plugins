# HTML and component template formatting

- [Angular formatting](angular.md)
- [LWC code fences in Markdown](markdown.md#lwc-code-fences-in-markdown)

## HTML, Vue, LWC, and MJML

### Vue property binding shorthand

Version boundary: Added in 3.5.0

Prettier formats expressions in `.foo` attributes, Vue’s shorthand for `v-bind:foo.prop`.

```vue
<template>
  <button .disabled="a && b">Click!</button>
</template>
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### Dedicated MJML parser

Version boundary: Added in 3.6.0

Select `mjml` for MJML-specific parsing. Prettier formats `<mj-style>` contents as CSS, including rules with strings such as `"</p>"` that previously caused a parsing error.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### HTML inline event handlers

Version boundary: Added in 3.7.0

Prettier formats JavaScript inside inline event handler attributes such as `onclick="console.log('hello')"`.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Quotes around interpolations in embedded HTML

Version boundary: Changed in 3.7.2

In JavaScript HTML template literals, Prettier preserves quotes around interpolated attribute values such as `class="${styles.banner}"`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### LWC attribute interpolations with embedded formatting off

Version boundary: Changed in 3.7.4

With `--embedded-language-formatting off`, Prettier preserves an unquoted LWC attribute interpolation such as `<div foo={bar}></div>`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Handlebars and Glimmer

### Block parameters on custom Glimmer else branches

Version boundary: Changed in 2.8.2

The Glimmer printer preserves block parameters on custom `else` branches, so the branch keeps its local bindings.

```handlebars
{{#when isAtWork}}
  Ship it!
{{else when isReading as |book|}}
  Finish {{book}}.
{{/when}}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Handlebars and Glimmer `<pre>` and `<style>` elements

Version boundary: Changed in 3.5.0

Prettier preserves whitespace inside `<pre>` and formats the contents of `<style>` as CSS.

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### Handlebars front matter

Version boundary: Added in 3.7.0

Prettier supports YAML front matter at the start of Handlebars templates.

```handlebars
---
title: My page title
---
<h1>{{title}}</h1>
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>
