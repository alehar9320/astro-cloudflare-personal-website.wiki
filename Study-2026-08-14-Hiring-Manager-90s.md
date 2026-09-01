# Study: 14 Aug 2026 — hiring-manager 90s

**Label: SYNTHETIC.** Directional evidence, not truth. No real humans were interviewed. Full transcripts: [Study-2026-08-14-Transcripts](Study-2026-08-14-Transcripts). Local pack: `/workspace/research/2026-08-14-hiring-manager-90s/`.

| | |
| --- | --- |
| Date | 14 August 2026 |
| Stimulus | https://me.alehar.workers.dev/ (then titled **Strategic Product Leader**) |
| n | 8 constructed evaluators (5 hiring managers, 3 technical recruiters; 4 Nordics, 4 US/UK) |
| Decision asked | Ship a hire path (email + CV above the fold, stop converting to the chatbot) *now*, or fix proof/positioning first? |
| Decision | **Sequenced hybrid — ship hire-path and retitle in the same release.** Do not wait on copilots/analytics rewrites to add email+CV. Do not declare the site a hiring asset until the hero matches the work. |

Follow-up (title has since shipped; hire-path has not): [1 Sep 2026 post-retitle 90s](Study-2026-09-01-Post-Retitle-90s).

---

<details>
<summary>Protocol + stimulus detail (optional)</summary>

## Protocol summary

Homepage only, 90 seconds, think-aloud. Six fixed questions. One optional click after Q4 (work URLs only). LinkedIn not opened. Chatbot optional. Q6 (email+CV counterfactual) last so it cannot contaminate Q1–Q5.

**Live copy the August sessions were allowed to use** (do not mix with September):

- Title / hero: “Strategic Product Leader” championing enterprise-scale Industrial AI at IFS
- Visible H1: “Elevating Developer Experience & Product Strategy”
- Pills: Technical Product Management · Developer Experience (DevEx) · Applied Industrial AI
- Four work cards: AI Coding Copilots · User Behavior Analytics Platform · IFS Design System · Business Model Innovation
- Footer: “Available” + “Chat with Alexander's AI” / “Meet Alexander's digital twin”
- Contact strip: “Ready to collaborate on high-impact initiatives?” → Connect on LinkedIn
- **No email, no CV, no `/contact` (404), no calendar**
- Design-system case (if clicked): 2x faster feature delivery, 30x ROI, Zeroheight runner-up, “As Product Manager for the IFS Design System…”
- Copilots case (if clicked): “multi-million dollar AI initiative,” “As Product Manager for Developer Experience at IFS…”

**Sample (invented; see transcripts for dossiers):** Ingrid Vold (Oslo HM), Mikael Strand (Stockholm HM), Sanna Koivisto (Helsinki HM), James Whitaker (London HM), Priya Menon (Boston HM), Elina Bergström (Copenhagen rec), Marcus Hale (San Francisco rec), Aisha Rahman (London rec). Not IFS. Not the September cast.

**Limitations:** SYNTHETIC n=8. No real clock. Chat quality untested (channel refused). LinkedIn profile unopened. Author not independent of the brief.

---


</details>

## Exec summary

## Executive finding (SYNTHETIC)

In 90 seconds, **none of the eight evaluators could start a hire conversation from the live site**: no email, no CV, no calendar, `/contact` 404s, and the only “Available” signal sat on a chatbot that **0/8 used as a hiring channel**. They did not map Alexander to Head of DevEx or Principal; the modal read was **Senior PM, platform/DevEx**, with two people willing to say Staff, one refusing to screen at all, and three who would not put him on their open Head/Principal req. **“Strategic Product Leader” hurt 6/8** versus “Product Manager, Developer Experience at IFS.” Hire-path was **necessary** (conversion structurally zero) and **not sufficient**: 3/8 would take or send a screen if email + CV were above the fold; 3/8 would only *reach* him; 2/8 would still say no until title and receipts match.

---

<details>
<summary>Counts and themes (optional)</summary>

## Counted answers (SYNTHETIC)

### Q1 — Job / seniority

