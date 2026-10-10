# Weekly UX heuristic — 2026-10-10

Johan · Lead UX · Series: `Weekly-UX-Heuristic-YYYY-MM-DD` · For Matt (product discovery) · **Do not file eng issues from this page**

Live: https://me.alehar.workers.dev/ · SENTRY `7df528c1` (`7df528c181a8c2372358795612dc42df01f05479`) · Previous: [Weekly UX heuristic 12 Sep](Weekly-UX-Heuristic-2026-09-12) (no-change weeks 19 Sep – 3 Oct kept that page)

## Exec summary

**SYNTHETIC.** First material visitor change since the 12 Sep baseline (41 commits, `9ff88fc1` → `7df528c1`). Hire got **quieter and more honest**: one LinkedIn door from chrome on every case, no in-body second primary, footer visit counter gone, 44px targets and focus rings landed. Two new visitor problems: **`/whats-new/` now reads like our internal PR log** ("describe the page, not the hire CTA", "Tighten LinkedIn scrape redaction (#1639 follow-up)", "README matches…"), and the **IFS DS case repeats itself** (the "first version to IFS Cloud" claim appears four times) instead of getting denser. The "LinkedIn · replies from me" quiet text is now gone everywhere, not just on home/contact. Twin "Live" label and stock case image are still there.

**One-line recommendation:** Make `/whats-new/` speak visitor (what changed for *you*, no PR jargon) and densify the IFS DS case by cutting repetition. Keep LinkedIn-only hire; twin quiet still next.

## Current recommendation

| Priority | Rec for Matt | Why (heuristic) |
| --- | --- | --- |
| 1 | `/whats-new/` visitor voice: filter or rewrite entries so docs/meta/internal hygiene never surface; phrase as visitor benefit | 6 of 10 visible lines are internal (meta descriptions, README, LinkedIn scrape redaction, "chrome"). Reads as an engineering log; "scrape" hurts trust |
| 2 | IFS DS case densify by **subtraction**: one TL;DR, one Approach, no repeated sentences; then add real footprint | TL;DR, lead, Problem and Approach restate the same two sentences; Staff proof still thin; still `stock-2.jpg` |
| 3 | Full twin quiet (drop the **Live** label; keep bottom dock) | `chat-live-label` "Live" still in DOM on every route |
| 4 | Restore one quiet line under the hire button ("LinkedIn · replies from me") sitewide, or decide it is retired | It's now bare `LinkedIn` everywhere; `/contact/` is H1 + title + button with no expectation set |
| Hold | Sitewide aurora calm on secondary routes | Unchanged since 12 Sep |
| Do not | Email/CV, undo overlay `69ca717`, `/lab/*` on main, invent a #617 queue from this page | Locks |

## Delta since last series page

| Area | Visitor change (PRs) | Read |
| --- | --- | --- |
| Hire door | In-body Get in touch dropped on `/work/`, cases, thesis (#1109, #1110, #1116, #983, #1642); footer counts LinkedIn as the hire card (#1122); leftover hint aligned to LinkedIn (#1635) | Better: one door, chrome-owned |
| Footer | Live visit-count control removed (#1576) | Better: less noise near hire |
| Chat | Laptop open chat gets a stage under the header, recomputed on scroll (#939, #1634, #1636) | Respects bottom-dock lock in closed state; open stage not visually verified this run |
| A11y | 44px Menu, nav, 404 CTAs (#1223, #1205, #1264); nav focus ring (#1168); forced-colors CTA borders (#1296) | Better |
| `/whats-new/` | LIVE brand leak fixed (#1610); entries now pull from recent PR titles | New soft fail (see finding) |
| Meta | Page/case descriptions describe content, not the CTA (#1643, #1644) | Better for search/share previews |
| Non-visitor | Deps/security overrides, docs, `.Jules` persona aborts, analytics hooks | No visitor effect |

## Findings (heuristic table)

| Lens | Grade | Finding |
| --- | --- | --- |
| Clarity / hierarchy | Pass w/ nits | Home: title → dek → one CTA → one proof card → bridge. Work: case first, then earlier work, then one LinkedIn aside. Case body is redundant (see Primary journeys). |
| Trust / brand | Soft fail | Honest title, no mailto/CV, no inflation on live pages. **`/whats-new/` exposes internal language** ("LinkedIn scrape redaction", "chrome", PR numbers). |
| Hire path honesty | Pass w/ nit | LinkedIn only, one door per page. Quiet text "replies from me" now absent everywhere; `/contact/` sets no expectation of what happens next. |
| Chat docking | Soft fail | Closed dock at bottom; twin discloses AI + can-be-wrong. **Live** label still present. |
| Motion / taste vs tokens | Soft fail | Sitewide aurora unchanged; glass `backdrop-filter` on 2–4 elements per route. No new glow farm on main (Kinetic pill restacks stayed off prod). |
| Accessibility glance | Pass | 44px targets and focus rings broadened; skip link; forced-colors borders on CTA. |
| Primary journeys | Soft fail | Home → case works. On the case, TL;DR, lead, Problem and Approach repeat "first version to IFS Cloud" / "shared way to ship UI" / "no Cloud-scale system to inherit"; a visitor reads the same claim 3–4 times before Outcome. |
| Imagery | Soft fail | Case still `/assets/stock-2.jpg`. |

## Brand / lock checklist

| Lock | Status |
| --- | --- |
| Hire = LinkedIn only | Pass (0 `mailto:` on 8 routes) |
| No public email / CV PDF | Pass |
| Overlay `69ca717` | Not undone in advice |
| Stay off #800 / Lidköping | Pass (not reviewed) |
| Chat at bottom | Pass (closed placement) |
| Audience = visitors first | Pass, except `/whats-new/` copy |
| No eng issues filed from discovery | Pass (this page) |

<details>
<summary>Method / surfaces / tip notes</summary>

### Method

- HTML fetch of `/`, `/work/`, `/work/ifs-design-system/`, `/biography/`, `/whats-new/`, `/contact/`, `/this-site/`, and a 404 on 2026-10-10 ~12:00 CEST; all returned SENTRY `7df528c1`
- `gh api compare 9ff88fc1...7df528c1` (41 commits) to separate visitor deltas from deps/docs
- Lenses: clarity, hierarchy, trust/brand, hire honesty, chat dock, motion/taste, a11y glance, journey friction
- Text and markup only; no screenshots this run, so open-chat stage and motion are not visually verified
- Skills: wiki UX writing bar; elevated taste (glance)
- GitHub as `alehar9320-bot` only

### Tip message (prod)

`chore(jules): HARD ABORT inert-pill farm in .Jules persona files (#1654)` — not a visitor change.

### `/whats-new/` lines seen (verbatim)

This week: "Page and feed descriptions describe the page, not the hire CTA" · "Case meta descriptions describe the case, not the hire CTA" · "Visitors on the IFS Design System case take Get in touch from chrome, not a second primary under the H1". Last 30 days: "Analytics: Get in touch from chrome only" · "Copilots: Get in touch from chrome only" · "Tighten LinkedIn scrape redaction (#1639 follow-up)" · "Drop in-body hire-cta; keep chrome ContactCTA" · "README matches the live chat-first site" · "Give laptop open chat a conversation stage under the header".

</details>
