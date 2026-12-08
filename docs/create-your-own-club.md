---
title: Create Your Own Club
layout: default
nav_order: 11
---

# Create Your Own Comic Book Club

This tutorial demonstrates how to register a new comic
book club, add a reading selection, and schedule a
discussion event using the Comic Book Club API.

## Prerequisites

Before beginning this tutorial, ensure that:

- Node.js is installed.
- You have a local copy of the `cbc-db.json` database file.
- You have an API client, such as Postman, for sending
  HTTP requests.
- You have a backup copy of the database file.

## Step 1: Start the API server

Open a terminal and navigate to the directory
containing `cbc-db.json`.

Run the following command:

```bash
npx json-server cbc-db.json
```

The API is accessible at:

```text
http://localhost:3000
```

## Step 2: Register a comic book club

Send a POST request to create a new comic book club.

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

### Expected result

The server returns a `201 Created` status code
and the newly created club record, including a
unique club identifier.

Copy the value of the `id` property. You will
need this identifier in the following steps.

For this tutorial, assume the returned identifier
is `club-02`. Replace this value with your actual
club identifier in subsequent requests.

## Step 3: Add a reading selection

Send a POST request to add the club's first
comic book to its reading list.

### Request

```http
POST http://localhost:3000/books
Content-Type: application/json
```

### Request body

```json
{
  "club_id": "club-02",
  "title": "Saga, Vol. 1",
  "publisher": "Image Comics",
  "reading_month": "January 2027",
  "status": "planned"
}
```

### Expected result

The server returns a `201 Created` status code
and the newly created book record.

Copy the value of the book's `id` property.

For this tutorial, assume the returned book
identifier is `110`. Replace this value with
your actual book identifier in the next step.

## Step 4: Schedule a discussion event

Send a POST request to schedule a discussion
event for the selected comic book.

### Request

```http
POST http://localhost:3000/events
Content-Type: application/json
```

### Request body

```json
{
  "club_id": "club-02",
  "title": "Monthly Discussion: Saga, Vol. 1",
  "event_type": "discussion",
  "date": "January 31, 2027",
  "time": "5:00 PM PST",
  "location": "Local Library",
  "description": "Group discussion of the January reading selection.",
  "book_id": "110"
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
successfully created.

### Retrieve registered clubs

```http
GET http://localhost:3000/clubs
```

Verify that the new club appears in the response.

### Retrieve the club's reading selections

```http
GET http://localhost:3000/books?club_id=club-02
```

Verify that Saga, Vol. 1 appears in the response.

### Retrieve the club's scheduled events

```http
GET http://localhost:3000/events?club_id=club-02
```

Verify that the discussion event appears in
the response.

Replace `club-02` with your actual club identifier
when sending these requests.

Each successful GET request returns a `200 OK`
status code.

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

- [POST](post.md)
- [GET](get.md)
- [PATCH](patch.md)
- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
