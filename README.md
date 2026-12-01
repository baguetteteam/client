# BaguetteOS website

The project website and technical reference for BaguetteOS.

## Pages

- / — project overview and implementation status
- /architecture/ — platform target, boot sequence, and planned system layers
- /build/ — current kernel build requirements and commands

The operating-system source lives in [baguetteteam/os](https://github.com/baguetteteam/os). The website does not claim features that are not present in that repository.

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

Astro generates the static site in dist/.

## Cloudflare Pages

- Repository: baguetteteam/client
- Production branch: main
- Framework preset: Astro
- Build command: npm run build
- Build output directory: dist
- Root directory: /
