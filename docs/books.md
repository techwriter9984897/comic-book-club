---
title: Books
layout: default
parent: Resource Reference
nav_order: 2
---
# Books Resource Reference

The Books resource contains information about completed,
current, and planned comic book reading selections
associated with a club.

Each book record represents a club-specific reading
selection rather than an entry in a general 
book catalog.

## Properties

| Property | Type | Required for POST | Description |
| --- | --- | --- | --- |
| `id` | string | No | Unique identifier for the book record. Automatically generated if omitted when creating a book record. |
| `club_id` | string | Yes | Identifier of the associated club. References the `id` property of a Clubs record. |
| `title` | string | Yes | Title of the comic book. |
| `publisher` | string | No | Publisher of the comic book. |
| `reading_month` | string | Yes | Month and year assigned to the reading selection, expressed as Month YYYY. |
| `status` | string | Yes | Reading status of the selection. |

**Note:** Required properties describe the intended
API contract. The local mock server may not enforce
all property validation or resource relationship rules.


### Supported reading statuses

The `status` property supports the following values:

| Value | Description |
| --- | --- |
| `completed` | Reading has been completed. |
| `current` | Currently being read by the club. |
| `planned` | Scheduled for future reading. |

Use the capitalization shown when specifying
reading statuses in requests.

## Filtering reading selections

Use the `club_id` and `status` query parameters
to retrieve reading selections for a specific club
and reading status.

For example, the following request retrieves
planned reading selections for club-01.

```http
GET http://localhost:3000/books?club_id=club-01&status=planned
```

The server returns a JSON array of matching book
records. If no records match, the server returns
`200 OK` with an empty array (`[]`).

For additional filtering examples, refer to
[GET](get.md).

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
- [Events](events.md) — The optional `book_id` property in the Events resource references the `id` property of a book record.

For related operations and workflows, refer to:

- [GET](get.md)
- [POST](post.md)
- [PUT](put.md)
- [PATCH](patch.md)
- [DELETE](delete.md)
- [Update a Club's Reading List](update-reading-list.md)
- [Identify the Book Associated with an Event](identify-event-book.md)
