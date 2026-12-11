# Engine Finance Reports Updates 11 Dec

Epic **SD-3670**. Agreed with Matthew and John, 11 Dec 2026.
- **SD-3671**: Client Billing: calendar-month Subscribed Hours and Subscription (pro-rated); Capacity Hours Worked → Normal Hours.
- **SD-3672**: Payroll Checklist: calendar-month Subscribed Hours and Client Subscription (pro-rated); Grand Totals align.
- Engineer Invoicing and SFM Supplier Upload: **no change**.

## Rule (calendar month, pro-rated in the start month)
- First period (definition): activation date → last day of the following month.
- Start month: value = plan × f, where f = (days in month − start day + 1) ÷ days in month. Round to 2 dp.
- Every later month: the full plan (Manage Subscription).
- Months before activation: 0.
- Worked example, Back End (EUR 2,880 / 20h, activated 26 Nov 2026, f = 5/30):
  - 2026-11: 3.33h, EUR 480.00
  - 2026-12: 20h, EUR 2,880.00
  - First period total: 23.33h, EUR 3,360.00 (dev's 3,238.40 = 23 × 140.80 is outdated).

Prototype: `prototype/index.html` → Internal → Channel & Billing → Download a report. Helper `monthPlan(vb, k)` in the logic class implements the rule.

## Change log
- **2026-12-11:** Created.
