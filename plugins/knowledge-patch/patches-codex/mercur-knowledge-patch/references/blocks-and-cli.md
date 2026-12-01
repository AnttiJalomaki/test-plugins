# Blocks and CLI

## Installing optional marketplace features

### Official registry blocks

(2.0.0) Install optional features by registry ID. The official registry includes `reviews`, `product-import-export` (bulk product CSV), `team-management`, `wishlist`, `vendor-notifications`, `algolia`, `requests` (request and quotation workflows), and `vendor-chat` (real-time vendor messaging).

## Configuring, inspecting, and building blocks

### Block and registry CLI

(2.0.0) The `mercurjs` CLI initializes block configuration, searches and inspects registry entries, installs blocks, compares local source with the registry, and generates TypeScript types from API routes.

```bash
mercurjs init
mercurjs search -q "payment"
mercurjs view reviews
mercurjs add reviews wishlist vendor-chat
mercurjs diff reviews
mercurjs codegen
```

The `basic` template scaffolds a marketplace with both panels, `registry` scaffolds a custom registry, and `plugin` scaffolds a reusable Medusa plugin. Run `mercurjs build` in a registry project to build it.

## Project-local development guidance

### Project-local migration and development guides

(2.0.0) Templates include `.ai/skills/migration-guide` for 1.x to 2.0 migration procedures. The same directory contains guides for the CLI and blocks (`mercur-cli`, `mercur-blocks`) and panel conventions (`medusa-ui-conformance`, `admin-page-ui`, `admin-form-ui`, `admin-tab-ui`).
