# Vidyadeep Classes

![React](https://img.shields.io/badge/React-20232a?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-3178c6) ![Bun](https://img.shields.io/badge/Bun-141414?logo=bun)

A coaching centre website for families comparing academic programmes, exam preparation and campus facilities.

![Homepage](docs/preview.jpg)

## Run locally

```sh
bun install --frozen-lockfile
bun run dev
```

Update navigation and site details in `src/content/`. The page order lives in `src/components/home/HomePage.tsx`. See [design guidance](DESIGN.md) and [product notes](PRODUCT.md) for context.

## Verify

Run `bun run lint` and `bun run build`. Check the mobile menu with Escape, test section links and confirm the visit details before publishing `dist/`.
