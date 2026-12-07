# SD-3666 — Engineer Work Log: Hours type field (BE)

Epic: SD-3665. Requirements: `specs/hours-type/REQUIREMENTS.md`. Prototype: `prototype/index.html` (Castillians Platform Engine).

## Data model
- `work_log_entries.hours_type` — enum/text, NOT NULL, default `'normal'`. Allowed: `normal`, `on_call`, `emergency`.
- Migration: backfill all existing rows to `normal`.
- Allowed values live in one place (enum or config list). The **selectable** list can later be reduced to `[normal]` without invalidating stored `on_call` / `emergency` rows: validation of *new writes* uses the selectable list; reads accept all historic values.

## API
- **Create entry** (existing endpoint, SD-3455): accepts optional `hoursType`. Missing → `normal`. Not in selectable list → `400 { field: "hoursType" }`.
- **Edit entry** (existing endpoint, SD-3456): accepts optional `hoursType`. Same validation. Same edit window as hours/description (closed period → 409/403 as today).
- **All entry reads** (engineer, internal, manager list/detail endpoints) return `hoursType`.
- Optional: `GET /work-log/hours-types` → `[{ value, label }]` for the FE dropdown, so options can be removed server-side.

## Edit history
- On create: the Created record stores `hoursType`. Rendering adds "(On Call)" / "(Emergency)" for non-normal.
- On edit: when `hoursType` changes, add a diff `{ field: "hoursType", from, to }` to the same history record as any hours/description diffs in that save.
- A save where nothing changed creates no record (as today).

## Business rules
- **Capacity / allocation / overage:** hours of every type count identically. No calculation reads `hours_type` (hours used, remaining, allocation %, 120% threshold, blocking at allocation, overage approval).
- **Approval:** unchanged. Auto-approval / approval-required depends on hours vs allocation only, never on type.
- **No rates:** nothing in earnings, invoices, billing, payroll or SFM reads `hours_type` except the report columns in SD-3668.
- No Zoho sync.

## Tests
- Create without `hoursType` → stored `normal`.
- Create with `on_call` → stored; returned on all read endpoints.
- Create with `overtime` → 400.
- Edit type only → history record with one `hoursType` diff.
- Edit hours + type → one history record, two diffs.
- Edit in closed period → rejected as for hours.
- Hours remaining / overage decision identical for a 4h Normal vs 4h Emergency entry.
- Migration: all pre-existing rows read as `normal`.
