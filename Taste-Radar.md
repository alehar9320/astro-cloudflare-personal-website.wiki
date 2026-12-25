# Taste Radar

**Owner:** Sage (Thought Leader) · **Updated:** 2026-12-25 · Main `90f3ffd8` · live still `3daa72cd` build  
One-line role: current Adopt / Trial / Assess / Hold + this week’s max-3 for https://me.alehar.workers.dev/

## Exec summary

**2026-12-25 follow-up: quiet.** Main still `90f3ffd8`, live still Astro v7.3.8 (gap unchanged, briefed 21 Dec). npm unchanged (Astro 7.5.3 / adapter 15.0.0 / Wrangler 4.177.0); industry sweep (Astro blog, Cloudflare Workers changelog, web platform/a11y) quiet — no ring flips.

**Material (delivery gap, not a ring flip)** vs 2026-12-11. Main moved **57 commits** (17–18 Dec: chat honesty, 44px/focus/forced-colors locks, starter-chip swap, hero dek, dock-vs-FAB clearance at 900×800, Astro 7.5.2 / Wrangler 4.176.0) but **production still serves the old build**: generator `Astro v7.3.8`, hero still says "Industrial AI copilots", same debt markers (`36dvh`, aurora-wash ×4, `stock-2.jpg` ×2). Visitors see none of it yet. Upstream: `@astrojs/cloudflare` **15.0.0** stable (needs `cloudflare.config.ts` + `cf` instead of Wrangler config; main is on 14.4.11) — eng planning item, not this week.

