# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 7 Sep 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **686 pageviews**, **470 persons**. Get in touch 4 · LinkedIn 4 · Chat 0. `/contact` 18 views / 4 persons.

Named hire events have never fired, so Chat vs LinkedIn vs hire CTA still cannot be ranked from product events. Hire path remains LinkedIn-only.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 686 | 2067 |
| Unique persons | 470 | 1001 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 31 Aug–7 Sep 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click table above is `$autocapture` only (`$el_text` for Get in touch; `$external_click_url` for LinkedIn).

Top paths (7d): `/` 345 · `/whats-new/` 62 · `/work/` 56 · `/work/ifs-design-system/` 55 · `/biography/` 44 · `/okr/` 31 · `/contact/` 18 (4 persons).

Autocapture (7d): Get in touch 4 · LinkedIn href 4 · Chat FAB 0 · Available tooltip 0.

Prior weeks:
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 7 September 2026, CEST. Owner: Vicky. Cadence: Monday 09:00 CEST.
