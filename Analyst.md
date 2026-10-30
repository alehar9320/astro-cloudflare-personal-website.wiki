# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 30 Oct 2026 CEST, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **4 pageviews**, **2 persons**. Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 0 views.

Second near-empty week in a row (23 Oct: 4 / 4). One visitor on 23 Oct went `/` then `/biography/` then `/work/ifs-design-system/`, yet no `$autocapture` click was logged, and prod has logged none since 12 Oct. Pageviews and web vitals still arrive (last 28 Oct), so click tracking looks broken on prod even if traffic is also low. Named hire events still do not fire.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 4 | 229 |
| Unique persons | 2 | 92 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 23–30 Oct 2026 CEST (rolling, to 09:12).

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts are `$autocapture` only (elements chain for Get in touch, Chat and Available; LinkedIn href or `$external_click_url` for LinkedIn). Custom event `Contact card — Get in touch / LinkedIn hire` last fired 9 Oct.

Prod pageviews (CEST): 23 Oct 17:24 `/`, `/biography/`, `/work/ifs-design-system/` (one person, direct) · 28 Oct 09:07 `/` (direct). No other days. Last prod `$autocapture` 12 Oct, last `$pageleave` 20 Oct, last `$web_vitals` 28 Oct. Preview host `d479d2f5-me.alehar.workers.dev` logs about one `/` pageview a day (excluded).

Prior weeks:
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

Last updated: 30 October 2026, CEST. Owner: Vicky. Cadence: Friday 09:12 CEST.
