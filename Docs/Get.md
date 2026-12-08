---
title: Get
layout: default
nav_order: 8
---

# GET

Use the GET method to retrieve information from the
Comic Book Club API. GET requests do not modify
existing resources.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /clubs` | Retrieve all registered book clubs. |
| `GET /clubs/{club_id}/books` | Retrieve a club's reading selections. |
| `GET /clubs/{club_id}/events` | Retrieve a club's scheduled events. |
| `GET /clubs/{club_id}/suggestions` | Retrieve a club's book suggestions. |

## Path parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `club_id` | string | Unique identifier of the club whose associated resources are being retrieved. |

## Query parameters

Use optional query parameters to filter the results
returned by a GET request.

| Parameter | Type | Resource | Supported values |
| --- | --- | --- | --- |
| `status` | string | Books | `completed`, `current`, `planned` |
| `event_type` | string | Events | `social_reading`, `discussion` |

Append a question mark (`?`) followed by the parameter
name and value to the endpoint.

## Request body

A request body is not required.

## Example

The following example retrieves the planned reading
selections for the Seattle Feminist Comic Book Club.

### Request

```http
GET http://localhost:3000/clubs/club-01/books?status=planned
```

### Response

Status code: `200 OK`

The response contains a JSON array of book records
that match the specified club identifier and reading
status.

```json
[
  {
    "id": "109",
    "club_id": "club-01",
    "title": "Cutting Garden",
    "publisher": "Independent / Zine",
    "reading_month": "December 2026",
    "status": "planned"
  }
]
```

## Additional request examples

| Request | Description |
| --- | --- |
| `GET /clubs` | Retrieve all registered clubs. |
| `GET /clubs/club-01/books` | Retrieve all reading selections for the specified club. |
| `GET /clubs/club-01/books?status=completed` | Retrieve completed reading selections. |
| `GET /clubs/club-01/books?status=current` | Retrieve current reading selections. |
| `GET /clubs/club-01/events?event_type=discussion` | Retrieve scheduled discussion events. |
| `GET /clubs/club-01/events?event_type=social_reading` | Retrieve scheduled social reading events. |
| `GET /clubs/club-01/suggestions` | Retrieve all book suggestions for the specified club. |

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The request was successful. |

## Related resources

For property definitions and supported values, refer
to the following resource references:

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
