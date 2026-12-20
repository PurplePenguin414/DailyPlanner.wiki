Recurring events are separate from the weekly blocks. You create one from the **Repeats** field when adding an entry.

## Patterns

- **Daily**, **Weekly**, **Monthly** and **Yearly**, each with an "every N" interval
- **Monthly:** same day each month (the 15th), or a weekday pattern (third Wednesday)
- **Yearly:** same date each year, or a weekday pattern in a chosen month (first Monday of September)
- Weekday patterns offer First, Second, Third, Fourth or Last
- **Repeat until** is optional. An on-call week is a start date, a daily repeat and an end date.

If a month does not have the requested day, the occurrence lands on that month's last day (a 31st becomes the 28th in February). A weekday pattern that does not exist in a month, such as a fifth Monday, skips that month.

## How it is stored

A series is a row in `recurring_series`. The app creates one real entry per occurrence, up to three years ahead (or up to the end date), marked as recurring. Saving the series regenerates them.

## Editing

- **Edit just this occurrence** turns that one occurrence into a normal entry and registers its date as an exception, so editing the series later does not recreate it next to it.
- **Delete entire series** is a button on the entry when you open any occurrence, and also in the recurring events list in Settings. It removes past and future occurrences.
- Deleting a single occurrence also registers an exception.

## Why there is an exceptions table

Before it existed, detaching or deleting one occurrence did not exclude that date permanently. Editing the series afterwards regenerated it and produced a duplicate right next to it. The `recurring_exceptions` table fixes that, in the same spirit as a calendar's "this event only" versus "all events".
