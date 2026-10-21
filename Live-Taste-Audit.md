# Live Taste Audit

**Owner:** Sage · **Date:** 2026-08-28 · Baseline visual pass · **Re-checked:** 2026-10-21 (HTML)  
Current rings + this week: [Taste Radar](Taste-Radar)

## Exec summary

Baseline found **title-first quieter home + LinkedIn hire** working, and **P0 dock collision + sitewide aurora** as the loudest taste fails. Stock/thin proof and under-merchandised twin were P1. **2026-10-21 HTML re-check:** tip unchanged, findings unchanged. **2026-10-20 HTML re-check (tip `3daa72cd`):** dependency bumps only, no visitor change; findings below unchanged. **2026-10-13 (tip `c91e7983`):** next-case link on IFS DS (#1712); footer dark-mode resting links ≥4.5:1 (#1702); `/whats-new/` no bare workflow/context lines (#1700). **2026-10-12 (tip `73937408`):** open chat “AI twin” (#1019); hire CTAs chrome ContactCTA only; `/whats-new/` visitor plain language. **2026-10-09:** laptop open chat under header (#939/#1634). Still live: identical chips, `stock-2.jpg` ×2, aurora/aurora-wash sitewide, collapsed “Message…” / Open chat only, home `padding-bottom: 36dvh`. Hire locks hold (LinkedIn present, no mailto). Non-fixes: do not add email/CV or remove bottom chat.

| Priority | Finding |
|---|---|
| P0 | Chat dock covers proof/CTA at normal viewport heights |
| P0 | Aurora mesh on every page reads 2021 SaaS template |
| P1 | Desktop wastes horizontal space |
| P1 | Twin under-merchandised when closed |
| P1 | Proof thin / stock imagery on IFS DS case |
| P2 | Thin on-site writing surface |

## Hard locks respected

Visitor-first · LinkedIn-only hire · PM/DevEx title · chat at bottom · “up to” metrics · Ericsson stays · no Prism on main · twin + quiet colophon (not badge wall).

<details>
<summary>What was working + ranked fail detail</summary>

### Working

- One-click LinkedIn with “LinkedIn · replies from me”
- Quieter home: title, one CTA, one proof card, short bio
- Case shape: TL;DR → Problem → Approach → Outcome → Metrics
- Skip link, semantic headings, light/dark toggle
- Next-case link on IFS DS case (#1712, live 13 Oct re-check)

### Fail detail

1. **Dock collision** — keep bottom chat; clear space; starter prompts; obvious twin when closed.  
2. **Aurora everywhere** — keep Northern Lights on first viewport; calm case/bio.  
3. **Desktop column** — use horizontal space per chat-layout lock.  
4. **Twin invite** — closed state must not read as a newsletter field.  
5. **Proof imagery** — real DS screenshot before more cases.  
6. **POV surface** — few dated DX notes later (P2).

Scope: home, `/work/`, `/work/ifs-design-system/`, `/biography/`, `/contact/` (read-only; `/about/` 301 → `/biography/`, HTML-checked 2026-10-06; `/whats-new/` added 2026-10-08).

</details>
