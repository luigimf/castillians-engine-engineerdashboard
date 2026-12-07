# Castillians Platform — Engineering Brief

Scope of work represented by the interactive prototype (`Castillians Platform.dc.html`).

> **How to read `BE-nn`.** The requirements below are numbered **BE-01 … BE-30** and are cited by that number from every Jira story and spec folder — "BE-30" means the section in **this file**, not a `BE.md` in a spec folder. A spec folder's `BE.md` is the backend spec for one story; a `BE-nn` is a platform rule here. Likewise `INT-nn` for integration points and `§G` for the interaction patterns.

Estimates assume 1 backend + 1 frontend engineer working in parallel, Angular 11 portal + existing API, Zoho as source of truth for client and currency data.

**How to read this document.** Section A is the backend specification: every rule carries a stable ID (`BE-xx`), the integration it touches, and testable acceptance criteria. These are written to be converted into Jira items one-to-one. Sections B–E describe the UI work per dashboard. Section F covers effort and risk.

---

# A. Backend specification

## A1. Integration points

These are the existing systems the prototype's data must read from and write back to. Nothing below should be re-entered or hardcoded in the new modules.

| Ref | System | Field / surface | Direction |
|---|---|---|---|
| INT-1 | Zoho CRM | Client record → `Parent Brand` | Read → builds the channel hierarchy |
| INT-2 | Zoho CRM | Client record → currency field | Read → drives all money formatting |
| INT-2a | Internal Dashboard | Manage Subscription → bench Currency (added 4 Nov, SD-3623) | Overrides INT-2 for that bench: drives the Manager dashboard money and Client Billing for it |
| INT-3 | Zoho CRM | Client record → client type (SI, VAD/VAR, Enterprise) | Read → tags on the Channel page |
| INT-3b | Zoho CRM | Client record → finance block: Client Code, VBench Code, Entity Code, SFM A/C, Nominal Account (subscription + overage), VAT Code | Read → month-end finance export (BE-23) |
| INT-3c | SFM | Supplier record → Company Name, SFM A/C, Nominal Account, VAT Code, Payment Type, IBAN, BIC | Read → month-end finance export (BE-23) |
| **INT-11** | **SFM (Shireburn)** | **Supplier invoice batch — as a generated .xlsx file, uploaded to SFM by hand** | **None. There is no integration: the platform produces the file and a team member uploads it. All reference data comes from Zoho instead (INT-3b, INT-3c). See §A6.** |
| INT-4 | Zoho CRM | Contact / account records | Write → org member deletion must delete in Zoho |
| INT-5 | Internal Dashboard (live) | Manage Subscription modal → `Included Hours` | Read → capacity plan for every dashboard |
| INT-5b | Internal Dashboard (live) | Manage Subscription modal → per-bench Start Date + Auto-Renew Date, in the `AUTO-RENEW DATE` accordion (BE-07) | Read → billing cycle, capacity and loggable dates, resolved per bench |
| INT-6 | Internal Dashboard (live) | Manage Subscription modal → `Purchased Hours` | Write ← derived overage writes back here |
| INT-7 | Internal Dashboard (live) | Manage Subscription modal → `Configured Blended Hourly Rate` | Read → rate shown to Internal + Manager |
| INT-8 | Internal Dashboard (live) | Manage Subscription modal → Core / Additional Skills | Read → Skills Mix (read-only downstream) |
| INT-9 | Internal Dashboard (live) | Mark-Ups & Discounts tab → `Percentage Mark-up` | Read → derives the engineer-facing rate |
| INT-10 | Internal Dashboard (live) | Manage Client modal → email domains | Read/Write, bidirectional |

---

## A2. Subscription & billing engine

> This is the critical path. Every dashboard reads from it. Build and test it first.

### BE-01 — Subscription record
The manager bench card labels this figure **`SUBSCRIPTION (CUR)`**, beside **`CAPACITY (HRS)`** (renamed from `BILLING (CUR)` and `CAPACITY / MONTH` on 11 Sep — labels only; the figures and their derivations are unchanged). **The unit belongs in the label, never beside the value** — both values render bare. `BILLING (CUR)` remains correct where a figure is a genuinely billed total: the Internal subscription rows and the Channel & Billing breakdowns.

A Virtual Bench subscription holds: `includedHours`, `purchasedHours`, `startDate`, `configuredBlendedRate`, `currency`, `autoRenewDate`, `benchType`, `timeZoneGroup`, `coreSkills[]`, `additionalSkills[]`.

**Acceptance criteria**
- Every field is sourced from the Manage Subscription modal (INT-5 → INT-8); none are duplicated or independently editable in the new modules.
- Currency resolves from the Client record in Zoho (INT-2). No default, no hardcoding.
- `benchType` carries one of **two** values — see the terminology note below.

### Terminology — bench type names (updated 4 Sep)

The two Virtual Bench types have been renamed. `benchType` on the subscription record (BE-01) carries the new values everywhere it is written or read.

| Was | Is now |
|---|---|
| Work From Anywhere | **Global** |
| EU & Data Safe | **Data Regulated** |

_Outdated on 4 Sep. Previously: the two bench types were named "Work From Anywhere" and "EU & Data Safe"._

- The rename is **display terminology only** — the taxonomy is unchanged: still exactly two types, still one per bench, still set once on the bench record and never edited per period.
- **Every surface reads the same two strings**: manager Virtual Benches cards and the new-bench request modal, Internal Engagements bench rows, the Channel page billing rows, the engineer Overview bench tabs, the capacity-quote form, and all bench notification emails.
- Persisted `benchType` values and any stored request records **migrate with the rename** — no surface may show the old string once deployed, including historic periods and closed benches.
- Existing icons and colour treatments per type are unchanged; **only the label changes.**

### BE-02 — Billing cycle
Subscriptions bill on **calendar months**, with one exception for the first period.

- **First period** = `startDate` → last day of the **following** calendar month.
- **Every period after** = a whole calendar month.

**Acceptance criteria**
- A subscription starting 13 Jun has a first period of 13 Jun → 31 Jul; its second period is 1 Aug → 31 Aug.
- A subscription starting on the 1st of a month still gets the two-month first period.
- The period boundaries returned by the API are the same ones the Engineer date picker uses (BE-10).

**Change on 29 Oct — engineer invoicing follows the calendar month (SD-3619)**
- _Outdated on 29 Oct. Previously: the first period (startDate → last day of the following month) governed everything derived from the subscription, engineer invoicing included._
- The two-month first period now governs the **client side only**: capacity, pro-rating (BE-03), approval thresholds and client billing.
- The **supplier side** — engineer invoices, supplier checklist, SFM supplier upload — always runs on **calendar months**. Engineers are invoiced, and paid, for every month they log hours.
- Example: bench starts 10 Oct → client first period 10 Oct – 30 Nov. The engineer is invoiced for 10–31 Oct at the October close and 1–30 Nov at the November close.
- Reconciliation: over a first period, the engineer's calendar-month invoices sum to the client's first-period hours.

### BE-03 — Pro-rated first-period capacity
`firstPeriodCapacity = round(includedHours × (daysRemainingInStartMonth ÷ daysInStartMonth)) + includedHours`

**Acceptance criteria**
- 160 h/month starting 13 Jun (18 of 30 days remaining) → `96 + 160 = 256` h for the first period.
- Subsequent periods return exactly `includedHours`.
- The pro-rated figure is what capacity bars, remaining-hours and approval thresholds all use during the first period.

### BE-04 — Billing floor (internal margin)
The client is billed for the **subscribed capacity regardless of hours logged**. Under-use is never refunded or pro-rated down.

`periodBill = capacity × configuredBlendedRate + overageHours × overageRate`

**Acceptance criteria**
- A bench with 160 h capacity and 78 h logged still bills `160 × rate`.
- The retained difference (capacity − logged) is **never** exposed in any API response consumed by the Engineer or Manager dashboards, and never rendered in the UI.
- Only hours above capacity increase the bill.

### BE-05 — Overage → Purchased Hours
Hours logged above the period capacity become purchased hours.

**Acceptance criteria**
- `purchasedHours = max(0, totalApprovedHours − capacity)`, computed per period.
- The derived value **writes back to the `Purchased Hours` field** in the Manage Subscription modal (INT-6). That field is the billing record — it is not separately keyed in.
- A bench at or under capacity writes `0`.

### BE-06 — Overage multiplier
_Outdated on 7 Dec. Previously: "First-3-months overage multiplier. For the first three months of a subscription, overage hours bill at 1.25 × the configured blended rate." Acceptance criteria previously included "The multiplier and the three-month window are configurable constants, not literals in code" and "Month 4 onwards, overage bills at 1.0 ×."_

Confirmed with John (Finance), 7 Dec 2026: overage hours **always** bill at **1.25 ×** the configured blended rate, for the life of the subscription. There is no three-month window and no 1.0 × rate. Work item to follow.

**Acceptance criteria**
- The multiplier is a **configurable constant**, not a literal in code. There is no time window.
- Overage bills at 1.25 × in every month of the subscription, including month 4 onwards.
- Any surface labelled **"Overage rate"** shows the *multiplied* figure (rate × 1.25), not the raw configured blended rate. The raw rate is only shown where the label says "Blended Hourly Rate".
- Finance signed off the rule on 7 Dec 2026 (John).

### BE-07 — Auto-renew date, **per Virtual Bench**

Each Virtual Bench carries **its own** subscription period. The account-level Start/Expiration pair is removed — one client's benches may run on entirely different cycles, so their teams can be scaled and renewed independently.

