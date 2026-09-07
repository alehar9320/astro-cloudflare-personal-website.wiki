# Tech Radar

**Owner:** Ben (architecture) · **Sweep:** 2026-09-07 CEST · **Tip:** `46a02398`  
**Live:** https://me.alehar.workers.dev/ · Sibling: [Taste Radar](Taste-Radar) (visitor taste). This page is **engineering**.

## Exec summary

**2026-09-07 CEST · free-only · no Adopt ring flips** · tip `b34ed05b` → `46a02398`. Live still Astro 7.2.x Workers + custom entry; patch train retargeted to **astro@7.3.1** + **@astrojs/cloudflare@14.3.0** (`finalize()` for custom Worker). No paid seats, no mandatory credit card. Workers + Static Assets only (not Pages). Hire LinkedIn. Overlay `69ca717`. Stay off **#800**. Do not Adopt GitHub / PostHog / Sentry MCP.

| Ring | This sweep (compact) |
| --- | --- |
| **Adopt** | Astro **7.2.9** + `@astrojs/cloudflare` **14.2.3** Workers · custom Worker entry · Wrangler **4.127.1** · Workers AI llama-3.1-8b-instruct-fast · KV CHAT_STORE · vanilla CSS/JS chat · content collections + Zod **4.5.4** · PostHog + Sentry **10.72** free tiers · CI (lint/test/build) |
| **Trial** | CSS View Transitions / ClientRouter+persist · CSS Anchor Positioning (Baseline) · Astro Fonts self-host · axe-core + Lighthouse CI · **astro@7.3.1 / @astrojs/cloudflare@14.3.0** (+ `finalize()`) · Workers AI Gateway (default / free observability) |
| **Assess** | Cloudflare route cache beta · experimental `incrementalBuild` (tiny site → low win) · Durable Objects for chat · CF Images billed path · D1/R2 · WCAG 3.0 · dual Worker entry · paid Context7 / paid AI models · AI Gateway prepaid credits |
| **Hold** | GitHub/PostHog/Sentry MCP as Adopt · Pages / Workers Sites · Render as prod · Tailwind/React islands · accessibility overlays · chat-as-homepage · email/CV · reopening #800 · title inflation |

