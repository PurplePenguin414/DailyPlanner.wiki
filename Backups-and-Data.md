Everything is in one SQLite database, `data/planner.db` inside the mounted `data` folder. It runs in WAL mode, so there are also `-wal` and `-shm` files next to it while the app is running.

**Do not copy the live `.db` file.** Take a copy with SQLite's own online backup into a dated file, from cron, and back up that backups folder with your normal backup tool.

The `.gitignore` already excludes `.env` and the database files, so neither is committed.

Keep a copy of `.env` as well. It holds your session secret, the feed and API keys, and the Google credentials. It does not hold your login password hash: that is in the database.

## Tables

| Table | Holds |
|---|---|
| `users` | the login |
| `weekly_blocks` | blocks for a given week and day |
| `day_entries` | one-off, synced and recurring entries |
| `recurring_series`, `recurring_exceptions` | recurring definitions and excluded dates |
| `google_calendar_auth` | Google tokens |
| `app_settings` | appointment-type colors |
| `tasks` | the checklist |
| `jobs`, `job_calls` | the Jobs tab |
| `schema_meta` | migration markers |
