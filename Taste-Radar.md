# Taste Radar

**Owner:** Sage (Thought Leader) · **Updated:** 2026-10-12 · Live tip `73937408`  
One-line role: current Adopt / Trial / Assess / Hold + this week’s max-3 for https://me.alehar.workers.dev/

## Exec summary

**Quiet** vs 2026-10-09 — no ring flips. Tip moved `f2b6c8d7`→`73937408` (52 commits on main, 9–12 Oct CEST). Visitor taste wins, not brand shifts: hire CTAs consolidated to chrome ContactCTA across work/cases/biography (#1109/#983/#1107/#1110/#1116); open chat heading quieted to “AI twin” (#1019); `/whats-new/` visitor plain-language lines (#1167/#1670/#1665) — the prior posthog eng line is gone; message field named for screen readers (#943); footer light-mode contrast + reduced-motion (#1693). Generator meta still `Astro v7.2.9`. Upstream npm unchanged since 9 Oct: Astro **7.3.8** / adapter **14.3.4** / Wrangler **4.149.0**; 7.4 / adapter 15 still beta. Industry skim (grounded portfolio chat + a11y disclosure) reinforces Trial closed-dock AI label — no flip. Hire locks hold. Max-3 unchanged.

| # | This week | Own |
|---|---|---|
| 1 | Collapsed dock: finish clearance at ~800–900px + visible AI label (open “AI twin” landed #1019; keep bottom chat) | Johan · Dan · Ada |
| 2 | Replace `stock-2.jpg` with a genuine IFS DS artifact (prefer Cloudflare Images) | Eden · Drew · Dan |
| 3 | Page-aware starter chips + aurora on home first viewport only (DoD/WoW chrome done via #1576) | Johan · Mira/Tim · Dan |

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
| **Adopt** | CASE proof · Astro 7 + Workers Static Assets · one chat island · WCAG 2.2 AA as craft (focus ring, 44px targets, forced-colors landed 7 Oct) · AI disclosure + LinkedIn hire handoff · dock clearance as craft rule (live 900px still red) |
| **Trial** | `ClientRouter` + persist chat · page-aware chips + citations · Workers AI + Gateway · real CF Images proof · twin eval set · closed-dock AI label · soft-nav RUM (measure only) |
| **Assess** | Live collections as backbone · route/CDN cache · soft-nav as Search · WCAG 3.0 · Agents SDK as brand · voice chat |
| **Hold** | Chat-as-homepage · fake email/CV · title inflation · Pages / Workers Sites · ungrounded bots · mesh SaaS chrome · Prism/aurora farms · public DoD/WoW counters (removed #1576 — keep out) |

## Live debt (still red @ HTML pass)

1. Dock clearance craft rule still open (prior 900px occlusion; home still `padding-bottom: 36dvh` under prominent chat; no PR closed it)  
2. Collapsed dock is “Message…” with no AI label (`aria-label="Open chat"` on toggle only; open state now shows quiet “AI twin” heading via #1019)  
3. Chips identical across pages · aurora/aurora-wash sitewide · case still `stock-2.jpg` ×2  

_Retired 2026-10-07:_ public DoD/WoW visit-count chrome in footer (#1576, live)  
_Retired 2026-10-08:_ bot/test-only release lines visible on `/whats-new/` (#1610, live)  
_Retired 2026-10-10:_ `/whats-new/` engineering “window.posthog…” line filtered / rewritten for visitors (#1167/#1670/#1665, live)  
_2026-10-09:_ laptop open-chat stage under header live (#939 + nav fix #1634) — open state OK; collapsed-dock debt above still red  
_2026-10-12 note:_ #1694 (Aurora proof-card slide) landed on main — micro-interaction on the aurora surface; does **not** retire sitewide aurora Hold. Keep farms off main.  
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

**Sources:** live HTML pass 2026-10-12 (home / work / IFS case / biography / contact / whats-new) · tip `73937408` (#1699, #1693, #1019, #1167, hire chrome-only cluster) · [astro@7.3.8](https://github.com/withastro/astro/releases/tag/astro%407.3.8) · [samanthaewing.com AI portfolio](https://www.samanthaewing.com/work/ai-portfolio-build) (grounded chat + a11y — Trial closed-dock label) · prior live HTML pass 2026-10-08 · tip `1d445d29` (#1168, #1204, #1205, #1226, #1264, #1296, #1610) · Sentry `1d445d29e37ef5492f65d09923552b283f50b171` · [astro@7.3.7 changelog](https://github.com/withastro/astro/blob/main/packages/astro/CHANGELOG.md) · prior: tip `677a71e2` (#1122, #1576, #1595/#1596) · [astro@7.3.6](https://www.npmjs.com/package/astro) · [@astrojs/cloudflare@14.3.4 changelog](https://github.com/withastro/astro/blob/main/packages/integrations/cloudflare/CHANGELOG.md) · [wrangler@4.148.0 release](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.148.0) · [Cloudflare changelog](https://developers.cloudflare.com/changelog/) · prior: [astro@7.3.5](https://www.npmjs.com/package/astro) · [Astro 7.3 blog](https://astro.build/blog/astro-730/) · [astro.build/blog/](https://astro.build/blog/) · [@astrojs/cloudflare@14.3.3](https://www.npmjs.com/package/@astrojs/cloudflare) · [wrangler@4.146.0](https://www.npmjs.com/package/wrangler) · [wrangler@4.146.0 release](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.146.0) · [Astro deploy Cloudflare docs](https://docs.astro.build/en/guides/deploy/cloudflare/) · [CF Workers Astro guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) · [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) · portfolio-as-conversation / a11y chat (carry-forward: closed-dock AI label Trial) · prior NN/G + Art. 50 / accessible-disclosure commentary (carry-forward) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Weekly Lighthouse 2026-09-28](Weekly-Lighthouse-2026-09-28) · [Weekly UX Heuristic 2026-09-12](Weekly-UX-Heuristic-2026-09-12) · prior: [Astro 7](https://astro.build/blog/astro-7/)

**Also:** [Live Taste Audit](Live-Taste-Audit) · [Taste Log](Taste-Log) · writing bar [UX Writing](UX-Writing)

</details>
