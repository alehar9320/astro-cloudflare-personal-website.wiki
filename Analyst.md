# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 1 Sep 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **753 pageviews**, **495 persons**. Get in touch 5 · LinkedIn 5 · Chat 0. `/contact` 34 views / 6 persons.

Named hire events have never fired, so Chat vs LinkedIn vs hire CTA still cannot be ranked from product events. Hire path remains LinkedIn-only.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 753 | 1535 |
| Unique persons | 495 | 644 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 25 Aug–1 Sep 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click table above is `$autocapture` only.

Top paths (7d): `/` 394 · `/work/ifs-design-system/` 82 · `/work/` 55 · `/whats-new/` 55 · `/biography/` 54 · `/contact/` 34 (6 persons).

Autocapture (7d): Get in touch 5 · LinkedIn href 5 · Chat FAB 0 · Available tooltip 0.

Prior weeks: none. First snapshot 1 Sep 2026.

</details>

Last updated: 1 September 2026, CEST. Owner: Vicky. Cadence: Monday 09:00 CEST.
