# Habit Quest 🌙

A gamified daily habit tracker built with React (via CDN) in a single
HTML file. No installs, no build step — open `index.html` and start
your quest.

**Live demo:** [fatima4038.github.io/habit-quest](https://fatima4038.github.io/habit-quest/)

<!-- TODO: add a screenshot here, e.g. ![Habit Quest](screenshot.png) -->

## Features

- **Daily habits vs one-off tasks** — habits repeat every day; one-offs
  are just for today
- **XP by difficulty** — Easy +10, Medium +20, Hard +35
- **Levels** — Level 1 → 2 takes 100 XP, and each level costs 50 XP
  more than the last, with a progress bar to the next level and titles
  from Novice 🌱 to Legend 👑
- **Streaks** — a day counts when all your daily habits are done;
  each habit also shows its own completion count and streak
- **Last 7 days chart** — XP earned per day this week
- **Categories** — Deen 🌙, Health 💪, Study 📚, Life ✨, with filters
- **Add / edit / delete** tasks, quote of the day, celebration popups
- **Accessible** — real buttons, `aria-pressed`, labelled progress
  bars, visible keyboard focus, reduced-motion support
- **Persistent** — everything is saved in your browser's localStorage;
  data from the first version is migrated automatically

## How XP, levels and streaks work

- Every completion is stored as `{ date: { habitId: xpAwarded } }`.
  **Total XP is calculated by summing those completions** — it is
  never stored as a separate counter, so it can't drift or
  double-count.
- Storing the XP awarded (instead of just "done") means editing a
  habit's difficulty later doesn't rewrite XP you already earned.
- Level thresholds are cumulative: reaching level *n* takes
  `50 × n × (n − 1)` XP (100, 300, 600, 1000, …).
- A "quest day" (all daily habits done) is stored in a set of dates.
  The streak is counted backwards from today/yesterday, so toggling a
  habit off and on can never inflate it.
- Dates use **local time**, so the day rolls over at your midnight,
  not UTC midnight.

## Design decisions I can talk about

- **One source of truth.** The first version kept a separate `totalXP`
  counter and added today's XP on top for display — double-counting
  it. Deriving totals from the completion history removed a whole
  class of bugs.
- **Derived streaks, not counters.** The old streak was `streak + 1`
  whenever the last task was ticked, so unticking and re-ticking
  farmed it. A set of quest days makes that impossible by design.
- **Habits are templates, days are records.** Custom tasks used to be
  saved inside one day's list and vanished overnight. Now daily
  habits live in their own list; each day only records what was done.
- **Pure logic, separate from UI.** Date/XP/level/streak functions sit
  in their own script with no React, so they can be read and tested
  without rendering anything.
- **Migration over data loss.** Upgrading reads the old storage keys
  and rebuilds history, XP and streak instead of starting from zero.

## Built with

- React 18 + Babel Standalone (CDN, JSX in the browser)
- Vanilla CSS (inline styles)
- localStorage for persistence

## Run it

Open `index.html` in any browser, or use the live demo above.

## About

Made by **Fatima Maqsood** — Computer Engineering student at the
University of Sharjah. Built as a personal productivity tool and a
hands-on frontend project.
