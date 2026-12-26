# AGENTS.md

Vue 3 (Composition API + `<script setup>`) + Vite + strict TypeScript personal portfolio. Tailwind CSS v4, GSAP, vue-i18n v11, Catppuccin + Material 3 tokens.

## Read first

- `docs/architecture.md` — stack, commands, project map, routing/SSG/SEO/analytics/deploy.
- `docs/content.md` — data, bilingual copy, project honesty rules, assets.
- `docs/design/style-guide.md` — visual rulebook (Material 3 roles over Catppuccin).

`docs/superpowers/` is historical planning/archive material; do not treat it as active work.

## Commands

Use **pnpm** (`pnpm@12.28.0`, Node `26.x`, pinned in `.mise.toml`).

- `pnpm dev` — dev server (port 5173)
- `pnpm build` — `vue-tsc -b && vite-ssg build && node scripts/gen-sitemap.ts && node scripts/gen-og.ts` (real production gate)
- `pnpm preview` — serves `dist/` via `scripts/serve-dist.ts` (clean URLs, real 404). Not `vite preview`.
- `pnpm type-check` — `vue-tsc --noEmit`
- `pnpm lint` — ESLint `--fix` + token guard
- `pnpm lint:check` — ESLint + token guard (no fix)
- `pnpm check` — lint:check + type-check

No automated browser test suite. Before concluding a change, run the checks that match the risk (minimum `pnpm lint:check && pnpm build` for code changes) and do a manual preview of affected routes.

## Project invariants

- **Imports:** use `@/` for `src/` imports.
- **TypeScript:** strict; `verbatimModuleSyntax` means type-only imports use `import type`. Unused vars may be prefixed `_`.
- **SSG safety:** `src/main.ts` uses `ViteSSG(...)`. `window`/`document`/`localStorage` at module scope or setup breaks prerender — guard with `isBrowser` or move to `onMounted`. Keep pre-JS defaults in `index.html` (`lang`, `class`, theme-color, `history.scrollRestoration = 'manual'`).
- **Locale is URL:** English `/...`, Spanish `/es/...` via route aliases (`src/router/routes.ts`, `src/i18n/locale-path.ts`). No `:locale` param, no duplicate route names. `useLocale()` reads/writes the URL.
- **i18n schema:** `en.json` is the source schema (`MessageSchema = typeof en`); `es.json` must stay structurally identical. Update both for any key change.
- **SEO/head:** `usePageSeo()` owns title/description/canonical/hreflang/OG/JSON-LD. Never write `document.title` manually. `SITE_URL` comes from `VITE_SITE_URL` (fallback in `src/seo/site.ts`).
- **Theming/tokens:** raw values live in `src/styles/tokens.css`; components use role utilities. No hardcoded hex/ctp/accent text. Accent is decorative only. Follow `docs/design/style-guide.md`.
- **Content:** edit `src/data/*.ts` + locale files, not components. Projects are honest: no fake screenshots/covers; `wip` shows “Next steps”; `dark-forest` stays WIP/private-empty (no links/stack/captures) until real content exists.
- **Routing/layout:** home is the one-page deck (`/`, `meta.deck: true`); `/projects` and `/projects/:slug` are normal-scroll routes; unknown paths are a real 404. Header/footer nav uses `<RouterLink>`; focus lands on `<main id="main">` after navigation.
- **Analytics:** keep the route-aware pattern in `src/App.vue` (`inject({ disableAutoTrack: true })` + `route.path` watcher + `pageview({ route: computeRoute(...), path })`, plus `<SpeedInsights />`). Do not use plain `inject()` / plain `<Analytics />` pageview wiring.
- **Motion:** reveal/ambient/deck behavior must respect `prefers-reduced-motion`.

## Manual verification checklist

Run checks relevant to the change, then preview with `pnpm preview` (or `pnpm dev` while iterating):

- **Always for code changes:** `pnpm lint:check && pnpm build`.
- **Routes/locale/nav:** visit affected `/` and `/es/...` routes, desktop + mobile widths; confirm links, active nav, 404, and hash scroll.
- **Content/i18n:** confirm both languages render and no missing-key text appears.
- **SEO/metadata:** inspect page title/description/canonical/OG for affected routes; confirm sitemap/robots/OG outputs after build when relevant.
- **Theme/motion:** check Mocha/Latte, accent, keyboard focus, and reduced-motion behavior.
- **Analytics changes:** confirm route/pageview logic still follows the existing `App.vue` pattern; only verify live data when credentials/tools are available.

## Version notes

- Executable config (`package.json`/`pnpm-lock.yaml`) is authoritative.
- Vite 8, ESLint 10, TypeScript pinned `~6.0.3`, pnpm `12.28.0`, Node `26.x`.
- TS 6.0.x is pinned because `@typescript-eslint` currently blocks TS 7 and `vue-tsc` breaks on TS 7's removed `typescript/lib/tsc` export.
