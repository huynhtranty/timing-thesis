# timing-thesis

A lightweight, single-file countdown page for the HCMUS graduation thesis defense (Batch 2, academic year 2025–2026).

**Live demo:** https://huynhtranty.github.io/timing-thesis/

## Features

- **Live countdown** — days, hours, minutes, and seconds remaining until the main defense date.
- **Upcoming milestones** — highlighted cards for critical deadlines, with adaptive color warnings as the date approaches.
- **Full timeline** — all 23 milestones for Batch 2 with status tags (`done`, `today`, `N days left`).
- **Rotating quotes** — a small motivational footer that cycles every 20 seconds.
- **Embedded faculty news** — the HCMUS Faculty of IT announcements page is embedded directly via iframe, with a fallback link if the source blocks framing.

## Tech stack

Pure HTML, CSS, and vanilla JavaScript. No build step, no dependencies, no framework. The entire app lives in [index.html](index.html).

## Deployment

Hosted on GitHub Pages from the `main` branch (root). Any push to `main` is automatically published within ~1 minute.

To deploy your own fork:

1. Fork or clone this repository.
2. Go to **Settings → Pages**.
3. Set **Source** to *Deploy from a branch*, **Branch** to `main`, folder to `/ (root)`, then save.
4. Visit `https://<your-username>.github.io/<repo>/`.

## Customization

All schedule data and configuration live at the top of the `<script>` block in [index.html](index.html):

- `PRIMARY_DATE` — the main countdown target. Default: `2026-07-27` (start of TTDATN defense window). Change it if you are doing KLTN or TTTN, or if your batch's date is different.
- `milestones` — the array driving both the "upcoming" cards and the timeline list. Edit `date`, `note`, or `highlight` flags as needed.
- `quotes` — the rotating quote pool.

## License

MIT.
