# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 6 Nov 2026 CET, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **107 pageviews**, **100 persons**. Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 12 views / 12 persons.

Numbers rebounded after two near-empty weeks, but almost all of it is a 2 Nov crawl spike (101 / 99, including `/this-page-does-not-exist` and broken `/assets/portrait.png…` paths). One real visitor on 4 Nov left five nav `$autocapture` clicks (Work → Biography → What's New → Contact → Home) — first prod autocapture since 12 Oct. Named hire events still do not fire.

| | 7d | 30d |
| --- | ---: | ---: |
| Pageviews | 107 | 256 |
| Unique persons | 100 | 147 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 30 Oct – 6 Nov 2026 CET (rolling, to 09:21).

Expected named events (not in taxonomy as of this snapshot): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts are `$autocapture` only (elements chain for Get in touch, Chat and Available; LinkedIn href or `$external_click_url` for LinkedIn). Custom event `Contact card — Get in touch / LinkedIn hire` last fired 9 Oct.

Prod pageviews (CET): 2 Nov ~08:02–09:xx crawl across `/`, `/work/`, `/whats-new/`, `/okr/`, `/contact/`, `/this-page-does-not-exist`, broken portrait assets (~101 views / 99 persons, 0 autocapture) · 4 Nov 21:41 one person `/` → `/work/` → `/biography/` → `/whats-new/` → `/contact/` (5 nav `$autocapture`). No other days this week. Last prod `$autocapture` 4 Nov, last `$pageleave` 4 Nov, last `$web_vitals` 2 Nov. Top paths (7d): `/` 15 · `/whats-new/` 13 · `/this-page-does-not-exist` 13 · `/okr/` 12 · `/work/` 12 · `/contact/` 12.

Prior weeks:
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

Last updated: 6 November 2026, CET. Owner: Vicky · Analyst. Cadence: Friday 09:12 CET.
