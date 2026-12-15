---
title: POST
layout: default
parent: REST Operations
nav_order: 2
---

# POST

Use the POST method to create a new resource in the
Comic Book Club API. If the `id` property is omitted,
the server automatically generates a unique string
identifier for the new resource.

Use the identifier returned in the response when
referencing the newly created resource. Do not
assume that identifiers are sequential.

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

The following table identifies the required
properties defined by the intended API contract.

| Resource | Required properties |
| --- | --- |
| Clubs | `name`, `focus`, `meeting_format` |
| Books | `club_id`, `title`, `reading_month`, `status` |
| Events | `club_id`, `title`, `event_type`, `date`, `time`, `location` |
| Suggestions | `club_id`, `title` |

When creating a book, event, or suggestion, provide
the identifier of an existing club in the `club_id`
property.

**Note:** Property definitions and required properties
describe the intended API contract. The local mock
server may not enforce all property validation or
resource relationship rules.

## Example

The following example submits an anonymous comic book
suggestion to the Seattle Feminist Comic Book Club.

The suggestion request does not require submitter
identity or contact information. Do not include
personal information in the `notes` property.

### Request

```http
POST http://localhost:3000/suggestions
Content-Type: application/json
```

### Request body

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

The following example uses a placeholder for the
generated identifier. The actual value will vary.

```json
{
  "id": "{suggestion_id}",
  "club_id": "club-01",
  "title": "Paper Girls, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "February 2027",
  "notes": "Great sci-fi mystery that would spark a lively discussion."
}
```

### Verify the creation

Copy the value of the `id` property returned in
the POST response.

Replace `{suggestion_id}` with the returned
identifier and send the following GET request:

```http
GET http://localhost:3000/suggestions/{suggestion_id}
```

Confirm the following:

- The response returns `200 OK`.
- The `id` property matches the identifier returned
  in the POST response.
- The `club_id` property is set to `club-01`.
- The remaining properties match the values
  provided in the POST request.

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

For related operations and workflows, refer to:

- [GET](get.md)
- [Create Your Own Comic Book Club](create-your-own-club.md)
- [Submit an Anonymous Book Suggestion](submit-book-suggestion.md)
