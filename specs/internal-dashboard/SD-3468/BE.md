# BE — Month-end report generation

Backend specification for **SD-3468**. Four reports, one snapshot, no SFM integration.

> **`BE-nn` refers to numbered requirement sections inside `specs/ENGINEERING-BRIEF.md`** — e.g. **BE-30** is *"Email CTAs: deep link, sign-in hop, redirect back"*. They are **not** this file: `BE.md` is the backend spec for one story, `BE-nn` is a numbered rule in the brief.

---

## Scope

| Report | Grain | Emailed | Downloadable |
|---|---|---|---|
| Supplier checklist | engineer × bench | month-end | any period (SD-3461) |
| SFM supplier upload | one row per supplier invoice | month-end | any period (SD-3461) |
| Client billing | one row per Virtual Bench | month-end | any period (SD-3461), per channel (SD-3462) |
| Engineer invoicing | engineer × bench | month-end + PDF zip (BE-27) | any period (SD-3464) |

Column-by-column definitions: **BE-22**. Zoho field mapping: **BE-23**. Invoice PDF: **BE-27**.

## The templates are the contract

Finance's two templates are **attached to SD-3468**: `Payroll 2026 checklist - Subscription.xlsx` and `SFM Supplier Invoices Upload.xlsx`. BE-22 transcribes them; **where a transcription and an attachment disagree, the attachment wins**.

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

The payroll checklist sample carries a **two-row header** and Finance's working notes in cell comments — reproduce the header exactly; the comments are context, not content.

**Acceptance criteria**
- A test asserts the generated header row is **byte-identical** to the sample's. A renamed or reordered header silently breaks the SFM import, and with no integration nothing else will catch it.
- The generated file contains **headers then data**. The sample's annotation rows are never emitted.
- Zoho supplies only the **static reference codes** (`ENTITYCODE`, `NACCODE`, `VATCODE`, payment type, IBAN, BIC, company name). Every invoice-derived value comes from the platform's own invoice record.

## SFM — file handoff, not an integration

```
platform → .xlsx in SFM's 22-column format → a person uploads it to SFM
```

**Acceptance criteria**
- **No read from SFM and no write to it.** No credentials, no endpoint, no batch posting, nothing to make idempotent against SFM.
- Every supplier and client reference code is read from **Zoho at generation time** (BE-23) and never cached in the portal — a correction in Zoho is picked up by the next generation, with no deploy.
- Row 1 is the header row **exactly as supplied**; the 22 columns are never reordered, renamed or omitted, even where the platform leaves a cell blank.
- Constants (`SYSTEMBOOK`, `BOOK`, `BATCH`, `DUEDATE`, `PAYTYPE`, `PAYEE`, `ANALYSIS`, …) are **named config values**, not literals in the generator. `BATCH` is expected to change per run.
- Exactly one of `AMOUNT` (EUR) or `FAMOUNT` (non-EUR) is set per row.
- The generated file is validated against a **real SFM import in a non-production company** before the first live run. The format is the whole contract.

## One snapshot, taken at the close

```
cutOff             = 23:59 on the period's last day        // logging stops — and nothing else
close              = the 3rd of the following month        // this job runs
snapshot(period)   = approved work logs as at the close
```

The three-day window between the cut-off and the close is deliberate: it gives the team room to clear the approval queue, and an approval taken in it is filed against the period the hours were **worked** in (BE-29).

**Acceptance criteria**
- The job runs at the **close**, not at the cut-off.
- Before generating, it **automatically declines** every entry in the period still awaiting a decision — status `auto_declined`, no reviewer, no message, one `Castillians System` history record each. Those hours enter no report.
- The auto-decline and the generation are **one transaction**: a period can never be reported with entries still pending, and a failed generation must not leave entries declined against a period that was never closed.
- The number of entries auto-declined is **named in the month-end email body**, per engineer and bench, so Finance and Human Capital can see what was lost rather than discovering it from a query.

**Acceptance criteria**
- All four reports for a period derive from that one snapshot and **reconcile to the hour and the cent** with each other, with the Engineer Invoices page (SD-3458) and with the Channel page billing (SD-3462).
- **One generator per report**, called by both the scheduled job and the on-demand endpoint — never two code paths.
- Re-running a **closed** period returns a **byte-identical** file and sends nothing (§G5).
- Only **approved** hours are counted; pending-approval hours are excluded, as everywhere else.
- Supplier amounts use `configured ÷ (1 + mark-up)` (BE-08); client amounts use the configured blended rate, overage always at 1.25× (BE-06). _Outdated on 7 Dec. Previously: "overage at 1.25× for the first 3 months (BE-06)."_ The two rates are never mixed.
- No currency is ever converted; mixed-currency periods total **per currency**.

## No carry-over

Hours reach a report **only once approved**, and that one approval drives **both** sides. With the close model above, approvals file against the period the hours were **worked** in and anything unresolved is auto-declined — so hours never move between months.

**Acceptance criteria**
- A period's file holds **that period's hours only**. No `Period Earned`, no `Period Billed`, no carry-over column — there is nothing for them to distinguish, and a column that reads the same on every row is noise.
- _Outdated on 29 Oct. Previously: "For every period, client hours = supplier hours, exactly. Worth an explicit reconciliation test per period; a difference is a defect."_
- For every **calendar month** outside a first period, client hours = supplier hours, exactly. Across a first period, the engineer's calendar-month supplier rows sum to the client's first-period hours. A difference is a defect.
- Nothing is back-dated into a closed period and nothing is pushed forward out of an open one.
- Auto-declined entries enter **no** report on either side.
- Rows are keyed **engineer × bench** on the supplier side and **bench** on client billing — one row each, never split.

## Blocked rows

