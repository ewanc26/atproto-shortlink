<p align="center">
  <img src="docs/logo.svg" alt="Link Shortener for AT Protocol" width="160">
</p>

# Link Shortener for AT Protocol

Server-side link shortener powered by your Linkat board. No database — links are fetched from AT Protocol.

> Independent project; see the [trademark notice](TRADEMARKS.md).

> Also available on [Tangled](https://tangled.org/ewancroft.uk/atproto-shortlink)

## How it works

1. You maintain links in [Linkat](https://linkat.blue) (stored in `blue.linkat.board` collection)
2. Service fetches them on-demand from your PDS via Slingshot
3. URLs get a deterministic 10-char, mixed-case hash (e.g., `/aQ3k9zXr2M`)
4. Visiting that short link returns a 301 redirect

## Quick start

```bash
git clone git@github.com:ewanc26/atproto-shortlink
cd atproto-shortlink
pnpm install
```

Copy `.env.example` to `.env` and add your AT Protocol DID:

```ini
ATPROTO_DID=did:plc:your-did-here
```

Find your DID at [pdsls.dev](https://pdsls.dev/).

If you don't have a Linkat board yet, create one at [linkat.blue](https://linkat.blue).

### Test config

```bash
pnpm run test:config
```

Checks that `.env` exists, DID is valid, PDS is reachable, and your Linkat board is accessible.

### Check dependencies

```bash
pnpm run check:deps
```

Verifies that every package imported directly by a script in `scripts/` is declared directly in `package.json`, so a script cannot silently rely on a hoisted transitive dependency.

### Run

```bash
pnpm run dev
```

## Endpoints

| Endpoint      | Method | What it does                  |
| ------------- | ------ | ----------------------------- |
| `/`           | GET    | Service info and link listing |
| `/:shortcode` | GET    | 301 redirect to full URL      |
| `/api/links`  | GET    | All short links as JSON       |

## Deploy

```bash
pnpm run build
pnpm run preview
```

Uses `@sveltejs/adapter-auto` — works with Vercel, Netlify, Cloudflare Pages, or Node.

Set `ATPROTO_DID` in your deployment platform's env vars.

### Config ref

| Variable      | Required | What it is           |
| ------------- | -------- | -------------------- |
| `ATPROTO_DID` | Yes      | Your AT Protocol DID |

## Development

```bash
pnpm run dev     # dev server
pnpm run check   # type check
pnpm run format  # format
pnpm run lint    # lint
```

## Support

If you find this project useful, consider supporting its development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/ewancroft)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-30363D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sponsors/ewanc26)
[![Liberapay](https://img.shields.io/badge/Liberapay-A60000?style=for-the-badge&logo=liberapay&logoColor=white)](https://liberapay.com/ewanc26/)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and the checks required before opening a pull request.

## Licence

AGPLv3 — see [LICENCE](./LICENCE)

Copyright (C) 2025-2026 Ewan Croft (ewanc26).
