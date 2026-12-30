# Cafe Pomodoro ☕

A cafe-themed Pomodoro timer in a single HTML file — order a drink,
brew a focus session, take your break. No frameworks, no build step.

**Live demo:** [cafe-pomodoro.netlify.app](https://cafe-pomodoro.netlify.app)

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

## How to run

Open `index.html` in any browser — no setup needed. (The main file
used to be called `cafe-pomodoro (1).html`; it's `index.html` now so
GitHub Pages / Netlify serve it directly.)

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
- **Single file, embedded images.** Drink illustrations are base64
  data URIs inside the HTML, so the whole app is one file you can
  open anywhere. Trade-off: the file is ~500 KB.

## Built with

- HTML, CSS, vanilla JavaScript (single file)
- IBM Plex Mono, Caveat & Archivo Black from Google Fonts
- Web Audio API for sound, Notification API for alerts
- localStorage for session history

## About

Made by **Fatima Maqsood** — Computer Engineering student at the
University of Sharjah.
