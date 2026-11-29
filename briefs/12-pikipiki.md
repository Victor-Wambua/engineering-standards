# Brief 12: Pikipiki (boda-boda asset-finance repayments)

Repo: `Victor-Wambua/pikipiki`. Architecture: **Pattern A**.
Topics: `boda-boda`, `asset-finance`, `lease-to-own`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
A rider buys a motorbike over time by paying a small amount most days by M-Pesa prompt; the financier sees every contract's balance, arrears and expiring papers, and the rider always sees exactly how many days until the bike is theirs.

## Problem
Lease-to-own motorbikes are financed by dealers, SACCOs and small lenders. Riders pay daily or weekly in cash or by M-Pesa to a number, the collection agent keeps a notebook, rain days and repair days are argued about, insurance and licence dates are missed, and a rider cannot tell how much of what they paid went to the bike and how much to fees.

## Users and context
- **Rider** (cheap phone, daily income, pays in small amounts, English and Kiswahili speaking).
- **Collections officer or agent** at the financier (phone, follows up riders who are behind).
- **Financier manager or SACCO treasurer** (phone and laptop; reads the portfolio).
- **Credit committee or auditor** (laptop; read only).

## Core flows
1. **Set up**: financier, bike models and cash prices, contract templates (deposit, daily or weekly amount, term, off-day rule, grace days, late-fee cap), riders (synthetic names, number plate once registered).
2. **Create a contract** with the rider present: the screen shows cash price, deposit, **flat finance charge as one shilling amount** (never compounding, never hidden), total to pay, the daily amount, the expected final date and every rule, in plain words; the rider's confirmation of their phone number is recorded; the agreed contract is never edited, only versioned.
3. **Rider pays by prompt**: enter amount (a day, several days ahead, or a part day), get a prompt, receive a receipt with the new balance and "days to own"; payments are allocated by a fixed rule (late fees, then oldest day owed, then ahead).
4. **Off days and breakdowns**: a rider reports "bike in the garage" or "sick" with dates; an agent approves or rejects; approved off-days move the expected end date and never create arrears; the number of allowed off-days per month is a contract rule and is shown.
5. **Compliance dates**: insurance, inspection and licence expiry dates per bike with reminder drafts (simulated) and a "papers expiring" list; a lapsed insurance flags the contract for an officer.
6. **Arrears and follow-up**: ageing buckets (1 to 7, 8 to 30, over 30 days late), a call list with last contact notes, promises to pay (a promise is a record, not money), reschedule requests approved by a different person.
7. **Default process**: stages (reminder, formal notice, committee review, decision) each needing a recorded human approval; the app records the decision and produces the notices; **it never recovers, locks or tracks the bike** (non-goal, see below).
8. **Completion**: when the balance is zero the app issues an ownership-transfer note (printable) and closes the contract.
9. **Portfolio dashboard**: contracts active, collected today, week and month, collection rate against schedule, portfolio at risk in buckets, yield (finance charges earned against due), riders at risk, off-days used, papers expiring, exceptions needing a person.

## Must / should / will not
- Must: schedule and allocation as pure functions with property tests (deposit plus instalments equal the total exactly; the final amount absorbs rounding once; off-days shift the end date by exactly their number; allocation sums to the payment; no late fee on a late fee; late fees capped); append-only journal, receipts and audit log; idempotent recording by gateway payment id; roles (rider, agent, manager, auditor) enforced on the server; gapless numbered receipts; masked phones; the "days to own" figure is derived from the schedule, never typed.
- Should: a rider statement in plain language and in a short table; a "what if I pay KES X today" calculator; weekly summary for the financier.
- Will not: GPS tracking, remote immobilisers or engine cut-off, repossession workflow, credit scoring or bureau reporting, interest accrual (state clearly: a flat disclosed finance charge on the seller's own goods; a lender or a SACCO lending money may fall under financial regulation and the app is not legal advice), real SMS, real money, real personal data.

## Data and invariants
`financiers`, `users`, `sessions`, `bike_models`, `riders`, `bikes`, `contract_templates`, `contracts`, `contract_versions`, `schedule_days`, `payments`, `allocations`, `fees`, `off_days`, `compliance_dates`, `promises`, `contacts`, `receipts`, `journal_entries`, `default_cases`, `approvals`, `audit_log`, `exceptions`, `days`. Invariants as tests: total owed equals cash price minus deposit plus finance charge, exactly in whole shillings; sum of allocations equals the payment; balance equals total owed minus allocated minus waived; off-days only shift dates; no UPDATE or DELETE on journal, receipts, allocations or agreed contract versions; a default stage cannot advance without an approval by a different user.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short contract and day id (never the rider's name or plate). Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real balances). `needs_review` and late success go to the exceptions queue.

## Privacy specifics
Rider names synthetic; minimum fields; masked phone numbers; no ID numbers, photos or location; retention and deletion described; a plain note that real use needs the financier's data-protection obligations under the Data Protection Act 2019 and the rider's consent; the explicit "no tracking" design decision explained in `docs/DECISIONS.md`.

## Demo "Try this" path
1. As the agent, create a contract for a KES 150,000 bike with a deposit and a daily amount and read the agreement. 2. As the rider, pay a day by prompt (mock success) and watch "confirming" then paid and "days to own" drop. 3. Report a garage week and approve it as the agent; see the end date move. 4. Use the demo clock to skip ahead and see arrears and the late fee cap. 5. Open the portfolio dashboard. 6. Walk a default case to the committee stage and see it wait for a second person. 7. Complete a contract and print the transfer note.

## Acceptance specifics (in addition to the Quality Bar)
Rider view usable one-handed at 360 px in sunlight contrast with 48 px targets; agent call list usable at 390 px; schedule, allocation and fee-cap property tests present; a labelled demo clock (demo only) tested; failure modes include a payment at the day boundary in Nairobi time, ahead payments across an off-day, an overpayment at the end of the contract, a callback late after completion, a double tap on Pay, two riders on one bike, a bike swapped mid-contract, and a lapsed insurance date. Demo state is per visitor: say so and provide **Reset demo**.
