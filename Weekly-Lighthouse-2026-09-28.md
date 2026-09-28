# Weekly Lighthouse — 2026-09-28

Prod: https://me.alehar.workers.dev/ · SENTRY `819cd759` (`819cd7594a4c200e019fb7478c42c3ff19a4a1e8`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-09-28/` (box only) · manual `/workspace/weekly-lh-2026-09-28/manual/`

## Verdict

**SILENT.** No new visitor-felt regressions vs 2026-09-21. Same prod release. Standing FAIL still open: **#888** `/work/` CLS (proof-card + Public Sans), **#889** Google Fonts, **#890** chat avatar bytes. No issue comments (evidence not new/worse). No new issues.

Lab desktop `/work/` CLS again ~0.03 (warm-font lab) while field desktop `/work/` CLS p75 is **0.031** (n=6) this week — improved vs last week’s field 0.419 (n=10) but **do not close #888** (small n; known cold-font shift still measurable ~0.025 in manual). Mobile home lab 73 / LCP ~5.2s is font render-blocking noise (field LCP good; mobile FCP 2325ms still #889).

## Lab (Lighthouse 12.8.2, `--disable-dev-shm-usage`)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | 73 / 5.2s / 0.000 / 27ms | **100** / 0.6s / 0.016 / 0 |
| /work/ | 83 / 4.0s / 0.018 / 10ms | **100** / 0.5s / **0.029** / 0 |
| /work/ifs-design-system/ | 73 / 5.2s / 0.000 / 24ms | **100** / 0.6s / 0.030 / 0 |
| /biography/ | 73 / 5.2s / 0.000 / 11ms | **100** / 0.6s / 0.029 / 0 |
| /whats-new/ | 72 / 5.4s / 0.000 / 11ms | **100** / 0.5s / 0.021 / 0 |

Render-blocking still includes `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…` (~1.1–1.2s mobile). Transfer ~601–638 KiB. Portrait.png on every page (**258147** B / ~253 KiB transfer). Unused JS ~50–108 KiB estimated waste (pre-existing).

## Field (PostHog p75, ~7d, device-split HogQL)

| Path | CLS p75 Desktop (n) | CLS p75 Mobile (n) | LCP p75 Desk / Mob | Notes |
| --- | --- | --- | --- | --- |
| `/` | 0.017 (15) | 0.006 (21) | 384ms / 21ms | Good CLS/LCP; mobile FCP **2325ms** (n=40) → #889 |
| `/work/` | **0.031** (6) | 0.001 (5) | 294ms / 13ms | Field CLS improved vs 0.419; keep #888 open |
| `/work/ifs-design-system/` | 0.040 (5) | 0.246 (1) | **6512ms**† / 10ms | † Chrome/Linux agent noise (8200+6512); ignore |
| `/biography/` | 0.028 (1) | 0.000 (1) | 23ms / 21ms | Low n |
| `/whats-new/` | 0.011 (1) | 0.000 (1) | 447ms / 13ms | Low n |

Sitewide `query-web-vitals`: LCP/CLS/INP/FCP mostly good; IFS LCP “poor” is the Linux agent outlier above.

## Live HTML / manual (Playwright + Chrome, ~08:00 CEST)

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `#chat-form img.chat-header-avatar` still `src="/assets/portrait.png"`; file **258147** bytes; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn only (`https://www.linkedin.com/in/alehar/`); no mailto / CV PDF.
- Chat dock `position:fixed; bottom:0`; theme toggle works.
- `/work/` one `.proof-card` → `/work/ifs-design-system/`; cold CLS ≈ 0.025 (early observer).
- Screenshots: `manual/*-desktop.png`, `manual/home-mobile.png`, `manual/work-mobile.png`, chat-open + theme-toggled.

## Issue actions

None. Specs on #888/#889/#890 already ≥80 ready. Evidence not meaningfully new/worse → no spam comments. Semantic search MCP returned empty (known bot-issue visibility); status confirmed via `issue_read` + live HTML.

## vs 2026-09-21

| Check | 2026-09-21 | 2026-09-28 | Delta |
| --- | --- | --- | --- |
| Prod SENTRY | `819cd759` | `819cd759` | same release |
| /work/ lab desktop CLS | ~0.03 | 0.029 | same lab swing |
| /work/ field CLS desktop | 0.419 (n=10) | 0.031 (n=6) | improved; keep #888 |
| Google Fonts | live | live | same #889 |
| Chat avatar | 258147 / webp 404 | 258147 / webp 404 | same #890 |
| Home desktop | 100 | 100 | same |
| Home mobile lab | 83 | 73 | lab noise (LCP/fonts RB) |
