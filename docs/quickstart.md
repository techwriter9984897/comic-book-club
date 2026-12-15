---
title: Quick Start
layout: default
parent: Getting Started
nav_order: 2    
---
# Quick Start

Get started with the Comic Book Club API by setting
up a local API server and retrieving information
from the database.

## Prerequisites

Before you begin, ensure that you have:

- Node.js and npm installed.
- A terminal or command-line interface.
- A web browser or an API client, such as Postman.

## Step 1: Verify your Node.js installation

Open a terminal and run the following commands to
verify that Node.js and npm are installed:

```bash
node -v
npm -v
```

If installed, each command returns a version number.

If either command is not recognized, download and
install Node.js from [nodejs.org](https://nodejs.org/).


## Step 2: Download the database

Download or clone the [Comic Book Club API GitHub repository](https://github.com/techwriter9984897/comic-book-club)
to your local computer.

Locate the `cbc-db.json` file in the `api` directory
(`api/cbc-db.json`).

This file contains four resource collections:

- `clubs`
- `books`
- `events`
- `suggestions`

Create a backup copy of the database file before
performing operations that modify its contents.


## Step 3: Start the API server

Open a terminal and navigate to the `api` directory
containing `cbc-db.json`.

Run the following command:

```bash
npx json-server@1.0.0-beta.15 cbc-db.json
```

If prompted to install JSON Server, confirm the
installation.

The examples in this documentation were reviewed
against JSON Server version `1.0.0-beta.15` running
on Node.js version `24.24.0`.

The API server is accessible at the following
base URL when running on port 3000:

```text
http://localhost:3000
```

Keep the terminal open while using the API.

## Step 4: Send your first request

Retrieve a list of registered comic book clubs
using the GET method.

The following diagram illustrates how an API client
communicates with the local mock server.

![HTTP request and response between an API client and JSON Server](../assets/images/request-response.svg)

*Figure 1. API request and response sequence.*

### Request

```http
GET http://localhost:3000/clubs
```

To submit this request using a web browser, enter
the following URL in the address bar:

```text
http://localhost:3000/clubs
```

### Expected response

Status code: `200 OK`

The server returns a JSON array containing the
registered comic book clubs.

The initial database contains the Seattle Feminist
Comic Book Club, identified by `club-01`.

## Step 5: Retrieve a club's planned reading selections

Send the following GET request to retrieve the
planned reading selections for the Seattle
Feminist Comic Book Club.

```http
GET http://localhost:3000/books?club_id=club-01&status=planned
```

### Expected response

Status code: `200 OK`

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

The `club_id` query parameter identifies the club.
The `status` query parameter filters the results
to include only planned reading selections.

## Stop the API server

To stop the local API server, return to the
terminal running JSON Server and press `Ctrl+C`.

## Troubleshooting

| Issue | Recommended action |
| --- | --- |
| Node.js or npm command not recognized | Verify that Node.js is installed. |
| Database file not found | Verify the filename and current working directory. |
| Unable to connect to the API | Verify that JSON Server is running. |
| Port 3000 is unavailable | Check whether another application is using the port. |
| Empty response array | Verify the query parameter names and values. |

## Next steps

You are now ready to explore the Comic Book Club API.

- [Create Your Own Comic Book Club](create-your-own-club.md)
- [GET](get.md)
- [POST](post.md)
- [PUT](put.md)
- [PATCH](patch.md)
- [DELETE](delete.md)

## Related resources

- [Clubs](clubs.md)
- [Books](books.md)
- [Events](events.md)
- [Suggestions](suggestions.md)