**Current behaviour being replaced.** The Manage Subscription modal (Internal → V Benches → Subscriptions) holds **Start Date** and **Expiration Date** in its *Details* section, applying to every bench on the account. Expiration defaults to 180 days (6 months) from the Start Date, with a **Set as indefinite** checkbox.

**Target behaviour**

| Change | Detail |
|---|---|
| **Remove** from *Details* | The account-level Start Date and Expiration Date fields, their helper text, and the **Set as indefinite** checkbox |
| **Add** per bench | A new **AUTO-RENEW DATE** accordion inside each bench's dropdown in *Activate V Benches*, holding that bench's Start Date and Auto-Renew Date |
| **Rename** | **Expiration Date → Auto-Renew Date**, everywhere. One field, one name, matching `autoRenewDate` in the API |
| **Accordion order** | `AUTO-RENEW DATE` → `V BENCH PRICE` → `BLENDED HOURLY RATE` → `MONTHLY ENGINEERING HOURS` → *(remaining accordions unchanged)*. The new one is **first** |

#### Auto-renew date pre-fill

The pre-filled value is the **last day of the sixth full month** after the Start Date. A partial start month does not count as one of the six.

| Start Date | Sixth full month | Pre-filled auto-renew |
|---|---|---|
| 13 January | July | **31 July** |
| 1 March | August | **31 August** |
| 28 February | August | **31 August** |
| 15 September | March (next year) | **31 March** |

This aligns renewal with the month-end billing cycle (BE-02), so a period never closes mid-month and no partial month is billed at renewal.

**Acceptance criteria**
- Every bench stores `startDate` and `autoRenewDate` on its own record; nothing reads an account-level pair.
- The pre-fill is the **last day of the sixth full month** after `startDate`. A start on the 1st still yields six full months — the start month counts only when the subscription begins on its first day.
- The pre-fill is a **suggestion, not a constraint**. An internal user may change it to **any future date**, month-end or not, and the saved value is used verbatim. The backend validates only that it is in the future and after `startDate` — it never recalculates or corrects a manually set date.
- Changing `startDate` re-runs the pre-fill **only while the auto-renew date is untouched**. Once edited manually it is sticky, and a later Start Date change must not silently overwrite it.
- The **Set as indefinite** option moves with the field, per bench. When set, `autoRenewDate` is null and no renewal is scheduled.
- The existing three-select control (day / month / year) is preserved as-is; only its location and label change.
- Two benches on one account can hold different periods with no interaction between them.
- Changing one bench's dates **must not** alter any other bench's period.
- Everything derived from the subscription period is re-derived **per bench** — the billing cycle and pro-rated first period (BE-02, BE-03), capacity (INT-5), and the engineer's loggable date range (BE-10). A bench's engineers see that bench's period, never the account's.
- Both dashboards read the per-bench value: the Internal Channel page's Auto-renew row, and the Manager Subscriptions page.

**Migration.** Existing accounts hold one pair covering all their benches. On release, **copy the account-level Start and Expiration onto every bench verbatim** — each bench inherits the same values it was already effectively running on, so no period changes on the day — then drop the account-level columns. Migrated dates are treated as **manually set**, so a later Start Date edit will not re-run the pre-fill over them. A bench left without dates would silently break its billing cycle, capacity resolution and work-log date bounds.

### BE-08 — Two hourly rates
| Audience | Rate shown |
|---|---|
| Internal + Manager dashboards | `configuredBlendedRate` (INT-7) |
| Engineer dashboard | `configuredBlendedRate ÷ (1 + markup)` where markup comes from INT-9 |

**Acceptance criteria**
- At a 60% mark-up, a configured rate of 95.00 shows engineers 59.38.
- The mark-up is read from the Mark-Ups & Discounts tab at request time; changing it there changes the engineer-facing rate with no deploy.
- The configured rate is never returned to an engineer-scoped API call.

### BE-09 — Money formatting
**Acceptance criteria**
- Currency **codes**, never symbols: `EUR 1,234.56`.
- Exact cents, never rounded to whole units.
- The code appears in the field label where the pattern allows: `BILLING (EUR)` with a bare value.

---

## A3. Work logs

### BE-10 — Loggable date range
An engineer may log hours only within the bench's **current** subscription period.

**Acceptance criteria**
- Future dates rejected.
- Dates in a prior period rejected, with a message naming the current period.
- The calendar view may still **display** prior periods read-only.

### BE-11 — Automatic approval routing
Entries that take a bench over its period capacity are **automatically** sent for internal approval. There is no manual "submit for approval" step.

**Acceptance criteria**
- Entry within capacity → status `auto-approved`, immediately visible on all dashboards.
- Entry that crosses capacity → status `approval required`, appears in the Internal review queue, and an approval-request email fires (BE-20).
- The status transition is recorded in the entry's history with actor `Castillians System`.

### BE-11 — Overage behaviour toggle (per bench)
Each Virtual Bench carries an **Allow Overages** switch that governs what happens when logged hours pass the capacity plan.

**Acceptance criteria**
- **OFF** — logging beyond the capacity plan is refused (hard cap at 100%). No approval flow runs and no overage emails are sent for that bench.
- **ON** — overage tracking, the approval flow and overage emails all become active.
- The switch is set from the bench row on the Internal → Engagements → Virtual Benches tab, with helper text stating what each state does.
- Toggling it re-derives every dependent figure live (engineer ceilings, thresholds, tooltips) with no page reload.

### BE-12 — Engineer allocation shares
When a bench has **more than one engineer**, each engineer's share of the bench is fixed as a **percentage of bench capacity**.

**Acceptance criteria**
- Allocation is **stored and configured as a percentage**, never as raw hours. Rationale: the 20% tolerance is itself a percentage, so a single unit avoids mixed-unit conversion, and shares auto-scale when capacity changes without manual re-entry.
- Shares across a bench **validate to ≤ 100%**; the UI shows a running total and flags any total above 100%.
- Engineers are **never shown the percentage**. Every engineer-facing surface renders the resolved figure in hours — e.g. "you can log up to 44h this period."
- Resolved ceiling = `allocation% × (capacity × 1.20)` when the tolerance applies (Allow Overages ON), and `allocation% × capacity` when it does not.
- Resolved hours update live when bench capacity changes or the overage state flips.

### BE-13 — Approval thresholds (only when Allow Overages is ON)
Approval applies **only** to hours exceeding the 100% capacity plan.

**Acceptance criteria**
- **0 → 100%** of capacity: accepted, auto-approved.
- **100% → 120%** (within the 20% tolerance): accepted, **no approval required**.
- **Above 120%**: **manual approval required** before those hours are accepted.
- At **90% of capacity**, an automated email fires to **both the client and Castillians**, warning that overages are about to trigger. Sent once per bench per period.
- With the toggle OFF none of the above runs — the entry is simply refused at 100%.
- Status indicators on Internal work-log entries, and the engineer's threshold tooltip and in-form note, all reflect these bands.

**Threshold notification matrix.** Which thresholds notify whom depends entirely on the bench's overage mode. Each fires at most **once per bench per period**.

| Overage mode | Threshold | Internal | Manager | Why |
|---|---|---|---|---|
| **Off** | 90% of plan | ✓ | ✓ | Logging will be blocked at the plan — both sides need warning |
| **Off** | 100% of plan | ✓ | ✓ | Work is now blocked; the client must act to continue |
| **On** | 100% of plan | ✓ | — | Hours keep flowing inside the tolerance, so this is operational only. The client is **not** alerted |
| **On** | 120% of plan | ✓ | ✓ | Entries now queue for approval — this affects the client commercially |
| **Unlimited** | any | — | — | **No notifications.** The client has pre-authorised everything; there is no threshold to announce |

**Acceptance criteria**
- Switching a bench between modes changes which emails are armed, with no other configuration.
- Turning **Unlimited** on suppresses every capacity notification for that bench, including any already-armed 90% or 100% notice not yet sent this period.
- A bench that crosses two thresholds in one logging action sends only the higher one.

### BE-22 — Month-end finance export (Payroll checklist + SFM batch)

At the **close on the 3rd** of the following month, once all engineer invoices are auto-submitted, an automated email goes to **Shared Services** with a generated `.xlsx` populating the finance master file. It has two sheets.

> **The two templates from Finance are attached to SD-3468** — `Payroll 2026 checklist - Subscription.xlsx` and `SFM Supplier Invoices Upload.xlsx`. They are the **authoritative** column order and header text; the tables below transcribe them. Where a transcription and an attachment disagree, **the attachment wins** — and the transcription is the bug.

**Sheet 1 — Payroll checklist (one row per engineer × Virtual Bench × month)**

The checklist sample carries a **two-row header** (label on row 1, continuation on row 2) and Finance's own working notes in cell comments. Reproduce the header exactly as supplied; the comments are context for us, not content to emit.

| Group | Columns |
|---|---|
| Client | Client Name, Client Code, VBench Code |
| Supplier (engineer) | Supplier, Supplier Company Name, SFM A/C, NAC, Payment Type, VAT Code, Currency |
| Rates | Supplier Rate, Subscription Rate, Overage Rate (1st month) |
| Hours | Normal Hours, Overage Hours |
| Amounts | Invoice Contractor, Client Overage |
| Process tracking | T/Sheet Recvd, T/Sheet Apprvd, INV Calc Posted, Invoice Recvd, Invoice Number, Ready for SFM, Copied to File, SFM Posted, Payment Processed, Payment Checked |

**No carry-over — hours never move between periods (BE-29)**

Hours reach a report **only once approved**, and that one approval drives **both** sides. Combined with the close model in **BE-29** — approvals up to the 3rd file against the period the hours were **worked** in, and anything unresolved is automatically declined — hours can never move between months.

