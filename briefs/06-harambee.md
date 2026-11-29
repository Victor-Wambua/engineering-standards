# Brief 6: Harambee (pledges and contributions)

Repo: `Victor-Wambua/harambee`. Architecture: **Pattern B** (Cloudflare Worker + D1 + PWA, deploy-ready for the lead).
Topics: `fundraising`, `harambee`, `pledges`, `mpesa`, `stk-push`, `kenya`, `cloudflare-workers`, `d1`, `hono`, `pwa`.

## One line
A committee runs a fundraising drive (a wedding, a funeral, school fees, a medical bill), contributors pledge and pay by M-Pesa prompt from one shared link, and everyone can see, in a plain public ledger, what was pledged, what was paid and what it was spent on.

## Problem
Harambees run on WhatsApp groups and paper lists. Pledges are made in a message and forgotten, the treasurer keeps a notebook, cash and M-Pesa are mixed, people ask "has so-and-so paid?" in the group, nobody can say what the total is today, and after the event there are suspicions about where the money went.

## Users and context
- **Organiser or committee chair** (phone, shares the link in WhatsApp groups).
- **Treasurer** (phone and laptop; records cash, reconciles, writes the report).
- **Contributor** (phone, opens the link inside WhatsApp's in-app browser; wants to pledge or pay in two taps).
- **Committee second signatory** (phone; approves disbursements).

## Core flows
1. **Create a drive**: title (max 60 characters), purpose in plain words, target amount, deadline, the committee (chair, treasurer, secretary and a second signatory, synthetic in the demo), where the money goes (shown as the organiser's own M-Pesa till or number; **Harambee never holds money**).
2. **Public drive page** (no account, mobile first): title, purpose, committee names, progress (raised against target, days left), a pledge button and a pay-now button, recent contributions (names only where the contributor chose to show them; "Anonymous" otherwise), the **public ledger** link, a "report this drive" action and an unmistakable "unverified organiser" notice in this demo.
3. **Pledge**: amount, optional name (shown or anonymous), the date they promise to pay by, and a phone number (for the reminder and the prompt; never shown). A pledge is a promise, not money, and is shown separately from money received.
4. **Pay now or pay a pledge by prompt**: enter the number, get a prompt, receive a receipt with a verify code; a payment can fulfil a pledge fully, partly or be a gift with no pledge.
5. **Treasurer desk**: pledges due, overdue and fulfilled; contributors who have paid, partly paid or not paid (never shown to other contributors); record **cash received** (amount, who gave it, who counted it) which needs a second committee member's approval before it counts; draft reminders (simulated, never sent).
6. **Spending**: record a disbursement (amount, payee, purpose, evidence reference) which needs the **two-person rule** (treasurer proposes, a different committee member approves); a disbursement can never exceed money received minus money already spent.
7. **Public ledger**: money in (verified M-Pesa, approved cash), money out (approved disbursements with purposes), balance, pledges outstanding; it reconciles by construction and is exportable as CSV with masked contributor identifiers; contributor names appear only where they consented.
8. **Close the drive**: final report (raised, spent, balance, unfulfilled pledges), balance disposition (returned, carried to another purpose with approval), and the ledger freezes.

## Must / should / will not
- Must: totals as pure functions with property tests (raised = verified payments plus approved cash; balance = raised minus approved disbursements; never negative; fulfilment never exceeds a pledge unless recorded as a gift; the two-person rule holds for every disbursement and every cash entry); idempotent payment creation per contributor attempt (key persisted before the gateway call); never show money as received until the gateway says succeeded (with "confirming"); `needs_review` never auto-applied; append-only ledger and audit log; roles enforced on the server; strict CSP; CSRF on committee actions; masked phones; receipts and verify codes unforgeable (HMAC).
- Should: a "share my pledge" card, a drive template for common occasions, an offline-tolerant treasurer shell.
- Will not: hold or move money (state plainly, and explain that the drive's money is paid to the organiser's own M-Pesa), verify organisers or medical claims, run payouts, take recurring payments, real SMS, real money, real personal data.

## Data and invariants
`drives`, `committee_members`, `users`, `sessions`, `pledges`, `contributions` (one gateway payment per attempt), `cash_entries`, `disbursements`, `approvals`, `receipts`, `reports`, `audit_log`, `rate_limits`, `ledger_entries`. Invariants: ledger entries sum to the balance; a disbursement or cash entry counts only with an approval by a different committee member; receipt code verifies only for succeeded payments; closed drives accept no entries.

## Payments
Per `QUALITY-BAR.md` section 9. Server-side calls to the gateway with a secret key (`GATEWAY_URL`, `GATEWAY_SECRET_KEY`), as KioskPay and Pay Link do (copy their gateway client, retries, cron re-check, `global_fetch_strictly_public`). Mock by default; a second `sandbox` environment config for real prompts with the strong warning, a KES 1 flat charge and the buyer-side acknowledgement. **Gateway keys are the lead's to provision. Never insert, read or alter anything in the gateway's database or repo; state in your docs the key type and permissions you need, and the lead supplies the value as a Worker secret.**

## Privacy specifics
Contributors' names are shown only by choice; "Anonymous" is the default; phone numbers hashed and masked; no contributor ranking and no shaming list; pledge reminders go only to the pledger; medical and bereavement drives carry extra care in wording (no photos, no diagnoses in the demo); retention and deletion described; a plain note that real use needs the committee's obligations under the Data Protection Act 2019.

## Demo "Try this" path
1. Open the public drive page for a school-fees harambee. 2. Pledge KES 2,000 as a contributor, then pay half by prompt (mock success) and watch "confirming" then paid. 3. Sign in as treasurer, record a cash contribution and see it wait for approval. 4. Approve it as the second signatory. 5. Propose a disbursement and approve it as a different member. 6. Open the public ledger and see it balance. 7. Close the drive.

## Acceptance specifics (in addition to the Quality Bar)
The public page tested at 320, 360, 390 and in a narrow in-app-browser-like viewport; works with the keyboard open; the two-person rule and balance invariants proven by tests, including a race of two approvals; failure modes include a pledge paid twice, a payment after the drive closes, a callback late after close, a cash entry approved by its own author, a disbursement exceeding the balance, a gateway outage, and a fake-drive report. The live demo needs a **nightly reset and an owner-only reset control in demo mode** (see section 14), because it is shared state. Deploy-ready files and exact variable names documented; the builder does not deploy and does not write to the gateway.
