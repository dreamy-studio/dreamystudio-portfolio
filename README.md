# dreamystudio-portfolio

Personal portfolio for Dreamy Studio (game programmer + frontend web developer).

Live: https://dreamystudio.vercel.app

A one-page portfolio with project pages, prerendered with `vite-ssg`. Built with Vue 3, TypeScript, Tailwind CSS v4, GSAP and vue-i18n, styled with a Material 3 token layer over Catppuccin (Mocha/Latte) and 14 runtime accents.

## Stack

- Vue 3 + `<script setup>` + TypeScript (strict)
- Vite 8 + `vite-ssg` + vue-router 5
- Tailwind CSS v4 + Catppuccin + Material 3 role tokens (`src/styles/tokens.css`)
- GSAP 3
- vue-i18n (typed messages, URL-derived locale)
- Vercel Analytics + Speed Insights

## Local development

Requires Node 26 and pnpm 12.28.0 (pinned in `.mise.toml`).

```bash
mise install      # optional
pnpm install
pnpm dev          # http://localhost:5173
```

## Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start dev server |
| `pnpm build` | Type-check, prerender routes, generate sitemap + OG cards |
| `pnpm preview` | Serve `dist/` with clean URLs / real 404 handling |
| `pnpm lint:check` | ESLint + style-token guard |
| `pnpm type-check` | `vue-tsc --noEmit` |
| `pnpm check` | lint:check + type-check |

## Project structure

```text
docs/
├── architecture.md          # Technical map and invariants
├── content.md               # Content/i18n/project rules
└── design/style-guide.md    # Visual rulebook
public/                      # Static public assets
scripts/                     # gen-sitemap, gen-og, serve-dist, check-style-tokens
src/
├── main.ts                  # ViteSSG bootstrap
├── App.vue                  # App shell + route-aware analytics
├── router/                  # Routes, aliases, scroll behavior
├── views/                   # Home, Projects, Project detail, 404
├── components/              # layout / sections / projects / ui
├── composables/             # theme, accent, locale, scroll, motion
├── seo/                     # usePageSeo, site URL, OG mapping
├── i18n/                    # typed locales (en/es)
├── data/                    # profile/projects/skills/experience/accents
├── styles/tokens.css        # Material 3 roles + type + motion tokens
└── types/                   # Shared types
```

## How it works

- **Routes:** `/` is a one-page deck (hero/about/skills/projects preview/experience/contact). `/projects` and `/projects/:slug` are detail routes. Spanish mirrors use `/es/...` aliases. Unknown paths return a real 404.
- **SEO:** `usePageSeo()` owns head metadata. Build prerenders every route and generates `sitemap.xml`, `robots.txt`, and OG cards.
- **Design:** components use Material 3 role tokens over Catppuccin; accent is decorative, not text/meaning. See `docs/design/style-guide.md`.
- **Content:** edit `src/data/*.ts` and both locale files (`src/i18n/locales/en.json`, `es.json`). Keep project status honest; no fake screenshots.
- **Analytics:** pageviews are emitted manually on route-path changes (`App.vue`) so Vercel Analytics groups routes correctly.

## Manual verification

Before publishing changes:

1. `pnpm lint:check && pnpm build`
2. `pnpm preview`
3. Check affected routes in English and Spanish, desktop and mobile widths
4. If you touched SEO/content, confirm titles/canonical/OG/sitemap output
5. If you touched theme/motion, confirm Mocha/Latte, accents, focus, and reduced-motion

## License

MIT
