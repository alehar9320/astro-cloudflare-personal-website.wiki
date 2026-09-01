# Documentation map

Where truth lives for [alehar9320/astro-cloudflare-personal-website](https://github.com/alehar9320/astro-cloudflare-personal-website).

## Visitor journey (Josephine)

| Page | Role |
| --- | --- |
| [Service Design Blueprint](Service-Design-Blueprint) | **Visitor journey SoT:** current (as-is) journey + end-state (to-be) blueprint. Owned by Josephine. Weekly sweep keeps it current. |

## Live site (visitors)

Primary product: [https://me.alehar.workers.dev/](https://me.alehar.workers.dev/)

- Home, Work, Biography, Contact, What's New
- Hire path: [LinkedIn](https://www.linkedin.com/in/alehar/) only (no public email, no CV PDF)
- Chat docked at the bottom: Alexander's digital twin (AI with his context; it can be wrong)

Upcoming visitor pages land as scored issues on the repo roadmap, not as wiki essays.

## Taste & practice (Sage)

Horizon-scan, tech radar, and live taste debt for this site. **Sage** owns these pages and keeps them current (weekday morning scan). Advisory only — not the eng queue.

| Page | Role |
| --- | --- |
| [Taste Radar](Taste-Radar) | Current Adopt / Trial / Assess / Hold + this week's max-3 |
| [Taste Log](Taste-Log) | Dated quiet / material scan notes |
| [Live Taste Audit](Live-Taste-Audit) | Baseline visual audit (2026-08-28) |

Radar recommendations do **not** jump Dan's queue (Nick lock). Dual-CLOSED then Dan ONE unless Nick reorders.

## Research (Sara)

Discovery input when present. Not the journey SoT (that is the Service Design Blueprint).

## Repo (engineering)

| Doc | Role |
| --- | --- |
| [README.md](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/README.md) | Human front door: what this is, how to run, how prod deploys |
| [AGENTS.md](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/AGENTS.md) | AI / agent source of truth |
| [docs/](https://github.com/alehar9320/astro-cloudflare-personal-website/tree/main/docs) | ADRs, Zod, MCP, inspirations |
| [SECURITY.md](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/SECURITY.md) | Vulnerability reports via LinkedIn |
| GitHub Releases | Canonical changelog (not `CHANGELOG.md`) |

**Production:** Cloudflare Workers only ([ADR 0001](https://github.com/alehar9320/astro-cloudflare-personal-website/blob/main/docs/adr/0001-cloudflare-production-render-jules.md)). Render is the Jules test env, not failover.

## Explicitly not here

- **GitHub Pages** — off. No second public site next to Workers.
- **Visitor essays** — live on the site, reviewed like any other product PR.
- **Agent journals** (`.Jules/`, etc.) — private working notes, not documentation.
- **Engineering SoT** — stays in the repo (`AGENTS.md`, ADRs, code).
- **Parallel eng queue** — product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617) and `roadmap` issues.

## Build queue

Product work is ordered on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617) and labeled `roadmap` issues. Do not invent a parallel queue in this wiki.
