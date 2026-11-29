# Quality bar and acceptance criteria

How every project in this portfolio is built, reviewed and accepted. Written for a builder who ships like a senior
solutions engineer: someone who has seen systems fail in production, writes down decisions, designs for failure
first, and says plainly what has and has not been verified.

A project is **accepted** only when every applicable criterion below has **evidence** (a command output, a CI run,
a screenshot path, a live URL) recorded in its `docs/ACCEPTANCE.md`, and anything not verified is **stated as not
verified**. "Probably fine" is not evidence. Where a criterion cannot be met, say so and why; never hide it.

Priorities when they conflict: **1. money and data safety, 2. honesty, 3. accessibility and usability, 4. correctness,
5. performance, 6. polish.**

---

## 1. Hard rules (never negotiable)

1. **No AI or tool attribution anywhere**: no co-author trailers, no "generated with" lines, and no assistant, model
   or vendor names in commits, code, docs, metadata, PR text or screenshots. Short imperative commit messages
   under the configured git identity.
2. **Honesty.** No invented numbers, users, testimonials, benchmarks or compliance claims. All sample data is
   synthetic. Nothing is "validated with real users" unless it was. Say "assumption" for assumptions.
3. **No real money, no real personal data.** Payments use the owner's `mpesa-gateway` in mock mode by default; the
   Safaricom sandbox is opt-in only (section 9). No real names, phone numbers, ID numbers or children's data.
4. **No secrets in the repository**, ever. Variable names and fake values only. Secrets are set by the owner in the
   host. Do not print, log or commit a secret, token, PIN, passkey or full phone number.
5. **No third-party requests at runtime**: no CDNs, external fonts, analytics, trackers or embeds. System font stacks.
   Everything works offline after first load where the product is an installable app.
6. **Touch only your own repo.** Do not edit another repo; read them freely.
7. If the permission system denies a git, gh or network action, **stop and report**; do not work around it.

## 2. Product definition (before code)

A `docs/PRODUCT.md` that a stranger can read in five minutes:

- **Problem** in the user's words, with the concrete failure today (who loses what, when).
- **Users and context**: personas (role, device, connectivity, language, skills) and the situation of use
  (counter, office, roadside). Kenyan context: M-Pesa, paybill/till, shared phones, patchy data, power cuts.
- **Jobs to be done** and the **three to five core flows**, each with a happy path and the top failure paths.
- **Scope and explicit non-goals** (what this will not do, and why).
- **Assumptions and risks**, each marked unvalidated, with how you would validate it with real users.
- **Success measures** you could actually measure (time to complete a sale, errors per day), as hypotheses only.
- **Regulatory and ethical notes**: Data Protection Act 2019 (data minimisation, consent, retention, deletion),
  fair treatment of people in difficulty, no legal or tax advice. Say "not legal advice; confirm with a professional".

## 3. Engineering standards

**Architecture**
- `docs/DECISIONS.md` as short ADRs: context, options considered, decision, consequences. At least one honest
  "what I would change with more time".
- A **threat model** (`docs/THREATS.md`): assets, actors, abuse cases, mitigations, residual risk (STRIDE-lite is
  enough). For payment products include: replayed callbacks, double submit, race on the same resource, tampered
  amounts, enumeration, rate-limit evasion, insider misuse.
- A **failure-mode table** in the README: what happens when the network drops, the gateway is slow, the callback
  never arrives, arrives twice, arrives late, the browser reloads mid-payment, two staff act at once, storage is
  full or blocked, the clock is wrong.
- **Money rules**: integer amounts only (never floats), explicit currency, whole-shilling input validation, an
  append-only double-entry journal (or an equivalent ledger) enforced by constraints/triggers where the platform
  allows, every state change audited, idempotency keys on every create, idempotent processing of every callback,
  and "never mark paid until the gateway says succeeded" (a callback alone is not proof).
- **Data model** with stated invariants, written as tests (property-based where it fits: ledgers balance,
  allocations sum to payments, no negative stock, no double booking).
- Time: store UTC, display Africa/Nairobi, day boundaries at Nairobi midnight, no `Date.now()` scattered through
  logic (inject a clock for tests).
- Simplicity: the smallest thing that solves the problem; boring, well-known technology; no framework added
  without a reason recorded in an ADR; minimal dependencies, each justified, pinned by lockfile, licence-compatible
  (MIT/Apache/BSD/ISC), no known-vulnerable versions (`npm audit` / `composer audit` results recorded).

