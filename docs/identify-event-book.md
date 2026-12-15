---
title: Identify an Event's Book
layout: default
parent: Tutorials
nav_order: 3
---

# Identify the Book Associated with a Scheduled Event

Use the Comic Book Club API to identify the book featured at a scheduled club event. This tutorial demonstrates how to retrieve event information and use the associated book ID to retrieve book details.

## Workflow Overview

The following diagram illustrates how to identify
and retrieve the book associated with a scheduled
event.

![Event-to-book lookup using the book_id property](../assets/images/event-book-lookup.svg)

*Figure 1. Event-to-book lookup sequence.*

## Prerequisites

- The API is running at `http://localhost:3000`.
- You know the club ID.

This example uses the Seattle Feminist Comic Book Club (`club-01`).

## Step 1: Retrieve the club's scheduled events

Send a GET request to retrieve the club's events.

### Request

```http
GET /events?club_id=club-01
```

### cURL example

```bash
curl "http://localhost:3000/events?club_id=club-01"
```

### Response

Status code: `200 OK`

The response contains a JSON array of event records associated with the specified club.

Locate the desired event in the response. The following example shows an individual event record for December 13, 2026.

```json
{
  "id": "3",
  "club_id": "club-01",
  "title": "Books & Brunch: Cutting Garden",
  "event_type": "social_reading",
  "date": "December 13, 2026",
  "time": "1:00 PM PST",
  "location": "Phoenix Comics, Seattle, WA",
  "description": "Casual hangout to eat snacks and read the monthly comic together.",
  "book_id": "109"
}
```

## Step 2: Identify the book ID

Locate the `book_id` property in the event record.

The `book_id` property corresponds to the `id` property in the Books resource.

In this example, the book ID is `109`.

If the event does not specify a book ID, there is no associated book to retrieve.

## Step 3: Retrieve the book details

Use the book ID to retrieve the associated book record.

### Request

```http
GET /books/109
```

### cURL example

```bash
curl "http://localhost:3000/books/109"
```

### Response

Status code: `200 OK`

The response contains a single JSON object representing the requested book.

```json
{
  "id": "109",
  "club_id": "club-01",
  "title": "Cutting Garden",
  "publisher": "Independent / Zine",
  "reading_month": "December 2026",
  "status": "planned"
}
```

## Step 4: Verify the results

Confirm the following:

- The `id` property in the book record matches the `book_id` property in the event record.
- The `club_id` property matches in both records.

The comic book associated with the December 13, 2026 event is **Cutting Garden**.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Empty event array (`[]`) | Verify the club ID and confirm that the club has scheduled events. |
| Desired event not found | Verify the event date and title. |
| Missing book ID | The event does not specify an associated comic book. |
| `404 Not Found` when retrieving the book | Verify that the book ID corresponds to an existing book record. |
| Mismatched club IDs | Verify that the event references a book associated with the same club. |

## Related topics

- [Events Resource](events.html)
- [Books Resource](books.html)
- [GET Operation](get.html)
