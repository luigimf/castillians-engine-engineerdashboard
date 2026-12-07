# SD-3668 — Reports: On Call / Emergency hours columns (BE)

Epic: SD-3665. Depends on SD-3666. Related: SD-3468 (Client Billing), Engineer Invoicing (SD-3574 area). See also `specs/internal-dashboard/SD-3468/BE.md` → "Hours type columns".

## Source data
Counted entries only (auto-approved / approved; pending and declined excluded, as today), in the report's existing period, grouped by `hours_type`.

## Client Billing (one row per Virtual Bench)
| Column | Change |
|---|---|
| Capacity Hours Worked | **Unchanged — total** of all counted hours (Normal + On Call + Emergency). |
| **On Call Hours** | New, immediately after Capacity Hours Worked. Sum of `on_call` hours for the bench, all engineers. |
| **Emergency Hours** | New, after On Call Hours. Sum of `emergency` hours for the bench, all engineers. |
| Everything else | Unchanged (subscription, overage, billing, totals). |

Grand-total rows: new cells empty.

## Engineer Invoicing (one row per engineer per Virtual Bench)
| Column | Change |
|---|---|
| Hours (single column) | **Replaced** by three columns: |
| **Normal Hours** | Sum of `normal` hours for that engineer on that bench. |
| **On Call Hours** | Sum of `on_call` hours. |
| **Emergency Hours** | Sum of `emergency` hours. |
| Rate, Earnings | Unchanged. **Earnings = (Normal + On Call + Emergency) × rate.** |

Invariant: Normal + On Call + Emergency = the engineer's total counted hours on the bench (= the old Hours value). Period: calendar month, as today. Total rows: new cells empty.

## Both reports
- Numeric cells. **0 when none — never blank or null.**
- Month-end auto-send (same run as the other reports) and on-demand downloads produce the same columns.
- On-demand downloads show **data to date** for the selected period.
- Closed periods re-run byte-identical (SD-3468 §G5). A type edited inside the open period is reflected in the next download.
- Payroll Checklist and SFM Supplier Upload: **no change**.
- No new report, email or recipient.

## Tests
1. Bench with 0 On Call / Emergency → both new Client Billing cells = 0; Capacity Hours Worked unchanged vs before.
2. Bench with 10h Normal, 4h On Call, 2h Emergency → Capacity Hours Worked 16, On Call 4, Emergency 2.
3. Engineer Invoicing, same engineer → Normal 10, On Call 4, Emergency 2; Earnings = 16 × rate.
4. Pending entry tagged Emergency → excluded until approved.
5. Edit an entry Normal → On Call mid-month → next on-demand download moves the hours between columns.
6. Closed period re-run → identical file.
7. Opening each file in Excel: new columns sum correctly (numeric, no text).