**Code quality**
- Strict TypeScript (`strict`, no `any` without a comment) or strict PHP types; formatter and linter in CI.
- Small modules with one job; pure domain logic separated from I/O; the gateway and storage behind interfaces with
  test doubles.
- No dead code, no commented-out blocks, no TODOs without an issue, no console noise in production paths.
- Errors are typed and mapped to user-safe messages; never leak stack traces, SQL or internals to users.
- Structured logs without PII; a correlation id per request where there is a server.

**Repository hygiene** (this is what a reviewer opens first)
- `README.md`, `LICENSE` (MIT), `CONTRIBUTING.md`, `SECURITY.md` (how to report, scope, no bounty promise),
  `CHANGELOG.md` (Keep a Changelog), `.editorconfig`, `.gitignore`, issue and PR templates, `CODEOWNERS`.
- Conventional, atomic commits; a tagged release `v0.1.0` with release notes (what works, what is known-missing).
- Dependabot (or Renovate) config for the ecosystem; Actions pinned to a major version or SHA.
- GitHub repository settings (via `gh repo edit`): description, **homepage = the live demo**, 6 to 10 topics, a
  **social preview image** (1280x640 PNG under 400 KB), Issues enabled, Pages/Workers demo link in the About box.

## 4. Testing standard

- **Pyramid**: fast unit tests for domain logic; integration tests against the real storage engine (not mocks of
  it); contract tests pinning the gateway request/response shapes; a small number of end-to-end browser tests for
  the core flows; failure-injection tests for every failure-mode row.
- **Targets**: domain logic at or above **90 % line and branch coverage** (report the real figure; do not game it),
  every invariant covered by a property test or an exhaustive table, every bug found while building gets a
  regression test that fails without the fix.
- **Deterministic**: no sleeps for synchronisation, no reliance on wall-clock date (a test that breaks on a
  Tuesday is a bug), no network. CI **never** calls a live gateway.
- **Idempotency and concurrency**: tests that double-submit, reload mid-flow, deliver the same callback twice and
  race two actors on one resource.
- **Visual evidence**: Playwright screenshots at the breakpoints in section 5, light and dark, stored under
  `docs/screenshots/` (PNG under 400 KB each), regenerated by a script (`npm run screenshots`).
- Flaky tests are defects: fix or delete with an explanation. CI must be green on the final commit, on a clean
  checkout, with the repo's own documented commands.

## 5. Device, browser and environment matrix (acceptance)

Design **mobile first**, then enlarge. Test and screenshot every core flow at each of these viewport widths:

| Class | Widths (px) | Notes |
|---|---|---|
| Small phone | **320**, 360 | No horizontal scroll, no clipped controls, all actions reachable one-handed |
| Phone | **390**, 412 | Primary design target for field products |
| Tablet portrait | **768** | Layout adapts (not a stretched phone); touch targets stay 44 px+ |
| Tablet landscape / small laptop | **1024** | Two-column layouts appear where they help |
| Desktop | **1280**, **1440**, 1920 | Content line length capped (about 70 characters), no vast empty canvas |

Also verify:
- **Orientation change** (portrait to landscape) without losing state; keyboard open on phone does not hide the
  active field or primary button.
- **Zoom and text size**: 200 % browser zoom and 200 % text size without loss of content or function (WCAG
  reflow, 320 CSS px equivalent).
- **Input modes**: touch, mouse and keyboard-only; pointer targets 44 px (24 px absolute minimum); `inputmode`,
  `autocomplete`, `enterkeyhint` set correctly on every field; numeric keypads for numbers.
- **Preferences**: `prefers-color-scheme` light and dark (a designed dark palette, not an inversion),
  `prefers-reduced-motion`, `forced-colors` (Windows high contrast), `prefers-contrast`, print stylesheet for
  anything a person might print (receipts, statements, reports).
- **Browsers**: Chromium, Firefox and WebKit engines through Playwright where installable; record any engine that
  could not be run as **not verified**. Last two major versions of evergreen browsers; Android Chrome and
  Samsung Internet behaviour reasoned from engine tests, flagged as not verified on a device.
- **Low-end conditions**: CPU throttled 4x and a Slow 4G network profile (and an offline profile for installable
  apps) in the performance run. The app must remain usable, show progress, and never block on a non-essential
  request.
- **Physical devices**: the builder cannot test these. Mark **"not verified on physical devices"** and list the
  owner's device checklist in `docs/ACCEPTANCE.md` (open the live demo on a real Android phone, a tablet and a
  desktop; complete the core flow; screenshot any problem).

