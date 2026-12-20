
These are decisions recorded while the app was built, in the order they came up.

## Jobs live in this app
A standalone job tracker was built and tested, then shelved. The decision was to put job search in a tab here instead of running another app. The test for any companion tab was: when you type something in, do you get something back?

## The Tasks panel is minimal
It holds a title, notes and done. The code comment says it is deliberately small and has no due date or priority.

## Google Calendar sync is read-only and manual
Read-only, started with a **Sync Now** button. It was added after the base app was working; the Calendar API itself is free, and the Google Cloud setup was the deferred work.

## Separate keys
The calendar feed, the widgets, the tasks API and the health-tracker API each have their own key. The feed has its own key because calendar apps poll it with no login.

## Appointment sync uses a read-only key
No OAuth is needed between the two apps because both run on the same server.

## Recurring events use an exceptions table
So that "this event only" and "all events" behave separately, as in a calendar app.

## One-hour default length
Changed from 30 minutes to one hour, applied wherever a length is assumed.

## Not opened daily
The planner's own screens are not reliably opened every day. Items with dates are therefore pushed out through the calendar feed, the widgets and optional pings rather than relying on a visit.
