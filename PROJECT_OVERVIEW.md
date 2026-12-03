# BillSplitterW
- **One-Line Summary:** Mobile-first web app (PWA) for splitting itemized dining/delivery receipts and multi-expense group trips using AI receipt OCR, multi-currency FX conversion, exact minor-unit math, and WhatsApp/PNG/link sharing.
- **Category & Platform:** Full-Stack Web App & Progressive Web App (PWA) — Mobile & Desktop Browsers (Next.js App Router + Node.js API Routes)
- **Current Status:** `package.json` `v0.1.0` (UI colophon `v1.0`; no Git tags) | `40/40` Vitest unit tests passing across 5 suites; ESLint clean (`0` errors) | Deployment target: Vercel + Supabase (zero-config local Guest Mode supported)

## 1. Tech Stack & Runtime

| Layer | Technology / Package | Exact Version | Purpose |
| --- | --- | --- | --- |
| Runtime | Node.js (`@types/node`) | `22.23.5` (`22.20.7`) | Server runtime (`export const runtime = "nodejs"` on API routes) |
| Framework | `next` | `16.4.6` | App Router, Turbopack bundler, Server Components, Route Handlers, `proxy.ts` |
| UI Library | `react` / `react-dom` | `19.3.0` | Interactive client UI and SSR public share pages |
| Language | `typescript` | `5.9.3` | Strict typing (`strict: true`, target `ES2017`, `@/*` path alias) |
| Styling | `tailwindcss` + `@tailwindcss/turbopack` | `4.3.3` | CSS-variable design tokens and utility styling via Turbopack CSS loader |
| Icons & Fonts | `lucide-react` / `next/font/google` | `1.82.0` | Line icons + `Newsreader`, `Inter`, and `JetBrains Mono` web fonts |
| AI / Receipt OCR | `@google/genai` (`gemini-3.5-flash-lite`) | `3.6.1` | Structured JSON receipt parsing with `ThinkingLevel.MINIMAL` |
| Auth & Database | `@supabase/ssr` / `@supabase/supabase-js` | `0.12.7` / `2.119.2` | Google OAuth (PKCE), Postgres persistence, RLS, and RPCs |
| Unit Testing | `vitest` | `5.1.2` | Node-environment unit tests (`src/**/*.test.ts`) |
| Linting | `eslint` / `eslint-config-next` | `9.39.5` / `16.4.6` | Flat config with `core-web-vitals` and `typescript` rulesets |

## 2. Architecture & Codebase Map

### Architectural Pattern
- **Core / UI / Serverless API Split:** Pure, framework-agnostic TypeScript engines (`split-engine`, `trip-engine`, `currency`, `fx`, `whatsapp-formatter`, `trip-formatter`) handle all money math and formatting in minor units, decoupled from the client orchestrator (`BillSplitterApp.tsx`, which dynamically lazy-loads secondary modals and `TripsView` via `next/dynamic`) and Node.js API Route Handlers (`src/app/api/**`).
- **Dual-Mode Persistence:** Works offline-capable in Guest Mode (`localStorage`) with zero env vars; optionally upgrades to Login Mode via Supabase Postgres + Google OAuth, using Next.js 16 `src/proxy.ts` for zero-overhead session refresh and `force-dynamic` Server Components for public read-only `/bill/[slug]` and `/trip/[slug]` pages.

