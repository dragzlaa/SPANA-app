# SPANA COMPLETE TECHNICAL HANDOVER, PRODUCT AUDIT & LAUNCH READINESS REPORT

| | |
|---|---|
| **Prepared** | 26 November 2026, by Claude Code (an AI coding assistant), from direct inspection of the codebase |
| **Project root** | `C:\Users\saiid\OneDrive\Desktop\SPANA` |
| **Purpose** | Give an independent reviewer (ChatGPT) a complete, factual picture of SPANA without codebase access, so it can find weaknesses and recommend priorities |
| **Changes made during this audit** | **None.** Read-only inspection, local test runs, and read-only HTTP checks against the live Supabase project (no writes) |
| **Companion document** | `docs/SPANA_MASTER_HANDBOOK.md`: the business, decision and roadmap memory |

### How this report was produced (evidence base)
1. **Code read:**
   - all 63 mobile route files and 22 components
   - all 13 admin pages
   - all 14 SQL migrations
   - all 7 Edge Functions
   - the database test suite
2. **Final schema introspected:** all 14 migrations were loaded into an in-memory Postgres (PGlite), and the real catalogue was queried: tables, RLS, policies, functions and their privileges, triggers, foreign keys, indexes and buckets. This avoids guessing which of the many re-definitions is current.
3. **Checks run today:**
   - database test suite
   - TypeScript (mobile and admin)
   - ESLint (mobile)
   - admin production build
   - Android JS bundle through Metro
4. **Live checks (read-only):** the live Supabase project was probed with the public (publishable) key: REST table existence and Edge Function endpoints. No secrets are reproduced in this report.

### Status vocabulary
**COMPLETE**, **PARTIALLY COMPLETE**, **UI ONLY**, **NOT IMPLEMENTED**, **BROKEN**, **NEEDS TESTING**.
- "COMPLETE" means the code path exists end to end **and** is covered by passing automated tests or builds.
- **No feature has been verified on a physical device after 25 Nov 2026, and no feature has ever been run against real payment gateways.** Almost everything is therefore also NEEDS TESTING in practice.
- **UNKNOWN / NEEDS VERIFICATION** is used where something could not be checked.

---

## 1. Executive summary

**What SPANA is.** A two-sided vehicle-services marketplace for Kenya, launching in Nairobi. Vehicle owners request help (repairs, towing, roadside assistance, fuel delivery, detailing, inspection, car hire, insurance quotes and more). Nearby verified providers send quotations, and the customer compares and chooses. The same app has a used-car marketplace (SPANA Cars) and a spare-parts marketplace with ordering, and an admin web dashboard runs operations and finance.

**Business model:**
- **Service jobs:** a commission on each one. The default is 10% and configurable, frozen per booking.
- **Marketplace sales:** a commission on completed spare-parts orders (5%) and confirmed vehicle sales (2%). Both rates are **placeholders the owner hasn't confirmed**.
- **Listing is free,** enforced in the database. There are no subscriptions.

