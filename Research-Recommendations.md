# Research recommendations

Living list. Dated. Sourced to SYNTHETIC studies. **For Matt's roadmap, not for filing repo issues.** Do not invent a parallel build queue (that is [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617)). Do not comment on, edit, or reopen issue #800. Overlay `69ca717` stands.

Last updated: 1 September 2026, CEST.

---

## Current (1 Sep 2026)

**Keep the shipped title. Treat email+CV as a still-valid conversion finding, not as a ticket. Live hire path is LinkedIn.**

Source: [1 Sep 2026 post-retitle 90s](Study-2026-09-01-Post-Retitle-90s) (n=6 SYNTHETIC), read against [14 Aug 2026](Study-2026-08-14-Hiring-Manager-90s).

| Rec | Status | Notes |
| --- | --- | --- |
| Retitle hero + `<title>` to Product Manager, Developer Experience at IFS | **Shipped** | 5/6 helps vs old “Strategic Product Leader”; 0/6 hurts. Do not restore the old title. |
| Surface design-system 2x / 30x / Zeroheight on the homepage | **Shipped** | Sep 1 sample used it without a click. Keep. |
| `/contact` exists (no 404) | **Shipped as LinkedIn-only** | Closed the 404. Did not create a packet. 4/6 opened it and found LinkedIn + twin. |
| Email + CV above the fold | **Open (wiki finding)** | Still the conversion ship in both packs (Aug: 3/8 callable; Sep: 3/6 callable). Live lock as of `b34ed05b` is “Hire LinkedIn.” Do not file a repo issue. Matt decides if/when this becomes roadmap work. |
| Move chatbot below the fold; stop spending “Available”/“Live” on the model | **Open (wiki finding)** | 0/8 (Aug) and 0/6 (Sep) used chat as a hire channel. Same constraint: wiki, not a ticket. |
| Overlay `69ca717` (mobile-menu frost) | **Standing constraint** | Not a research variable. Do not recommend undoing it. |

---

## 14 Aug 2026 (superseded in part)

Source: [Hiring-manager 90s](Study-2026-08-14-Hiring-Manager-90s). Decision then: **sequenced hybrid — ship hire-path and retitle in the same release.**

1. Hire path above the fold (email + CV). Kill `/contact` 404 or make it the same path. — *404 killed; path is LinkedIn, not email+CV.*
2. Stop converting to the chatbot. — *Still open.*
3. Retitle to Product Manager, Developer Experience at IFS. — *Shipped.*
4. Surface the one inspectable proof on the homepage. — *Shipped.*
5. Do not wait on copilots/analytics rewrites to add email+CV. — *Still the sequencing call in Sep 1.*

Condition from August that still holds: if the URL is not being sent, and the goal is Staff/Principal/Head of DevEx, do not send it until title matches **and** a CV exists. Title now matches. CV does not.

---

## Explicit non-recommendations

- Do not invent a product roadmap on this wiki.
- Do not open issues or PRs to add email/CV while the live hire path is LinkedIn.
- Do not undo overlay `69ca717`.
- Do not restyle the twin as the hire CTA.
- Do not put visitor copy or engineering SoT in this wiki.