### Directory Tree
```text
BillSplitterW/
├── next.config.ts                     # Turbopack @tailwindcss/turbopack CSS loader config
├── vitest.config.mts                  # Vitest Node test runner config (@ alias)
├── eslint.config.mjs                  # ESLint 9 flat config (Next core-web-vitals + TS)
├── tsconfig.json                      # Strict TypeScript config (ES2017, bundler resolution)
├── public/
│   ├── manifest.json                  # PWA manifest (standalone, #F7F5F0 theme, icons)
│   ├── sw.js                          # Network-first app shell SW (billsplitterw-shell-v2)
│   └── icons/                         # SVG + 192px/512px maskable PNG app icons
├── supabase/migrations/               # 5 ordered Postgres schema, RLS & RPC migrations
│   ├── 20261127000000_init_bill_splitter.sql         # profiles, saved_friends, bills, RLS, get_shared_bill
│   ├── 20261127010000_scan_quota_and_settlements.sql # scan_usage, quota RPCs, bill settlement cols
│   ├── 20261127020000_ocr_cache.sql                  # ocr_cache (24h TTL) + SECURITY DEFINER RPCs
│   ├── 20261127030000_trips.sql                      # trips table, owner RLS, get_shared_trip RPC
│   └── 20261127040000_delivery_fee.sql               # delivery_fee column + updated get_shared_bill
└── src/
    ├── proxy.ts                       # Next.js 16 proxy: refreshes Supabase cookies only when sb-* present
    ├── app/
    │   ├── layout.tsx                 # Fonts, PWA metadata, pre-paint theme bootstrap script
    │   ├── globals.css                # Editorial E-Ink light/dark CSS tokens & print-ledger utilities
    │   ├── page.tsx                   # Entry page mounting BillSplitterApp
    │   ├── bill/[slug]/page.tsx       # Dynamic SSR public read-only bill view (get_shared_bill RPC)
    │   ├── trip/[slug]/page.tsx       # Dynamic SSR public read-only trip view (get_shared_trip RPC)
    │   ├── auth/callback/route.ts     # Google OAuth PKCE code exchange with open-redirect guard
    │   └── api/
    │       ├── scan-receipt/route.ts  # Auth-gated OCR endpoint, SHA-256 cache, quota, live FX
    │       ├── scan-quota/route.ts    # Authenticated daily scan quota status endpoint
    │       └── fx-rates/route.ts      # Cached live mid-market FX rates endpoint
    ├── components/
    │   ├── BillSplitterApp.tsx        # Top-level client state (Single Bill + Trips, auth, cloud sync)
    │   ├── SharedBillView.tsx         # Read-only public bill breakdown + 1-tap copy account info
    │   ├── SharedTripView.tsx         # Read-only public trip ledger + minimal settlement transfers
    │   ├── PwaRegistrar.tsx           # Registers /sw.js on non-localhost origins
    │   ├── layout/                    # AppHeader, StepIndicator, BottomSheet, ColophonFooter
    │   ├── steps/                     # StartStep, ReviewStep, AssignStep, SummaryStep
    │   ├── trips/                     # TripsView, TripDetailView, TripExpenseSheet, TripMembersSheet
    │   └── ui/                        # AmountInput, AccountSheet, CurrencySheet, StatusBanner
    └── lib/
        ├── config.ts                  # Model name, 10/day quota, 2 MB limit, canvas/cache constants
        ├── theme.ts                   # Editorial E-Ink JS token mirror for Canvas PNG exports
        ├── types.ts                   # Core domain types (BillState, Trip, OCR, FX, Settlement)
        ├── currency.ts (+ .test.ts)   # 7 currencies, minor-unit conversion, formatting, round-up helpers
        ├── fx.ts (+ .test.ts)         # Currency inference heuristics, receipt FX conversion, fallback rates
        ├── split-engine.ts (+ .test.ts)# Largest-remainder split math, equal delivery fee, math check
        ├── trip-engine.ts (+ .test.ts)# Multi-expense balance aggregation & greedy min-transfer solver
        ├── whatsapp-formatter.ts (+ .test.ts) # WhatsApp bill summary & individual debtor nudge text
        ├── trip-formatter.ts          # WhatsApp trip summary, debtor nudges & 2x PNG Trip Card
        ├── split-card-image.ts        # 2x Retina HTML Canvas PNG receipt split card renderer
        ├── image-preprocess.ts        # Client EXIF fix, thermal grayscale contrast, Canvas JPEG resize
        ├── storage.ts                 # Versioned localStorage persistence (session, trips, payment, theme)
        ├── sample-receipt.ts / sample-trip.ts # Built-in demo data for instant Guest Mode testing
        ├── server/                    # gemini-ocr, receipt-cache (L1/L2), scan-quota, rate-limit, fx-rates
        └── supabase/                  # config, browser/server clients, bills CRUD, trips CRUD
```

### External Dependencies, Binaries & APIs
- **Native Binaries:** None. Image preprocessing and 2× PNG card generation run entirely via browser HTML Canvas APIs.
- **Google Gemini API (`@google/genai` → `gemini-3.5-flash-lite`):** Server-only via `GEMINI_API_KEY` (Google AI Studio free tier or pay-per-use). Optional — if unset, the app degrades cleanly to Manual Split and Sample Receipt.
- **Supabase (Postgres + Google OAuth):** Configured via `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` ($0 free-tier compatible). Optional — if unset, the app runs locally in zero-config Guest Mode.
- **Live FX Rate Providers:** Free, no-API-key REST feeds fetched server-side (`https://open.er-api.com/v6/latest/{base}` primary; `https://api.frankfurter.app/latest?from={base}` secondary; 3.5s timeout; 6h in-memory + CDN cache) with a built-in static fallback rate table (`15m` cache on failure).

## 3. Core Features Implemented

