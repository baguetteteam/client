# BaguetteOS website

Official website for the BaguetteOS operating system project.

## Development

Requirements: Node.js 20.3 or newer.

```sh
npm install
npm run dev
```

## Production build

```sh
npm run build
npm run preview
```

Astro generates the static site in `dist/`.

## Cloudflare Pages

- Repository: `baguetteteam/client`
- Production branch: `main`
- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`
