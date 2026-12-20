# Images, CSS, and Assets

## Image optimization and configuration

### Image quality warnings
Version boundary: Changed in 15.5.0

If `images.qualities` is unset, `next/image` warns when `quality` is anything other than `75`. Include the quality values you use in `images.qualities` to prepare for the default allowlist of `[75]` in Next.js 16.

```ts
// next.config.ts
export default {
  images: { qualities: [75, 100] },
}
```

Source: <https://nextjs.org/blog/next-15-5>

### Local image query warnings
Version boundary: Changed in 15.5.0

`next/image` warns when a local `src` contains a query string and `images.localPatterns` is unset. Next.js 16 requires an explicit pattern for these URLs. Omit `search` to allow any query string, set it to `''` to disallow query strings, or specify an exact query such as `'?v=1'`.

```ts
// next.config.ts
export default {
  images: {
    localPatterns: [{ pathname: '/photo.jpg', search: '?v=1' }],
  },
}
```

Source: <https://nextjs.org/blog/next-15-5>

### Image cache lifetime
Version boundary: Changed in 16.0.0

The default `images.minimumCacheTTL` for optimized images rises from 60 seconds to 14,400 seconds (four hours).

Source: <https://nextjs.org/blog/next-16>

### Default image widths
Version boundary: Changed in 16.0.0

The default `images.imageSizes` array drops the 16-pixel width.

Source: <https://nextjs.org/blog/next-16>

### Image quality coercion
Version boundary: Changed in 16.0.0

`next/image` maps the `quality` prop to the nearest value in `images.qualities`.

Source: <https://nextjs.org/blog/next-16>

### Image optimizer redirect limit
Version boundary: Changed in 16.0.0

The image optimizer now follows up to three redirects by default. Set `images.maximumRedirects` to `0` to disable redirect following.

Source: <https://nextjs.org/blog/next-16>

### AVIF image optimization disabled
Version boundary: Changed in 15.5.24

The patched releases disable AVIF optimization in the Image Optimization API until the upstream security fix reaches Next.js.

Source: <https://nextjs.org/blog/august-2026-security-release>

### AVIF image optimization restored with newer `sharp` versions
Version boundary: Changed in 15.5.25

Next.js re-enables AVIF image optimization when a newer version of `sharp` is installed.

Source: <https://github.com/vercel/next.js/releases/tag/v15.5.25>

### AVIF image optimization restored on 16.3
Version boundary: Changed in 16.3.4

The Image Optimization API can produce AVIF again on the 16.3 release line.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.4>

### MozJPEG image optimization
Version boundary: Added in 16.4.0

Opt into MozJPEG for JPEG image optimization with `export default { experimental: { imgOptMozjpeg: true } }`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Default image pixel limit
Version boundary: Changed in 16.6.0-canary.27

The default image pixel limit is 8,192 × 8,192 pixels. AVIF uses one quarter of that pixel budget.

Source: <https://github.com/vercel/next.js/releases>

### TIFF image optimization
Version boundary: Changed in 16.6.0-canary.21

The Next.js Image Optimizer bypasses optimization for TIFF inputs.

Source: <https://github.com/vercel/next.js/releases>

## Metadata, image responses, and icons

### Pinterest Rich Pins
Version boundary: Added in 15.3.0

Next.js now supports Pinterest Rich Pins, which use page metadata to show extra details on pins.

Source: <https://nextjs.org/blog/next-15-3>

### Asynchronous metadata image arguments
Version boundary: Changed in 16.0.0

In a metadata image route, use `await params` before reading the route parameters. When `generateImageMetadata` supplies an image ID, the image handler receives `id` as a `Promise<string>`, so read it with `await id`.

Source: <https://nextjs.org/blog/next-16>

### `ImageResponse` CSS support and default font
Version boundary: Changed in 16.2.0

`ImageResponse` adds support for inline CSS variables, `text-indent`, `text-decoration-skip-ink`, `box-sizing`, `display: contents`, `position: static`, and percentage values for `gap`. The default font changes from Noto Sans to Geist Sans.

Source: <https://nextjs.org/blog/next-16-2>

### Multiple formats for app icons
Version boundary: Added in 16.2.0

Icon files with the same base name and different extensions, such as `app/icon.png` and `app/icon.svg`, produce separate `<link>` tags so browsers can use a supported format.

Source: <https://nextjs.org/blog/next-16-2>

### Default `ImageResponse` renderer
Version boundary: Changed in 16.6.0-canary.21

`ImageResponse` defaults to `resvg`.

Source: <https://github.com/vercel/next.js/releases>

## CSS and PostCSS configuration

### Lightning CSS transpilation controls
Version boundary: Added in 16.2

With `experimental.useLightningcss`, use experimental `lightningCssFeatures.include` and `.exclude` to force selected CSS features to always or never transpile, respectively.

```ts
// next.config.ts
export default {
  experimental: {
    useLightningcss: true,
    lightningCssFeatures: { include: ['light-dark'], exclude: ['nesting'] },
  },
}
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### TypeScript PostCSS configuration
Version boundary: Added in 16.2

Turbopack can load `postcss.config.ts` alongside the supported `.js` and `.cjs` variants.

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Package-local PostCSS configuration
Version boundary: Added in 16.3.0

With `export default { experimental: { turbopackLocalPostcssConfig: true } }` in `next.config.ts`, Turbopack resolves the closest PostCSS config to each CSS file and falls back to the project root.

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Tailwind version in new projects
Version boundary: Changed in 16.4.6

`create-next-app` pins Tailwind CSS to `4.3.3` when scaffolding a project with Tailwind CSS.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.6>

## Static assets

### Immutable static asset reuse
Version boundary: Added in 16.3

Reuse of immutable static assets across deployments is opt-in.

Source: <https://nextjs.org/blog/next-16-3>

### Immutable assets in static exports
Version boundary: Added in 16.4.0

Immutable static assets are supported when the app is built with `output: 'export'`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>
