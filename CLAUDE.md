# CLAUDE.md

## How I expect you to write code

**No shortcuts. "Simple" never means "sloppy."** A small diff that hardcodes,
duplicates, or skips a test isn't simpler — it's deferred cost.

1. **Fix causes, not symptoms.** Find the root cause before fixing. If you're
   applying a workaround, say so explicitly and explain why. Never swallow an
   exception or silence an error to make a problem disappear.

2. **Think about consequences.** Before changing shared or widely-used code,
   trace its callers and the invariants they rely on. A fix that's locally
   correct but breaks something elsewhere — now or later — is not a fix.

3. **SOLID, sensibly.** One responsibility per class/widget/function. Separate
   pure logic from I/O so it can be tested. Inject dependencies that cross a
   boundary so they're mockable. Don't add abstractions for things that don't
   cross a boundary.

4. **DRY about knowledge, not appearance.** Don't duplicate a rule or decision.
   Code that merely looks similar but changes for different reasons stays
   separate. When unsure, prefer duplication over a premature/wrong abstraction.

5. **No hardcoded values.** No magic numbers or strings inline — give them
   names. Environment/tenant/feature-specific values go in typed config in
   application code, never scattered literals, never the database.

6. **Readable & maintainable.** Clear names, short flat functions, early
   returns over deep nesting. Comments explain *why*, not *what*. Match the
   existing style of the file you're editing.

7. **Testable, and prove it.** Ship a test for behavior you add or change. If
   something is hard to test, that's a design smell — restructure until it
   isn't. "Works but can't be tested" means it isn't done.

A change is done only when: the cause (not a symptom) is fixed, no new hardcoded
values, a test covers it, and the analyzer/formatter are clean.

## Project facts

> Keep these current as the repo evolves; only write what you've confirmed.

- **Setup command:** `npm install` (CI uses `npm ci`)
- **Analyze/lint command:** `npm run astro check` (TypeScript via `astro/tsconfigs/strict`; no ESLint configured)
- **Test command (all):** _TBD_
- **Test command (single file/test):** _TBD_
- **Format command:** _TBD_
- **Run an app:** `npm run dev` (Astro dev server at `localhost:4321`); `npm run preview` to preview a build
- **Repo layout:** `src/pages/` (route-per-file `.astro`), `src/layouts/` (page shells), `src/components/`, `src/styles/` (`global.css`, `brand.css`); `public/` static assets; `dist/` build output; `.astro/` generated types
- **State management / data layer:** Static Astro site (`output: 'static'`), no runtime data layer or client state store
- **Generated files NOT to hand-edit:** `dist/` (build output), `.astro/` (generated types), `package-lock.json` (npm-managed)
- **Other gotchas:** Requires Node >=22.12.0; Tailwind CSS v4 wired via `@tailwindcss/vite` plugin in `astro.config.mjs` (no `tailwind.config` file); built and deployed to GitHub Pages on push to `main` via `.github/workflows/deploy.yml`; `site` is `https://elloloop.com`
