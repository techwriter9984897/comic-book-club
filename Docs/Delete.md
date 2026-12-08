 ---
title: Delet  
layout: default
nav_order: 11
---

# DELETE

Use the DELETE method to remove an existing resource
from the Comic Book Club API.

Identify the resource to be deleted by specifying
its unique identifier in the request URL.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `DELETE /clubs/{id}` | Delete an existing comic book club. |
| `DELETE /books/{id}` | Delete an existing reading selection. |
| `DELETE /events/{id}` | Delete an existing event. |
| `DELETE /suggestions/{id}` | Delete an existing book suggestion. |

## Path parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the resource to be deleted. |

## Request body

A request body is not required.

## Example

The following example deletes the book suggestion
for Monstress, Vol. 1 from the Seattle Feminist
Comic Book Club.

### Request

```http
DELETE http://localhost:3000/suggestions/1
```

### Response

The server returns a successful HTTP status code
when the resource is deleted.

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The resource was successfully deleted. |
| `204 No Content` | The resource was successfully deleted without a response body. |
| `404 Not Found` | The specified resource was not found. |

## Verify deletion

Use a GET request to verify that the deleted
suggestion is no longer included in the club's
book suggestions.

```http
GET http://localhost:3000/clubs/club-01/suggestions
```

## Resource dependencies

Before deleting a resource, identify any associated
records.

- Clubs may have associated books, events, and
  suggestions linked through `club_id`.
- Books may have associated events linked through
  `book_id`.

Review these relationships before deleting a club
or book to avoid leaving orphaned records.

## Related resources

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
- [GET](get.md)