**Acceptance criteria**
- A period's file contains **that period's hours and nothing else**. There is no `Period Earned`, no `Period Billed` and no carry-over column, because there is nothing for them to distinguish.
- For every period, **the client hours and the supplier hours are identical**. The engineer invoices us for the month they worked; we bill the client for the same month. A period where the two differ is a defect, not a rounding matter.
- **Nothing is ever back-dated into a closed period**, and nothing is ever pushed forward out of an open one.
- Entries auto-declined at the close (BE-29) enter **no** report on either side, so both sides stay symmetric.
- The month-end email body names what was auto-declined, per engineer and bench — that is the only record of hours that did not make a period.

**Sheet 2 — SFM supplier bulk upload (22 fixed columns, one row per supplier invoice)**

`SYSTEMBOOK · BOOK · BATCH · ENTITYCODE · NACCODE · TRANDATE · DUEDATE · TRANTYPE · PAYTYPE · INTREF · INV NO · PAYEE · DETAILS · ANALYSIS · DISCTYPE · DBCR · VATCODE · CURRENCY · AMOUNT · VATAMOUNT · FAMOUNT · FVATAMOUNT`

**Row 1 must be the column headers exactly as supplied** — SFM parses them to identify the columns. Never reorder, rename, or omit a header, even for a column the platform leaves blank.

Data rows begin at **row 2**. Columns split into two kinds.

**Standard on every line item** — fixed constants, per the supplied sample:

| Column | Value |
|---|---|
| `SYSTEMBOOK` | `P` |
| `BOOK` | `P` |
| `BATCH` | `26` |
| `DUEDATE` | `21` |
| `PAYTYPE` | `24` |
| `PAYEE` | `41` |
| `ANALYSIS` | `25` |
| `VATAMOUNT` | `0` |
| `FVATAMOUNT` | `0` |
| `TRANTYPE`, `INTREF`, `DISCTYPE`, `DBCR` | **blank** — header present, cell empty |

**Populated per line item** — the annotated columns:

**Where each populated column comes from** — transcribed from the annotation rows in John's sample (`SFM Supplier Invoices Upload.xlsx`, rows 3–4):

| Col | Header | Meaning | Source |
|---|---|---|---|
| D | `ENTITYCODE` | Engineer's SFM account number | **Zoho** |
| E | `NACCODE` | SFM nominal account number | **Zoho** |
| F | `TRANDATE` | Invoice date | **Invoice capture** |
| K | `INV NO` | Invoice number | **Invoice capture** |
| M | `DETAILS` | VBench code | **Invoice capture** |
| Q | `VATCODE` | VAT code | **Zoho** |
| R | `CURRENCY` | Billing currency | **Invoice capture** |
| S | `AMOUNT` | Invoice value in EUR | **Invoice capture** |
| U | `FAMOUNT` | Invoice value in foreign currency | **Invoice capture** |

"**Invoice capture**" now means **this platform**: the engineer invoice it generates, or the one the engineer uploaded in its place (BE-27, BE-28). Everything else on the row is either a **Zoho** reference code or a fixed constant.

> ⚠ **The sample's annotation rows are documentation, not data.** Rows 3 and 4 of the template hold the column meanings and their sources. The generated file carries **row 1 (headers) then data from row 2** — never the note rows.


| Column | Header | Meaning | Source |
|---|---|---|---|
| D | `ENTITYCODE` | Engineer's SFM Account Number | **Zoho** |
| E | `NACCODE` | SFM Nominal Account Number | **Zoho** |
| F | `TRANDATE` | Invoice Date | Platform (invoice capture) |
| K | `INV NO` | Invoice Number | Platform (invoice capture) |
| M | `DETAILS` | **VBench Code** | Platform (invoice capture) |
| Q | `VATCODE` | VAT Code | **Zoho** |
| R | `CURRENCY` | Billing Currency | Platform (invoice capture) |
| S | `AMOUNT` | Invoice Value **in EUR** | Platform (invoice capture) |
| U | `FAMOUNT` | Invoice Value **in foreign currency** | Platform (invoice capture) |

**Acceptance criteria**
- Row 1 is byte-identical to the supplied template's header row. Assert this in a test — a renamed header silently breaks the SFM import.
- `DETAILS` carries the **VBench Code** — the bench's V Bench Index Number, the same value as the payroll checklist's VBench Code column. Not a date or a period label.
- `ENTITYCODE` is the **engineer's** SFM account number, read from Zoho per supplier. It is not a client code.
- Every constant above is a **named config value**, not a literal in the generator. `BATCH` in particular is likely to change per run — confirm with Finance whether SFM expects it incremented.
- Blank-by-design columns emit an **empty cell**, never `""`, `null` or `0`.

**AMOUNT vs FAMOUNT — no conversion, ever**

We bill the client and pay the engineer in the **same currency**, so nothing is ever converted. The invoice value is written to whichever column matches its currency, and the other stays `0`.

| Invoice currency | `AMOUNT` (S) | `FAMOUNT` (U) |
|---|---|---|
| **EUR** | the invoice value | `0` |
| **Any other** (GBP, USD) | `0` | the invoice value |

**Acceptance criteria**
- Exactly **one** of `AMOUNT` / `FAMOUNT` is non-zero on any row. Both populated is a defect.
- `CURRENCY` (R) always states the invoice's own currency, whichever column holds the value.
- **No exchange rate is fetched, stored or applied anywhere on the platform.** There is no FX integration, and no rate table.
- A GBP-billed client produces a GBP engineer rate, a GBP invoice, and a GBP `FAMOUNT` — end to end in one currency.

> ⚠ **`PAYEE` changed between template versions** — `29` in the first sample, `41` in this one. If it identifies the supplier it is **not** a constant and must be read per engineer from Zoho. Confirm before build.


