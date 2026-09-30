# Boat-booker

A self-contained Next.js demo of a boat-tour booking marketplace: guest site, operator dashboard and a REST backend, running on generated sample data.

## What it is

Think of a marketplace for boat trips. Guests search, get a quote and book; boat operators run a dashboard with a calendar, messages, offers and payouts. Everything runs from a local file of generated sample data. Payments are simulated, no payment or messaging SDKs are installed (the only dependencies are `next`, `react` and `react-dom`), and it is not connected to any other repo here.

## How it works

- Next.js 16 / React 19 / Tailwind app under `src/`. About 42 REST endpoints in `src/app/api/**/route.ts` (auth, bookings, quote, search, inbox, offers, owner, payments, reviews, wishlist and more).
- Pages: `src/app/(marketing)` (home, search, listings, destinations, deals, help, blog), `src/app/account` (guest), `src/app/owner` (operator), `src/app/book` (checkout flow).
- Business rules in `src/lib/services/` (`pricing.ts`, `availability.ts`, `bookings.ts`, `cancellation.ts`, `changes.ts`, `offers.ts`, `moderation.ts`, `payments.ts`, `search.ts` and others).
- Data: `src/lib/storage/` picks a driver from `STORAGE_DRIVER` (JSON file snapshot or in-memory), seeded by the deterministic generator in `src/lib/seed/`.
- Auth is built in (`src/lib/auth/`): password hashing and a signed session cookie.
- Look and content are driven by `src/config/` (`brand.ts`, `taxonomy.ts`, `locale.ts`, `campaigns.ts`) and `src/i18n/catalog.ts`.
- Mobile: PWA files in `public/` and a Capacitor config (`capacitor.config.json`, `docs/MOBILE.md`). More detail in `docs/ARCHITECTURE.md` and `docs/API.md`.

## Run it

```bash
npm install
npm run dev          # http://localhost:3000
npm run verify       # typecheck + i18n key check + production build
npm run smoke        # API assertions (run against `npm start`)
```

No environment variables are needed in development. Names used (see `.env.example`): `SESSION_SECRET` (required in production), `AUTH_EXPOSE_MAGIC_LINK`, `STORAGE_DRIVER`, `STORAGE_FILE`, `SEED_VALUE`, and white-label `NEXT_PUBLIC_BRAND_*` / `NEXT_PUBLIC_SUPPORT_*`. Seeded demo accounts are listed in the app's sign-in screen. The install, build and smoke steps were not run while writing this README.

## Status

Stalled: a large, self-contained demo rebuild on fake data, not connected to the live Gulf Coast Radar platform. Its only branch is `claude/boat-booker-rebuild-77ntup` (there is no `main`).

## Where it fits

```mermaid
flowchart LR
  G[Guest browser] --> APP[Boat-booker Next.js app]
  O[Operator browser] --> APP
  APP --> SVC[src/lib/services]
  SVC --> STORE[(JSON file or memory store, seeded)]
  APP -.->|no external calls| X[nothing else]
```

## Related repos

- cybercheck-api-database: overlaps conceptually through its `routes/charter.js`, `routes/boat-rental.js` and `routes/fareharbor.js`, but shares no code or URLs.
- Pms-abn-b: a sibling "rebuild a well-known marketplace" project in the same style, for a different product.