**Acceptance criteria**
- A record missing a **mandatory** Zoho finance field **blocks that row** and is **named** — in the month-end email body and in the on-demand response.
- **Every other row still generates.** One incomplete supplier record must not withhold the period.
- A blocked row is never emitted as a blank cell.
- The engineer's **address** is the only field where blank is valid (BE-27).

## Scheduling

**Acceptance criteria**
- Fires at the **close on the 3rd of the following month (CET)**, in the same run that auto-submits engineer invoices (BE-24).
- _Outdated on 17 Sep. Previously: "Fires at **23:59 CET on the last calendar day** of the period, after engineer invoices are auto-submitted."_ The cut-off stops logging; the reports and the invoices both wait for the **1st–3rd review window** to close.
- Four emails to `sharedservices@castillians.com`, one per report; engineer invoicing also carries the **zip of per-engineer PDFs**.
- The body lists entries **held back at the cut-off**, so Finance knows what is not in the file.
- A failed run is **retryable without double-sending**, regenerating from the same snapshot rather than live data.
- An engineer who **uploaded their own invoice** appears in the zip with their own PDF (SD-3458).
- **Uploading suppresses generation only — it never removes the engineer from the run.** They appear on the payroll checklist, in the SFM supplier upload and in the invoicing spreadsheet exactly as everyone else does, with their row built from the same approved work logs; only the invoice document differs. Their checklist row stamps Invoice Number and Invoice Recvd from **their** invoice.
- **Assert this directly:** a run containing an uploaded invoice has the same engineer count and the same payable total as the same run with a generated one. An engineer dropped from the run does not get paid, and the omission stays invisible until they chase it.
- **Zero approved hours is the only exclusion rule** in the run (BE-27).
- On-demand downloads send **no** email.

---

## Integration & sync

The reports author nothing; every figure is read from the surface that owns it.

| Value | Source | Also appears on |
|---|---|---|
| Hours | Approved work logs against each bench's own period (SD-3459) | Engineer Work Log, Internal Work Logs, Manager bench page |
| Capacity, overage | Bench subscription and overage state (SD-3465, BE-05) | Virtual Benches tab, Channel page |
| Supplier rate | `configured ÷ (1 + mark-up)` (BE-08) | Engineer Invoices page, invoice PDF |
| Client rate | Configured blended rate | Channel page billing |
| Invoice number | Database-owned sequence (§G5) | Invoice PDF, supplier checklist row |
| Finance reference codes | **Zoho**, maintained by our team (SD-3463) | Every report, the invoice PDF |

**Acceptance criteria**
- The on-demand file for a period is **identical** to the month-end attachment for that period.
- An entry **auto-declined at the close** (BE-29) appears in no file, on either side, and its hours are in no total.
- Five surfaces agree for a closed period: the four reports, the Engineer Invoices page and the Channel page billing.
- No finance field is cached in the portal.

## Change on 29 Oct: supplier side runs on calendar months

- _Outdated on 29 Oct. Previously: every report covered each bench's own period, so a bench in its two-month first period was absent from the first month-end run._
- **Supplier checklist, SFM supplier upload and engineer invoicing** cover approved hours logged in the **calendar month** just closed, for every bench — including benches still in their first period.
- **Client billing** keeps the bench's own period (BE-02, BE-03): a first-period bench is billed once, at the close of its first period.
- Example: bench starts 10 Oct. October close → supplier rows for 10–31 Oct, no client billing row. November close → supplier rows for 1–30 Nov and one client billing row for 10 Oct – 30 Nov.
- Test: the Oct and Nov supplier rows for that bench sum to the hours on its first client billing row.

## Change on 4 Nov: client billing uses the bench's currency (SD-3623)

- _Outdated on 4 Nov. Previously: client-side currency came only from the Zoho client record (INT-2)._
- The **Client Billing** report bills each bench in the **Currency set on that bench in Manage Subscription**. That overrides the Zoho client currency for the bench.
- The Payroll Checklist's **client** columns (Client Subscription, Client Overage) use the same bench currency.
- No conversion. Totals are **per currency**, per client and in the grand total.
- A change applies from the current period onward. Closed periods keep the currency they were billed in.
- **Supplier side unchanged:** SFM Supplier Upload `CURRENCY`/`FAMOUNT`, the Payroll Checklist supplier columns and Engineer Invoicing keep the engineer's own invoice currency.
- Test: a client with one EUR bench and one GBP bench → two Client Billing rows, in EUR and GBP, with separate totals.


## Hours type columns (added 7 Dec 2026)
Source: `specs/hours-type/REQUIREMENTS.md` §4. Agreed with John. Work item: **SD-3668** (epic SD-3665).
- **Client Billing:** add **On Call Hours** and **Emergency Hours** after Capacity Hours Worked. Capacity Hours Worked remains the total and **includes** them.
- **Engineer Invoicing:** the hours column becomes **Normal Hours**, **On Call Hours**, **Emergency Hours**. They sum to the total hours; earnings stay total hours × rate.
- Values come from the work log entry's hours type (`normal` default, `on_call`, `emergency`), counted (approved / auto-approved) hours only.
- Numeric cells; **0, never blank**. On-demand downloads show data to date.
- Payroll Checklist and SFM Supplier Upload unchanged.


## Calendar-month pro-rata (11 Dec 2026)
_Outdated on 11 Dec for Client Billing: the change of 29 Oct ("a first-period bench has no row in its start month; one row at the close covering the whole first period")._ Client Billing and Payroll Checklist now report each calendar month, pro-rated in the start month. Client Billing's Capacity Hours Worked is renamed Normal Hours (Normal-tagged only). See `specs/finance-reports-11dec/` (SD-3670, SD-3671, SD-3672).
