# Architecture

## Snapshot

- **Product:** personal portfolio for Dreamy Studio (game programmer + frontend web developer).
- **Live:** `https://dreamystudio.vercel.app` (Vercel project `dreamystudio`, repo `dreamystudio-portfolio`).
- **Stack:** Vue 3 + `<script setup>` + TypeScript (strict), Vite 8, `vite-ssg`, vue-router 5, vue-i18n 11, Tailwind CSS v4, GSAP 3, Vercel Analytics + Speed Insights.
- **Design system:** Catppuccin Mocha/Latte palette under a Material 3 token layer. Source of truth: `src/styles/tokens.css` and `docs/design/style-guide.md`.

## Commands

Use pnpm (`pnpm@12.28.0`, Node `26.x`, both pinned in `.mise.toml`).

| Command | Purpose |
|---|---|
| `pnpm dev` | Vite dev server (port 5173). |
| `pnpm build` | `vue-tsc -b && vite-ssg build && node scripts/gen-sitemap.ts && node scripts/gen-og.ts`. Real production gate. |
| `pnpm preview` | Serves `dist/` with `scripts/serve-dist.ts` (clean URLs, real 404). Do not use `vite preview`. |
| `pnpm lint` | ESLint `--fix` + `scripts/check-style-tokens.ts`. |
| `pnpm lint:check` | ESLint + style-token guard, no fixes. |
| `pnpm type-check` | `vue-tsc --noEmit`. |
| `pnpm check` | `lint:check` + `type-check`. |

## Project map

```text
src/
├── main.ts                  # ViteSSG bootstrap (theme/accent/i18n/router)
├── App.vue                  # Layout + cursor + route-aware analytics
├── style.css                # Tailwind + Catppuccin + token wiring
├── styles/tokens.css        # Material 3 roles / type / shape / elevation / motion
├── router/                  # Route table, aliases, scroll behavior, nav helpers
├── views/                   # HomeView, ProjectsView, ProjectDetailView, NotFoundView
├── components/
│   ├── layout/              # AppLayout, AppHeader, AppFooter, AppTopBar, MobileNav
│   ├── sections/            # Hero, About, Skills, Projects, Experience, Contact
│   ├── projects/            # ProjectGrid, ProjectCard, ProjectArt
│   └── ui/                  # AppButton/IconButton/Chip/Card/Dialog, toggles...
├── composables/             # theme, accent, locale, scroll/reveal/deck, motion
├── seo/                     # SITE_URL, OG image mapping, usePageSeo
├── i18n/                    # vue-i18n setup, typed messages, locale-path helpers
├── data/                    # profile, projects, skills, experience, accents
├── types/                   # Shared TS types
└── directives/              # vHoverGsap
scripts/                     # gen-sitemap, gen-og, serve-dist, check-style-tokens
docs/design/style-guide.md   # Visual rulebook
```

## Routing and locale

- Routes are declared in `src/router/routes.ts`. Never add a `:locale` param or duplicate route names.
- English lives at `/...`; Spanish mirrors at `/es/...` via route `alias` and helpers in `src/i18n/locale-path.ts`.
- `useLocale()` reads/writes locale through the URL. Pushing the twin alias of the current route may require `force: true`.
- Home (`/`) is the one-page deck: hero, about, skills, projects preview, experience, contact. `meta.deck = true` enables desktop-only proximity snap.
- Secondary routes: `/projects`, `/projects/:slug` (`meta.deck = false`, normal scroll) and catch-all 404.
- After client navigation, focus moves to `<main id="main" tabindex="-1">`. Header active state comes from `useActiveSection(...)` on the home deck.

## SSG, metadata, and deploy

- `src/main.ts` uses `ViteSSG(...)`. `useTheme()`/`useAccent()` are browser-guarded via `src/composables/isBrowser.ts`.
- `index.html` keeps pre-JS defaults (`lang`, `class`, theme-color) and `history.scrollRestoration = 'manual'` before module load.
- Per-route head is owned by `src/seo/usePageSeo.ts` + `seo.*`/`site.name` locale keys. Never write `document.title` manually.
- `SITE_URL` comes from `VITE_SITE_URL` (fallback in `src/seo/site.ts`: `https://dreamystudio.vercel.app`).
- `pnpm build` prerenders route HTML and then generates `sitemap.xml`/`robots.txt` and 1200×630 OG PNGs.
- Vercel serves prerendered clean URLs (`vercel.json` has only `cleanUrls`/`trailingSlash`). Unknown paths resolve to `404.html` with real 404 status.
- Deploy model: Vercel Git integration builds on push. `main` → production; other branches → preview.

## Motion and accessibility

- `useScrollReveal` animates `[data-reveal]` elements with GSAP ScrollTrigger and respects `prefers-reduced-motion`.
- `useAmbientLoop` and `useDeckSnap` also gate behavior behind reduced-motion/viewport rules.
- Keep keyboard access, visible focus, 44×44 icon targets, and skip/focus behavior intact.
- Avoid decorative motion or color choices that reduce readability/contrast.

## Analytics

- `src/App.vue` uses `inject({ disableAutoTrack: true })` from `@vercel/analytics` and emits `pageview({ route: computeRoute(...), path })` on `route.path` changes.
- `<SpeedInsights />` is mounted from `@vercel/speed-insights/vue`.
- Do not switch to plain `inject()` or the `/vue` `<Analytics />` component; they break route grouping or double-count hash navigation.

## SSR/prerender safety

- Any `window`/`document`/`localStorage` access at module scope or during setup breaks SSG. Guard with `isBrowser` or move to `onMounted`.
- Keep route/head/i18n logic deterministic across server render and hydration.
