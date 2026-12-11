# SD-3671 — Client Billing: calendar-month pro-rata (BE)

Epic SD-3670. Supersedes the SD-3468 BE "first period billed once at close" rule (change of 29 Oct) for Client Billing.

## Rule (calendar month, pro-rated in the start month)
- First period (definition): activation date → last day of the following month.
- Start month: value = plan × f, where f = (days in month − start day + 1) ÷ days in month. Round to 2 dp.
- Every later month: the full plan (Manage Subscription).
- **Start on the 1st** (added 11 Dec): no pro-rata and no extended first period — the start month is the full plan (e.g. Back End starting 1 Jan: 20h, EUR 2,880.00) and every month after is the same.
- Months before activation: 0.
- Worked example, Back End (EUR 2,880 / 20h, activated 26 Nov 2026, f = 5/30):
  - 2026-11: 3.33h, EUR 480.00
  - 2026-12: 20h, EUR 2,880.00
  - First period total: 23.33h, EUR 3,360.00 (dev's 3,238.40 = 23 × 140.80 is outdated).

## Columns
| Column | Value |
|---|---|
| Subscribed Hours | Month's plan hours (rule above). |
| **Normal Hours** (was Capacity Hours Worked) | Normal-tagged counted hours only. _Outdated on 11 Dec. Previously: total hours incl. On Call / Emergency (SD-3668)._ |
| On Call Hours / Emergency Hours | Unchanged (SD-3668). Normal + On Call + Emergency = hours worked. |
| Overage hours | max(0, hours worked − Subscribed Hours for the month). |
| Subscription | Month's plan price (rule above). Never 0 in the start month. |
| Overage Billing | Overage hours × overage rate (1.25 × blended, BE-06). |
| Channel total per currency | Sum of the month's rows. |

- Every subscribed bench has a row in every month from its start month.
- Numeric cells, 0 never blank. On-demand = data to date. Closed months re-run byte-identical.

## Tests
0. Bench starting on the 1st → full plan in its start month (no pro-rata).
1. Back End, Nov 2026 → Subscribed Hours 3.33, Subscription 480.00.
2. Back End, Dec 2026 → 20, 2,880.00.
3. Bench activated on the 1st → full plan in its start month.
4. Feb (28 days), start 15 Feb → f = 14/28.
5. Normal + On Call + Emergency = hours worked; header reads "Normal Hours".
6. Channel totals = sum of rows.
