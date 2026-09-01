# Tech Radar

**Sweep date:** 2026-09-01 CEST  
**Verified against:** `origin/main` tip `b34ed05b` (2026-09-01)  
**Live site:** https://me.alehar.workers.dev/  
**Wiki sibling:** [Taste Radar](Taste-Radar) is visitor-taste rings (Sage). This page is **engineering**.

## Policy

This repo is **open source and personal-use**. That is the benefit. Every blip on this radar must be **completely free to use**:

- OSI-licensed (or equivalent public license), **or**
- a vendor free tier that is useful **without a paid seat and without a mandatory credit card**

Do **not** recommend paid DX, commercial design tools, or SaaS that requires a paid plan to be useful. Stay on Cloudflare Workers free-plan shapes (Workers + Assets, KV, Workers AI free neuron allocation). Render is Jules test/debug only (`RENDER=true`), not production and not failover ([ADR 0001](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/docs/adr/0001-cloudflare-production-render-jules.md)). Hire path is LinkedIn only. Overlay `69ca717` stays. Stay off GitHub issue **#800** (closed). `mcp_config.json` is **document-only**: `astro-docs`, `render`, `context7` — do **not** add GitHub / PostHog / Sentry MCP servers as Adopt.

## How to read

| Ring | Meaning |
| --- | --- |
| **Adopt** | What **live origin/main actually uses** today. Verified via `gh` on this sweep. Do not invent. |
| **Trial** | Free, relevant, not yet the live stack. Spike, measure, keep or kill. |
| **Assess** | Watch. Do not ship as the visitor experience or as a new paid dependency. |
| **Hold** | Wrong for this OSS personal site, paid-gated, deprecated, or explicitly out of bounds. |


## Adopt (live origin/main)

Verified from package.json, astro.config.mjs, wrangler.jsonc, src/cloudflare-worker.ts, src/pages/api/chat.ts, mcp_config.json, CI, and layouts on tip b34ed05b.

### Runtime and deploy

- **Astro 7.x** (astro ^7.2.4; Node >=22.12.0) MIT. Default output is static. Vite 8 / Rolldown comes with Astro 7. Upstream patch line as of this sweep: astro@7.2.10.
- **@astrojs/cloudflare ^14.2.3** official Workers adapter. Production is Workers + Static Assets, not Pages. Upstream patch line: @astrojs/cloudflare@14.2.6 (wrangler ^4.125.0).
- **Custom Worker** src/cloudflare-worker.ts wraps @astrojs/cloudflare/entrypoints/server; run_worker_first only for /404. This is the live entry (wrangler.jsonc main).
- **Wrangler 4** (wrangler ^4.125.0) + wrangler.jsonc (compatibility_date 2026-03-12, observability.enabled). Apache-2.0. Regenerate worker types after binding changes.
- **Cloudflare Workers AI** @cf/meta/llama-3.1-8b-instruct-fast via env.AI for the chat twin. Free neuron allocation on Workers Free (10k neurons/day). This small instruct-fast model is the live choice, not a paid-only catalog model.
- **Workers KV CHAT_STORE** hourly/daily chat rate limits. Free-plan KV is enough for this personal site.
- **@astrojs/node** is not production. Present only for Jules when RENDER=true (standalone Node). Keep the split; do not treat Render as failover.

### App and content

- **Vanilla CSS** (src/styles/global.css). No Tailwind (AGENTS.md never-list). Includes prefers-reduced-motion.
- **Vanilla JS chat** (src/components/Chat.astro script, not a framework island). Bottom dock, AI disclosure, LinkedIn-only hire.
- **Astro Content Collections** work (Markdown) + flags (JSON), Zod schemas in src/content.config.ts.
- **Zod 4** (zod ^4.4.3) for chat request validation and collections. MIT.
- **Google Fonts CDN** Public Sans + Rubik in MainHead.astro (this is what live uses; not the Astro Fonts API).
- **Skip link + lang=en** in BaseLayout.astro. WCAG 2.2 AA as craft, not a paid overlay.

### Observability (free tiers actually wired)

