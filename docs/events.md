---
title: Events
layout: default
nav_order: 5
---
# Events Resource Reference

The Events resource contains information about scheduled
comic book club activities, including social reading
sessions and group discussions. Each event is associated
with a club and a comic book reading selection.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier for the event. |
| `club_id` | string | Identifier of the associated club. |
| `title` | string | Title of the event. |
| `event_type` | string | Type of club activity. |
| `date` | string | Scheduled date of the event. |
| `time` | string | Scheduled time and time zone of the event. |
| `location` | string | Location of the event. |
| `description` | string | Description of the event and its activities. |
| `book_id` | string | (Optional) Identifier of the associated book record. |

The 'book_id' property corresponds to the id property in the Books resource. To identify the comic book associated with an event, retrieve the club's books and locate the book with the matching ID.

## Event types

| Value | Description |
| --- | --- |
| `social_reading` | Informal gathering to read the selected comic book. |
| `discussion` | Group discussion of the selected comic book. |

## Example

The following JSON object represents a scheduled social
reading event.

```json
{
  "id": "1",
  "club_id": "club-01",
  "title": "Books & Brunch: Trial of the Amazons",
  "event_type": "social_reading", 
  "date": "November 8, 2026",
  "time": "1:00 PM PST",
  "location": "Phoenix Comics, Seattle, WA",
  "description": "Casual hangout to eat snacks and read the monthly comic together.",
  "book_id": "108"
}
```

## Related resources

- [Clubs](clubs.md) — The `club_id` property identifies the club associated with the event.
- [Books](books.md) — The `book_id` property identifies the comic book reading selection associated with the event.
