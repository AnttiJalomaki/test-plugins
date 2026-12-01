# Images, fonts, and styles

## Responsive images

### Layouts and default styles

**Stable responsive images (5.10.0).**

Remove `experimental.responsiveImages` and replace `image.experimentalDefaultStyles` with `image.responsiveStyles`. Set `image.layout` to `'constrained'`, `'fixed'`, or `'full-width'` for the project default and override it with the `layout` prop on `<Image>` or `<Picture>`.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: { layout: 'constrained', responsiveStyles: true },
});
```

**Experimental responsive image layouts (5.0.0).**

Set `experimental.responsiveImages: true` in `astro.config.mjs` and pass `layout="responsive"` to `<Image>` to generate `srcset` and `sizes` automatically.

```astro
---
import { Image } from 'astro:assets';
import rocket from './rocket.jpg';
---
<Image src={rocket} width={800} height={600} layout="responsive" alt="Rocket" />
```

**Disabling default responsive image styles (5.9.0).**

Since 5.8.1, `image.experimentalDefaultStyles` defaults to `true`. Set it to `false` to supply your own CSS while keeping experimental responsive image attributes, for example when styling images with Tailwind 4 cascade layers.

```js
export default {
  image: { experimentalDefaultStyles: false },
  experimental: { responsiveImages: true },
};
```

**Experimental responsive images in Markdown and MDX (5.4.0).**

With `experimental.responsiveImages` enabled, Astro generates responsive image attributes and styles for Markdown image syntax in Markdown and MDX files.

### Responsive image cascade layer (7.0.1-7.2.4)

Astro places its generated responsive image styles in `@layer astro.images`, so normal declarations in an unlayered rule or a higher-priority layer can override them.

### Priority image loading (5.10.0)

For a critical image, the `priority` prop sets `loading="eager"`, `decoding="sync"`, and `fetchpriority="high"`.

```astro
---
import { Image } from 'astro:assets';
import hero from './hero.jpg';
---
<Image src={hero} alt="Mountain panorama" priority />
```

### Responsive variants in `getImage()` (2026-09-astro-release-notes)

The options type for `getImage()` now requires choosing between `widths` and `densities` when generating responsive variants. Remove one of the options from calls that pass both.

### Experimental image cropping (5.0.0)

With `experimental.responsiveImages` and the default Sharp image service, use `fit="cover"` to crop to the requested dimensions and `position` to control which part of the image is kept.

```astro
---
import { Image } from 'astro:assets';
import logo from './logo.png';
---
<Image src={logo} fit="cover" width={200} height={200} alt="Logo" />
```

## Image sources and services

### Remote image optimization in Markdown and MDX (5.4.0)

Astro optimizes eligible remote images written with Markdown image syntax by default. Use a raw HTML `<img>` tag to opt out for an individual image.

### Redirects during remote image optimization (6.3.0)

Astro follows up to 10 redirects when fetching a remote image for optimization. Every URL in the chain must match `image.domains` or `image.remotePatterns`, and Astro throws if a redirect destination is outside the allowlist.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: { domains: ['example.com', 'cdn.example.com'] },
});
```

### Animated PNG imports (7.2)

Import `.apng` files as image metadata and render them with a native `<img>` to preserve animation. Astro’s image components reject APNG sources, and the content collection `image()` schema recognizes the `apng` format.

```astro
---
import animation from './animation.apng';
---
<img src={animation.src} width={animation.width} height={animation.height} alt="Loading indicator" />
```

### Separate build and runtime image services (2026-10-astro-release-notes)

Set `image.service.build` for dev and prerendered pages, and `image.service.runtime` for deployed on-demand pages and the image endpoint. For example, to pair Sharp with a project’s image CDN service, set `image` in `astro.config.mjs` as follows.

```js
export default {
  image: {
    service: {
      build: { entrypoint: 'astro/assets/services/sharp' },
      runtime: { entrypoint: 'my-image-cdn-service' },
    },
  },
};
```

Integration authors can read the effective runtime service with `'runtime' in service ? service.runtime : service`. `updateConfig()` replaces the service when changing between the single-service and split-service shapes.

### Background color for image transformations (5.17.0)

Pass `background` as a CSS color to `<Image>` or `getImage()` to fill transparent areas when converting to an opaque format such as JPEG.

```astro
---
import { Image } from 'astro:assets';
import product from './product.png';
---

<Image src={product} format="jpeg" background="#f8fafc" alt="Product" />
```

### Sharp resize kernel (5.17.0)

