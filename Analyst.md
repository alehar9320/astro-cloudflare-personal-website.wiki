# Analyst

Weekly production PostHog snapshot. Not a roadmap. Not tickets.

## Exec summary

As of 18 Dec 2026 CET, last 7d on [`me.alehar.workers.dev`](https://me.alehar.workers.dev/): **8 pageviews**, **1 person** (prior week 4 / 4). Get in touch 0 · LinkedIn 0 · Chat 0. `/contact` 1 view / 1 person.

No real visitor this week. All eight views are one 15-second session on 17 Dec 22:42 CET: Chrome on Linux, referred from github.com, clicking straight through the nav (Work, Biography, What's New, Contact, Home) and toggling the theme. No hire click. The Contact nav link it clicked carries `data-hire-event="hire_cta_click"`, yet no named hire event arrived, so named events still do not fire and clicks stay on the `$autocapture` fallback.

| | 7d | Prior 7d | 30d |
| --- | ---: | ---: | ---: |
| Pageviews | 8 | 4 | 33 |
| Unique persons | 1 | 4 | 19 |
| Get in touch / LinkedIn / Chat | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| `/contact` views / persons | 1 / 1 | 0 / 0 | 3 / 3 |

## Hard locks

- Production host only. Preview Workers and localhost are out.
- No tickets or parallel queue from this page. Product work stays on [issue #617](https://github.com/alehar9320/astro-cloudflare-personal-website/issues/617).
- Brand: hire LinkedIn only, no email/CV, overlay `69ca717`, stay off `#800`.

<details>
<summary>Query notes and prior weeks</summary>

Source: PostHog EU project 171414. Host filter: `me.alehar.workers.dev`. Window: 7d = 11 Dec 08:53 – 18 Dec 08:53 CET (rolling); prior 7d = 4 Dec – 11 Dec; 30d rolling to 18 Dec 08:53 CET. Preview host `d479d2f5-me.alehar.workers.dev` excluded (no preview pageviews since 24 Nov).

Expected named events (still not in the project taxonomy, zero events on any host in 60d): `hire_cta_click`, `contact_page_view`, `cv_download`, `linkedin_click`, `chat_opened`, `chat_message_sent`. Click counts fall back to `$autocapture` (Get in touch, Chat and Available elements chain; LinkedIn href or `$external_click_url`).

Instrumentation note: live `/contact/` markup carries `data-hire-event="hire_cta_click"` and `data-hire-event="linkedin_click"`, and the Contact nav link carries `data-hire-event="hire_cta_click"` with `data-hire-surface="nav"`. Prod `$autocapture` recorded clicks on that Contact nav link on 4 Nov, 19 Nov and 17 Dec 22:42 CET, but no `hire_cta_click` event was ingested for any of them. The attributes are present; the named event is not sent or not captured. No LinkedIn-href click on prod in 30d. Custom event `Contact card — Get in touch / LinkedIn hire` last fired 9 Oct.

7d session (CET, 17 Dec, one person, SE, Chrome 159 on Linux, 1480 px wide, referrer github.com): 22:42:47 `/`; 22:42:48 `/` again; clicks on the site title, theme toggle twice; 22:42:55 `/work/`; 22:42:56 `/biography/`; 22:42:58 `/whats-new/`; 22:42:59 `/contact/`; 22:43:00 `/`; 22:43:02 `/`. Eight pageviews, nine autocaptures, all nav or theme, no hire CTA.

Prior 7d (4–11 Dec): the four single-page US (Ashburn) hits on 4, 5, 6 and 7 Dec around 10:20–10:30 CET, one page per person, no clicks. No prod pageviews between 7 Dec 10:20 and 17 Dec 22:42 CET.

`/contact` last prod view 17 Dec 22:42 CET (previous 23 Nov 09:08 CET). The live `/contact/` page returns 200, links LinkedIn, and has no mailto.

Reconstructed windows from 11 Dec, same production filter:
- 27 Nov 2026 window (20–27 Nov): 4 pageviews / 4 persons; `/contact` 1 / 1; autocapture 0. The four views are 23 Nov 09:08 CET, 12 seconds apart, same Android Chrome user agent, different persons, `/`, `/work/`, `/contact/`, `/biography/`.
- 4 Dec 2026 window (27 Nov–4 Dec): 12 pageviews / 9 persons; `/contact` 0; autocapture 1 (Work nav). Includes 29 Nov IT session on `/`, `/cv`, `/resume` (`/cv` and `/resume` return 404) and the 2 Dec single-page homepage cluster.

Prior weeks:
- 18 Dec 2026: 8 pageviews / 1 person (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 1 / 1; 30d 33 / 19. One automated-looking nav walk on 17 Dec that reached `/contact`; no hire click.
- 11 Dec 2026: 4 pageviews / 4 persons (7d); Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 0 / 0; 30d 37 / 30. Four crawler-like US views, no clicks.
- 4 Dec 2026 (reconstructed): 12 pageviews / 9 persons; Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 0 / 0.
- 27 Nov 2026 (reconstructed): 4 pageviews / 4 persons; Get in touch 0 · LinkedIn 0 · Chat 0; `/contact` 1 / 1.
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

Last updated: 18 December 2026, CET. Owner: Vicky · Analyst. Cadence: Friday 09:00 CET.
