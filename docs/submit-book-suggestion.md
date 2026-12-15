---
title: Submit an Anonymous Book Suggestion
layout: default
parent: Tutorials
nav_order: 4
---

# Submit an Anonymous Book Suggestion

Use the Comic Book Club API to recommend a book for a club's future reading list.

The Suggestions resource allows users to submit recommendations without providing personal information, such as names or email addresses.

## Privacy considerations

The Suggestions resource does not require submitter
identity or contact information. This does not
guarantee anonymity at the network or server level.

## Resource relationships

Suggestions are stored separately from the club's
reading list. Submitting a suggestion does not
automatically add the comic book to the Books
resource.

## Prerequisites

- The API is running at `http://localhost:3000`.
- You know the club ID.

This example uses the Seattle Feminist Comic Book Club (`club-01`).

## Step 1: Prepare the book suggestion

Identify the comic book you want to recommend and the club receiving the suggestion.

The following properties are supported:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `club_id` | string | Yes | Unique identifier of the club receiving the suggestion. |
| `title` | string | Yes | Title of the recommended book. |
| `publisher` | string | No | Publisher of the book. |
| `target_month` | string | No | Suggested reading month in Month YYYY format. |
| `notes` | string | No | Additional information about the recommendation. |

**Note:** Required properties describe the intended
API contract. The local mock server may not enforce
all property validation rules.

## Step 2: Submit the suggestion

Send a POST request to the Suggestions resource.

### Request

```http
POST http://localhost:3000/suggestions
Content-Type: application/json
```

### Request body

Do not include names, email addresses, or other
personal information in the `notes` property.

```json
{
  "club_id": "club-01",
  "title": "Paper Girls, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "February 2027",
  "notes": "Great sci-fi mystery that would spark a lively discussion."
}
```

### cURL example

Alternatively, use the following cURL command to
submit the POST request from a terminal.

```bash
curl -X POST http://localhost:3000/suggestions \
  -H "Content-Type: application/json" \
  -d '{
    "club_id": "club-01",
    "title": "Paper Girls, Vol. 1",
    "publisher": "Image Comics",
    "target_month": "February 2027",
    "notes": "Great sci-fi mystery that would spark a lively discussion."
  }'
```

### Minimal request body

Alternatively, submit a suggestion using only the
required properties:

```json
{
  "club_id": "club-01",
  "title": "Paper Girls, Vol. 1"
}
```

### Response

Status code: `201 Created`

The following response corresponds to the full
request body example.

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

The server automatically generates a unique string
identifier for the suggestion.

The placeholder `{suggestion_id}` represents the
identifier returned by the server. Copy the value
of the `id` property for use in Step 3.

## Step 3: Verify the suggestion

Send a GET request to retrieve the club's book suggestions.

### Request

```http
GET http://localhost:3000/suggestions?club_id=club-01
```

### cURL example

```bash
curl "http://localhost:3000/suggestions?club_id=club-01"
```

### Response

Status code: `200 OK`

The server returns a JSON array containing the
club's book suggestions.

Confirm the following:

- The array contains the newly submitted suggestion.
- The `id` property matches the identifier returned
  in Step 2.
- The `club_id` property is set to `club-01`.
- The remaining properties match the POST response.

If no suggestions match the specified club
identifier, the server returns an empty array (`[]`).

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Suggestion not created | Verify the request body and required properties. |
| Invalid JSON | Check the JSON syntax and Content-Type header. |
| Suggestion not listed | Verify the club ID and retrieve the club's suggestions again. |
| Connection failure | Verify that the API server is running. |


## Related resources

- [Quick Start](quickstart.md)
- [Suggestions](suggestions.md)
- [Clubs](clubs.md)
- [POST](post.md)
- [GET](get.md)
