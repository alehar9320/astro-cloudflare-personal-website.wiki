# Weekly Lighthouse — 2026-09-21

Prod: https://me.alehar.workers.dev/ · SENTRY `819cd759` (`819cd7594a4c200e019fb7478c42c3ff19a4a1e8`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-09-21/` (box only) · manual `/workspace/weekly-lh-2026-09-21/manual/`

## Verdict

**SILENT.** No new visitor-felt regressions vs 2026-09-14. Standing FAIL still open: **#888** `/work/` desktop CLS (field), **#889** Google Fonts, **#890** chat avatar bytes. No issue comments (evidence not worse). No new issues.

Lab desktop `/work/` CLS swung to ~0.03 (two runs) while field desktop `/work/` CLS p75 remains **0.419** (n=10) — still FAIL #888; do not treat warm-font lab CLS as fixed. Mobile lab scores noisier this week (bio/whats-new ~72, LCP ~5.4s) with Google Fonts render-blocking ~1.2s; field LCP/FCP remain good → lab noise.

## Lab (Lighthouse 12.8.2, `--disable-dev-shm-usage`)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | 83 / 3.9s / 0.027 / 9ms | **100** / 0.6s / 0.016 / 0 |
| /work/ | 83 / 4.0s / 0.001 / 16ms | **100** / 0.6s / **0.029**† / 0 |
| /work/ifs-design-system/ | 70 / 4.0s / 0.246 / 15ms | **100** / 0.6s / 0.030 / 0 |
| /biography/ | 72 / 5.4s / 0.000 / 21ms | **100** / 0.6s / 0.028 / 0 |
| /whats-new/ | 72 / 5.4s / 0.000 / 26ms | **100** / 0.6s / 0.011 / 0 |

† Desktop `/work/` CLS rerun: 0.031. Field still poor → not closed.

Render-blocking still includes `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…`. Transfer ~601–637 KiB. Portrait.png on every page (**258147** B). Unused JS ~59–117 KiB estimated waste (pre-existing).

## Field (PostHog p75, ~7d, filter test accounts)

| Path | CLS p75 Desktop (n) | CLS p75 Mobile (n) | LCP p75 Desk / Mob | Notes |
| --- | --- | --- | --- | --- |
| `/` | 0.022 (54) | 0.049 (50) | 432ms / ~26ms | Good |
| `/work/` | **0.419** (10) | 0.001 (1) | 482ms / ~13ms | Matches #888; **not worse** than 0.480 (n=18) |
| `/work/ifs-design-system/` | 0.046 (7) | 0.000 (9) | 516ms / ~28ms | Good |
| `/biography/` | 0.033 (1) | 0.023 (1) | 572ms / ~14ms | Low n |
| `/whats-new/` | 0.011 (3) | — | mixed / low n | Good CLS |

Sitewide via `query-web-vitals`: LCP mostly good (home 364ms, /work/ 460ms); INP good (home 74ms, /work/ 150ms); FCP good (home 405ms, /work/ 370ms). Outlier LCP `/work/lidkoping-stenhuggeri/` 14940ms → ignore (noise / outlier path).

## Live HTML / manual (Playwright + Chrome, 08:18–08:19 CEST)

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `#chat-form img.chat-header-avatar` still `src="/assets/portrait.png"`; file **258147** bytes; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn only (`https://www.linkedin.com/in/alehar/`); no mailto / CV PDF.
- Chat dock `position:fixed; bottom:0`; theme toggle works (desktop + mobile-via-menu).
- `/work/` `.proof-card` still `min-height: 44px` in CSS (desktop computed height ~188px when fonts warm); href `/work/ifs-design-system/` unchanged. Field CLS still the visitor problem.
- Screenshots: `manual/*-1440x900.png`, `manual/home-m-390x844.png`, `manual/work-m-390x844.png`.

## Issue actions

None. Specs on #888/#889/#890 already ≥80 ready. Evidence not meaningfully new/worse → no spam comments. GitHub semantic search MCP rate-limited; status confirmed via `issue_read` + live HTML. #800 closed (unrelated Bolt).

## vs 2026-09-14

| Check | 2026-09-14 | 2026-09-21 | Delta |
| --- | --- | --- | --- |
| Prod SENTRY | `903d4412` | `819cd759` | new release; no field regression |
| /work/ lab desktop CLS | 0.519 | ~0.03 | lab swing only; field still FAIL |
| /work/ field CLS desktop | 0.480 (n=18) | 0.419 (n=10) | not worse (smaller n) |
| Google Fonts | live | live | same #889 |
| Chat avatar | 258147 / webp 404 | 258147 / webp 404 | same #890 |
| Home desktop | 100 | 100 | same |
| Home mobile lab | 95 | 83 | lab noise (LCP/fonts RB) |

