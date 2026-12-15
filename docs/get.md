---
title: GET
layout: default
parent: REST Operations
nav_order: 1
---

# GET

Use the GET method to retrieve information from the
Comic Book Club API. GET requests do not modify
existing resources.

## Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /clubs` | Retrieve all registered book clubs. |
| `GET /books` | Retrieve all reading selections. |
| `GET /events` | Retrieve all scheduled events. |
| `GET /suggestions` | Retrieve all book suggestions. |
| `GET /clubs/{id}` | Retrieve a specific club. |
| `GET /books/{id}` | Retrieve a specific book record. |
| `GET /events/{id}` | Retrieve a specific event. |
| `GET /suggestions/{id}` | Retrieve a specific suggestion. |

## Path parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier of the resource being retrieved. |

## Query parameters

Use optional query parameters to filter the results
returned by a collection GET request.

| Parameter | Type | Resource | Supported values |
| --- | --- | --- | --- |
| `club_id` | string | Books, Events, Suggestions | Club ID |
| `status` | string | Books | `completed`, `current`, `planned` |
| `event_type` | string | Events | `social_reading`, `discussion` |

Append a question mark (`?`) followed by the parameter
name and value to the endpoint. Use an ampersand (`&`)
to separate multiple query parameters.

## Request body

A request body is not required.

## Example

The following example retrieves the planned reading
selections for the Seattle Feminist Comic Book Club.

### Request

```http
GET http://localhost:3000/books?club_id=club-01&status=planned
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
| `GET /clubs/club-01` | Retrieve a specific club. |
| `GET /books/109` | Retrieve a specific book record. |
| `GET /books?club_id=club-01` | Retrieve all reading selections for the specified club. |
| `GET /books?club_id=club-01&status=completed` | Retrieve completed reading selections for the specified club. |
| `GET /books?club_id=club-01&status=current` | Retrieve current reading selections for the specified club. |
| `GET /events?club_id=club-01` | Retrieve all scheduled events for the specified club. |
| `GET /events?club_id=club-01&event_type=discussion` | Retrieve scheduled discussion events for the specified club. |
| `GET /events?club_id=club-01&event_type=social_reading` | Retrieve scheduled social reading events for the specified club. |
| `GET /suggestions?club_id=club-01` | Retrieve all book suggestions for the specified club. |

## Status codes

| Status code | Description |
| --- | --- |
| `200 OK` | The request was successful. |
| `404 Not Found` | The requested individual resource does not exist. |

If no records match a collection query, the API
returns `200 OK` with an empty JSON array (`[]`).

## Related resources

For property definitions and supported values, refer
to the following resource references:

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