### Single Bill 4-Step Workflow (`/`)
- **Step 1 — Start:** AI Receipt Scan (authenticated, shows live remaining daily quota), Manual Split, Indonesian Sample Receipt loader, and automatic resume of unsaved `localStorage` sessions.
- **Step 2 — Review & Fix:** Inline item name/qty/price editing, Undo toast on item delete, 1-tap `Split Qty` (expands `N×` item into `N` individual lines), quick preset chips (`+5%`/`+7%` Service, `+10% PB1`/`+11% PPN` Tax), dedicated **Delivery Fee (Ongkir / App / Packaging)** input, Discount deduction, and automatic `checkReceiptMath` reconciliation warning banner.
- **Step 3 — People & Assign:** Colored participant chips, saved frequent friends (cloud-synced when signed in), `Paid by` payer selector, `Split all equally` and `Assign remaining to` shortcuts, tap-to-assign per item, and custom unequal share weights (e.g., `2:1` portions up to `20×`).
- **Step 4 — Breakdown & Export:** Exact minor-unit arithmetic with largest-remainder rounding (proportional tax, service charge, and discount; equal-among-orderers delivery fee), Paid/Unpaid settlement checklist, per-person Copy / WhatsApp Nudge, Friendly Round-Up preset pills, 2× Retina PNG receipt card export (Web Share API or file download), collapsible auto-filled Payment Info, full WhatsApp text export, Undo on New Split, Reuse past group from History, and 1-tap **Add to Trip**.

### Group Trips Mode (`Single Bill` | `Trips` Tab)
- Combines multiple quick expenses (equal or weighted splits) and itemized/AI-scanned receipts under a shared crew and base currency.
- Computes net balances across all expenses and minimizes settlement payments via greedy creditor/debtor matching (`src/lib/trip-engine.ts`).
- Supports per-member receiving Payment Info, Paid/Unpaid transfer tracking, WhatsApp summary & debtor nudges, 2× PNG Trip Card export, cloud sync, and public `/trip/[slug]` share links.

### AI Receipt OCR & Multi-Currency FX
- **7 Supported Currencies:** `IDR` (`Rp`, 0 decimals, default), `USD` (`$`, 2 dec), `SGD` (`S$`, 2 dec), `MYR` (`RM`, 2 dec), `EUR` (`€`, 2 dec), `JPY` (`¥`, 0 dec), and `TWD` (`NT$`, 0 dec), with draft-aware `AmountInput` decimal parsing.
- **Auto-Detection & Conversion:** Gemini structured schema extraction (`RECEIPT_RESPONSE_SCHEMA`) plus `inferReceiptCurrency` heuristics detect the receipt's native currency (e.g., IDR/TWD/SGD/JPY) and dynamically convert to the user's selected `targetCurrency` via live FX, with 1-tap revert-to-original and "Keep numbers" undo on currency switch.

### HTTP Endpoints & Interactive Controls
- `POST /api/scan-receipt` — Auth-gated multipart receipt upload (`file`, optional `targetCurrency`); returns structured receipt JSON plus `X-Receipt-Cache` (`HIT-MEM` | `HIT-DB` | `MISS`), `X-RateLimit-Remaining`, `X-RateLimit-Limit`, and `Retry-After` on `429`.
- `GET /api/scan-quota` — Returns `{ signedIn, used, remaining, limit, resetAt }` for the authenticated user (`force-dynamic`).
- `GET /api/fx-rates?base=<CODE>` — Returns normalized 7-currency FX rate table (`Cache-Control: public, s-maxage=3600, stale-while-revalidate=21600`).
- `GET /auth/callback` — Exchanges Supabase Google OAuth PKCE `code` for a session cookie.
- `/bill/[slug]` & `/trip/[slug]` — Server-rendered read-only public views with 1-tap account-number copy.
- **Controls & Offline:** `Escape` closes active `BottomSheet` modals with body scroll lock; PWA service worker (`/sw.js`) caches the app shell for offline Manual/Trip usage.

## 4. UI / Design & Security Notes

### Editorial E-Ink Design System
- Centralized tokens in `src/app/globals.css` and `src/lib/theme.ts` (shared with Canvas PNG renderers):
  - **Light Default (Unbleached Paper):** `#F7F5F0` background, `#FFFFFF` cards, `#EFECE4` secondary fill, `#1A1A18` rich ink, `#6B6963` graphite, `#D8D4CA` `1px` hairlines, `#C83E2B` Stamp Vermilion accent, `#234E3D` Fountain Pen Green settled/success accent.
  - **Inverted E-Ink Night:** Toggleable dark mode (`#161513` background, `#F2EFE9` ink), persisted under `billsplitterw:theme:v2` and applied pre-paint via inline script in `src/app/layout.tsx` to avoid theme flash.
