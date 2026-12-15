---
title: Overview
layout: default
parent: Getting Started
nav_order: 1
---

# Comic Book Club API Overview


The Comic Book Club API is designed for independent
comic book clubs to manage their reading histories,
meeting schedules, and book suggestions without
requiring personal member information.

## Key features

- Club Management: Register independent clubs without personal member data.
- Reading Archives: Track past, current, and planned selections.
- Event Schedules: Retrieve and manage scheduled
  activities, including dates, times, and locations.
- Book Suggestions: Submit proposed reading selections without requiring submitter identification.

## Resources

| Resource | Description |
| --- | --- |
| [Clubs](clubs.md) | Store club profiles, meeting formats, locations, and recurring meeting schedules. |
| [Books](books.md) | Manage completed, current, and planned reading selections associated with a club. |
| [Events](events.md) | Manage individual scheduled club activities and associated reading selections. |
| [Suggestions](suggestions.md) | Submit and retrieve proposed reading selections. |

## Resource Relationships
![API resource relationships](../assets/images/resource-relationships.svg)

## Getting started

The documentation examples use a local mock API
server running at `http://localhost:3000`.

Refer to the [Quick Start](quickstart.md) guide to
configure the local server and submit your first
API request.

The local mock server may not enforce all validation
or resource relationship rules described in the
API documentation.