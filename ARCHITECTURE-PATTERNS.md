# Architecture patterns to reuse

Two patterns cover every project here. Read the reference repos before designing; copy their structure, not
their names.

## Pattern A: real server code running in the browser (static demo, per-visitor state)

Use when the product is a back-office or workflow app and the demo should need no hosting and no shared state.

- Domain and server code in TypeScript (Hono routes, services, SQL), the same code a real deployment would run on
  Node or Cloudflare Workers. In the demo, SQLite runs as WebAssembly (`sql.js`, or `@sqlite.org/sqlite-wasm` when
  FTS5 is needed) behind the same repository interface, `fetch('/api/*')` is answered by the app inside the page,
  and the database file is kept in IndexedDB. Node built-ins are swapped through small shims, never by editing the
  domain code.
- A **Reset demo** control, seed data on first load, a banner that says what is simulated, a service worker for
  offline use with the "new version is ready, reload" bar (`src/lib/swUpdate.ts` in `duka-storefront`).
- Static build to GitHub Pages: copy `.github/workflows/pages.yml` from `duka-storefront`; base path
  `/<repo>/`; hash routing; `404.html` that works under the sub-path.
- References: `Victor-Wambua/duka-admin`, `Victor-Wambua/tiketi`, `Victor-Wambua/maktaba`,
  `Victor-Wambua/kikao` (all run their real server code in the browser).

## Pattern B: Cloudflare Worker + D1 + installable PWA (real multi-device state)

Use when two devices or people must share state live (a link a buyer opens, a kiosk and an owner).

- One Worker (TypeScript, Hono) serving `/api/*` and the built PWA as static assets, D1 (SQLite) with numbered
  migrations and a seed file, a Cron Trigger where reconciliation is needed. Free-plan limits (10 ms CPU per
  request, 50 subrequests, 100k requests a day): design for them, measure password-hash cost, document it.
- `compatibility_flags: ["global_fetch_strictly_public"]` so the Worker can call the gateway on workers.dev.
- Secrets only as Worker secrets; ship `wrangler.jsonc`, `migrations/`, `seed/`, `.dev.vars.example` (fake values)
  and exact deploy steps. **The builder does not deploy or create Cloudflare resources**; the lead does.
- References: `Victor-Wambua/kiosk-pay`, `Victor-Wambua/mpesa-gateway`.

## Shared pieces

- **Gateway client** behind one interface with a stub for tests (see `duka-storefront/src/gateway/`,
  `duka-admin/server/gateway/`, `kiosk-pay/worker/gateway/`); sandbox acknowledgement UI from
  `duka-storefront` (never persisted); idempotency key persisted before the call.
- **Playwright**: set `CHROME_PATH` (or the repo's variable) to
  `/Users/nrcf-tech-admin/Library/Caches/ms-playwright/chromium-1243/chrome-mac-arm64/Google Chrome for Testing.app/Contents/MacOS/Google Chrome for Testing`
  when the bundled browser build does not match. Block the live gateway hosts in tests.
- **Design tokens** in one CSS file (colour, type scale, spacing, radius, focus ring) with a designed dark palette;
  system font stacks only (for example `"Iowan Old Style","Palatino Linotype",Palatino,Georgia,serif` for display,
  `system-ui` for text, `ui-monospace` for figures).
- **Amounts** formatted with `Intl.NumberFormat('en-KE')`; money as integers; Nairobi time via `Intl` with
  `timeZone: 'Africa/Nairobi'`.
