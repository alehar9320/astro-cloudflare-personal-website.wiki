# Weekly Lighthouse — 2026-09-14

Prod: https://me.alehar.workers.dev/ · SENTRY `903d4412` (`903d44123345fcd7caf96de277fea99feb1ec458`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-09-14/` (box only) · manual `/workspace/weekly-lh-2026-09-14/manual/`

## Verdict

**SILENT.** No new visitor-felt regressions vs 2026-09-07. Standing FAIL still open: **#888** `/work/` desktop CLS, **#889** Google Fonts, **#890** chat avatar bytes. No issue comments (evidence unchanged / not worse). No new issues.

## Lab (Lighthouse 12.8.2, `--disable-dev-shm-usage`)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | **95** / 2.6s / 0.063 / 20ms | **100** / 0.7s / 0.021 / 0 |
| /work/ | 74 / 4.0s / **0.193** / 10ms | 77 / 0.8s / **0.519** / 0 |
| /work/ifs-design-system/ | 88 / 2.6s / 0.169 / 20ms | 99 / 0.7s / 0.040 / 0 |
| /biography/ | 98 / 2.1s / 0.022 / 10ms | **100** / 0.6s / 0.043 / 0 |
| /whats-new/ | 95 / 2.6s / 0.001 / 10ms | **100** / 0.7s / 0.012 / 0 |

Render-blocking still includes `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…` (~64 KiB gstatic). Transfer ~601–638 KiB. Portrait.png requested on every page (~258 KiB). Unused JS ~62–132 KiB estimated waste (pre-existing).

## Field (PostHog p75, ~7d, filter test accounts)

| Path | CLS p75 Desktop (n) | CLS p75 Mobile (n) | Notes |
| --- | --- | --- | --- |
| `/` | 0.022 (153) | 0.023 (96) | Good |
| `/work/` | **0.480** (18) | 0.362 (7) | Matches #888; lab desktop still 0.519; **not worse** than prior 0.493 (n=119) |
| `/work/ifs-design-system/` | 0.040 (17) | 0.120 (17) | OK / borderline mobile |
| `/biography/` | 0.043 (1) | 0.032 (3) | Low n |
| `/whats-new/` | 0.013 (15) | 0.001 (13) | Good |

LCP sitewide good via `query-web-vitals` (home ~392ms, /work/ifs ~398ms). FCP mostly good. INP outliers `/whats-new/` 944ms n=1, `/work/ai-coding-copilots/` 5028ms n=3 → **noise, ignore**.

## Live HTML / manual

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `#chat-form img.chat-header-avatar` still `src="/assets/portrait.png"`; file **258147** bytes; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn only (`https://www.linkedin.com/in/alehar/`); no mailto / CV PDF in spot checks.
- Chat dock at bottom (`bottom: 0`); theme toggle light→dark works; pages feel fast on desktop; /work/ proof-card still the known CLS hotspot.

## Issue actions

None. Specs on #888/#889/#890 already ≥80 ready. Evidence not meaningfully new/worse → no spam comments.

## vs 2026-09-07

| Check | 2026-09-07 | 2026-09-14 | Delta |
| --- | --- | --- | --- |
| Prod SENTRY | `46a02398` | `903d4412` | new release, no perf regression |
| /work/ lab desktop CLS | 0.519 | 0.519 | same |
| /work/ field CLS desktop | 0.493 (n=119) | 0.480 (n=18) | not worse (smaller n) |
| Google Fonts | live | live | same #889 |
| Chat avatar | 258147 / webp 404 | 258147 / webp 404 | same #890 |
| Home desktop | ~100 | 100 | same |

