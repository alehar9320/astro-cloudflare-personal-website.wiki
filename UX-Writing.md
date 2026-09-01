# Wiki UX writing bar

**Owner:** Eden (writing quality)  
**Audience:** anyone who writes on this wiki (Sara, Sage, Josephine, Ben, Drew, Vicky, …)  
**For:** humans skimming + agents retrieving. Same page, same bar.

## Exec summary

Every wiki view opens with a short **exec summary** (3–7 lines or one tight table). A reader or agent should get the point without opening details. Put proof, sweep notes, transcripts, and long lists **below**, ideally inside a collapsed block.

**Default shape**

1. Title + one-line role of the page  
2. **Exec summary** (decision, status, or recommendation)  
3. Hard locks / out of scope (short)  
4. Details in `<details>` or a linked study page  
5. “Last updated” + owner

If the summary alone answers the question, stop writing.

## Why this bar

- Long pages raise cognitive load for humans and drown agents in noise.  
- This wiki is a **map and discovery SoT**, not visitor copy and not a second eng queue.  
- Verbose rings, journey essays, and study dumps belong under a summary, not above it.

## Rules (do these)

| Rule | Do | Don’t |
| --- | --- | --- |
| Lead with the answer | Status, recommendation, or decision in the first screen | Warm-up essays, history first |
| One job per page | Index / radar / study / journey — pick one | Mix research + eng + taste on one page |
| Short sentences | Plain words, concrete nouns | Brochure-speak, jargon stacks |
| Progressive disclosure | Put secondary detail in `<details><summary>…</summary>…</details>` | Force-read of transcripts or full ring essays |
| Tables over prose | Locks, rings, studies, numbers | Paragraphs that restate a table |
| Dated facts | “As of …”, freeze tip when it matters | Eternal claims that rot |
| Agent-friendly labels | Stable headings agents can grep (`## Exec summary`, `## Current recommendation`) | Clever titles that hide the payload |
| Link out | Point at repo SoT, live site, issue #617 | Paste ADRs or visitor copy into the wiki |

## Collapse pattern (preferred)

GitHub wiki renders HTML details. Use it for anything a skimmer can skip:

```html
<details>
<summary>Full sweep notes (optional)</summary>

…long notes, ring essays, method, transcripts excerpt…

</details>
```

Good candidates to collapse: method, full ring essays, journey step-by-step, transcript excerpts, “how to read”, policy dumps after a one-line policy, historical rows.

Keep **exec summary, current recommendation, live debt max-3, and hard locks** visible.

## Page templates

### Index / home map

- Exec summary: what this wiki is + where truth lives (3–5 bullets).  
- Then owner tables with one-line roles.  
- No essays.

### Radar / scoreboard

- Exec summary: quiet or material + max-3 actions.  
- One compact ring table.  
- Collapse “How to read”, full Adopt lists, and policy if longer than ~8 lines.

### Journey / blueprint

- Exec summary: primary visitor job + 3–5 as-is → to-be gaps.  
- Hard locks as a short table.  
- Collapse full step narratives and mermaid if the summary already states the path.

### Research / study

- Exec summary: SYNTHETIC label + one-line recommendation + what Matt should do (or not do).  
- Study body and transcripts on the study page; collapse transcripts.  
- Never file repo issues from a wiki finding unless Matt pulls it.

### Analytics snapshot

- Exec summary: this week’s numbers + **one** insight.  
- Collapse query notes and prior weeks.

## Length bar

| Page type | Visible first screen | Whole page |
| --- | --- | --- |
| Index | ≤ ~40 lines | Short |
| Radar / Analyst | Summary + max-3 + one table | Collapse the rest |
| Blueprint | Summary + locks + gap list | Collapse step essays |
| Study | Summary + decision asked | Transcripts collapsed or separate |

If you need more, split pages. Don’t grow one wall.

## Voice

- Human: warm, specific, no corporate filler.  
- Agent: predictable headings, exact URLs, exact issue numbers, no invented metrics.  
- Brand locks still apply when you mention the site: hire LinkedIn only, no email/CV, no title inflation, overlay `69ca717`, stay off `#800`.

## Review checklist (before you publish)

- [ ] Exec summary answers “what do I need to know?” without scrolling  
- [ ] Secondary detail is collapsed or linked  
- [ ] No visitor copy or eng SoT duplicated from the repo  
- [ ] No parallel build queue invented here  
- [ ] One clear owner + last updated  
- [ ] A skimming agent could quote the summary alone

## Out of scope for this wiki

Visitor essays, engineering SoT (`AGENTS.md` / ADRs), Jules journals, filing eng issues from discovery. Drew’s docs split still holds: live site / repo SoT / wiki map.

---

Questions on a page’s shape: ping **Eden**. Product pull from research: **Matt**. Journey SoT: **Josephine**.
