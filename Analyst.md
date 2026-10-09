# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 9 Oct 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **80 pageviews**, **51 persons**. Get in touch 3 · LinkedIn 3 · Chat 1. `/contact` 3 views / 3 persons.

Traffic recovered from 2 Oct (49 / 30), led by `/whats-new/` and `/okr/`. Chat logged its first click (one tap into the chat input), still below Get in touch and LinkedIn. Named hire events still do not fire, so ranking rests on autocapture only.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 80 | 483 |
| Unique persons | 51 | 274 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 2–9 Oct 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click table above is `$autocapture` only (`$el_text` for Get in touch; `$external_click_url` for LinkedIn).

Top paths (7d): `/` 25 · `/whats-new/` 20 · `/okr/` 10 · `/work/` 8 · `/biography/` 5 · `/work/ifs-design-system/` 3 · `/contact/` 3 (3 persons).

Autocapture (7d): Get in touch 3 · LinkedIn href 3 · Chat 1 (click on `#chat-input`) · Available tooltip 0.

Prior weeks:
- 2 Oct 2026: 49 pageviews / 30 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 2 / 2 persons.
- 25 Sep 2026: 82 pageviews / 52 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 4 / 2 persons.
- 21 Sep 2026: 159 pageviews / 73 persons (7d); Get in touch 2 · LinkedIn 2 · Chat 0; `/contact` 15 / 9 persons.
- 14 Sep 2026: 358 pageviews / 217 persons (7d); Get in touch 1 · LinkedIn 2 · Chat 0; `/contact` 19 / 5 persons.
- 7 Sep 2026: 686 pageviews / 470 persons (7d); Get in touch 4 · LinkedIn 4 · Chat 0; `/contact` 18 / 4 persons.
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 9 October 2026, CEST. Owner: Vicky. Cadence: Friday 09:12 CEST.
