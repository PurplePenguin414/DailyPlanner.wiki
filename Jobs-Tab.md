# Jobs Tab

A job-search tracker that lives inside the planner instead of as its own app. A separate tracker would sit unused; inside the planner, follow-ups appear in the views you already open.

## Jobs

Per job: company, role, status (saved, applied, interviewing, waiting, offer, rejected, withdrawn), applied date, apply-by date, posting link, pay range, source, company notes, notes, why it ended, and an optional follow-up date and time with quick chips (+3 days, +1 week, +2 weeks, Clear).

Filters: Open, Needs follow-up, Closed, All, Calls. There is a search box. Delete is two-tap.

## Calls log

The **Calls** filter inside the Jobs tab (no extra tab). Per call: contact, company, phone, email, date, what was said, next step with a date and optional time, an optional ping, a done flag, and an optional link to a job (the call also appears inside that job).

## Where dated items show up

Follow-ups, apply-by dates and call next steps appear in the Day, Week and Month views, the Today widget, the iCal feed (as all-day events) and a Recent Jobs iOS widget.

## Discord pings

- Opt-in per item: nothing pings unless **Ping me on Discord** is ticked.
- Sent once, on the due date, at 8:00 AM in `JOBS_TIMEZONE`.
- An item is marked sent only after Discord accepts it, so a failed send retries.
- Overdue items are not re-pinged.
- Use a dedicated channel via `DISCORD_JOBS_WEBHOOK_URL`.
