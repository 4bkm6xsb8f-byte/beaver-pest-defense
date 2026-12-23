# Shipping Log

## 2026-12-23 (iPhone viewport check)

Checked the live site at iPhone width (390×844) per request: hero, Properties grid, footer, and a landing page (`/healthcare-pest-control/`) all rendered cleanly with no overlap or regressions. Found a real bug in the mobile nav drawer: tapping any link inside the drawer (Why Us / Services / Properties / Contact, plus the "Get a Free Quote" CTA) updated the URL hash and closed the drawer, but the page stayed scrolled at the top instead of jumping to the target section.

**Root cause:** `components/Navbar.tsx` relied on the browser's native smooth-scroll anchor navigation (`html { scroll-behavior: smooth }` in `app/globals.css`) while simultaneously closing the drawer via a React state update on the same click. Closing the drawer reflows the page mid-scroll-animation, which canceled the in-flight scroll — the drawer collapsed but the viewport never reached the section.

**Fix (`ae9f527`):** each mobile nav link now calls `preventDefault()`, closes the drawer, waits two `requestAnimationFrame`s for that layout to settle, then scrolls to the target with `scrollIntoView` and updates the URL via `history.pushState`. Verified locally and live at 390×844: all four nav links and the "Get a Free Quote" CTA now land on the correct section with the hash updated correctly.

**Status table**

| Check/Target | Status | Deployed version | Verified at | Notes |
|---|---|---|---|---|
| Mobile nav drawer scroll | fixed | `ae9f527` | 2026-12-23 | All 5 drawer links (4 nav + CTA) now scroll to their section instead of staying at the top. |
| Responsive layout (iPhone 390×844) | pass | `ae9f527` | 2026-12-23 | Hero, Properties grid, footer, and a landing page (healthcare) all confirmed clean. |
| Lint / Build | pass | `ae9f527` | 2026-12-23 | Same 5 pre-existing `<img>` warnings, 0 errors. |
| Deploy | pass | `ae9f527` | 2026-12-23 | Workflow run `158586106897` succeeded. |
| Live verification | pass | `ae9f527` | 2026-12-23 | Confirmed live at 390×844: drawer links scroll correctly (smooth-scroll takes ~1-2s to complete over the long distance — an initial screenshot taken too early looked like a failure but the scroll was still animating). |

**Rollback:** previous commit `b472fd0`. `git revert ae9f527 && git push`.

## 2026-12-23 (tablet viewport check)

Checked the live site at mobile, tablet (768px), and 1024/1280px desktop widths per request. Mobile and desktop both looked clean. Found a real bug at tablet width: `components/PropertyTypes.tsx`'s property-type grid jumped straight from 3 to 7 columns at the `sm` breakpoint (640px), but at `md` (768px) the container is only 2/3 width (text column + this grid split the section), leaving each of the 7 columns only ~53px wide with the gap effectively swallowed — adjacent labels ("DISTRIBUTION" / "MEDICAL &", "FACILITIES" / "RESTAURANTS") visually ran together with no readable gap.

**Fix (`c456522`):** added an intermediate `sm:grid-cols-4` step, moving the jump to 7 columns to `lg:` (1024px+) where there's enough width. Verified locally and live at 768px (clean 4-col/2-row layout now), 1024px and 1280px (unchanged 7-col layout, still spacious) — no regression at any breakpoint. Lint and build clean.

**Status table**

| Check/Target | Status | Deployed version | Verified at | Notes |
|---|---|---|---|---|
| Responsive layout (mobile/tablet/desktop) | fixed | `c456522` | 2026-12-23 | Tablet-width Properties grid overlap fixed; mobile nav drawer, hero, services, contact form all confirmed clean at 375px, 768px, 1024px, 1280px. |
| Lint / Build | pass | `c456522` | 2026-12-23 | Same 5 pre-existing `<img>` warnings, 0 errors. |
| Deploy | pass | `c456522` | 2026-12-23 | Workflow run `158577610932` succeeded. |
| Live verification | pass | `c456522` | 2026-12-23 | Confirmed live at 768px: Properties grid now wraps cleanly 4-then-3 across two rows with readable gaps. |

