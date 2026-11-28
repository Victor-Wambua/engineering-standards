# Brief 1: Ada Fees (school fees collection and reconciliation)

Repo: `Victor-Wambua/ada-fees`. Architecture: **Pattern A** (real server code in the browser, static demo).
Topics: `school-fees`, `mpesa`, `reconciliation`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `accessibility`, `ledger`.

## One line
School fees paid by M-Pesa prompt or paybill are allocated to the right child, term and fee head automatically, so a bursar sees who owes what without a spreadsheet.

## Problem
Parents pay fees in small amounts through paybill, often with a wrong or missing admission number. The bursar reconciles by hand from an M-Pesa statement, so receipts are late, arrears are disputed, siblings' payments get mixed up and bursaries are applied informally.

## Users and context
- **Bursar or accounts clerk** (desktop or laptop in a small office, unreliable internet, shared computer, English).
- **Head teacher or board treasurer** (reads a summary on a phone).
- **Parent or guardian** (phone, low data, wants to know the balance and pay without queueing).

## Core flows
1. **Set up**: terms, classes, fee structure per class and term (heads such as tuition, boarding, transport, uniform, activity), students with guardians (synthetic), bursaries and waivers.
2. **Invoice** a term: one invoice per student per term from the fee structure; carry forward arrears and credits.
3. **Parent pays by prompt**: enter admission number, see the balance by fee head and term, enter amount and own phone, get a prompt, receive a receipt. Several children under one guardian: one payment split across children by the guardian's choice, defaulting to oldest arrears first.
4. **Paybill statement import**: paste or load an M-Pesa paybill statement CSV; match by account number (admission number) with fuzzy suggestions for wrong ones (never auto-apply a fuzzy match); unmatched payments go to an exceptions queue.
5. **Bursar dashboard**: collected today, week and term; outstanding by class; top arrears; payment channel mix; exceptions needing a person; a printable fee-balance report per class.
6. **Receipts and statements**: numbered receipts (gapless per school, no editing, voids are new entries), printable parent statement, A5 print stylesheet.
7. **Bursaries and waivers**: request, approver, reason, amount, audit trail; never silently reduces an invoice.
8. **Term close**: freeze the term, produce a closing summary, roll arrears forward.

## Must / should / will not
- Must: allocation rules written as pure functions with property tests (allocations sum to the payment, no negative balance without an explicit credit, oldest-first deterministic, fee-head priority configurable); append-only journal; idempotent recording by gateway payment id and by paybill receipt; roles (bursar, approver, viewer) enforced on the server code; audit log.
- Should: overpayment becomes a visible credit; partial payment across fee heads shown clearly; SMS reminder drafts (not sent; simulated).
- Will not: real SMS, real money, student photos, real personal data, legal advice on fee policy, government capitation reporting (state the non-goal).

## Data and invariants
`students`, `guardians`, `guardian_students`, `terms`, `fee_heads`, `fee_structures`, `invoices` + `invoice_lines`, `payments`, `allocations`, `credits`, `waivers`, `receipts`, `journal_entries`, `audit_log`, `imports`, `exceptions`. Invariants as tests: sum(allocations of a payment) = payment amount; balance = invoiced - allocated - waived; receipt numbers gapless and unique; journal balances; no UPDATE or DELETE on journal, receipts, allocations.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short payment-request id (never the child's name). Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real balances). `needs_review` and late success go to the exceptions queue.

## Privacy specifics (children's data)
Minimum fields; no photos, no health or family details; synthetic names only in the demo; retention and deletion described; masked phone numbers; statement printouts show the admission number and first name only; a plain note that real use requires the school's data-protection obligations (Data Protection Act 2019) and consent from guardians.

## Demo "Try this" path
1. Open the bursar view, see Form 3 arrears. 2. Open the parent view, pay KES 3,500 for a child by prompt (mock success) and watch "confirming" then paid. 3. Import the sample paybill statement and resolve the wrong-admission-number exception. 4. Apply a bursary with an approval. 5. Print a receipt and a class balance report. 6. Close the term.

## Acceptance specifics (in addition to the Quality Bar)
Core flows verified at all matrix widths with the bursar views usable on a 390 px phone as well as desktop; the printed receipt and statement reviewed in print emulation; allocation and journal property tests present; a table of failure modes including wrong admission number, duplicate receipt, overpayment, sibling split, callback late after term close.
