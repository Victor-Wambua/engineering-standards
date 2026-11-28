# Brief 10: Pay Link (payment links and QR for social sellers)

Repo: `Victor-Wambua/pay-link`. Architecture: **Pattern B** (Cloudflare Worker + D1 + PWA, deploy-ready for the lead).
Topics: `payment-links`, `mpesa`, `stk-push`, `social-commerce`, `kenya`, `cloudflare-workers`, `d1`, `hono`, `pwa`, `qr`.

## One line
A seller makes a link or QR for an amount, shares it on WhatsApp, and the buyer opens it, enters their number and approves an M-Pesa prompt: no paybill, no till, no screenshots of receipts.

## Problem
Sellers on WhatsApp and Instagram collect money by sending a number, then ask for a screenshot and cross-check messages. Buyers mistype, sellers lose track, and fake screenshots are common.

## Users and context
- **Seller** (phone, mobile data, shares through WhatsApp, may be a one-person business).
- **Buyer** (phone, opens a link inside WhatsApp's in-app browser, wants two taps and a PIN).

## Core flows
1. **Seller signs in** with a PIN (as in KioskPay: demo PINs published in demo mode only; real deployments use owner-set PINs; lockout, rate limits).
2. **Create a link**: amount fixed or buyer-chosen (with min and max), description (max 40 chars, shown to the buyer), optional quantity, expiry, single-use or multi-use, an internal reference.
3. **Share**: short URL, QR (rendered locally, no third-party), a "Share on WhatsApp" button (`wa.me` link with a prefilled message), copy button.
4. **Buyer page** (public, mobile-first, no account): shows seller display name, description, amount; buyer enters own number; prompt; clear states (waiting, confirming, paid with receipt, cancelled, no response, failed, needs review); retry; a receipt page the buyer can save or share, with a verify code the seller can check.
5. **Seller dashboard**: today's collected, paid count, success rate, links with status (active, paid, expired), recent payments, repeat buyers (opt-in only), outcome breakdown, needs-attention list (late success, mismatch, stuck), CSV export with masked phones, day close.
6. **Receipt verification**: a seller or anyone enters a receipt code and sees whether it is a genuine paid link (without exposing the buyer's number), which answers the fake-screenshot problem.
7. **Link safety**: unguessable ids, per-link and per-phone rate limits, amount limits, a "report this link" action, the seller's verified display name rule (no impersonation: the display name is set by the owner and shown with "unverified seller" wording in this demo).

## Must / should / will not
- Must: idempotent payment creation per buyer attempt (key persisted before the gateway call); a single-use link cannot be paid twice (race tested); never show paid until the gateway says succeeded (with "confirming"); `needs_review` never auto-applied; receipts immutable; append-only audit log; role checks server-side; strict CSP; CSRF on seller actions; masked phones; QR and verify code unforgeable (HMAC).
- Should: link templates, expiry reminders, offline-tolerant dashboard shell.
- Will not: hold or move money, split payments, refunds (state the non-goal and explain the manual process), real seller identity verification, real SMS.

## Data and invariants
`sellers`, `users`, `sessions`, `links`, `link_payments` (one gateway payment per attempt), `receipts`, `reports`, `audit_log`, `rate_limits`, `days`. Invariants: a single-use link has at most one succeeded payment; receipt code verifies only for succeeded payments; totals equal the sum of succeeded payments; day close freezes totals.

## Payments
Server-side calls to the gateway with a secret key (`GATEWAY_URL`, `GATEWAY_SECRET_KEY`), as KioskPay does (copy its gateway client, cron re-check, `global_fetch_strictly_public`). Mock by default; a second `sandbox` environment config (separate Worker, database, secrets) for real prompts with the strong warning banner, KES 1 flat charge for the buyer page in that environment, and the buyer-side acknowledgement gate.

## Demo "Try this" path
1. Sign in as the demo seller. 2. Create a KES 1,500 link for "Black leather sandals" and open it on a second tab as a buyer. 3. Pay by prompt (mock) and see "confirming" then paid. 4. Verify the receipt code. 5. Try paying a single-use link twice. 6. Check the dashboard and close the day.

## Acceptance specifics
The buyer page tested at 320, 360, 390 and inside a narrow in-app-browser-like viewport; works with the keyboard open; the QR scannable at small sizes (checked by decoding it in a test); WhatsApp share link verified; failure modes include expired link, link at cap, buyer reloads mid-payment, two buyers pay a single-use link at once, gateway unreachable (reuse KioskPay's retry and needs-review behaviour); deploy-ready files and exact variable names documented; the builder does not deploy.
