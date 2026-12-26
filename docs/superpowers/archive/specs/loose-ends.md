# Loose ends — README truth, metadata, SEO guards, branches, old host

Plan 07 landed the rename (`dreamystudio-portfolio` / Vercel project `dreamystudio`) and route-aware
analytics, but left small inconsistencies and one deferred review item. This spec records what is
actually true on 2026-12-19 and decides the cleanups.

Recon run on 2026-12-19 (`git`, `curl`, `vercel api`):

| Question | Answer |
|---|---|
| README tech table | Says `pnpm@11.22.0` and Node 24; `package.json` pins `pnpm@12.28.0`, engines `node: 26.x`, `.mise.toml` has `node = "26"`, `pnpm = "12.28.0"` |
| README body | Still describes the pre-plan-03 slide deck: `useSlideNavigation`, `SlideStage`, `HomeView` as the slide host, `src/components/slides/`, `public/project-placeholder.svg`; none of those paths/components exist now (views are `HomeView`, `ProjectsView`, `ProjectDetailView`, `NotFoundView`; components are `layout/`, `sections/`, `projects/`, `ui/`). Scripts table omits `test:e2e`, `test:e2e:ui` and the `lint` token check |
| `package.json` `"name"` | Still `ddreamm7-portfolio`; `pnpm-lock.yaml` has no package name, dist output unaffected |
| Search for old name in tracked files (excluding archive) | `package.json:2`, the e2e stale-host guard, the docs board row (old-host sentence), and the legitimate `github.com/ddreamm7` handle in `src/data/profile.ts:8` |
| `e2e/seo.spec.ts` stale-host guard | Checks 5 hardcoded paths for `ddreamm7-portfolio.vercel.app`; sitemap-host test checks only the first `<loc>` and `/projects` canonical; no `og:url` / `og:image` check |
| Old host `https://ddreamm7-portfolio.vercel.app` | **404 `DEPLOYMENT_NOT_FOUND`**; `GET /v9/projects/prj_i1CmguEh8FqroHWcjOb1CTiUAk2l/domains` returns only `dreamystudio.vercel.app`. The old host was released after the production deploy; it is no longer a project domain |
| Project metadata aliases | `targets.production.alias` still lists `ddreamm7-portfolio.vercel.app`, but the domains endpoint and live response show it detached (404) — metadata lag, not a working host |
| Local branches | `main` (tracks `origin/main` at `bf76585`), `chore/dependency-refresh` — ancestor of `main` (merged plan 00 work, `git branch --merged main` includes it) |
| Remote branches | `main`, `v2` — `origin/v2` is an ancestor of `main` (pre-rewrite redesign history) |
| Untracked | `.agents/` and `pnpm-workspace.yaml` — local tooling, leave untouched |

## Decisions

### D1. Rewrite README, don't patch the slide-era prose

The README has been wrong since plan 03 (SSG) and plan 06 (one-page home + projects routes): its
highlights, structure, and architecture notes describe removed files. Replace the body with the
current architecture (one-page home plus `/projects` and `/projects/:slug`, vite-ssg prerender,
Material 3 tokens, URL locale, projects data, route-aware analytics). Exact target content is fixed
in plan 08 Task 2.

### D2. Package name follows the repo name

`package.json` `"name"` becomes `dreamystudio-portfolio`. No dependency versions, scripts, or
lockfile entries change (the lockfile does not carry the project name). `private: true` stays.

### D3. Widen the SEO guard to every sitemap URL and OG field

The guard derives the 14 URLs from `/sitemap.xml` (no second hardcoded list), asserts each page is
served, contains no `ddreamm7-portfolio.vercel.app`, and has canonical, `og:url` equal to its sitemap
`<loc>` and `og:image` under `https://dreamystudio.vercel.app/og/`. It also checks the 404 page
carries no retired host. `github.com/ddreamm7` is allowed (real owner handle). The tests pass on
current `dist/`; this is a coverage widening pinning every route against a future hardcoded host.

### D4. The old host question is resolved by observation: it is gone

`ddreamm7-portfolio.vercel.app` now returns 404 `DEPLOYMENT_NOT_FOUND` and is absent from the
project's domains list. There is no host left to 301 and no reason to add a `vercel.json`
redirect keyed on a released hostname. Plan 08 appends a dated amendment to
`docs/superpowers/archive/specs/ops.md` (its "stayed attached / serves production" note is stale)
and corrects the docs board row. If the old host ever needed redirecting, a custom domain at the
DNS level would be the owner's call, not this plan's.

### D5. Branch cleanup without touching tooling

- `chore/dependency-refresh` is an ancestor of `main`: `git branch -d chore/dependency-refresh`.
- `origin/v2` is an ancestor of `main` and is the only stale remote branch: ask the owner, then
  `git push origin --delete v2`.
- Leave untracked `.agents/` and `pnpm-workspace.yaml` alone.
- No push without the owner's approval at the task step.