Quiet on Adopt membership: verify tip; no invented Adopt. Not the eng queue ([#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)). Writing shape: [Wiki UX writing bar](UX-Writing).

## Policy (one breath)

Every blip must be **completely free to use** (OSI or useful free tier without paid seat / mandatory card). Render = Jules test only (`RENDER=true`), not failover ([ADR 0001](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/docs/adr/0001-cloudflare-production-render-jules.md)). `mcp_config.json` is document-only: `astro-docs`, `render`, `context7`.

<details>
<summary>How to read + Adopt detail (live stack)</summary>

| Ring | Meaning |
| --- | --- |
| **Adopt** | Live on `origin/main` today. Verified. Do not invent. |
| **Trial** | Free, relevant, not yet live. Spike, measure, keep or kill. |
| **Assess** | Watch. Do not ship as visitor experience or new paid dependency. |
| **Hold** | Wrong for this OSS personal site, paid-gated, deprecated, or out of bounds. |

Verified from package.json / package-lock, astro.config.mjs, wrangler.jsonc, src/cloudflare-worker.ts, chat API, mcp_config.json, CI on tip `46a02398`.

### Runtime and deploy

- **Astro 7.2.9** (lock; range ^7.2.9; Node >=22.12.0) MIT. Static default. Upstream latest: **astro@7.3.1**
- **@astrojs/cloudflare 14.2.3** Workers + Static Assets, not Pages. Upstream: **@astrojs/cloudflare@14.3.0** (ships `finalize()` for custom entry).
- **Custom Worker** `src/cloudflare-worker.ts` — live entry via `@astrojs/cloudflare/entrypoints/server` (not yet `astro/fetch` + `finalize()`).
- **Wrangler 4.127.1** + wrangler.jsonc. Regenerate worker types after binding changes.
- **Workers AI** `@cf/meta/llama-3.1-8b-instruct-fast` via `env.AI`. Free neurons on Workers Free.
- **KV CHAT_STORE** rate limits.
- **@astrojs/node** Jules/`RENDER=true` only — not production failover.

### App and content

- Vanilla CSS (`global.css`); no Tailwind. Vanilla JS chat in `Chat.astro`. Content collections + Zod 4.5.4. Google Fonts CDN Public Sans + Rubik (live). Skip link + `lang=en`. WCAG 2.2 AA as craft.

### Observability / DX

- **posthog-js** EU host; free tier. **@sentry/astro** + **@sentry/cloudflare** 10.72; free Developer plan; keep Replay inside free quota.
- TypeScript strict, Vitest 4, ESLint/Prettier/Husky, GitHub Actions CI, Codecov OSS path.
- mcp_config.json document-only (astro-docs, context7, render for Jules).

</details>

<details>
<summary>Trial / Assess / Hold detail</summary>

### Trial

- Astro ClientRouter + `transition:persist` (or CSS `@view-transition` first). Measure INP; honor reduced-motion.
- CSS View Transitions (cross-document) — zero JS spike.
- CSS Anchor Positioning for dock/tooltips (Baseline Newly Available; still `@supports` + fallback).
- Astro Fonts API self-host (drop Google runtime request).
- axe-core + Lighthouse CI free gates.
- **Patch train to astro@7.3.1 / @astrojs/cloudflare@14.3.0** when Dependabot/lockfile allows — `finalize()` matches this repo’s custom Worker entry; do not invent a second entry shape.
- Workers AI Gateway free path (default gateway / observability). Stay on free Workers AI neurons; do not adopt prepaid credit wallets.

### Assess

- `cacheCloudflare()` / route caching (experimental / beta).
- Experimental Astro `incrementalBuild` — low win on this tiny site; CI cacheDir churn outweighs.
- Durable Objects for chat (KV already covers live need; DO Dynamic Workers concurrency bump is noise here).
- Cloudflare Images billed path — prefer real artifacts in `public/`.
- D1 / R2 (no live need). WCAG 3.0 WD — stay on 2.2 AA.
- Dual entry via `src/fetch.ts` — don’t. Context7 beyond free key. Render MCP Jules-only. Paid Workers AI catalog models. Soft-nav as Search strategy (measure only).
- AI Gateway prepaid / unified billing credits — paid path; out of free-only policy unless usage stays on free Workers AI without a card.

### Hold

GitHub/PostHog/Sentry MCP as Adopt · Pages / Workers Sites · GitHub Pages second site · Render as prod · paid DX/design tools · SaaS that needs paid plan to be useful · Tailwind/framework rewrites · React/Vue/Svelte islands without need · Popper/Floating UI · a11y overlay widgets · paid-only Workers AI models · chat-as-homepage / ungrounded AMA · public email/CV · reopening #800 · title inflation / undoing overlay `69ca717`.

</details>

<details>
<summary>Industry notes + sources</summary>

- Astro 7: Rust compiler, Vite 8 + Rolldown; Cloudflare CDN cache provider still experimental; Astro 7.3.1 upstream.
- Tip 46a02398: live deps astro 7.2.9, wrangler 4.127.1, Sentry 10.72, zod 4.5.4; stack shape unchanged. Workers Free sized if chat stays rate-limited.
- Workers AI Gateway free observability stays Trial; prepaid credits Assess under free-only.
- Anchor Positioning Baseline 2026; View Transitions still Trial; not on live CSS yet.
- Craft bar: WCAG 2.2 AA + CWV (LCP 2.5s, INP 200ms, CLS 0.1).

Sources: live tip via `gh` as alehar9320-bot (package.json, package-lock, astro.config, wrangler, worker entry, chat API, CI, ADR 0001) · [Astro 7.3](https://astro.build/blog/astro-730/) · [Workers + Astro](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

</details>

## Out of scope

Implementing, opening a code PR, or treating this page as the eng queue ([#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)).
