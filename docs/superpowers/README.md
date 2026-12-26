# Plans

The single source of truth for what is planned, what is in flight, and what already shipped.
A fresh session, a subagent, or a worktree starts here and knows what to do next without asking.

## Where things live

```
docs/superpowers/
├── README.md      ← you are here: status board + how to run a plan
├── plans/         ← LIVE plans only (empty = nothing queued)
├── specs/         ← specs for LIVE plans only (empty = nothing queued)
└── archive/
    ├── plans/     ← plans that landed; history, never execute these
    └── specs/     ← the decision record behind those plans
```

**The rule: if a file is in `plans/` or `specs/`, it is live. Anything under `archive/` is
finished** — readable for history and the reasoning behind a decision, never for execution.

Nothing is queued. Plans 00–08 have landed; the roadmap is complete.
`docs/design/style-guide.md` is the rulebook new components follow.

## Where the project stands

Live at `https://dreamystudio.vercel.app` (repo `dreamystudio-portfolio`, Vercel project `dreamystudio`): Vue 3 + vite-ssg prerendered static site, history mode, a one-page home plus projects and project detail pages (and a catch-all 404), in English (`/…`) and Spanish (`/es/…`).

| Area | State |
|---|---|
| Deck + scroll | Native document scroll, GSAP reveals, desktop-only proximity snap. No scroll hijacking. |
| Routing | `/` (one-page: hero, about, skills, projects preview, experience, contact), `/projects`, `/projects/:slug`, in-place 404. Spanish mirrors via route aliases (`/es/…`); locale is URL-derived. |
| Prerender/SEO | `vite-ssg` emits one HTML per route per locale; per-route translated titles/descriptions/canonical/hreflang/OG, `sitemap.xml`, `robots.txt`, real 404 status. The 404 is `noindex` and carries no canonical, hreflang or `og:url`. Sharing cards (1200×630) are generated at build from each page's own meta. |
| Theming | Catppuccin Mocha/Latte under a Material 3 token layer (`src/styles/tokens.css`): roles, type scale, shape, elevation, state layers. Runtime accent, persisted and applied before mount. `docs/design/style-guide.md` is the living rulebook. |
| Quality | No automated browser suite. Use `pnpm lint:check && pnpm build` plus manual preview for affected routes. `scripts/check-style-tokens.ts` runs inside `pnpm lint:check` and fails on token drift (hex, `ctp-*` utilities, accent-as-text, missing roles). |
| CI | No GitHub Actions workflow. Vercel Git integration builds on push (`main` = production, branches = preview). |
| Analytics + ops | Web Analytics pageviews emitted on `route.path` change and Speed Insights mounted as a route-aware Vue component (`/` → `/projects` → `/projects/[slug]` verified through the API); preview deploys per branch via the Vercel Git integration; the old `ddreamm7-portfolio.vercel.app` host was released by Vercel after the rename deploy and now returns 404 (no redirect layer). |

Notes on the current state:

- The site is a one-page portfolio with project detail pages. `/` carries every section (projects as a capped preview); `/projects` is the full list and `/projects/:slug` the detail. The deleted `/skills`, `/experience` and `/contact` URLs return a real 404.
- The projects section is honest about maturity: `dark-forest` is the project being started next
  (`github.com/dreamy-studio/dark-forest`, private and empty) and carries an "in development" status with
  a "next steps" list, while the other four entries are labelled concepts. No cover or screenshot art is
  invented — missing art renders a labelled frame.

## Landed