- **Typography & Surfaces:** `Newsreader` headings, `Inter` UI copy, `JetBrains Mono` with `tabular-nums` for right-aligned monetary values and uppercase micro-labels (`10px–11px`, wide tracking). Zero gradients, backdrop blur, or soft drop shadows; crisp `2px–4px` corners; `2px 2px 0px` hard letterpress offset on active cards; full-width `ColophonFooter` (`BILLSPLITTERW · V1.0` / `CRAFTED BY CHRYOW`).

### Security, Privacy & Reliability Guardrails
- **Auth-Gated OCR & Strict Daily Quotas:** `POST /api/scan-receipt` enforces an authenticated Supabase user (`401 AUTH_REQUIRED` for anonymous callers) and atomically decrements a DB-backed `10 scans/day` UTC quota via `consume_scan_quota` RPC (automatic in-memory fallback if DB RPC is absent). `GEMINI_API_KEY` is never exposed to the client.
- **Client & Server Upload Validation:** Client preprocessing (`src/lib/image-preprocess.ts`) fixes EXIF orientation via `createImageBitmap`, applies `1.18×` thermal grayscale contrast, resizes to `≤ 1280px` width, compresses to JPEG (`0.75`, stepping down to `0.55` if `> 2 MB`), and immediately frees memory (`canvas.width = canvas.height = 0`, `bitmap.close()`, `URL.revokeObjectURL()` in `finally`). Server re-checks `2 MB` size, MIME allowlist (`image/jpeg`, `image/png`, `image/webp`), and binary magic bytes (`FF D8 FF`, `89 50 4E 47`, `RIFF....WEBP`).
- **Zero Raw Image Persistence:** Uploaded receipt photos exist only in memory during OCR and are never written to disk or object storage; only sanitized parsed JSON is cached for 24h keyed by image SHA-256 hash (L1 200-entry LRU memory + L2 Supabase `ocr_cache`).
- **Database Isolation & Open-Redirect Protection:** Row-Level Security restricts `profiles`, `saved_friends`, `bills`, `trips`, and `scan_usage` to `auth.uid()`; `ocr_cache` has RLS enabled with no direct client table policies; public share pages read strictly through `SECURITY DEFINER` RPCs (`get_shared_bill`, `get_shared_trip`) keyed by 10-character `crypto.getRandomValues` slugs (preventing enumeration). `GET /auth/callback` permits only relative internal `next` redirects (`startsWith("/") && !startsWith("//")`).
- **Resilience & Cache Hygiene:** `src/proxy.ts` skips Supabase network calls for guests lacking `sb-*` cookies; `src/lib/supabase/bills.ts` uses 3-tier column/payload fallbacks across schema migration versions; `public/sw.js` never intercepts `/api/`, `/auth/`, `/bill/`, or `/trip/`, and `PwaRegistrar` skips registration on `localhost`.

## 5. Build, Testing & Deployment

### Local Build & Verification Commands
```bash
npm install          # Install dependencies
npm run dev          # Local Next.js dev server (Turbopack)
npm test             # Run Vitest suite once (vitest run)
npm run test:watch   # Watch mode tests
npm run lint         # Run ESLint 9 checks
npm run build        # Production Next.js build
npm start            # Serve production build
```

### Automated Test Suite (Verified Passing)
- Runner: `vitest` `5.1.2` (`vitest.config.mts`, `environment: "node"`)
- Result: **5 test files, 40 / 40 tests passing**:
  - `src/lib/split-engine.test.ts` — **21 tests** (proportional tax/service/discount, equal-among-orderers delivery fee, custom weights, largest-remainder cent distribution, math reconciliation)
  - `src/lib/fx.test.ts` — **7 tests** (receipt currency inference, live/fallback FX conversion, rounding, original metadata preservation)
  - `src/lib/trip-engine.test.ts` — **5 tests** (multi-expense net balances, custom weights, greedy min-transfer settlement verification)
  - `src/lib/currency.test.ts` — **4 tests** (0/2-decimal formatting, IDR/USD/TWD parsing, round-up increments)
  - `src/lib/whatsapp-formatter.test.ts` — **3 tests** (WhatsApp bill summaries, delivery fee line, debtor nudges, payment info formatting)

### CI/CD & Deployment
- **CI Workflows:** No `.github/workflows/` files or `vercel.json` are present in the repository.
- **Hosting Target:** Vercel (auto-detected Next.js App Router build via GitHub integration). Configure server-only `GEMINI_API_KEY` plus public `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in project environment settings.
- **Database Migrations:** 5 idempotent SQL migrations under `supabase/migrations/` applied sequentially via Supabase's GitHub integration or SQL Editor, alongside Google OAuth provider and redirect URI (`/auth/callback`) setup in Supabase Auth.
