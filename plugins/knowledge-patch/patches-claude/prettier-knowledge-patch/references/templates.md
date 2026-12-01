# HTML and component template formatting

## HTML attributes and embedded markup

### HTML event handlers (Prettier 3.7.0)

Prettier formats JavaScript inside inline HTML event attributes such as `onclick`.

### HTML iframe permissions (Prettier 3.7.0)

Prettier formats the semicolon-delimited permissions in an iframe's `allow` attribute and can wrap long values across lines.

### Quoted interpolated HTML attributes in 3.7.2

Prettier 3.7.2 preserves quotes around attribute values made from a template substitution in embedded HTML, such as `class="${styles.banner}"`.

### Embedded HTML in `htm` templates

Since 1.15.3, Prettier formats markup inside JavaScript templates tagged with `htm`, as in `htm` followed by a template literal containing `<p>${name}</p>`.

## Vue templates and component parameters

### Vue property binding shorthand (Prettier 3.5.0)

Prettier now formats expressions in `.prop` shorthand bindings. In this example, `.disabled` is shorthand for `v-bind:disabled.prop`.

```vue
<template>
  <button .disabled="a && b">Click!</button>
</template>
```

### Vue generic component parameters

Prettier 3.0.1 formats the TypeScript parameter list inside the `generic` attribute of Vue's `<script setup lang="ts">`, as in `<script setup lang="ts" generic="T extends string, U"></script>`.

## Lightning Web Components attributes

### LWC expression attributes in 3.7.4

With `--embedded-language-formatting off`, Prettier 3.7.4 preserves an unquoted LWC expression attribute such as `foo={bar}`.

## Handlebars and Glimmer

### Handlebars and Glimmer `<pre>` and `<style>` elements (Prettier 3.5.0)

Prettier preserves whitespace inside `<pre>` and formats the CSS inside `<style>` in Handlebars and Glimmer templates.

### Handlebars front matter (Prettier 3.7.0)

Prettier accepts YAML front matter at the top of a Handlebars template.

```handlebars
---
title: My page
---
<h1>{{title}}</h1>
```

### Handlebars `else if` branches on custom helpers (Prettier 3.7.0)

Prettier preserves an inline `{{else if (this.bar)}}` branch on a custom block helper such as `{{#animated-if this.foo}}`.

### Glimmer inverse branches with block parameters

Prettier 2.8.2 preserves block parameters on custom inverse branches such as `{{else when isReading as |book|}}` inside a `{{#when ...}}` block.

### Empty Glimmer named blocks

Since 2.5.1, Prettier preserves `<:footer></:footer>` inside a component invocation. Glimmer requires paired tags for named blocks.

## MJML

### Dedicated MJML parser (Prettier 3.6.0)

Use the built-in `mjml` parser when selecting a parser explicitly for MJML. It formats CSS inside `<mj-style>` and handles raw content in `<mj-raw>`.
