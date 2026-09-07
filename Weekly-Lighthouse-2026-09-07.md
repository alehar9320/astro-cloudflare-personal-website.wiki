# Weekly Lighthouse — 2026-09-07

Prod: https://me.alehar.workers.dev/ · SENTRY `46a02398` (`46a02398f92a161da90ab748ecc0d88a16e21c15`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-09-07/` (box only)

## Verdict

No new visitor-felt regressions vs 2026-09-01 baseline. Standing FAIL still open: **#888** `/work/` desktop CLS, **#889** Google Fonts, **#890** chat avatar bytes. Lab home TBT-contaminated runs discarded; clean desktop home ~100. Field LCP/FCP good; `/work/` CLS poor is real (n=119 desktop). INP outliers on `/work/`/`/biography/` are n≤3 noise.

## Lab (Lighthouse 12.8.2)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home (clean r1/r2) | 81→72 / 3.7–5.5s / 0 / ≤122ms (noisy LCP) | **100** / ~0.5s / 0.021 / 0 |
| /work/ | 69 / 2.5s / **0.206** / 710ms | 79 / 0.6s / **0.519** / 0 |
| /work/ifs-design-system/ | 84 / 2.1s / 0.147 / 370ms | 94 / 0.6s / 0.040 / 190ms |
| /biography/ | 98 / 2.0s / 0.022 / 40ms | 99 / 0.6s / 0.043 / 0 |
| /whats-new/ | 90 / 2.4s / 0.001 / 290ms | 100 / 0.6s / 0.012 / 0 |

Render-blocking still includes `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…`. Transfer ~600–640 KiB.

## Field (PostHog p75, ~7d, filter test accounts)

| Path | CLS p75 (Desktop / Mobile samples) | Notes |
| --- | --- | --- |
| `/` | 0.022 / 0.021 (683 / 446) | Good |
| `/work/` | **0.493** / 0.0 (119 / 39) | Matches #888; not worse than 0.48–0.52 |
| `/work/ifs-design-system/` | 0.052 / 0.038 | Good |
| `/biography/` | 0.045 / 0.022 | Good |
| `/whats-new/` | 0.013 / 0.012 | Good |

LCP sitewide good via `query-web-vitals`. Mobile FCP on `/` ~2.3s (needs improvement) — same Google Fonts story as #889. INP `/work/` 7152ms n=3, `/biography/` 952ms n=1 → ignore.

## Live HTML checks

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `#chat-form img.chat-header-avatar` still `src="/assets/portrait.png"`; file **258147** bytes; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn present; no mailto/CV in spot checks.

## Issue actions

Evidence comments on #888 #889 #890. No new issues. Specs already ≥80 ready.
