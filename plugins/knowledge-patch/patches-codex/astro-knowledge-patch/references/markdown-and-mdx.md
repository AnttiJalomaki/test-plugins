# Markdown and MDX

## Markdown processors and plugins

### Default Markdown and MDX processor

(7.0.0)

Sätteri is now the default for Markdown and MDX, so explicitly select `unified()` in `markdown.processor` to keep using remark or rehype plugins. Sätteri enables GFM by default, and `satteri({ features: { math: true, headingAttributes: true } })` enables math and heading attributes.

### Pluggable Markdown processors

(6.4.0)

Use `markdown.processor` to select the Markdown pipeline, which defaults to `unified()` from `@astrojs/markdown-remark`. Pass `remarkPlugins`, `rehypePlugins`, `remarkRehype`, `gfm`, and `smartypants` to `unified()` because the corresponding top-level `markdown` options are deprecated and will be removed in Astro 8.0.

```js
import { defineConfig } from 'astro/config';
import { unified } from '@astrojs/markdown-remark';
import remarkToc from 'remark-toc';

export default defineConfig({
  markdown: { processor: unified({ remarkPlugins: [remarkToc] }) },
});
```

### Sätteri Markdown processor

(6.4.0)

Run `npm install @astrojs/markdown-satteri` and select `satteri()` as the Markdown processor. If your project uses remark or rehype plugins, keep `unified()` or port the plugins to Sätteri's MDAST or HAST plugin API.

```js
import { defineConfig } from 'astro/config';
import { satteri } from '@astrojs/markdown-satteri';

export default defineConfig({
  markdown: { processor: satteri({ features: { directive: true } }) },
});
```

### SmartyPants transformation options

(6.1.0)

Pass an options object to `markdown.smartypants` to configure individual Markdown punctuation transformations. Set `quotes: false` in the object to disable quote conversion.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  markdown: {
    smartypants: {
      dashes: 'oldschool',
      openingQuotes: { double: '«', single: '‹' },
      closingQuotes: { double: '»', single: '›' },
      ellipses: 'unspaced',
    },
  },
});
```

### Per-language Markdown highlighting exclusions

(5.5.0)

Set `markdown.syntaxHighlight.excludeLangs` to skip highlighting for selected fenced code block languages. This lets a rehype plugin render Mermaid diagrams while Shiki continues highlighting other code blocks.

```js
import { defineConfig } from 'astro/config';
import rehypeMermaid from 'rehype-mermaid';

export default defineConfig({
  markdown: {
    syntaxHighlight: { type: 'shiki', excludeLangs: ['mermaid'] },
    rehypePlugins: [rehypeMermaid],
  },
});
```

### Experimental Markdown heading ID compatibility

(5.5.0)

Set `experimental.headingIdCompat: true` to retain trailing dashes in generated Markdown heading IDs for compatibility with GitHub and npm anchors.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { headingIdCompat: true },
});
```

## Frontmatter

### TOML frontmatter in Markdown and MDX

(5.2.0)

Delimit TOML frontmatter with `+++` in Markdown or MDX. Astro parses it automatically in standalone files and content collection entries.

```markdown
+++
title = "Release notes"
+++

Release details go here.
```

### YAML timestamps and merge keys

(2026-10-astro-release-notes)

Astro's YAML parsing supports timestamps and merge keys (`<<`), including in Markdown, MDX, and Markdoc frontmatter.

## Markdown images

### Remote image optimization in Markdown and MDX

(5.4.0)

Astro optimizes eligible remote images written with Markdown image syntax by default. Use a raw HTML `<img>` tag to opt out for an individual image.

### Experimental responsive images in Markdown and MDX

(5.4.0)

With `experimental.responsiveImages` enabled, Astro generates responsive image attributes and styles for Markdown image syntax in Markdown and MDX files.

## Scripts, styles, and dynamic content

### Dynamic scripts and styles in MDX

(2026-09-astro-release-notes)

Astro now escapes dynamic children of MDX `<script>` and `<style>` tags. Literal markup, including markup inserted by remark or rehype plugins, remains raw. To render a trusted dynamic value as raw markup, use `set:html`.

```mdx
<script set:html={trustedScript}></script>
```

### Bundling root-relative scripts

(2026-11-astro-release-notes)

A root-relative `<script src>` can bundle a project file outside `src/`, such as `/lib/analytics.ts`. Use `is:inline` for a script served from `public/`.

```astro
<script src="/lib/analytics.ts"></script>
```

### Experimental style and script order

(5.5.0)

Set `experimental.preserveScriptOrder: true` to emit `<style>` and `<script>` tags in declaration order. Update any tags you reordered to compensate for Astro's previous reversed output.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { preserveScriptOrder: true },
});
```