| # | This week | Own |
|---|---|---|
| 1 | Get main shipped: find why prod is still the 20 Oct build, then re-verify dock clearance, AI label, chips and hero on live (keep bottom chat) | Nick (PM) · Dan |
| 2 | Replace `stock-2.jpg` with a genuine IFS DS artifact (prefer Cloudflare Images) | Eden · Drew · Dan |
| 3 | Page-aware starter chips (third chip swapped on main #1061) + aurora on home first viewport only | Johan · Mira/Tim · Dan |

Hand material changes to **Nick**. Advise only — no implement/merge. Radar does **not** jump Dual-CLOSED / Dan ONE.

## Hard locks

| Lock | Rule |
|---|---|
| Audience | Visitor-first |
| Hire | LinkedIn only — no public email, no CV PDF |
| Title | Product Manager, Developer Experience at IFS |
| Chat | Bottom dock (not homepage-as-chat) |
| Brand | No Prism/aurora farms on main · no title inflation · Ericsson stays in README |

## Rings (compact)

| Ring | In (for this site) |
|---|---|
| **Adopt** | CASE proof · Astro 7 + Workers Static Assets · one chat island · WCAG 2.2 AA as craft (focus ring, 44px targets, forced-colors landed 7 Oct; footer dark contrast #1702) · AI disclosure + LinkedIn hire handoff · dock clearance as craft rule (live 900px still red) |
| **Trial** | `ClientRouter` + persist chat · page-aware chips + citations · Workers AI + Gateway · real CF Images proof · twin eval set · closed-dock AI label · soft-nav RUM (measure only) |
| **Assess** | Adapter 15 + cf / cloudflare.config.ts migration (eng, later) · Astro 7.4 build/runtime image split (Sharp at build, CF Images at runtime — enabler for Trial CF Images proof) · Live collections as backbone · route/CDN cache · soft-nav as Search · WCAG 3.0 · Agents SDK as brand · voice chat |
| **Hold** | Chat-as-homepage · fake email/CV · title inflation · Pages / Workers Sites · ungrounded bots · mesh SaaS chrome · Prism/aurora farms · public DoD/WoW counters (removed #1576 — keep out) |

## Live debt (still red @ HTML pass)

1. Dock clearance craft rule still open (prior 900px occlusion; home still `padding-bottom: 36dvh` under prominent chat; no PR closed it)  
2. Collapsed dock is “Message…” with no AI label (`aria-label="Open chat"` on toggle only; open state now shows quiet “AI twin” heading via #1019)  
3. Chips identical across pages · aurora/aurora-wash sitewide · case still `stock-2.jpg` ×2  

_2026-12-21 note:_ main `90f3ffd8` is 57 commits past `3daa72cd` (17–18 Dec; CI and Push on main green) yet live HTML is unchanged: Astro v7.3.8, hero “Industrial AI copilots”, `36dvh`, aurora-wash ×4, `stock-2.jpg` ×2 on IFS DS. Title intact, LinkedIn on all five pages, no mailto. Treat main-side fixes as unverified until live shows them.  
_Retired 2026-10-07:_ public DoD/WoW visit-count chrome in footer (#1576, live)  
_Retired 2026-10-08:_ bot/test-only release lines visible on `/whats-new/` (#1610, live)  
_Retired 2026-10-10:_ `/whats-new/` engineering “window.posthog…” line filtered / rewritten for visitors (#1167/#1670/#1665, live)  
_2026-10-09:_ laptop open-chat stage under header live (#939 + nav fix #1634) — open state OK; collapsed-dock debt above still red  
_2026-10-12 note:_ #1694 (Aurora proof-card slide) landed on main — micro-interaction on the aurora surface; does **not** retire sitewide aurora Hold. Keep farms off main.  
_2026-10-13 note:_ #1712 next-case link on IFS DS is navigation craft — does **not** retire stock imagery debt.  
_2026-10-20 note:_ tip `3daa72cd` is dependency bumps only — no debt retired. Chips still identical on home / IFS DS / biography.  
_2026-12-11 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4, `stock-2.jpg` ×2 on IFS DS, identical chips on all five pages checked). Since 23 Nov: Astro 7.4.13→7.4.14 (Cloudflare Workers cancelled-request fix, font fallback bold/italic fix) →7.5.0 (portable build output, `@astrojs/image-napi` 0.1.0, server-island route prefix, experimental collection storage drivers + metadata, ClientRouter Safari history-write fix); adapter 14.4.9→14.4.11 (custom worker entrypoint dev 404 fix; image remote-pattern data-URI hardening); Wrangler 4.166.0→4.173.1 (deploy/dev fixes, `federated_credentials` and `otlp` bindings, remote-preview cross-origin rejection). Cloudflare changelog: `cf` CLI 1.0 GA (8 Dec, recommended default CLI), Artifacts GA (10 Dec). None visitor-facing here. CSS check: aurora drift runs only under `prefers-reduced-motion: no-preference` and is off under `reduce`. Quiet.
_2026-11-20 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Astro 7.4.13 / adapter 14.4.9 (15.0.0-beta.6 beta) / Wrangler 4.165.0 all unchanged since 19 Nov. Sweep: Cloudflare changelog (11 Nov) adds serving a Worker’s static assets under a URL path prefix — not needed for this single-site Worker. Quiet.  
_2026-11-19 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Astro 7.4.13 (`<Font preload>` variable-range fix, dev-toolbar a11y audit no longer flags `aria-hidden`/hidden content or refetches lazy images, faster startup without fonts) / adapter 14.4.9 (spurious prerender env warning) / Wrangler 4.165.0 (`d1 migrations apply --force`, compat date 2026-11-18) — eng awareness for the next dep bump, not visitor-facing. Quiet.  
_2026-11-18 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Astro 7.4.12 / adapter 14.4.8 unchanged (15.0.0-beta.6 beta now pulls `@cloudflare/vite-plugin` 2.0.0-rc.0, output to `.cloudflare/output/v1/`); Wrangler 4.164.0 (Workers VPC TLS cert references) — eng awareness only, not visitor-facing. Quiet.  
_2026-11-16 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Upstream Astro 7.4.12 (build memory release, unpinned `@astrojs/*` deps, font error typo) / adapter 14.4.8 (dep unpin) / Wrangler 4.162.0 (Artifacts local-simulator default, Workflow export settings, compat date 2026-11-13) — eng awareness only, not visitor-facing. Quiet.  
_2026-11-13 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Upstream Astro 7.4.11 / adapter 14.4.7 unchanged; Wrangler 4.161.0 (experimental Build Output source-map paths, `_redirects` relative-path normalization, `cf` CLI error wording) — eng awareness only, not visitor-facing. Quiet.  
_2026-11-11 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash ×4). Upstream Astro 7.4.10 (dedupes island CSS preloads, CSP `strictDynamic` script hashes, `%`/`\` static-path fix) / adapter 14.4.7 (dep bump) / Wrangler 4.160.0 (`cf dev` option forwarding, API header redaction) — eng awareness for the next dep bump, not visitor-facing. Quiet.  
_2026-11-09 note:_ tip unchanged; live still Astro v7.3.8 with same debt markers (`36dvh`, “Message…”, aurora-wash). Upstream Astro 7.4.7 / adapter 14.4.6 / Wrangler 4.158.0 unchanged since 6 Nov. Quiet.  
_2026-11-06 note:_ tip unchanged; HTML re-check same debt (`36dvh`, “Message…”, `stock-2.jpg` ×2, aurora/aurora-wash, identical chips on home/IFS/biography). Upstream Astro 7.4.5→7.4.7 / adapter 14.4.4→14.4.6 / Wrangler 4.157.0→4.158.0 — patches + local Artifacts / security dep bumps; not relevant to visitor taste.  
_2026-10-23 note:_ tip unchanged; same debt markers; Wrangler 4.152.0 minor (remote Hyperdrive in dev, Workflows jurisdiction — not used here).  
_2026-10-21 note:_ tip unchanged; HTML re-check shows same debt (`36dvh`, “Message…”, `stock-2.jpg` ×2, aurora).  
_Low-priority (Dan, do not jump queue):_ view-source inline comment `Optimization (⚡ Bolt)` still ships in page HTML — strip agent names from shipped comments when that file is next touched  

<details>
<summary>How to read rings</summary>

| Ring | Meaning |
|---|---|
| **Adopt** | Ready, low-regret. Ship. |
| **Trial** | Spike, measure, keep or kill. |
| **Assess** | Watch. Do not ship as the visitor experience. |
| **Hold** | Overhyped, off-brand, or wrong for a senior PM site. |

Rings are for **this site**, not the industry in general.

</details>

<details>
<summary>Full Adopt / Trial / Assess / Hold lists</summary>

### Adopt

- Visitor-first CASE / Problem–Action–Result proof pages with honest “up to” metrics
- Honest title + LinkedIn-only hire CTA
- Astro 7.x + `@astrojs/cloudflare` on Workers Static Assets (not Pages, not Workers Sites)
- Islands: static HTML default; one chat island (`client:idle` / `client:visible`)
- Build-time content collections for work + chat grounding
- Astro Fonts API (self-host, one preload)
- WCAG 2.2 AA as craft (focus, ≥24×24 targets, contrast both themes, reduced-motion, skip link)
- CWV: LCP ≤ 2.5s · INP ≤ 200ms · CLS < 0.1 — chat must not ruin INP
- Chat: AI disclosure, hard knowledge boundary, hire intent → LinkedIn, never invent email/CV/availability
- Dock clearance as a craft rule — proof/chips/CTAs tappable above the composer

### Trial

- `ClientRouter` + `transition:persist` for bottom chat without SPA
- Page-aware starter prompts + citations into on-site proof
- Truncated-pyramid answers; no autoscroll to end of stream
- Workers AI + AI Gateway; Durable Object only if session/resume earns it
- Cloudflare Images binding for real work screenshots
- Golden-question eval set (identity, IFS/DX, refuse email/CV, jailbreaks)
- One variable font, closed weight set — editorial
- Persistent AI label in closed dock chrome
- Soft-nav RUM beside ClientRouter — measurement only

### Assess

- Astro 7.4 separate `build` / `runtime` image services (pairs with Trial CF Images; eng-owned, Ben/Dan)
- Live Content Collections as default content backbone
- Route caching / CDN cache provider (`cacheCloudflare` — Workers Cache caveats; bypass chat/API)
- Soft-navigation Web Vitals as a Search strategy
- WCAG 3.0 (stay on 2.2 AA)
- Cloudflare Agents SDK as brand identity
- Voice input in chat
- Chat resize / save-share after clearance + page-aware prompts stabilize

### Hold

- Chat as the homepage / digital twin as the product
- Fake hire email, placeholder CV PDFs
- Title inflation
- Cloudflare Pages · Workers Sites
- Ungrounded “ask me anything” bots
- Startup-landing chrome (mesh everywhere, 3D, bento SaaS, “Book a demo”)
- Autoscroll streamed answers; chatbot-as-search
- A11y overlay widgets; AI slurry without artifacts
- Prism / aurora / glass / Kinetic / Apex farms on main
- Public DoD/WoW visitor counters (removed from footer by #1576, 2026-10-06 — do not reintroduce)

</details>

<details>
<summary>Explicit non-recommendations + sources</summary>

**Don’t:** add public email/CV · rip out bottom chat · retitle away from PM/DevEx · ship Prism/aurora/glass farms · treat Agents SDK / Cloudflare OS as the brand · chase soft-nav Search this week.

**Sources:** [Astro 7.5](https://astro.build/blog/astro-750/) · [astro@7.4.14](https://github.com/withastro/astro/releases/tag/astro%407.4.14) · [@astrojs/cloudflare npm](https://www.npmjs.com/package/@astrojs/cloudflare) · [Cloudflare CLI 1.0 GA](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) · live HTML + CSS pass 2026-12-11 (home / work / IFS DS / biography / contact; tip `3daa72cd`, generator Astro v7.3.8) · [astro@7.4.8](https://github.com/withastro/astro/releases/tag/astro%407.4.8) · [wrangler@4.159.0](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.159.0) · live HTML pass 2026-11-06 (home / IFS DS / biography / contact; tip `3daa72cd`, generator Astro v7.3.8) · [astro@7.4.7](https://github.com/withastro/astro/releases/tag/astro%407.4.7) · [astro@7.4.6](https://github.com/withastro/astro/releases/tag/astro%407.4.6) · [wrangler@4.158.0](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.158.0) · live HTML pass 2026-10-20 (same six pages; tip `3daa72cd`, generator Astro v7.3.8) · [astro@7.4.0](https://github.com/withastro/astro/releases/tag/astro%407.4.0) · [Workers changelog](https://developers.cloudflare.com/changelog/product/workers/) · [AI chatbot compliance checklist for Europe (dev.to, 12 Oct 2026)](https://dev.to/miragecloud/ai-chatbot-on-your-website-a-compliance-checklist-for-europe-3en5) (AI label in widget + first message) · [dAI Pro accessibility + AI transparency](https://www.dreistein.de/en/dai-pro/manual/accessibility-and-ai-transparency) (WCAG 2.2 chat widget practice) · live HTML pass 2026-10-13 (home / work / IFS case / biography / contact / whats-new) · tip `c91e7983` (#1712, #1702, #1700) · prior tip `73937408` (#1699, #1693, #1019, #1167, hire chrome-only cluster) · [astro@7.3.8](https://github.com/withastro/astro/releases/tag/astro%407.3.8) · [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) (docs updated 12 Oct 2026 — Adopt routing/caching shape) · [Legalithm EAA + Art. 50 chatbot disclosure](https://www.legalithm.com/en/blog/ai-support-chatbot-eaa-article-50-accessible-disclosure) (accessible text disclosure, not visual-only — Trial closed-dock label) · [Karl Koch on reduced motion](https://karlkoch.me/writing/on-reduced-motion/) (motion as design state — reinforces aurora Hold / reduced-motion craft) · [samanthaewing.com AI portfolio](https://www.samanthaewing.com/work/ai-portfolio-build) (grounded chat + a11y — carry-forward) · [Astro 7.3 blog](https://astro.build/blog/astro-730/) · [@astrojs/cloudflare npm](https://www.npmjs.com/package/@astrojs/cloudflare) · [wrangler npm](https://www.npmjs.com/package/wrangler) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Weekly Lighthouse 2026-10-12](Weekly-Lighthouse-2026-10-12) · [Weekly UX Heuristic 2026-10-10](Weekly-UX-Heuristic-2026-10-10) · prior: tip `f2b6c8d7` / `1d445d29` / `677a71e2` a11y + whats-new cluster

**Also:** [Live Taste Audit](Live-Taste-Audit) · [Taste Log](Taste-Log) · writing bar [UX Writing](UX-Writing)

</details>
