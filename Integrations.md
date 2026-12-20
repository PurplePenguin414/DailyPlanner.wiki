
Every integration uses its own key, so one key leaking does not expose the others.

# Google Calendar (read-only)

OAuth-based, one way (Google to the planner), triggered by a manual **Syn
Each integration has its own key or login, set in `.env` (see [[Configuration]]).

## Google Calendar (read-only)

- Connect from Settings. The app asks Google for the `calendar.readonly` permission only.
- **Sync Now** pulls a rolling 60-day window from your primary calendar into the planner as entries marked as Google events. Nothing is written back to Google.
- Tokens are stored in the `google_calendar_auth` table (one row).
- **Disconnect** deletes the stored tokens and removes the synced Google entries from the planner. Your real Google Calendar is untouched.
- You need your own Google Cloud project. The redirect address to register is your `APP_URL` followed by `/api/google/callback`.

## Health tracker appointments

**Sync Now** in Settings calls the health tracker's `/api/external/appointments` with `MEDTRACKER_API_KEY` and stores each appointment as an entry. The title is the appointment type plus the provider name (for example "Doctor — Name"), the location goes into the notes, and the end time is the start plus one hour. Appointments are matched by an ID, so syncing again updates them instead of duplicating them. Colors come from the four appointment-type colors in Settings.

The two containers must be on the same Docker network (`apps-net` in the compose file).

## Calendar subscription (iCal feed)

- Address: `/api/ical/feed.ics?key=` followed by `ICAL_FEED_KEY`. Settings shows the full address with a Copy button.
- No login is used because calendar apps poll it directly. Anyone with the address can read the feed, so treat it like a password.
- It covers from 30 days back to 180 days ahead and asks clients to refresh every hour.
- It includes one-off and synced entries, recurring occurrences, weekly blocks, and the dated items from the Jobs tab (follow-ups, apply-by dates, calls, call next steps).
- Timed events are written in US Eastern time with a time-zone definition; untimed ones are all-day events.

## Tasks API

Routes under `/api/external/tasks` (list, create, edit, mark done, delete), protected by `DASHBOARD_API_KEY`. A companion dashboard uses it to show and change the same tasks.

## iOS widgets (Scriptable)

- `ios-widget/DailyPlannerWidget.js`: today's schedule in small, medium and large sizes from one script. It reads `/api/widget/today`, which merges weekly blocks, entries and the dated job items for today, sorted by time.
- `ios-widget/JobSearchWidget.js`: recent open jobs. It reads `/api/jobs/widget/recent`, which returns the number of open jobs, how many follow-ups are due, and up to six open jobs.
- Both use `WIDGET_API_KEY` and are read-only.

## Discord

Opt-in pings for jobs and calls only. See [[Jobs Tab|Jobs-Tab]].
c Now** button. It was deliberately added after the base app proved itself; the Google Calendar API is free, but the Cloud Console and OAuth setup is the real work.

# Health tracker appointments

The planner pulls upcoming appointments from a companion health tracker over a **read-only API key**. No OAuth is needed because you control both apps. The two containers must share a Docker network (for example `apps-net`) so they can reach each other by container name. Synced appointments take their color from the per-type color settings.

# iCal feed

A combined feed of manual entries, Google-synced events, health-tracker appointments, weekly blocks, and dated job items, for subscribing in Apple or Google Calendar. It uses its own key rather than a login because calendar apps poll it directly. Phones refresh subscribed calendars on their own schedule, so new items can take a while to show.

# Tasks API (dashboard)

A key-protected API lets the dashboard both read and write the Tasks panel, keeping the two in sync both ways.

# iOS widgets

A Scriptable script shows today's schedule (weekly blocks and entries merged and sorted by time) in small, medium and large sizes. A second script shows recent jobs. Both read from key-protected, read-only endpoints.

# Discord

Job and call pings only. See [[Jobs Tab|Jobs-Tab]].
