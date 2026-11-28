# Acceptance: <project name>

Copy this file to `docs/ACCEPTANCE.md` in the project and fill it in. Rules: a row is **Met** only with evidence
(a command and its result, a CI run URL, a file path, a screenshot path, a live URL and its HTTP status). A row is
**Not met** or **Not verified** otherwise, with the reason. Never delete a row to make the table look better.

Standard: <https://github.com/Victor-Wambua/engineering-standards/blob/main/QUALITY-BAR.md>

- Final commit: `<sha>`   CI run: `<url>`   Date: `<YYYY-MM-DD>`
- Live demo: `<url>` (HTTP `<status>`)   Source: `<url>`   Case study: `<relative path>`

## 1. Summary

| Met | Not met | Not verified |
|---|---|---|
| n | n | n |

## 2. Criteria

| ID | Criterion (QUALITY-BAR section) | Evidence | Status |
|---|---|---|---|
| H1 | No AI or tool attribution anywhere (1) | `git log --format=%B \| grep -i -E "co-authored\|generated with\|assistant"` returns nothing, and the owner's private list of forbidden names was searched across the repo with no hits | |
| H2 | No secrets, no real personal data (1, 8) | secret-scan job URL; fake-values-only `.env.example` | |
| H3 | No third-party runtime requests (1) | Playwright request log listing hosts contacted | |
| P1 | `docs/PRODUCT.md` complete (2) | file | |
| E1 | ADRs and honest "change with more time" (3) | `docs/DECISIONS.md` | |
| E2 | Threat model and ASVS L1 items (3, 8) | `docs/THREATS.md` | |
| E3 | Failure-mode table in README (3) | README section | |
| E4 | Money rules enforced and tested (3, 9) | test names and counts | |
| E5 | Strict types, lint, format in CI (3) | CI run URL | |
| E6 | Dependencies audited and licence-compatible (3, 8) | audit output, licence list | |
| R1 | README, LICENSE, CONTRIBUTING, SECURITY, CHANGELOG, templates, CODEOWNERS (3) | file list | |
| R2 | Release tag v0.1.0 with notes (3) | release URL | |
| R3 | Repo description, homepage, topics, social preview set (3, 10) | `gh repo view --json` output | |
| T1 | Domain coverage at or above 90 % (4) | coverage table (real figures) | |
| T2 | Invariants covered by property or exhaustive tests (4) | test names | |
| T3 | Idempotency, double-submit, reload, duplicate callback, race tests (4) | test names | |
| T4 | Failure-injection test per failure-mode row (4) | test names | |
| T5 | CI never calls a live gateway (4, 9) | network guard config | |
| T6 | CI green on a clean clone with documented commands (4) | CI run URL | |
| D1 | Core flows at 320, 360, 390, 412, 768, 1024, 1280, 1440, 1920 (5) | `docs/screenshots/` listing | |
| D2 | Light and dark designed and verified (5) | screenshots | |
| D3 | Orientation change, on-screen keyboard, 200 % zoom and text size (5) | notes and screenshots | |
| D4 | Touch, mouse, keyboard input; inputmode/autocomplete set (5) | notes | |
| D5 | reduced-motion, forced-colors, print where relevant (5) | notes and screenshots | |
| D6 | Chromium, Firefox, WebKit run (5) | results per engine, or Not verified | |
| D7 | Low-end profile (4x CPU, Slow 4G, offline) (5) | numbers | |
| D8 | Physical devices (5) | **Not verified**; owner checklist in section 4 | |
| F1 | Shell JS at or under 150 KB gzip; first-load under 300 KB (5) | measured sizes | |
| F2 | LCP, CLS, INP budgets (lab) (5) | numbers | |
| F3 | Lighthouse mobile: 90 / 100 / 95 / 90 (5) | scores | |
| U1 | `docs/UX-REVIEW.md` written; heuristics, steps counted (6) | file | |
| U2 | All states designed and screenshotted (6) | screenshots | |
| U3 | Content design and forms reviewed (6) | file | |
| U4 | Not template-made checklist passed (6) | file | |
| A1 | axe: zero serious or critical, every view, 320 and 1440, both themes (7) | run output | |
| A2 | Keyboard-only walkthrough of each core flow (7) | notes | |
| A3 | Contrast computed for both themes (7) | table | |
| A4 | Screen readers (7) | **Not verified**; owner script in section 4 | |
| S1 | CSP, headers, cookie flags (8) | header dump | |
| S2 | Auth limits, lockout, role checks on every action (8) | tests | |
| S3 | Privacy: minimum data, retention, delete path (8) | file | |
| M1 | Gateway rules: idempotency, confirming, needs_review, over-cap (9) | tests | |
| M2 | Real vs simulated stated; sandbox opt-in gate (9) | UI screenshot, README | |
| L1 | Live demo works, guided path, Reset, banner, update bar (10) | URL, screenshots | |
| L2 | Every link returns 200, CI link check (10) | job URL | |
| L3 | README first lines: Live demo, Source, Case study (10, 11) | README | |
| X1 | Lead's independent Chrome pass at 390, 768, 1440 (6, 12) | section 3 | |

## 3. Lead review (independent pass in a real browser)

| Viewport | Core flows | Findings | Fixed |
|---|---|---|---|
| 390 | | | |
| 768 | | | |
| 1440 | | | |

## 4. Owner device checklist (cannot be done by the builder)

1. Open the live demo on a real Android phone (Chrome) and an iPhone (Safari) if available; complete the core flow.
2. Open it on a tablet in both orientations; complete the core flow.
3. Open it on a laptop at 100 % and 200 % zoom.
4. With a screen reader (TalkBack, VoiceOver or NVDA), complete the core flow; note anything unannounced.
5. Switch the device to dark mode and to a large text size; check nothing is cut off.
6. Turn on airplane mode after first load; check the offline message and that nothing is lost.

## 5. Deviations from the standard

| Item | What differs | Why |
|---|---|---|
