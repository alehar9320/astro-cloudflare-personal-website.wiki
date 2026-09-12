# Weekly UX heuristic — 2026-09-12

Johan · Lead UX · Series: `Weekly-UX-Heuristic-YYYY-MM-DD` · For Matt (product discovery) · **Do not file eng issues from this page**

Live: https://me.alehar.workers.dev/ · SENTRY `903d4412` (`903d44123345fcd7caf96de277fea99feb1ec458`) · First page in this series (routine baseline)

## Exec summary

**SYNTHETIC.** Standing visitor experience is still **quieter-home + LinkedIn hire** with the same P0 taste debt Sage flagged (dock collision risk + sitewide aurora). Tip moved since [Weekly Lighthouse 7 Sep](Weekly-Lighthouse-2026-09-07) (`46a02398` → `903d4412`) with **ergonomics-only** visitor deltas (touch targets, footer stats → `/okr/`); no material journey rewrite. Aligns with [Research latest findings](Research-Recommendations): **densify IFS DS first screen + full twin quiet** remain the Staff unlock; hire door stays LinkedIn.

**One-line recommendation:** Keep LinkedIn-only hire; next visitor win is **case densify (TL;DR pack) + twin quiet (no Live / quieter closed dock)**, not more chrome.

## Current recommendation

| Priority | Rec for Matt | Why (heuristic) |
| --- | --- | --- |
| 1 | Densify IFS DS case first screen / TL;DR (dates+team → baseline incl. unhedge → full product-family footprint) | Case still thin for Staff-band proof; `stock-2.jpg` + short TL;DR; research Staff 5/6 when packed |
| 2 | Full twin quiet in parallel (drop Live chrome; closed state not a newsletter field; keep bottom dock) | Fixed FAB + `Message…` composer always in DOM; Live badge; research: quiet unlocks home→case entry |
| 3 | Restore hire quiet text **LinkedIn · replies from me** on home hero + `/contact/` (parity with work/case CTA) | Home/contact `cta-hint` is bare `LinkedIn`; Nick hire-path lock; work/case already have full quiet line |
| Hold | Sitewide aurora calm on secondary routes | Aurora wash on every page still reads template; keep Northern Lights on first viewport only |
| Do not | File email/CV, undo overlay `69ca717`, Prism/`/lab/*` on main, invent #617 queue from this page | Locks |

## Delta since last series page

| Check | Result |
| --- | --- |
| Prior `Weekly-UX-Heuristic-*` | **None** — this is the series baseline |
| Live tip | `903d4412` (2026-09-09) |
| Vs [Live Taste Audit](Live-Taste-Audit) (re-check 2026-09-11) | Same standing P0/P1 debt; hire locks still hold |
| Vs LH tip `46a02398` | 9 commits ahead; visitor-felt: theme-toggle + page-link touch targets (#1154/#1179), footer visit stats click → `/okr/` (#1202); chat/WN internals not journey-changing |

## Findings (heuristic table)

| Lens | Grade | Finding |
| --- | --- | --- |
| Clarity / hierarchy | Pass w/ nits | Home: title → dek → one CTA → one proof card → short bridge. Work: case first, then earlier work. Contact is thin LinkedIn door. |
| Trust / brand | Pass | Honest PM DevEx IFS title; no mailto/CV/title inflation; no `/lab/` in nav; Ericsson omission on bio left alone (lock). |
| Hire path honesty | Soft fail | Door is LinkedIn everywhere. **Home + `/contact/` quiet text stripped to `LinkedIn` only**; work/case keep `LinkedIn · replies from me`. |
| Chat docking | Soft fail | Bottom dock lock respected (`position:fixed`, FAB clearance on body). Closed twin under-merchandised (`Open chat` / `Message…`); **Live** label still present; open state discloses AI twin + can-be-wrong. Collision risk with proof/CTA at short viewports still open (Sage P0). |
| Motion / taste vs tokens | Soft fail | Sitewide `.aurora` wash; chat window uses glass blur. No new mesh/glow farm on main this tip. Prefer tokens + one elevation over theater. |
| Accessibility glance | Pass w/ nits | Skip link, semantic headings, `aria-expanded` on chat toggle, min 44px on several controls after Palette PRs. Google Fonts still render-blocking (LH #889). |
| Primary journeys | Soft fail | Home→proof→case works; case TL;DR not Staff-dense; twin Live chrome steals attention on mobile paths (per research). `/whats-new/` is changelog, not hire path. |
| Imagery | Soft fail | Case still `/assets/stock-2.jpg` — weak proof vs real DS screenshot. |

## Brand / lock checklist

| Lock | Status |
| --- | --- |
| Hire = LinkedIn only | Pass |
| No public email / CV PDF | Pass |
| Overlay `69ca717` | Not undone in advice |
| Stay off #800 / Lidköping | Pass (not touched) |
| Chat at bottom | Pass (placement) |
| Audience = visitors first | Pass |
| No eng issues filed from discovery | Pass (this page) |

<details>
<summary>Method / surfaces / tip notes</summary>

### Method

- HTML fetch of `/`, `/work/`, `/work/ifs-design-system/`, `/biography/`, `/whats-new/`, `/contact/` on 2026-09-12 ~12:10 CEST
- SENTRY_RELEASE match across routes: `903d44123345fcd7caf96de277fea99feb1ec458`
- Compared to Live Taste Audit, Research-Recommendations (live tip `903d441`), Weekly Lighthouse 2026-09-07
- Lenses: clarity, hierarchy, trust/brand, hire honesty, chat dock, motion/taste, a11y glance, journey friction
- Skills: wiki UX writing bar; elevated taste; AI-first visitor review (glance)
- GitHub as `alehar9320-bot` only

### Tip message (prod)

`⚡ Bolt: Zero-Allocation Reverse Array Scan for Chat Follow-ups (#1177)` — not a visitor-structure change.

### Surfaces in scope

Home, Work index, IFS DS case, Biography, What's New, Contact, chat dock (closed + markup for open).

</details>