| Code | n | Who |
| --- | --- | --- |
| Head of DevEx / Head of Platform / Principal PM | **0** | — |
| Applied Industrial AI Principal | **0** | — |
| Staff PM, DevEx / internal platforms | **2** | P2 Mikael, P6 Elina |
| Senior PM, platform / DevEx / design systems | **5** | P1 Ingrid, P4 James, P5 Priya (forced map), P7 Marcus, P8 Aisha |
| Would not screen at all | **1** | P3 Sanna |

**30-minute screen on the then-current site:** Yes **0** / No **8**.

### Q2 — First artifact named

CV 8/8 first. Email 8/8. LinkedIn 8/8 (never first). Chatbot **0/8**.

### Q3 — “Available” + chat

| Primary action | n |
| --- | --- |
| Use chat as the hire channel | **0** |
| Open chat, then close it | **1** (P2) |
| LinkedIn as the adult door | **8** |
| Hunt email, fail | **7** |
| Try `/contact` | **1** observed (P6 — 404) |

7/8 read “Available” as *bot status*, not open-to-work.

### Q4 — Card clicked

IFS Design System **5** (strongest page: 2x / 30x / Zeroheight; still thin). AI Coding Copilots **2** (no product name). User Behavior Analytics **1** (no numbers). Business Model Innovation **0**.

### Q5 — “Strategic Product Leader” vs “Product Manager, Developer Experience at IFS”

Helps **0**. Mixed **2** (P2, P6). Hurts **6** (P1, P3, P4, P5, P7, P8).

### Q6 — Email + CV above the fold, chat below — does the call change?

| | n | Who |
| --- | --- | --- |
| Yes — take or send a 30-minute screen | **3** | P2, P6, P8 |
| Partial — outreach, still no HM calendar | **3** | P1, P4, P7 |
| No | **2** | P3, P5 |

Hire-path lift: 0 calls → 3 calls (plus 3 unblocked packets that still fail the bar). Conversion fix, not a leveling fix.

---

## Themes (short)

1. **The site cannot convert a hire.** Mechanics failure, not taste. P6 hit `/contact` 404. P7: “If I cannot attach a PDF, there is no screen to decide on.”
2. **The chatbot is not a hire path.** 0/8 used it. “Available” was spent on the model.
3. **The hero aimed at a job nobody would screen.** 0/8 for Principal Applied AI or Head of DevEx. Modal seniority: Senior PM.
4. **“Strategic Product Leader” cost trust** against a title the case pages already used (“As Product Manager for Developer Experience at IFS”).
5. **Proof concentrated in one card**, not signaled on the homepage.
6. **Hire-path necessary and not sufficient.** Split is about *level*, not about *whether to add email*.

---


</details>

## Recommendation as of 14 Aug (do not pretend this is still the live site)

**Do in one release:** (1) email + CV above the fold; (2) move the twin below the fold; (3) retitle to Product Manager, Developer Experience at IFS.

**Same sprint if cheap:** surface design-system 2x / 30x / Zeroheight on the home.

**Do not block hire-path on** copilots/analytics rewrites.

**What actually shipped by 1 Sep 2026:** retitle, proof-on-home, `/contact` as LinkedIn-only. **What did not:** email, CV, de-emphasised twin. See the [post-retitle follow-up](Study-2026-09-01-Post-Retitle-90s).

---

## Link-worthy excerpts (SYNTHETIC)

- P1 Ingrid: “That is not a job.” / “I read that as the *model* is available, not that he is open to work.”
- P2 Mikael: “If he wanted conversations with hiring managers, the hero would have a CV.”
- P3 Sanna: “I would not screen him.” / “Fix the title and write one real case. Then put the CV next to it.”
- P5 Priya: “Championing is not owning.” / “Hire-path is table stakes; it does not repair a category error.”
- P6 Elina: tried `/contact` — 404. “Mechanics are blocking me *now*.”
- P7 Marcus: “If I cannot attach a PDF, there is no screen to decide on.”
- P8 Aisha on the contact strip: “confirms there is no hire path, only a network path.”

Full think-alouds and Q1–Q6 for all eight: [transcripts](Study-2026-08-14-Transcripts).
