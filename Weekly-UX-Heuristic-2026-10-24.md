# Weekly UX heuristic — 2026-10-24

Johan · Lead UX · Series: `Weekly-UX-Heuristic-YYYY-MM-DD` · For Matt (product discovery) · **Do not file eng issues from this page**

Live: https://me.alehar.workers.dev/ · SENTRY `3daa72cd` (`3daa72cd595e7b99642a03fc61f6ac311feed143`) · Previous: [Weekly UX heuristic 10 Oct](Weekly-UX-Heuristic-2026-10-10) (17 Oct run did not publish) · Rechecked 31 Oct, 7 Nov, 14 Nov, 21 Nov: prod unchanged

## Exec summary

**SYNTHETIC.** Material visitor change since 10 Oct (39 commits, `7df528c1` → `3daa72cd`; visitor work all landed 10–12 Oct, nothing visitor-facing since). Last week's #1 rec is **mostly fixed**: `/whats-new/` no longer leaks PR jargon or "scrape" language. But it now reads as **a changelog about itself** ("What's New now describes each update in plain language" under a "What's New" group) and has only 3 lines, so a hiring visitor still learns nothing about Alexander. Cases got real wayfinding (copilots → IFS DS → next case). The **case bodies are still the biggest weakness**: IFS DS says "first version to IFS Cloud" four times, and the copilots case is the same sentence written five ways with no actual approach or outcome. Two tasteful, reduced-motion-guarded micro-interactions shipped (card image zoom, proof arrow slide); twin "Live" label and `stock-2.jpg` remain.

