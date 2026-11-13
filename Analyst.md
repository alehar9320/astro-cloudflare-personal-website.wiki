# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 13 Nov 2026 CET, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **4 pageviews**, **4 persons** (prior week 107 / 100). Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 1 view / 1 person.

Prod is near-empty again, and the 4 views look automated: all on 9 Nov 09:12 CET within 34 seconds, one each on `/`, `/work/`, `/biography/`, `/contact/`, from four different countries, with no clicks, no `$pageleave` and no web vitals. No real visitor this week. `$autocapture` is not firing (last event 4 Nov). Named hire events still do not fire.

| | 7d | Prior 7d | 30d |
| --- | ---: | ---: | ---: |
| Pageviews | 4 | 107 | 135 |
| Unique persons | 4 | 100 | 112 |
| Get in touch / LinkedIn / Chat | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| `/contact` views / persons | 1 / 1 | 12 / 12 | 15 / 15 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 6 Nov 09:21 – 13 Nov 09:21 CET (rolling); prior 7d = 30 Oct – 6 Nov; 30d = rolling to 13 Nov 09:21.

Expected named events (still not in the project taxonomy, zero events in 30d): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts fall back to `$autocapture` (Get in touch, Chat and Available elements chain; LinkedIn href or `$external_click_url`). 7d `$autocapture`: 0. Last prod `$autocapture` 4 Nov, last `$pageleave` 4 Nov, last `$web_vitals` 2 Nov. Custom event `Contact card — Get in touch / LinkedIn hire` last fired 9 Oct.

7d pageviews (CET): 9 Nov 09:12:11–09:12:45, four persons (Chrome; KM, LV, MG, NL country codes), one page each. No other days. 30d: 135 pageviews / 112 persons, `/contact` 15 / 15.

Prior weeks:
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

Last updated: 13 November 2026, CET. Owner: Vicky · Analyst. Cadence: Friday 09:12 CET.
