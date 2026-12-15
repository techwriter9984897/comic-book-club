---
title: Suggestions
layout: default
parent: Resource Reference
nav_order: 4
---

# Suggestions Resource Reference


The Suggestions resource contains information about
 books proposed for future club reading selections,
including the suggested title, publisher, proposed reading
month, and additional notes.

Suggestions represent proposed rather than assigned
reading selections. Creating a suggestion does not
automatically create a record in the [Books](books.md)
resource.


## Properties

| Property | Type | Required for POST | Description |
| --- | --- | --- | --- |
| `id` | string | No | Unique identifier for the suggestion. Automatically generated if omitted when creating a suggestion. |
| `club_id` | string | Yes | Identifier of the associated club. References the `id` property of a Clubs record. |
| `title` | string | Yes | Title of the suggested comic book. |
| `publisher` | string | No | Publisher of the suggested comic book. |
| `target_month` | string | No | Proposed month and year for the reading selection, expressed as Month YYYY. |
| `notes` | string | No | Additional information about the suggested comic book or reasons for its recommendation. |

**Note:** Required properties describe the intended
API contract. The local mock server may not enforce
all property validation or resource relationship rules.

## Anonymous submissions

The Suggestions resource does not contain properties
that identify the person submitting a suggestion.

Do not include names, email addresses, or other
personal information in the `notes` property.

The absence of submitter identification properties
does not guarantee anonymity at the server or
network level.

## Filtering suggestions

Use the `club_id` query parameter to retrieve
suggestions associated with a specific club.

For example, the following request retrieves
suggestions associated with `club-01`.

```http
GET http://localhost:3000/suggestions?club_id=club-01
```

The server returns a JSON array of matching suggestion
records. If no records match, the server returns
`200 OK` with an empty array (`[]`).

For additional filtering examples, refer to
[GET](get.md).

## Example

The following JSON object represents a suggested
book for a future reading selection.

```json
{
  "id": "1",
  "club_id": "club-01",
  "title": "Monstress, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "January 2027",
  "notes": "Dark fantasy with strong matriarchal world-building."
}
```

## Related resources

- [Clubs](clubs.md) — The `club_id` property identifies the club associated with the suggestion.
- [Books](books.md) — Contains completed, current, and planned reading selections rather than proposed selections.

For related operations and workflows, refer to:

- [GET](get.md)
- [POST](post.md)
- [DELETE](delete.md)
- [Submit a Book Suggestion](submit-book-suggestion.md)