**One-line recommendation:** Densify the two case bodies by subtraction (one claim once, then real approach and footprint), and let `/whats-new/` show visitor-relevant work, not site-meta. Keep LinkedIn-only hire (bare `LinkedIn` hint, #761); twin quiet still next.

## Current recommendation

| Priority | Rec for Matt | Why (heuristic) |
| --- | --- | --- |
| 1 | IFS DS + copilots cases: cut repeated sentences, then add one real Approach paragraph and one footprint line each | IFS DS TL;DR, lead, Problem and Approach repeat the same claim; copilots Problem/Approach/Outcome restate the dek with zero substance. This is the proof a hiring visitor came for |
| 2 | `/whats-new/`: drop or fold self-referential lines (page talking about itself); rename the in-page "What's New" group; consider an honest empty state over thin meta | 1 of 3 lines is about the What's New page, 1 about This site linking to it. Voice fixed, content still inward |
| 3 | Full twin quiet (drop the **Live** label; keep bottom dock) | `chat-live-label` still on all 8 routes checked |
| Settled | Hire hint stays bare `LinkedIn` (do not restore "LinkedIn · replies from me") | Locked in [#761](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/761) copy locks: pill + quiet `LinkedIn`. Retired on record 14 Nov |
| Hold | Sitewide aurora calm; replace `stock-2.jpg` on IFS DS case | Unchanged |
| Do not | Email/CV, undo overlay `69ca717`, add more micro-interactions before case substance, invent a #617 queue from this page | Locks + taste |

## Delta since last series page

| Area | Visitor change (PRs) | Read |
| --- | --- | --- |
| `/whats-new/` | Dev-only and dev-shaped lines hidden, outcome phrasing, empty-fetch and 30-day fallback (#1665, #1666, #1167, #1670, #1699, #1700) | Better: no jargon. New nit: self-referential |
| Case wayfinding | Copilots → IFS DS continue link (#1020); IFS DS next case link (#1712); biography links M.Sc. and copilots to cases (#1030, #1028) | Better: no dead ends |
| Hire door | Biography in-body LinkedIn dropped, chrome CTA only (#1107); nav LinkedIn href fix (#1119) | Better: one door holds |
| Chat | Open welcome h2 quieted to "AI twin" (#1019); message field named for screen readers (#943) | Better |
| Copilots case | Outcome no longer repeats Problem (#1680) | Marginal: still no substance |
| Motion | Card image zoom 1.04 on hover/focus (#1676, flag on); proof arrow 3px slide (#1694, flag on); theme toggle press scale removed (#1033) | Pass: small, token easing, reduced-motion guarded |
| A11y | Menu panel named (#978); footer link contrast ≥4.5:1 light + dark (#1693, #1702); TL;DR + manifesto forced-colors borders (#1679, #1691) | Better |
| Non-visitor | Deps, ADR, `.Jules` logs, telemetry tests, perf micro-opts, manifesto kept dark (#1692) | No visitor effect |

## Findings (heuristic table)

| Lens | Grade | Finding |
| --- | --- | --- |
| Clarity / hierarchy | Pass w/ nits | Home: title → dek → one CTA → one proof card → bridge, unchanged and clean. `/work/` puts IFS DS first, then earlier work. |
| Trust / brand | Pass w/ nit | Jargon leak on `/whats-new/` is gone. Remaining: the page mostly reports on itself, which reads "unattended site" more than "PM shipping". |
| Hire path honesty | Pass w/ nit | LinkedIn only, one door per page, 0 `mailto:` on 8 routes. No expectation-setting line. |
| Chat docking | Soft fail | Closed dock at bottom; AI and can-be-wrong disclosed; welcome quieter. **Live** label still present. |
| Motion / taste vs tokens | Pass | New zoom/slide are restrained and guarded. Aurora + glass (`backdrop-filter` 2–4 per route) unchanged. Logo wobble flag still on (not re-reviewed). |
| Accessibility glance | Pass | Contrast, forced-colors and naming fixes broadened. |
| Primary journeys | Soft fail | Home → IFS DS case → next case now flows. But the case content repeats itself (IFS DS 4×) or is empty (copilots: "Internal AI coding copilots for IFS engineering teams" as dek, TL;DR, Problem). |
| Imagery | Soft fail | IFS DS case still `/assets/stock-2.jpg`. |

## Brand / lock checklist

| Lock | Status |
| --- | --- |
| Hire = LinkedIn only | Pass (0 `mailto:` on 8 routes) |
| No public email / CV PDF | Pass |
| Overlay `69ca717` | Not undone in advice |
| Stay off #800 / Lidköping | Pass (not reviewed) |
| Chat at bottom | Pass (closed placement) |
| Audience = visitors first | Pass, nit on `/whats-new/` self-reference |
| No eng issues filed from discovery | Pass (this page) |

<details>
<summary>Method / surfaces / tip notes</summary>

### Method

- HTML fetch of `/`, `/work/`, `/work/ifs-design-system/`, `/work/ai-coding-copilots/`, `/biography/`, `/whats-new/`, `/contact/`, `/this-site/` on 2026-10-24 ~11:55 CEST; all SENTRY `3daa72cd`
- `gh api compare 7df528c1...3daa72cd` (39 commits) to separate visitor deltas from deps/docs; live flags read from `src/content/flags/config.json` at tip
- Lenses: clarity, hierarchy, trust/brand, hire honesty, chat dock, motion/taste, a11y glance, journey friction
- Text and markup only; no screenshots, so motion and open-chat stage not visually verified
- Skills: wiki UX writing bar; elevated taste (glance)
- GitHub as `alehar9320-bot` only

### Tip message (prod)

`chore(deps):(deps): bump @astrojs/cloudflare from 14.2.3 to 14.3.4 (#1755)` — not a visitor change. Last visitor commit: `feat: add next case link on IFS Design System page (#1712)`, 12 Oct.

### `/whats-new/` lines seen (verbatim)

Last 30 days, group "What's New": "What’s New now describes each update in plain language" · "The “This site” page now links to What’s New". Group "Chat and layout": "Screen readers now announce the chat message field".

### Copilots case body (verbatim, abridged)

Dek and Problem: "Internal AI coding copilots for IFS engineering teams." Approach: "I work with IFS engineering teams in Greater Stockholm on internal AI coding copilots." Outcome: "Ongoing Developer Experience work at IFS, shaping how engineering teams use internal AI coding copilots."

</details>
