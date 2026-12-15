---
title: Clubs
layout: default
parent: Resource Reference
nav_order: 1
---
# Clubs Resource Reference

The Clubs resource contains information about comic book
clubs, including their areas of focus, meeting formats,
locations, and recurring meeting schedules.

## Properties

| Property | Type | Required for POST | Description |
| --- | --- | --- | --- |
| `id` | string | No | Unique identifier for the club. Automatically generated if omitted when creating a club. |
| `name` | string | Yes | Name of the club. |
| `focus` | string | Yes | Primary theme or area of interest. |
| `meeting_format` | string | Yes | Format in which club meetings are conducted. |
| `default_location` | string | No | Standard venue or virtual platform for events. |
| `regular_schedule` | object | No | Summary of the club's recurring meeting schedule. |

**Note:** Required properties describe the intended
API contract. The local mock server may not enforce
all property validation rules.

### Supported meeting formats

The `meeting_format` property supports the
following values:

| Value | Description |
| --- | --- |
| `In-Person` | Meetings are conducted at a physical location. |
| `Online` | Meetings are conducted using a virtual platform. |
| `Hybrid` | Meetings accommodate both in-person and online participation. |

Use the capitalization shown when specifying
meeting formats in requests.

### Regular schedule object

The optional `regular_schedule` object describes
the club's recurring meeting schedule.

| Property | Type | Description |
| --- | --- | --- |
| `social_reading` | string | Recurring day and time for social reading sessions. |
| `discussion` | string | Recurring day and time for group discussions. |

The schedule properties contain descriptive text
rather than machine-readable recurrence rules.

The `regular_schedule` object does not represent
individual scheduled events. Individual events
are stored in the [Events](events.md) resource.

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
- [Suggestions](suggestions.md) — Proposed reading selections.

For related operations and workflows, refer to:

- [GET](get.md)
- [POST](post.md)
- [DELETE](delete.md)
- [Create Your Own Comic Book Club](create-your-own-club.md)
