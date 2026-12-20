# Design Decisions

## Why a Jobs tab instead of a job app

A standalone job tracker was built, tested and shelved. A tool you must remember to open gets abandoned; dated follow-ups in the planner you already look at do not. The rule used: a companion tab earns its place only if typing something in gets you something back.

## Why the Tasks panel is minimal

It only holds what the dashboard needs: title, notes, done. A fuller task manager is a different tool.

## Why Google Calendar sync is one-way and manual

Read-only avoids write-back conflicts, and a manual button keeps it predictable.

## Why every integration has its own key

The iCal feed, the widgets, the dashboard API and the health-tracker API each use a separate key, so any one can be rotated without breaking the rest.

## Why recurring events use an exceptions table

It mirrors how calendar apps treat "this event only" versus "all events", and it is the only approach that survived editing a series after detaching an occurrence.

## Why 1-hour default duration

Thirty minutes was too short for most real entries; the default is applied in one place so every view agrees.

## Not reliably opened daily

The planner's own screens are not necessarily opened every day, so anything that depends on a daily-open habit (such as the dashboard widgets and the phone calendar feed) reads from it instead of asking you to visit it.
