# Resume Website

Personal resume website for Alexey Goretskiy, built with Astro and intended for deployment on Cloudflare Pages.

## Stack

- Astro static site
- Docker Compose for local development
- Cloudflare Pages for production hosting

## Local Development

```bash
docker compose up --build
```

The site will be available at `http://localhost:4321`.

## Cloudflare Pages

Use these settings when connecting the GitHub repository:

- Framework preset: `Astro`
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`

## Editing Content

Main resume content lives in `src/content/profile.ts`.
