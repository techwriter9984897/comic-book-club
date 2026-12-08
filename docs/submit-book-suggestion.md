---
title: Submit an Anonymous Book Suggestion
layout: default
nav_order: 14
---

# Submit an Anonymous Book Suggestion

Use the Comic Book Club API to recommend book for a club's future reading list.

The Suggestions resource allows users to submit recommendations without providing personal information, such as names or email addresses.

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

## Step 2: Submit the suggestion

Send a POST request to the Suggestions resource.

### Request

```http
POST /suggestions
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

### cURL example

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

### Response

Status code: `201 Created`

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

The API automatically generates a unique suggestion ID. The returned ID may differ from the example.

## Step 3: Verify the suggestion

Send a GET request to retrieve the club's book suggestions.

### Request

```http
GET /clubs/club-01/suggestions
```

### cURL example

```bash
curl http://localhost:3000/clubs/club-01/suggestions
```

### Response

Status code: `200 OK`

Locate the newly submitted suggestion in the response. Verify that its ID and properties match the POST response.

## Privacy considerations

- Personal information is not required to submit a suggestion.
- Do not include names, email addresses, or other personal information in the `notes` property.
- Suggestions are stored separately from the club's reading list.

Submitting a suggestion does not automatically add the comic book to the Books resource.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Suggestion not created | Verify the request body and required properties. |
| Invalid JSON | Check the JSON syntax and Content-Type header. |
| Suggestion not listed | Verify the club ID and retrieve the club's suggestions again. |
| Connection failure | Verify that the API server is running. |

## Related topics

- [Suggestions Resource](suggestions.html)
- [Clubs Resource](clubs.html)
- [POST Operation](post.html)
- [GET Operation](get.html)