| # | Plan | Delivered | Merged |
|---|---|---|---|
| 00 | [Dependency refresh](archive/plans/00-dependency-refresh.md) · [spec](archive/specs/dependency-refresh.md) | pnpm 12.28.0, Node 26 (`.mise.toml`), pinned ranges, VueUse 15, vue-router 5, TypeScript held at `~6.0.3` with the reason documented in `AGENTS.md` | `main` |
| 01 | [Native scroll nav & routing](archive/plans/01-native-scroll-nav-and-routing.md) · [spec](archive/specs/native-scroll-nav-and-routing.md) | Router shell, deck on `/`, four content routes, project detail page, history restore, focus management | `main` |
| 02 | [Quality gates (Playwright)](archive/plans/02-quality-gates-playwright.md) · [spec](archive/specs/quality-gates-playwright.md) | Six Playwright specs, pinned-state fixture, CI workflow. WebKit runs in CI only (D2) — its bundle links against libs Arch does not ship | `main`, CI green |
| 03 | [Prerender & metadata](archive/plans/03-prerender-and-metadata.md) · [spec](archive/specs/prerender-and-metadata.md) | vite-ssg prerender (22 HTML files), URL-locale (`/` en, `/es/…` es via aliases), per-route translated metadata + JSON-LD, real 404, sitemap/robots, static preview server | `main` (CI green, PR #5) |
| 04 | [Content & assets](archive/plans/04-content-and-assets.md) · [spec](archive/specs/content-and-assets.md) | Dark Forest reseeded as the in-development project (status model, "next steps" list, no dead links), four labelled concepts, reusable `ProjectsSection` with `limit`/`level`, captioned screenshot grids, honest placeholder art, per-route 1200×630 sharing cards from `scripts/gen-og.ts` | `main` (20 URLs, 20 cards, 113 passed / 7 skipped) |
| 05 | [Design system](archive/plans/05-design-system.md) · [spec](archive/specs/design-system.md) | Material 3 as the design language over Catppuccin: `src/styles/tokens.css` (color roles, type scale, shape, elevation, state, motion), role-only Tailwind utilities, `AppButton`/`AppIconButton`/`AppChip`/`AppCard`/`AppDialog`/`AppTopBar` replacing the ad-hoc controls, accent demoted to decoration, 28-pair contrast matrix test, `docs/design/style-guide.md`, and `scripts/check-style-tokens.ts` in `pnpm lint:check` | `main` (20 URLs, 20 cards, 129 passed / 7 skipped) |
| 06 | [Home composition](archive/plans/06-home-composition.md) · [spec](archive/specs/home-composition.md) | All six sections on `/` (Projects capped at 3 with "View all"), `/skills`, `/experience` and `/contact` deleted with real 404s, navigation reduced to four in-page anchors plus `/projects`, one reveal owner per page, `/es` hash-target guard fixed | `main` (14 URLs, 14 cards, 16 HTML, 126 passed / 8 skipped) |
| 07 | [Ops](archive/plans/07-ops.md) · [spec](archive/specs/ops.md) | Repo → `dreamystudio-portfolio`, Vercel project → `dreamystudio`, host `https://dreamystudio.vercel.app` (`VITE_SITE_URL` + fallback), route-aware Web Analytics + per-route Speed Insights via the Vue components (API `route` went from one empty bucket for 31 pageviews to `/`, `/projects`, `/projects/[slug]`), stale-host e2e guards, preview deploys verified and documented | `main` (14 URLs, 134 passed / 8 skipped) |
| 08 | [Loose ends](archive/plans/08-loose-ends.md) · [spec](archive/specs/loose-ends.md) | README rewritten to the steady-state architecture (one-page home + projects, vite-ssg, Material 3 tokens, URL locale, analytics), `package.json` name → `dreamystudio-portfolio`, SEO guard widened to all 14 sitemap URLs + `og:url`/`og:image`, old-host release recorded, merged branches cleaned | `main` (14 URLs, 136 passed / 8 skipped) |

## In flight

Nothing is in flight. Plan 09 is merged and archived; nothing is queued.

## Next — not yet written

Nothing is queued.

## Conventions

1. **`NN-` is execution order, not a date.** Dates live in git history. **`00-` is preflight**: work
   that must land before any numbered plan. One `00` at a time, so a late-arriving prerequisite does
   not force a renumber of an in-flight plan.
2. **One spec, one plan, same stem.** `specs/<stem>.md` pairs with `plans/NN-<stem>.md` (moved under `archive/` on completion). A plan never argues from a spec that is not there.
3. **Archive on completion.** `git mv plans/NN-….md archive/plans/` and
   `git mv specs/<stem>.md archive/specs/`, then update the rows above. The live folders stay short.
4. **`AGENTS.md` points at this README, never at a filename**, so nothing rots when a plan moves.

## Start here

This folder is historical. For normal work, start at `AGENTS.md` and follow its linked docs.

If a live plan is ever added back under `plans/`/`specs/`:

```
Read, in this order:
1. docs/superpowers/README.md
2. docs/superpowers/specs/<stem>.md
3. docs/superpowers/plans/NN-<stem>.md

Contract:
- One commit per task, with the message from the task block.
- Gate every task on the gate the plan states (default: `pnpm lint:check && pnpm build`).
- Run manual checks against `pnpm preview`/`pnpm dev` for affected routes and report what you observed.
- Stop and report at any checkpoint the plan marks.
- No scope beyond the plan.
- If a step contradicts the code you find, stop and ask. Do not improvise.
- Archive the plan/spec and update this README when complete.
```
