---
title: Clubs
layout: default
nav_order: 3
---
# Clubs Resource Reference

The Clubs resource contains information about comic book
clubs, including their areas of focus, meeting formats,
locations, and recurring meeting schedules.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier for the club. |
| `name` | string | Name of the club. |
| `focus` | string | Primary theme or area of interest. |
| `meeting_format` | string | Format in which club meetings are conducted. Optons are In-person, Online, or Hybrid. |
| `default_location` | string | Standard venue or virtual platform for events. |
| `regular_schedule` | object | Summary of the club's recurring cadence. |

### Regular schedule object

The `regular_schedule` object contains the following properties.

| Property | Type | Description |
| --- | --- | --- |
| `social_reading` | string | Recurring date and time for social reading sessions. |
| `discussion` | string | Recurring date and time for group discussions. |

## Example

The following JSON object represents a comic book club.

```json
{
  "id": "club-01",
  "name": "Seattle Feminist Comic Book Club",
  "focus": "Feminist & Queer Voices in Comics",
  "meeting_format": "In-Person",
  "default_location": "Phoenix Comics, Seattle, WA",
  "regular_schedule": {
    "social_reading": "2nd Sunday of the month at 1:00 PM PST (Books & Brunch)",
    "discussion": "Last Sunday of the month at 5:00 PM PST"
  }
}
```

## Related resources

The following resources reference the Clubs resource
through the `club_id` property:

- [Books](books.md) — Reading selections associated with a club.
- [Events](events.md) — Scheduled club activities.
- [Suggestions](suggestions.md) — Proposed reading selections
