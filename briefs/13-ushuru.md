# Brief 13: Ushuru (county market fees)

Repo: `Victor-Wambua/ushuru`. Architecture: **Pattern A**.
Topics: `county-revenue`, `market-fees`, `public-sector`, `mpesa`, `kenya`, `typescript`, `hono`, `sqlite`, `pwa`, `ledger`.

## One line
Market traders pay their daily stall fee by M-Pesa prompt and get a receipt anyone can verify, while a county market supervisor sees expected against collected revenue, per market and per collector, without relying on paper receipt books.

## Problem
In many markets a collector walks the rows and takes the daily fee in cash against a paper receipt book. Receipts are duplicated, handed over late or not at all, the collector's daily cash is hard to check against the market's size, traders are charged twice or are charged different amounts, and supervisors can only guess how much revenue leaks.

## Users and context
- **Revenue collector** (a cheap phone, outdoors in sunlight, a market with weak signal, walks rows of stalls).
- **Trader** (phone, wants a quick, fair, receipted payment).
- **Market supervisor or revenue officer** (phone and laptop, covers several markets).
- **County finance auditor** (laptop; reads, does not change).

## Core flows
1. **Set up**: markets and sections, stall register (stall number, section, stall type, trader, synthetic), a fee schedule per stall type (daily fee, weekly pass, monthly pass; **invented rates, never claim they are a real county schedule**), market days, holidays and waivers.
2. **Collector round**: pick a market and section; the stall list shows each stall as paid, unpaid or exempt today; tap a stall and either send a prompt to the trader's phone (the amount comes from the fee schedule, so the collector cannot type a different amount) or record **cash** (a receipt is created and the cash joins the collector's banking list). Works offline: a round is kept on the device and marked "not yet submitted" until synced (in the demo: in the local database).
3. **Trader pays by prompt**: the trader can also pay without a collector: enter the stall number and phone, see the fee, pay; they receive a receipt with a verify code and a QR.
4. **Receipt verification**: anyone enters or scans a receipt code and sees whether it is genuine, for which stall, market, date and amount (no phone number shown). This is the answer to duplicated paper receipts.
5. **Double-charge protection**: one fee per stall per day or pass period; a second payment for the same stall and day is refused before the prompt, or, if it arrives anyway, held in an exceptions queue as an overpayment to refund or credit by officer decision.
6. **Cash banking**: each collector's cash is listed against the day; the supervisor records the banked amount against a bank slip reference; differences show as a variance with a reason, never edited away.
7. **Supervisor dashboard**: expected against collected per market and day (expected = registered chargeable stalls times the schedule for market days, minus exemptions), collection rate, by channel (prompt, cash), by collector, unpaid stalls list, cash awaiting banking, variances, exceptions needing a person, a week and a month view.
8. **Adjustments and disputes**: a trader disputes a charge; the officer resolves it with a note, which makes an adjustment entry (never edits a receipt); waivers (for example a market closed by rain) are explicit and audited.
9. **Day and month close**: freeze and print a market report.

## Must / should / will not
- Must: fee calculation as a pure function with property tests (one fee per stall per period; passes cover the right days; waivers and exemptions are explicit; amounts are whole shillings; the collector cannot change the amount); append-only journal and receipt table; gapless numbered receipts per market; receipt codes unforgeable (HMAC) and verifiable; idempotent recording by gateway payment id; roles (collector, supervisor, auditor, officer) enforced on the server; collectors see only their assigned market; audit log of waivers, adjustments, cash entries and banking; masked phones.
- Should: a collector's end-of-day summary that must be acknowledged; heat map of unpaid stalls by section as a table first; a "stall inactive" flow so registers stay current.
- Will not: represent a real county, rates or by-laws; legal advice on fees; enforcement or penalties; real SMS; real money; real personal data; facial or biometric identification (state the non-goal); claims that it stops corruption (say what it does: makes receipts verifiable and variances visible).

## Data and invariants
`counties`, `markets`, `sections`, `stalls`, `traders`, `stall_assignments`, `fee_schedules` (effective-dated), `market_days`, `collectors`, `rounds`, `payments`, `receipts`, `cash_banking`, `variances`, `waivers`, `adjustments`, `exceptions`, `journal_entries`, `audit_log`, `periods`. Invariants as tests: at most one active fee payment per stall per period; receipt numbers gapless per market; a receipt code verifies only for a succeeded payment or recorded cash; collected = sum of journal entries; cash banked plus variance = cash collected; no UPDATE or DELETE on receipts, journal or banking records.

## Payments
Per `QUALITY-BAR.md` section 9. Reference = a short stall-day id (never the trader's name). Mock gateway by default; sandbox opt-in with the acknowledgement gate and flat KES 1 test charge (receipt marked "sandbox test", kept out of real revenue). `needs_review`, late success and duplicates go to the exceptions queue.

## Privacy specifics
Trader names synthetic; minimum fields (stall number, first name, phone); masked phone numbers; no photos, no ID numbers; public receipt verification shows no personal data; retention and deletion described; a plain note that real use needs the county's data-protection obligations under the Data Protection Act 2019 and a lawful basis for processing.

## Demo "Try this" path
1. Open the collector round for a market section and see paid and unpaid stalls. 2. Send a prompt to a trader (mock success) and watch "confirming" then paid. 3. Record a cash payment and note the receipt. 4. Verify a receipt code on the public page, then try the same stall again and be refused as a double charge. 5. Switch to the supervisor and see expected against collected and a cash variance. 6. Record the banking and explain the variance. 7. Close the day.

## Acceptance specifics (in addition to the Quality Bar)
The collector round usable one-handed at 360 px in direct sunlight contrast, with 48 px targets and the stall list scannable; offline behaviour demonstrated; the verification page works at 320 px and by QR decoded in a test; fee and journal property tests present; failure modes include a double tap on a stall, two collectors on one stall, a payment for the wrong stall, a callback late after day close, a cash entry for a stall already paid by prompt, a market closed mid-day, and a fee schedule change on a market day. Demo state is per visitor: say so and provide **Reset demo**.
