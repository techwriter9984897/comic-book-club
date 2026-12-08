---
title: Post
layout: default
nav_order: 7
---

# POST

Use the POST method to create a new resource in the
Comic Book Club API. The server automatically generates
a unique identifier (`id`) for the new resource if one
is not provided.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `POST /clubs` | Register a new book club. |
| `POST /books` | Add a book to a club's reading list. |
| `POST /events` | Schedule a new club event. |
| `POST /suggestions` | Submit an anonymous book suggestion. |

## Request headers

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Request body

Provide a JSON object containing the properties of
the resource to be created.

The required properties vary by resource.

| Resource | Required properties |
| --- | --- |
| Clubs | `name`, `focus`, `meeting_format` |
| Books | `club_id`, `title`, `reading_month`, `status` |
| Events | `club_id`, `title`, `event_type`, `date`, `time`, `location` |
| Suggestions | `club_id`, `title` |

When creating a book, event, or suggestion, provide
the identifier of an existing club in the `club_id`
property.

## Example

The following example submits an anonymous comic book
suggestion to the Seattle Feminist Comic Book Club.

### Request

```http
POST http://localhost:3000/suggestions
Content-Type: application/json
```

### Example request body

```json
{
  "club_id": "club-01",
  "title": "Paper Girls, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "February 2027",
  "notes": "Great sci-fi mystery that would spark a lively discussion."
}
```

### Response

Status code: `201 Created`

The response contains the newly created resource,
including the server-generated identifier.

```json
{
  "id": "2",
  "club_id": "club-01",
  "title": "Paper Girls, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "February 2027",
  "notes": "Great sci-fi mystery that would spark a lively discussion."
}
```

## Status codes

| Status code | Description |
| --- | --- |
| `201 Created` | The resource was successfully created. |

## Related resources

For property definitions and supported values, refer
to the following resource references:

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
