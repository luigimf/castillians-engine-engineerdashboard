# SD-3672 — Payroll Checklist: calendar-month pro-rata (BE)

Epic SD-3670.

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

## Bench (client) row
| Column | Value |
|---|---|
| Subscribed Hours | Month's plan hours (rule above). _Outdated on 11 Dec. Previously (dev): whole first period (Back End 23)._ |
| Subscription Rate | Hourly rate (unchanged, SD-3645). |
| Client Subscription | Month's plan price (rule above). _Outdated on 11 Dec. Previously (dev): whole first period (Back End 3,238.40)._ Equals the Client Billing Subscription for the same bench and month. |
| Client Overage | Unchanged. |

## Grand Totals
- Client Subscription Grand Total per currency = sum of the month's Client Subscription values in that currency.
- Supplier Invoice and Client Overage totals sum their rows (unchanged).

## Unchanged
Engineer rows (paid for calendar-month hours), hours-worked columns incl. On Call / Emergency (SD-3668), process-tracking columns, layout (SD-3645 / SD-3648).

## Tests
0. Bench starting on the 1st → full plan in its start month (no pro-rata).
1. Nov 2026: Back End row → 3.33 / 480.00; Dec → 20 / 2,880.00.
2. Grand Total EUR/USD/GBP Client Subscription = sum of rows.
3. Client Subscription = Client Billing Subscription, same bench/month.
