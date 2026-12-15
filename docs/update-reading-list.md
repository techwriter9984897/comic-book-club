---
title: Update a Club's Reading List
layout: default
parent: Tutorials
nav_order: 2
---

# Update a Club's Reading List

Use the Comic Book Club API to manage a club's reading list by updating the reading status of a comic book.

This tutorial demonstrates how to retrieve a club's reading list and mark a book as completed without modifying other book properties.

## Prerequisites

- The API is running at `http://localhost:3000`.
- You know the club ID.

This example uses the Seattle Feminist Comic Book Club (`club-01`).

## Step 1: Retrieve the club's reading list

Send a GET request to retrieve the books associated with the club.

### Request

```http
GET http://localhost:3000/books?club_id=club-01
```

### cURL example

```bash
curl "http://localhost:3000/books?club_id=club-01"
```

### Response

Status code: `200 OK`

The server returns a JSON array containing the
books associated with the specified club.

Locate the book you want to update. The following
example shows one record from the response.

```json
{
  "id": "108",
  "club_id": "club-01",
  "title": "Trial of the Amazons",
  "publisher": "DC Comics",
  "reading_month": "November 2026",
  "status": "current"
}
```

## Step 2: Identify the book ID

Locate the `id` property of the book you want to update.

In this example, the book ID is `108`.

The Books resource supports the following reading statuses:

| Status | Description |
| --- | --- |
| `planned` | Scheduled for future reading. |
| `current` | Currently being read by the club. |
| `completed` | Reading has been completed. |

## Step 3: Update the reading status

Send a PATCH request to change the reading status to `completed`.

### Request

```http
PATCH http://localhost:3000/books/108
Content-Type: application/json
```

### Request body

```json
{
  "status": "completed"
}
```

### cURL example

Alternatively, use the following cURL command to
submit the PATCH request from a terminal.

```bash
curl -X PATCH http://localhost:3000/books/108 \
  -H "Content-Type: application/json" \
  -d '{"status": "completed"}'
```

### Response

Status code: `200 OK`

```json
{
  "id": "108",
  "club_id": "club-01",
  "title": "Trial of the Amazons",
  "publisher": "DC Comics",
  "reading_month": "November 2026",
  "status": "completed"
}
```

The PATCH operation updates only the specified property. All other book properties remain unchanged.

## Step 4: Verify the update

Send a GET request to retrieve the updated book record.


### Request

```http
GET http://localhost:3000/books/108
```

### Verify the response

Confirm the following:

- The response returns `200 OK`.
- The `id` property is set to `108`.
- The `status` property is set to `completed`.
- All other properties match the original book
  record retrieved in Step 1.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Empty reading list | Verify the `club_id` query parameter and its value. |
| `404 Not Found` | Verify the book ID. |
| Incorrect reading status | Verify the status value against the supported reading statuses. The local mock server may not enforce supported values. |
| Update not reflected | Verify the PATCH response and retrieve the book record again. |
| Connection failure | Verify that the API server is running. |

## Related resources

- [Quick Start](quickstart.md)
- [Books](books.md)
- [GET](get.md)
- [PATCH](patch.md)
