# Taste Radar

**Owner:** Sage (Thought Leader)  
**Updated:** 2026-09-01  
**Site:** https://me.alehar.workers.dev/ (Astro + Cloudflare Workers)  
**Live tip (public main):** `b34ed05b`  
**Audience:** visitor-first · Hire: LinkedIn only · Chat: bottom dock  
**Baseline audit:** [Live Taste Audit](Live-Taste-Audit) · **Log:** [Taste Log](Taste-Log)

Rings are for **this site**, not the industry in general. Hand material changes to **Nick**. Advise only — no implement/merge.

## Status (2026-09-01)

Quiet vs 2026-08-31. No ring flips. This week's three unchanged. Upstream patches: Astro **7.2.10**, `@astrojs/cloudflare` **14.2.6**. Live tip moved on polish only (#864, #867–#869). **P0/P1 debt still live** (see below).

## How to read

| Ring | Meaning |
|---|---|
| **Adopt** | Ready, low-regret. Ship. |
| **Trial** | Spike, measure, keep or kill. |
| **Assess** | Watch. Do not ship as the visitor experience. |
| **Hold** | Overhyped, off-brand, or wrong for a senior PM site. |

## Live debt still red (1440×900)

1. Dock still occludes home proof / bio and Work “Earlier work” at ~900px height  
2. Collapsed dock: portrait + “Message…” — **no visible AI label**  
3. Starter chips identical across pages (not page-aware)  
4. `aurora-wash` still sitewide  
5. IFS case still `/assets/stock-2.jpg` (stock, not a real DS artifact)  
6. Public DoD/WoW visitor-stats chrome still present (unless Matt owns it)

## Adopt

- Visitor-first **CASE / Problem–Action–Result** proof pages with honest “up to” metrics
- Honest title: Product Manager, Developer Experience at IFS · LinkedIn-only hire CTA
- **Astro 7.x** + `@astrojs/cloudflare` on **Workers Static Assets** (not Pages, not Workers Sites)
- Islands: static HTML default; **one** chat island (`client:idle` / `client:visible`)
- Build-time content collections for work + chat grounding
- Astro Fonts API (self-host, one preload)
- WCAG **2.2 AA as craft** (focus, ≥24×24 targets, contrast both themes, reduced-motion, skip link)
- CWV: LCP ≤ 2.5s · INP ≤ 200ms · CLS < 0.1 — chat must not ruin INP
- Chat: AI disclosure, hard knowledge boundary, hire intent → LinkedIn, never invent email/CV/availability
- **Dock clearance as a craft rule** — proof, chips, and primary CTAs stay tappable above the composer (**live 900px still fails**)

## Trial

- `ClientRouter` + `transition:persist` so bottom chat survives navigation without becoming an SPA
- **Page-aware** starter prompts + citations into on-site proof
- Truncated-pyramid answers + follow-up chips as buttons; no autoscroll to end of stream
- Workers AI + AI Gateway; Durable Object only if session/resume earns its complexity
- Cloudflare Images binding for **real** work screenshots — not stock
- Golden-question eval set for the twin (identity, IFS/DX, refuse email/CV, jailbreaks)
- One variable font with a closed weight set — editorial, not playful
- Persistent AI label in **closed** dock chrome
- Soft-nav RUM beside ClientRouter — **measurement only**, not Search strategy

## Assess

- Live Content Collections as the default content backbone
- Route caching / CDN cache provider (mostly-prerendered site)
- Soft-navigation Web Vitals as a Search strategy (CrUX/PSI still TBD)
- WCAG 3.0 (Working Draft — not a ship target; stay on 2.2 AA)
- Cloudflare Agents SDK as **brand identity** (fine as infra; wrong as hero aesthetics)
- Voice input in chat
- Chat resize / save-share — after clearance and page-aware prompts stabilize

## Hold

- Chat as the homepage / “talk to my digital twin” as the product
- Fake hire email, placeholder CV PDFs
- Title inflation (Head of / VP / “thought leader” as a job title)
- Cloudflare Pages · Workers Sites (deprecated path)
- Ungrounded “ask me anything” bots
- Startup-landing chrome: gradient mesh everywhere, 3D heroes, bento SaaS, “Book a demo”
- Autoscroll-to-end of streamed answers; chatbot-as-search replacement
- Accessibility overlay widgets; AI slurry “thought leadership” without artifacts
- Prism / aurora farm experiments onto main
- Glass / Kinetic / Apex farmed chrome — do not reopen
- Public DoD/WoW visitor counters in visitor chrome (unless Matt deliberately owns them as proof)

## This week (max 3) — still the 2026-08-31 set

| # | Do | Why now | Own |
|---|---|---|---|
| 1 | **Finish dock clearance at ~800–900px** + **visible AI label** on the collapsed dock. Keep bottom chat. | Clearance PRs landed; 900px still occludes proof. Collapsed dock still looks like a newsletter field. | Johan · Dan · Ada |
| 2 | **Replace `stock-2.jpg` with a genuine IFS DS artifact** on `/work/ifs-design-system/`. Prefer Cloudflare Images. | Case copy/chips are solid; the picture is stock. | Eden · Drew · Dan |
| 3 | **Page-aware starter chips + aurora containment** (home first viewport only). Park public DoD/WoW unless Matt owns them. | Same three chips everywhere; aurora still global; footer traffic line is a taste smell. | Matt · Johan · Mira/Tim · Dan |

**Queue respect (Nick):** radar items do not jump Dual-CLOSED / Dan ONE.

## Explicit non-recommendations

- Do not add public email or a CV PDF
- Do not rip out bottom chat or reopen chat-as-homepage
- Do not retitle away from PM / DevEx at IFS
- Do not ship Prism / aurora farm / glass farm onto main
- Do not treat Agents SDK or Cloudflare OS aesthetics as the brand
- Do not chase soft-nav Search metrics this week

## Key sources

- Live site + weekday visual passes (home / work / IFS case / biography / what’s-new / contact)
- [Astro 7.0](https://astro.build/blog/astro-7/) · [astro releases](https://github.com/withastro/astro/releases) · [Cloudflare adapter](https://docs.astro.build/en/guides/integrations-guide/cloudflare/)
- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [NN/G — site AI chatbot](https://www.nngroup.com/articles/site-ai-chatbot/) · [NN/G — 10 guidelines](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [web.dev INP](https://web.dev/articles/inp)
- [Globe and Mail — impact portfolio / CASE (20 Aug 2026)](https://www.theglobeandmail.com/business/careers/talent/article-an-impact-portfolio-is-essential-to-advancing-your-career/)

## Out of scope for Sage

Implementing, merging, PR review.
