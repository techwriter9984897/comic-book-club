---
title: Put
layout: default
nav_order: 9
---

# PUT

Use the PUT method to replace an existing resource
in the Comic Book Club API. Unlike PATCH, which
modifies individual properties, PUT replaces the
resource with the representation provided in the
request body.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `PUT /clubs/{id}` | Replace an existing club record. |
| `PUT /books/{id}` | Replace an existing book record. |
| `PUT /events/{id}` | Replace an existing event record. |
| `PUT /suggestions/{id}` | Replace an existing book suggestion. |

## Path parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the resource to be replaced. |

## Request headers

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Request body

Provide a complete JSON representation of the
resource, including properties whose values are
not changing.

Properties omitted from the request body may be
removed from the existing resource.

Preserve the associated `club_id` when replacing
a book, event, or suggestion record.

## Example

The following example replaces an existing book
record to update its reading month from December
2026 to January 2027.

### Request

```http
PUT http://localhost:3000/books/109
Content-Type: application/json
```

### Example request body

```json
{
  "id": "109",
  "club_id": "club-01",
  "title": "Cutting Garden",
  "publisher": "Independent / Zine",
  "reading_month": "January 2027",
  "status": "planned"
}
```

### Response

Expected status code: `200 OK`

```json
{
  "id": "109",
  "club_id": "club-01",
  "title": "Cutting Garden",
  "publisher": "Independent / Zine",
  "reading_month": "January 2027",
  "status": "planned"
}
```

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The resource was successfully replaced. |

## PUT versus PATCH

| Method | Purpose | Request body |
| --- | --- | --- |
| PUT | Replace an existing resource. | Complete resource representation. |
| PATCH | Partially update an existing resource. | Properties to be modified. |

## Related resources

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
- [PATCH](patch.md)
