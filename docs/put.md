---
title: PUT
layout: default
parent: REST Operations
nav_order: 3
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

**Note:** Property definitions and supported values describe
the intended API contract. The local mock server may not
enforce all property validation rules.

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

### Verify the replacement

Send a GET request to retrieve the updated book record.

```http
GET http://localhost:3000/books/109
```

Confirm the following:

- The response returns `200 OK`.
- The `reading_month` property is set to `January 2027`.
- The `id` and `club_id` properties retain their original values.
- All other properties match the representation provided
  in the PUT request.

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The resource was successfully replaced. |
| `404 Not Found` | The specified resource does not exist. |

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
- [GET](get.md)
- [PATCH](patch.md)