**Stage:** pre-launch and pre-revenue. The software is far along in code, but:
- **Live database is behind the code.** The live Supabase project has migrations **0001–0012 applied; 0013 and 0014 are not**. The current app code calls functions and tables from 0013 and 0014, so several seller and provider features **fail against the live project right now** (section 19).
- **No Edge Functions are deployed** (all 7 return 404). The AI assistant, M-Pesa, card payments and push notifications therefore **can't work live**.
- **Payments never run for real:** no payment gateway (Daraja or Paystack) has been connected or tested; no sandbox keys exist yet.
- **No store presence:** no EAS project, no `eas.json`, no production builds, no Apple or Google developer accounts, no registered company.
- **No device testing of recent work:** the owner tests on one Android phone through Expo Go. Nothing built from 25 Nov onward has been seen on a device, and iOS has never been tested.
- **Two critical security holes are live:** the enquiry-tampering hole (any seller can read any user's phone and email) and the listing hard-delete hole. Both are fixed in code (0014) but **not on the live database**.

**What is strong:**
- **Server-side security model:**
  - Row-level security on all 56 tables.
  - Every lifecycle and money change goes through checked `SECURITY DEFINER` functions.
  - Admin roles are enforced in the database, and every admin action is logged.
- **Tests:** a 400-check database test suite that plays real user journeys and replays attacks at the database level.
- **Payment design:** server-verified, idempotent, with reconciliation queues, a job ledger, refunds and payouts.
- **Commission protection:** fair rules with disputes.
- **Documents:** verification with expiry and compliance gating.

**Biggest gaps to launch:**
1. Apply 0013 and 0014 (staging first).
2. Deploy and configure the Edge Functions.
3. Run the M-Pesa sandbox, then production (needs a registered company and Paybill).
4. Push and EAS builds.
5. SMS OTP (phone numbers are currently unverified).
6. In-app account deletion (required by both stores).
7. Privacy policy and terms of service.
8. Device QA on Android and iOS.
9. Admin MFA.
10. Company registration, and the business and operations plan. Most business information has not been provided to the codebase.

---

## 2. Architecture

### 2.1 Folder structure (excluding node_modules and build output)
```
SPANA/
├── README.md                     Setup, "How it works", detailed "What's built"
├── SPANA_COMPLETE_HANDOVER.md    This report
├── SPANA_MASTER_HANDBOOK.pdf     PDF of the handbook (25 Nov snapshot)
├── docs/SPANA_MASTER_HANDBOOK.md Project memory: business, decisions, status, roadmap
├── LOGO/, design/                Brand assets (masters + backups)
├── apps/
│   ├── mobile/                   Expo app (Android + iOS), one app for all user types
│   │   ├── app.json, app.config.js, eslint.config.js, tsconfig.json, AGENTS.md
│   │   ├── assets/               Icons, splash, logos
│   │   └── src/
│   │       ├── app/              Expo Router routes (63 files), see §4–5
│   │       ├── components/       22 shared components (ui.tsx = design system, 710 lines)
│   │       └── lib/              Data access, auth, theme, roles, payments, maps, push, media …
│   └── admin/                    Vite + React admin dashboard
│       └── src/ (App.tsx, lib.ts, ui.tsx, DocumentReview.tsx, pages/13 files)
└── supabase/
    ├── config.toml               Edge Function JWT settings
    ├── migrations/               14 SQL migrations (0001 … 0014)
    ├── functions/                7 Edge Functions + _shared (daraja.ts, util.ts, reconcile.ts)
    ├── tests/workflow.test.mjs   Database test suite (PGlite), 400 checks
    ├── checks/pre_launch_checks.sql  Read-only production checks (pre/post migration, reconciliation)
    └── update-2026-11-22.sql     Bundle of 0006–0011 used to update the live DB on 22 Nov
```

### 2.2 Technologies
**Mobile** (versions from `package.json`):
- `expo ~58.0.26`, `react-native 0.88.1`, `react 19.3.0`, `expo-router ~58.0.32` (file-based routes)
- `@supabase/supabase-js ^2.119`, `react-native-maps 1.29.11`
- expo-location, expo-notifications, expo-image, expo-image-picker, expo-image-manipulator, expo-document-picker, expo-sqlite (used for the `localStorage` polyfill), expo-web-browser, expo-device, expo-linking, expo-constants, expo-splash-screen, expo-status-bar
- react-native-safe-area-context, react-native-screens, react-native-web

**Backend:**
- Supabase: Postgres, Auth, Storage, Realtime, Edge Functions (Deno), pg_cron (scheduled jobs; requested by 0013), pg_net (suggested for the reconcile schedule)
- Server-side logic is mostly Postgres functions (PL/pgSQL)

| Layer | Technology |
|---|---|
| Admin | `vite ^8.3.8`, `react ^19.3`, `typescript ^7.0.2`, `@supabase/supabase-js`; no UI framework (hand-written CSS in `styles.css`) |
| AI | Anthropic Claude via the `assistant` Edge Function; model constant `claude-haiku-5-5`; `max_tokens` 16000; daily per-user quota (`assistant_daily_limit` = 30) |
| Payments | Safaricom Daraja (M-Pesa STK Push and status query), Paystack (cards). Both are code only; neither is connected. |
| Maps | Google Maps (Android) and Apple Maps (iOS) via react-native-maps; device geocoding via expo-location |
| Push | Expo push service via the `send-push` Edge Function, triggered by a Database Webhook on `notifications` insert (webhook not set up) |

### 2.3 State management, navigation and data flow
- **State:**
  - No global state library.
  - `AuthProvider` (`lib/auth.tsx`) holds session, profile, provider and seller.
  - `ThemeProvider` (`lib/theme.tsx`) holds the palette, scheme and text size.
  - Screens fetch with a small `useQuery` hook (`lib/hooks.ts`: loading, error, refresh and reload) and subscribe to Supabase Realtime with `useRealtime(table, filter, reload)`.
- **Persistence:** the session is stored in an expo-sqlite-backed `localStorage` polyfill (not SecureStore). Pending sign-up documents are also kept in `localStorage` until first sign-in.
- **Navigation (Expo Router):**
  - Root `_layout.tsx`: `Stack.Protected` with signed-out screens (`welcome`, `sign-in`, `sign-up`) or signed-in `(app)`.
  - `(app)/_layout.tsx`: Stack.
  - `(app)/(tabs)/_layout.tsx`: bottom tabs **chosen per role** by `lib/roles.ts` `experienceOf()`. Tabs not used by a role are hidden with `href: null`:

    | Experience | Tabs |
    |---|---|
    | Customer | Home, Services, Bookings, Cars, Account |
    | Garage | Home, Requests, Jobs, Earnings, Account |
    | Freelancer | Home, Requests, Active jobs, Earnings, Account |
    | Parts seller | Home, Inventory, Orders, Messages, Account |
    | Car seller | Dashboard, Listings, Enquiries, Appointments, Account |

  - **NEEDS VERIFICATION on device:** exact tab labels per role. The configuration is in the tabs layout.
- **How components communicate:**
  - **App → Supabase REST:** the app uses PostgREST through supabase-js with the **publishable key + user JWT**. RLS decides row visibility. Writes to lifecycle and money tables go only through RPC (`SECURITY DEFINER` functions that check `auth.uid()` and roles).
  - **App → Edge Functions:** for third-party calls (M-Pesa, Paystack, assistant), with the user's JWT.
  - **Third parties → Edge Functions:** Safaricom and Paystack call back into Edge Functions, which use the **service role** to call database functions that aren't callable by users.
  - **Database → push:** DB triggers insert `notifications`. A Database Webhook (to be configured) calls `send-push`.
  - **Scheduler:** pg_cron runs `run_scheduled_jobs()` hourly.

### 2.4 Environment and configuration
| Item | Where | Status |
|---|---|---|
| Supabase URL and publishable key (mobile) | `apps/mobile/.env` (`EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`), git-ignored; example in `.env.example` | Present locally |
| Same for admin | `apps/admin/.env.local` | Present locally |
| Edge Function secrets (names only; listed below the table) | Supabase Edge Function secrets | **None set** (no functions deployed) |
| Google Maps key for production builds | `GOOGLE_MAPS_API_KEY` read by `app.config.js` | Not set |
| EAS project | `eas.json` and `extra.eas.projectId` | **Do not exist** |
| App identity | `app.json`: name SPANA, slug `spana`, scheme `spana`, `ke.spana.app` (Android package and iOS bundle id), version 1.0.0, no versionCode or buildNumber | Set |
| Git | Root repo initialised, **zero commits, no remote**; leftover `apps/mobile/.git` (empty template objects, harmless, removal awaiting the owner's OK) | — |
| Secrets in code | None found in a full scan on 22 Nov; `.env*` is git-ignored | OK |

**Edge Function secret names:**
- `ANTHROPIC_API_KEY`
- `MPESA_ENV`, `MPESA_CONSUMER_KEY`, `MPESA_CONSUMER_SECRET`, `MPESA_SHORTCODE`, `MPESA_PASSKEY`, `MPESA_CALLBACK_TOKEN`, `MPESA_CALLBACK_URL`
- `RECONCILE_SECRET`, `MPESA_ALLOWED_IPS` (optional)
- `PAYSTACK_SECRET_KEY`
- `PUSH_WEBHOOK_SECRET`, `EXPO_ACCESS_TOKEN` (optional)

### 2.5 Development vs production
- **Development:**
  - Expo dev server (`npx expo start`, port 8081) with Expo Go on the owner's Android phone.
  - Admin with `npm run dev` (port 5174).
  - DB tests run locally in PGlite.
  - The live Supabase project serves as both dev and "production". **There is no separate staging project.**
- **Production:** nothing is set up — no EAS builds, no hosting for the admin dashboard (it's a static `dist/` build), no monitoring or alerting, no error tracking (e.g. Sentry), no CI.

---

## 3. Complete feature inventory (status table)

"Live" means against the live Supabase project (0001–0012 applied).

| Feature | Status | Evidence | Remaining work |
|---|---|---|---|
| Phone + password sign-up and login; email optional | COMPLETE / NEEDS TESTING | `sign-up.tsx`, `sign-in.tsx`, migration 0011; stand-in auth email `<digits>@phone.spana.ke` | Phone numbers are **not verified** (no SMS) |
| Phone OTP verification | NOT IMPLEMENTED (live) | `verify-phone.tsx` calls Supabase phone-change OTP; there's no SMS provider | Connect Twilio or Africa's Talking |
| Email login code / password reset | PARTIALLY COMPLETE | Older email accounts only; phone-account reset is a manual SQL in the README | SMS-based reset |
| Role-based app (5 experiences) | COMPLETE / NEEDS TESTING | `lib/roles.ts`, `(tabs)/_layout.tsx` | Device QA |
| Customer home (map, nearby providers, active bookings) | COMPLETE / NEEDS TESTING | `components/home/CustomerHome.tsx`, `nearby_providers()` | Production Maps key |
| Service categories → dedicated category screens | COMPLETE (code 26 Nov) / NEEDS TESTING | `lib/serviceCatalog.ts`, `app/(app)/category/[key].tsx` | Device QA |
| Search services | COMPLETE | `search.tsx`, `findItems()` | — |
| Service request (4 steps, photos, GPS/typed address) | COMPLETE / NEEDS TESTING | `request/new.tsx`, `service_requests`, trigger `on_service_request_created` → `match_providers` | Device QA |
| Provider matching (distance, radius, hours, makes, vehicle type, emergency) | COMPLETE | `match_providers()` (0010 version), tests | Tuning with real data |
| Quotations: submit, compare, accept, reject, withdraw, expire | COMPLETE | `submit_quotation`, `accept_quotation`, `request/[id].tsx` | — |
| Booking lifecycle with timeline and job events | COMPLETE | `update_booking_status`, `booking/[id].tsx` | — |
| Emergency requests and auto-dispatch | COMPLETE (auto-dispatch **off** by setting) | `emergency.tsx`, `accept_emergency_job` | Decide whether to enable it |
| Live provider tracking (foreground only) | PARTIALLY COMPLETE | `share_provider_location`, `LiveTracking.tsx` | Background tracking needs a dev build and a task manager |
| Cash payment for jobs | COMPLETE (code) / NEEDS TESTING | `record_cash_payment`, ledger 0014 | 0014 live |
| M-Pesa STK for jobs | PARTIALLY COMPLETE (not live) | `mpesa-stk-push`, `mpesa-callback`, `create_online_payment` | Deploy functions, keys, sandbox test, `mpesa_enabled` |
| Card (Paystack) for jobs | PARTIALLY COMPLETE (not live) | `paystack-init`, `paystack-webhook` | Keys, webhook, test |
| M-Pesa for parts orders | PARTIALLY COMPLETE; **BROKEN live** (needs 0013) | `create_order_payment`, `orders/[id].tsx` `OrderPayment` | 0013+0014, functions, sandbox |
| Payment reconciliation queue | COMPLETE (code), not live | 0014 `payment_events`, `mpesa-reconcile`, admin `MoneyQueues.tsx` | Deploy and schedule |
| Job payout and commission ledger | COMPLETE (code), not live | 0014 `job_settlements(+events)`, admin Finance → Job payouts | 0014 live; provider-facing screen missing |
| Refunds (audited) and payouts | PARTIALLY COMPLETE | Admin functions record manual refunds and payouts | Daraja B2C automation not built |
| Reviews and ratings | COMPLETE | `submit_review`, `refresh_provider_rating` trigger | — |
| Cancellations and disputes (support tickets) | COMPLETE | `cancel_booking`, `open_dispute`, admin Support page | Dispute SLA and process |
| Support tickets and complaints | COMPLETE | `support.tsx`, admin Support | — |
| In-app notifications (realtime) | COMPLETE | `notifications` table, `HomeHeader` bell | — |
| Push notifications | NOT IMPLEMENTED (live) | Code: `lib/push.ts`, `send-push`; no EAS projectId, function not deployed, webhook not created | EAS init, dev build, webhook |
| SPANA Assistant (AI) | **BROKEN live** (function not deployed) | `assistant.tsx`, `functions/assistant` | Deploy and set `ANTHROPIC_API_KEY` |
| Provider onboarding (business or freelancer, services, area, makes, hours, years) | COMPLETE / NEEDS TESTING | `provider/onboarding.tsx`, `provider/hours.tsx` | — |
| Provider documents and verification (expiry, per-document review) | COMPLETE (code) | `DocumentCenter.tsx`, `provider_documents`, admin `DocumentReview.tsx` | Device test of uploads |
| Compliance gating (expired/rejected docs → offline/hidden) | COMPLETE (code), not live (0013) | `guard_provider_online`, `seller_is_live`, `run_scheduled_jobs` | 0013 live, pg_cron |
| Garage job tools (stage, labour/parts log, extra-work approval, photos) | COMPLETE (code; 0012 live) / NEEDS TESTING | `JobTools.tsx`, `job_items`, `job_photos` | Staff query depends on 0013 (see bugs) |
| Garage staff and job assignment | COMPLETE (code), not live (0013) | `provider/staff.tsx`, `provider_staff`, `assign_job_staff` | Staff logins not built |
| Provider earnings view | PARTIALLY COMPLETE | `EarningsView.tsx` sums bookings client-side; doesn't read the 0014 ledger | Use `job_settlements` |
| Business logo, cover and photos | COMPLETE (code), not live (0013) | `business/media.tsx`, `business_photos`, `business-media` bucket | Device test |
| SPANA Cars marketplace (search, filters, categories, detail, video, favourites) | COMPLETE / NEEDS TESTING | `(tabs)/cars.tsx`, `listing/[kind]/[id].tsx`, `lib/marketplace.ts` | Seller phone depends on 0014 |
| Spare-parts marketplace (search, compatibility) | COMPLETE | `parts.tsx` | — |
| Seller registration, listing editor, review queue | COMPLETE (code) / **PARTIALLY BROKEN live** | `sell/register.tsx`, `sell/listing.tsx`, `submit_listing` (0013 version requires terms) | 0013+0014 live |
| Parts orders (stock reservation, fulfilment, cash recorded by seller) | COMPLETE (code); **BROKEN live** for placing orders | `orders/new.tsx` calls `place_part_order(..., p_payment)` (0013 signature) | 0013 live |
| Part requests and offers | PARTIALLY COMPLETE live | `part-requests/*`; requester name uses 0013 function | 0013 live |
| Vehicle sales (seller- or buyer-reported, two-sided confirm, closure review) | COMPLETE (code), partly not live | `sell/sold.tsx`, `messages/[id].tsx`, 0012+0013 functions | 0013+0014 live |
| Viewings and test drives (request, confirm, reschedule, complete, reminders) | COMPLETE (0012 live); reminders need 0013 + pg_cron | `book-viewing.tsx`, `Appointments.tsx` | Scheduler |
| Messaging (buyer–seller per listing) | COMPLETE live except close/reopen (0014 function) | `messages/*`, `enquiry_messages` | 0014 live |
| Chat for service bookings | NOT IMPLEMENTED | Call buttons only | — |
| Seller terms acceptance | COMPLETE (code), not live (0013) | `sell/terms.tsx`, `accept_seller_terms` | Legal review of the terms text |
| Sale commission rules and transactions, disputes | COMPLETE (code); rules and transactions live (0012); disputes etc. need 0013 | `sale_commission_rules`, `marketplace_transactions`, `sell/analytics.tsx` | Confirm rates |
| Admin dashboard (13 pages, 4 roles) | COMPLETE (code) / NEEDS TESTING; new queues need 0013+0014 | `apps/admin` | Hosting, MFA |
| Scheduled jobs (reminders, expiry, stale orders, payouts) | COMPLETE (code), not live | `run_scheduled_jobs()`, pg_cron in 0013 | Apply 0013, confirm pg_cron |
| Account deletion | UI ONLY / workaround | `privacy.tsx` creates a support ticket "Account deletion request" | In-app deletion with anonymisation (store requirement) |
| Global keyboard handling | COMPLETE (code 25 Nov) / NEEDS TESTING | `components/ui.tsx` `Screen` + `Field` | Device QA |
| Light/dark mode, large text | COMPLETE | `lib/theme.tsx`, Account → Appearance | — |
| Kiswahili UI | NOT IMPLEMENTED | Only the assistant answers in Kiswahili or Sheng | — |
| Promotions / promo codes | NOT IMPLEMENTED (table `promotions` exists, unused by the app) | Migration 0001 | — |
| Referral programme | NOT IMPLEMENTED | — | — |
| Provider public profile page | NOT IMPLEMENTED | Provider cards open the map | — |
| Analytics and monitoring (crash, product) | NOT IMPLEMENTED | — | — |

---

## 4. Customer application audit

### 4.1 Screens (customer-facing)
"Data" = tables or RPCs read and written (via supabase-js). File paths are under `apps/mobile/src/app/`.

| Screen (file) | Purpose and features | Reads | Writes | Navigates to | Status |
|---|---|---|---|---|---|
| Welcome (`welcome.tsx`) | Brand intro for signed-out visitors | — | — | sign-up, sign-in | COMPLETE |
| Sign in (`sign-in.tsx`) | Phone (or email) + password; email-code fallback | Auth | Auth | sign-up | COMPLETE / NEEDS TESTING |
| Sign up (`sign-up.tsx`, 267 lines) | Five ways to join: vehicle owner, garage, freelancer, parts seller, car seller. Provider steps: business type, years, schedule, required documents (kept on the phone until first sign-in) | — | Auth `signUp` with metadata (role, provider_kind, seller_type…) → trigger `handle_new_user` creates the profile | sign-in | COMPLETE / NEEDS TESTING |
| Home (`(tabs)/index.tsx` → `CustomerHome`) | Greeting, location picker, search, emergency card, active bookings, pending requests, popular services, map of nearby providers, category cards, recommended providers, shop cards, assistant card | vehicles, bookings, service_requests, `nearby_providers`, categories | — | location, search, bookings, request, category, map, cars, parts, assistant | COMPLETE / NEEDS TESTING |
| Services (`(tabs)/services.tsx`) | Hero (map, assistant), search, emergency, **one card per category**, shop cards, how it works, "Are you a mechanic?" | categories | — | category/[key], map, assistant, search, cars, parts | COMPLETE (26 Nov) / NEEDS TESTING |
| Category (`category/[key].tsx`) | **Only** the chosen category: description, options with Request buttons, "Good to know", nearby providers offering it (filtered via `provider_services`), emergency card for urgent categories, back button | categories, `nearby_providers`, provider_services | — | request/new (preset), map | COMPLETE (26 Nov) / NEEDS TESTING |
| Search (`search.tsx`) | Free-text search across service names and keywords | categories | — | request/new, assistant | COMPLETE |
| Emergency (`emergency.tsx`) | Big options: towing, mechanic, jump-start, tyre, fuel | — | — | request/new (emergency) | COMPLETE |
| New request (`request/new.tsx`) | Steps What → Where → Problem → Review. Service shown alone when pre-chosen (Change link); vehicle picker or hire type; GPS or typed address; one-tap descriptions; up to 6 photos or videos | categories, vehicles, addresses | service_requests, service_request_media, storage `request-media` | vehicles/form, request/[id] | COMPLETE / NEEDS TESTING |
| Request detail (`request/[id].tsx`) | Live quote comparison (sort by price, rating, ETA), accept or decline, cancel request | request, quotations, providers | RPC accept_quotation / reject_quotation / cancel_service_request | booking/[id] | COMPLETE |
| Bookings tab (`(tabs)/bookings.tsx`) | Active, past and cancelled bookings | bookings | — | booking/[id], services | COMPLETE |
| Booking detail (`booking/[id].tsx`, 321 lines) | Timeline stepper, provider card, call, navigate, live tracking, confirm work, pay (cash notice / M-Pesa / card when enabled), review, cancel, dispute, job tools (customer view: approve extra work, see photos and items, assigned mechanic) | booking detail, job_events, reviews, settings, job_items, job_photos | RPC update_booking_status, cancel_booking, open_dispute, submit_review, respond_job_item; Edge mpesa-stk-push / paystack-init | — | COMPLETE for cash; online payments PARTIALLY COMPLETE (disabled, functions not deployed) |
| Map (`map.tsx`) | Full-screen provider map with filters, distance and ETA | `nearby_providers` | — | request/new | COMPLETE |
| SPANA Cars (`(tabs)/cars.tsx`) | Search, filters (price, year, body, condition, gearbox, fuel), categories (Japanese, German, EV…), sort | vehicle_listings, listing_images | — | listing detail, sell/listing, favourites, messages | COMPLETE |
| Parts (`parts.tsx`) | Search, "fits my vehicle", condition, delivery | part_listings | — | listing detail, request/new | COMPLETE |
| Listing detail (`listing/[kind]/[id].tsx`) | Gallery, specs, features, video, seller card (logo, photos, phone if allowed), favourite, message, order part, book viewing | listing, sellers (public columns), business_photos, `seller_contact` (0014) | favourites, RPC record_listing_view, start_enquiry | orders/new, book-viewing, messages | COMPLETE (code); live: seller phone hidden until 0014 |
| Favourites (`favourites.tsx`) | Saved cars and parts | favourites + listings | favourites | cars | COMPLETE |
| Order part (`orders/new.tsx`) | Quantity, collection or delivery, address, note, **payment choice** (M-Pesa now if enabled, or pay seller) | part_listings, sellers, addresses, settings | RPC `place_part_order(…, p_payment)` | orders/[id] | COMPLETE (code); **BROKEN live** (5-argument function is 0013) |
| My orders / order detail (`orders/index.tsx`, `orders/[id].tsx`) | Status stepper, M-Pesa pay with "check now", refund state, "I received my parts", report a problem, cancel, message or call the seller | part_orders, payments, `order_problem_status`, `seller_contact` | RPC update_part_order, confirm_order_received, report_order_problem, order_thread; Edge mpesa-stk-push | messages | PARTIALLY COMPLETE (needs 0013/0014 and functions) |
| Part requests (`part-requests/*`) | Ask shops for a part; see offers | part_requests, offers | part_requests | — | COMPLETE live; requester name needs 0013 |
| Book viewing (`book-viewing.tsx`) | Viewing or test drive with slot picker | enquiries, listing | RPC start_enquiry, request_appointment | messages | COMPLETE (0012 live) |
| Messages (`messages/index.tsx`, `messages/[id].tsx`) | Inbox; thread with sale confirmation, "I bought this vehicle", appointment banner, close or reopen | enquiries, messages, vehicle_sales, appointments | enquiry_messages; RPC respond_vehicle_sale, report_vehicle_purchase (0013), set_enquiry_status (0014) | appointments, book-viewing | PARTIALLY COMPLETE live |
| Appointments (`(tabs)/appointments.tsx` → `AppointmentsList`) | Upcoming and past; confirm, reschedule, cancel | listing_appointments, `buyer_contacts` (0014) | RPC respond_appointment | — | PARTIALLY COMPLETE live |
| Notifications (`notifications.tsx`) | List, mark read, open target | notifications | notifications.read_at | targets | COMPLETE |
| Vehicles (`vehicles/index.tsx`, `vehicles/form.tsx`) | Add, edit or remove vehicles | vehicles | vehicles | — | COMPLETE |
| Addresses (`addresses.tsx`), Location (`location.tsx`) | Saved places; choose browsing location | addresses | addresses | — | COMPLETE |
| Account (`account.tsx`) | Name, contact email, password | profiles | profiles, RPC set_contact_email, Auth updateUser | — | COMPLETE |
| Verify phone (`verify-phone.tsx`) | Phone OTP | Auth | Auth | — | NOT IMPLEMENTED live (no SMS provider) |
| Payment methods (`payment-methods.tsx`) | Explains cash, M-Pesa and card availability | settings | — | verify-phone | UI ONLY (informational) |
| Privacy & security (`privacy.tsx`) | Password, data explanation, **account deletion request** | — | support_tickets | account, verify-phone | UI ONLY for deletion (ticket) |
| Support (`support.tsx`) | Tickets: general, complaint, dispute | support_tickets | support_tickets | — | COMPLETE |
| Help (`help.tsx`) | How SPANA works | — | — | assistant, support | COMPLETE |
| Assistant (`assistant.tsx`) | AI chat with action buttons; English, Kiswahili, Sheng | Edge `assistant` | — | emergency, map, cars, parts… | **BROKEN live** (function not deployed) |
| Account tab (`(tabs)/profile.tsx`) | Role-based menu, appearance (theme, text size), sign out | profile | — | ~27 destinations | COMPLETE |

### 4.2 Customer journey (as implemented)
1. **Sign up:** phone + password. The phone isn't verified, and an email isn't needed.
2. **Home → choose a service:** through the category screen, search, emergency or a popular tile.
3. **Request:** choose a vehicle and location, describe the problem, add photos, submit.
4. **Matching:** the database matches up to 15 nearby approved, available, in-hours providers who offer the category, work on the vehicle type and make, and are within their radius. They're notified.
5. **Quotes:** providers quote. The customer compares (price, rating, ETA, experience, makes) and accepts one. The others are auto-rejected, and the commission rate is frozen on the booking.
6. **The job:** the provider goes travelling → arrived → in progress → work completed (garages may skip travelling/arrived). The customer can see live tracking. Extra work needs the customer's approval and updates the price.
7. **Confirm and pay:** the customer confirms the work. Payment is cash, recorded by the provider (live), or M-Pesa or card (disabled, not deployed).
8. **Finish:** the booking becomes paid, a ledger row is created (0014), and the customer reviews the provider (1–5 stars + comment), which updates the rating.
9. **If something goes wrong:** either side can cancel before work starts; after that, a dispute opens a support ticket.

---

## 5. Provider applications audit

There is **no separate "vehicle owner/provider" type**:
- A vehicle owner is a **customer**.
- A private person selling their own car is a **seller** with `seller_type = individual`, and uses the car-seller experience.
- A user can't be both a customer and a provider on one account; `profiles.role` is single-valued.

The provider business types in the database are: mechanic, garage, towing, detailing, parts_seller (legacy), fuel_delivery, freelancer, car_hire, inspection_centre, insurance_agent, accessories_shop and other. The app groups all non-freelancer business types under the "garage" experience.

### 5.1 Garage (and other service businesses)
| Area | Implementation | Status |
|---|---|---|
| Registration | Sign-up → "I run a business" → business type, years, makes worked on → documents → first sign-in → `provider/onboarding.tsx` (services, area/radius, base location, vehicle types, emergency, hours) | COMPLETE / NEEDS TESTING |
| Required documents | National ID or passport; business permit, registration or trade certificate; IRA licence if offering insurance. Optional: KRA PIN, good conduct, insurance, workshop photos | COMPLETE (enforced at approval in the DB) |
| Approval | Operations admin approves or rejects with a reason (`admin_review_provider` checks years and documents) | COMPLETE |
| Ongoing compliance | Expired or rejected required doc → offline; can't go online until a valid replacement is uploaded (0013); business-type change or a move of more than 5 km → re-review (0014); insurance service requires an approved IRA licence (0014) | COMPLETE (code), not live |
| Dashboard | `ProviderHome`: verification banner, compliance notice, online/offline switch, today's earnings, pending requests, active and upcoming jobs, setup steps | COMPLETE / NEEDS TESTING |
| Requests | `(tabs)/requests.tsx`, `provider/request/[id].tsx`: matched requests with customer **first name only**, vehicle, distance, photos; quote (amount, labour/parts split, ETA, message), decline, withdraw; emergency "Accept now" if auto-dispatch is on | COMPLETE |
| Job management | Booking screen: status steps, location sharing, `JobTools` (stage, labour, parts, notes, extra-work approval, before/after photos, staff assignment) | COMPLETE (code); staff part needs 0013 |
| Staff | `provider/staff.tsx`: team records (no staff logins), availability, assignment | COMPLETE (code), not live |
| Earnings | `EarningsView`: today, week, month, lifetime; fee and net computed in the app from bookings | PARTIALLY COMPLETE (doesn't use the ledger or show payout status) |
| Payments | Records cash; online payments go to SPANA, with payouts tracked by admin (0014) | PARTIALLY COMPLETE |
| Messaging | **No chat** with customers on bookings: call buttons only | NOT IMPLEMENTED |
| Ratings | Shown on profile and quotes; average maintained by trigger | COMPLETE |
| Availability and hours | Online switch; `provider_hours` per weekday; matching respects hours (Nairobi time) except emergencies | COMPLETE |
| Location | Base location for matching; live location while travelling (foreground) | COMPLETE / PARTIAL |
| Logo and photos | `business/media.tsx` | COMPLETE (code), not live |
| Notifications | In-app and realtime; push not live | PARTIAL |

### 5.2 Freelance mechanic
Same engine as a garage, with these differences:
- They choose "Freelance mechanic" and when they work (weekends, evenings, full time…). Default hours are created from that.
- Required documents: **National ID and a trade or training certificate**.
- Their map pin is blurred to about 1 km.
- The dashboard has a personal layout centred on availability and the current job.
- They have no staff screen.

Status: COMPLETE (code) / NEEDS TESTING.

### 5.3 Parts seller
| Area | Implementation | Status |
|---|---|---|
| Registration | Sign-up as parts seller → `sell/register.tsx` (`sellers` row, pending) → `sell/documents.tsx` → terms (`sell/terms.tsx`) | COMPLETE (code); terms need 0013 live |
| Documents | National ID; business registration or permit (KRA PIN, location proof and shop photos optional) | COMPLETE |
| Approval | `admin_review_seller` (operations) | COMPLETE |
| Dashboard | `SellerHome` → `PartsDashboard`: open/closed switch, today's sales, new orders, low stock, part requests, compliance notice | COMPLETE (code); **live: the seller record loads via `my_seller()` (0014), so the dashboard shows "register to sell"** |
| Inventory | `SellerListings`: search, category filter, sort, stock +/−, pause/resume, submit for review, archive; listing editor with category, SKU, warranty, specs, compatibility, delivery or collection, delivery fee, photos | COMPLETE (code) |
| Orders | `OrdersList` / `orders/[id]`: confirm (reserves stock), prepare, ready or out for delivery, record cash or M-Pesa received, complete (records the commission), cancel with a reason | COMPLETE (code) |
| Part requests | See open requests, make offers (price, availability, alternative) | COMPLETE |
| Messages | Inbox per listing or order | COMPLETE (code) |
| Analytics | `sell/analytics.tsx`: sales, revenue, commission, net, best sellers, low stock, transactions with dispute button | COMPLETE (code) |
| Payouts | For M-Pesa orders paid to SPANA: held → payout pending → paid out (admin) | COMPLETE (code), manual |

### 5.4 Car seller (dealer or individual)
| Area | Implementation | Status |
|---|---|---|
| Registration and documents | National ID; dealers also need a business registration, permit or dealer licence | COMPLETE |
| Listings | Make, model, year, mileage, price, negotiable, transmission, fuel, condition, engine, colour, features, location, photos, walkaround video (separate bucket since 0014), registration number (private table since 0014); review by SPANA before going live; pause/resume | COMPLETE (code) |
| Enquiries | Inbox and threads | COMPLETE |
| Appointments | Viewings and test drives with confirm, reschedule, complete, and reminders 24 h and 2 h before (scheduler) | COMPLETE (code) |
| Selling | "Mark as sold" → SPANA buyer (record sale, buyer confirms) or "sold elsewhere" (`close_vehicle_listing`, review only if a SPANA buyer viewed or test-drove the car, or reported buying it); the buyer can report a purchase and the seller confirms | COMPLETE (code), needs 0013/0014 live |
| Analytics | Views, enquiries, favourites, conversion, transactions | COMPLETE (code) |

---

## 6. Admin dashboard audit

**Authentication:** Supabase email or phone + password (`App.tsx`). Access requires a row in `admin_users`; the first admin is inserted by SQL. **There is no MFA.**

**Pages** (`apps/admin/src/pages`), with the roles that see each in the navigation:
| Page | Roles (frontend nav) | Functions |
|---|---|---|
| Overview | operations, support, finance | KPIs and queue counters (`admin_overview`), scheduler health warning |
| Service providers | operations | Review applicants, per-document review (signed URLs), approve or reject with reason, request documents, suspend |
| Parts & car sellers | operations | Same for sellers; suspend or reactivate; contacts via `admin_seller_contacts` |
| Cars & parts listings | operations | Review queue, approve, reject, hide; delivery-fee flag shown |
| Bookings & jobs | operations, support | Search, filter, timeline, set status (cancel, customer confirmed, disputed; **"paid" removed** in 0014) |
| Users | operations, support | List, search, suspend or unsuspend |
| Disputes & support | operations, support | Tickets, replies, resolve |
| Service categories | operations | Activate, edit categories |
| Revenue & reports | finance | `admin_revenue_report`: commission, sales, payouts, daily chart, breakdowns |
| Payments & commissions | finance | Record a job payment (finance, with reference), job payouts and commission ledger, service commission rules, platform switches (super admin), payment list |
| Marketplace commission | finance, operations | Commission report, payments to reconcile, vehicle sales to review, orders to review, flagged sales, disputes, refunds to send, seller payouts, sale commission rules, transactions and CSV export |
| Activity log | operations, support, finance | `admin_activity_logs` |

`super_admin` sees everything.

**Enforcement:**
- The navigation is filtered in the **frontend**, but every privileged action is an RPC that checks `is_admin(array[...])` in the **database**, and admin-only tables are protected by **RLS**. So permissions are enforced by frontend **and** database. The frontend is cosmetic; the database is authoritative.
- Platform settings and admin management are **super_admin only** (`admin_set_setting`, the `admin_users_manage` policy).

**Missing or incomplete:**
- MFA for admins.
- Admin user management UI (adding admins is SQL only).
- A Service Requests page (requests aren't directly browsable, only bookings).
- Provider location-change review UI (a provider that moves goes back to "pending", so it reappears in the provider queue).
- A refund creation UI (the RPC exists; the UI only completes or rejects queued refunds).
- Monitoring dashboards.
- Hosting (only a local `dist/` build exists).

---

## 7. Database audit

### 7.1 Migrations (run in order)
| # | File | Content |
|---|---|---|
| 0001 | `20261117000001_core_schema.sql` | Enums, profiles, admin_users, addresses, vehicles, service_categories (8 seeded), providers, services, hours, documents, requests, media, matches, quotations, commission_rules, bookings, job_events, payments, refunds, reviews, notifications, push_tokens, support, activity log, guards |
| 0002 | `…000002_workflows.sql` | platform_settings, matching, quotations, booking lifecycle, cash payment, reviews, disputes, admin functions |
| 0003 | `…000003_marketplace.sql` | sellers, vehicle_listings, part_listings, listing_images, favourites, enquiries, messages, promotions |
| 0004 | `…000004_rls_storage_realtime.sql` | RLS on all tables, storage buckets and policies, grants, realtime |
| 0005 | `…000005_marketplace_workflows.sql` | Listing review, fees (later zeroed), enquiries, view counts |
| 0006 | `…000006_live_tracking.sql` | provider_locations, nearby_providers, location sharing |
| 0007 | `…000007_dispatch_payments_analytics.sql` | Emergency auto-dispatch, online payments, revenue report, assistant quota |
| 0008 | `…000008_freelancers.sql` | Freelancer type, years_experience, schedule |
| 0009 | `…000009_more_services_documents.sql` | 7 new services, new business types, required documents |
| 0010 | `…000010_garage_vehicle_categories.sql` | car_specialities, `car_categories()`, matching by make |
| 0011 | `…000011_phone_login.sql` | Phone login (stand-in email), contact email |
| 0012 | `20261125000012_provider_ecosystem.sql` | No listing fees, sale commission, parts orders, vehicle sales, appointments, part requests, seller documents, job items and photos, admin finance |
| 0013 | `20261125000013_launch_hardening.sql` | Seller terms, compliance, dispute fields, M-Pesa for orders, closures, business media, staff, scheduler (pg_cron), privacy fixes |
| 0014 | `20261126000014_audit_fixes.sql` | Enquiry guard, no hard deletes, payment events and reconciliation, job ledger, audited refunds, flags, private seller columns, registration table, storage limits, overview |

**Live status (probed 26 Nov 2026):** 0001–0012 present; **0013 and 0014 absent** (the tables `listing_closures` and `job_settlements` return 404).

### 7.2 Tables (56) grouped by purpose
All have RLS enabled. Policy counts come from the introspection.
- **Identity:**
  - `profiles` (role, names, phone, email, verification flags, suspension; created by a trigger on `auth.users`)
  - `admin_users` (admin_role)
  - `addresses`
  - `vehicles`
  - `push_tokens`
  - `assistant_usage`
- **Providers:**
  - `providers`: business_type, location, radius, vehicle_types, car_specialities, years_experience, freelance_schedule, status, availability, emergency, rating, logo and cover
  - `provider_services` (provider × category)
  - `provider_hours`
  - `provider_documents` (doc_type, status, expiry, reviewer note)
  - `provider_locations` (live position)
  - `provider_staff`
  - `business_photos`
- **Service jobs:**
  - `service_categories` (15; `required_doc_types`)
  - `service_requests`, `service_request_media`, `request_matches`
  - `quotations`
  - `bookings` (amount, frozen commission_rate and commission, provider earnings, status, work_stage, assigned_staff_id)
  - `job_events` (timeline), `job_items`, `job_photos`
  - `reviews`
- **Money:**
  - `commission_rules` (service; listing scopes locked at 0)
  - `payments` (booking **or** part order; gateway refs, callback fields, reconciliation flags)
  - `payment_events` (every callback, query and admin decision)
  - `refunds`
  - `job_settlements`, `job_settlement_events`
  - `sale_commission_rules`
  - `marketplace_transactions` (attribution, channel, settlement, payout, dispute, flags, review)
- **Marketplace:**
  - `sellers` (type, status, is_open, terms, logo and cover; phone, email and lat/lng readable only by owner, admin or functions)
  - `seller_documents`
  - `vehicle_listings` (`registration_number` forced NULL; moved to `vehicle_listing_private`), `part_listings` (stock, category, SKU, flags)
  - `listing_images`, `favourites`
  - `listing_enquiries`, `enquiry_messages`
  - `part_orders`, `part_order_items`
  - `vehicle_sales`, `listing_appointments`, `listing_closures`
  - `part_requests`, `part_request_offers`
  - `promotions` (**unused by the app**)
- **Operations:**
  - `notifications`
  - `support_tickets`, `support_messages`
  - `admin_activity_logs`
  - `platform_settings` (17 keys, listed in the appendix)
  - `reminder_log`, `job_runs`

**Enums (21):**
- **People and accounts:** user_role, admin_role, verification_status
- **Vehicles:** vehicle_type, fuel_type, transmission_type, vehicle_condition
- **Providers and jobs:** provider_business_type (12 values), emergency_type, request_status, quote_status, booking_status (9 states)
- **Money:** payment_method (mpesa, card, cash), payment_status, refund_status, commission_scope
- **Listings:** listing_kind, listing_status (adds `paused`), seller_type
- **Support:** ticket_kind, ticket_status

### 7.3 Relationships, cascades and deletion rules
- **On delete:**
  - `profiles.id` → `auth.users` **ON DELETE CASCADE**.
  - Most child records of a user cascade too: addresses, vehicles, providers, sellers, notifications, favourites, enquiries, service_requests, support tickets, push tokens.
  - Provider deletion cascades quotations, request_matches, reviews, documents, services, hours, locations and staff.
  - Seller deletion cascades listings, documents, enquiries and appointments.
- **Restrict (no cascade):**
  - bookings → requests, quotations, customers and providers
  - payments
  - marketplace_transactions → sellers
  - job_settlements
  - vehicle_sales, listing_closures and listing_appointments → vehicle_listings (since 0014)
- **Consequences:**
  - Deleting a user who has bookings, payments or transactions **fails**. That's good for financial integrity, but it means **account deletion needs an anonymisation procedure**, which doesn't exist (it's a support ticket today).
  - Deleting a provider would cascade-delete their **reviews** (a review history loss).
  - `listing_images` and `favourites` use polymorphic `(listing_kind, listing_id)` with **no foreign key**, so orphans are possible.
- **Clients can't hard-delete listings** (0014): there are no delete policies.

### 7.4 Constraints, indexes and triggers
- **Check constraints:** many, including
  - no listing fees (`listing_fee_kes = 0`)
  - commission rates 0–100
  - registration must be null on `vehicle_listings`
  - status enums enforced by checks
  - description lengths on `service_requests` (5–2000 characters)
- **Unbounded text (abuse and storage risk):** several free-text columns have **no length limit**: support ticket subject and body, support and enquiry message bodies, review comment, quotation message, listing descriptions.
- **Unique:**
  - one transaction per order or sale
  - one open vehicle sale per listing
  - one enquiry per (listing, buyer)
  - unique payment receipt per method
  - unique `checkout_request_id`
  - one settlement per booking
- **Indexes:** 71 non-primary indexes, covering the main foreign keys and queue filters (e.g. partial indexes for reconciliation, review queues and unhandled payment events). **Missing:**
  - `listing_appointments(listing_id)`
  - `marketplace_transactions(buyer_id)`
  - `business_photos(owner_id)`
  - `part_orders(status)` (used by the scheduler)
  - These are fine at launch volumes.
- **Triggers (46):**
  - `updated_at` maintenance
  - guards (profile, provider, seller, listing status, enquiry, business media, provider changes, seller type, restricted services, service requests)
  - matching on request insert
  - notifications on messages and part requests
  - rating refresh
  - the settlement on a booking becoming paid
  - flags on orders, listings and transactions
  - staff and photo limits (advisory-locked)

### 7.5 Functions (154 in `public`)
- **107** `SECURITY DEFINER` functions are callable by signed-in users. Each checks `auth.uid()` and roles internally.
- **29** functions are **not callable by users**: payment completion, callbacks, ledger, scheduler, compliance enforcement, commission lookup, matching, notify.
- **Trigger functions:** several show as callable by `anon`, but Postgres rejects direct calls to trigger functions.
- **Small anon-callable helpers** (minor information exposure): `is_admin`, `setting_bool`, `commission_for` (default service rate), `seller_is_live`, `provider_is_live`, `car_categories`, `distance_km`.
- The full list is in the appendix.

### 7.6 Row-level security (106 policies in `public` and storage)
- **Pattern:** read what you're a party to; write only simple owned rows (profile, vehicles, addresses, provider and seller details, listings, staff, photos); everything else goes through RPC.
- **Highlights:**
  - Providers see a request only when matched (`provider_can_see_request`).
  - Customer profiles are visible to a provider only after a booking.
  - Competitors' quotes are invisible.
  - Sellers get buyers' name and phone only through `buyer_contacts()` (0014).
  - Seller phone, email and lat/lng are column-restricted (0014).
  - Reviewer identity is column-restricted (0014).
  - Payment events and job ledger are visible to finance (and to the provider for their own ledger).
  - The test suite asserts that **every** public table has RLS on.

### 7.7 Storage buckets (6)
| Bucket | Public | Limit | Types | Write policy |
|---|---|---|---|---|
| avatars | yes | 2 MB | jpeg, png, webp | own folder, file-count limit |
| business-media | yes | 5 MB | images | own folder, count limit |
| listing-images | yes | 5 MB | images | **approved sellers only**, own folder, count limit (0014) |
| listing-videos | yes | 50 MB | mp4, mov | approved sellers only (0014) |
| provider-documents | **no** | 10 MB | jpeg, png, pdf | own folder; read by owner and operations admins (signed URLs) |
| request-media | **no** | 50 MB | images, video | own folder; read by matched providers, parties and admins |

Public buckets serve files by URL to anyone who knows the path; paths contain user ids.

### 7.8 Data-integrity and design concerns
1. **Live DB is two migrations behind the code** (see §19). This is the largest integrity risk.
2. **No anonymisation path** for account deletion, because of restrictive foreign keys (§7.3).
3. **Polymorphic references** without foreign keys (listing_images, favourites, enquiries.listing_id).
4. **Two ways to read earnings:**
   - provider earnings are computed in the app from bookings
   - the authoritative ledger (`job_settlements`) isn't used by the provider app
5. **Mixed timestamp semantics:** `updated_at` is overwritten by triggers, so the scheduler uses `completed_at`, `confirmed_at` and `created_at` instead. That's correct but fragile.
6. **Single role per account** (`profiles.role`): a customer can't also be a provider without support intervention.
7. **`promotions` table unused;** `commission_scope` still has the listing scopes (locked at 0).
8. **Live tracking** stores the provider's latest position only (no history), which is fine.

---

## 8. Backend audit

### 8.1 Edge Functions (`supabase/functions`). **None are deployed** (all return 404 live).
| Function | Purpose | Input | Auth | Main operations | External | Errors | Tests |
|---|---|---|---|---|---|---|---|
| `assistant` | AI help chat | `{messages}` | user JWT (`asCaller`) | `take_assistant_quota()`; reads the user's own profile, vehicles, bookings and requests under RLS | Anthropic (`claude-haiku-5-5`, max_tokens 16000) | `UserError` → safe message; quota → 429 | None |
| `mpesa-stk-push` | Start an M-Pesa payment for a booking (`booking_id`) or parts order (`order_id`); `action:"check"` re-checks a payment | `{booking_id|order_id, phone}` or `{action, payment_id}` | user JWT | `create_online_payment` / `create_order_payment` (as the caller), then STK push; on failure `mark_payment_failed`; check → `reconcilePayment` | Daraja OAuth, STK push, STK query | Safe messages | None (database side tested) |
| `mpesa-callback` | Safaricom result webhook | Daraja callback JSON | `?token=` (constant-time) + optional IP allow-list; `verify_jwt=false` | `record_mpesa_callback` (stores every callback first) → STK query to confirm → `mark_payment_completed`; otherwise `flag_payment_reconciliation`; failures → `mark_payment_failed` (never fails after a success callback) | Daraja STK query | Returns 500 if it can't store (so Safaricom can retry), else ack | None |
| `mpesa-reconcile` | Re-check unconfirmed payments | `{payment_id?}` | header `x-reconcile-secret`, or a finance admin JWT; `verify_jwt=false` | up to 25 payments → `reconcilePayment` with 3 retries | Daraja STK query | Per-payment try/catch | None |
| `paystack-init` | Start a card checkout for a booking | `{booking_id}` | user JWT | `create_online_payment` (card); uses the profile email (phone accounts must add one) | Paystack initialize | Safe messages | None |
| `paystack-webhook` | Paystack events | Paystack JSON | HMAC-SHA512 signature (constant-time) | Re-verify the transaction with Paystack → `mark_payment_completed` / `mark_payment_failed` | Paystack verify | 500 → Paystack retries | None |
| `send-push` | Push for each new notification | DB webhook record | header `x-webhook-secret` (constant-time) | Read push tokens; send; delete dead tokens | Expo push API | Basic | None |

Shared modules: `_shared/util.ts` (CORS, JSON, `asCaller`, service client, MSISDN normalisation, `safeEqual`), `_shared/daraja.ts` (OAuth, STK push, STK query, timestamp), `_shared/reconcile.ts`.

The Edge Functions were type-checked locally with a plain TypeScript compiler. The only errors were Deno-specific globals and `npm:` imports, which is expected outside Deno. **Not run in Deno; never executed.**

### 8.2 Database workflows (main SQL functions)
- **Requests and jobs:**
  - `on_service_request_created` → `match_providers`
  - `submit_quotation`, `withdraw_quotation`, `decline_request`, `accept_quotation`, `reject_quotation`, `cancel_service_request`
  - `update_booking_status`, `cancel_booking`, `open_dispute`, `record_cash_payment`, `submit_review`, `accept_emergency_job`
  - `set_job_stage`, `add_job_item`, `respond_job_item`, `assign_job_staff`
  - `share_provider_location`, `nearby_providers`
- **Payments:**
  - `create_online_payment`, `create_order_payment`
  - `mark_payment_completed`, `mark_payment_failed`
  - `record_mpesa_callback`, `flag_payment_reconciliation`, `record_payment_query`
  - `admin_resolve_payment`, `admin_handle_payment_event`
  - `admin_record_booking_payment`
  - refunds: `admin_create_refund`, `admin_complete_refund`, `admin_reject_refund`
  - job ledger: `create_job_settlement` (trigger), `admin_record_job_payout`, `admin_collect_job_commission`, `admin_waive_job_commission`
- **Marketplace:**
  - `submit_listing`, `admin_review_listing`, `start_enquiry`, `set_enquiry_status`
  - `place_part_order`, `update_part_order`, `record_part_order_payment`, `confirm_order_received`, `report_order_problem`
  - `record_vehicle_sale`, `report_vehicle_purchase`, `respond_vehicle_sale`, `close_vehicle_listing`
  - `request_appointment`, `respond_appointment`, `offer_part`
  - `dispute_transaction`, `admin_resolve_dispute`, `admin_review_closure`, `admin_review_declined_sale`, `admin_review_flagged_transaction`, `admin_review_order`
  - `admin_record_payout`, `admin_update_transaction`
  - `sale_commission_rule` (internal), `my_sale_commission_rate`
- **Verification:**
  - `admin_review_provider`, `admin_review_seller`, `admin_review_document`, `admin_request_documents`
  - `provider_missing_docs`, `seller_missing_docs`, `enforce_compliance`, `my_compliance`
- **Scheduler:** `run_scheduled_jobs()`, hourly via pg_cron (0013 schedules it if pg_cron is available). It handles:
  - appointment reminders (24 h and 2 h)
  - document expiry (30, 7 and 1 days, and on expiry)
  - providers taken offline
  - booking reminders
  - unpaid M-Pesa order expiry
  - flagging stale M-Pesa payments for reconciliation
  - payout releases (orders and jobs)
  - stale pay-on-collection orders
  - It is de-duplicated by `reminder_log`, and every run is logged in `job_runs`.
- **Tests:** all of these are exercised by `supabase/tests/workflow.test.mjs` except the parts that call external services.

### 8.3 Logic simulated or missing
- **Push:** client registration skips silently without an EAS projectId.
- **Phone verification:** the call fails without an SMS provider.
- **Online payments:** hidden behind the `mpesa_enabled` and `card_payments_enabled` switches (both false).
- **Refunds and payouts:** recorded manually; no B2C transfer.
- **Earnings:** the provider app computes earnings itself instead of reading the ledger.
- **Nothing found that fakes server results** in the frontend. No mock data is used in production paths.

---

## 9. Security audit

Severity reflects **the live system as it is today**, then the code.

### CRITICAL
| # | Issue | Risk | Affected | Fix | Blocks launch |
|---|---|---|---|---|---|
| S-C1 | **Live DB lacks 0014. The enquiry-tampering hole is exploitable now.** Migration 0005's `enquiries_update` policy lets a buyer or seller rewrite `buyer_id`, `seller_id`, `listing_id` and `created_at`. With the enquiry-based `profiles_select` clause, a seller can re-point an enquiry to any user id and then read that user's **phone and email**. User ids leak through reviews and owner ids. It also allows backdating to dodge vehicle commission. | Mass harvesting of personal data | Messaging, privacy, commission | Apply 0014 (`listing_enquiries_guard`, policy removed, profiles policy narrowed). Regression-tested in code. | **Yes** |

### HIGH
| # | Issue | Risk | Fix |
|---|---|---|---|
| S-H1 | **Live DB lacks 0014: sellers can hard-delete listings**, cascading away viewings and sale reviews (evidence destruction, commission bypass) | Revenue and audit loss | Apply 0014 |
| S-H2 | **Live DB lacks 0013/0014 money hardening:** no reconciliation, no ledger, cash-paid cancellation bypass, no audited refunds, support can mark jobs paid without a payment | Money untracked | Apply 0013+0014 before enabling any online payment |
| S-H3 | **Phone numbers are never verified.** Supabase "Confirm email" must be off for stand-in emails, and no SMS provider exists, so anyone can register with any phone number. | Impersonation, fake customers and providers, spam requests that notify up to 15 providers each | Connect SMS OTP; require a verified phone before requesting or quoting |
| S-H4 | **No MFA for admin accounts** (password only). Admins can approve providers, mark payouts and resolve payments. | Account takeover → fraud | Enable Supabase MFA (TOTP) for admins; require it in `is_admin()` (the `aal2` claim) |

### MEDIUM
| # | Issue | Fix |
|---|---|---|
| S-M1 | **No rate limiting** on service requests, enquiries, messages, part requests, support tickets or sign-ups. Each request fans out notifications. | Per-user quotas in RPCs or triggers (like `take_assistant_quota`) |
| S-M2 | **Unbounded text fields** (§7.4) | Length checks |
| S-M3 | **Account deletion is a support ticket.** Both stores require in-app deletion, and the Kenya Data Protection Act gives a right to erasure. | Build deletion with anonymisation and a retention policy |
| S-M4 | **Session tokens** stored in an expo-sqlite `localStorage` (not encrypted, not Keychain or Keystore) | Use `expo-secure-store` (or an encrypted adapter) for auth storage |
| S-M5 | **Customer exact coordinates** (`service_requests.lat/lng`, `address_text`) are visible to up to 15 matched providers **before** a quote is accepted | Show approximate location until booking |
| S-M6 | **Paystack and M-Pesa flows never executed.** Logic is DB-tested only; webhooks are untested in Deno. | Sandbox end-to-end tests |
| S-M7 | **Callback authentication** relies on a URL token plus a status query. The Safaricom IP allow-list is optional and unset. | Set `MPESA_ALLOWED_IPS` from Safaricom's official list |
| S-M8 | **No monitoring or alerting** for function errors, failed jobs or suspicious activity (logs only) | Error tracking, alerts on `job_runs.ok = false` and on the reconciliation queue |

### LOW
- **Anon-callable helpers** reveal minor facts: whether a provider or seller is live, the default commission rate, settings booleans.
- **Public bucket paths** include user ids. Files are public by URL by design (logos, listing photos).
- **Seller email visibility:** a seller can read an order buyer's email? **No.** Since 0014, sellers use `buyer_contacts()` (name and phone only). Providers with a booking can read the full customer profile, including email, through `profiles_select`; consider narrowing this.
- **CORS** `*` on Edge Functions. Acceptable with JWT auth.
- **Assistant cost:** `max_tokens` 16000 per reply with a 30/day quota. Watch the cost.
- **Known small bug:** `guard_provider_online` reads the stored row, not `NEW`, so changing business type and going online in one update checks the old type.

### Verified safe (by tests or inspection)
- RLS is on for every table.
- Server-only functions aren't callable by users.
- Roles can't be self-escalated (admin is never assigned at sign-up; guards protect role, verification, suspension and status fields).
- Payment amount checks, duplicate receipts and idempotent callbacks are handled (in code).
- Document storage is private, with own-folder uploads.
- No secrets are in the code or git; `.env` is ignored.
- Constant-time secret comparisons are used.
- A seven-role permission matrix test passes (in code).

---

## 10. Payments audit

| Topic | Status |
|---|---|
| **Supported methods** | Cash (jobs and parts orders: recorded by the provider or seller); M-Pesa STK Push (jobs and parts orders); card via Paystack (jobs only) |
| **Live today** | **Cash only.** `mpesa_enabled` = false and `card_payments_enabled` = false. No Edge Functions deployed. No Daraja or Paystack credentials exist. |
| **Daraja integration** | Implemented: OAuth token, STK Push (`CustomerPayBillOnline`), STK Query, callback handling, reconciliation with retries. **Sandbox: never run.** Production requires SPANA's own **Paybill or Till** (needs the registered company). |
| **Payment confirmation** | The callback is stored → confirmed by STK Query → amount checked in the DB → duplicate receipt refused → order or booking marked paid → notifications. Late successes are applied or refunded. A success is never auto-failed; ambiguous payments go to the finance queue. |
| **Records** | `payments` (with callback fields), `payment_events` (every event), `refunds`, `job_settlements` and `job_settlement_events`, `marketplace_transactions` |
| **Commissions** | Jobs: 10% default (configurable per category), frozen at acceptance. Parts: 5% of the parts subtotal (not delivery). Vehicles: 2%. All configurable and unconfirmed by the owner. |
| **Provider and seller payouts** | Recorded manually by finance with a reference after the hold period (jobs 48 h, orders 72 h or buyer confirmation). **No automated B2C.** |
| **Refunds** | Created automatically for double, late or cancelled-paid payments; finance sends them manually and records the reference. No automated M-Pesa reversal or B2C. |
| **Failed transactions** | Recorded with a reason; the user is notified; they can retry (90-second guard against duplicate prompts). |
| **Reconciliation** | Finance queue plus the `mpesa-reconcile` function. **No statement import** (C2B, or matching paybill statements to payments). |
| **Cash commission collection** | Ledger marks it outstanding until finance records the provider's payment. **There is no mechanism to collect it** (e.g. provider wallet, deduction or invoicing). |

**To launch real payments safely in Kenya:**
1. Register the company.
2. Get a Safaricom Paybill or Till and Daraja production approval for the STK Push app (and B2C if automating payouts and refunds).
3. Apply 0013 and 0014.
4. Deploy the functions and set the secrets.
5. Schedule `mpesa-reconcile`.
6. Run sandbox end-to-end tests: success, cancel (1032), timeout (1037), wrong PIN, slow PIN, duplicate callback, lost callback, amount mismatch.
7. Set `MPESA_ALLOWED_IPS`.
8. Write a reconciliation SOP against the M-Pesa statement.
9. Write refund and payout SOPs with segregation of duties.
10. Decide the cash-commission collection method.
11. Check the regulatory position on holding customer funds before payout. **NEEDS VERIFICATION:** CBK rules on payment service providers and escrow-like holding. Take legal advice.
12. Add Paystack (optional), then switch on `mpesa_enabled`.

---

## 11. Service marketplace workflow audit

| Step | How it works | Gaps |
|---|---|---|
| Select a service | Category screen → option (with preset description) → request form | — |
| Matching | DB trigger on insert → `match_providers`: approved, available, not suspended, offers the category, vehicle type and make, within radius (distance), within working hours (Nairobi time; emergencies ignore hours), up to `max_providers_per_request` (15), nearest and best-rated first | No re-matching if nobody responds; no surge or availability prediction; no notification-to-response tracking |
| Location | Device GPS or geocoded typed address; provider base location; distance by haversine | No geofencing to Nairobi; no address validation |
| Requests to providers | `request_matches` + notifications (in-app; push not live) | No SMS fallback for providers without data |
| Quotations | Amount (labour/parts split), ETA, message, `valid_until`; customer sorts and accepts; others auto-rejected | No counter-offers or negotiation; no price guidance |
| Booking | Created on acceptance with a frozen commission | — |
| Tracking | Statuses + job events + live location (foreground) | Background location missing |
| Completion | Provider marks completed → customer confirms → payment → paid | No auto-confirm timeout if the customer never confirms (reminder only) |
| Ratings | One review per booking, 1–5 stars; admin can hide | No provider-rates-customer |
| Cancellations | Either side before work starts | **No cancellation fee policy**; no limits on no-shows |
| Disputes | Support ticket linked to the booking; booking can be set to disputed; payout hold if a dispute is open | No structured dispute evidence, SLA or refund decision tooling for jobs (marketplace transactions have dispute tooling) |

**Operational risks:**
- Cold start (few providers): a request may get no quotes, and there's no fallback or ops alert.
- Provider responsiveness isn't measured.
- Emergency auto-dispatch is off.
- Matching depends on providers keeping their availability and hours current.

---

## 12. UI/UX audit

- **Service selection:** fixed on 26 Nov. Each category opens a dedicated screen with only its options and providers, and the request form hides unrelated categories when one is pre-chosen. **Needs device verification.**
  - Remaining clutter: the Services tab still contains shop cards, "How it works" and the "Are you a mechanic?" block below the categories. The customer Home is long: greeting, search, emergency, active items, popular, map, categories, recommended, shop, assistant.
  - **Recommendation:** make Home primarily "What do you need?", with fewer sections.
- **Keyboard:** global fix on 25 Nov (KeyboardAvoidingView in `Screen` + scroll-to-focused-field). **Needs device verification.** There's no previous/next keyboard toolbar.
- **Loading, empty and error states:** a shared `QueryView`, `Loading`, `SkeletonList`, `EmptyState` and `ErrorState` (with retry and a slow-network notice) are used widely. Most screens have all three; some inline lists show plain text only.
- **Consistency:** a shared design system (`components/ui.tsx`, `PageHero`). The admin dashboard uses `window.prompt` and `window.confirm` for many finance actions, which is functional but crude and error-prone.
- **Steps:** the request flow has 4 steps (3 for emergencies). Seller onboarding is long (register → documents → terms → listing → review).
- **Accessibility:** accessibility labels on most interactive elements, a large-text option, roles on buttons. Not tested with TalkBack or VoiceOver.
- **Localisation:** English only (the assistant speaks Kiswahili and Sheng).
- **Unfinished or placeholder screens:**
  - Payment methods (informational)
  - Verify phone (non-functional without SMS)
  - Privacy (deletion is a request)
  - Assistant (backend not deployed)
- **Branding leftover:** the notification icon colour in `app.json` is the old `#4BE30F`, not the current `#39FF14`.
- **Recommendations:**
  - Simplify Home.
  - Add a provider public profile.
  - Add booking chat.
  - Show estimated price ranges per service.
  - Make the admin finance forms real forms instead of browser prompts.
  - Add onboarding progress for sellers in one flow.

---

## 13. Testing results (actual runs on 26 Nov 2026)

| Check | Command | Result |
|---|---|---|
| Database test suite | `cd supabase/tests && npm test` | **400 passed, 0 failed** ("All checks passed") |
| Mobile TypeScript | `apps/mobile: tsc --noEmit` | **Pass, 0 errors** |
| Mobile lint | `apps/mobile: npx eslint src` | **Pass, 0 errors and 0 warnings** |
| Admin TypeScript | `apps/admin: tsc --noEmit -p .` | **Pass** |
| Admin build | `apps/admin: npm run build` | **Pass**, with a warning that a chunk is larger than 500 kB |
| Android JS bundle | Metro `entry.bundle?platform=android` | HTTP 200, about 8.36 MB, contains the new screens (25–26 Nov runs) |
| Edge Functions | `tsc` without Deno types | Only Deno-specific type errors; **not executed** |

**What the database suite covers** (sections in `workflow.test.mjs`):
- **Accounts and providers:** sign-up and role escalation; phone sign-up; provider onboarding and documents; freelancers and experience; new services; vehicle categories and makes (cross-checked with the app's `carCategories.ts`).
- **Service jobs:** matching and quotes; the full booking lifecycle; live tracking and the nearby map; cancellation, decline and disputes; emergencies and working hours; auto-dispatch; online payments; revenue analytics and the assistant limit; job tools.
- **Marketplace:** listings; parts orders and commission; part requests; vehicle sales, viewings and test drives; documents and verification.
- **Pre-launch hardening (0013):** M-Pesa for parts orders; commission rules and disputes; fair vehicle attribution; document compliance; scheduled reminders; business photos and staff; privacy.
- **Audit fixes (0014):** attack replays; contact details; M-Pesa reconciliation; job ledger; orders, refunds and flags; business changes; a seven-role permission matrix.

**Not tested at all:**
- unit tests for app logic
- React component or UI tests
- end-to-end app tests (Detox or Maestro)
- Edge Functions in Deno
- real Daraja or Paystack
- push delivery
- load or performance tests
- iOS
- recent work on a physical Android device
- the admin dashboard in a browser after the 0014 changes
- accessibility with screen readers
- the migrations on a copy of production data

---

## 14. Launch readiness

### 14.1 Android (Google Play)
| Item | Status |
|---|---|
| Google Play Console (organisation) | **Not created** (company not registered; D-U-N-S needed) |
| App config | `ke.spana.app`, icons, splash, permission strings present; no `versionCode`; notification colour outdated |
| EAS | **No `eas.json`, no projectId** |
| Production build (AAB) and signing | Not done (EAS-managed keystore recommended) |
| Google Maps production key | Not set |
| Testing | Closed testing track not set up; check current testing requirements |
| Store listing, screenshots, feature graphic | Not done |
| Data safety form, privacy policy URL, in-app and web account deletion | **Not done; no privacy policy exists** |
| Content rating, app access (reviewer test accounts) | Not done |

### 14.2 iOS (App Store)
| Item | Status |
|---|---|
| Apple Developer Program (organisation) | **Not enrolled** (needs the company and D-U-N-S) |
| Bundle id | `ke.spana.app` set |
| Signing, production build (IPA), TestFlight | Not done |
| iOS device testing | **Never done** (iOS uses Apple Maps in Expo Go; Google Maps on iOS needs a dev build and key) |
| App Privacy questionnaire, privacy policy, in-app account deletion | Not done |
| Screenshots and listing | Not done |

### 14.3 Backend
| Item | Status |
|---|---|
| Separate staging and production Supabase projects | **No staging**; one live project |
| Migrations | 0013 and 0014 pending; backup and staging run required (`supabase/checks/pre_launch_checks.sql`) |
| Auth settings | "Confirm email" must be OFF (phone accounts); SMS provider missing; admin MFA missing |
| Edge Function deployment and secrets | **Nothing deployed** |
| Storage | Buckets created by migrations; 0014 changes bucket limits (listing-videos) |
| Scheduler | pg_cron job created by 0013 if available; `mpesa-reconcile` schedule is manual (pg_net and Vault) |
| Database Webhook for push | Not created |
| Monitoring, alerting, error tracking | **None** |
| Backups | Depends on the Supabase plan; **NEEDS VERIFICATION** of the current plan and PITR |
| Admin hosting | Not hosted (static build) |
| CI/CD | None |
| Version control | No commits, no remote |

---

## 15. Business and operational readiness

**Technical requirements** are covered in §14. The **business requirements** below are mostly **not started**, and the information **has not been provided** to the codebase (see the handbook's "Missing information" list).

| Area | Status |
|---|---|
| Company registration (proposed "SPANA Technologies Limited") | Not registered |
| KRA PIN, business permit, bank account | Not done or UNKNOWN |
| Data protection: ODPC registration, DPIA, privacy policy | Not done |
| Terms of service (customers), provider agreement, seller terms | Seller terms exist in the app (version 2026-11-25), **not legally reviewed**; no customer ToS or provider contract |
| Licensing (insurance referrals require IRA-licensed partners, which is enforced; fuel delivery and towing may need permits) | **NEEDS VERIFICATION:** legal advice on fuel transport (EPRA) and towing regulations |
| Customer support operations (hours, channels, SLAs) | Not defined; in-app tickets exist |
| Provider onboarding and verification operations (who checks documents; KYC standards; background checks) | Tools exist; process not defined |
| Quality control (mystery shopping, rating thresholds, suspension policy) | Not defined |
| Dispute and refund policy | Not written (tools exist) |
| Fraud and trust and safety (fake providers, off-platform payment, collusion) | Partial technical controls; no policy or team |
| Marketing, customer acquisition, referral, partnerships | **Not provided** |
| Provider recruitment plan (Nairobi garages, mechanics, towing, parts shops, dealers) | **Not provided** |
| Pricing and commission model | Placeholders: 10%, 5%, 2%; not confirmed |
| Operational dispatch and emergency coverage (24/7 towing and roadside supply) | Not planned; auto-dispatch off |
| Funding, budget, projections, co-founder agreements, IP assignment | **Not provided** |

---

## 16. Missing features (by stage, with priority)

**P0 – critical: blocks launch or is a serious security risk**
1. Apply 0013 and 0014 to the live DB, after a backup and staging run. Closes the CRITICAL and HIGH live holes and fixes the broken seller and order screens.
2. Phone verification by SMS OTP (Twilio or Africa's Talking) and requiring it.
3. In-app account deletion with anonymisation (store requirement and DPA).
4. Privacy policy and terms of service (store requirement).
5. Admin MFA.
6. Deploy the Edge Functions, set secrets, and schedule reconcile and jobs. Test the M-Pesa sandbox end to end before enabling.
7. EAS setup (projectId, `eas.json`), development and production builds, push webhook.
8. Physical-device QA of all journeys on Android; iOS before App Store submission.
9. Company registration, Paybill/Till, and the Apple and Google organisation accounts. These are business prerequisites.

**P1 – before launch**
- Rate limits and text length limits.
- Secure session storage.
- Approximate customer location before booking.
- Provider earnings from the ledger (payout status visible to providers).
- Cash-commission collection method.
- Booking chat.
- Provider public profile.
- Monitoring and error tracking; alerts on the scheduler and reconciliation queue.
- Admin: real forms instead of prompts; add-admin UI; service-requests view.
- Request with no quotes: ops alert and re-match.
- Auto-confirm or escalation when the customer doesn't confirm.
- Cancellation and no-show policy.
- Production Google Maps key; update the notification colour.
- A Git baseline and remote; CI running tests, lint and type checks.

**P2 – improve after launch**
- Automated B2C payouts and refunds.
- M-Pesa statement import and reconciliation.
- Background location.
- Kiswahili UI.
- Keyboard toolbar (`react-native-keyboard-controller` in a dev build).
- Staff logins and permissions.
- Promo codes (the `promotions` table exists).
- Referral programme.
- Provider-rates-customer.
- Estimated price ranges.
- Analytics.
- Cart across sellers.
- Mileage-based service reminders.

**P3 – future**
- Multi-city operations (city field, per-city settings and ops).
- Fleet or corporate accounts and invoicing.
- Insurance partner integrations.
- Expansion beyond Kenya (multi-currency, other mobile-money providers, localisation, legal entities).
- Paid promotion (requires the owner's approval).

**By stage:**
- **(1) Complete development:** the P0 software items plus the P1 engineering items.
- **(2) Internal testing:** 0013/0014 on staging, functions deployed, dev builds, test accounts for each role.
- **(3) Beta:** sandbox payments, SMS, push, legal documents, provider recruitment in one area, support process.
- **(4) Nairobi launch:** production Paybill, store approvals, monitoring, SOPs (refunds, payouts, disputes, verification), marketing.
- **(5) Other Kenyan cities:** city-aware settings and ops, dispatch coverage, recruitment playbooks.
- **(6) International:** see P3.

---

## 17. Prioritised roadmap (recommended order)
1. **Stabilise the live backend:**
   - Back up.
   - Create a staging project and run 0001–0014.
   - Run the pre-flight checks, then apply 0013 and 0014 to live.
   - Deploy the functions and set secrets.
2. **Trust basics:** SMS OTP, admin MFA, secure session storage, rate limits.
3. **Compliance basics:** privacy policy, terms, in-app account deletion.
4. **Payments:** Daraja sandbox end to end, reconciliation SOP, cash-commission method. Then production Paybill.
5. **Builds and QA:** EAS, dev and preview builds, push, device QA (Android, then iOS), fix findings.
6. **Ops tooling:** monitoring, alerts, admin forms, no-quote handling.
7. **Store submission:** closed testing and TestFlight, then a Nairobi soft launch with recruited providers.

---

## 18. Technical debt
- The live DB is behind the code: the app was built against unapplied migrations.
- **Large files:** `ui.tsx` (710 lines), `sell/listing.tsx` (426), `booking/[id].tsx` (321), `request/new.tsx` (305), admin `Marketplace.tsx` and `MoneyQueues.tsx`.
- **Migrations redefine the same functions** many times (e.g. `match_providers`, `update_part_order`, `mark_payment_completed`, `run_scheduled_jobs`). The current definition is in the latest file, which makes review harder.
- **The admin uses `window.prompt` and `window.confirm`** for finance decisions.
- **Earnings logic is duplicated** (app-side sums vs the ledger).
- **Unused or leftover:**
  - the `promotions` table
  - `commission_scope` listing values
  - `run_daily_reminders()` (a wrapper)
  - `ServiceItemTile` (used only by search)
  - the `parts_seller` provider business type (sellers are a separate table)
- **Fragile patterns:** polymorphic listing references without foreign keys; triggers that rely on name order (`providers_guard` runs before `providers_recheck`); scheduler timing based on specific timestamp columns.
- **Hard-coded values in SQL:** the matching limits fallback, payment windows, and the "not paid" result-code list in `reconcile.ts`. Most are settings, some aren't.
- **Hard-coded catalogue** in `lib/serviceCatalog.ts` (presentation groups, presets) duplicates DB categories. Adding a category needs both a DB row and an app update.
- **No CI;** tests run manually.
- **Repository hygiene:** no git history; leftover `apps/mobile/.git`; the project sits in OneDrive (files were once rolled back by OneDrive on 22 Nov).
- The test harness stubs Supabase auth and storage (PGlite), so the real Supabase storage and auth behaviour isn't tested.

---

## 19. Known bugs
| # | Bug | Severity | Evidence |
|---|---|---|---|
| B-1 | **The app calls 0013/0014 functions that don't exist on the live DB.** Affected: `my_seller` (seller account never loads, so seller dashboards show "Register to sell"), `place_part_order(…, p_payment)` (ordering fails), `set_enquiry_status` (closing conversations fails), `enquiry_names`, `buyer_contacts`, `seller_contact`, `order_problem_status`, `my_compliance`, `vehicle_listing_private`, `provider_staff` (JobTools query fails for garages), `business_photos`, `accept_seller_terms`, `my_sale_commission_rate`, `close_vehicle_listing`, `report_vehicle_purchase`, `dispute_transaction`, `confirm_order_received` | **High: broken live** | Live probe: `listing_closures` and `job_settlements` return 404; code references listed in the screen inventory |
| B-2 | AI assistant fails ("Edge Function returned a non-2xx" reported 22 Nov): function not deployed | High (feature broken live) | Live probe: 404 |
| B-3 | `guard_provider_online` checks the stored business type, not the new one, when both change in one update | Low | 0013/0014 code; found in tests |
| B-4 | The provider earnings screen ignores refunds and payouts (computed from bookings) | Medium | `EarningsView.tsx` |
| B-5 | Notification icon colour uses the retired brand green `#4BE30F` | Low | `app.json` |
| B-6 | A chunk in the admin bundle is larger than 500 kB (performance warning) | Low | Build output |
| B-7 | Keyboard fix and category screens unverified on device | Unknown | Not device-tested |

---

## 20. Risks
- **Technical:** live data or behaviour drift (DB behind code); untested payment integrations; no staging; no monitoring; single-region Supabase; OneDrive hosting the code; no git history or backups beyond local copies (`C:\Users\saiid\spana-backups\`).
- **Security and privacy:** live CRITICAL and HIGH holes until 0014; unverified phones; no admin MFA; Kenya Data Protection Act obligations unmet.
- **Financial:**
  - SPANA would hold customer money before payout, which needs a legal check.
  - Manual refunds and payouts carry operational and fraud risk.
  - Cash-commission collection is undefined, which risks revenue leakage.
  - Off-platform deals after first contact.
- **Market and operations:** two-sided cold start; provider quality and responsiveness; emergency coverage 24/7; customer trust; competition (no analysis provided).
- **Store approval:** missing account deletion and privacy policy would cause rejection. Location and camera permission strings exist.
- **Key-person:** knowledge sits with the owner and AI-generated code; there's no team documentation beyond the README and handbook.

---

## 21. Recommendations
1. **Freeze features** until the live backend matches the code (0013+0014 via staging), the functions are deployed, and B-1 and B-2 disappear.
2. **Close trust gaps before any real users:** SMS OTP, admin MFA, account deletion, privacy policy and ToS, rate limits.
3. **Treat payments as a separate launch gate:** sandbox matrix, reconciliation SOP, payout and refund SOP with two-person approval, legal check on holding funds, then production Paybill.
4. **Set up EAS and real device testing** now. Use Maestro or Detox for a smoke suite of the six journeys.
5. **Add observability:** Sentry (app and admin), Supabase log drains, alerts on `job_runs`, the reconciliation queue and refunds.
6. **Simplify the customer Home** and add booking chat and provider profiles. These matter more for conversion than new marketplace features.
7. **Business:** register the company, confirm commission rates, write provider and customer agreements, plan provider recruitment for one Nairobi area first, and define support and dispute operations.
8. **Engineering hygiene:**
   - Make the first git commit, add a private remote and CI.
   - Move the project out of OneDrive (when the owner approves).
   - Consolidate migrations after launch (a baseline schema).

---

## Appendix A: Files and evidence

**Mobile routes** (`apps/mobile/src/app`, 63 files):
- **Signed-out:** `_layout`, `welcome`, `sign-in`, `sign-up`.
- **`(app)/(tabs)`:** `_layout`, `index` (role home), `services`, `bookings`, `cars`, `requests`, `earnings`, `inventory`, `orders`, `inbox`, `listings`, `appointments`, `profile`.
- **`(app)` screens:**
  - **Customer and general:** `_layout`, `account`, `addresses`, `assistant`, `book-viewing`, `booking/[id]`, `category/[key]`, `emergency`, `favourites`, `help`, `listing/[kind]/[id]`, `location`, `map`, `messages/index`, `messages/[id]`, `notifications`, `parts`, `payment-methods`, `privacy`, `search`, `support`, `verify-phone`
  - **Requests:** `request/new`, `request/[id]`
  - **Orders and part requests:** `orders/index`, `orders/[id]`, `orders/new`, `part-requests/index`, `part-requests/new`, `part-requests/[id]`
  - **Providers:** `provider/documents`, `provider/earnings`, `provider/hours`, `provider/onboarding`, `provider/request/[id]`, `provider/staff`, `business/media`
  - **Sellers:** `sell/index`, `sell/register`, `sell/documents`, `sell/terms`, `sell/listing`, `sell/sold`, `sell/analytics`
  - **Vehicles:** `vehicles/index`, `vehicles/form`

**Mobile components** (`src/components`):
- **Screens and lists:** `Appointments`, `BookingCard`, `DocumentCenter`, `EarningsView`, `Inbox`, `JobTools`, `ListingCard`, `LiveTracking`, `OnlinePayment`, `Orders`, `SellerListings`
- **Layout and maps:** `PageHero`, `SpanaMap` (and `.web`)
- **Shared:** `dashboard` (`StatGrid`, `AvailabilityCard`, `VerificationBanner`, `ComplianceNotice`), `providerWork`, `services` (catalogue cards, provider card, emergency card), `ui` (design system)
- **Homes:** `home/CustomerHome`, `home/ProviderHome`, `home/SellerHome`, `home/HomeHeader`

**Mobile lib** (`src/lib`): `api`, `auth`, `carCategories`, `commerce`, `format`, `functions`, `hooks`, `maps`, `marketplace`, `media`, `pickedLocation`, `providerDocs`, `push`, `roles`, `serviceCatalog`, `supabase`, `theme`, `types`.

**Admin** (`apps/admin/src`):
- `App.tsx` (login, role navigation), `lib.ts`, `ui.tsx`, `DocumentReview.tsx`, `styles.css`
- `pages/`: `Activity`, `Bookings`, `Categories`, `Finance`, `Listings`, `Marketplace`, `MoneyQueues`, `Overview`, `Providers`, `Revenue`, `Sellers`, `Support`, `Users`

**Supabase:**
- `migrations/` (14, listed in §7.1)
- `functions/`: `assistant`, `mpesa-stk-push`, `mpesa-callback`, `mpesa-reconcile`, `paystack-init`, `paystack-webhook`, `send-push`, `_shared/{util,daraja,reconcile}.ts`
- `config.toml` (JWT off for `mpesa-callback`, `paystack-webhook`, `send-push`, `mpesa-reconcile`)
- `tests/workflow.test.mjs`
- `checks/pre_launch_checks.sql`

**Config:** `apps/mobile/app.json`, `app.config.js`, `eslint.config.js`, `tsconfig.json`, `.env.example`; root `.gitignore`.

## Appendix B: Platform settings (live values in migrations)
- **Payments:**
  - `cash_payments_enabled` = true
  - `mpesa_enabled` = false
  - `card_payments_enabled` = false
- **Matching and dispatch:**
  - `emergency_auto_dispatch` = false
  - `max_providers_per_request` = 15
  - `provider_relocation_review_km` = 5
- **Assistant:**
  - `assistant_enabled` = true
  - `assistant_daily_limit` = 30
- **Holds, windows and reviews:**
  - `order_payment_window_minutes` = 30
  - `order_payout_hold_hours` = 72
  - `job_payout_hold_hours` = 48
  - `stale_order_days` = 7
  - `delivery_fee_review_ratio` = 0.5
  - `delivery_fee_review_max_kes` = 2000
  - `vehicle_price_review_ratio` = 0.8
  - `vehicle_attribution_days` = 90
- **Seller terms:** `seller_terms_version` = "2026-11-25"

## Appendix C: Service categories (database)
1. repair: Repair & Maintenance
2. roadside: Roadside Assistance (emergency)
3. towing: Towing & Recovery (emergency)
4. spare-parts: Spare Parts (opens the parts marketplace)
5. detailing: Detailing & Cleaning
6. fuel-delivery: Fuel Delivery (emergency)
7. mobile-mechanic: Home & Office Mechanic
8. car-sales: Car Sales & Purchases (opens SPANA Cars)
9. car-hire: Car Hire & Rentals
10. inspection: Vehicle Inspection
11. insurance: Insurance Quotations (requires an approved IRA licence)
12. accessories: Vehicle Accessories
13. tinting-wrapping: Window Tinting & Wrapping
14. pickup-delivery: Vehicle Pickup & Delivery
15. fleet-maintenance: Fleet Maintenance

**App presentation groups:**
- Repairs & Maintenance
- Towing & Recovery
- Roadside Assistance
- Fuel Delivery
- Vehicle Care (inspection, wash, detailing, tint, accessories)
- Additional Services (hire, insurance, pickup, fleet)

## Appendix D: Database functions (154)
**Legend:**
- **[srv]:** not callable by app users (service role or internal).
- **[inv]:** runs with the caller's rights (not `SECURITY DEFINER`).
- Everything else is `SECURITY DEFINER`, callable by signed-in users, with checks inside.

**Customer and provider jobs:**
- **Matching and quotes:** `match_providers` [srv], `submit_quotation`, `withdraw_quotation`, `decline_request`, `accept_quotation`, `reject_quotation`, `cancel_service_request`
- **Booking lifecycle:** `update_booking_status`, `cancel_booking`, `open_dispute`, `record_cash_payment`, `submit_review`, `accept_emergency_job`
- **Job tools:** `set_job_stage`, `add_job_item`, `respond_job_item`, `assign_job_staff`
- **Location:** `share_provider_location`, `nearby_providers`, `can_see_provider_location`
- **Customer names:** `request_customer_names`

**Marketplace:**
- **Listings and enquiries:** `submit_listing`, `admin_review_listing`, `record_listing_view`, `start_enquiry`, `set_enquiry_status`, `enquiry_names`
- **Parts orders:** `place_part_order`, `update_part_order`, `record_part_order_payment`, `order_thread`, `confirm_order_received`, `report_order_problem`, `order_problem_status`
- **Vehicle sales:** `record_vehicle_sale`, `report_vehicle_purchase`, `respond_vehicle_sale`, `close_vehicle_listing`, `vehicle_listing_signals` [srv]
- **Viewings:** `request_appointment`, `respond_appointment`
- **Part requests:** `offer_part`, `part_requester_first_name`
- **Seller stats and terms:** `my_listing_stats`, `seller_terms_current`, `accept_seller_terms`
- **Contacts:** `buyer_contacts`, `seller_contact`, `my_seller`
- **Commission:** `my_sale_commission_rate`, `dispute_transaction`, `record_sale_transaction` [srv], `sale_commission_rule` [srv]

**Payments and ledger:**
- **Starting payments:** `create_online_payment`, `create_order_payment`
- **Completing payments:** `mark_payment_completed` [srv], `mark_payment_failed` [srv]
- **Callbacks and reconciliation:** `record_mpesa_callback` [srv], `flag_payment_reconciliation` [srv], `finish_payment_event` [srv], `record_payment_query` [srv]
- **Ledger and refunds:** `create_job_settlement` [srv], `settlement_event` [srv], `complete_refund_internal` [srv], `ensure_order_payment` [srv]

**Admin:**
- **Overview and reports:** `admin_overview`, `admin_revenue_report`, `admin_commission_report`
- **Verification:** `admin_review_provider`, `admin_review_seller`, `admin_review_document`, `admin_request_documents`
- **Suspensions:** `admin_set_provider_suspended`, `admin_set_seller_suspended`, `admin_set_user_suspended`
- **Settings and rules:** `admin_set_commission`, `admin_set_setting`, `admin_save_sale_commission`
- **Bookings and payments:** `admin_resolve_booking`, `admin_record_booking_payment`, `admin_resolve_payment`, `admin_handle_payment_event`
- **Refunds:** `admin_create_refund`, `admin_complete_refund`, `admin_reject_refund`
- **Marketplace money:** `admin_update_transaction`, `admin_record_payout`, `admin_resolve_dispute`
- **Reviews and flags:** `admin_review_closure`, `admin_review_declined_sale`, `admin_review_flagged_transaction`, `admin_review_order`
- **Job ledger:** `admin_record_job_payout`, `admin_collect_job_commission`, `admin_waive_job_commission`
- **Contacts:** `admin_seller_contacts`

**Verification and compliance:**
- `provider_has_doc` [srv], `seller_has_doc` [srv]
- `provider_missing_docs` [srv], `seller_missing_docs` [srv]
- `enforce_compliance` [srv], `my_compliance`
- `seller_is_live`, `provider_is_live`
- `is_approved_provider`, `is_approved_seller`, `is_parts_seller`

**Helpers:**
- **Identity:** `is_admin`, `is_active_user`, `my_provider_id`, `my_seller_id`, `owns_listing`, `is_booking_party`, `provider_can_see_request`, `is_privileged` [inv], `is_phone_login_email` [inv]
- **Settings:** `setting_bool`, `setting_num`
- **Calculations:** `commission_for`, `distance_km` [inv], `car_categories` [inv], `high_delivery_fee`
- **Storage:** `storage_upload_allowed`
- **Account and quota:** `set_contact_email`, `take_assistant_quota`
- **Internal:** `notify` [srv], `log_admin_action` [srv]

**Scheduler:** `run_scheduled_jobs` [srv], `run_daily_reminders` [srv].

**Trigger functions:**
- **Auth:** `handle_new_user`, `handle_auth_user_updated`
- **Timestamps:** `set_updated_at`
- **Guards:**
  - `guard_profile_update`, `guard_provider_update`, `guard_provider_online`, `guard_seller_update`
  - `guard_listing_status`, `guard_enquiry_update`, `guard_business_media`, `guard_restricted_service`, `guard_service_request`
- **Re-checks:** `recheck_provider_changes`, `recheck_seller_type`
- **Events and notifications:** `on_service_request_created`, `on_enquiry_message`, `on_part_request_created`, `on_booking_paid`
- **Ratings:** `refresh_provider_rating`
- **Flags:** `flag_part_listing`, `flag_part_order`, `flag_marketplace_tx`
- **Limits:** `limit_business_photos`, `limit_provider_staff`
- **Job stage:** `clear_work_stage`