Set `image.service.config.kernel` for the Sharp image service to select a resize kernel site-wide. The default for downsizing is `lanczos3`.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    service: {
      entrypoint: 'astro/assets/services/sharp',
      config: { kernel: 'mks2021' },
    },
  },
});
```

### Sharp codec defaults (6.1.0)

Set per-format Sharp encoder defaults under `image.service.config` for images processed at build time. An explicit per-image `quality` overrides the configured quality.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    service: {
      config: {
        jpeg: { mozjpeg: true },
        webp: { effort: 6, alphaQuality: 80 },
        avif: { effort: 4, chromaSubsampling: '4:2:0' },
        png: { compressionLevel: 9 },
      },
    },
  },
});
```

### Sharp dependency support

**Sharp minimum version (7.2).**

The minimum supported Sharp version is `0.35.4`.

**Sharp installation with pnpm (7.0.1-7.2.4).**

Astro supports Sharp 0.35. When using that version, pnpm can install Sharp without approving its build script in `allowBuilds`.

## SVG components and processing

### Component imports and migration

Import local `.svg` files as components. Props become native `<svg>` attributes and can override the file's dimensions. This required `experimental.svg: true` in 5.0.0:

```astro
---
import Logo from './logo.svg';
---
<Logo width={100} height={100} fill="blue" />
```

For the experimental migration in 5.6.0, SVG components always render inline: set `experimental.svg: true`, remove `mode` from config and component props, replace `title` with `aria-label` and `size` with `width` and `height`, and set `role` explicitly wherever the former default was needed.

```astro
---
import Logo from './logo.svg';
---
<Logo aria-label="Company logo" role="img" width={64} height={64} />
```

Remove `experimental.svg` from `astro.config.mjs` to migrate to stable SVG components (5.7.0).

### Experimental optimization

**Experimental SVG optimizer (6.2.0).**

Replace `experimental.svgo` with `experimental.svgOptimizer` to optimize imported SVG components at build time. Use `svgoOptimizer()` from `astro/config` with optional SVGO settings, or supply an implementation of `SvgOptimizer` to use a different optimizer.

```js
import { defineConfig, svgoOptimizer } from 'astro/config';

export default defineConfig({
  experimental: { svgOptimizer: svgoOptimizer() },
});
```

**Experimental SVG optimization (5.16.0).**

Set `experimental.svgo` to `true` in `astro.config.mjs` to optimize SVG assets during builds using SVGO's recommended settings. Pass an SVGO options object, such as one with a `plugins` list, to customize the optimization.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { svgo: true },
});
```

**SVG ID prefixes (7.2).**

When the experimental `svgOptimizer` uses SVGO’s `prefixIds` plugin, it generates a unique prefix per file so separately imported SVGs can use the same source IDs.

### SVG rasterization requires opt-in (6.3.0)

Astro's Sharp image service now throws when asked to rasterize an SVG, such as when `<Image>` converts it to PNG. Set `image.dangerouslyProcessSVG: true` to enable rasterization for trusted SVG sources.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: { dangerouslyProcessSVG: true },
});
```

## Font configuration and delivery

### Registering and rendering fonts

**Stable font configuration (6.0-guides).**

Register font families in the top-level `fonts` array in `astro.config.mjs`. Built-in provider support includes Adobe, Fontshare, Google Icons, and NPM.

**Experimental Fonts API (5.7.0).**

Define fonts from local files or supported providers such as Google, Fontsource, and Bunny in `experimental.fonts`. Render `Font` from `astro:assets` in the document head with the configured `cssVariable`, then use that variable in CSS.

```js
// astro.config.mjs
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  experimental: {
    fonts: [
      {
        provider: fontProviders.google(),
        name: 'Roboto',
        cssVariable: '--font-roboto',
      },
    ],
  },
});
```

```astro
---
import { Font } from 'astro:assets';
---
<head>
  <Font cssVariable="--font-roboto" preload />
  <style>
    body {
      font-family: var(--font-roboto);
    }
  </style>
</head>
```

### Local font variants (6.0-guides)

With `fontProviders.local()`, define each face in `options.variants` and list its file paths in `src`. Astro tries to infer `weight` and `style` when omitted.

```js
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  fonts: [
    {
      provider: fontProviders.local(),
      name: 'DistantGalaxy',
      cssVariable: '--font-distant-galaxy',
      options: {
        variants: [
          {
            src: ['./src/assets/fonts/DistantGalaxy.woff2'],
            weight: 'normal',
            style: 'normal',
          },
        ],
      },
    },
  ],
});
```

### Selective font downloads (6.0-guides)

Register multiple entries with the same `name`, `cssVariable`, and `provider` to select specific weight and style combinations. Astro merges the entries and downloads only the selected variants.

