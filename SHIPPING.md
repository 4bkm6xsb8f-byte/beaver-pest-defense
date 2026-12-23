# Shipping Log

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
