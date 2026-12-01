# Images, CSS, and Assets

## Image quality, URLs, and optimizer defaults

### Image quality warnings (15.5.0)

In 15.5, `next/image` warns when `quality` differs from `75` and `images.qualities` is unset. Set an explicit allowlist in `next.config.ts` to keep using other quality values in 16, where the default allowlist is `[75]`.

```ts
export default {
  images: { qualities: [75, 100] },
}
```

### Image quality coercion (16.0.0)

`next/image` maps the `quality` prop to the closest value in `images.qualities`.

### Local image query warnings (15.5.0)

In 15.5, a local `next/image` source with a query string warns when `images.localPatterns` is unset. Set `search` to allow an exact query in 16, omit it to allow any query, or set it to `''` to allow only URLs without query strings.

```ts
export default {
  images: {
    localPatterns: [
      { pathname: '/photo.jpg', search: '?v=1' },
      { pathname: '/assets/**', search: '' },
    ],
  },
}
```

### Image cache and size defaults (16.0.0)

The default `images.minimumCacheTTL` rises from 60 to 14,400 seconds. The default `images.imageSizes` list drops the 16-pixel width.

### Image optimizer network options (16.0.0)

The image optimizer blocks local IP addresses by default and follows up to three redirects. Set `images.maximumRedirects` to `0` to stop following redirects, or enable `images.dangerouslyAllowLocalIP` when you intentionally optimize images from a private network.

## AVIF availability and JPEG encoding

### AVIF optimization temporarily disabled (15.5.24)

The patched releases disable AVIF optimization in the Image Optimization API pending an upstream fix. [GHSA-2xp9-vwfh-vxw4](https://github.com/vercel/next.js/security/advisories/GHSA-2xp9-vwfh-vxw4)

### AVIF optimization restored with newer `sharp` (15.5.25)

The Image Optimization API can produce AVIF images again when a newer version of `sharp` is installed. [Release notes](https://github.com/vercel/next.js/releases/tag/v15.5.25)

### AVIF optimization restored (16.3.4)

Next.js 16.3.4 restores AVIF output in the Image Optimization API after it was temporarily disabled in 16.3.3. [Release notes](https://github.com/vercel/next.js/releases/tag/v16.3.4)

### MozJPEG image optimization (2026-10-next-release-notes)

Set `experimental.imgOptMozjpeg` to `true` to use MozJPEG for JPEG output from the Image Optimization API.

## Metadata images and app icons

### Asynchronous metadata image inputs (16.0.0)

Await `params` in the metadata image handler. When `generateImageMetadata` defines image variants, the handler also receives `id` as a `Promise<string>`.

```tsx
// app/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export function generateImageMetadata() {
  return [{ id: 'card', alt: 'Article card', size: { width: 1200, height: 630 } }]
}

export default async function Image({ params, id }: {
  params: Promise<{ slug: string }>
  id: Promise<string>
}) {
  const { slug } = await params
  return new ImageResponse(<div>{`${slug} (${await id})`}</div>)
}
```

### `ImageResponse` CSS support and default font (16.2.0)

`ImageResponse` now supports inline CSS variables, `text-indent`, `text-decoration-skip-ink`, `box-sizing`, `display: contents`, `position: static`, and percentages for `gap`. The default font changes from Noto Sans to Geist Sans.

### Multiple formats for app icons (16.2.0)

Use files such as `app/icon.svg` and `app/icon.png` together. Next.js emits a separate `<link>` for each format so browsers can use a supported icon.

## Stylesheet configuration

### Lightning CSS feature overrides (16.2-guide)

With `experimental.useLightningcss`, use `lightningCssFeatures.include` and `exclude` to force or skip transpilation for specific features regardless of the Browserslist targets.

```ts
export default {
  experimental: {
    useLightningcss: true,
    lightningCssFeatures: { include: ['light-dark'], exclude: ['nesting'] },
  },
}
```

### TypeScript PostCSS configuration (16.2-guide)

Turbopack now loads `postcss.config.ts`.

### Package-local PostCSS configuration (16.3.0)

Set `experimental.turbopackLocalPostcssConfig: true` to make Turbopack use the PostCSS config closest to each CSS file, with the project root config as a fallback.

### Tailwind version in new projects (2026-11-next-release-notes)

`create-next-app@16.4.6` pins Tailwind CSS to `4.3.3` when scaffolding a project with Tailwind. [16.4.6 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.6)

## Script integrity and CSP nonces

### Subresource Integrity in Turbopack (16.2-guide)

Turbopack builds now support `experimental.sri` to generate script hashes the browser can verify.

```ts
export default { experimental: { sri: { algorithm: 'sha256' } } }
```

### CSP nonces for loading and template scripts (2026-09-next-release-notes)

Next.js 16.3.5 applies the Content Security Policy nonce to script tags emitted for `loading` and `template` files so those scripts can run under a nonce-based policy. [16.3.5 release notes](https://github.com/vercel/next.js/releases/tag/v16.3.5)

### CSP nonce on resumed Turbopack pages (2026-11-next-release-notes)

In 16.4.4, the Turbopack shared-runtime bootstrap script receives the Content Security Policy nonce when a partially prerendered page resumes rendering. [16.4.4 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.4)
