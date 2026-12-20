# Recurring Events

Recurring events are separate from the per-week manual blocks.

## Patterns

- Weekly, monthly and yearly
- "Nth weekday" patterns, such as the third Wednesday of the month, or the first Monday of September
- A **repeat until** end date, which also covers date-range needs. An on-call week is just a start date, a daily repeat and an end date.

## Editing a series

- Edit one occurrence ("this event only") or the whole series ("all events"), the same idea as Google Calendar.
- When viewing any occurrence there is a direct **Delete entire series** button, not only a setting buried in Settings.

## How exceptions work

Detaching or deleting a single occurrence writes a row to an **exceptions table**. Without it, editing the series later regenerated the removed date and produced a duplicate right next to the edited one. The exceptions table permanently excludes that date.
