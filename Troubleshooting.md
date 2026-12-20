These are problems that were actually hit while building and deploying the app.

## A new feature does not appear after deploying
Cached JS or CSS. Bump the `?v=N` on the changed files and hard-refresh.

## The container will not start: network not found
The compose file lists `apps-net` as an external network. Create it once with `docker network create apps-net`.

## Container crash-loops after an update
A schema migration once ran an index creation before the column rename it depended on. It would have crash-looped against the live database. It was caught by simulating the old production schema in a disposable test before shipping. For any migration, copy the real schema, run the new code against it, and only then deploy.

## Sync fails with a SQL error
SQLite's `ON CONFLICT` does not match a partial unique index unless the same `WHERE` is repeated in the conflict target. The sync upserts include it.

## Changing an appointment color and syncing does nothing
The upsert's `SET` clause did not include `color`, so the old value stayed. It is included now.

## The calendar app rejects the feed
Line endings were inconsistent. The feed is built with CRLF and was checked by parsing it with an independent iCalendar library.

## A duplicate appears after editing a recurring series
See [[Recurring Events|Recurring-Events]]; the exceptions table prevents it.

## A task route behaves oddly
An older inline block of `/api/external/tasks` routes once duplicated the real router file. If an endpoint answers differently than expected, check for a route registered twice.

## You are logged out after the container restarts
Sessions are kept in memory (no session store is configured), so a restart ends them. Log in again.

## The Tasks API answers 503
`DASHBOARD_API_KEY` is not set. See [[Configuration]].

## The iOS status bar looks like it overlaps the app
It turned out to be an unrelated system indicator, not an app bug.
