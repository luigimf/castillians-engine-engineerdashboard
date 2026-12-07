# SD-3667 — Work log lists: On Call / Emergency labels (FE)

Epic: SD-3665. Depends on SD-3666. Prototype: `prototype/index.html` (Castillians Platform Engine).

## Label
- Component: existing StatusBadge, **danger** variant, same size as the approval label in the row (tight badge props used for approval labels).
- Text from the shared label map (SD-3666 FE): `on_call` → **On Call**, `emergency` → **Emergency**. `normal` → no label rendered.
- Layout: wrap the type label and the approval label in one inline-flex group, `align-items: center`, `gap: 8px`, `flex: none`. Type label first (left), approval label second. The group takes the approval label's current slot, so row layout is unchanged.
- No tooltip, not clickable.
- Re-renders from entry data, so it updates on edit (including back to Normal → removed).

## Where (all four lists)
| # | Surface | Prototype route |
|---|---|---|
| 1 | Engineer → Work Log → Entries | Engineer → Work Log |
| 2 | Internal → Engagements → Work Logs tab: list + engineer Work Log page (*View work log*) | Internal → Engagements → Work Logs |
| 3 | Internal → Engagements → Virtual Benches tab → bench accordion → Work Logs | Internal → Engagements → Virtual Benches → expand bench |
| 4 | Manager → V Benches → bench page → Engineer Work Logs | Manager → V Benches → Core Platform |

Demo data: current-month entries for Maria Borg (On Call), Sarah Grech (Emergency), Daniel Vella (On Call).

## Not changed
Filters, sorting, counts, pagination (10 per batch with "See more (n remaining)" on Internal Work Logs), edit history (text only), Invoices page.

## QA
1. On Call entry shows red **On Call** left of its approval label on all four surfaces.
2. Emergency entry shows red **Emergency** likewise.
3. Normal entries show no extra label.
4. Edit an entry from On Call → Normal: label disappears everywhere after refresh / refetch.
5. Long descriptions and narrow widths: labels stay on one line (`white-space: nowrap`), row doesn't overflow.
