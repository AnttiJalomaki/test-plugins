# Upgrading and breaking changes

## Runtime and dependency requirements

### Node.js minimum version

(2026-10-astro-release-notes)

Astro 7.4.0 raised the minimum Node.js version to 22.22.0, and 7.4.2 raised it again to 22.23.4. Starting with 7.4.3, the CLI allows Node.js 22.22.0 or later inside WebContainers.

### Updated Node.js requirements

(5.8.0)

Astro 5.8 requires Node.js 20.3.0 or later in the 20.x line, or Node.js 22.0.0 or later, and temporarily supports Node.js 18.20.8. Use a supported version in local development and CI/CD.

### Dependency upgrades

(6.0.0)

Run Astro on Node.js 22 or newer and update any pinned Vite version to v7. Shiki 4 powers highlighting in `<Code />`, Markdown, and MDX, and content schemas use Zod 4 with `import { z } from 'astro/zod'`.

### Vite 8 configuration compatibility

(7.0.0)

Astro 7 uses Vite 8 with Rolldown, so update any Vite 7 pin or override carried forward from Astro 6. Vite translates existing `esbuild` and `rollupOptions` settings to their Rolldown equivalents.

### Vite 8 compatibility warning

(6.1.0)

`astro dev` warns at startup if Vite 8 is installed at the project root. `astro add cloudflare` adds `"overrides": { "vite": "^7" }` to `package.json` to keep Vite on the supported major version.

### Node.js 18 deprecation on Vercel

(5.15.0)

The Vercel adapter deprecates Node.js 18 in favor of newer LTS versions.

### Sharp minimum version

(7.2)

The minimum supported Sharp version is `0.35.4`.

### Sharp installation with pnpm

(7.0.1-7.2.4)

Astro supports Sharp 0.35. When using that version, pnpm can install Sharp without approving its build script in `allowBuilds`.

### Markdown Remark dependency updates

(7.2.10)

Astro now allows compatible versions of `@astrojs/markdown-remark`, so package managers can pick up updates within the dependency range when resolving the lockfile.

### Astro package dependency ranges

(2026-11-astro-release-notes)

Astro 7.4.12 uses caret (`^`) ranges for its `@astrojs/*` dependencies, allowing a fresh dependency resolution to install newer matching versions.

## Compiler and template behavior

### Rust compiler and template validation

(7.0.0)

The Rust compiler is now the default for `.astro` files and preserves markup as written, reporting unclosed tags and unterminated attributes as errors. JSX whitespace rules apply by default, so insert `{' '}` where a line break between inline elements needs to render as a space.

```astro
<span>Hello</span>{' '}
<span>World</span>
```

### Experimental Rust compiler

(6.0.0)

Install `@astrojs/compiler-rs` and enable `experimental.rustCompiler` to use the Rust compiler for `.astro` files.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({ experimental: { rustCompiler: true } });
```

### JSX whitespace compression

(6.2.0)

Set `compressHTML: 'jsx'` in `astro.config.mjs` to apply JSX whitespace rules to `.astro` templates. Multi-line indented text is joined with spaces between words, while whitespace inside `<pre>` is preserved.

### Dynamic tag name validation

(2026-11-astro-release-notes)

For string tag names in `.astro` dynamic tags, JSX, and MDX, Astro renders only the leading valid element name. It throws if the string starts with no valid name, including when the string is empty.

### Sparse array props in hydrated components

(2026-11-astro-release-notes)

Astro serializes holes in sparse array props as `undefined` when passing the props to hydrated framework components.

## Queued rendering defaults

### Queued rendering configuration

(7.0.0)

Queued rendering is stable and enabled by default, so projects can drop the `experimental.queuedRendering.enabled` opt-in.

(6.0.0)

Set `experimental.queuedRendering.enabled` to opt in to queued component rendering.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { queuedRendering: { enabled: true } },
});
```
