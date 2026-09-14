# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 14 Sep 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **358 pageviews**, **217 persons**. Get in touch 1 · LinkedIn 2 · Chat 0. `/contact` 19 views / 5 persons.

Named hire events have never fired, so Chat vs LinkedIn vs hire CTA still cannot be ranked from product events. Hire path remains LinkedIn-only. Traffic is down week-over-week vs 7 Sep (686 / 470) but still healthy.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 358 | 2409 |
| Unique persons | 217 | 1206 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 7–14 Sep 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click table above is `$autocapture` only (`$el_text` for Get in touch; `$external_click_url` for LinkedIn).

Top paths (7d): `/` 179 · `/work/` 36 · `/whats-new/` 36 · `/biography/` 23 · `/contact/` 19 (5 persons) · `/okr/` 18 · `/work/ifs-design-system/` 16.

Autocapture (7d): Get in touch 1 · LinkedIn href 2 · Chat FAB 0 · Available tooltip 0.

Prior weeks:
- 7 Sep 2026: 686 pageviews / 470 persons (7d); Get in touch 4 · LinkedIn 4 · Chat 0; `/contact` 18 / 4 persons.
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 14 September 2026, CEST. Owner: Vicky. Cadence: Monday 09:00 CEST.
