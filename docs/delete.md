---
title: Delete
layout: default
parent: REST Operations
nav_order: 5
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

**Note:** Perform DELETE operations using a working
copy of the database. Retain an unmodified backup
of the original `cbc-db.json` file.

The following example deletes the book suggestion
for Monstress, Vol. 1 from the Seattle Feminist
Comic Book Club.

### Request

```http
DELETE http://localhost:3000/suggestions/1
```

### Response

Status code: `200 OK`

The specified resource is removed from the
database.

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The resource was successfully deleted. |
| `204 No Content` | The resource was successfully deleted without a response body. |
| `404 Not Found` | The specified resource was not found. |


## Verify deletion

Send a GET request for the deleted resource.

```http
GET http://localhost:3000/suggestions/1
```

Confirm that the server returns `404 Not Found`.

To verify that the suggestion is no longer included
in the club's book suggestions, send the following
GET request:

```http
GET http://localhost:3000/suggestions?club_id=club-01
```

Confirm the following:

- The response returns `200 OK`.
- The returned array does not contain a suggestion
  with an `id` of `1`.

If the club has no remaining suggestions, the
server returns an empty array (`[]`).

## Resource dependencies

Before deleting a resource, identify any associated
records.

- Clubs may have associated books, events, and
  suggestions linked through `club_id`.
- Books may have associated events linked through
  `book_id`.

  ### Recommended Deletion Sequence

When deleting a club and all its associated records,
remove dependent records before deleting the club.

![Recommended sequence for deleting a club and its dependent records](../assets/images/dependency-cleanup.svg)

*Figure 1. Resource dependency cleanup sequence.*

This sequence requires manual deletion of dependent
records. Do not assume that the mock server performs
automatic cascade deletion.

### Mock server behavior

The local mock server does not guarantee
referential integrity or automatic deletion of
associated resources.

Deleting a club may leave associated records in
the database that reference a nonexistent club.


### Identify associated records

Before deleting a club, retrieve its associated
books, events, and suggestions.

```http
GET http://localhost:3000/books?club_id=club-01
GET http://localhost:3000/events?club_id=club-01
GET http://localhost:3000/suggestions?club_id=club-01
```

Identify the individual resource IDs before
performing DELETE operations.

### Recommended deletion order

To avoid leaving orphaned records when deleting
a club, perform the following operations:

1. Delete associated events.
2. Delete associated book suggestions.
3. Delete associated books.
4. Delete the club.

Before deleting an individual book, identify
and resolve any associated event references.

Verify that the intended records have been removed
after completing the DELETE operations.

## Related resources

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
- [GET](get.md)
