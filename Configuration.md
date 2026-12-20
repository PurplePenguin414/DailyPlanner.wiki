All settings are in `.env`. Copy `.env.example` and edit it.

| Setting | What it does |
|---|---|
| `SESSION_SECRET` | Signs the login cookie. Use a long random value, for example `openssl rand -hex 32`. |
| `DEFAULT_USERNAME`, `DEFAULT_PASSWORD` | Used only on the very first start, to create the one user. |
| `APP_URL` | The public address of the app. It builds the Google OAuth redirect address (`/api/google/callback`) and the calendar subscription address shown in Settings. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | From your own Google Cloud project. Only needed for Google Calendar sync. |
| `MEDTRACKER_API_URL` | Address of the health tracker, as seen from this container: its container name and internal port, not the host-mapped port. |
| `MEDTRACKER_API_KEY` | Must match `APPT_API_KEY` in the health tracker's own `.env`. |
| `ICAL_FEED_KEY` | Protects the calendar feed. Generate with `openssl rand -hex 32`. |
| `WIDGET_API_KEY` | Protects both iOS widget endpoints. Generate with `openssl rand -hex 32`. |
| `DISCORD_JOBS_WEBHOOK_URL` | Optional. Discord webhook for job and call pings. Blank turns pings off. |
| `JOBS_TIMEZONE` | Time zone for "today" in the Jobs tab and for the 8:00 AM ping run. Default `America/Detroit`. |
| `PORT` | Port inside the container. Default 3000. |

## A key the code reads that `.env.example` does not list

`DASHBOARD_API_KEY` protects the tasks API that a companion dashboard uses (`/api/external/tasks`). If it is not set, that API answers with a 503. Add it to your `.env` yourself and set the same value in the dashboard app.

## Things to change for your own use

- `TZ` in the `Dockerfile` and `JOBS_TIMEZONE` in `.env`
- The two iOS widget scripts in `ios-widget/` have the app address near the top (`BASE` or `WIDGET_URL`, and `APP_URL`) and a `PASTE_YOUR_WIDGET_API_KEY_HERE` placeholder. Edit both before pasting into Scriptable.
- Calendar event IDs in the iCal feed end with a fixed hostname inside the code (`routes/ical.js`). Change it to your own if you want IDs to match your address.
- The iCal feed declares the US Eastern time zone (`America/New_York`) for timed events.