```js
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  fonts: [
    {
      name: 'Roboto',
      cssVariable: '--font-roboto',
      provider: fontProviders.google(),
      weights: [500, 600],
      styles: ['normal'],
    },
    {
      name: 'Roboto',
      cssVariable: '--font-roboto',
      provider: fontProviders.google(),
      weights: [500],
      styles: ['italic'],
    },
  ],
});
```

### Provider font options (6.0-guides)

The Google provider’s Roboto example defaults to `weights: [400]`, `styles: ['normal', 'italic']`, `subsets: ['latin']`, `formats: ['woff2']`, and `fallbacks: ['sans-serif']`. Set `subsets` or `formats` on the font entry to control which font files are downloaded.

### Astro fonts in Tailwind (6.0-guides)

To use a configured Astro font as `font-sans`, map its CSS variable with `@theme inline` in Tailwind CSS 4 or `theme.fontFamily.sans` in Tailwind CSS 3.

```css
@import "tailwindcss";

@theme inline {
  --font-sans: var(--font-roboto);
}
```

```js
// tailwind.config.mjs (Tailwind CSS 3)
export default {
  content: ['./src/**/*.{astro,html,js,jsx,md,mdx,svelte,ts,tsx,vue}'],
  theme: {
    fontFamily: { sans: ['var(--font-roboto)'] },
  },
};
```

### Font asset caching (6.0-guides)

Astro serves downloaded provider fonts from your site and copies font files to `_astro/fonts` in build output. To clear cached fonts, remove `.astro/fonts` for development or `node_modules/.astro/fonts` for builds.

### Preload filters and variable ranges

**Experimental font preload filters (5.15.0).**

Pass an array of filters to `<Font preload>` to select variants by `weight`, `style`, or `subset`. A variant must match every field in at least one filter, and a weight filter also matches a variable font whose range includes that weight.

```astro
---
import { Font } from 'astro:assets';
---
<Font
  cssVariable="--font-roboto"
  preload={[{ subset: 'latin', style: 'normal' }, { weight: '400' }]}
/>
```

**Variable font preload ranges (2026-11-astro-release-notes).**

A `<Font preload>` weight filter can select a narrower range within a variable font’s weight range. For example, `preload={[{ weight: '400 700' }]}` matches a variable font covering `400 900`.

### Programmatic font data (5.14.0)

With the experimental Fonts API, pass a configured CSS variable to `getFontData()` from `astro:assets` to access the font data and its file URLs. In an endpoint, resolve a source URL against the request origin to fetch the font bytes.

```js
import { getFontData } from 'astro:assets';

export async function GET({ url }) {
  const [font] = getFontData('--font-roboto');
  return fetch(new URL(font.src[0].url, url.origin));
}
```

### Experimental font file URLs during prerendering (6.2.0)

Use `experimental_getFontFileURL(fontPath, requestURL)` from `astro:assets` to fetch the bytes of an Astro-managed font during prerendering, for example when generating an Open Graph image. Read the source path from `fontData` using the font's configured CSS variable.

```js
import { experimental_getFontFileURL, fontData } from 'astro:assets';

export const prerender = true;

export async function GET({ url }) {
  const fontPath = fontData['--font-roboto']?.[0]?.src[0]?.url;
  if (!fontPath) throw new Error('Configured font source is missing.');

  const response = await fetch(experimental_getFontFileURL(fontPath, url));
  return new Response(await response.arrayBuffer());
}
```

### Font provider property validation (2026-10-astro-release-notes)

A custom `FontProvider` can implement `getFontProperties({ familyName })` and return `{ weights, styles, subsets, formats }` for that family. Astro warns when configured values are unavailable. Built-in providers implement the callback, and Astro 8 will require it for custom providers.

### Font provider requests (2026-10-astro-release-notes)

Use the `fetch` function from a font provider's `init(context)` to retry transient API failures. A provider wrapping Unifont can initialize the wrapped provider by passing Astro's context directly, as in `await provider(context)`.

## Style and script output

### Experimental style and script order (5.5.0)

Set `experimental.preserveScriptOrder: true` to emit `<style>` and `<script>` tags in declaration order. Update any tags you reordered to compensate for Astro's previous reversed output.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { preserveScriptOrder: true },
});
```

### Bundling root-relative scripts (2026-11-astro-release-notes)

A root-relative `<script src>` can bundle a project file outside `src/`, such as `/lib/analytics.ts`. Use `is:inline` for a script served from `public/`.

```astro
<script src="/lib/analytics.ts"></script>
```