**Timing** — the export fires at the **close on the 3rd** of the following month, **not** at the work-log cut-off. The cut-off (23:59 on the period's last day) only stops logging; the **1st–3rd is the review window**, and the export runs once that window closes. Entries **still awaiting a decision at the close are auto-declined** (BE-29) and enter no report — nothing carries into the next month's export.

_Outdated on 17 Sep. Previously: "the export fires at **23:59 on the last calendar day of the month**, which is also the work-log cut-off. It runs **regardless of pending approvals**: entries still awaiting approval at 23:59 are excluded from the run and carry into the next month's export"._

**Why it moved.** An export fired at the cut-off is built from hours that have not finished being reviewed, so its figures can be superseded by an approval taken on the 1st. Firing at the close means every report describes a period whose approvals are final — and it is what makes "no carry-over" (BE-29) true rather than aspirational.

**All four month-end emails are sent by the same close-of-period job**, in this order, so the numbers in each reconcile against a single snapshot:

| # | Email | Recipient | Attachment |
|---|---|---|---|
| 1 | Payroll checklist | Shared Services | `payroll-checklist-YYYY-MM.csv` |
| 2 | SFM supplier upload | Shared Services | `sfm-supplier-upload-YYYY-MM.csv` |
| 3 | Engineer invoicing | Shared Services | `engineer-invoicing-YYYY-MM.csv` |
| 4 | Client billing | Shared Services | `client-billing-YYYY-MM.csv` |

Plus one per engineer: the auto-submitted invoice copy (BE-24).

**Acceptance criteria for the job**
- Scheduled at the **close on the 3rd of the following month (CET)**, after the review window. It must not run at the cut-off, or the figures are built from approvals that are still in progress.
- All four reports are generated from **one snapshot taken at the close**. Generating them sequentially against live state risks an entry landing mid-run and the totals disagreeing between attachments.
- _Outdated on 17 Sep. Previously: "Scheduled at **23:59 local (CET)** on the last calendar day of the month — the same instant the work-log cut-off closes", with the snapshot taken at 23:59._
- The job is **idempotent**: re-running it for a closed period reproduces byte-identical files and does not re-send.
- A failure on any one report does not suppress the others; each is sent independently and failures are alerted.
- Every report is **also downloadable on demand** for the current or any prior period (BE-25) — Finance is never blocked waiting for the scheduled run. On-demand delivers the CSV directly in the browser; **no email is sent for an on-demand download.**

**Acceptance criteria**
- One checklist row per engineer per bench per month — an engineer on three benches produces three rows, each with its own client, rate and currency. Never aggregated (resolves the "different VBs and different clients" concern).
- Hours split into **Normal** (within the capacity plan) and **Overage** (everything beyond 100% of it, including hours inside the 20% tolerance) per BE-13, taken from approved work logs only.
- Supplier amounts use the **engineer-facing rate** (post-mark-up-removal, BE-08); client amounts use the **configured blended rate**. Never mixed.
- Currency per row comes from the relevant party's record — a supplier paid in USD against a client billed in EUR produces two rows in two currencies. **No cross-currency totalling.**
- Process-tracking columns are emitted blank for Shared Services to complete, except those the portal genuinely knows (T/Sheet Recvd, T/Sheet Apprvd).
- The file also serves as the CSV attachment described in BE-20's month-end payroll export.

### BE-29 — Period close, and automatic decline of anything unresolved

Finance's requirement is that **the client is billed in the month the hours were consumed, and the engineer is paid for the hours they worked in that month**. Hours must never move between months. The close model below is what guarantees it.

| Moment | What happens |
|---|---|
| **23:59, last day of the period** | Logging stops. Engineer invoices auto-submit (BE-24) |
| **1st – 3rd** | The review window. Approvals taken here are filed against the period the hours were **worked** in |
| **3rd, the close** | The four reports generate (SD-3468). Anything still awaiting a decision is **automatically declined** |

**Acceptance criteria**
- The close date is the **3rd of the month following the period end**, resolved against that bench's own period (BE-02, BE-03) — never a fixed calendar assumption.
- An approval taken in the review window files against the **period earned**, so both sides land in the right month. Nothing carries over.
- At the close, every entry still awaiting a decision moves to **`auto_declined`**. Its hours count towards **nothing** — not capacity, not remaining hours, not earnings, not client billing, not the supplier checklist.
- The status tag reads **Auto-declined**, in the same danger treatment as Declined. It is a **distinct status from a human decline**, because an auditor asks which it was.
- **There is no reviewer and no message.** No decline panel is shown — an auto-decline has no reason to quote, and inventing one would be a fiction. The entry gains a `Castillians System` history record, _"Automatically declined — not reviewed before the period close"_, timestamped at the close.
- A closed period is **immutable** afterwards. Re-running it reproduces byte-identical output (§G5).
- **The client and supplier hours therefore tally for every period, always.** A period where they differ is a defect.

**Auto-decline is a fallback, not a process.** It exists so a period can always close; it is not how hours are meant to be resolved. Two reminder emails — **three days before** the cut-off and **on the cut-off date** — fire to Human Capital and Shared Services whenever the queue is non-empty, precisely so the close never has to do this.

**An auto-decline is final.** There is no reinstatement path in the product: hours cannot be moved into a later period, because that is precisely the carry-over Finance ruled out. If a genuine error has to be corrected, it is handled **outside the platform** as a manual adjustment by Finance — the platform's records stay a truthful account of what was and was not approved in time.

### BE-23 — Finance reference data

> **Terminology.** In both report templates and in SFM, **"supplier"** and **"contractor"** both mean **the engineer**. The three terms are interchangeable; the reports use supplier/contractor, the platform UI uses engineer.

The export needs static finance fields the portal does not currently hold. These are added as **custom fields in Zoho** under a new **Finance** section on each record type, and **read at export time** — never copied into the portal.

#### Engineer (supplier) — Zoho Finance section

| Field | Feeds |
|---|---|
| Engineer's Name | Checklist `Supplier` |
| Company Name | Checklist `Supplier Company Name` |
| Email Address | Invoice copy recipient (BE-24) |
| SFM Account Number | Checklist `SFM AC` |
| SFM Nominal Account | Checklist `NAC`, SFM `NACCODE` |
| VAT Code | Checklist `VAT Code`, SFM `VATCODE` |
| Currency | Checklist `Currency`, SFM `CURRENCY` |
| Payment Type | Checklist `Payment Type`, SFM `PAYTYPE` |
| Bank IBAN Number | SFM payment rails |
| Bank BIC Code | SFM payment rails |

#### Client — Zoho Finance section

| Field | Feeds |
|---|---|
| Client Name | Checklist `Client Name` |
| Email Address | Billing correspondence |
| SFM Account Number | Client-side SFM posting |
| SFM Nominal Account **Subscription** | Subscription revenue line |
| SFM Nominal Account **Overage** | Overage revenue line — a **separate** code from subscription |
| VAT Code | Client-side VAT |
| Currency | All client-facing money (already INT-2) |
| Payment Type | Client-side posting |
| Bank IBAN Number | Client-side posting |
| Bank BIC Code | Client-side posting |

Some of these already exist on the Zoho records — **audit before creating**, so the same value does not end up in two fields.

#### What comes from the platform, not Zoho

Zoho supplies the *static* finance attributes above. Everything period-specific is computed by the platform and joined at export time:

| From the platform | Source |
|---|---|
| **VBench Code** | The bench's **V Bench Index Number** — the identifier that already exists on the live platform. Not a new sequence |
| **VBench Name** | **New column**, added beside VBench Code, carrying the bench's display name |
| bench type | Bench record |
| Subscription Rate, capacity plan | Manage Subscription (INT-5) |
| Supplier Rate (engineer-facing) | Configured rate ÷ (1 + mark-up), BE-08 |
| Overage Rate (always 1.25 ×) | BE-05, BE-06 |
| Normal Hours, Overage Hours | Approved work logs, split at 100% of plan |
| Invoice Contractor, Client Subscription, Client Overage | Computed amounts |
| Period start and end | Per-bench cycle (BE-02, BE-07) |

#### Row structure

The checklist alternates **one client-level row** carrying the subscription rate and client totals, then **one row per engineer** beneath it with that engineer's supplier detail.

**Acceptance criteria**
- A bench with several engineers produces **one engineer row each**, all beneath the same client row.
- **VBench Code and VBench Name repeat on every engineer row**, not only on the client row — each row must be readable in isolation, since Finance sorts and filters the sheet.
- VBench Code is the **existing V Bench Index Number** from the live platform. Generating a fresh code would break reconciliation against records already keyed on it.
- An engineer on several benches appears once per bench, each occurrence carrying that bench's code, name, rate and hours.

**Acceptance criteria**
- Each field has exactly one system of record. The portal **reads** these values at export time and never stores or re-keys them.
- A missing mandatory field blocks that row from the SFM sheet and is reported in the email body rather than silently exporting a blank.
- An engineer or client with an incomplete Finance section is surfaced **before** the month-end run, not at the close — a validation view listing incomplete records is worth building alongside.
- Both reports are generated from the same Zoho read, so a supplier's currency cannot differ between the checklist and the SFM upload.

#### Open questions on the checklist template

None outstanding.

**Resolved:**
- `Q` is **not populated by the system** — emitted blank.
- `R` is **Client Subscription**, `S` is **Client Overage** — both platform-computed.
- Columns **`T` onwards are filled by hand** by the Castillians team. The platform emits them **blank** and never writes to them: `T/Sheet Recvd.`, `T/Sheet Apprvd.`, `INV Calc Posted`, `Invoice Recvd.`, `Invoice Number`, `Ready for SFM`, `Copied to File`, `SFM posted`, `Payment Process.`, `Payment Checked`, the reviewer column, and `Changes after checking`.
- The client-side payment fields (`Payment Type`, `Bank IBAN`, `Bank BIC`) are **synced per client from the Zoho client profile** — they are read like every other Finance field.

**System of record — agreed.** Client-side fields come from **Zoho** (it already owns the client hierarchy and currency); supplier-side payment fields come from **SFM** (it owns the payment rails).

| Field | Applies to | Source |
|---|---|---|
| Client Name, Client Code | Client | **Zoho** |
| VBench Code | Client | **Zoho** |
| Entity Code (`ENTITYCODE`) | Client | **Zoho** |
| Client SFM Account Number | Client | **Zoho** |
| SFM Nominal Account — Subscription (`NACCODE`) | Client | **Zoho** |
| SFM Nominal Account — Overage | Client | **Zoho** |
| Client VAT Code | Client | **Zoho** |
| Currency | Client | **Zoho** (already the source per BE-01) |
| Monthly Subscription Rate, Overage Rate, Hours Included | Client | Internal Dashboard → Manage Subscription (INT-5 → INT-7) |
| Supplier Company Name | Supplier | **SFM** |
| Supplier SFM Account Number | Supplier | **SFM** |
| Supplier SFM Nominal Account | Supplier | **SFM** |
| Supplier VAT Code | Supplier | **SFM** |
| Payment Type | Supplier | **SFM** |
| Bank IBAN, Bank BIC | Supplier | **SFM** |
| Engineer Name, Email | Supplier | Portal (engineer profile) |
| Rate per hour (engineer-facing) | Supplier | Derived — configured rate ÷ (1 + mark-up), BE-08 |

**Engineering note.** Add a Zoho read for the client finance block (Client Code, VBench Code, Entity Code, SFM A/C, both Nominal Accounts, VAT Code) alongside the existing hierarchy and currency reads — same integration, extra fields. The SFM supplier lookup is new work: keyed on the engineer's supplier record, needed only at export time, so a batch fetch at month-end is sufficient rather than a live per-request call.

### BE-27 — Per-engineer invoice PDFs, zipped

The Engineer invoicing email carries **two** attachments: the spreadsheet breakdown, and a zip holding **one PDF invoice per engineer**.

**Acceptance criteria**
- One PDF per engineer, not per bench — an engineer across three benches gets a single invoice itemised by bench, matching BE-24.
- Filenames sort predictably inside the zip: `surname-forename-YYYY-MM.pdf`. Finance opens these in a file browser, so alphabetical order by surname matters.
- Zip name: `engineer-invoices-YYYY-MM.zip`.
- An engineer who **uploaded their own** invoice (BE-24) has **their PDF** in the zip, not a generated one — the zip is the complete set for the period either way, never a mix of both for the same person.
- Engineers with zero approved hours are **omitted**, not included as a zero invoice.
- Generated from the same **close-of-period snapshot** (the 3rd) as every other month-end report, so the zip and the spreadsheet always reconcile.

#### Invoice PDF template

A simple, standard invoice document, issued **from the engineer to Castille Resources Ltd.** — the engineer is the supplier, we are the customer.

**From (supplier) — read from the engineer's Zoho Finance section (BE-23):**

| Field |
|---|
| Engineer's Name |
| Company Name |
| Email Address |
| SFM Account Number |
| SFM Nominal Account |
| VAT Code |
| Currency |
| Payment Type |
| Bank IBAN Number |
| Bank BIC Code |

**To (customer) — fixed on every invoice:**

> **Castille Resources Ltd.**
> Glandore, City Quarter, Lapp's Quay, Cork City, Ireland
> VAT: MT1765-0137

**One template, three surfaces.** The **same** PDF template renders for:
1. **Download auto-generated invoice** on the Engineer → Invoices page;
2. the **Engineer invoicing** month-end email's zipped per-engineer PDFs;
3. the **blank template** an engineer downloads from the upload modal (BE-28) — identical layout, empty rows.

They must never diverge. Build one renderer and call it from all three.

**Header — auto-generated**

| Field | Rule |
|---|---|
| Invoice date | The period end date |
| Invoice number | `INV00001`, `INV00002`, … — a **single global sequence**, always counting upward |
| Name | The engineer's **full name** |
| Address | Read from Zoho. **Left blank when null** — never a placeholder or "N/A" |

**Line items — one row per Virtual Bench**

| Column | Value |
|---|---|
| Description | `{Bench Name} - {Client Name}` — e.g. **Core Platform - Northmill Bank** |
| Hours | Hours the engineer logged on that bench in the period |
| Rate | That **bench's** engineer-facing rate |
| Amount | Hours × Rate |

**Acceptance criteria**
- The document reads as issued **by the engineer**, not by Castillians on their behalf — supplier details lead, our address sits in the To block.
- The customer block is a **configurable constant**, not hardcoded per invoice. It will change if the billing entity does.
- Description is exactly `{Bench} - {Client}`. Both names, one row per bench.
- The total sums the line amounts and must reconcile with the Invoices page for that period, to the cent.

**Multiple currencies → multiple tables in one PDF**

Currency follows the **client engagement** — bill a client in GBP and that bench's rate is GBP.

- An engineer on benches billed in **different currencies** gets **one table per currency**, each with its own subtotal, **all within the same PDF**.
- Group benches by currency; a currency with one bench still gets its own table.
- **Never** combine currencies into one total, and **never** convert between them.
- Table order is alphabetical by currency code, so successive invoices read consistently.

**Invoice numbering**
- A **single global sequence** across all engineers and all periods — `INV00001` upward. Not per engineer, not per period.
- **Numbers are never reused.** Allocate from a sequence the database owns, not by counting existing invoices, or two concurrent month-end runs will collide.
- Zero-padded to five digits, prefixed `INV`.
- The number on the PDF matches the payroll checklist row for that engineer, so the two reconcile.

**Sourcing**
- Name, address, company name, VAT code, payment type, **IBAN and BIC all read from Zoho** (BE-23) at render time — never copied into the portal.
- Bank details print **in full**; a truncated IBAN makes the invoice unusable.
- A missing mandatory supplier field **blocks that PDF** and is reported in the email body, consistent with BE-23. Never print a blank where an account number belongs. The **address is the exception** — blank is valid.

**Confirmed with Finance:**
- **One invoice number per PDF**, however many currency tables it contains. The subtotals sit under a single number — do **not** allocate one per table.
- **An uploaded invoice does not consume a number.** Where an engineer uploads their own (BE-24), no PDF is generated and the sequence **skips them entirely** — it is not reserved, and the next generated invoice takes the next number in order. The sequence therefore has no gaps.

**Size ceiling.** At current volumes (14 engineers) the zip is a few hundred KB and attaches without issue. Most mail servers reject above ~25 MB, so:
- If the zip exceeds a **configurable threshold**, attach the spreadsheet only and replace the zip with a **secure, expiring download link** in the email body.
- The threshold is a config value, not a literal — it will need tuning as the engineer count grows.

### Pagination — specified per surface

Every list that paginates or truncates must state **its own** page size or reveal threshold. These are product decisions, not defaults for a developer to pick.

| Surface | Behaviour | Size |
|---|---|---|
| Engineer → Work Log → **Entries** (list view) | Paginated, prev/next with "Page N of M" | **5 per page** |
| Internal → Engagements → **Work Logs** | **First 10 shown**, then a "See more (N)" button appends the next 10 | **10 per batch** |
| Internal → Engagements → **bench entry** → Order Form History | Paged, prev/next with "Page N of M" | **5 per page** |
| Internal → Engagements → **bench entry** → Work Logs | Paged, prev/next with "Page N of M" | **5 per page** |
| Internal → **bench detail page** → Work Logs | Paged, prev/next with "Page N of M" | **5 per page** |
| Manager → Virtual Bench → **Engineer Work Logs** | **First 3 shown**, then a "See more (N)" button expands the list; once expanded it paginates | **3 collapsed / 20 per page expanded** |
| Manager → Virtual Bench → **Skills Matrix** | First 12 skills, then "See more" | **12** |

**Acceptance criteria**
- Pagination controls render **only** when the list exceeds one page — never a lone "Page 1 of 1".
- A **newly created entry resets pagination to page 1** on every list showing it, so it cannot land on an unseen page.
- Changing a filter, period or tab resets to page 1.
- Page size is a **named constant** per surface, not a literal buried in a slice expression — these values will be tuned.
- Where a list both truncates and paginates (the Manager bench logs), expanding via "See more" jumps to page 1 of the paginated view; it does not append.
- "See more (N)" states the **remaining** count, not the total.

### Upload UI — platform default

**Every file-upload surface on the platform uses this treatment.** Established on the engineer invoice upload; reuse it rather than designing a new one.

| Property | Value |
|---|---|
| Panel | `--gray-50` fill (`--drop-bg` variable), **8px** radius, **2px solid `--border`** |
| Padding | 26px 24px, contents centred with a 20px gap |
| Badge | 45×45 circular asset (`assets/icons/upload-badge.svg`), rendered as `<img>` — **not** a CSS mask, which would flatten its two-tone fill |
| Label | Bricolage 16px. Lead **weight 600 in `--ink-900`** ("Click to upload"), remainder `#4d4d4d` ("or drag and drop") |
| Hint | Montserrat 12px `#4D4D4D`, stating format and size limit — e.g. "Upload in PDF, under 10MB" |
| Hover | Panel to `#F2F2F2` over 300ms `cubic-bezier(0.35,0,0.25,1)` |
| Chosen state | The lead swaps to the filename; the hint stays |
| Input | Native `<input type="file">` hidden inside the `<label>`, with an explicit `accept` |

**Acceptance criteria**
- The whole panel is the click target, and it is a `<label>` — so keyboard focus and screen readers reach the input without extra ARIA.
- `accept` is always set to the formats named in the hint; the two must not disagree.
- The size limit in the hint is enforced **server-side** as well, never by the hint alone.
- Worth extracting as a shared component the second time it is needed.

### BE-28 — Blank invoice template download

Engineers without an invoice of their own can download a **blank template** from the upload modal.

**Acceptance criteria**
- _Outdated on 2 Nov. Previously: "A Download template action sits beneath the drop zone, prefaced "No invoice of your own?"."_
- A **Download template** action sits beneath the drop zone, prefaced "Don't have an invoice template?".
- **It is the BE-27 renderer with the data omitted, not a separate document** — same layout, same header block, same line-item table, same To block, with empty rows. One renderer, three surfaces (BE-27); a hand-maintained static PDF would drift from the generated invoices the first time either changed.
- The same document for every engineer, with **no** personal or period data merged in.
- Addressed to **Castille Resources Ltd.**, matching the generated invoices (BE-27).
- **The auto-generated download is that same template populated**: the engineer's Zoho details in the header, one line item per Virtual Bench for that period, and the totals — matching the period rows on the Invoices page to the cent. An engineer who has seen the blank template must recognise their own invoice as the same document filled in.
- Because it is rendered rather than stored, Finance changes the layout **once** in the renderer and all three surfaces follow. No versioned asset to replace, and no risk of the blank and the real invoice disagreeing.

### BE-24 — Automatic engineer invoice submissionFinance asked whether the engineer can submit an invoice directly from the portal, since the portal already captures the hours. **The system auto-submits it on their behalf** at the end of the last day of the month — the engineer never files an invoice manually.

**Acceptance criteria**
- At the **close on the 3rd** the portal generates each engineer's invoice from their approved work logs and submits it automatically, in the same run as the finance export (BE-22).
- _Outdated on 17 Sep. Previously: "On the last day of the month the portal generates each engineer's invoice … and submits it automatically."_ The cut-off stops logging; the invoice is filed after the **1st–3rd review window**, so it is never built from hours whose approval is still open.
- **The engineer's auto-generated invoice becomes downloadable at the close**, not at the cut-off (SD-3458). Before the close there is no invoice to download, and none to state as submitted.
- One invoice per engineer covering all their benches, itemised per bench (client, hours, engineer-facing rate, earnings) — matching the Invoices card on the Engineer dashboard.
- Submission stamps Invoice Number and Invoice Recvd on the checklist row.
- The engineer is emailed a copy of what was submitted.
- Hour verification is already covered: approval flow (BE-13) plus immutable edit history (BE-14) resolve Finance's "verification of engineer hours worked" concern.

#### An engineer who uploads their own invoice stays in the run

An engineer may upload their own invoice instead of using the generated one. That **suppresses generation for them, and nothing else.**

**Acceptance criteria**
- **They remain in every month-end output**: the payroll checklist, the SFM supplier upload, the engineer invoicing spreadsheet and the PDF zip (BE-27). Their row is built from the same approved work logs as everyone else's — only the invoice document differs.
- Their checklist row stamps Invoice Number and Invoice Recvd from **their** invoice, not a generated one.
- **Dropping them from the run is a defect, not a shortcut.** An engineer who does not appear in the run does not get paid, and the omission is invisible until they chase it. Assert with a run containing at least one uploaded invoice that the engineer count and the payable total are unchanged from the same run with a generated one.
- The internal notification says this explicitly, so nobody hand-excludes them on reading it.
- Only engineers with **zero approved hours** are omitted (BE-27) — that is the sole exclusion rule in the run.

### BE-25 — Ad-hoc Excel export
Finance asked for the flexibility to generate any report to Excel.

**Acceptance criteria**
- Every list surface that already filters (Engagements work logs, channel billing, subscriptions breakdown) exposes a "Download as CSV" action returning the current filtered view.

---

## A6. SFM (Shireburn) — file handoff, not an integration

> **Decided: there is no SFM integration.** The platform generates the supplier upload as a file; a member of the team uploads it to SFM. Nothing is read from SFM and nothing is posted to it.

**SFM** is the accounting system supplied by **Shireburn** and remains the system of record for supplier payments. The platform's only contract with it is the **file format** — the 22 fixed columns in BE-22.

### INT-11 — What crosses the boundary

| Direction | Payload | How |
|---|---|---|
| **Out** | Supplier invoice batch — the 22-column `.xlsx` defined in BE-22 | Generated by the month-end run (**SD-3468**), emailed to Shared Services, uploaded to SFM **by hand** |
| **In** | — | **Nothing.** No reads, no callbacks, no credentials |

**Reference data comes from Zoho, not SFM.** Supplier and client codes — SFM account number, nominal accounts, entity code, VAT code, payment type, IBAN, BIC, company name — are maintained in Zoho **by our team** (INT-3b, INT-3c, BE-23) and read at generation time.

### BE-26 — File-generation requirements

**Acceptance criteria**
- Reference data is **read from Zoho at export time, never copied into the portal**. A stale local cache of nominal codes produces a silently wrong file.
- Row 1 is the header row **exactly as supplied**; 22 columns, never reordered, renamed or omitted.
- Every constant is a **named config value**, not a literal in the generator. `BATCH` in particular is expected to change per run — confirm with Finance whether SFM expects it incremented.
- A missing mandatory reference field **blocks that row** and names the record, in the month-end email body and in an on-demand download's response, rather than exporting a blank cell that fails on import. **Every other row still generates.**
- Re-generating a **closed** period produces a **byte-identical** file — the safety net that idempotent posting would otherwise have provided.
- The generated file validates against a **real SFM import in a non-production company** before the first live run. With no integration, the format is the entire contract.
- All four reports are downloadable on demand from Internal → Channel & Billing and Internal → Engagements, so Finance is never blocked waiting for the scheduled run.

Generation, scheduling and the on-demand endpoints are specified as a single work item: **SD-3468**.

### Open questions for Finance — resolve before build

These four cells in the supplied template hold bare integers whose meaning is not self-evident. Each is likely an SFM internal reference code:

| Column | Sample value | Question |
|---|---|---|
| `DUEDATE` | `21` | Payment-terms days, or a code? Not a date in the sample, unlike `TRANDATE` |
| `PAYTYPE` | `24` | SFM payment-method code — which value maps to SEPA, Priority, USD? |
| `PAYEE` | `29` | An SFM payee ID rather than a name — where is it looked up? |
| `ANALYSIS` | `25` | What dimension does SFM expect here? |

Also confirm: `ENTITYCODE`, `TRANTYPE`, `INTREF`, `DETAILS`, `DISCTYPE` and `DBCR` were **blank** in this template but populated in an earlier version. Which are genuinely optional, and which were simply not filled in the sample?

### BE-14 — Edit history
Every create, edit, approval and decline is recorded immutably.

**Acceptance criteria**
- Each edit stores per-field **before → after** values for hours, date and description.
- History is visible on the Engineer and Internal dashboards; **hidden on the Manager dashboard**.
- Editing an entry with the **same or fewer hours** (e.g. a description fix) does **not** re-open review or fire a notification.
- Increasing hours past capacity does re-open review.

### BE-13 — Decline flow
**Acceptance criteria**
- A decline message is mandatory; the API rejects an empty message.
- Declined entries remain visible on the Internal and Engineer dashboards with a `Declined` label.
- Declined entries are **not** returned to the Manager dashboard.

### BE-14 — Shared bench capacity
Multiple engineers draw from one bench pool.

**Acceptance criteria**
- Any engineer's logged hours immediately update the bench totals seen by every other engineer on that bench.
- Capacity checks are performed **server-side**; two simultaneous submissions cannot both pass a check that only one should.

---

## A4. Organisation, roles & access

### BE-15 — Role model
Three roles per client organisation: **Admin**, **Manager**, **Viewer**.

**Acceptance criteria**
- Exactly **one Admin per client** (brand) at any time.
- _Outdated on 23 Sep. Previously: "Admin: full channel access, invites Managers and Viewers, owns the subscription, creates benches."_
- Admin: access to **their own brand and every brand below it** in the channel hierarchy (BE-16) — the root Admin's subtree is the whole channel. Within that scope they invite Managers and Viewers, see and act on subscriptions, and create benches. Several Admins can therefore act on one bench: its own brand's, and every Admin above that brand (SD-3480, SD-3482).
- Manager: assigned benches only, invites Viewers, cannot create benches.
- Viewer: read-only on assigned benches; no work-log detail.
- Default role for a cobranded sign-up is **Manager**.
- Enforced in the API, not by hiding UI.

### BE-16 — Channel-wide visibility
The Admin of a Root client sees members of every client beneath it in the channel hierarchy (INT-1).

**Acceptance criteria**
- Members are grouped by client in the response.
- A child-client Admin sees only its own subtree.
- The same subtree scopes the **Virtual Benches**, **Organisation** and **Subscriptions** pages for every Admin, resolved server-side from the Zoho Parent field at read time (SD-3480).

### BE-17 — Transfer of Admin ownership
**Acceptance criteria** — the API rejects a transfer unless all hold:
1. The nominee already has access to a client within this account.
2. The nominee is not already the Admin of another account.
3. The nominee's email uses one of that client's approved domains (BE-18).

On success: the subscription moves to the new Admin, and the previous Admin is demoted to Manager in the same transaction.

**Notifications** — three emails fire on a successful transfer (BE-20): the **incoming Admin** (what they now own), the **outgoing Admin** (that it moved, to whom, and that they are now a Manager), and the **Castillians team** (audit record — the subscription's billing contact has changed). All three send only after the transaction commits; a rejected transfer sends nothing.

### BE-18 — Email domains
Per-client allow-list of one or more domains. Only these addresses may sign up or be invited.

**Acceptance criteria**
- Bare domain only — no scheme, no `@`, no path. Reject anything else.
- No duplicates within a client.
- A client can never be left with **zero** domains; the delete action is blocked when one remains.
- Deleting a domain: existing accounts **keep** access; pending invites on that domain are **revoked**; new sign-ups and invites on it are refused.
- **Bidirectional sync with the Manage Client modal** on the Internal Dashboard (INT-10).

### BE-19 — Member removal: two distinct actions
| Surface | Effect |
|---|---|
| Virtual Bench page → revoke | Strips **that one bench** from the member's access. Account stays active; other benches unaffected. |
| Organisation page → remove | **Deletes the account entirely.** Must also delete the corresponding record in Zoho (INT-4). |

**Acceptance criteria**
- Both actions require confirmation.
- The bench-level revoke never deletes an account.
- The org-level removal is reflected in Zoho within the same operation.

---

## A5. Notifications

### BE-30 — Email CTAs: deep link, sign-in hop, redirect back

**Platform-wide. Applies to every CTA in every transactional email.**

A CTA links to the **specific page on the recipient's own dashboard** that the email is about — never a dashboard home, and never a generic landing page. A notification that names a bench, an entry or an invoice and then drops the reader on a home screen makes them hunt for what we just told them about.

**If the recipient is not signed in**, they land on the sign-in page for **their** dashboard, and are redirected to the original target on success:

| Recipient's dashboard | Sign-in page |
|---|---|
| **Internal** (`humancapital@`, `sharedservices@`, `customerexperience@`, `brand@`) | `https://castillians.com/internal-dashboard` |
| **Engineer** | `https://castillians.com/login` |
| **Manager** (Admin, Manager, Viewer) | `https://castillians.com/manager-login` |

**Acceptance criteria**
- The CTA carries the **full deep link**. The sign-in hop is the app's doing, not a different `href` in the email.
- **The deep link survives the round trip.** After signing in the reader lands on the exact target — the bench, the entry, the filtered queue, the invoice — not the dashboard home. This is the criterion most likely to be missed, and it is the whole point of the rule.
- **The sign-in page is chosen by recipient type, not by guesswork.** Three dashboards, three sign-in pages; an internal recipient must never be sent to the engineer sign-in.
- An **already-signed-in** reader goes straight to the target with no interstitial.
- A reader signed in as the **wrong role** is not silently redirected to their own dashboard — they are told the link is not for their account.
- Links in an email are **not** authenticated shortcuts. The target still enforces its own role check server-side; a deep link grants nothing (§A4).
- **Invitation and one-tap links are the deliberate exceptions**: bench and organisation invites carry a single-use token to the sign-up page (BE-22), and the weekly satisfaction CTAs record a rating without a session. Both are specified where they occur.

### BE-20 — Transactional emails
| Trigger | Recipient | Contents |
|---|---|---|
| Daily work log summary | `customerexperience@` + `sharedservices@` (_outdated on 9 Oct: previously `humancapital@` + `sharedservices@`; SD-3580_) | **Once daily at 08:00 CET**, covering everything submitted the previous day — one row per entry: engineer full name, email, bench name, client name, hours logged, plus an entry and hours total. **Not** one email per entry |
| Entry exceeds capacity → approval required | `customerexperience@` + `sharedservices@` (_outdated on 9 Oct: previously `humancapital@` + `sharedservices@`; SD-3580_) | **Distinct template** from the above. Must carry enough for a reviewer to decide without opening the dashboard: **hours requested**; the engineer's **assigned hours** this period, **hours already logged**, and **hours needing approval**; and the client position — **capacity plan**, **overages agreed**, **overages used**, **overage rate**, and bench capacity used. "Overages agreed" resolves per BE-13: the authorised total where one is set, otherwise the standard 20% tolerance |
| Entry approved | Engineer | Confirmation |
| Entry declined | Engineer | Carries the decline message verbatim |
| Bench invite sent — **no account yet** | Invitee | Link to `manager-sign-up?invite=TOKEN`, Work Email pre-populated and locked (BE-22) |
| Bench access granted — **existing member** | The member | **A distinct template.** They already have an account, so there is nothing to accept and no token: the access is already live. Links straight to the bench. Names the role they hold **on that bench**, and states their role elsewhere is unchanged |
| Admin ownership transferred — to the **new Admin** | Incoming Admin | Confirms they now hold the account: subscription ownership, billing responsibility, full channel access, ability to invite Managers and Viewers |
| Admin ownership transferred — to the **outgoing Admin** | Previous Admin | Confirms the transfer, names who it moved to, and states they are now a Manager |
| Admin ownership transferred — notice | `customerexperience@` **and** `sharedservices@castillians.com` | Audit record: client, previous Admin, new Admin, timestamp. **Both teams**: a transfer changes who CX deals with on the account, and it changes the billing contact Shared Services holds |
| Weekly satisfaction report (per bench) | Manager | Sent **weekly**. Traffic-light colour **plus** hours used vs total for the bench — e.g. "68 / 80h — 85%". A grey **"What to consider before you rate"** panel lists the three criteria — progress, productivity, responsiveness — as guidance only, above **one** row of three equal-width rating CTAs. **One tap, one submission**; nothing per-criterion is stored. No reply is treated as a green |
| Satisfaction response received | **Human Capital team** (`humancapital@castillians.com`) | Fires the moment a Manager taps a rating. States the client's response, the bench, the client, who responded, and the hours context at the time of the rating |
| 90% capacity, overages OFF | Internal + Manager | Logging will be blocked at the plan (BE-13). **Two separate templates** — the client's carries no overage mechanics and invites a capacity request; Castillians' keeps the hard-cap detail |
| 100% capacity, overages OFF | Internal + Manager | Work now blocked — switch overages on or raise the plan |
| 100% capacity, overages ON | Internal only | Overage has started; client not alerted |
| 120% capacity, overages ON | Internal + Manager | **Only when no Total Authorised Overage is set** — the 20% tolerance is then the ceiling. Entries now queue for approval. **Two separate templates** — the client's omits the auto-accept ceiling and internal mechanics, and invites authorising more overage |
| Total authorised overage used up | Internal + Manager | **Only when a Total Authorised Overage is set** — a named block supersedes the tolerance, so the ceiling is plan + authorised and the 120% notice does not fire. **Two separate templates**, same split as above |
| Unlimited overage | — | **No capacity notifications at all** |
| Month-end engineer invoicing | **Shared Services** | Sent at the **close on the 3rd**, once every engineer invoice has been auto-submitted (BE-24). Attaches `engineer-invoicing-YYYY-MM.xlsx` — one row per **engineer × Virtual Bench**, carrying engineer name and email, bench name, client name, bench manager(s), hours logged, engineer-facing rate, and earnings, plus a per-engineer total across their benches. Excluded entries (still awaiting approval at cut-off) are listed in the body and carry to the next run |
| Month-end payroll export | **Shared Services** | Sent at the **close on the 3rd**. Carries the per-engineer earnings breakdown (bench, client, hours logged, hourly rate, earnings) **plus a CSV attachment covering every engineer across all benches**. Engineer-facing rates are post-mark-up-removal per BE-08. Body lists any entries held back for pending approval (BE-22) |
| Auto-submitted invoice copy | Engineer | Sent when the system files their invoice on their behalf (BE-24) |
| Weekly timesheet reminder | Engineer | Their bench(es) + outstanding unlogged hours (BE-21) |
| Timesheet cut-off reminder (3 days before) | Engineer | Same scope, flagged as closing soon (BE-21) |

### BE-21 — Timesheet reminders
Automated reminders prompting engineers to keep their work log current.

**Acceptance criteria**
- A **weekly** reminder is sent to every activated engineer to log their hours.
- An **additional** reminder is sent **3 days before the timesheet cut-off date** for the current subscription period.
- Both emails are scoped to the recipient's own Virtual Bench(es) — an engineer on three benches sees all three, and never another engineer's.
- Each bench line states its **outstanding / unlogged hours** for the current period, derived from the same figures the Engineer dashboard shows.
- An engineer with no benches, or whose engagements have all ended, receives no reminder.
- The cut-off date is derived from the period rules in BE-02, not stored separately.

### BE-22 — Bench invite journey

**The invitation CTA lands on `https://castillians.com/manager-sign-up?invite=TOKEN`** — the existing Manager sign-up page, not a new one.

**Acceptance criteria**
- **The Work Email field is pre-populated with the invited address and locked.** Read-only, visibly fixed, and not editable by any means — the address is the identity the invitation was issued against, so letting it be typed over is the whole failure this prevents.
- The value is resolved **server-side from the token**, never from a query parameter the recipient could edit. A tampered address is rejected outright rather than silently corrected.
- The locked field is styled as **filled and disabled**, with a line saying why it cannot be changed. A greyed box with no explanation reads as a broken form.
- **The token still governs.** A submission whose email does not match the token's is refused server-side even if the client were bypassed.
- Registration is refused if the token is expired, already used, or revoked — the invitee is told which, and told to ask for a new invitation.
- No account → the invitee must register with the **exact** invited email address; any other address is rejected.
- Existing account → log in.
- Either path redirects to the invited bench on success.

---

# B. Engineer Dashboard — Work Log

- Tab per assigned Virtual Bench
- Log hours + description against a date; picker constrained per BE-10
- Auto-routing to approval per BE-11 — no manual submit
- Edit entries; expandable history with before → after diffs (BE-12)
- List and calendar views; calendar browsable across past periods, read-only
- Capacity bar with segment hovers: total logged, your share (darker band), remaining
- Overview stats: period hours, hours logged (bench-wide), your hours logged, your rate (BE-08), your earnings, manager

**Effort: 2–2.5 weeks** FE, ~1 week BE.

# C. Internal Dashboard

**Channel page** — root-client cards (benches, engineers, skills, capacity, own billing + channel billing); interactive family-tree accordion with generation and client-type tags; bench drilldown with rate, capacity, purchased hours, skills matrix, engineer rosters, auto-renew and a link to Manage Subscription.

**Engagements page** — *Virtual Benches* tab: capacity table with search plus channel/client filters, expandable rows holding an internal notes field and that bench's work logs with inline approve/decline. *Work Logs* tab: chronological inbox, engineer search, period filter, ongoing/past scope, approval-only toggle, pagination; per-engineer work-log page with per-bench tabs.

**Effort: 3–3.5 weeks** FE, ~1.5 weeks BE.

# D. Manager Dashboard

Virtual Benches grid with capacity bars and a create card gated on the subscription allowance; bench detail with members-with-access, Skills Mix (read-only — set only via INT-8), Skills Matrix, hours, rate and per-engineer usage; Organisation page (Admin only) with channel-wide members, role changes, revoke, Admin transfer and email domains; Subscriptions page with channel totals, per-client plan breakdown, per-bench Manage Subscription, a Request-a-Bench flow and a period-navigable Billing card.

**Effort: 2 weeks**, mostly authorisation.

# E. Design system

Two additions recommended:

1. **Tertiary button variant** — currently a prop-level override (`#F8F8F8` fill, 2px `#E5E5E5` border, `#4d4d4d` label, hover `#F2F2F2`). Smallest change: add `color="tertiary"` to `Button`'s fill map.
2. **Capacity progress bar** — colour-banded (green ≤59%, amber 60–89%, red ≥90%) with tinted track, used on every dashboard. Should become a real component rather than repeated inline markup.

Everything else (Card, Input, Select, Button, StatusBadge, Avatar, SkillTag, Toast) is reused as-is.

**Effort: 3–4 days.**

---

# F. Timeframe & risk

| Phase | Duration |
|---|---|
| Data model + subscription/billing engine (A2) | 3–4 weeks |
| Engineer Work Log (A3, B) | 2.5 weeks |
| Internal Channel + Engagements (C) | 3.5 weeks |
| Roles, permissions, Manager dashboard (A4, D) | 2 weeks |
| Notifications (A5) | 1.5 weeks |
| Design system additions (E) | 0.5 week |
| QA, UAT, hardening | 2 weeks |

**Sequential total ~15 weeks. Two engineers in parallel after the data model lands: 9–11 weeks.**

## Risks

- **Zoho hierarchy sync** (BE / INT-1) is the least specified area — infinite nesting and parent reassignment need their own spike.
- **Pro-rating** (BE-03) directly affects invoices. Finance must sign off the rule before build. The ×1.25 overage multiplier (BE-06) was confirmed by John on 7 Dec: it always applies.
- **Shared-bench concurrency** (BE-14) needs server-side capacity checks; a client-side guard will let double-submissions through.
- **The billing floor** (BE-04) is commercially sensitive. Confirm no API response leaks the capacity-vs-logged difference to client-facing dashboards.


---

# G. Interaction patterns — platform-wide

Rules every list, form and async surface follows. Written because these are the cases most often left to a developer's judgement, and where two developers reasonably diverge. Each story's criteria state its own values; this section states the **behaviour** those values plug into.

## G1. Pagination

### Page sizes — decided, not defaults

| Surface | Behaviour | Value |
|---|---|---|
| Engineer → Work Log → Entries (list) | Paginated | **5 / page** |
| Engineer → Invoices | One period at a time, not paginated | — |
| Internal → Engagements → Work Logs | First **10**, then "See more (N)" appends 10 more | **10 per batch** |
| Internal → bench entry / bench detail → Order Forms, Work Logs | Paged, prev/next | **5 / page** |
| Internal → Channel & Billing → bench rows | Not paginated (accordion tree) | — |
| Manager → Virtual Bench → Engineer Work Logs | First **3**, then "See more (N)" → paginated | **3 collapsed / 20 expanded** |
| Manager → Virtual Bench → Skills Matrix | First **12**, then "See more" | **12** |
| Manager → Subscriptions → plan breakdown | Not paginated (grouped by client) | — |

Each is a **named constant** on both client and server, never a literal inside a slice expression. They will be tuned.

### Contract

```
GET /...?page={n}&pageSize={n}
→ { page, pageSize, total, items[] }
```

**Acceptance criteria**
- The response carries `total` so the client renders "Page N of M" **without a second call**.
- `page` is **1-indexed**. A request for page 0 or a negative page returns page 1.
- A request **beyond the last page returns the last page**, not an empty list. A stale page number in client state must never blank a card.
- `pageSize` above a **server-side maximum** is clamped, not honoured — an unbounded page size is a denial-of-service vector.
- Sort order is **stable and identical across pages**. An unstable sort duplicates or drops rows at page boundaries; where the sort key can tie (two entries on the same date), break the tie on a unique id.
- Server-side pagination only. Never fetch the full set and slice on the client.

### Client behaviour

- Controls render **only** when `total > pageSize`. A lone "Page 1 of 1" is noise.
- Prev/next disable at the first and last page — disabled, not hidden, so the control doesn't reflow.
- **Reset to page 1** on: creating an item, changing a filter, changing a period, switching tab, or changing search terms. Anything that changes the result set resets the cursor.
- **A newly created item resets to page 1** on every list showing it. It is the newest, so it belongs on the first page — leaving the user on page 3 hides what they just did.
- Deleting the last item on the final page steps **back** one page rather than showing an empty one.
- Page number is **not** persisted across navigation away and back.

### Truncate-then-paginate

Where a list shows a few rows and expands (Manager bench logs, Skills Matrix):

- The collapsed count and the expanded page size are **different values** — state both.
- **"See more (N)" states the remaining count**, not the total.
- Expanding jumps to **page 1 of the paginated view**; it does not append to the collapsed rows.
- The button is absent when the total is at or below the collapsed count.

---

## G2. Empty, loading and error states

Every async surface has **four** states. A story that names only the happy path is incomplete.

| State | Rule |
|---|---|
| **Loading** | Skeleton rows at the container's natural height — never a spinner that collapses the card, and never a layout shift when data arrives |
| **Empty** | A plain sentence in `--gray-700` at 13px, inside the card. The card keeps its minimum height and its controls stay available |
| **Error** | Inline message with a retry action, **inside** the card. Never a toast alone — a toast that is missed leaves an unexplained blank |
| **Populated** | — |

**Acceptance criteria**
- _Outdated on 2 Nov. Previously: "Empty and error copy is specific to the surface: "No hours logged for this bench in this period", not "No data"."_
- Empty and error copy is **specific to the surface**, e.g. "No work logs in this period." on the Engineer entries list — never "No data".
- An empty result is **not** an error and must not surface as one.
- A container's minimum height is set so switching between the four states never reflows the page.
- Filters and navigation remain usable in the empty and error states — the user must be able to change what they asked for.

---

## G3. Forms and validation

- **Validation is server-side.** Client checks are for immediacy, not correctness; a request bypassing the UI must still be refused.
- The server returns the **first** failure in a defined order, not an aggregate — order is stated per endpoint.
- Field-level errors render **beneath the field**; form-level errors above the submit action.
- Validation that can run as the user types (an hours ceiling, a character limit) does so **live**, not on submit.
- Submitting with required fields empty **highlights those fields in red** — `[data-invalid]` on the wrapper, applied platform-wide.
- Required markers are a **black** asterisk.
- The submit button label **does not change** with validation state.
- A successful submit closes its modal and fires a **success toast** naming what happened.
- **Double-submit is guarded server-side** (idempotency key or a state check), not only by disabling the button — a slow network invites a second click.

---

## G4. Optimistic updates and refetching

- Mutations that change a derived figure (logging hours changes capacity, remaining hours, earnings) **refetch the affected reads** rather than patching client state. Recomputing thresholds client-side is how the two drift.
- Where a refetch would feel slow, the row may update optimistically **but the derived totals must not** — a wrong total is worse than a slower one.
- A failed mutation **rolls back** and surfaces the reason inline.
- Shared-pool data (bench capacity) is **never cached across users**. One engineer's entry changes what every other engineer on that bench sees.

---

## G5. Concurrency

- Any check-then-write against a shared limit is **atomic** server-side. Two engineers logging simultaneously against the same remaining hours: exactly one succeeds.
- Sequences (invoice numbers) come from a **database-owned sequence**, never from counting existing rows.
- Month-end jobs are **idempotent** — a re-run for a closed period reproduces identical output and does not re-send.

---

## G6. Filters, search and tabs

- Filter state is **client-side**; the server receives it as query parameters and holds no session state.
- Search is **debounced at 300ms**, and a request is cancelled if superseded.
- Counts on filter chips are the **grand totals for their scope**, not the counts after the current search — a count that moves as you type is unreadable.
- Changing any filter **resets pagination to page 1**.
- The default filter state is stated per surface (Internal Work Logs default to *This period* and *Ongoing*).
- An active tab or filter is visually distinct by **weight and fill**, never by colour alone.

---

## G7. Money, dates and numbers

- Currency **codes**, never symbols. The code sits in the label — `EARNINGS (EUR)` — with a bare value.
- **Exact cents.** Never round to whole units for display.
- **No currency conversion anywhere.** Totals across differing currencies are shown **per currency**, never combined.
- Hours render as bare integers where the label already says hours.
- Dates are computed **server-side** and returned resolved (`minLoggableDate`, `maxLoggableDate`) — the client never derives a period boundary.
- All timestamps are stored UTC and rendered in **CET** with the zone named where it matters.


---

# H. Client hierarchy — recursive lineage (SD-3416 / SD-3417)

Foundational. Every ecosystem-level figure on the Internal and Manager dashboards — engineers, billing, skills, capacity — rolls up through this structure.

## H1. Source of truth

Built from Zoho's **`Parent Brand`** field on each client record. Nothing about the tree is stored in the portal; it is derived on read.

## H2. Recursive access

Viewing a client returns **that client plus every descendant in its lineage**, to unbounded depth.

**Acceptance criteria**
- Recursion is **depth-unbounded**. No hardcoded generation limit.
- A client with no `Parent Brand` is a **Root**.
- **Siblings are supported**: any number of brands may share the same `Parent Brand`, at any depth.
- A parent may itself be a child — branching points occur at every level.
- Aggregates (engineers, benches, skills, capacity, billing) sum the **selected client and all descendants**, never its ancestors or its siblings' subtrees.

## H3. Generation labels — derived from depth

Labels describe **position in the tree**, never a stored attribute:

| Depth | Label |
|---|---|
| 0 | `ROOT` |
| 1 | `PARENT` |
| 2 | `CHILD GENERATION 1` |
| 3 | `CHILD GENERATION 2` |
| n | `CHILD GENERATION n-1` |

**Acceptance criteria**
- The label is computed from depth on render. Re-parenting a brand changes its label with no data migration.
- **Siblings at the same depth carry the same label** — two Generation 2 brands under one parent both read `CHILD GENERATION 2`.
- Colour-coding is by depth, using the established palette, in Bricolage uppercase.

## H4. Worked examples

**Simple chain** — B→A, C→B, D→C:

```
ROOT                 Brand A
  PARENT             Brand B
    CHILD GEN 1      Brand C
      CHILD GEN 2    Brand D
```

**With siblings** — add E→C:

```
ROOT                 Brand A
  PARENT             Brand B
    CHILD GEN 1      Brand C
      CHILD GEN 2    Brand D
      CHILD GEN 2    Brand E     ← sibling of D, same depth, same label
```

**Multiple branching points** — B→A, C→B, D→C, E→C, F→B, G→F, H→A, I→H, J→I, K→H:

```
ROOT                 Brand A
  PARENT             Brand B          (children: C, F)
    CHILD GEN 1      Brand C          (children: D, E)
      CHILD GEN 2    Brand D
      CHILD GEN 2    Brand E
    CHILD GEN 1      Brand F          (child: G)
      CHILD GEN 2    Brand G
  PARENT             Brand H          (children: I, K)
    CHILD GEN 1      Brand I          (child: J)
      CHILD GEN 2    Brand J
    CHILD GEN 1      Brand K
```

Note **two PARENT-level brands under one root** (B and H), and brands that are simultaneously child and parent (B, C, F, H, I).

**Acceptance criteria**
- All three examples render exactly as shown. Use them as test fixtures.
- Sibling order is **deterministic** — alphabetical by client name, so the tree does not reshuffle between loads.
- A **cycle** in `Parent Brand` (A→B→A, whether by data error or mid-edit) is detected and reported, not followed. An unguarded recursive query will hang.
- A client whose `Parent Brand` names a **missing or archived** record is treated as a Root and flagged, rather than silently dropped from its channel.
