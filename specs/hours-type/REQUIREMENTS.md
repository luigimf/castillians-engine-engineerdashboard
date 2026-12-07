# Hours type on work log entries (Normal / On Call / Emergency)

Status: **agreed with John, 7 Dec 2026. In Jira:** epic SD-3665 — SD-3666 (field + API), SD-3667 (labels), SD-3668 (report columns). FE/BE specs in `SD-3666/`, `SD-3667/`, `SD-3668/`. Prototype: `Castillians Platform Engine.dc.html`.

Replaces the earlier overage-rates / On Call rates proposal (withdrawn 4 Dec): **no rates are added or applied.** Hours type is a text tag only. Cases that need different pay or billing are handled by hand by Finance, from the monthly report below, so launch isn't delayed for low-volume cases.

## 1. Engineer dashboard: Work Log
- New **Hours type** field directly under **Hours** in Log Hours and in the Edit entry modal. Design-system dropdown (not a native select): Normal, On Call, Emergency.
- **Default is always Normal.** It resets to Normal after each entry is logged.
- Engineers can change the type when editing an entry, within the same editing rules as hours and description (locked once the billing period closes).
- Edit history records the change as its own diff, e.g. *Edited: Hours type changed. Hours type: Normal → On Call.* An entry created as On Call / Emergency shows it in the Created line: *4 hours logged (On Call)*.

### Hourly rate tooltip
- Work Log → Overview → **HOURLY RATE (<currency>)** gets an info tooltip: "Your agreed hourly rate for this bench, paid in this currency. If your contract covers On Call or Emergency hours, our team will make any pay adjustments for you." (SD-3666.)

## 2. Labels
- Entries tagged **On Call** or **Emergency** show a red label (StatusBadge, danger) beside the approval label (Auto-approved / Manually approved / Approval required).
- **Normal shows no label.**
- Applies everywhere entries are listed: Engineer → Work Log entries; Internal → Engagements → Work Logs tab and the engineer's Work Log page; Manager → bench page → Engineer Work Logs.
- **No change to the engineer's Invoices page.**

## 3. Rules
- On Call and Emergency hours **count toward capacity, the engineer's allocation and the overage threshold** exactly like Normal hours.
- **No extra approval.** They follow the normal auto-approval rules.
- No rate, multiplier or amount is attached anywhere (work log, invoices, payroll, SFM, client billing, engineer invoicing).

## 4. Reports
_Outdated on 7 Dec. Previously: "A separate month-end email (On Call & Emergency Hours) to sharedservices@castillians.com and jborg@castillians.com, with its own spreadsheet: one row per activated engineer per Virtual Bench (Name, Surname, Client, V Bench Name, V Bench Index Number, On Call Hours, Emergency Hours), also downloadable on demand from Download a report."_

Replaced the same day (John): **no separate email or report.** The hours type is added as columns to two existing system-generated reports instead. The columns are numeric, synced with the work log entries (counted hours only), and tell our team how many On Call / Emergency hours per engineer per bench were taken from the capacity plan.

**Client Billing** (one row per Virtual Bench)
- New columns **On Call Hours** and **Emergency Hours**, after the hours-worked column (*Capacity Hours Worked* in the live report).
- Capacity Hours Worked stays the **total**. On Call and Emergency hours are **included in it**, not added on top.
- Bench totals across all its engineers, for the bench's billing period as now.

**Engineer Invoicing** (one row per engineer per Virtual Bench)
- The hours column becomes three: **Normal Hours**, **On Call Hours**, **Emergency Hours**, matching the three options on the work log entry.
- Normal Hours is Normal-tagged hours only. **Normal + On Call + Emergency = total hours logged.**
- Earnings are unchanged: total hours × rate. No rate or multiplier is applied by type.
- Calendar month, as now.

**Both reports**
- Show **0**, never a blank cell, when there are no hours of that type. (Dev note: numeric cells, so the columns sum in Excel.)
- The month-end emails carry the columns. The on-demand downloads (Channel & Billing → Download a report, Engagements → Download Engineer Invoicing) show the same columns with **data to date**, like every other figure in those downloads.
- Payroll Checklist and SFM Supplier Upload are unchanged.

## 5. Test
1. Log 4h as On Call: red **On Call** label shows on the entry on Engineer, Internal (both views) and Manager; the approval label is unchanged.
2. Log a Normal entry: no type label.
3. Edit the On Call entry to Emergency: label updates; edit history shows *Hours type: On Call → Emergency*.
4. Hours used, hours remaining, allocation and overage figures include the On Call hours.
5. _Outdated on 7 Dec. Previously: "Download the On Call & Emergency Hours report… / the email arrives at both addresses with the attachment."_
5. Download Client Billing mid-month: On Call Hours and Emergency Hours show the bench totals to date, 0 where none, and are included in Capacity Hours Worked.
6. Download Engineer Invoicing: Normal + On Call + Emergency equals that engineer's hours on that bench; earnings are total hours × rate.
7. Edit an entry's type and re-download: the columns move accordingly.

## Change log
- **2026-12-07:** Hourly rate tooltip added to the engineer Overview card (SD-3666).
- **2026-12-07:** Jira epic SD-3665 created with SD-3666, SD-3667, SD-3668 (Castillians Engine release, Patrick, Highest / p1). Per-story FE/BE specs added. Label text standardised to "On Call".
- **2026-12-07:** Separate month-end email and report removed. On Call / Emergency Hours added as columns to Client Billing (included in the total) and Engineer Invoicing (Normal / On Call / Emergency replaces the hours column). Zeros shown as 0. On-demand downloads show data to date.
- **2026-12-07:** Created. Agreed with John: hours type tag (Normal default, On Call, Emergency), red labels, no rates, no Invoices page change, monthly report to Shared Services + John.
