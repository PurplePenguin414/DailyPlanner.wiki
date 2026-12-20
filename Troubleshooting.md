# Troubleshooting

These are real problems hit while building and deploying the app.

## A new feature does not appear after deploying

Almost always cached JS or CSS. Bump the `?v=N` on the changed files and hard-refresh.

## Container crash-loops after an update

A schema migration ran an index creation before the column rename it depended on. That would have crash-looped against a live database. It was caught by simulating the old production schema in a disposable test environment before shipping. Do the same for any migration: copy the real schema, run the new code against it, and only then deploy.

## Google or health-tracker sync fails with a SQL error

SQLite's `ON CONFLICT` does not match a **partial** unique index unless the same `WHERE` condition is repeated in the conflict target. Without it, every upsert fails.

## Changing an appointment color and re-syncing does nothing

The sync's upsert never included `color` in its `SET` clause, so it silently kept the old value. Fixed by including it.

## Calendar app rejects or mangles the iCal feed

Line endings were inconsistent (CRLF). The feed is now validated by parsing it with an independent iCalendar library rather than by eye.

## Duplicate occurrence after editing a recurring series

See [[Recurring Events|Recurring-Events]]: the exceptions table is what prevents it.

## Duplicate API routes

An old inline block of task routes duplicated the real router file. Check for duplicate route registration when an endpoint behaves differently than expected.

## Apps cannot reach each other after a rebuild

A one-off `docker network connect` is undone when the container is recreated. Use an override file so the shared network is part of the compose setup.

## Status bar looks like it overlaps the app on iOS

This turned out to be an unrelated system indicator, not an app bug. Check a plain page before debugging layout.
