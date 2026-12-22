# TT-PORTFOLIO-TINADO-01: TINADO Academy as the flagship project

Audience: the owner, and whoever reviews or releases this change. Prepared 22 December 2026.

**Status: ready for review. Not merged, not deployed to production.** Merging to `master` deploys production, so the merge is the owner's decision.

## What changes for a visitor

| Page | Change |
|---|---|
| Home (EN, FR) | TINADO Academy is the first project, in a full-width card with a "Flagship project" / "Projet phare" label. Radiora Medical and ScolaTech follow, unchanged |
| Our Work (EN, FR) | A TINADO Academy case study comes first: context, problem, what we built, access and governance, human validation of AI content, status. Radiora Medical and ScolaTech follow, unchanged |
| Our Work metadata | The description used by search engines and social sharing now names TINADO Academy |
| Every other page | No visible change; the stylesheet version in the page source changes |

There is no separate page for TINADO Academy: every case study on this site is a section of Our Work, at `/work#tinado` and `/fr/work#tinado`.

## Content rules applied

- Each claim is listed with its evidence in `TERANGA-05B-proof-register.md`, §4.2.
- No institution, partner or client is named, and nothing suggests an endorsement.
- Teranga Technologies is credited as designer and developer. Nothing is said about ownership, pending formal commercial agreements.
- What is built and what is enabled are told apart: AI Studio is "tested in production … activated on request", and the skills framework has "no content published yet".
- No learner count, outcome or testimonial is given. The page says that results are not yet published, that the published courses are demonstration content, and that attestations are not official credentials.
- The screenshot is the product's public home page. No screen behind sign-in is shown.

## Files

| Kind | Files |
|---|---|
| Source | `site/config.mjs`, `site/content/en.mjs`, `site/content/fr.mjs`, `site/components.mjs`, `site/pages.mjs`, `site/build.mjs`, `style.css` |
| Images | `assets/portfolio/tinado-academy.png`, `assets/portfolio/tinado-academy.webp` |
| Generated | 14 pages, `404.html`, `sitemap.xml` |
| Tests | `tests/site.test.js` (one test added) |
| Documents | this file and its screenshots, `TERANGA-05B-proof-register.md`, `TERANGA-05A-analytics-taxonomy.md` |

Unchanged: the contact form and its API (`api/`), `main.js`, `vercel.json`, the email configuration and DNS.

## Checks before the pull request

| Check | Result |
|---|---|
| `npm test` (syntax checks and tests) | 104 of 104 |
| `npm audit --omit=dev --audit-level=high` | 0 vulnerabilities |
| Portfolio browser checks at 1440, 1100, 820 and 390 px, EN and FR | 234 of 234 |
| Regression browser checks: every page, contact details, form, privacy, language switch | 416 of 416, form submissions mocked |
| Accessibility (axe, WCAG A and AA) on Home and Our Work, EN and FR, four sizes | 0 violations |
| ESLint, TypeScript, build | Not applicable: none is configured, and the site has no build step |

CI and preview results are in the pull request.

## Screenshots

| View | File |
|---|---|
| Home, English, desktop | [home-en-desktop.jpg](tt-portfolio-tinado-01/home-en-desktop.jpg) |
| Home, English, tablet | [home-en-tablet.jpg](tt-portfolio-tinado-01/home-en-tablet.jpg) |
| Home, French, mobile | [home-fr-mobile.jpg](tt-portfolio-tinado-01/home-fr-mobile.jpg) |
| Case study, French, desktop | [work-fr-desktop.jpg](tt-portfolio-tinado-01/work-fr-desktop.jpg) |
| Case study, English, mobile | [work-en-mobile.jpg](tt-portfolio-tinado-01/work-en-mobile.jpg) |

## Owner decisions before the merge

Decided on 22 December 2026 and applied: neutral ownership wording, no institution named, AI Studio kept with its production state described, link to www.tinado-academy.com kept (invitation-only and `noindex` unchanged). Details: proof register, §4.2.

Still open:

1. **Screenshot:** final visual approval. It holds no confidential or personal information, but shows the product's own notice "développée et éditée par Teranga Technologies" and its copyright line.
2. **Release:** explicit authorization to merge and deploy.

## Rollback

1. In Vercel, promote `dpl_8TUbrUgVNuLpdmaFYBqsgKzMKa5E` (production before this change, commit `f07dfbb`).
2. Revert the merge commit on `master`.

No data, environment variable, DNS record or email setting is involved, so nothing else needs restoring.
