# Google Sans Font Families Implementation Plan

> **For agentic workers:** This plan is intended for native, in-repo implementation (no extra tooling or font-loader abstraction). Steps use checkbox (`- [ ]`) syntax.

**Goal:** Replace the portfolio’s current Inter + JetBrains Mono setup with Google Sans Variable for UI text and Google Sans Code Variable for monospace/code, keeping the existing Fontsource + Vite pipeline and build-time OG generation working.

**Architecture:** Fontsource v6 packages supply self-hosted variable `woff2` files. `src/main.ts` imports the font CSS, `src/style.css` defines the UI and mono font stacks, and the existing `scripts/gen-og.ts` + `scripts/og/template.ts` pipeline uses the Google Sans `woff2` file directly with `resvg`.

**Tech Stack:** Vue 3, Vite 8, TypeScript, Tailwind CSS v4, Fontsource v6, `@resvg/resvg-js`, pnpm 12.31.0, Node 26.

**Spec:** `docs/superpowers/specs/google-sans-fonts.md` (to be created alongside the plan when moving it into the repo).

## Global Constraints

- No new runtime dependencies beyond `@fontsource-variable/google-sans` and `@fontsource-variable/google-sans-code`; do not add a custom font loader or font CDN.
- Keep JetBrains/Inter removal clean: no unused font packages or imports remain.
- Keep the Material 3 type scale unchanged initially; only adjust letter-spacing/wrapping if visual verification shows a concrete problem.
- Gate for every task: `pnpm lint:check && pnpm build`. Expected existing warning: `vue/no-v-html` in `src/components/sections/AboutSection.vue:53`.
- Expected build output before/after: 16 prerendered HTML routes, `sitemap: 14 urls`, `14 og cards`.
- Do not touch unrelated files or push without explicit approval.
- Do not rewrite archived plans/specs.
- Prerequisite completed: dependency upgrade committed at `1f4a657` (`chore: upgrade dependencies`).

## Review Focus

1. **Real family names:** confirm the exact CSS `font-family` names exported by the installed Fontsource v6 packages (likely `Google Sans Variable` and `Google Sans Code Variable`) before committing.
2. **OG rendering:** `scripts/gen-og.ts` points to the actual Google Sans `latin` variable `woff2` path and renders 400/700 weights visibly.
3. **No orphaned fonts:** the old Inter/JetBrains Fontsource packages are removed from `package.json` and `pnpm-lock.yaml`, and no active source/doc references remain.
4. **Visual sanity:** Material 3 headings/body and mono snippets remain readable in Mocha/Latte at desktop and mobile widths; OG titles do not clip.

---

### Task 1: Add Google Sans families and switch app + OG usage

**Files:**
- Modify: `package.json` / `pnpm-lock.yaml`
- Modify: `src/main.ts`
- Modify: `src/style.css`
- Modify: `scripts/gen-og.ts`
- Modify: `scripts/og/template.ts`
- Modify: `docs/design/style-guide.md`

**Interfaces:**
- `src/main.ts`: side-effect imports for `@fontsource-variable/google-sans` and `@fontsource-variable/google-sans-code`.
- `src/style.css`: base `font-family` uses the Google Sans Variable family; `.font-mono` uses Google Sans Code Variable with existing monospace fallbacks.
- `scripts/gen-og.ts`: `FONTS` points to `node_modules/@fontsource-variable/google-sans/files/google-sans-latin-wght-normal.woff2`; `defaultFontFamily` matches the family recognized by resvg.
- `scripts/og/template.ts`: all three SVG text elements use the Google Sans family name.

- [ ] **Step 1: Install the new Fontsource packages while keeping the old ones temporarily**

Run:

```bash
pnpm add -D @fontsource-variable/google-sans@^6.0.0 @fontsource-variable/google-sans-code@^6.0.0
```

Inspect the installed package CSS to confirm the exact family names:

```bash
rg -n "font-family" node_modules/@fontsource-variable/google-sans/index.css node_modules/@fontsource-variable/google-sans-code/index.css
```

Confirm the `woff2` path exists:

```bash
ls node_modules/@fontsource-variable/google-sans/files/google-sans-latin-wght-normal.woff2
```

- [ ] **Step 2: Update app font imports**

In `src/main.ts`, replace:

```ts
import '@fontsource-variable/google-sans'
import '@fontsource-variable/google-sans-code'
```

with the Google Sans imports using the package entry points.

- [ ] **Step 3: Update font stacks**

In `src/style.css`, replace the existing UI sans stack with the verified Google Sans Variable family name. Replace the existing mono stack in `.font-mono` with the verified Google Sans Code Variable family name, preserving existing generic fallbacks (`ui-sans-serif`/system and `ui-monospace`/system).

- [ ] **Step 4: Update OG generation**

In `scripts/gen-og.ts`, update `FONTS` to the installed Google Sans `latin` variable font path and set `defaultFontFamily` to the family recognized by resvg. In `scripts/og/template.ts`, replace the old SVG font-family attributes with the Google Sans family.

- [ ] **Step 5: Update design docs**

In `docs/design/style-guide.md`, replace the Inter/JetBrains Mono typography rule with Google Sans Variable for UI roles and Google Sans Code Variable for code/monospace numerals.

- [ ] **Step 6: Verify and commit**

Run:

```bash
pnpm lint:check && pnpm build
```

Confirm output includes `sitemap: 14 urls` and `14 og cards`. Inspect generated PNGs in `dist/og/` to confirm Google Sans renders with visible weight differences. Then commit only task-related files:

```bash
git add package.json pnpm-lock.yaml src/main.ts src/style.css scripts/gen-og.ts scripts/og/template.ts docs/design/style-guide.md
git commit -m "style: switch to Google Sans font families"
```

---

### Task 2: Remove legacy fonts and finish verification

**Files:**
- Modify: `package.json` / `pnpm-lock.yaml`
- Verify: `src/`, `scripts/`, `docs/`

- [ ] **Step 1: Remove old font packages**

```bash
pnpm remove -D <old-fontsource-inter-packages>
```

- [ ] **Step 2: Check for stale active references**

Run:

```bash
rg -n "Inter|JetBrains Mono|fontsource-variable/(inter|jetbrains-mono)" src scripts docs README.md AGENTS.md
```

Active references should be gone (historical `docs/superpowers/archive/**` mentions are acceptable). If `assets/fonts` or other local font files were reintroduced, remove them only if unreferenced and confirmed in the diff.

- [ ] **Step 3: Full verification**

```bash
pnpm lint:check && pnpm build
pnpm preview
```

Smoke-check `/`, `/es/`, `/projects`, `/projects/dark-forest`, and an unknown route in desktop and mobile widths with both Mocha/Latte themes. Confirm Google Sans headings/body and Google Sans Code snippets look correct; check a few generated OG cards contain rendered text without clipping.

- [ ] **Step 4: Commit**

```bash
git add package.json pnpm-lock.yaml
git commit -m "chore: remove Inter and JetBrains Mono packages"
```

- [ ] **Step 5: Close the plan**

Move the plan/spec to `docs/superpowers/archive/` and update `docs/superpowers/README.md` when the work is complete and approved.
