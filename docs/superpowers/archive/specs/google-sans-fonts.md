# Google Sans Font Families Spec

## Goal

Replace the previous Inter (UI) + JetBrains Mono (code) setup with Google Sans Variable (UI) and Google Sans Code Variable (mono/code), using the official Fontsource v6 packages (SIL OFL 1.1) and the existing self-hosted Vite + OG pipeline.

## Decisions

- **D1. Full replacement, no mix.** Google Sans replaces the previous UI sans across the whole UI; Google Sans Code replaces the previous mono font. No mixed sans stacks.
- **D2. Self-hosted Fontsource.** Use `@fontsource-variable/google-sans@^6.0.0` and `@fontsource-variable/google-sans-code@^6.0.0`. No Google Fonts CDN.
- **D3. Keep fallbacks and type scale.** Preserve generic fallback stacks and the existing Material 3 type scale. Only adjust wrapping/spacing if verification shows a real issue.
- **D4. OG uses the installed woff2.** `scripts/gen-og.ts` reads the Google Sans latin variable `woff2` from `node_modules`; no local TTF assets.
- **D5. Clean removal.** Remove the previous font packages and stale active references.

## Scope

- `package.json`, `pnpm-lock.yaml`
- `src/main.ts`, `src/style.css`
- `scripts/gen-og.ts`, `scripts/og/template.ts`
- `docs/design/style-guide.md` (and active docs only if needed)

Out of scope: type-scale redesign, new font loader, CDN fonts, archived docs edits.

## Verification

- `pnpm lint:check && pnpm build`
- Build emits 16 HTML routes, `sitemap: 14 urls`, `14 og cards`
- Manual preview smoke for `/`, `/es/`, `/projects`, `/projects/dark-forest`, 404 in Mocha/Latte and mobile/desktop
- Generated OG PNGs show Google Sans text with visible normal/bold weights
