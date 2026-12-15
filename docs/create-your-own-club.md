---
title: Create Your Own Club
layout: default
parent: Tutorials
nav_order: 1
---

# Create Your Own Comic Book Club

This tutorial demonstrates how to register a new
book club, add a reading selection, and schedule a
discussion event using the Comic Book Club API.

## Workflow Overview

The following diagram illustrates the sequence of
requests and how returned resource IDs are used
in subsequent requests.

![Club creation workflow showing three POST requests and resource ID dependencies](../assets/images/club-creation-workflow.svg)

*Figure 1. Comic book club creation workflow.*

## Prerequisites

Before beginning this tutorial, ensure that:

- Node.js is installed.
- You have a local copy of the `cbc-db.json` database file.
- You have an API client, such as Postman, for sending
  HTTP requests.
- You have a backup copy of the database file.

## Step 1: Start the API server

Follow the instructions in the [Quick Start](quickstart.md)
to download the database and start the local API server.

Verify that the API server is accessible at:

```text
http://localhost:3000
```

If the API server is already running, proceed to Step 2.

## Step 2: Register a book club

Send a POST request to create a new book club.

### Request

```http
POST http://localhost:3000/clubs
Content-Type: application/json
```

### Request body

```json
{
  "name": "Philadelphia Comic Book Club",
  "focus": "Independent Comics and Graphic Novels",
  "meeting_format": "In-Person",
  "default_location": "Local Library"
}
```

### cURL example

Alternatively, use the following cURL command to
submit the POST request from a terminal.

```bash
curl -X POST http://localhost:3000/clubs \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Philadelphia Comic Book Club",
    "focus": "Independent Comics and Graphic Novels",
    "meeting_format": "In-Person",
    "default_location": "Local Library"
  }'
```


### Expected result

The server returns a `201 Created` status code
and the newly created club record, including a
server-generated unique identifier.

Copy the value of the `id` property. You will
need this identifier in the following steps.

The placeholder `{club_id}` represents the
identifier returned by the server. Replace this
placeholder with the actual identifier when
sending subsequent requests.

## Step 3: Add a reading selection

Send a POST request to add the club's first
comic book to its reading list.

### Request

```http
POST http://localhost:3000/books
Content-Type: application/json
```


### Request body

Replace `{club_id}` with the club identifier
returned in Step 2.

```json
{
  "club_id": "{club_id}",
  "title": "Saga, Vol. 1",
  "publisher": "Image Comics",
  "reading_month": "January 2027",
  "status": "planned"
}
```


### Expected result

The server returns a `201 Created` status code
and the newly created book record, including a
server-generated unique identifier.

Copy the value of the book's `id` property.

The placeholder `{book_id}` represents the
identifier returned by the server. Replace this
placeholder with the actual identifier when
sending the request in Step 4.

## Step 4: Schedule a discussion event

Send a POST request to schedule a discussion
event for the selected comic book.

### Request

```http
POST http://localhost:3000/events
Content-Type: application/json
```

### Request body

Replace `{club_id}` with the club identifier
returned in Step 2 and `{book_id}` with the book
identifier returned in Step 3.

```json
{
  "club_id": "{club_id}",
  "title": "Monthly Discussion: Saga, Vol. 1",
  "event_type": "discussion",
  "date": "January 31, 2027",
  "time": "5:00 PM EST",
  "location": "Local Library",
  "description": "Group discussion of the January reading selection.",
  "book_id": "{book_id}"
}
```

The `club_id` property associates the event with
the club. The `book_id` property associates the
event with the reading selection.

### Expected result

The server returns a `201 Created` status code
and the newly created event record.


## Step 5: Verify the club information

Send the following GET requests to verify that
the club, reading selection, and event were
successfully created and associated.


Replace `{club_id}` in the following requests with
the club identifier returned in Step 2. Use the
book identifier returned in Step 3 to verify the
associated records.

### Retrieve the new club

```http
GET http://localhost:3000/clubs/{club_id}
```

Confirm the following:

- The response returns `200 OK`.
- The `name` property is set to
  `Philadelphia Comic Book Club`.
- The `id` property matches the identifier
  returned in Step 2.

### Retrieve the club's reading selections

```http
GET http://localhost:3000/books?club_id={club_id}
```

Confirm the following:

- The response returns `200 OK`.
- Saga, Vol. 1 appears in the returned array.
- The book's `id` property matches the identifier
  returned in Step 3.
- The `club_id` property matches the identifier
  returned in Step 2.

### Retrieve the club's scheduled events

```http
GET http://localhost:3000/events?club_id={club_id}
```

Confirm the following:

- The response returns `200 OK`.
- The discussion event appears in the returned array.
- The `club_id` property matches the identifier
  returned in Step 2.
- The `book_id` property matches the identifier
  returned in Step 3.

## Summary

You have completed the following tasks:

- Registered a new comic book club.
- Added a book to the club's reading list.
- Scheduled a discussion event.
- Associated resources using unique identifiers.
- Verified the newly created resources.

## Next steps

- Add additional reading selections.
- Schedule additional club events.
- Update event details using PATCH.
- Submit anonymous book suggestions.

## Related resources

- [Quick Start](quickstart.md)
- [POST](post.md)
- [GET](get.md)
- [PATCH](patch.md)
- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
