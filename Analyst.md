# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 23 Oct 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **4 pageviews**, **4 persons**, all on `/`. Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 0 views.

Production traffic has nearly stopped. The prior week (9–16 Oct) had 132 pageviews and 11 `/contact` views, and the last busy day was 12 Oct (62 pageviews). Since 16 Oct prod logs about one pageview a day, while preview Workers still send events, so check whether this is a real drop or a prod tracking break before reading any ranking. Named hire events still do not fire.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 4 | 270 |
| Unique persons | 4 | 117 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 16–23 Oct 2026 CEST.

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts are `$autocapture` only (elements chain for Get in touch, Chat and Available; LinkedIn href or `$external_click_url` for LinkedIn).

Prod daily pageviews (CEST): 12 Oct 62 · 13 Oct 5 · 14 Oct 10 · 15 Oct 6 · 16–17 Oct 0 · 18 Oct 1 · 19 Oct 0 · 20 Oct 1 · 21 Oct 0 · 22 Oct 2. No prod `$autocapture` or `$web_vitals` since 13 Oct. Prod still loads the PostHog script (key and EU host unchanged, checked 23 Oct). Preview hosts logged autocapture on 20 Oct.

Top paths (7d): `/` 4 (4 persons). No other path.

The 16 Oct run did not publish; that week is backfilled below from a 9–16 Oct window.

Prior weeks:
- 16 Oct 2026: 132 pageviews / 35 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 6 (loose match on chat elements); `/contact` 11 / 5 persons. Top paths `/` 32 · `/whats-new/` 27 · `/work/` 17 · `/okr/` 15 · `/biography/` 15.
- 9 Oct 2026: 80 pageviews / 51 persons (7d); Get in touch 3 · LinkedIn 3 · Chat 1; `/contact` 3 / 3 persons.
- 2 Oct 2026: 49 pageviews / 30 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 2 / 2 persons.
- 25 Sep 2026: 82 pageviews / 52 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 4 / 2 persons.
- 21 Sep 2026: 159 pageviews / 73 persons (7d); Get in touch 2 · LinkedIn 2 · Chat 0; `/contact` 15 / 9 persons.
- 14 Sep 2026: 358 pageviews / 217 persons (7d); Get in touch 1 · LinkedIn 2 · Chat 0; `/contact` 19 / 5 persons.
- 7 Sep 2026: 686 pageviews / 470 persons (7d); Get in touch 4 · LinkedIn 4 · Chat 0; `/contact` 18 / 4 persons.
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 23 October 2026, CEST. Owner: Vicky. Cadence: Friday 09:12 CEST.
