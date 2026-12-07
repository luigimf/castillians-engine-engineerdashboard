# SD-3666 — Engineer Work Log: Hours type field (FE)

Epic: SD-3665. Requirements: `specs/hours-type/REQUIREMENTS.md`. Prototype: `prototype/index.html` (Castillians Platform Engine). Engineer → Work Log.

## Scope
Add **Hours type** to the engineer's Log Hours form and the Edit entry modal, and show type changes in edit history. No rates anywhere.

## Log Hours form
- Field order: Date → Hours → **Hours type** → Work description → (overage / blocking note) → Log Hours button.
- Label: **Hours type** (same label style as Hours: Bricolage 400 16px, ink-900, 8px gap to field).
- Control: design-system dropdown, never a native `<select>`.
  - Trigger: same field style as the Hours input beside it in the form (full width, 50px, 2px border `var(--border)`, ink border when open, `var(--radius-sm)`), Montserrat 500 15px, chevron 11×8 rotating 180° on open (300ms, `cubic-bezier(0.35,0,0.25,1)`).
  - Panel: absolute, 4px below trigger, full trigger width, white, 12px radius, `inset 0 0 0 1px #E5E5E5, 0 4px 41px rgba(0,0,0,.1)`, 4px vertical padding, z-index above form.
  - Rows: 10px 15px padding, Montserrat 14px 500; hover `#F2F2F2`; selected row `#F2F2F2` / 600.
  - Closes on option pick, outside click and Esc.
- Options in order: **Normal**, **On Call**, **Emergency**. Read from one constant list (see BE `GET /work-log/hours-types` or a shared enum) so removing options later is a one-line change.
- Default **Normal** on load; reset to **Normal** after a successful submit (with hours and description).
- No validation state: the field always has a value.
- Sent on submit as `hoursType` (`normal` | `on_call` | `emergency`).
- No effect on the overage / allocation notes: they are calculated on hours only, whatever the type.

## Edit entry modal
- Same dropdown, placed under Hours, pre-filled with the entry's current type.
- Editable under the same rules as Hours and Description (closed period → read-only, as today).
- Save sends `hoursType` with the other fields. A type-only change is a valid edit.

## Edit history
- Created line: Normal → unchanged (*Created: 5h logged*). On Call / Emergency → append the type: *Created: 4h logged (On Call)*.
- A type change shows as its own diff, in the same pattern as Hours / Description:
  - Title: **(Edited) Hours type changed** (or combined title when several fields change in one edit, as today: *Hours and hours type changed*).
  - Diff line: `Hours type  Normal → On Call`.
- History is rendered from BE history records (SD-3456 pattern); FE only maps `field: "hoursType"` to the label "Hours type" and values via the label map below.

## Label map (shared with SD-3667)
```
normal    → "Normal"
on_call   → "On Call"
emergency → "Emergency"
```
Unknown values fall back to the raw value. Never crash.

## Overview card: Hourly rate tooltip (added 7 Dec)
- Engineer → Work Log → Overview: add an info tooltip to **HOURLY RATE (<currency>)**, same component and style as the HOURS REMAINING / HOURS LOGGED tooltips (18px grey "i" dot, 6px gap after the title, hover #9C9C9C, tooltip on hover/focus).
- Copy: "Your agreed hourly rate for this bench, paid in this currency. If your contract covers On Call or Emergency hours, our team will make any pay adjustments for you."
- The currency in the title stays the bench's currency (unchanged).
- Side effect: the title row now matches the height of the titles that already have a dot, so all Overview values line up.

## Out of scope
Entry labels in lists (SD-3667), reports (SD-3668), Invoices page (no change).

## QA
1. Open Log Hours: Hours type shows **Normal**.
2. Pick On Call, log 4h: the entry is created; the form resets to Normal.
3. Created line reads *4h logged (On Call)*.
4. Edit the entry → Emergency only: saves; history shows *Hours type On Call → Emergency*.
5. Edit hours and type together: both diffs show under one edit.
6. Dropdown closes on outside click and Esc; keyboard focusable.
7. Closed-period entry: type is read-only, like hours.
8. Overage note / blocking note behave exactly as for Normal hours.
9. Hover / focus the "i" beside HOURLY RATE: tooltip shows the copy above; values on the row are aligned.
