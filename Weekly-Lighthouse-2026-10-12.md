# Weekly Lighthouse — 2026-10-12

Prod: https://me.alehar.workers.dev/ · SENTRY `1e4d0b71` (`1e4d0b714c72e370d73eab7736aad0362907cb46`) · LH CLI 12.8.2 · artifacts `/workspace/weekly-lh-2026-10-12/` (box only) · manual `/workspace/weekly-lh-2026-10-12/manual/`

## Verdict

**SILENT.** No new visitor-felt regression vs 2026-10-05. Prod moved `9ff88fc1` → `1e4d0b71` (73 commits on main): hire CTAs consolidated to chrome ContactCTA, chat desktop open-stage top sync (#939/#1634), a11y/touch/forced-colors, whats-new visitor changelog, compositor hover micro-interactions (`enable_proof_slide_v1`, `portfolio_zoom_v1` both true), posthog-js 1.417→1.435.8 (idle). Standing FAIL still open and unchanged: **#888** `/work/` CLS, **#889** Google Fonts, **#890** chat avatar bytes. No comments (evidence not new/worse), no new issues.

LH IFS mobile CLS 0.246 is **lab noise** — Playwright cold CLS on `/work/ifs-design-system/` mobile is 0.000 ×3; the 0.246 PostHog Android sample at 06:03 UTC matches this run’s LH window. Desktop cold CLS `/work/` 0.033 (logo-wobble + proof-card/tldr font settle) stays in the recent ~0.03 band, far below historical 0.48–0.52. JS transfer ~218→240 KiB from posthog-js bump (idle-split); Google Fonts still render-blocking ~1.08s mobile. Host was calm (benchmarkIndex ~2855–3100, load avg ~1.1).

## Lab (Lighthouse 12.8.2, `--disable-dev-shm-usage`)

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | 83 / 4.0s / 0.027 / 40ms | 99 / 0.7s / 0.024 / 0 |
| /work/ | 91 / 2.9s / 0.022 / 22ms | 99 / 0.8s / **0.022** / 0 |
| /work/ifs-design-system/ | 79 / 2.9s / 0.246† / 19ms | 99 / 0.8s / 0.043 / 0 |
| /biography/ | 91 / 2.8s / 0.022 / 22ms | 99 / 0.8s / 0.020 / 0 |
| /whats-new/ | 82 / 4.1s / 0.022 / 35ms | 99 / 0.8s / 0.018 / 0 |

† Simulated mobile only; cold Playwright mobile CLS = 0.000. Render-blocking still `fonts.googleapis.com/css2?family=Public+Sans…&family=Rubik…` (~1.08s mobile). Transfer ~621–658 KiB. Portrait.png on every page (**258147** B). JS ~240 KiB (was 218). Unused JS ~25–87 KiB est.

## Field (PostHog p75, 7d, device-split HogQL, prod host, Chrome/Linux + today’s LH window excluded)

| Path | CLS p75 Desktop (n) | CLS p75 Mobile (n) | LCP p75 Desk / Mob | FCP p75 Desk / Mob |
| --- | --- | --- | --- | --- |
| `/` | — (0) | 0.000 (1) | — / 15ms | 894ms (5) / **1526ms** (3) → #889 |
| `/work/` | — (0) | — (0) | — / — | 1576ms (1) / — |
| `/whats-new/` | — (0) | — (0) | — / — | 1452ms (6) / 840ms (1) |
| `/contact/` | 0.010 (1) | — | 416ms / — | 380ms / — |

Very low traffic (prod `$web_vitals` 7d: Linux Chrome 8, Win Edge 7, Win FF 6, Android Chrome 5, Mac Chrome 4, Win Chrome 4, iOS Safari 2). INP p75 `/` 52ms / `/contact/` 64ms (pooled). Site-wide CLS all good (max IFS 0.027). No real visitor CLS regression.

## Live HTML / manual (Playwright + Chrome, ~08:06 CEST)

- Google Fonts preconnect + stylesheet still in `<head>` (#889).
- `img.chat-header-avatar` still `src="/assets/portrait.png"`; **258147** B; `/assets/chat-avatar.webp` **404** (#890).
- Hire LinkedIn only (`https://www.linkedin.com/in/alehar/`); 0 mailto / 0 PDF.
- Chat dock `position:fixed; bottom:0`, opens; theme toggle light→dark works.
- `/work/` one `.proof-card` → `/work/ifs-design-system/`; cold CLS desktop 0.033 (`proof-card` + `logo-wobble`), mobile 0.

## Issue actions

None. #888/#889/#890 open (PRs #948/#949/#1048 still OPEN); specs already ≥80; evidence unchanged → no comment. Keyword scan found no other open perf issue needing update.

## vs 2026-10-05

| Check | 2026-10-05 | 2026-10-12 | Delta |
| --- | --- | --- | --- |
| Prod SENTRY | `9ff88fc1` | `1e4d0b71` | 73 commits; hire chrome-only, chat stage, hover CSS, posthog bump |
| /work/ lab desktop CLS | 0.029 | 0.022 | same band; keep #888 |
| /work/ cold manual CLS | 0.025–0.027 | 0.033 | same band (font + logo-wobble) |
| Mobile home FCP field | 2226ms (n=16) | 1526ms (n=3) | low-n swing; Google Fonts still live → #889 |
| Google Fonts | live | live | same #889 |
| Chat avatar | 258147 / webp 404 | 258147 / webp 404 | same #890 |
| JS transfer | ~218 KiB | ~240 KiB | posthog-js idle bump; not first-paint |
| Home desktop | 100 | 99 | noise / font RB |
| IFS mobile LH CLS | 0.000 | 0.246 | lab noise (cold = 0) |
