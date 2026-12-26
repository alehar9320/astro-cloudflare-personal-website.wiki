# Weekly UX heuristic — 2026-12-26

Johan · Lead UX · Series: `Weekly-UX-Heuristic-YYYY-MM-DD` · For Matt (product discovery) · **Do not file eng issues from this page**

Live: https://me.alehar.workers.dev/ · SENTRY `3daa72cd` (`3daa72cd595e7b99642a03fc61f6ac311feed143`; `main` is 57 commits ahead at `90f3ffd8`, 18 Dec) · Previous: [Weekly UX heuristic 24 Oct](Weekly-UX-Heuristic-2026-10-24)

## Exec summary

**SYNTHETIC.** Live prod bundle is **still `3daa72cd`** (20 Oct), even though `main` is **57 commits ahead** (`90f3ffd8`, 18 Dec). Because `/whats-new/` pulls recent `main` activity dynamically at runtime, visitors now hit a **material live regression** on `/whats-new/`: it advertises 5 undeployed changes under *"What you can see on this site lately"* (including densified copilots and master-thesis cases that are **not** on prod yet) and re-introduces raw commit jargon plus internal agent names (`Content(work):`, `Remy` twice, `webp`, `259KB`, `docked FAB at 900×800`). All static prod surfaces (`/`, `/work/`, cases, `/biography/`, `/contact/`, `/this-site/`, chat dock) remain unchanged at `3daa72cd`, so IFS DS repetition, thin copilots copy, chat **Live** label, and `stock-2.jpg` still sit live. LinkedIn-only hire path holds cleanly (0 `mailto:` across all 8 routes).

**One-line recommendation:** Close the prod/`main` deploy gap (or gate `/whats-new/` to deployed releases) and strip commit prefixes, pixel jargon, and internal agent names (`Remy`) from `/whats-new/`; keep LinkedIn-only hire (bare `LinkedIn`, #761) and twin quiet next.

## Current recommendation

| Priority | Rec for Matt | Why (heuristic) |
| --- | --- | --- |
| 1 | Sync prod deploy with `main` (or scope `/whats-new/` to deployed prod) and filter `/whats-new/` copy so internal agent names (`Remy`), prefixes (`Content(work):`), and dev metrics (`webp`, `259KB`, `FAB at 900×800`) never surface | **Trust / brand regression:** `/whats-new/` promises a densified copilots case visitors cannot see on prod (`3daa72cd`) and leaks internal tooling/agent language |
| 2 | Verify live case substance once `main` ships (IFS DS + copilots): ensure repeated claims are cut and real approach/outcome land on prod | On live `3daa72cd`, IFS DS still repeats "first version to IFS Cloud" 4× and copilots is still the same sentence restated |
| 3 | Full twin quiet (drop the **Live** label; keep bottom dock) | `chat-live-label` still present on all 8 live routes |
| Settled | Hire hint stays bare `LinkedIn` (do not restore "LinkedIn · replies from me") | Locked in [#761](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/761) copy locks: pill + quiet `LinkedIn` |
| Hold | Sitewide aurora calm; replace `stock-2.jpg` on IFS DS case | Unchanged on live `3daa72cd` |
| Do not | Email/CV, undo overlay `69ca717`, invent a #617 queue from this page | Locks + taste |

## Delta since last series page

| Area | Visitor change on live prod | Read |
| --- | --- | --- |
| `/whats-new/` (runtime feed) | Switched from 3 self-referential Oct lines to 5 lines pulled from undeployed `main` commits | **Regression:** ghost-shipped promises (copilots case still thin on prod) + jargon/agent leak (`Content(work):`, `Remy`, `webp`/`259KB`, `FAB at 900×800`) |
| Static prod bundle (`/`, `/work/`, cases, `/biography/`, `/contact/`, `/this-site/`, chat) | Unchanged (`SENTRY_RELEASE` still `3daa72cd`, 20 Oct) | No live change for visitors despite 57 newer commits on `main` (`90f3ffd8`, 18 Dec) |

## Findings (heuristic table)

| Lens | Grade | Finding |
| --- | --- | --- |
| Clarity / hierarchy | Pass w/ nits | Home, `/work/`, `/biography/`, `/contact/`, and `/this-site/` unchanged and scannable on `3daa72cd`. |
| Trust / brand | **Soft fail** | Downgraded from Pass w/ nit: `/whats-new/` leaks internal agent name (`Remy`), `Content(work):`, `259KB`, `FAB at 900×800`, and advertises work not yet live on prod. |
| Hire path honesty | Pass | LinkedIn only, one door per page, bare `LinkedIn` hint (#761), 0 `mailto:` across all 8 routes. |
| Chat docking | Soft fail | Closed dock at bottom; AI and can-be-wrong disclosed. **Live** label (`chat-live-label`) still on all 8 routes. |
| Motion / taste vs tokens | Pass | Unchanged from 24 Oct (`backdrop-filter` 2–4 per route; reduced-motion guarded). |
| Accessibility glance | Pass | Unchanged from 24 Oct on `3daa72cd`. |
| Primary journeys | Soft fail | `/whats-new/` → `/work/ai-coding-copilots/` breaks expectation: changelog claims densified proof, live case is still the thin Oct 20 body; IFS DS still repeats 4×. |
| Imagery | Soft fail | IFS DS case still serves `/assets/stock-2.jpg`. |

## Brand / lock checklist

| Lock | Status |
| --- | --- |
| Hire = LinkedIn only | Pass (0 `mailto:` on 8 routes) |
| No public email / CV PDF | Pass |
| Overlay `69ca717` | Not undone in advice |
| Stay off #800 / Lidköping | Pass (not reviewed) |
| Chat at bottom | Pass (closed placement) |
| Audience = visitors first | **Regression on `/whats-new/`** (internal jargon + agent name `Remy` + undeployed claims) |
| No eng issues filed from discovery | Pass (this page) |

<details>
<summary>Method / surfaces / tip notes</summary>

### Method

- Live HTML fetch of `/`, `/work/`, `/work/ifs-design-system/`, `/work/ai-coding-copilots/`, `/biography/`, `/whats-new/`, `/contact/`, `/this-site/` on 2026-12-26 ~11:51 CET; all returned HTTP 200 with SENTRY `3daa72cd`
- GitHub API compare `3daa72cd...90f3ffd8` (`main` is 57 commits ahead, latest commit 2026-12-18T00:09:26Z)
- Lenses: clarity, hierarchy, trust/brand, hire honesty, chat dock, motion/taste, a11y glance, journey friction
- Text and markup only; no screenshots, so motion and open-chat stage not visually verified
- Skills: wiki UX writing bar
- GitHub as `alehar9320-bot` only

### `/whats-new/` lines seen live (verbatim, 2026-12-26)

- **Chat and layout:** "Desktop chat keeps one width when it opens" · "Tiny chat avatar webp instead of 259KB portrait"
- **Work-case copy:** "Content(work): densify master-thesis with published Remy proof" · "Densify copilots case with Remy published proof"
- **Hire and LinkedIn:** "Keep home hire + proof clear of docked FAB at 900×800"

### Prod vs `main` note

- Prod `SENTRY_RELEASE`: `3daa72cd595e7b99642a03fc61f6ac311feed143` (20 Oct)
- `main` tip: `90f3ffd8` — `feat(okr): DORA How shipping holds up Nick-locked (#883) (#1010)` (18 Dec, 57 commits ahead of prod)

</details>
