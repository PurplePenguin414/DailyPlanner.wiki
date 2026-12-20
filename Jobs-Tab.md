A job-search tracker inside the planner. It adds two tables, `jobs` and `job_calls`, and changes nothing else.

## Jobs

Fields: company (required), role, status, applied on, apply by (for saved jobs), posting link, pay range, found on, company notes, notes, why it ended, and a follow-up date with an optional time.

- **Status:** saved, applied, interviewing, waiting, offer, rejected, withdrawn.
- Setting a status other than saved fills in today's date as the applied date if none is set.
- Follow-up quick chips: +3 days, +1 week, +2 weeks.
- A follow-up only counts for applied, interviewing, waiting and offer jobs.
- Filters: **Open** (default), **Needs follow-up** (due today or earlier), **Closed**, **All**, **Calls**. A search box filters the list.
- Overdue follow-ups are marked, and jobs with a ping turned on show a bell.

## Calls

The **Calls** filter inside the same tab. Fields: contact name (required), company, phone, email, call date and optional time, what was said, next step with a date and optional time, a done flag, an optional ping, and an optional link to a job. A job's own page lists the calls linked to it.

## Where dated items show up

- Day, Week and Month views
- The Today widget: follow-ups due, apply-by today, call next steps due, and calls today
- The calendar feed: follow-ups ("Follow up: Company"), apply-by dates, scheduled calls, and call next steps. Timed ones appear at their time.
- The Recent Jobs widget

## Discord pings (optional, opt-in)

- Nothing pings unless **ping** is ticked on that job or call.
- The check runs once at start-up and then every day at 8:00 AM in `JOBS_TIMEZONE`.
- A job pings once, on its follow-up date, only for applied, interviewing, waiting and offer. A call pings on its next-step date if the step is not done.
- An item is marked as sent only after Discord accepts the message, so a failed send is tried again on the next run.
- Overdue items are not pinged again.
- Set `DISCORD_JOBS_WEBHOOK_URL` to a dedicated channel's webhook.
