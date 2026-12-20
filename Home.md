# Daily Planner

A personal planner built around one idea: one place for your day, week and month that other apps can read from and write to.

It combines a day timeline, a week view and a month calendar with recurring events, a deliberately minimal to-do panel, and a job-search tracker. Everything with a date can be subscribed to from a phone calendar, and a small API lets companion apps (a dashboard, a health tracker, iOS widgets) pull from it.

## Pages

- [[Features]]
- [[Setup]]
- [[Configuration]]
- [[Integrations]]
- [[Recurring Events|Recurring-Events]]
- [[Jobs Tab|Jobs-Tab]]
- [[Updating]]
- [[Backups and Data|Backups-and-Data]]
- [[Troubleshooting]]
- [[Design Decisions|Design-Decisions]]
- [[Security]]

## At a glance

- Stack: Node.js, Express, SQLite (better-sqlite3), vanilla HTML/CSS/JS, Docker Compose
- No build step; the frontend is plain files in `public/`
- Single-user, password login
