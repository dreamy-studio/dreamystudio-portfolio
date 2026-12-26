# Content and copy rules

## Where content lives

- Structured content: `src/data/profile.ts`, `src/data/projects.ts`, `src/data/skills.ts`, `src/data/experience.ts`, `src/data/accents.ts`.
- Localized copy: `src/i18n/locales/en.json` and `src/i18n/locales/es.json`.
- Types: `src/types/index.ts` and `src/i18n/types.ts`.

Do not hardcode portfolio content in components when it belongs in data/locale files.

## i18n contract

- `en.json` is the source schema (`MessageSchema = typeof en`). `es.json` must stay structurally identical.
- Any key added/removed/renamed must be updated in **both** locale files.
- Locale is URL-derived (`/` English, `/es/...` Spanish). Do not reintroduce locale persistence as source of truth.

## Projects

`Project` fields: `id`, `status` (`shipped | wip | concept`), optional `cover`, `screenshots`, `links`, and `stack` (can be empty).

Rules:
- Add/edit projects in `src/data/projects.ts` + both locale files; do not create one-off project components.
- Missing art must render an honest labeled frame (`ProjectArt`), never fake screenshots/covers.
- Non-shipped projects show a visible status chip.
- `wip` uses a "Next steps" list; `concept`/`shipped` use "Highlights".
- `dark-forest` is the owner's next project (`wip`, repo private/empty): no outbound links, no stack, no captures until real content exists. When it becomes real, add links/stack/art, set `status: 'shipped'` (or appropriate), and update copy.

## SEO/content metadata

- Page metadata comes from `seo.*` keys and `usePageSeo()`.
- OG/sharing cards are generated from page metadata by `scripts/gen-og.ts`; do not hand-edit generated output.
- When adding a route or changing titles/descriptions, update both locale SEO keys.

## Assets

- `public/` holds static public assets (`favicon.svg`, placeholders).
- Prefer real captures only. If there is no real capture, leave art empty and let the placeholder render.

## Quick checklist for content changes

1. Update `src/data/*` and both locale files.
2. Keep project status honest (shipped/wip/concept).
3. Run `pnpm lint:check && pnpm build`.
4. Preview affected routes in `/` and `/es/...` with `pnpm preview`.
