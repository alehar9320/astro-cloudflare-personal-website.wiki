# Service Design Blueprint

Visitor journey SoT for the personal site: **current (as-is)** and **end-state (to-be)**. Owned by Josephine.

**Live:** https://me.alehar.workers.dev/  
**Last verified:** 2026-11-16 (Europe/Stockholm)

## Exec summary

**Visitor job:** A hiring manager lands, knows who Alexander is, trusts one strong proof, can talk to the twin, and reaches LinkedIn without brand risk.

**Top as-is → to-be gaps**

| # | As-is | To-be |
| --- | --- | --- |
| 1 | Open chat is a tall frosted stage (`has-prominent-chat`, ~36dvh) that can cover H1 + Get in touch; Live badge still competes | Conversation stage; composer bottom; no scrim over first breath; hire focus without Live noise |
| 2 | Work card in thread exists; LinkedIn still mostly chips / page CTA | In-thread suggestion cards + structured LinkedIn confirm (one primary) |
| 3 | IFS Design System case: award/metrics as text only (no outbound Zeroheight); case still references stock-2 | Outbound proof link (e.g. Zeroheight) on the case |
| 4 | `/work/` (and thesis/IFS body) still stacks loud body LinkedIn + aside ContactCTA; twin mouths | Clear second actions; CTAs never covered by dock; one hire primary per surface |
| 5 | Contact twin quieter (good) — keep it | Contact stays hire-first; twin stays demoted |

