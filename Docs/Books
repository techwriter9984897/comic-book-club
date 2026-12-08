---
title: Books
layout: default
nav_order: 4
---
# Books Resource Reference

The Books resource contains information about previous,
current, and planned comic book reading selections
associated with a club.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier for the book record. |
| `club_id` | string | Identifier of the associated club. |
| `title` | string | Title of the comic book. |
| `publisher` | string | Publisher of book. |
| `reading_month` | string | Month and year assigned to the reading selection. |
| `status` | string | Reading status of the selection to filter past, current, and planned selections. |

## Reading status

The following status values are represented in the database.

| Value | Description |
| --- | --- |
| `completed` | Completed reading selection. |
| `current` | Current reading selection. |
| `planned` | Future reading selection. |

## Example

The following JSON object represents a club's reading selection.

```json
{
  "id": "108",
  "club_id": "club-01",
  "title": "Trial of the Amazons",
  "publisher": "DC Comics",
  "reading_month": "November 2026",
  "status": "current"
}
```

## Related resources

- [Clubs](clubs.md) — The `club_id` property identifies the club associated with the reading selection.
- [Events](events.md) — The `book_id` property in the Events resource references the `id` property of a book record.
