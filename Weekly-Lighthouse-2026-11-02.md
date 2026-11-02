# Weekly Lighthouse — 2 Nov 2026

**Verdict: no visitor-felt regression. One new spec filed: [#1768](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1768)** (stop loading the unused 33 KiB PostHog `surveys.js` on every page). Standing items unchanged: #889 Google Fonts render-blocking, #890 chat avatar loads the 258 KB `portrait.png`.

Prod SENTRY `3daa72cd` (unchanged since ~20 Oct; first full audit of this tip because the 19 Oct and 26 Oct runs could not start). Lighthouse CLI 12.8.2, simulated throttling, benchmarkIndex ~3000–3500.

## Lab

| Page | Mobile perf / LCP / CLS / TBT | Desktop perf / LCP / CLS / TBT |
| --- | --- | --- |
| Home | 91 / 2.9s / 0.027 / 82ms | 99 / 0.8s / 0.028 / 0 |
| /work/ | 91 / 2.9s / 0.022 / 16ms | 99 / 0.8s / 0.038 / 0 |
| /work/ifs-design-system/ | 88 / 2.9s / 0.093 / 22ms | 98 / 0.8s / 0.067 / 0 |
| /biography/ | 91 / 2.9s / 0.021 / 32ms | 99 / 0.8s / 0.022 / 0 |
| /whats-new/ | 91 / 2.9s / 0.000 / 41ms ¹ | 99 / 0.8s / 0.022 / 0 |

¹ First run was 72 / 5.5s (simulated render delay); two reruns both 91 / 2.9s, so that was noise.

- Transfer ~626–663 KiB per page; script ~245 KiB (240 on 12 Oct; posthog-js 1.435.8 → 1.438.7).
- Render-blocking: Google Fonts CSS (~1.1–1.2s mobile, ~0.39s desktop) plus BaseLayout CSS on mobile (#889).
- `portrait.png` 258 KB on every page as the 40×40 chat avatar (#890).
- PostHog `surveys.js` 33 KiB on every page, ~28 KiB unused; the project has 0 surveys (#1768).

## Cold CLS (Playwright, 3 runs each)

Desktop `/` 0.021, `/work/` 0.020–0.033, IFS 0.038; mobile all 0.000. Identical to 12 Oct. Lighthouse IFS mobile 0.093 is simulate-only.

## Field (PostHog project 171414)

Too thin to read: 2 `$web_vitals` events on prod in 14 days. Prod pageviews fell from ~84/week (12 Oct week) to 6 and 1. A probe with automation flags removed confirmed capture still works (`POST https://eu.i.posthog.com/e/` fires), so this is a traffic drop, not broken analytics. Headless browsers are filtered as bots by posthog-js, as expected.

## Manual

Google Fonts still in `<head>`. Chat docked at bottom (`#chat-container` fixed, bottom 0) and opens. Theme toggle light → dark works. Hire path LinkedIn only (`https://www.linkedin.com/in/alehar/`), 0 mailto, 0 CV PDF. `/work/` has one `.proof-card` → `/work/ifs-design-system/`.

Prior: [12 Oct](Weekly-Lighthouse-2026-10-12)
