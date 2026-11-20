# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 20 Nov 2026 CET, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **17 pageviews**, **13 persons** (prior week 4 / 4). Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 2 views / 2 persons.

Still no clear real visitor. Six views on 14 Nov (`/whats-new/`, five US/NO persons, 03:35–06:19 CET) and six on 16 Nov (09:05 and 09:27 CET, US, one page per person) look like crawlers. One person from FI on 19 Nov 21:31 CET walked all five nav links in 10 seconds, sub-second apart, so also automated. `$autocapture` is back (4 nav clicks, all from that session), but none on a hire CTA. Named hire events still do not fire.

| | 7d | Prior 7d | 30d |
| --- | ---: | ---: | ---: |
| Pageviews | 17 | 4 | 134 |
| Unique persons | 13 | 4 | 121 |
| Get in touch / LinkedIn / Chat | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| `/contact` views / persons | 2 / 2 | 1 / 1 | 15 / 15 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 13 Nov 09:00 – 20 Nov 09:00 CET (rolling); prior 7d = 6 – 13 Nov; 30d rolling to 20 Nov.

Expected named events (still not in the project taxonomy, zero events in 30d): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts fall back to `$autocapture` (Get in touch, Chat and Available elements chain; LinkedIn href or `$external_click_url`). Last prod `$autocapture` 19 Nov 21:31 CET (previous 4 Nov). Custom event `Contact card — Get in touch / LinkedIn hire` last fired 9 Oct.

7d pageviews (CET): 14 Nov 03:35–06:19 (6, `/whats-new/`); 16 Nov 09:05–09:27 (6, US); 19 Nov 21:31 (5, one FI person). 7d `$autocapture`: 4 (nav clicks only, 19 Nov 21:31). 30d: 134 pageviews / 121 persons, `/contact` 15.

Prior weeks:
- 20 Nov 2026: 17 pageviews / 13 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 2 / 2; 30d 134 / 121. All crawler-like; `$autocapture` back for nav clicks only.
- 13 Nov 2026: 4 pageviews / 4 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 1 / 1; 30d 135 / 112. Four automated-looking views on 9 Nov, no clicks.
- 6 Nov 2026: 107 pageviews / 100 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 12 / 12 persons; 30d 256 / 147. Mostly a 2 Nov crawl spike; one real session 4 Nov (first `$autocapture` since 12 Oct).
- 30 Oct 2026: 4 pageviews / 2 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 0; 30d 229 / 92. Second near-empty week; `$autocapture` silent since 12 Oct.
- 23 Oct 2026: 4 pageviews / 4 persons (7d), all on `/`; Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 0.
- 16 Oct 2026: 132 pageviews / 35 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 6 (loose match on chat elements); `/contact` 11 / 5 persons. Top paths `/` 32 · `/whats-new/` 27 · `/work/` 17 · `/okr/` 15 · `/biography/` 15.
- 9 Oct 2026: 80 pageviews / 51 persons (7d); Get in touch 3 · LinkedIn 3 · Chat 1; `/contact` 3 / 3 persons.
- 2 Oct 2026: 49 pageviews / 30 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 2 / 2 persons.
- 25 Sep 2026: 82 pageviews / 52 persons (7d); Get in touch 1 · LinkedIn 1 · Chat 0; `/contact` 4 / 2 persons.
- 21 Sep 2026: 159 pageviews / 73 persons (7d); Get in touch 2 · LinkedIn 2 · Chat 0; `/contact` 15 / 9 persons.
- 14 Sep 2026: 358 pageviews / 217 persons (7d); Get in touch 1 · LinkedIn 2 · Chat 0; `/contact` 19 / 5 persons.
- 7 Sep 2026: 686 pageviews / 470 persons (7d); Get in touch 4 · LinkedIn 4 · Chat 0; `/contact` 18 / 4 persons.
- 1 Sep 2026: 753 pageviews / 495 persons (7d); Get in touch 5 · LinkedIn 5 · Chat 0; `/contact` 34 / 6 persons.

</details>

Last updated: 20 November 2026, CET. Owner: Vicky · Analyst. Cadence: Friday 09:00 CET.