Product order stays on labeled `roadmap` / `now` / `next` issues and [#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617). This page is not a queue. **Queue now:** `now` = [#1769](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1769) (LinkedIn share preview names Alexander) and [#1659](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1659) (What's New continues to the IFS Design System case; draft PR stalled since 2026-10-13); `next` = [#1663](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1663) (/okr/ live Currents), [#1117](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1117) (count chat LinkedIn taps as hire), [#890](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/890) (tiny chat avatar), [#828](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/828) (earlier case tappable in /work/ first view), [#1776](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1776) (What's New drops the false “can't load” alarm when Latest updates renders; added 2026-11-16, not reproduced in this sweep's single fetch). Live tip `3daa72cd` (dependency bumps only since 2026-10-12); [#1703](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1703) shipped: the IFS case now ends with “Next: Internal AI coding copilots”. Blueprint gaps 1–3 still lack a `now`/`next` owner ([#1093](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1093) later for Live badge; tall ~36dvh stage still live); gap 4 is only partly covered by [#828](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/828) (first view), not the twin mouths ([#1071](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1071) still later).

## Hard locks

| Lock | Rule |
| --- | --- |
| Hire | LinkedIn only: https://www.linkedin.com/in/alehar/ |
| No email / no CV | Never invent a hire mailbox or CV PDF |
| Title | Product Manager, Developer Experience at IFS |
| Twin | Honest AI with his context; can be wrong |
| Chat | Bottom of screen; stage is page **or** conversation; no tall sheet eating first breath |
| First view | Identity + hire before chat takes the stage |
| Overlay | Frost baseline stays (`69ca717` era); do not casually revert |

<details>
<summary>Current journey (as-is) — full steps</summary>

Verified against live https://me.alehar.workers.dev/ (2026-11-02; tip `3daa72cd`; HTML + CSS walk — home, open-chat markup, `/work/`, IFS case, `/contact`, `/whats-new/`).

### Cold land on Home

1. Visitor opens `/`.
2. **First breath:** H1 “Product Manager, Developer Experience at IFS”, dek (“Design systems, developer platforms, and Industrial AI copilots.”), **Get in touch** → LinkedIn, quiet hint “LinkedIn”.
3. Chat is a **docked composer** at the bottom (portrait + Message… input). Not full-page. Does not cover the hire CTA on first paint.
4. Proof card for **IFS Design System** sits in the first-screen hero (outcome line, up-to metrics, Read the case).
5. Nav offers Work, Biography, What’s New, Contact (+ external LinkedIn / IFS Blog / GitHub).

**Phone:** identity + hire first; chat docked; not 100dvh talking until they open.

### Explore proof

1. **Read the case** → `/work/ifs-design-system/` (or via `/work/`).
2. `/work/` features one case card (IFS Design System) and quieter “Earlier work” (copilots, analytics, thesis).
3. Case page is a PM narrative (problem / approach / outcome + metrics) with LinkedIn hire (aside hint “LinkedIn · replies from me”).
   IFS case ends with one on-site next read: “Next: Internal AI coding copilots” → `/work/ai-coding-copilots/` ([#1703](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/1703)).
4. **Gap:** no outbound Zeroheight (or other) proof link on the case itself; award/metrics remain text-only; case HTML still references stock-2.
5. **Gap:** `/work/` (and IFS/thesis bodies) still offer loud body “Get in touch on LinkedIn” plus aside ContactCTA “Get in touch” — twin mouths.

### Talk to the twin

1. Visitor focuses the docked input or opens chat.
2. A tall stage expands (frosted / backdrop blur; `has-prominent-chat` reserves ~36dvh on desktop); it can obscure H1 and Get in touch. Welcome + honest AI line + starter chips. Header still shows a **Live** badge.
3. User bubbles (right), assistant bubbles (left), brief thinking, then reply.
4. **In-chat card** can appear (e.g. IFS Design System + Open). Follow-up chips include LinkedIn.
5. **Gap:** open chat is still a tall frosted panel that can cover H1 and Get in touch. Rate-limit copy is visitor-visible.

### Hire / Contact

1. Hire CTAs resolve to LinkedIn (`https://www.linkedin.com/in/alehar/`).
2. `/contact` is quiet hire LinkedIn (twin demoted in page copy). No email. No CV.

### Orient / meta

`/this-site/`, What’s New (latest-updates fallback when the 30-day window is empty), roadmap / OKR are available; they are not the hire path.

```mermaid
flowchart LR
  Land["Land /"] --> First["See identity + LinkedIn"]
  First --> Proof["Scan IFS DS proof"]
  First --> Talk["Open twin dock"]
  Proof --> Case["Read case"]
  Talk --> Card["In-chat case card"]
  Card --> Case
  Case --> Hire["Continue on LinkedIn"]
  First --> Hire
  Talk --> Hire
```

</details>

<details>
<summary>End-state journey (to-be) — full blueprint</summary>

Craft detail lives in UX specs (`chat-journey.md`, `chat-layout.md`, `blended-conversational-stage.md`, `first-view-quality.md`, contact/work takeability). This is the **service** outcome.

### Visitor outcomes

1. **Recognize** — Who he is, that he is hireable, how to reach him (LinkedIn) in one breath.
2. **Trust** — One strong case (IFS Design System) with honest metrics and a real outbound proof link.
3. **Converse** — Twin feels like **one surface** (chat + UI); cards/confirms in the conversation stage with the composer.
4. **Act** — Structured **Continue on LinkedIn** in the thread (one primary); page hire stays LinkedIn-only.
5. **Orient without noise** — Meta pages available; never compete with hire or proof.

### Stages

| Stage | Frontstage | Good feels like |
| --- | --- | --- |
| Land | Identity + LinkedIn + docked twin | Hire never covered; chat does not steal first paint |
| Orient proof | One featured case + honest earlier work | Clear next: read case or ask twin |
| Converse | Bottom-anchored conversation stage | Page **or** talk is the stage; no tall overlay scrim over H1 |
| Guide | In-thread suggestion cards | Open proof without dumping them out of the talk |
| Commit | In-thread LinkedIn confirm (one primary) | Same LinkedIn URL; no cloned Get in touch in the panel |
| Recover | 404 / empty states | Still LinkedIn + way home; visitor voice |

### Principles

- One hire channel (LinkedIn).
- One face (twin portrait in chat).
- One stage at a time (content or conversation).
- Conversation carries objects (cases / next steps as in-thread UI).
- Visitor voice; no gap-apology; no title inflation.
- Proof is takeable (outbound when we claim an external award/system).

```mermaid
flowchart LR
  Land["Land /"] --> First["Identity + LinkedIn clear"]
  First --> Stage{"Choose stage"}
  Stage --> Browse["Browse proof on page"]
  Stage --> Talk["Enter conversation stage"]
  Browse --> Case["IFS DS case + real proof link"]
  Talk --> Guide["In-thread cards + confirms"]
  Guide --> Case
  Guide --> LinkedIn["Continue on LinkedIn"]
  Case --> LinkedIn
  First --> LinkedIn
```

</details>

<details>
<summary>Touchpoints + related sources</summary>

| Layer | Land | Proof | Talk | Hire |
| --- | --- | --- | --- | --- |
| Visitor actions | Open `/`, scan H1 | Open case / Work | Send chip or message | Click LinkedIn |
| Frontstage | Hero, docked composer | Case narrative, Work index | Twin stage, bubbles, cards | Get in touch / confirm card |
| Backstage | Astro/Workers, analytics | Case content, honest metrics | Twin model + rate limits | LinkedIn profile |
| Support | Brand locks | Remy identity / proof honesty | Johan craft, Josephine journey | Nick brand gate |

| Source | Role |
| --- | --- |
| This page | Journey as-is + to-be SoT |
| [UX Writing](UX-Writing) | Wiki writing bar |
| [Research home](Research-Home) | Discovery input (Sara), not journey SoT |
| UX specs on the box | Interaction craft bars |
| GitHub `roadmap` / `now` / `next` | What ships next |
| Live site | Only proof of as-is |

</details>

## Maintenance

- **Owner:** Josephine  
- **Weekly (Mon):** refresh **Exec summary** and gap table first from a live walk + unblocked specs; then patch collapsed detail if it drifted. Stay quiet to Alexander if nothing material changed.  
- **Weekdays:** review open specs for journey fit; `CHANGE:` / `ALERT:` comments as `alehar9320-bot` when needed.  
- Writing shape: follow [UX Writing](UX-Writing).
