---
title: Events
layout: default
parent: Resource Reference
nav_order: 3
---
# Events Resource Reference

The Events resource contains information about scheduled 
book club activities, including social reading
sessions and group discussions.

Each event is associated with a club and may reference
a specific book reading selection.

Event records represent individual scheduled activities
rather than the recurring meeting schedules defined
in the [Clubs](clubs.md) resource.

## Properties

| Property | Type | Required for POST | Description |
| --- | --- | --- | --- |
| `id` | string | No | Unique identifier for the event. Automatically generated if omitted when creating an event. |
| `club_id` | string | Yes | Identifier of the associated club. References the `id` property of a Clubs record. |
| `title` | string | Yes | Title of the event. |
| `event_type` | string | Yes | Type of club activity. |
| `date` | string | Yes | Scheduled date of the event, expressed as Month D, YYYY. |
| `time` | string | Yes | Scheduled time of the event, expressed as H:MM AM/PM followed by a time zone abbreviation. |
| `location` | string | Yes | Physical location or virtual venue of the event. |
| `description` | string | No | Description of the event and its activities. |
| `book_id` | string | No | Identifier of the associated book record. References the `id` property of a Books record. |

**Note:** Required properties describe the intended
API contract. The local mock server may not enforce
all property validation or resource relationship rules.

### Supported event types

The `event_type` property supports the following values:

| Value | Description |
| --- | --- |
| `social_reading` | Informal gathering to read the selected book. |
| `discussion` | Group discussion of the selected book. |

Use the capitalization and formatting shown when
specifying event types in requests.

## Associated reading selections

The optional `book_id` property references a book
record in the [Books](books.md) resource.

When creating an event, omit the `book_id` property
if a reading selection has not been assigned.

When specifying a `book_id`, verify that the referenced
book exists and belongs to the same club as the event.

For example, if an event contains a `book_id` of `108`,
retrieve the associated book record using the following
request:

```http
GET http://localhost:3000/books/108
```

If the referenced book record does not exist,
the GET request returns `404 Not Found`.

For additional instructions, refer to
[Identify the Book Associated with an Event](identify-event-book.md).

## Filtering events

Use the `club_id` query parameter to retrieve events
associated with a specific club.

For example, the following request retrieves events
associated with `club-01`.

```http
GET http://localhost:3000/events?club_id=club-01
```

The server returns a JSON array of matching event
records. If no records match, the server returns
`200 OK` with an empty array (`[]`).

For additional filtering examples, refer to
[GET](get.md).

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
- [Books](books.md) — The optional `book_id` property identifies the comic book reading selection associated with the event.

For related operations and workflows, refer to:

- [GET](get.md)
- [POST](post.md)
- [PATCH](patch.md)
- [DELETE](delete.md)
- [Create Your Own Comic Book Club](create-your-own-club.md)
- [Identify the Book Associated with an Event](identify-event-book.md)
