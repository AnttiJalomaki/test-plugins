# Content, data, and Actions

## Collection configuration and schemas

### TypeScript settings for collections

(5.0-guides)

With Astro's base TypeScript template or a custom config, set both `compilerOptions.strictNullChecks` and `compilerOptions.allowJs` to `true` for collection support.

### Custom validation of collection images

(5.0-guides)

Collection schemas do not support custom image validation via `image().refine()`.

### Generated JSON Schemas for editors

(5.0-guides)

Astro writes each collection's generated schema to `.astro/collections/<name>.schema.json`. Reference it by relative path through `$schema` in a JSON file or through `# yaml-language-server: $schema=...` in YAML with the Red Hat YAML extension for VS Code.

To associate a schema with a whole directory, use these VS Code workspace settings.

```json
{
  "json.schemas": [
    {
      "fileMatch": ["/src/data/authors/**/*.json"],
      "url": "./.astro/collections/authors.schema.json"
    }
  ],
  "yaml.schemas": {
    "./.astro/collections/authors.schema.json": ["/src/data/authors/**/*.yml"]
  }
}
```

## Loading, rendering, and identifying entries

### Custom IDs with `glob()`

(5.0-guides)

Set `slug` in an entry's frontmatter or JSON object to override its filename-derived `id`, including IDs with slashes. To change ID generation across a collection, pass `generateId`, for example to preserve uppercase letters.

```ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';

export const collections = {
  authors: defineCollection({
    loader: glob({
      base: './src/data/authors',
      pattern: '**/*.json',
      generateId: ({ entry }) => entry.replace(/\.json$/, ''),
    }),
  }),
};
```

### Entry IDs and custom parsing with `file()`

(5.0-guides)

`file()` uses the `id` field of each array item or the key of each top-level object property as the entry ID, with each top-level TOML table forming its own entry. An optional `parser` can be async and lets you handle formats such as CSV or extract a collection from nested JSON.

```ts
import { defineCollection } from 'astro:content';
import { file } from 'astro/loaders';

// pets.json contains { "dogs": [{ "id": "poodle" }], "cats": [] }
export const collections = {
  dogs: defineCollection({
    loader: file('src/data/pets.json', { parser: (text) => JSON.parse(text).dogs }),
  }),
};
```

### TOML files in `glob()` collections

(5.12.0)

The built-in `glob()` loader parses `.toml` files automatically. Match them in the loader's `pattern` in `src/content.config.ts`.

```ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';

export const collections = {
  spacecraft: defineCollection({
    loader: glob({ base: './src/content/spacecraft', pattern: '*.toml' }),
  }),
};
```

### Raw content bodies in `glob()` collections

(5.17.0)

Set `retainBody: false` to omit the raw body from the data store, leaving `entry.body` undefined. `entry.filePath` remains available, and Markdown still provides `entry.rendered.html`. The default is `true`.

```ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';

const blog = defineCollection({
  loader: glob({ base: './src/content/blog', pattern: '**/*.md', retainBody: false }),
});

export const collections = { blog };
```

### Deferred rendering in `glob()` collections

(7.0.1-7.2.4)

Set `deferRender: true` to render entries such as Markdown when a page renders them. The default is `false`, which renders them during content sync and caches the HTML.

```ts
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';

export const collections = {
  docs: defineCollection({
    loader: glob({ base: 'src/content/docs', pattern: '**/*.md', deferRender: true }),
  }),
};
```

### Rendering Markdown in content loaders

(5.9.0)

Call the loader context's `renderMarkdown()` to apply the project's Markdown settings and plugins. Store the returned `{ html, metadata }` as the entry's `rendered` value so pages can call `render(entry)` from `astro:content` and display `<Content />`.

```ts
import type { Loader } from 'astro/loaders';
import { loadFromCMS } from './cms';

export const postsLoader: Loader = {
  name: 'cms-posts',
  async load({ renderMarkdown, store }) {
    const posts = await loadFromCMS();
    store.clear();
    for (const post of posts) {
      store.set(post.id, {
        id: post.id,
        data: post,
        rendered: await renderMarkdown(post.content),
      });
    }
  },
};
```

### Duplicate content ID policy

(7.0.1-7.2.4)

`prerenderConflictBehavior` also applies to duplicate entry IDs from `glob()` and `file()`. Use `'error'` to fail content sync or `'ignore'` to suppress the warning.

### Content entry digests

(7.0.1-7.2.4)

`getCollection()` and `getEntry()` return `CollectionEntry` objects with an optional `digest`. Treat it as an opaque change token supplied by the loader and provide a separate data key if the loader omits it and you need that page to be cached.

## Collection storage

### Experimental chunked storage and default size

(7.0.1-7.2.4)

`experimental.collectionStorage` defaults to `'single-file'`, which writes `.astro/data-store.json`. Use `'chunked'` to split large stores into files under `.astro/data-store/`, or configure the chunk size in bytes.

