# Brief 3: Maji Pay (community water billing)

Repo: `Victor-Wambua/maji-pay`. Architecture: **Pattern A** (real server code in the browser, static demo).
Topics: `water`, `utility-billing`, `metering`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
A community water scheme turns monthly meter readings into bills, collects them by M-Pesa prompt, and shows how much water was produced against how much was billed and paid for.

## Problem
Small community water schemes bill from a notebook. A meter reader walks the lines, the treasurer types the readings into a spreadsheet at night, bills are late, tiered tariffs are calculated by hand with mistakes, payments arrive on a paybill with the wrong account number, and nobody can say how much water is lost to leaks and unbilled use.

## Users and context
- **Meter reader** (a cheap Android phone, patchy signal in the field, walks a route, enters readings one by one).
- **Treasurer or scheme manager** (laptop in a small office, shared computer, English and Kiswahili speaking).
- **Household customer** (phone, low data): checks the balance and pays by prompt.
- **Committee chair** (phone): reads a one-page monthly summary.

## Core flows
1. **Set up**: scheme, zones and routes, tariff (a standing charge plus tiered rates per cubic metre, for example 0 to 6, 7 to 20, above 20), reconnection fee, grace days, customers (synthetic) with connection, meter number and account number.
2. **Meter round (reader view)**: pick a route, enter the reading for each meter on a numeric keypad; the app shows the previous reading and the computed use live; flags a reading lower than the last, an unusually high use (for example more than three times the customer's average) and a missing meter; supports "estimate" with a stated reason, and "meter replaced" with the new meter's opening reading. Works offline in the browser and syncs on return (in the demo: kept in the local database and clearly marked "not yet submitted" until the reader submits the round).
3. **Bill run**: the treasurer reviews flagged readings, approves, and generates one bill per customer for the month: standing charge plus tiered use plus arrears carried forward. Printable bill and a shareable summary.
4. **Customer pays by prompt**: enter the account number, see the bill and balance, enter amount and own phone, get a prompt, receive a receipt.
5. **Paybill statement import**: paste or load an M-Pesa paybill statement CSV; match by account number; fuzzy suggestions for wrong account numbers are suggestions only and are never auto-applied; unmatched payments go to an exceptions queue.
6. **Disconnection and reconnection**: customers beyond the grace days and arrears threshold land on a disconnection list the manager approves; a later payment moves the customer to a reconnection queue (never auto-reconnected; the reconnection fee is a visible charge).
7. **Scheme dashboard**: billed, collected, collection rate, arrears ageing, top consumers, **non-revenue water** (water produced at the source meter minus water billed, as a number and a percentage, with the caveat that estimates and unmetered use are included), faults and leaks reported, exceptions needing a person.
8. **Receipts, statements, month close**: gapless numbered receipts, customer statement, month close freezes the period.

## Must / should / will not
- Must: tariff calculation as a pure function with property tests (use is never negative; bill is monotone in use; the total equals the sum of band charges plus the standing charge; band boundaries are continuous with no gap or double count; rounding is whole shillings and defined once); a reading can only go backwards through an explicit meter replacement record; append-only journal; idempotent recording by gateway payment id and by paybill receipt; roles (reader, treasurer, manager, viewer) enforced on the server code; audit log of readings changed, bills approved, waivers and disconnections.
- Should: estimated bills clearly labelled and trued up at the next real reading; a leak alert when use jumps; a bill-dispute note with a resolution that creates an adjustment entry (never edits a bill).
- Will not: real SMS, IoT meters, a regulator-approved tariff (say so: the sample tariff is invented), real money, real personal data, legal advice on disconnection (state the non-goal).

## Data and invariants
`schemes`, `zones`, `routes`, `customers`, `connections`, `meters`, `meter_replacements`, `readings`, `tariffs`, `bills` + `bill_lines`, `payments`, `allocations`, `adjustments`, `receipts`, `journal_entries`, `faults`, `disconnections`, `imports`, `exceptions`, `audit_log`, `periods`. Invariants as tests: bill lines sum to the bill total; balance = billed + adjustments - allocated; receipt numbers gapless; journal balances; no UPDATE or DELETE on journal, receipts, readings (a correction is a new reading entry that supersedes) or allocations; a closed period cannot be changed.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = the account number, short and without the customer's name. Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real balances). `needs_review` and late success go to the exceptions queue.

## Privacy specifics
Household names and meter numbers synthetic; minimum fields; masked phone numbers; no GPS tracks of households (route order only); retention and deletion described; a plain note that real use needs the scheme's data-protection obligations under the Data Protection Act 2019.

## Demo "Try this" path
1. Open the meter reader view, enter readings for a route and see the flagged ones. 2. Switch to the treasurer, resolve the flags and run the bill. 3. Open the customer view and pay a bill by prompt (mock success) and watch "confirming" then paid. 4. Import the sample paybill statement and resolve the wrong-account exception. 5. Look at the dashboard's non-revenue water. 6. Close the month.

## Acceptance specifics (in addition to the Quality Bar)
The reader view usable at 360 px with one hand, the keypad reachable, readings entered in under ten seconds each; tariff and journal property tests present; offline behaviour demonstrated (airplane mode after first load); printed bill and receipt reviewed in print emulation; a failure-mode table that includes a reading lower than the last, a duplicate reading for a month, a wrong account number, an overpayment, a payment after disconnection, a callback late after month close, and a meter replaced mid-month. Demo state is per visitor: say so, provide **Reset demo**, and explain that owner, reader and customer views run in one browser because this is a static demo.
