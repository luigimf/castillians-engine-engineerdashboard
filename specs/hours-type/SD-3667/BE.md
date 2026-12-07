# SD-3667 — Work log lists: On Call / Emergency labels (BE)

Epic: SD-3665. Depends on SD-3666.

## Changes
- Every endpoint feeding the four lists returns `hoursType` on each entry:
  - Engineer work log entries list.
  - Internal Engagements → Work Logs list and engineer work log detail.
  - Internal Engagements → Virtual Benches → bench work logs.
  - Manager bench page → engineer work logs.
- Value is the stored `hours_type` (`normal` for migrated rows). Historic `on_call` / `emergency` values are returned even if later removed from the selectable list.
- No new filters, query params or permissions. Visibility rules per dashboard are unchanged.

## Tests
- Each of the four endpoints includes `hoursType` for Normal, On Call and Emergency entries.
- Payload size / pagination unchanged otherwise.
