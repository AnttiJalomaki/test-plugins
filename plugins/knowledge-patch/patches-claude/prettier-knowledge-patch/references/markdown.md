# Markdown and MDX formatting

## Headings and lists

### Markdown setext headings (Prettier 3.9.0)

Prettier preserves `=` and `-` underlines for setext headings, including multiline headings.

### MDX list text beginning with `import` or `export` (Prettier 3.7.0)

Prettier keeps list items such as `- import is a word in lists` as Markdown text.

### Loose nested Markdown lists in 3.8.4

In Markdown and MDX, Prettier preserves the blank line between a list item and its nested list. This keeps loose lists from becoming tight lists during formatting.

### Markdown ordered-list numbering

Since 3.9.5, renumbering an ordered list caps item markers at `999999999` so they stay within CommonMark's nine-digit limit. Input markers with more than nine digits are treated as text and left as written.

## Links, embedded expressions, and text

### Markdown wiki-link aliases in 3.9.5

Prettier preserves aliases in wiki links such as `[[Foo:Bar]]`.

### Markdown links and images with empty destinations

Prettier 3.9.5 preserves `<>` when an inline link or image has a title and an empty destination, as in `[link](<> "title")`. Dropping `<>` changes how Markdown interprets the title.

### Multiline Liquid expressions in Markdown

Prettier 3.9.3 preserves the closing braces when a Liquid expression ends on a line followed by text.

```markdown
{{ page.title
}} text
```

### Literal dollar signs in Markdown

Prettier 3.9.9 fixes cases where Markdown text containing literal dollar signs (`$`) was parsed as math.

Source batch: `2026-09-prettier-release-notes`.

## Front matter

### Explicit YAML front matter labels

Since 3.3.1, Prettier preserves the explicit `---yaml` opener in Markdown front matter.

```markdown
---yaml
title: Home
---
```

### TOML front matter (Prettier 3.7.0)

Prettier can infer a TOML parser for front matter in Markdown, HTML, and CSS when an appropriate TOML plugin is loaded.

## Lightning Web Components fences

### LWC code fences in Markdown (Prettier 3.9.0)

Use the `lwc` fence label to format Lightning Web Components template syntax inside Markdown.

````markdown
```lwc
<test-this attr={test}>Example</test-this>
```
````
