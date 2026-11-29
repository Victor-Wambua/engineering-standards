# Brief 7: Lipa Mdogo (instalment plans)

Repo: `Victor-Wambua/lipa-mdogo`. Architecture: **Pattern A**.
Topics: `instalments`, `layaway`, `retail`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
A shop lets a customer buy something now and pay for it in small scheduled instalments by M-Pesa prompt, with a deposit, a clear schedule, grace days, a capped late fee and an honest view of who is behind.

## Problem
Small shops, school uniform suppliers, phone and appliance dealers and solar sellers already sell "lipa mdogo mdogo" on trust and a notebook. The schedule is in someone's head, payments are chased by phone calls, a customer cannot see what is left, disputes are about what was agreed, and the owner cannot tell whether the shop is carrying ten overdue plans or fifty.

## Users and context
- **Shop owner or manager** (phone and laptop, English and Kiswahili speaking, few staff).
- **Sales attendant** (phone): creates a plan at the counter with the customer present.
- **Customer** (phone, low data): sees what is due, pays by prompt, gets a receipt.

## Core flows
1. **Set up**: shop details, products (name, cash price), plan templates (deposit percentage, number of instalments, frequency weekly or monthly, grace days, late-fee rule), customers (synthetic).
2. **Create a plan at the counter**: pick the product and the template; the app shows the **total price**, the deposit, each instalment amount and every due date before anything is agreed; the customer's agreement is recorded (a typed confirmation of their phone number and a plain-language summary shown on screen and printable). Any extra cost of paying in instalments is shown as one **flat plan fee** in shillings, never hidden in the price and never compounding. Reference: total cost of credit is shown as a number.
3. **Deposit and instalments by prompt**: the customer pays the deposit and later instalments by M-Pesa prompt; each payment is allocated by a fixed rule (late fees first, then the oldest instalment, then later ones; overpayment reduces the final instalments or is held as a visible credit, by shop setting).
4. **Reminders (simulated)**: a due-soon and an overdue message drafted from templates and shown as "would be sent"; never sent; a shop can edit the wording.
5. **Late fees and grace**: after the grace days a flat late fee is added once per missed instalment, capped per instalment and in total (shop setting with a default cap); a late fee never earns a late fee.
6. **Reschedule and early settlement**: a customer asks to move a due date or settle early; the owner approves; reschedules create a new schedule version and keep the old one; early settlement shows the exact amount, and waives future unpaid plan fee only if the shop's setting says so.
7. **Item release rule**: the shop chooses "release on deposit", "release after half paid" or "release on completion"; the plan shows the release state; if payments stop, the plan can be marked **defaulted** by the owner with a reason, and the app produces a hand-back note (no repossession workflow, see non-goals).
8. **Owner dashboard**: collected today, week and month; due this week; overdue amount and plans; **portfolio at risk** in buckets (1 to 7, 8 to 30, over 30 days late) as numbers and percentages; collection rate against schedule; plans by state (active, completed, rescheduled, defaulted); exceptions needing a person.
9. **Receipts and statements**: gapless numbered receipts, customer statement showing schedule, paid and remaining, printable; plan completion certificate.

## Must / should / will not
- Must: schedule generation as a pure function with property tests (instalments plus deposit equal the total exactly; rounding remainder goes to the final instalment and is defined once; due dates are correct across month ends and leap years; frequency is deterministic); allocation as a pure function with property tests (allocations sum to the payment; fees first, then oldest; no negative balance without an explicit credit); late fee cap properties; append-only journal; idempotent recording by gateway payment id; roles (owner, attendant, viewer) enforced on the server code; audit log of plan creation, reschedules, waivers and defaults; a plan's agreed terms are never edited, only versioned.
- Should: a customer-facing page that explains the plan in plain language and in a short table; a "what if I pay KES X now" calculator.
- Will not: interest accrual, credit scoring, credit bureau reporting, lending (state clearly: this is for a seller allowing deferred payment for its own goods; a business that lends money or charges interest may fall under digital-credit or banking regulation and the app is not legal advice), repossession workflows, real SMS, real money, real personal data.

## Data and invariants
`shops`, `users`, `products`, `plan_templates`, `customers`, `plans`, `plan_versions`, `schedule_items`, `payments`, `allocations`, `fees`, `credits`, `receipts`, `reminders`, `journal_entries`, `audit_log`, `exceptions`, `days`. Invariants as tests: deposit plus sum of instalments equals total price plus flat plan fee, exactly, in whole shillings; sum of allocations of a payment equals the payment; a plan's outstanding equals total owed minus allocated minus waived; late fees never exceed the cap; receipt numbers gapless; no UPDATE or DELETE on journal, receipts, allocations or agreed plan versions.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short plan and instalment id (never the customer's name or the product). Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real balances). `needs_review` and late success go to the exceptions queue.

## Privacy specifics
Customer names synthetic; minimum fields; masked phone numbers; a plain note that real use needs the shop's data-protection obligations under the Data Protection Act 2019 and consent from the customer; no ID numbers collected.

## Demo "Try this" path
1. As the attendant, create a plan for a KES 18,000 phone with a 20 percent deposit over 6 weekly instalments and read the agreement summary. 2. As the customer, pay the deposit by prompt (mock success) and watch "confirming" then paid. 3. Skip ahead in the demo clock to make an instalment late and see the grace period, then the capped late fee. 4. Approve a reschedule as the owner. 5. Look at the portfolio-at-risk dashboard. 6. Settle a plan early and print the certificate.

## Acceptance specifics (in addition to the Quality Bar)
The counter flow usable at 360 px with the customer watching the screen; the agreement summary readable and printable (print emulation); schedule, allocation and fee-cap property tests present; a **demo clock** control (clearly labelled, demo only) so due dates and lateness can be shown without waiting, tested; failure modes include a payment on the due date at the day boundary in Nairobi time, a payment that covers a late fee only, an overpayment, a reschedule after a late fee, a callback late after the plan completes, a double tap on Pay, and a duplicate customer phone. Demo state is per visitor: say so and provide **Reset demo**.