```js
export default {
  experimental: { collectionStorage: { type: 'chunked', chunkSize: 1024 * 1024 } },
};
```

(7.1)

Experimental chunked collection storage uses a default chunk size of 10 MB, which matters on hosts with per-file size limits.

## Live collections

### Stable live collections

(6.0.0)

Remove `experimental.liveContentCollections` when upgrading. Live collections are available without the opt-in flag.

### Live collection loaders

(5.0-guides)

Export the `collections` object from `src/live.config.ts`, using `defineLiveCollection()` from `astro:content` with a custom or third-party loader whose `loadCollection` and `loadEntry` methods return data directly at request time. If supplied, a Zod `schema` validates and transforms the data at runtime, and its inferred type takes precedence over the loader's type.

### Querying and rendering live entries

(5.0-guides)

Configure an adapter and render the page on demand, setting `export const prerender = false` for a page in static output mode. `getLiveCollection(name, filter)` returns `{ entries, error }` and accepts a loader-specific optional filter, while `getLiveEntry(name, id)` returns `{ entry, error }`.

If the loader supplies `rendered` on an entry, call `render(entry)` and display its `<Content />` component. Use build-time collections for MDX processing or image optimization.

### Experimental live collection opt-in and entry filters

(5.10.0)

Enable `experimental.liveContentCollections` in `astro.config.mjs` to use live collections in 5.10. When a loader defines a typed entry filter, pass that object as the second argument to `getLiveEntry()`.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { liveContentCollections: true },
});
```

```ts
import { getLiveEntry } from 'astro:content';

const { entry, error } = await getLiveEntry('products', {
  uuid: '00000000-0000-4000-8000-000000000001',
});
```

### Live collection errors

(5.0-guides)

Live queries return loader-supplied errors through `error`. The built-in classes from `astro/content/runtime` distinguish a missing entry (`LiveEntryNotFoundError`), schema mismatch (`LiveCollectionValidationError`), invalid cache hint (`LiveCollectionCacheHintError`), and uncaught loader error (`LiveCollectionError`).

```astro
---
export const prerender = false;
import { getLiveEntry } from 'astro:content';
import { LiveEntryNotFoundError } from 'astro/content/runtime';

const { entry, error } = await getLiveEntry('products', Astro.params.id);
if (error) {
  return new Response(null, {
    status: error instanceof LiveEntryNotFoundError ? 404 : 500,
  });
}
---
<h1>{entry.data.name}</h1>
```

## Actions and input types

### Action input schema type

(5.16.0)

Import `ActionInputSchema` from `astro:actions` to extract an action's Zod schema type. Use `z.input` with that schema type to infer the input value type for form helpers.

```ts
import { defineAction, type ActionInputSchema } from 'astro:actions';
import { z } from 'astro/zod';

const contact = defineAction({
  accept: 'form',
  input: z.object({ email: z.string().email() }),
  handler: ({ email }) => ({ email }),
});

type ContactSchema = ActionInputSchema<typeof contact>;
type ContactInput = z.input<ContactSchema>;
```

### Stable React 19 Action state helpers

(5.14.0)

Replace `experimental_withState` and `experimental_getActionState` with `withState` and `getActionState` from `@astrojs/react/actions`. Wrap the Astro Action for React's `useActionState()` to track its result in a progressively enhanced form, and read the previous state in the Action handler with `getActionState<number>(ctx)` for a numeric state.

```tsx
import { actions } from 'astro:actions';
import { withState } from '@astrojs/react/actions';
import { useActionState } from 'react';

// actions.like takes postId and returns the updated count.
export function Like({ postId }: { postId: string }) {
  const [likes, submit, pending] = useActionState(withState(actions.like), 0);
  return (
    <form action={submit}>
      <input type="hidden" name="postId" value={postId} />
      <button disabled={pending}>{likes} likes</button>
    </form>
  );
}
```

### Invalid action requests

(2026-10-astro-release-notes)

Astro Actions return `400 BAD_REQUEST` for malformed JSON bodies and `404 NOT_FOUND` for action names with invalid percent-encoding.

## Astro DB

### Typed enums for Astro DB text columns

(5.13.0)

The `enum` option on a text column narrows its generated TypeScript type to the listed string literals. Validate values at runtime in your application code.

```ts
import { column, defineTable } from 'astro:db';

const User = defineTable({
  columns: {
    rank: column.text({ enum: ['user', 'mod', 'admin'] }),
  },
});
```

### Astro DB web driver

(5.14.0)

Set `mode: 'web'` on `@astrojs/db` to use the web libSQL client in runtimes such as Cloudflare workerd or Deno. The default mode is `'node'`.

```js
import db from '@astrojs/db';

export default {
  integrations: [db({ mode: 'web' })],
};
```
