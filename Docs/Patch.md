---
title: Clubs
layout: default
nav_order: 10 
---
       
# PATCH

Use the PATCH method to modify specific properties
of an existing resource in the Comic Book Club API.
Unlike PUT, PATCH does not require a complete
representation of the resource.

Properties not included in the request body remain
unchanged.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `PATCH /books/{id}` | Update an existing reading selection. |
| `PATCH /events/{id}` | Update an existing event. |

## Path parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the resource to be updated. |

## Request headers

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Request body

Provide a JSON object containing only the properties
to be modified.

Refer to the applicable resource reference for
property definitions and supported values.

## Example

The following example updates the time and location
of an existing discussion event for the Seattle
Feminist Comic Book Club.

### Request

```http
PATCH http://localhost:3000/events/2
Content-Type: application/json
```

### Request body

```json
{
  "time": "6:00 PM PST",
  "location": "Phoenix Comics (Back Event Room), Seattle, WA"
}
```

### Response

Status code: `200 OK`

The response contains the complete updated resource,
including the modified and unchanged properties.

```json
{
  "id": "2",
  "club_id": "club-01",
  "title": "Monthly Discussion: Trial of the Amazons",
  "event_type": "discussion",
  "date": "November 29, 2026",
  "time": "6:00 PM PST",
  "location": "Phoenix Comics (Back Event Room), Seattle, WA",
  "description": "Group discussion on the November comic selection.",
  "book_id": "108"
}
```

## Additional example

The following example updates the reading status
of a comic book from current to completed.

### Request

```http
PATCH http://localhost:3000/books/108
Content-Type: application/json
```

### Additional request body

```json
{
  "status": "completed"
}
```

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The resource was successfully updated. |

## Related resources

- [Books](books.md)
- [Events](events.md)
- [PUT](put.md)