**Performance budgets** (measured, reported with real numbers, on the mobile profile):
- Initial app shell JavaScript **at or under 150 KB gzipped**, total transfer for first load under 300 KB.
- Largest Contentful Paint **at or under 2.5 s**, Cumulative Layout Shift **at or under 0.1**, Interaction to Next
  Paint **at or under 200 ms** (lab proxies are acceptable; label them as lab).
- Lighthouse (mobile): **Performance 90+, Accessibility 100, Best Practices 95+, SEO 90+** for public pages.
  If a score is lower, record the number and the reason; do not delete the audit.
- No layout shift on load; images sized with width/height; fonts are system fonts.

## 6. UI and UX review (a written review, not a vibe)

Each project gets `docs/UX-REVIEW.md` with evidence. Review against:

1. **Nielsen's ten heuristics**, one line each with the screen where it is met or violated.
2. **Task success**: each core flow completed in the fewest steps; steps counted and recorded; time-to-complete for
   the main flow stated as a hypothesis.
3. **States**: empty, loading, error, offline, success, partial, long text, very many items, zero results, first
   use, session expiry. Every state designed and screenshotted.
4. **Content design**: plain, concrete, short sentences; one voice; error messages say what happened and what to
   do next, next to the field; no jargon, no filler, no exclamation marks, no "seamless/powerful/effortless";
   amounts as `KES 1,250` with tabular figures; dates in Nairobi time, unambiguous.
5. **Forms**: visible labels, helpful hints, inline validation on blur and on submit, input preserved on error,
   focus moved to the first invalid field, no placeholder-as-label, sensible defaults, never ask for data you do
   not use.
6. **Feedback and safety**: immediate acknowledgement of every action, confirmation for destructive or
   irreversible actions with the consequence stated, undo where possible, double-submit impossible.
7. **Information hierarchy**: the one thing a user came to do is the most prominent; secondary actions are
   quieter; numbers first where it is a money screen; consistent spacing scale and type scale from design tokens.
8. **Not template-made**: no centred gradient hero, no row of three identical rounded cards, no pill badges
   everywhere, no emoji or dingbats as decoration, no soft shadow on everything, no stock icon rows, no
   purple-to-blue gradient. A clear point of view: one display and one text face from the system stack, tabular
   figures, hairline rules, a restrained palette with one accent, content-specific visual ideas, real tables for data.
9. **Accessibility in the review** (next section) and **internationalisation readiness**: all copy in one strings
   module so Kiswahili can be added; numbers, currency and dates via `Intl` with `en-KE`; layouts tolerate text
   about 40 % longer.
10. **A second pair of eyes**: the lead performs an independent pass in a real Chrome at 390, 768 and 1440 widths
    and records findings in `docs/ACCEPTANCE.md`. Blocking defects must be fixed before acceptance.

## 7. Accessibility (WCAG 2.2 Level AA, target AAA where cheap)

- Semantic HTML first: one `h1` per view, ordered headings, landmarks (`header`, `nav`, `main`, `footer`), real
  buttons and links, tables with captions and header scope, lists as lists. ARIA only where HTML cannot.
- Every control has an accessible name; every input a visible label; errors associated with fields
  (`aria-describedby`); status changes announced through live regions; focus managed on route and dialog changes
  (dialogs trap focus, `Escape` closes, focus returns); a skip link; visible focus ring on every state, never
  clipped; no keyboard traps.
- **Contrast** 4.5:1 for text and 3:1 for UI and focus indicators, in both themes, computed not guessed. Colour is
  never the only signal (status has a word or shape).
- Target size 44 px (24 px minimum); no motion without a reduced-motion alternative; no content that flashes;
  `lang` set; unique `title` per view; zoom to 200 % works.
- **Evidence**: automated axe run on every view at 320 and 1440 widths in light and dark with zero serious or
  critical violations (record any minor ones), plus a manual keyboard-only walkthrough of each core flow with notes.
  Screen readers (VoiceOver, TalkBack, NVDA) cannot be run by the builder: mark **not verified**, and give the
  owner a short script to try.

## 8. Security and privacy

- Strict **Content-Security-Policy** (scripts from self only, no inline), HSTS where applicable, `X-Content-Type-
  Options`, `Referrer-Policy`, `Permissions-Policy`, frame protection; cookies `HttpOnly`, `Secure`, `SameSite`.
- Authentication: PINs/passwords stored only as salted, slow hashes with parameters measured against the platform
  limits and documented; rate limiting and lockout with back-off; sessions expire; an inactivity lock for shared
  devices; role checks on **every** server action (never only in the UI); CSRF protection on state changes.
