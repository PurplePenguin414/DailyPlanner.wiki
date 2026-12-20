# Integrations

Every integration uses its own key, so one key leaking does not expose the others.

## Google Calendar (read-only)

OAuth-based, one way (Google to the planner), triggered by a manual **Sync Now** button. It was deliberately added after the base app proved itself; the Google Calendar API is free, but the Cloud Console and OAuth setup is the real work.

## Health tracker appointments

The planner pulls upcoming appointments from a companion health tracker over a **read-only API key**. No OAuth is needed because you control both apps. The two containers must share a Docker network (for example `apps-net`) so they can reach each other by container name. Synced appointments take their color from the per-type color settings.

## iCal feed

A combined feed of manual entries, Google-synced events, health-tracker appointments, weekly blocks, and dated job items, for subscribing in Apple or Google Calendar. It uses its own key rather than a login because calendar apps poll it directly. Phones refresh subscribed calendars on their own schedule, so new items can take a while to show.

## Tasks API (dashboard)

A key-protected API lets the dashboard both read and write the Tasks panel, keeping the two in sync both ways.

## iOS widgets

A Scriptable script shows today's schedule (weekly blocks and entries merged and sorted by time) in small, medium and large sizes. A second script shows recent jobs. Both read from key-protected, read-only endpoints.

## Discord

Job and call pings only. See [[Jobs Tab|Jobs-Tab]].
