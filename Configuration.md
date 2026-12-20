# Configuration

All settings live in `.env`. Copy `.env.example` and see it for the full list. The ones that matter most:

| Setting | Purpose |
|---|---|
| `SESSION_SECRET` | Signs the login cookie. Use a long random value, for example `openssl rand -hex 32`. |
| Password hash | bcrypt hash of the login password. Escape each `$` as `$$` in `.env`. |
| `WIDGET_API_KEY` | Key for the iOS widget endpoints. Read-only. |
| `DASHBOARD_API_KEY` | Key a companion dashboard uses to read and write tasks. Must match the key set in that app. |
| `DISCORD_JOBS_WEBHOOK_URL` | Optional. Webhook for job and call pings; use a dedicated channel. |
| `JOBS_TIMEZONE` | Time zone for the 8:00 AM job pings. The default is `America/Detroit`; set your own. |
| iCal feed key | Protects the `.ics` feed (calendar apps poll it with no login, so it has its own key). |

Google Calendar sync needs OAuth credentials from your own Google Cloud project; see `.env.example` for the variable names.

## Time zone

Set `TZ` / the app's time-zone setting to your own zone. "Today" in the schedule, the widgets and the pings all depend on it.
