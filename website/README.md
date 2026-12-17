# twilight-website

Marketing site for Twilight — landing page, Privacy Policy, Support, and Terms of Use. Built with [Astro](https://astro.build) + Tailwind CSS v4, static output, zero JS framework.

## Develop

```sh
npm install
npm run dev
```

## Build

```sh
npm run build   # outputs to dist/
npm run preview # serve the production build locally
```

## Deploy to Cloudflare Workers

Static assets-only Worker `twilight-site` at https://twilight.nandan.fyi. From this directory:

```sh
npm run build
npm run deploy   # runs cf deploy
```

## Before going live

- Replace the `#` placeholder Mac App Store links in `src/pages/index.astro` with the real App Store URL once the listing is approved.
- Update `lastUpdated` in `src/pages/privacy.astro` and `src/pages/terms.astro` if their content changes after launch.
