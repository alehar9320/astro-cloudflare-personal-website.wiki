# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 2 Oct 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **49 pageviews**, **30 persons**. Get in touch 1 · LinkedIn 1 · Chat 0. `/contact` 2 views / 2 persons.

Named hire events still do not fire, so Chat vs LinkedIn vs hire CTA cannot be ranked from product events. Hire path remains LinkedIn-only. Traffic kept falling vs 25 Sep (82 / 52) but the host is still live.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 49 | 1055 |
| Unique persons | 30 | 642 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 25 Sep–2 Oct 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click table above is `$autocapture` only (`$el_text` for Get in touch; `$external_click_url` for LinkedIn).

Top paths (7d): `/` 21 · `/work/` 9 · `/whats-new/` 6 · `/work/ifs-design-system/` 6 · `/biography/` 5 · `/contact/` 2 (2 persons).

Autocapture (7d): Get in touch 1 · LinkedIn href 1 · Chat FAB 0 · Available tooltip 0.

Prior weeks:
- 25 Sep 2026: 82 pageviews / 52 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 4 / 2 persons.
- 21 Sep 2026: 159 pageviews / 73 persons (7d); Get in touch 2 · LinkedIn 2 · Chat 0; `/contact` 15 / 9 persons.
- 14 Sep 2026: 358 pageviews / 217 persons (7d); Get in touch 1 · LinkedIn 2 · Chat 0; `/contact` 19 / 5 persons.
- 7 Sep 2026: 686 pageviews / 470 persons (7d); Get in touch 4 · LinkedIn 4 · Chat 0; `/contact` 18 / 4 persons.
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 2 October 2026, CEST. Owner: Vicky. Cadence: Friday 09:12 CEST.