- **posthog-js ^1.372.6** idle-init in PostHog.astro; EU host https://eu.i.posthog.com. PostHog free tier: no credit card, generous event cap. Do not Adopt PostHog MCP.
- **@sentry/astro + @sentry/cloudflare ^10.50.0** integration in astro.config.mjs; client/server configs no-op without DSN. Sentry Developer plan is free for one user. Do not Adopt Sentry MCP. Session Replay is configured but keep volume inside the free Developer quota (replay is the easy way to blow the free plan).

### DX already in the repo (not visitor-facing)

- **TypeScript (strict)** + @astrojs/check
- **Vitest 4** + v8 coverage + jsdom; HTML smoke (scripts/html-smoke.mjs)
- **ESLint 10** + eslint-plugin-astro + Prettier + prettier-plugin-astro + Husky / lint-staged
- **GitHub Actions CI** format, lint, audit, tests, Codecov upload, astro build (free for public OSS)
- **Codecov** (@codecov/vite-plugin + codecov-action) OSS/public-repo path; skip if it ever requires a paid seat
- **mcp_config.json (document-only)** astro-docs (https://mcp.docs.astro.build/mcp, free remote), context7 (free anonymous / free API key), render (Jules path only). These are docs for agents, not runtime Adopt of extra MCP servers.

## Trial

Free, on-mission, not what live main ships yet.

- **Astro ClientRouter + transition:persist** keep the bottom chat alive across navigations without turning the site into an SPA. Native cross-document View Transitions are Baseline-enough in 2026; prefer CSS @view-transition first if persist-state is not required. Measure INP; chat must not regress it. Honor prefers-reduced-motion (already in global CSS).
- **CSS View Transitions (cross-document)** production-ready across Chromium, Safari, Firefox in 2026. Zero JS. Better first spike than ClientRouter for a mostly-static MPA.
- **CSS Anchor Positioning** Interop 2026 / Baseline 2026 (Chrome 125+, Safari 26+, Firefox 147+). Useful for dock / tooltip placement without Popper.js or Floating UI. Not in global.css today.
- **Astro Fonts API (self-host)** drop the Google Fonts runtime request; one preload. Live still uses the Google CSS2 stylesheet.
- **axe-core (CLI or Playwright wrapper) + Lighthouse CI** OSI, no seat. CI today is format/lint/audit/vitest/html-smoke only. A free a11y + CWV gate is the missing quality ring.
- **Patch train to astro@7.2.10 / @astrojs/cloudflare@14.2.6** ranges already allow it; confirm lockfile on main before calling it shipped.
- **Workers AI Gateway (free Cloudflare)** caching/limits in front of llama-3.1-8b-instruct-fast. Not in wrangler.jsonc today.

## Assess

Watch. Do not make these the visitor experience or a new paid dependency.

- **cacheCloudflare() / Astro route caching CDN provider** @astrojs/cloudflare experimental; Workers Cache has been private-beta gated. A mostly-static site may not need it. Do not enable without confirming it works on Workers Free.
- **Durable Objects for chat session/resume** free-plan DO exists, but KV rate-limits already solve the live need. Complexity tax.
- **Cloudflare Images (paid beyond a small free allotment)** adapter already sets astro/assets/services/cloudflare-binding; live case images are still public/assets/ (including stock). Prefer real artifacts in public/ over a billed Images product.
- **D1 / R2** free tiers exist; this site has no relational or object-store need on main.
- **WCAG 3.0** Working Draft. Stay on WCAG 2.2 AA.
- **Astro Advanced Routing src/fetch.ts** Astro 7 default reserved name. Live already has src/cloudflare-worker.ts. Do not dual-entry.
- **Context7 usage beyond the free anonymous/free-key tier** Pro is a paid seat; stop at the free key.
- **Render MCP** listed in mcp_config.json for Jules/Node debug only. Not production DX.
- **Newer Workers AI catalog models** many 2026 models require Workers Paid or prepaid AI Gateway credits. Stay on the free-hosted instruct-fast (or a later free Cloudflare-hosted successor).
- **Soft-navigation Web Vitals as Search strategy** CrUX/PSI still TBD; measurement-only if ClientRouter is trialed.

## Hold

- **GitHub MCP, PostHog MCP, Sentry MCP as Adopt** explicitly out of bounds for this radar. Use gh, the PostHog/Sentry libraries already on main, and the dashboard UIs.
- **Cloudflare Pages and Workers Sites** deprecated path. AGENTS.md: Workers + Assets only.
- **GitHub Pages as a second public site**
- **Render / @astrojs/node as production or failover** Jules test env only (ADR 0001).
- **Paid DX and commercial design tools** paid IDE seats as a requirement, Figma paid, Adobe, Webflow, Framer paid, v0/paid codegen, Book-a-demo SaaS. The OSS personal-use constraint is the point.
- **SaaS that needs a paid plan to be useful** Vercel Pro, Netlify paid identity, Sentry Team+ as the default, PostHog beyond the free event cap without a hard billing limit, Workers Paid because we might need it.
- **Tailwind / daisyUI / CSS-framework rewrites** AGENTS.md never-list; vanilla CSS is Adopt.
- **React / Vue / Svelte islands** unless a real UI need appears. Live chat is a script in .astro.
- **Popper.js / Floating UI** superseded for this site by CSS anchor positioning (Trial).
- **Accessibility overlay widgets**
- **Workers AI paid-only models** (Kimi/GLM/DeepSeek-class that require Workers Paid)
- **Chat as homepage / ungrounded ask-me-anything**
- **Public email, CV PDF, invented hire paths** LinkedIn only.
- **Reopening or re-working closed issue #800**
- **Title inflation / undoing overlay 69ca717**

## Industry notes (2026-09-01 CEST)

- **Astro 7:** Rust compiler, Satteri Markdown, queued rendering, Vite 8 + Rolldown, agent-aware background dev server. Advanced routing and route caching are stable; Cloudflare CDN cache provider is still experimental / Workers-Cache-beta.
- **Cloudflare Workers:** Workers + Static Assets is the supported Astro path. Bindings via import { env } from cloudflare:workers (live chat API already does this). Free plan: 100k requests/day, 10 ms CPU, KV 100k reads / 1k writes/day, Workers AI 10k neurons/day. Sized for this site if chat stays rate-limited.
- **Wrangler 4.125+** is what @astrojs/cloudflare 14.2.5+ expects; live package.json already asks ^4.125.0.
- **CSS:** View Transitions (same- and cross-document) and Anchor Positioning reached cross-engine 2026. Neither is on live CSS yet.
- **MCP:** Official Astro Docs MCP is free and remote. Context7 MCP is free at anonymous/free-key. Render MCP is Jules-only. Do not expand the Adopt MCP set.
- **a11y / perf:** Craft bar remains WCAG 2.2 AA + CWV (LCP 2.5s, INP 200ms, CLS 0.1). Free gates to trial: axe-core and Lighthouse CI. Not Playwright-in-CI today.

## Sources

- Live origin/main via gh api (this sweep): package.json, astro.config.mjs, wrangler.jsonc, src/cloudflare-worker.ts, src/pages/api/chat.ts, Chat/MainHead/PostHog components, BaseLayout, src/content.config.ts, mcp_config.json, .github/workflows/ci.yml, ADR 0001
- [Astro 7.0](https://astro.build/blog/astro-7/) · [Upgrade to v7](https://docs.astro.build/en/guides/upgrade-to/v7/) · [View transitions](https://docs.astro.build/en/guides/view-transitions/) · [@astrojs/cloudflare](https://docs.astro.build/en/guides/integrations-guide/cloudflare/)
- [Cloudflare Workers + Astro](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) · [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) · [llama-3.1-8b-instruct-fast](https://developers.cloudflare.com/workers-ai/models/llama-3.1-8b-instruct-fast/)
- [Astro Docs MCP](https://mcp.docs.astro.build/) · [Context7 MCP](https://github.com/upstash/context7)
- [PostHog pricing](https://posthog.com/pricing) · [Sentry pricing](https://sentry.io/pricing/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## Out of scope

Implementing, opening a code PR, messaging other agents, or treating this page as the eng queue ([issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)).
