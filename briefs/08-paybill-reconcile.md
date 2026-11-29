# Brief 8: Paybill Reconcile (statement matching)

Repo: `Victor-Wambua/paybill-reconcile`. Architecture: **Pattern A**, and the data never leaves the browser.
Topics: `reconciliation`, `paybill`, `mpesa`, `accounting`, `kenya`, `typescript`, `sqlite`, `csv`, `pwa`, `ledger`.

## One line
Drop in an M-Pesa paybill statement and a list of what customers owe, and get each payment matched to the right customer and invoice, with the doubtful ones explained and queued for a person, and a clean reconciled ledger at the end.

## Problem
Every business on a paybill ends the month with a statement of hundreds or thousands of rows and a customer list in a spreadsheet. Customers type the account number wrongly (spaces, lower case, a prefix, a digit swapped, a name instead of a number), pay twice, pay one amount for several invoices, or pay on behalf of someone else. The accountant matches by eye, and nobody can say how many shillings are unexplained.

## Users and context
- **Accounts clerk or bookkeeper** (laptop, spreadsheets, a statement export of several thousand rows, deadlines at month end).
- **Business owner or finance lead** (phone and laptop; wants the unexplained figure and the exceptions).
- **Auditor** (laptop; wants to see why each match was made).

## Core flows
1. **Load the statement**: drop or paste a CSV exported from a paybill statement. Because export layouts differ and change, there is a **column-mapping step** with auto-detection of common headers and a saved mapping; the sample file in the repo is synthetic and **must not be described as Safaricom's current official format** (say that the layout was not verified against a live export). Rows with a failed or reversed status are handled by rule, not skipped silently.
2. **Load what is owed**: drop or paste a CSV of accounts and invoices (account number, customer, invoice, amount due, due date); or use the sample data.
3. **Match**: run the matching engine. Rules, in order, each a small pure function with its own tests and a human-readable reason: exact account number; normalised account number (case, spaces, punctuation, known prefixes); amount and date proximity to a single open invoice; a customer's known payer phone from earlier matches; fuzzy account number within an edit distance as a **suggestion only**. Only the first two rules, and rules the user explicitly turns on, can auto-accept; everything else is a suggestion.
4. **Review queue**: unmatched and doubtful rows, each with the reason, the top suggestions and a clear action (accept, choose another account, split across invoices, mark as not ours, park); keyboard shortcuts for speed; bulk accept for a set the user has filtered; every decision is recorded with who and why; undo is a new decision, not an edit.
5. **Special cases**: duplicate receipts in one file or across files (same receipt number, never counted twice); reversals (a reversal row linked to its original); one payment for several invoices (split, oldest first by default, user can change); overpayment (visible credit); underpayment (shown against the invoice); payments for an unknown account (held, not guessed).
6. **Reconciled ledger and reports**: matched, suggested-and-accepted, parked and unmatched totals that **add up to the statement total exactly** (the app refuses to show a reconciliation that does not balance); an unexplained-amount figure; per-customer statement; ageing of invoices; exports (matched CSV, exceptions CSV, a month-end summary printable).
7. **Period close**: freeze the period with the statement checksum and totals; a re-import of the same file is detected and refused; an audited reopen exists.
8. **Explain**: every match shows the rule, the inputs and the confidence (as words, not a fake percentage), so an auditor can follow it.

## Must / should / will not
- Must: **the data never leaves the browser**, proven by a test that records every network request during a full run and finds none to any host other than the page's own; matching rules as pure functions with unit and property tests (a payment is matched to at most one account unless split; splits sum to the payment; totals reconcile to the statement; normalisation is idempotent; fuzzy suggestions never auto-apply); performance: parse, match and render 10,000 rows within a stated budget on the low-end profile, with matching in a Web Worker so the page stays responsive; the file's checksum recorded; append-only decision log; an exact-total reconciliation invariant tested on randomised statements.
- Should: remember the column mapping per business; a "what changed since last month" view; a plain explanation of each rule in the UI.
- Will not: connect to Safaricom, a bank or an accounting package (state the non-goal), move or request money, keep customer data on a server, guarantee a match is correct (the doubtful ones are the point), accounting or tax advice.

## Data and invariants
`imports` (with checksum), `statement_rows`, `customers`, `accounts`, `invoices`, `matches` (rule, reason, confidence class, decided_by), `splits`, `decisions` (append-only), `credits`, `exceptions`, `periods`, `mappings`, `audit_log`. Invariants as tests: total of matched plus unmatched plus parked plus excluded equals the statement total; no payment is matched twice; splits sum to the payment; the same file cannot be imported twice into one period; a closed period is frozen.

## Payments
No payment is made or requested by this project. Mark the payments section of the acceptance table "not applicable" with that reason (do not mark it met), and still apply the privacy, honesty and demo rules of the quality bar.

## Privacy specifics
Statements contain names and phone numbers. All processing is local; nothing is uploaded; the sample data is synthetic; phone numbers are masked in screens and exports by default with an explicit toggle for the full number that is off by default; the local database can be cleared with one control; say what browser storage holds and for how long; a plain note that real use needs the business's obligations under the Data Protection Act 2019 and that the app has no server to breach, which is its main safety property.

## Demo "Try this" path
1. Load the sample statement (about 2,000 rows) and the sample accounts. 2. Run matching and read the summary: matched exactly, matched after normalising, suggestions, unmatched. 3. Open the review queue and accept a fuzzy suggestion, split one payment across two invoices and park one row. 4. See a duplicate receipt and a reversal handled. 5. Open the reconciliation and see that it adds up to the statement total. 6. Export the exceptions and the month-end summary. 7. Close the period and try to re-import the same file.

## Acceptance specifics (in addition to the Quality Bar)
The review queue usable on a 390 px phone and quick on a laptop (keyboard-only walkthrough of the whole queue); the 10,000-row run measured on the 4x CPU throttle with the numbers recorded; the no-network test present; the page works offline after first load; large tables virtualised or paginated so the page stays accessible (headings, landmarks, table semantics preserved); failure modes include an unreadable file, missing columns, a file with a different date format, a statement with a total that does not reconcile, a row with an amount of zero or negative, the same file imported twice, two files overlapping in dates, and a very long account string. Demo state is per visitor: say so and provide **Reset demo**.
