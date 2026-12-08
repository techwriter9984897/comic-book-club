
# Suggestions Resource Reference

The Suggestions resource contains information about comic
books proposed for future club reading selections,
including the suggested title, publisher, proposed reading
month, and additional notes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Unique identifier for the suggestion. |
| `club_id` | string | Identifier of the associated club. |
| `title` | string | Title of the suggested comic book. |
| `publisher` | string | Publisher of the suggested comic book. |
| `target_month` | string | Proposed month and year for the reading selection. |
| `notes` | string | Additional information about the suggested comic book or reasons for its recommendation. |

## Example

The following JSON object represents a suggested comic
book for a future reading selection.

```json
{
  "id": "1",
  "club_id": "club-01",
  "title": "Monstress, Vol. 1",
  "publisher": "Image Comics",
  "target_month": "January 2027",
  "notes": "Dark fantasy with strong matriarchal world-building."
}
```

## Related resources

- [Clubs](clubs.md) — The `club_id` property identifies the club associated with the suggestion.
- [Books](books.md) — Contains previous, current, and planned reading selections.
