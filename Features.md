
## Views

The top bar has four tabs: **Day**, **Week**, **Month** and **Jobs**.

- **Day:** a timeline from 5:00 AM to 11:00 PM. Weekly blocks and that day's entries are merged and positioned by time; untimed items are listed below. Buttons: previous and next day, Today, **Edit This Week's Blocks**, **+ Add Entry**. A **Tasks** panel sits beside it.
- **Week:** seven days in columns with an all-day row, overlapping entries share a column in lanes, and previous and next move seven days.
- **Month:** a calendar grid with a dot per day. Click a day to open it in the Day view. On narrow screens event titles drop to dots; on large screens the grid widens and centers.
- **Jobs:** see [[Jobs Tab|Jobs-Tab]].

## Entries

- **Weekly blocks:** blocks for a specific week (work hours, commute). Each week is stored separately, so each one can be edited on its own. **Copy Last Week's Blocks** carries a typical week forward. Clicking a block lets you edit it or delete it for that one day.
- **One-off entries:** title, start and end time (optional), notes, color. An entry with no time shows as untimed.
- **Recurring events:** the **Repeats** field on an entry. See [[Recurring Events|Recurring-Events]].
- **Default length:** an entry or synced appointment with a start time and no end time is treated as one hour (timeline, iCal feed and appointment sync).

## Tasks

A checklist panel with a title, notes and done. There is no due date and no priority. Open tasks sort oldest first; done tasks go in a collapsed section, most recent first. A companion app can read and change the same tasks through a key-protected API (see [[Integrations]]).

## Settings (the gear icon)

- Connect or disconnect Google Calendar, and Sync Now
- Sync Now for the health tracker's appointments
- Color per appointment type: Therapy / EMDR, Dietitian, Doctor, Other
- The recurring events list
- The calendar subscription address, with a Copy button
- Change Password (new password must be at least 8 characters)

## Look

- Dark mode toggle in the header
- Installable as a home-screen app (web manifest and icons)

## Pop-ups

The Jobs tab uses inline errors and has no browser pop-ups. Other parts of the app still use browser `alert` and `confirm` dialogs, for example when deleting an entry or a recurring series, copying last week's blocks, or after a sync.
