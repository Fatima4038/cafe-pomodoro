# Cafe Pomodoro ☕

A cafe-themed Pomodoro timer — order a drink, brew a focus session,
take your break, all on a receipt ticket in a little illustrated cafe.
No frameworks, no build step.

**Live demo:** [fatima4038.github.io/cafe-pomodoro](https://fatima4038.github.io/cafe-pomodoro/)

<!-- TODO: add a screenshot here, e.g. ![Cafe Pomodoro](screenshot.png) -->

## What it does

- Choose your "drink" (iced latte, matcha, cappuccino and more)
- Pick a size — Tall (25 min), Grande (45), Venti (60), a custom
  length (1–180 min), or Unlimited
- Label what you're working on; it shows on your ticket and in stats
- **Proper Pomodoro cycle** — 5-minute break after each focus,
  15-minute long break after every 4th, with cycle dots (●●○○) and a
  skip-break option
- **Countdown in the tab title** and a **browser notification** when
  a session or break finishes, so it works from another tab
- **Space bar** pauses/resumes while brewing
- **Sip stats** — focus minutes for the last 7 days as a bar chart,
  today's/this week's totals, and your full session history with
  task labels and dates
- Sound effects generated with the Web Audio API (no audio files),
  with a mute toggle
- **Cafe scenes** — switch the backdrop between Morning Counter,
  Cat Window, Sunset Tables, or the original Plain Paper; your
  choice is remembered

## How to run

Open `index.html` in any browser — no setup needed. Keep the
`assets/` folder next to it; that's where the scene backgrounds live.
(The main file used to be called `cafe-pomodoro (1).html`; it's
`index.html` now so GitHub Pages serves it directly.)

## Design decisions I can talk about

- **Timestamp-based timer.** The first version subtracted 1 second on
  every `setInterval` tick, so a sleeping tab or throttled timers
  made sessions run long. Now the timer stores an end timestamp and
  derives the remaining time from `Date.now()` — it can't drift, and
  pause/resume just shifts the end time.
- **Breaks are part of the technique.** A Pomodoro timer without
  breaks is just a countdown, so the cycle (4 focuses → long break)
  is built into the flow, not left to willpower.
- **Only focus counts as focus.** Cancelled sessions still log the
  minutes you actually worked, but breaks are never logged as focus
  time in the stats.
- **Escaping user input.** Task labels are HTML-escaped before being
  rendered in the stats list — the old version inserted them raw,
  which was a stored-XSS hole (even if only against yourself).
- **Old stats carry over.** History uses the same localStorage key as
  the first version, and entries without the new fields are treated
  as focus sessions, so upgrading loses nothing.
- **Embedded drink art, file-based scenes.** Drink illustrations are
  base64 data URIs inside the HTML, so the ticket works anywhere.
  The full-screen scene backgrounds are separate optimized JPGs in
  `assets/` instead — embedding three photos would have bloated the
  HTML by megabytes, and separate files let the browser cache them.

## Built with

- HTML, CSS, vanilla JavaScript
- IBM Plex Mono, Caveat & Archivo Black from Google Fonts
- Web Audio API for sound, Notification API for alerts
- localStorage for session history and scene choice

## Credits

Background scene artwork was found via Pinterest and belongs to its
original artists — it's used here for a personal, non-commercial
project only. All credit to the artists; happy to remove or credit
by name on request.

## About

Made by **Fatima Maqsood** — Computer Engineering student at the
University of Sharjah.
