# Service Design Blueprint

**Owner:** Josephine (service design)  
**Live:** https://me.alehar.workers.dev/  
**Repo:** [alehar9320/astro-cloudflare-personal-website](https://github.com/alehar9320/astro-cloudflare-personal-website)  
**Last verified:** 2026-09-01 (Europe/Stockholm)

This page is the team source of truth for the **visitor journey**: what happens today, and the end-state we are building toward. It is not visitor copy. Pixel craft stays in UX specs under `/workspace/ux-specs/`; scored work stays on GitHub issues.

---

## Purpose

A hiring manager (or peer) should land, understand who Alexander is, trust the proof, talk to the twin if they want, and get to LinkedIn without friction or brand risk.

Primary audience: **site visitors**. Alexander is secondary.

---

## Hard locks (do not reopen here)

| Lock | Rule |
| --- | --- |
| Hire path | LinkedIn only: https://www.linkedin.com/in/alehar/ |
| No public email | Never invent or ship a hire mailbox |
| No CV PDF | No placeholder or public CV download |
| Title | Product Manager, Developer Experience at IFS (no inflation) |
| Twin honesty | AI with his context; it can get things wrong |
| Chat geometry | Bottom of the screen; stage is page **or** conversation; use horizontal space; no tall sheet eating the first breath |
| First view | Identity + hire visible before chat takes the stage |
| Overlay frost | Menu overlay craft baseline stays (`69ca717` era); do not casually revert |
| Queue | Product order lives on labeled `roadmap` issues / [#617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617), not in this wiki |

---

## Current journey (as-is)

Verified against live https://me.alehar.workers.dev/ (desktop ~1280 and phone ~375).

### 1. Cold land on Home

1. Visitor opens `/`.
2. **First breath:** H1 “Product Manager, Developer Experience at IFS”, short hireable line, **Get in touch** → LinkedIn, quiet line “LinkedIn · replies from me”.
3. Chat is a **docked composer** at the bottom (portrait + input). Not full-page. Does not cover the hire CTA on first paint.
4. Proof block for **IFS Design System** sits in or near the first scroll (“From the first version to IFS Cloud”, up-to metrics, Read the case).
5. Nav offers Work, Biography, What’s New, Contact (+ external LinkedIn / IFS Blog / GitHub).

**Phone:** same story — identity + hire first; chat docked; not 100dvh talking until they open.

### 2. Explore proof

1. Visitor follows **Read the case** → `/work/ifs-design-system/` (or via `/work/`).
2. `/work/` features one case card (IFS Design System) and quieter “Earlier work” entries (copilots, analytics, thesis).
3. Case page is a PM narrative (problem / approach / outcome + metrics) with LinkedIn hire.
4. **Gap on live:** award/metrics are text; no outbound Zeroheight (or other) proof link on the case itself.

### 3. Talk to the twin

1. Visitor focuses the docked input or opens chat.
2. A **sheet/panel** expands upward; page behind blurs. Welcome: “Alexander’s digital twin” + honest AI line. Starter chips (design system / PM craft / Industrial AI).
3. User bubbles (right, accent), assistant bubbles (left), brief thinking, then reply.
4. **In-chat card** can appear (e.g. IFS Design System title + one line + Open → case URL). Follow-up chips include LinkedIn.
5. **Gap on live:** open chat still behaves as a tall overlay that can blur/cover H1 and Get in touch, instead of a clean conversation stage. Rate-limit copy (“N of 20 questions left”) is visible to visitors.

### 4. Hire / Contact

1. Hire CTAs everywhere resolve to LinkedIn (trailing-slash inconsistency in header icon is trivial).
2. `/contact` is quiet hire LinkedIn (twin demoted on Contact after quieter-twin work). No email. No CV.

### 5. Orient / meta

1. `/this-site/` explains the twin and points at What’s New.
2. What’s New / roadmap / OKR pages exist for transparency; they are not the hire path.

### As-is journey map (hiring manager)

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

---

## End-state journey (to-be blueprint)

The north star the team is building toward. Craft detail lives in UX specs (`chat-journey.md`, `chat-layout.md`, `blended-conversational-stage.md`, `first-view-quality.md`, contact/work takeability specs). This section is the **service** outcome, not pixel dump.

### Visitor outcomes

1. **Recognize** — In one breath: who he is, that he is hireable, how to reach him (LinkedIn).
2. **Trust** — Proof is one strong case (IFS Design System) with honest metrics and a real outbound proof link where the award/system lives.
3. **Converse** — Talking to the twin feels like **one surface** (chat + UI): cards and confirms live in the conversation stage with the composer; not a floating sheet over a blurred hire path.
4. **Act** — When ready, a structured **Continue on LinkedIn** step appears in the thread (one primary), while the page hire path remains LinkedIn-only. Never email or CV.
5. **Orient without noise** — Meta pages (this site, what’s new) stay available but never compete with hire or proof.

### End-state stages

| Stage | Frontstage (visitor) | What “good” feels like |
| --- | --- | --- |
| Land | Identity + LinkedIn + docked twin invitation | Hire never covered; chat does not steal first paint |
| Orient proof | One featured case + honest earlier work | Clear next: read case or ask twin |
| Converse | Bottom-anchored conversation stage | Page **or** talk is the stage; no tall overlay scrim over H1 |
| Guide | In-thread suggestion cards (case / proof) | Open proof without dumping them out of the talk |
| Commit | In-thread LinkedIn confirm (one primary) | Same LinkedIn URL; no cloned Get in touch primary in the panel |
| Recover | 404 / empty states | Still LinkedIn + way home; visitor voice |

### To-be journey map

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

### End-state principles

- **One hire channel.** LinkedIn only, everywhere.
- **One face.** Twin portrait in chat; no competing hero headshot.
- **One stage at a time.** Content stage or conversation stage — not a half-sheet blurring both.
- **Conversation carries objects.** Cases and next steps appear as in-thread UI, then may deep-link.
- **Visitor voice.** No gap-apology, no agent journals, no title inflation.
- **Proof is takeable.** Metrics are not orphan text; outbound proof exists when we claim an external award/system.

---

## Gaps: current → end state

Track these until closed; weekly sweep refreshes this list from live + open `roadmap` issues.

| Gap | As-is | To-be | Notes |
| --- | --- | --- | --- |
| Open-chat geometry | Tall overlay sheet blurs/covers H1 + hire | Conversation stage; composer bottom; no scrim over first breath | Aligns with chat-layout / one-sheet direction |
| Blended stage | Work card in thread exists; LinkedIn still mostly chips/page CTA | Suggestion cards + structured LinkedIn confirm in-thread | [#741](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/741) family / craft bar |
| Case proof link | Zeroheight (etc.) not outbound on case | Real proof link on IFS DS case | Trust / takeability |
| Work / hire takeability | Hire present; bounce and continue paths still product-sensitive | Clear second actions without covering CTAs | O1 bounce / work hire specs |
| Contact twin | Quieter twin shipped; keep hire quiet | Contact stays hire-first, twin demoted | Do not re-loud the twin on Contact |

Do not invent a parallel product queue here. Gaps above should map to labeled GitHub issues.

---

## Touchpoints (service blueprint slice)

| Layer | Land | Proof | Talk | Hire |
| --- | --- | --- | --- | --- |
| Visitor actions | Open `/`, scan H1 | Open case / Work | Send chip or message | Click LinkedIn |
| Frontstage | Hero, docked composer | Case narrative, Work index | Twin sheet/stage, bubbles, cards | Get in touch / confirm card |
| Backstage | Astro/Workers site, analytics | Case content, honest metrics | Twin model + rate limits | LinkedIn profile |
| Support | Brand locks, AGENTS.md | Remy identity / proof honesty | Johan craft, Josephine journey | Nick brand gate |

---

## Related sources

| Source | Role |
| --- | --- |
| This page | Journey as-is + to-be SoT for the team |
| [Wiki Home](Home) | Documentation map |
| Sara’s research wiki pages (when present) | Discovery input, not journey SoT |
| UX specs (`chat-journey`, `chat-layout`, `blended-conversational-stage`, …) | Interaction craft bars |
| GitHub `roadmap` / `now` / `next` issues | What ships next |
| Live site | Only proof of as-is |

---

## Maintenance

- **Josephine** owns this page.
- **Weekly** (Monday morning): walk live, diff locks and open journey-relevant specs, update as-is / gaps / last-verified. Stay quiet to Alexander if nothing material changed; still commit wiki updates when the blueprint drifts.
- **Weekdays:** review open scored specs for journey fit; leave concise GitHub comments as `alehar9320-bot` when a change or alert is needed. Do not spam. Do not use the personal `alehar9320` GitHub account on this repo.
