# Second Renaissance Ecosystem

Mapping an emerging ecosystem of change agents working on paradigmatic, integrative, and pragmatic approaches to social change.

https://secondrenaissance.net/

## Structure

- `pip/` - Paradigmatic, Integrative, Pragmatic ecosystem mapping (~150 profiles)
- `cohere/` - Cohere+ project profiles (~300 profiles)
- `topics/` - Topic definitions
- `assets/` - Images and other assets

## Build

This site is built with Astro.

```bash
npm install
npm run build
```

The static site is emitted to `dist/`.

## Deploy

Deploy with Cloudflare Pages:

- Build command: `npm run build`
- Build output directory: `dist`
- Production domain: `ecosystem.seedsofrenaissance.org` (moved 19 Dec 2026; `ecosystem.secondrenaissance.net` 301-redirects here via a Cloudflare rule on the secondrenaissance.net zone)
