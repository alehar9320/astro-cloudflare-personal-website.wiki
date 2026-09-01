# Tech Radar

**Owner:** Ben (architecture) · **Sweep:** 2026-09-01 CEST · **Tip:** `b34ed05b`  
**Live:** https://me.alehar.workers.dev/ · Sibling: [Taste Radar](Taste-Radar) (visitor taste). This page is **engineering**.

## Exec summary

**2026-09-01 CEST · free-only · no ring flips** (first engineering radar). Adopt = what live `origin/main` (`b34ed05b`) actually runs. No paid seats, no mandatory credit card. Workers + Static Assets only (not Pages). Hire LinkedIn. Overlay `69ca717`. Stay off **#800**. Do not Adopt GitHub / PostHog / Sentry MCP.

| Ring | This sweep (compact) |
| --- | --- |
| **Adopt** | Astro 7 + `@astrojs/cloudflare` Workers · custom Worker entry · Wrangler 4 · Workers AI llama-3.1-8b-instruct-fast · KV CHAT_STORE · vanilla CSS/JS chat · content collections + Zod 4 · PostHog + Sentry free tiers wired · CI (lint/test/build) |
| **Trial** | CSS View Transitions / ClientRouter+persist · CSS Anchor Positioning · Astro Fonts self-host · axe-core + Lighthouse CI · patch train 7.2.10 / 14.2.6 · Workers AI Gateway |
| **Assess** | Cloudflare route cache beta · Durable Objects for chat · CF Images billed path · D1/R2 · WCAG 3.0 · dual Worker entry · paid Context7 / paid AI models |
| **Hold** | GitHub/PostHog/Sentry MCP as Adopt · Pages / Workers Sites · Render as prod · Tailwind/React islands · accessibility overlays · chat-as-homepage · email/CV · reopening #800 · title inflation |

Quiet vs last sweep on rings: verify tip; no invented Adopt. Not the eng queue ([#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)). Writing shape: [Wiki UX writing bar](UX-Writing).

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

Verified from package.json, astro.config.mjs, wrangler.jsonc, src/cloudflare-worker.ts, chat API, mcp_config.json, CI, layouts on tip `b34ed05b`.

### Runtime and deploy

- **Astro 7.x** (astro ^7.2.4; Node >=22.12.0) MIT. Static default. Upstream patch line: astro@7.2.10.
- **@astrojs/cloudflare ^14.2.3** Workers + Static Assets, not Pages. Upstream: @astrojs/cloudflare@14.2.6.
- **Custom Worker** `src/cloudflare-worker.ts` — live entry.
- **Wrangler 4** + wrangler.jsonc. Regenerate worker types after binding changes.
- **Workers AI** `@cf/meta/llama-3.1-8b-instruct-fast` via `env.AI`. Free neurons on Workers Free.
- **KV CHAT_STORE** rate limits.
- **@astrojs/node** Jules/`RENDER=true` only — not production failover.

### App and content

- Vanilla CSS (`global.css`); no Tailwind. Vanilla JS chat in `Chat.astro`. Content collections + Zod 4. Google Fonts CDN Public Sans + Rubik (live). Skip link + `lang=en`. WCAG 2.2 AA as craft.

### Observability / DX

- **posthog-js** EU host; free tier. **@sentry/astro** + cloudflare; free Developer plan; keep Replay inside free quota.
- TypeScript strict, Vitest 4, ESLint/Prettier/Husky, GitHub Actions CI, Codecov OSS path.
- mcp_config.json document-only (astro-docs, context7, render for Jules).

</details>

<details>
<summary>Trial / Assess / Hold detail</summary>

### Trial

- Astro ClientRouter + `transition:persist` (or CSS `@view-transition` first). Measure INP; honor reduced-motion.
- CSS View Transitions (cross-document) — zero JS spike.
- CSS Anchor Positioning for dock/tooltips.
- Astro Fonts API self-host (drop Google runtime request).
- axe-core + Lighthouse CI free gates.
- Patch train to astro@7.2.10 / @astrojs/cloudflare@14.2.6 when lockfile confirms.
- Workers AI Gateway (free) in front of instruct-fast.

### Assess

- `cacheCloudflare()` / route caching (experimental / beta).
- Durable Objects for chat (KV already covers live need).
- Cloudflare Images billed path — prefer real artifacts in `public/`.
- D1 / R2 (no live need). WCAG 3.0 WD — stay on 2.2 AA.
- Dual entry via `src/fetch.ts` — don’t. Context7 beyond free key. Render MCP Jules-only. Paid Workers AI catalog models. Soft-nav as Search strategy (measure only).

### Hold

GitHub/PostHog/Sentry MCP as Adopt · Pages / Workers Sites · GitHub Pages second site · Render as prod · paid DX/design tools · SaaS that needs paid plan to be useful · Tailwind/framework rewrites · React/Vue/Svelte islands without need · Popper/Floating UI · a11y overlay widgets · paid-only Workers AI models · chat-as-homepage / ungrounded AMA · public email/CV · reopening #800 · title inflation / undoing overlay `69ca717`.

</details>

<details>
<summary>Industry notes + sources</summary>

- Astro 7: Rust compiler, Vite 8 + Rolldown; Cloudflare CDN cache provider still experimental.
- Workers Free sized for this site if chat stays rate-limited.
- Wrangler 4.125+ expected by current adapter.
- View Transitions + Anchor Positioning are 2026 cross-engine; not on live CSS yet.
- Craft bar: WCAG 2.2 AA + CWV (LCP 2.5s, INP 200ms, CLS 0.1).

Sources: live tip via `gh` (package.json, astro.config, wrangler, worker entry, chat API, CI, ADR 0001) · [Astro 7](https://astro.build/blog/astro-7/) · [Workers + Astro](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

</details>

## Out of scope

Implementing, opening a code PR, or treating this page as the eng queue ([#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)).
