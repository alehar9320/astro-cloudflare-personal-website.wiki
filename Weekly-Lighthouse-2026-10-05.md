# Weekly Lighthouse — 2026-10-05

Prod: https://me.alehar.workers.dev/ · SENTRY `9ff88fc1` (`9ff88fc1ff3496496065e853e12dd80b17eb34cc`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-10-05/` (box only) · manual `/workspace/weekly-lh-2026-10-05/manual/`

## Verdict

**SILENT.** No new visitor-felt regression vs 2026-09-28. Prod moved `819cd759` → `9ff88fc1` (#1488, merged 2026-09-29 ~05:27 CEST): one-sentence copy edit in `src/content/work/ai-coding-copilots.md` + `package.json` overrides (undici 7.30.0, fast-uri 3.1.8, devalue 5.9.1) + Jules journal. Client JS resource bytes identical (only hashes changed), transfer identical (~601–637 KiB). None of the open Jules PRs (#1565–#1572) are on main. Standing FAIL still open and unchanged: **#888** `/work/` CLS, **#889** Google Fonts, **#890** chat avatar bytes. No comments (evidence not new/worse), no new issues.

Lab mobile scores swung (home 73→85, whats-new 72→95, /work/ 83→73) and TBT rose (27→188ms home mobile) — box CPU was contended (Lighthouse benchmarkIndex ~1950 vs ~3000 last week, load avg ~8.6) and LCP is render-delay on `body > div.stack` behind render-blocking fonts. Same bytes → lab noise.

## Lab (Lighthouse 12.8.2, `--disable-dev-shm-usage`)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | 85 / 3.0s / 0.000 / 188ms | **100** / 0.6s / 0.017 / 1ms |
| /work/ | 73 / 5.2s / 0.000 / 75ms | **100** / 0.6s / **0.029** / 0 |
| /work/ifs-design-system/ | 72 / 5.3s / 0.000 / 22ms | 99 / 0.9s / 0.037 / 16ms |
| /biography/ | 73 / 5.2s / 0.000 / 98ms | 99 / 0.8s / 0.028 / 0 |
| /whats-new/ | 95 / 2.6s / 0.016 / 113ms | 99 / 0.9s / 0.021 / 20ms |

Render-blocking still `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…` (~1.1–1.16s mobile). Transfer ~601–637 KiB. Portrait.png on every page (**258147** B / ~252 KiB). Unused JS 0–99 KiB est. (pre-existing). JS 218.0 KiB both weeks.

## Field (PostHog p75, 7d, device-split HogQL, prod host, Chrome/Linux agents excluded)

| Path | CLS p75 Desktop (n) | CLS p75 Mobile (n) | LCP p75 Desk / Mob | FCP p75 Desk / Mob |
| --- | --- | --- | --- | --- |
| `/` | 0.017 (2) | 0.000 (8) | 19ms / 24ms | 454ms / **2226ms** (n=16) → #889 |
| `/work/` | **0.029** (1) | 0.018 (1) | 22ms / 42ms | 372ms / 1000ms |
| `/work/ifs-design-system/` | 0.030 (1) | 0.000 (4) | 18ms / 28ms | 380ms / 2308ms |
| `/biography/` | 0.029 (1) | 0.000 (1) | 16ms / 22ms | 382ms / 1754ms |
| `/whats-new/` | 0.021 (1) | 0.000 (1) | 21ms / 14ms | 356ms / 1738ms |

Very low traffic (prod web_vitals: Android 30, Mac 13, Linux agents 22). INP 88ms (n=1). No IFS LCP agent outlier this week.

## Live HTML / manual (Playwright + Chrome, ~08:00 CEST)

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `img.chat-header-avatar` still `src="/assets/portrait.png"`; **258147** B; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn only (`https://www.linkedin.com/in/alehar/`); 0 mailto / 0 PDF incl. /contact/.
- Chat dock `position:fixed; bottom:0`, opens to stage; theme toggle works.
- `/work/` one `.proof-card` → `/work/ifs-design-system/`; cold CLS 0.025–0.027 desktop (same as 09-28), 0 mobile.

## Issue actions

None. #888/#889/#890 open (last comments 2026-09-07), specs already ≥80; evidence unchanged → no comment. Open-issue keyword scan (129 open) found no other perf issue needing update.

## vs 2026-09-28

| Check | 2026-09-28 | 2026-10-05 | Delta |
| --- | --- | --- | --- |
| Prod SENTRY | `819cd759` | `9ff88fc1` | #1488 copy + dep overrides; no visitor perf change |
| /work/ lab desktop CLS | 0.029 | 0.029 | same |
| /work/ field CLS desktop | 0.031 (n=6) | 0.029 (n=1) | same; keep #888 |
| /work/ cold manual CLS | ~0.025 | 0.025–0.027 | same |
| Mobile home FCP field | 2325ms | 2226ms | same #889 |
| Google Fonts | live | live | same #889 |
| Chat avatar | 258147 / webp 404 | 258147 / webp 404 | same #890 |
| Home desktop | 100 | 100 | same |
| Home mobile lab | 73 | 85 | lab noise (host CPU, font RB) |