**Rollback:** previous commit `1a0c816`. `git revert c456522 && git push`.

## 2026-12-23 (Next.js 16 upgrade)

Upgraded `next` 15.5.26 → 16.5.3 (react/react-dom/@types bumped to matching 19.3.x) to clear the last 2 npm audit advisories (both PostCSS, bundled inside `next`'s own `node_modules`) flagged in the earlier run today. `npm audit` now reports **0 vulnerabilities**, down from 5.

Handled as part of the upgrade:
- `next lint` was removed in Next 16 — migrated to the ESLint CLI (`eslint.config.mjs`, `"lint": "eslint ."`) via the official `@next/codemod` migration, and deleted the now-superseded `.eslintrc.json`.
- The upgrade codemod added `export const instant = false` (a Cache Components opt-out) to every page/layout; removed it everywhere since this site is a fully static export (`output: "export"`) that doesn't use that experimental feature — the flag also failed the build without `cacheComponents` enabled in `next.config.ts`.
- `tsconfig.json`'s `jsx`/`include` changes are Next 16's own mandatory config migration (applied automatically on build).
- `AGENTS.md` is now auto-generated by Next 16's dev server on every run and re-created if removed; committed as-is.

**Status table**

| Check/Target | Status | Deployed version | Verified at | Notes |
|---|---|---|---|---|
| Lint | pass | `ac0452f` | 2026-12-23 | Same 5 pre-existing `<img>` warnings, 0 errors, now via `eslint .`. |
| Build | pass | `ac0452f` | 2026-12-23 | Static export, same route set (10 landing pages + home + 404 + sitemap/robots). |
| Dependency audit | pass | `ac0452f` | 2026-12-23 | `npm audit`: 0 vulnerabilities (was 5 at the start of today). |
| Local preview | pass | — | 2026-12-23 | Homepage, a landing page, and the contact form/hours section all rendered correctly in a local Next 16 dev server with no console errors. |
| Deploy (GitHub Pages via Actions) | pass | `ac0452f` | 2026-12-23 | Workflow run `51329124374` succeeded under Next 16. |
| Live verification | pass | `ac0452f` | 2026-12-23 | `/`, `/residential-pest-control/`, `/robots.txt`, `/sitemap.xml` all 200; unknown route 404; phone number still `262-933-1709`. |

**Changes made:** `ac0452f` — see summary above; full detail in the commit message.

**Needs attention:** none outstanding from this run.

**Rollback:** previous known-good commit `b1a8876` (pre-Next-16, 3 vulnerabilities already resolved there). `git revert ac0452f && git push`, or pin `next` back to `^15.5.26` and reinstall. GitHub Pages redeploys automatically on push to `main`.

## 2026-12-23 (re-check)

Re-ran ship-check same day, after the prior run's fixes (`3023460`, `6e936f3`) had already deployed. No code or doc changes since then — tree clean at `6e936f3`, deploy run `51238069523` green. Re-verified: `next build` clean, `npm audit` still shows the same 5 transitive/build-time advisories (unchanged, still flagged, no client-side exposure), no secrets, live homepage confirmed serving phone `262-933-1709` and the corrected hours ("Mon–Fri 7am–7pm, Sat 8am–5pm" in the contact section, matching the footer/JSON-LD), `robots.txt` and `sitemap.xml` both 200. No new issues found; nothing to fix or commit for this pass.

## 2026-12-23

**Status table**

| Check/Target | Status | Deployed version | Verified at | Notes |
|---|---|---|---|---|
| Code committed/pushed | pass | `3023460` | 2026-12-23 | Working tree clean except pre-existing untracked `.claude/skills/` (not part of this project's git history). |
| Lint | pass | `3023460` | 2026-12-23 | Only pre-existing `<img>`/`no-img-element` warnings (5 files), unrelated to this run. |
| Tests | skipped | — | — | No test suite in this project. |
| Typecheck | pass | `3023460` | 2026-12-23 | Clean `next build` (runs TS checking). |
| Build | pass | `3023460` | 2026-12-23 | Static export, 16/16 pages generated. |
| Version consistency | skipped | — | — | No semver/CHANGELOG/app-store listings for this static site; `package.json` version (`0.1.0`) is not a shipped artifact version. |
| Dependency audit | fixed→flagged | — | 2026-12-23 | `npm audit`: 5 advisories (1 critical, 3 high, 1 moderate) — all in transitive build-time tooling (`next`'s bundled `postcss`, `semver`, `source-map-js`, `sharp`). None ship to the client bundle (static export) and no fix is available without a Next.js major bump. Logged under Needs attention. |
| Secrets hygiene | pass | — | 2026-12-23 | No `.env`/credential files tracked; no secret literals found in recent commit history. `NEXT_PUBLIC_QUOTEIQ_API_KEY` is injected at CI build time from the `QUOTEIQ_API_KEY` repo secret, as documented. |
| DB migrations | skipped | — | — | No database in this project. |
| Deploy (GitHub Pages via Actions) | pass | `3023460` | 2026-12-23 | Workflow run `51237622164` succeeded (build + deploy jobs green). |
| Live verification | pass | `3023460` | 2026-12-23 | `/` and `/residential-pest-control/` return 200 with correct content; `/sitemap.xml` (11 URLs) and `/robots.txt` correct; unknown route returns 404. |
| Error monitoring | skipped | — | — | No Sentry/log aggregator configured for this static site. |
| Store status | skipped | — | — | No app-store build for this project. |
| Docs/marketing accuracy | fixed | `3023460` | 2026-12-23 | Found and fixed a business-hours inconsistency (see Changes made). README.md and CLAUDE.md verified accurate against current code/routes. |
| Link check | pass | — | 2026-12-23 | All 10 landing-page routes present under `app/` match `app/sitemap.ts` exactly; internal nav links resolve. |
| Screenshots/images | pass | — | 2026-12-23 | All `photo-*.jpg` referenced by landing pages exist in `public/`. |
| SEO/metadata | pass | — | 2026-12-23 | `sitemap.xml` and `robots.txt` serve correctly with current routes. |
| Proofread | pass | `3023460` | 2026-12-23 | Hours fix wording checked against Footer/JSON-LD source of truth. |

**Changes made**

- `677959d` Update phone number to end in 1709 (requested this session; shipped and verified live).
- `3023460` Fix contact CTA hours to match footer and JSON-LD — `components/ContactCTA.tsx` said "Mon–Sat 7am–7pm," contradicting `components/Footer.tsx` and the `LocalBusiness` JSON-LD schema in `app/layout.tsx` (both say Mon–Fri 7–7, Sat 8–5, Sun emergency-only). Changed the CTA copy to match the established source of truth. Verified live post-deploy.

**Needs attention**

- `npm audit` reports 5 vulnerabilities in transitive build/dev tooling pulled in by `next@15.5.26` (bundled `postcss`) and `sharp`/`semver`/`source-map-js`. These don't ship to the browser bundle for this static export, but a future `next` upgrade should be checked for whether it picks up patched versions.
- Business hours are flagged in `CLAUDE.md` as an unverified claim generally — the fix above only resolved an *internal inconsistency* (CTA vs. footer/schema); it did not re-confirm the underlying hours with the business owner.

**Rollback**

- Previous known-good commit: `677959d` (phone number update, deployed and verified prior to this run).
- Rollback steps: `git revert 3023460 && git push`, or `git reset --hard 677959d && git push --force-with-lease` (the former is safer and preferred since this is a shared `main`). GitHub Pages redeploys automatically on push to `main` via `.github/workflows/deploy.yml`.