- Input: validate on the server, encode on output, parameterised queries only, size limits on every body,
  allow-lists for enumerations; no user-supplied URLs fetched server-side without an allow-list.
- Secrets management: only in host secrets; a secret-scan in CI; `.env*` ignored; example files hold fake values.
- Privacy by design: collect the minimum; phone numbers only as a keyed hash plus a masked copy unless the product
  truly needs the number and the person consented (then encrypted at rest, deletable); retention stated and
  enforced; a data-export and delete path described; logs and screenshots contain no real personal data.
- Dependencies: audit results recorded, no unmaintained packages, licences listed.
- **OWASP ASVS Level 1** items relevant to the product are checked off in `docs/THREATS.md` with the test or file
  that proves each one.

## 9. Payments standard (every project that takes or moves money)

- Use the owner's gateway: mock `https://mpesa-gateway.victorwambua004.workers.dev` by default, public demo
  publishable key `pk_sandbox_duka_demo_4f9c2a7e` from browsers; server-side secret keys only on a server. The
  real-prompt sandbox `https://gateway-sbx.victorwambua004.workers.dev` is **opt-in only** behind an acknowledgement
  that is never remembered ("this sends a real prompt to the number you enter; use only your own number; whether
  approving it debits a real wallet has not been checked"), a flat KES 1 test charge, and no phone prefill.
- Contract: `https://github.com/Victor-Wambua/mpesa-gateway` (`docs/API.md`, README "Observed against the real
  Safaricom sandbox"). `Idempotency-Key` on every create, persisted **before** the call; the business id as the
  `reference` (letters, digits, `.` `_` `:` `-`, 64 max; Safaricom shows 12); poll `GET /v1/payments/:id` every
  ~1.5 s with back-off, pause when hidden, honour `Retry-After`; use `payment.status` as truth.
- States `pending | succeeded | failed | cancelled | timed_out | needs_review`. Show "confirming" (never "paid")
  while the gateway verifies a success (10 to 30 s). `needs_review` and `late_success` are **never** auto-applied:
  they go to a person with plain next steps. Recording a payment is idempotent by gateway payment id and receipt.
- The mock key caps a payment at KES 1,000 and the sandbox key at KES 100: handle over-cap amounts honestly (flat
  KES 1 stand-in labelled as a test, or split, or refuse with a message).
- State what is real (gateway, ledger, idempotency, verified callbacks) and what is simulated (the Daraja side in
  mock mode). Two KES 1 sandbox payments have been completed with a PIN (a small sample); whether a sandbox
  success debits a real wallet has **not** been checked. Never claim more.
- A real shop needs a live till or paybill through Daraja Go Live; no project claims production readiness.

## 10. Demo, links and distribution (acceptance)

- A **live demo** that works with no installation: GitHub Pages at `https://victor-wambua.github.io/<repo>/` (static
  build; per-visitor state in the browser, with a **Reset** control) or, for products that genuinely need a server,
  a Cloudflare Worker prepared for the lead to deploy (the builder does not create Cloudflare resources or set
  secrets; it ships `wrangler.jsonc`, migrations, a seed, and exact steps and variable names).
- The demo opens on a short guided path ("Try this" with 3 to 5 steps) and a banner stating what is simulated.
- **Links** (all verified `200`, checked by a CI job and by the lead): live demo, source, case study, design
  decisions, screenshots. The README begins with **Live demo | Source | Case study** links; the GitHub repo's
  homepage field is the live demo; every in-repo link is relative and resolves; no link to a private resource.
- Demo robustness: works on first load with seed data, survives reload, Reset restores a known state, service
  worker updates show a "new version ready, reload" bar, no console errors, no failed requests other than the
  documented gateway calls, offline behaviour defined.
- The lead adds each demo link to the portfolio Projects page after acceptance.

## 11. Documentation standard

- **README** order: one-line description; Live demo / Source / Case study links; a screenshot row (phone and
  desktop); what it is and who it is for; **how it works** (architecture diagram, ASCII or SVG, and the main
  flow); how to run locally (copy-paste commands that were actually run); tests and how to run them; **what is
  verified and what is not** (a table, with the evidence); failure modes; limits and non-goals; roadmap;
  licence. No marketing language.
- `docs/CASE-STUDY.md`: problem, constraints, key decisions and trade-offs, what went wrong and how it was found,
  results (measured, not invented), what I would do next.
- `docs/API.md` if there is an API (request and response examples that were run).
- `docs/ACCEPTANCE.md` (template in `ACCEPTANCE-TEMPLATE.md`): every criterion, evidence, status, and the lead's
  review and the owner's device checklist.

## 12. Definition of done (the gate)

All of the following, with evidence, on the final commit:

1. CI green on a clean clone: format, lint, typecheck, unit, integration, e2e, accessibility, build, link check,
   dependency audit, secret scan, deploy dry-run.
2. Every core flow works at 320, 390, 768, 1024, 1440 in light and dark; screenshots committed.
3. axe: zero serious or critical issues; keyboard-only walkthrough done; contrast computed.
4. Performance budgets measured and reported (real numbers, lab labelled).
5. UX review written (`docs/UX-REVIEW.md`) and blocking findings fixed.
6. Threat model, decisions, product definition, case study and README complete and honest.
7. Live demo deployed (or deploy-ready for the lead) and every link returns 200; repo settings, topics, social
   preview, release tag and homepage set.
8. `docs/ACCEPTANCE.md` complete: nothing ticked without evidence; every "not verified" listed with the reason.
9. The lead's independent Chrome pass done and recorded.

A project that misses any item is **not accepted**; it is reported with the gap, not rounded up.

## 13. The builder's final report (under 300 words)

What was built; the acceptance table summary (met / not met / not verified); test counts and coverage figures; CI
and demo URLs with the HTTP status; performance numbers; accessibility results; every deviation from this
document and why; what the owner should check on a physical phone, tablet and desktop.

## 14. Rules added after wave 1 (these are binding)

1. **Boundary between projects.** A builder never writes to another project's repository, database, secrets or
   deployment, including the gateway's database. If a project needs something from another system (for example a
   server-side gateway key), the builder stops, records the need in `docs/OPERATIONS.md`, and asks the lead, who
   provisions it through a documented procedure. Reading other repos is always fine.
2. **Deploying.** Builders do not deploy, create cloud resources or set secrets unless the owner explicitly directs
   it in that session. "Deploy-ready" (config, migrations, seed, exact steps, variable names) is the acceptance
   bar. Anything that was deployed, created or written outside the repo is listed in `docs/OPERATIONS.md`: what,
   where, when, and how to undo it.
3. **Repositories are created by the lead** before a session starts, so a permission stop on repo creation cannot
   block a build. A builder still pushes, edits repo settings and enables Pages itself; if any of that is denied it
   stops and reports which action.
4. **Shared-state demos need a reset.** A demo whose state is shared between visitors (a Worker with a database)
   must ship a nightly scheduled reset to seed data, an owner-only reset, a banner saying "shared demo, resets
   nightly", and no real data. Per-visitor demos (state in the browser) must ship a Reset control. A demo with
   neither fails the acceptance row L1.
5. **Reproducible measurements.** Lighthouse, axe and the link checker are installed as dev dependencies and run
   by package scripts (and CI where possible), not by ad hoc `npx` downloads. If the network blocks a tool, the
   criterion is "not verified", never skipped silently.
6. **Evidence labels.** The final report and `docs/ACCEPTANCE.md` separate "verified by script" from "viewed in a
   real browser by the builder" from "verified by the lead" from "not verified". "CI is green" always means the
   `main` branch at the final commit, not a branch or a bot's pull request.
7. **Dependency bots.** Dependabot is configured weekly, grouped, with at most three open pull requests. The builder
   merges or closes the pull requests it caused (after CI is green) before the final report, so a new repo does not
   open with a pile of stale bot branches. If the environment denies the merge, the builder does not work around it:
   it lists each open pull request with its CI state in the final report and the lead merges or closes it.
8. **Pending lead pass.** No project is "accepted" until the lead's independent browser pass (section 12, item 9)
   is recorded. Before that it is "built and awaiting review".
9. **Phone first screen.** The demo banner is one line on a phone (about 50 px) with a "Details" control that holds the
   full text, the guided path, Reset demo and the source link. The first screen shows the product, not the banner.
   A status line that only matters to screen readers is visually hidden, not shown above a form.
10. **Numbers never break.** No table cell or label breaks a figure across lines at 320 px (no "2,80" over "0").
    Use shorter headings, tighter padding or a stacked layout under 480 px, tabular figures, and a test for it.
    A long list of near-identical blocks on a phone (every fee head, every day) is grouped and collapsed by default
    when it is paid or zero.
11. **A paid screen updates everything on it.** After a payment is confirmed, any balance or "you owe" heading on the
    same screen shows the new figure, and the status panel is scrolled into view and announced.
12. **First load.** The sign-in or landing screen of a static demo stays under the first-load budget; a database
    engine that is only needed after sign-in is loaded lazily, and where that is not done the deviation is
    recorded with its size.
