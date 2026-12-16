# SPANA — DRIVE • SERVICE • MORE

> **Project memory:** the company, decisions, status, outstanding work and launch roadmap are in [docs/SPANA_MASTER_HANDBOOK.md](docs/SPANA_MASTER_HANDBOOK.md). Keep it updated.

SPANA is a vehicle-services marketplace for Kenya. Vehicle owners request mechanics, towing, roadside help, detailing and fuel delivery; verified providers quote; customers compare and choose. The launch market is Nairobi.

```
SPANA/
├── apps/
│   ├── mobile/          Expo (React Native) codebase for two apps: SPANA (customers) and SPANA Partner (businesses)
│   └── admin/           Web dashboard for the SPANA team (Vite + React)
├── supabase/
│   ├── migrations/      Database schema, workflow functions, RLS, storage, realtime
│   └── tests/           Database test suite (runs every migration in an in-memory Postgres)
└── LOGO/                Brand assets
```

Brand and theme: charcoal `#17191B`, white, electric green `#39FF14`, dark card `#222629` and secondary text `#A6ADB3`. Dark mode uses charcoal backgrounds, dark grey cards and white text; light mode uses a very light grey background, white cards and charcoal text. Green buttons always have charcoal text. In light mode, green *text* uses `#1B7A0C` and secondary text `#5B6168`, because the brand green and grey are too faint to read on white. All colours, type and spacing live in `apps/mobile/src/lib/theme.tsx`, and shared components (buttons, fields with a password toggle, skeleton loaders, the booking progress tracker, grouped lists) live in `apps/mobile/src/components/ui.tsx`. Services are grouped (Repairs, Roadside assistance, Vehicle care, Additional services) in `apps/mobile/src/lib/serviceCatalog.ts`; each item opens an existing database category, so the grouping needs no database change. People choose light, dark or automatic appearance and a large-text option in Account → Appearance; the admin dashboard has its own Auto / Light / Dark switch. Logo masters (the light and dark stacked, horizontal and symbol-only logos, plus the app icon) are in `LOGO/`, and the previous set is in `design/logo-backup-2026-11-25/`. The app icon, Android icon layers, splash screen and in-app logos in `apps/mobile/assets`, and the admin logos in `apps/admin/public`, are generated from them.

---

## 1. Set up Supabase (one time)

1. Create a project at [supabase.com](https://supabase.com). Choose a region close to Kenya, such as `eu-west` or `eu-central`.
2. **Run the migrations in order.** Open each file in `supabase/migrations/` and run it in the dashboard's **SQL Editor**, from `…0001` to `…0014`. If you already ran 0001–0005, run `…0006` (live tracking and the home map), `…0007` (emergency auto-dispatch, online payments, revenue reports, assistant limits), `…0008` (freelance mechanics and years of experience) `…0009` (seven new services and required provider documents) `…0010` (which vehicles each garage works on) and `…0011` (phone number sign-up and login), then `…0012` (provider ecosystem), `…0013` (pre-launch hardening) and `…0014` (security and money fixes from the pre-launch audit). **Before running 0012–0014 on the live project**, take a backup (see *Launch checklist*), run the read-only queries in `supabase/checks/pre_launch_checks.sql` (section B), and ideally run both migrations on a staging project first. **Shortcut:** if your database already has 0001–0005, paste `supabase/update-2026-11-22.sql` into the SQL Editor and run it once. It contains 0006–0011 in order. If you use the Supabase CLI instead, run `supabase link` and then `supabase db push`.
3. **Authentication settings** (Dashboard → Authentication):
   - **People sign up and log in with their phone number and a password; email is optional.** Until SMS is connected, Supabase stores each phone account under a stand-in address made from the number (`254712345678@phone.spana.ke`). It's never emailed or shown, and it means one phone number can only have one account. The real email, if given, is kept on the profile. **Required:** Sign In / Providers → **Email** → switch **off** *Confirm email*. Otherwise phone accounts can't sign in.
   - **Email templates → Magic Link**: include `{{ .Token }}` in the template. Older accounts that signed up with an email can still use "Forgot password" to sign in with a 6-digit email code.
   - **Resetting a phone account's password** (until SMS is connected): after checking the person's identity, run this in the SQL Editor with their number and a temporary password, then ask them to change it in *Account details*:
     ```sql
     update auth.users set encrypted_password = extensions.crypt('TEMPORARY-PASSWORD', extensions.gen_salt('bf'))
     where email = '254712345678@phone.spana.ke';
     ```
   - **Phone** (for phone verification): enable the phone provider and connect an SMS provider. Twilio works out of the box. For Africa's Talking, use a *Send SMS* auth hook. Until this is configured, the app shows phone verification as *awaiting integration*.
4. **Create the first administrator.** Sign up once through the app or the admin login. Then run this in the SQL Editor:
   ```sql
   insert into public.admin_users (user_id, admin_role)
   select id, 'super_admin' from auth.users where email = 'you@example.com';
   -- or, if you signed up with your phone number:
   -- ... where email = '254712345678@phone.spana.ke';
   ```
   The admin dashboard accepts either the email or the mobile number.
   Admin roles: `super_admin` (everything), `operations` (provider/seller approval, bookings, categories), `support` (disputes, complaints, suspensions), `finance` (payments, commissions).

## 2. Run the mobile app

```bash
cd apps/mobile
cp .env.example .env        # add your Supabase URL and publishable key
npm install
npm run start:customer        # SPANA (customers), port 8081
npm run start:partner         # SPANA Partner (garages, mechanics, sellers), port 8082
```

Scan the QR code with **Expo Go** on Android or iPhone. Everything in Phase 1 runs in Expo Go.

The same codebase builds two store apps that share one Supabase backend and one account system: **SPANA** (`ke.spana.app`) and **SPANA Partner** (`ke.spana.partner`). Production builds use Expo's build service: `npx eas-cli@latest build --profile production` (SPANA) or `--profile production-partner` (SPANA Partner). See [docs/TWO_APPS.md](docs/TWO_APPS.md) for how the split works and the owner tasks before the first Partner build.

## 3. Run the admin dashboard

```bash
cd apps/admin
cp .env.example .env.local  # same URL and publishable key
npm install
npm run dev                 # http://localhost:5174
```

`npm run build` produces a static site in `dist/`. Host it anywhere, such as Netlify, Vercel or Cloudflare Pages. The dashboard only works for accounts listed in `admin_users`.

## 4. Test the database

```bash
cd supabase/tests
npm install
npm test             # workflow (400 checks)
npm run test:all     # every suite, incl. dispatch and tracking (145) and Edge Functions
```

The test runs every migration in an in-memory Postgres. It then plays through the full journey as real signed-in users: sign-up, provider approval, matching, quotations, booking, every status change, cash payment, review, disputes, emergencies, working hours, commissions and suspensions. It also checks that forbidden actions are refused. Run it after every schema change.

---

## 5. Edge Functions: payments and push notifications

The server-side code is in `supabase/functions/`. Install the [Supabase CLI](https://supabase.com/docs/guides/cli), run `supabase link`, then deploy:

```bash
supabase functions deploy mpesa-stk-push paystack-init
supabase functions deploy mpesa-callback paystack-webhook send-push mpesa-reconcile   # JWT checks off via supabase/config.toml
```

Set secrets with `supabase secrets set NAME=value`. They never go in the apps or in git.

| Secret | Used by | Where to get it |
|---|---|---|
| `MPESA_ENV` | M-Pesa | `sandbox` while testing, `production` when live |
| `MPESA_CONSUMER_KEY`, `MPESA_CONSUMER_SECRET` | M-Pesa | developer.safaricom.co.ke → your app (M-Pesa Express) |
| `MPESA_SHORTCODE`, `MPESA_PASSKEY` | M-Pesa | Daraja test credentials (sandbox) or your Paybill/Till |
| `MPESA_CALLBACK_TOKEN` | M-Pesa | any long random string you make up |
| `MPESA_CALLBACK_URL` | M-Pesa | `https://<project>.supabase.co/functions/v1/mpesa-callback?token=<MPESA_CALLBACK_TOKEN>` |
| `PAYSTACK_SECRET_KEY` | Cards | Paystack dashboard → Settings → API Keys (`sk_test_…` for testing) |
| `PUSH_WEBHOOK_SECRET` | `send-push` | any long random string you make up |
| `RECONCILE_SECRET` | `mpesa-reconcile` | any long random string; the scheduler sends it in the `x-reconcile-secret` header |
| `MPESA_ALLOWED_IPS` (optional) | `mpesa-callback` | comma-separated Safaricom callback IPs. Get the current list from Safaricom; when set, other senders are refused |
| `EXPO_ACCESS_TOKEN` (optional) | `send-push` | expo.dev → Access tokens, if you enable push security |

**Then:**
- **Paystack:** set the webhook URL to `https://<project>.supabase.co/functions/v1/paystack-webhook` (Settings → API Keys & Webhooks).
- **Push notifications:** Supabase dashboard → Database → Webhooks → new webhook on `notifications` **Insert**, calling the `send-push` Edge Function with the HTTP header `x-webhook-secret: <PUSH_WEBHOOK_SECRET>`. In `apps/mobile`, run `npx eas-cli@latest init` once so the app has an EAS project id. Push needs a development or store build (`npx eas-cli@latest build --profile development`); Expo Go can't receive push.
- **Switch features on** in the admin dashboard → Payments & commissions → Platform switches: `mpesa_enabled` and `card_payments_enabled` only after a successful sandbox payment, plus `emergency_auto_dispatch` and `assistant_enabled` / `assistant_daily_limit`.

**Testing payments in the sandbox:** M-Pesa sandbox STK pushes go to Safaricom's test phone numbers listed on the Daraja portal. Paystack test mode accepts its documented test cards. Every payment is re-checked with the gateway before a booking is marked paid, and the amount must match.

## How it works

### Security model

- **Row Level Security is on for every table.** Users only read what they are party to. For example, a provider sees a customer's profile only after the customer accepts their quotation, and providers never see competitors' quotations.
- **All lifecycle changes go through server-side functions** in `…0002_workflows.sql`, including requests, quotations, bookings, payments, reviews and admin actions. The client has no direct write access to bookings, quotations, job events or payments. Commission is calculated in the database, not in the app.
- **Users cannot raise their own privileges.** Triggers block users from changing their role, verification flags or suspension. Providers cannot approve themselves or change their rating. Sign-up can never create an admin.
- **Every admin action is written to `admin_activity_logs`.**
- **Storage:** uploads always go to `<user-id>/…`. Provider documents are private; only operations admins can open them, via short-lived signed links. Request photos are visible only to the customer, matched providers and admins.
- **No secrets in the apps.** Both apps contain only the Supabase URL and publishable key. Payment gateway credentials belong in Supabase Edge Function secrets.

### Booking lifecycle

```
Request submitted → Providers notified → Quotation received → Customer approval → Provider assigned
→ Provider travelling → Provider arrived → Work in progress → Work completed
→ Customer confirmation → Payment completed → Rating and review
```

- **Matching** (`match_providers`) notifies up to 15 providers, nearest and best-rated first. A provider must be approved, available and not suspended. They must offer the service category, work on that vehicle type, be within their service radius, and be inside working hours (Nairobi time). Emergency requests go only to providers who accept emergencies, at any hour.
- **Assignment.** Normally a provider is assigned only when the customer accepts a quotation. With `emergency_auto_dispatch` on, an *emergency* request goes to the first matched emergency provider who taps **Accept now** with their price and arrival time (`accept_emergency_job`). The customer sees the price straight away and can cancel free of charge before work starts.
- Garage jobs can skip *travelling/arrived* (provider_assigned → in_progress).
- A customer or provider can cancel before work starts. After that, either party can report a problem, which opens a dispute for SPANA support.

### Payments

The default currency is KES. Settings are in `platform_settings`, and admins can change them in **Payments & commissions**.

| Method | Status |
|---|---|
| Cash | **Live.** The provider records cash after the customer confirms the work. Can be switched off. |
| M-Pesa STK Push | **Built, waiting for Daraja credentials.** `mpesa-stk-push` + `mpesa-callback`, for jobs **and spare-parts orders**. Off until `mpesa_enabled` is switched on. |
| Card (Paystack) | **Built, waiting for Paystack keys.** `paystack-init` + `paystack-webhook`. Off until `card_payments_enabled` is switched on. |

**M-Pesa design (built):**
1. The app calls an Edge Function `mpesa-stk-push` with a booking id. The function checks that the caller is the booking's customer and that the booking is `customer_confirmed`. It inserts a `pending` payment row, then calls Daraja's STK Push using secrets stored only in Edge Function secrets: `MPESA_CONSUMER_KEY`, `MPESA_CONSUMER_SECRET`, `MPESA_SHORTCODE`, `MPESA_PASSKEY` and `MPESA_CALLBACK_URL`. It saves the `CheckoutRequestID`.
2. Safaricom calls the Edge Function `mpesa-callback`. The function confirms that the callback matches a pending `checkout_request_id` and that the amount matches. It then calls `mark_payment_completed()`, which only the service role can run. That function marks the booking paid and notifies the customer.
3. Only after testing against the Daraja sandbox and then production should an admin switch `mpesa_enabled` on.

**M-Pesa for spare-parts orders (migration `…0013`):** the buyer chooses *M-Pesa now* or *pay the seller on handover*. An M-Pesa order waits in `awaiting_payment` (the seller doesn't see it yet); the app calls `mpesa-stk-push` with `order_id`; the database (`create_order_payment`, run as the buyer) checks the order, the amount and that no prompt was sent in the last 90 seconds. Safaricom's callback is re-checked with an STK query and `mark_payment_completed` checks the amount, refuses a receipt that was already used, and only then marks the order paid and tells the seller. If a callback is slow or lost, the buyer taps *I've paid – check now* and the function asks Safaricom directly. A payment that arrives twice, or after the order was cancelled, is recorded and queued as a refund instead of being lost. Unpaid M-Pesa orders are cancelled after 30 minutes (`order_payment_window_minutes`). When the order completes, SPANA keeps the commission and the seller's payout (total minus commission, including delivery) is **held** until the buyer taps *I received my parts* or 72 hours pass (`order_payout_hold_hours`) without a reported problem. Finance pays sellers and records the reference under *Marketplace commission → Seller payouts*.

**M-Pesa reconciliation (migration `…0014`).** Every callback is stored in `payment_events` *before* anything else happens, with its receipt and amount. A payment Safaricom reported as successful is never marked failed: if the status query can't confirm it, or the database errors, the payment is flagged for reconciliation instead. Late successes (after a retry, a timeout or a cancellation) are applied, or refunded when no longer needed. M-Pesa payments are never failed by the clock: after 15 minutes without confirmation they join the queue. The `mpesa-reconcile` function asks Safaricom about queued payments, with retries. Schedule it every 10 minutes with pg_cron and pg_net, using your project URL and `RECONCILE_SECRET` from Vault:
```sql
select cron.schedule('spana-mpesa-reconcile', '*/10 * * * *', $$
  select net.http_post(url := 'https://<project>.supabase.co/functions/v1/mpesa-reconcile',
    headers := jsonb_build_object('Content-Type', 'application/json',
      'x-reconcile-secret', (select decrypted_secret from vault.decrypted_secrets where name = 'reconcile_secret')),
    body := '{}'::jsonb) $$);
```
Finance works the rest under *Marketplace commission → Payments to reconcile*: re-check with Safaricom, mark paid (with the statement receipt) or not paid, and note callbacks that matched no payment. Each decision is logged.

**Job ledger (migration `…0014`).** Every paid service job gets one `job_settlements` row (created by the database when the job becomes paid, and backfilled for older jobs). It records the payment, method, gross, SPANA commission and provider net. *Cash* jobs: the provider holds the money, so the commission is **outstanding** until finance records the provider's payment with a reference (or waives it with a reason). *M-Pesa/card* jobs: SPANA holds the money, keeps the commission and owes the provider a payout that is **held** for `job_payout_hold_hours` (48), then **payable** unless a dispute is open, then **paid out** with a reference. Refunds update the ledger; a refund after a payout records the amount to recover. Every change is in `job_settlement_events` with who did it. A job can only be marked paid with a payment record: finance uses *Payments & commissions → Record a job payment* (with the statement reference); the old "set to Paid" admin option is gone.

Refunds use the `refunds` table, changed only through audited functions (create, mark sent, not due); finance can no longer edit refund rows directly. Cancelling a paid order, a double payment or a dispute decided as "refund" queues one; finance sends the money from the SPANA M-Pesa account (reversal or B2C) and records the reference under *Refunds to send*. Automatic B2C refunds and payouts are not built yet: they need Safaricom B2C approval and credentials.

### Commissions

Rules live in `commission_rules` and are set by admins with `finance` or `super_admin` roles. The default is **10% of service bookings**. A category-specific rule overrides the general one. The rate is frozen on each booking when the quotation is accepted, so changes only affect new bookings. **Listing is always free.** Parts sellers and car sellers are never charged to list, and the old listing-fee rules are locked at zero in the database (migration `…0012`). SPANA earns a commission only on successful sales: a completed spare-parts order, or a vehicle sale the buyer confirms. Those rates live in `sale_commission_rules` (starting at 5% for parts and 2% for vehicles) and finance admins change them under *Marketplace commission*: default, per part category or vehicle type, per seller type, per seller (negotiated rates or 0% exceptions) and dated promotions. The most specific active rule wins, and every sale records its rule, rate, commission and seller net in `marketplace_transactions`. Cancelled orders get no commission; refunded or waived sales earn none. Recording a sale is idempotent (one transaction per order or sale, enforced by unique keys).

**Vehicle-sale commission is fair, not automatic** (migration `…0013`). Sellers accept plain-language seller terms (`sell/terms`, version in `seller_terms_version`) before any listing can be reviewed. A vehicle sale is a SPANA sale when the buyer first contacted the seller on SPANA within `vehicle_attribution_days` (90). Either side can report it: the seller records it and the buyer confirms, or the buyer taps *I bought this vehicle* and the seller confirms. Choosing *Sold elsewhere* is never charged. It is only queued for an admin review when a SPANA buyer actually viewed or test-drove the vehicle, or a buyer reported buying it. An enquiry alone never counts. Admins review these under *Vehicle sales to review*, contact both sides, and either clear it or record the sale with a note. Sellers (and buyers of parts orders) can dispute any transaction within 60 days; finance keeps, adjusts, waives or refunds it, and the person who raised it sees the reason. Sales far below the listed price are flagged. SPANA does not track sellers or buyers. It only counts enquiries, viewings and reports made in the app.

### Scheduled jobs

Migration `…0013` schedules `select public.run_scheduled_jobs()` every hour (minute 5) with **pg_cron** if the extension is available. If the migration prints a notice instead, enable pg_cron (Dashboard → Database → Extensions) and run:

```sql
select cron.schedule('spana-scheduled-jobs', '5 * * * *', 'select public.run_scheduled_jobs()');
```

Check it with `select * from public.job_runs order by id desc limit 5;`. Reminders are in-app notifications; they reach phones as push notifications through the `send-push` webhook (development or store builds only, not Expo Go).

---

## Launch checklist

1. **Backup.** On the Supabase Pro plan, check Database → Backups shows a recent daily backup (or enable Point-in-Time Recovery). On the free plan, download a backup first: `supabase db dump -f backup.sql` (schema) and `supabase db dump --data-only -f data.sql`.
2. **Staging first.** Create a second Supabase project (or a branch), run 0001–0013 there, point a development build at it, and walk through every journey below.
3. **Pre-flight on production:** run section B of `supabase/checks/pre_launch_checks.sql` (read-only) and fix anything it lists (providers or sellers missing documents will go offline/hidden; duplicate receipts would block 0013).
4. **Apply** `…0012`, `…0013` then `…0014` in the SQL Editor. **Rollback:** neither migration deletes data, but a schema rollback means restoring the backup from step 1. Don't try to undo them by hand.
5. **Post-deploy:** run sections C and D of the checks file. All "must return no rows" queries should return nothing.
6. **Confirm commission rates** (placeholders: parts 5%, vehicles 2%) under *Marketplace commission*, and the seller terms version.
7. **M-Pesa:** set the Daraja sandbox secrets, deploy `mpesa-stk-push` and `mpesa-callback`, test a job payment and a parts-order payment (including cancelling the prompt and letting it time out), then switch to production credentials and turn on `mpesa_enabled`.
8. **Push:** run `npx eas-cli@latest init`, make a development build, create the notifications webhook, and check a reminder arrives on a phone.
9. **Device pass** on a real Android phone (light and dark mode, large text, slow network, camera and location permissions) for each journey: customer, garage, freelancer, parts seller, car seller and admin.
10. **Approve the first git commit** and keep `.env` files and secrets out of it.

---

## What's built

### Dispatch, live tracking and deliveries 🟡 (migration `…0015`, 2026-11-27, **not applied live**)
- ✅ Nearest 3 eligible providers alerted per wave, further out each wave; instant jobs go to the first to accept (atomic). Nearest parts shops **that have the part** alerted first.
- ✅ Provider trip buttons (preparing → on the way → arrived → start work → complete), delays, location only while on the way, "almost there" and "hasn't set off" alerts, honest freshness on the customer's map.
- ✅ Parts deliveries by the shop or a driver (found by phone number, accepts in SPANA Partner), live map for seller and buyer, handover and delivery confirmation; seller order board by stage.
- ✅ Notification priorities 1–5, loud channels and SPANA alert sound, Accept/Decline buttons, full-screen in-app alert, per-channel settings; simplified parts inventory; admin *Live operations*.
- 🟡 Push, the sound, notification buttons and background location need a development build. Details and what to test: [docs/DISPATCH_TRACKING.md](docs/DISPATCH_TRACKING.md).

### Provider ecosystem ✅ (migration `…0012`, 2026-11-25)
- ✅ **Four provider experiences**, each with its own tabs: garages (Home, Requests, Jobs, Earnings, Account), freelancers (Home, Requests, Active jobs, Earnings, Account), parts sellers (Home, Inventory, Orders, Messages, Account) and car sellers (Dashboard, Listings, Enquiries, Appointments, Account). Sign-up offers all four plus *vehicle owner*.
- ✅ **Documents and verification** for every type: per-document status (required, under review, approved, rejected with reason, expired), expiry dates, replace, private storage, a verification-progress screen, per-document admin review and "request more documents". Approval of a provider or seller still checks the required documents in the database.
- ✅ **Garage and freelancer job tools:** awaiting vehicle / waiting for parts, labour and parts log, notes, extra work that the customer approves (added to the price and commission), before/after photos.
- ✅ **Spare-parts marketplace:** inventory with categories, SKU, warranty, specs, stock and low-stock alerts; orders (new → confirmed → preparing → ready / out for delivery → completed, or cancelled) with stock reserved on confirmation; payment recorded by the seller; order chat; part requests that shops answer; shop open/closed; sales analytics.
- ✅ **Vehicle marketplace:** features, registration and walkaround video; pause/resume; enquiry inbox; viewings and test drives (request, confirm, reschedule, cancel, done, reminder); sale recorded by the seller and confirmed by the buyer; analytics with views, favourites and conversion.
- ✅ **Admin:** seller review with documents, suspend/reactivate, marketplace commission rules, commission report, transactions (collected, refunded, waived) and CSV export.
- Paid listing promotion is not built (it would be a paid feature and needs the owner's approval).

### Audit fixes ✅ (migration `…0014`, 2026-11-26)
- ✅ **Enquiries can't be tampered with:** only open/closed can change (through `set_enquiry_status`); moving a conversation to another person, listing or date is refused, which also protects the 90-day commission window.
- ✅ **Contact details:** sellers no longer read buyers' profile rows. They get a first name for enquiries, and name and phone for their own orders and viewings. Sellers' phone, email and coordinates are private columns: business sellers share their phone with signed-in buyers, private sellers only with people they are dealing with. Registration numbers live in `vehicle_listing_private` (seller, SPANA and buyers who enquired). Review authors are hidden.
- ✅ **No hard deletes of listings** (archive only); sale reviews, sales and viewings can't be cascaded away.
- ✅ **Money:** M-Pesa reconciliation queue, job ledger, cash-paid order cancellations flagged with a refund and an operations review, flags for high delivery fees and low vehicle prices (finance can clear or correct), stale pay-on-collection orders flagged after 7 days, refunds through audited functions only, jobs paid only with a payment record.
- ✅ **Re-review after changes:** changing business or seller type, or moving a business more than 5 km, sends it back to SPANA; insurance (and any service with `required_doc_types`) needs an *approved* licence.
- ✅ **Storage:** only approved sellers upload listing media; photos (5 MB, images) and walkaround videos (50 MB, `listing-videos`) are separate; per-user file limits in every bucket.
- ✅ **Buyers** can report problems with their parts orders again; **sellers and providers** see exactly why they are hidden or offline and what to do.

### Pre-launch hardening ✅ (migration `…0013`, 2026-11-25)
- ✅ **M-Pesa for spare-parts orders** with server-side verification, retries, a status check for lost callbacks, duplicate protection, automatic expiry of unpaid orders, full refunds for cancelled paid orders, held payouts and payout records (see *Payments*).
- ✅ **Fair vehicle commission:** seller terms, two-sided sale reporting, reviewed (never automatic) "sold elsewhere" cases, disputes, flags for suspicious prices (see *Commissions*).
- ✅ **Documents that matter:** a rejected or expired required document takes a provider offline (they can't switch back on until a valid replacement is uploaded) and hides a seller's listings; a replacement under review keeps them working. Document rows must point at the uploader's own private folder.
- ✅ **Scheduled jobs** (`run_scheduled_jobs()`, hourly via pg_cron): viewing/test-drive reminders 24 h and 2 h before, document expiry warnings at 30/7/1 days and on expiry, booking reminders (confirm finished work; record payment), cancelling unpaid M-Pesa orders, releasing held payouts. Every reminder is sent once (`reminder_log`); every run is logged in `job_runs` with per-step errors, and the admin overview warns if it hasn't run for 3 hours.
- ✅ **Business logos, cover images and photos** for garages, freelancers (portfolio), parts shops and dealerships: public `business-media` bucket, images resized to 1600 px JPEG on the phone, upload progress, replace and delete, up to 12 photos.
- ✅ **Garage team:** add mechanics with role and skills, mark who's in, assign each job; the customer sees the first name of their mechanic. Staff logins and per-staff permissions are planned after launch.
- ✅ **Privacy:** parts shops see only a requester's first name; sellers can only look up their own commission rate.
- ✅ **Admin:** vehicle sales to review, open disputes, refunds to send, seller payouts, richer transaction export, new overview counters.

### Phase 1 — Core MVP ✅
- Sign-up as vehicle owner, service provider or dealer/seller, with email verification. Phone verification via SMS OTP once an SMS provider is configured.
- Profiles, password change, sign-in with an email code, saved addresses (GPS or typed), and vehicles (car, SUV, pickup, van, truck, lorry, motorcycle).
- Home screen with service categories and a prominent **Emergency assistance** button.
- Service requests: choose the service and vehicle, share GPS or type an address, describe the problem, and attach up to 6 photos or videos.
- Provider matching, live quotation comparison (sort by price, rating or arrival time), and accept or decline.
- Provider registration, verification documents (photo or PDF), working hours, availability switch, nearby job requests, quoting, job status updates with location, earnings and commissions.
- Shared booking screen with the full timeline, calling, Google Maps navigation, customer confirmation, cash payment, rating, cancellation and disputes.
- In-app notifications (realtime), support tickets and complaints.
- Admin dashboard: overview stats, provider approval with document review, seller verification, bookings and job monitoring with intervention, users and suspensions, disputes and support, service categories, commissions, platform switches, transactions and the activity log. The sidebar adapts to each admin role.

### Shown as "coming soon" in the app
- **M-Pesa and card payments:** shown as coming soon until an admin switches them on (see section 5).
- **Phone OTP:** needs an SMS provider in Supabase.

### Phase 2 — Marketplace ✅
- **SPANA Cars:** search by make/model, filters (price, year, body type, condition, gearbox, fuel), sorting, photo gallery, full specs, verified-seller badge, call or message the seller, save favourites.
- **Spare parts:** search by name/brand/part number, filter by *my vehicle* (compatibility), condition and delivery.
- **Selling:** seller registration (dealer, individual, parts seller) → SPANA approval; listing editor with up to 10 photos, compatibility list for parts, drafts, submit for review with the listing fee shown up front, mark sold, hide/restore. Editing a live listing sends it back for review.
- **Messages:** buyer ↔ seller conversations with live updates and notifications.
- **Admin:** listing review queue with photos (approve / reject with reason / hide), seller verification, marketplace numbers on the overview. Listing fees come from the commission rules (default: KES 1,000 per car, 5% of price per part).
- Migration `…0005_marketplace_workflows.sql` adds the review, fee, enquiry and view-count logic; the test suite covers it (81 checks).

### Ease of use
- Plain language throughout ("prices" not "quotations", "what happens next" on every booking).
- Step-by-step request flow (What → Where → Problem → Check and send) with one-tap problem descriptions; emergencies skip straight to vehicle and location.
- Two-step sign-up that asks what brings you to SPANA, a "How SPANA works" help page, larger touch targets, and screen-reader labels.

### Phase 3 — Advanced ✅ (built; payments need gateway keys)
- ✅ **Home screen map:** a Google Maps card shows verified providers around you (business locations, rounded to about 100 m), with a full-screen map, type filters, distance and rough ETA. Migration `…0006` adds `nearby_providers()`.
- ✅ **Live provider tracking:** when a provider taps *I'm on my way*, their phone shares its position every ~15 s while SPANA is open. The customer sees them move on the booking screen with distance and ETA. Live positions are in `provider_locations`, which only the provider, admins and a customer with an active booking can read.
- ✅ **Emergency auto-dispatch:** first emergency provider to accept is sent straight away (switch: `emergency_auto_dispatch`).
- ✅ **M-Pesa STK Push and card payments (Paystack):** Edge Functions, verified callbacks and amount checks are done. Add sandbox keys (section 5), test, then switch on.
- ✅ **Push notifications:** every in-app notification is also sent to the user's phones through Expo push (development/store builds). Tapping one opens the right booking, request or message.
- ✅ **Revenue analytics:** admin dashboard → *Revenue & reports*: commission, sales, provider payouts, listing fees, a daily chart, and breakdowns by service, payment method and provider.
- ✅ **SPANA Help chat (rule-based, no AI):** an in-app support chat built from predefined questions, answers and decision trees (`apps/mobile/src/lib/supportBot/`). Customers, garages, freelance mechanics, parts sellers and car sellers each get their own menu. It has suggested-question buttons, Back / Main menu / Restart, typed questions matched by keywords (English, Kiswahili, Sheng), emergency guidance (999 / 112), and hand-off to human support. It makes no network calls, reads no personal data and never performs actions; its buttons only open existing screens. It replaced the Claude-powered assistant on 26 Nov 2026.

- ✅ **Freelance mechanics:** garage workers can earn extra on weekends or evenings, and solo mechanics can work without a garage. They choose *Freelance mechanic*, say when they're available (working hours are filled in for them), and must upload a trade or training certificate. An admin cannot approve them without one. Their map pin is blurred to about 1 km because they usually work from home.
- ✅ **Years of experience:** every provider states it, it's required before approval, and customers see it next to each price, on the map and on the booking.
- ✅ **Provider sign-up:** sign-up has four steps for providers: what brings you to SPANA, then *Freelance mechanic* or *I run a business* (with the kind of business), years of experience and, for freelancers, when they can work. Next they add their required documents, then their details. The documents are kept on the phone until the email is confirmed. After the first sign-in the provider adds their services and work area, and the documents upload automatically. If a file is gone (for example the phone cleared its cache), the documents screen asks for it again. The provider home screen, documents screen and admin dashboard show anything still missing.
- ✅ **Which vehicles a garage works on:** garages, mobile mechanics, freelancers and inspection centres choose from the same 13 categories as SPANA Cars (Electric, Hybrid, Japanese, German, Korean, American, British, French, Italian, Swedish, Chinese, Indian, Luxury), or *All makes*. They choose at sign-up and can change it in their business profile. Requests only go to providers who work on the customer’s make, and customers see “Works on German, Luxury” next to the price. The database works out a vehicle’s categories with `car_categories()`, and the test suite checks it still matches `carCategories.ts`.
- ✅ **Required documents** (checked by the database before approval): National ID or passport for everyone; a trade or training certificate for freelancers; a business permit or trade certificate for businesses; and an IRA licence for anyone offering insurance quotations.
- ✅ **More services:** Car hire and rentals, Vehicle inspection, Insurance quotations (IRA-licensed partners only), Vehicle accessories, Window tinting and wrapping, Vehicle pickup and delivery, and Fleet maintenance for companies. Each has one-tap request descriptions. For car hire the customer chooses the type of vehicle to hire instead of one of their own vehicles; it goes only to hire companies with that vehicle type. New provider types: car hire company, inspection centre, insurance agent/broker, and accessories, tinting & wraps.
- ✅ **SPANA Cars categories:** Electric, Hybrid, Japanese, German, Korean, American, British, French, Italian, Swedish, Chinese, Indian and Luxury. They're worked out from the make and fuel type (`apps/mobile/src/lib/carCategories.ts`), so sellers don't need to choose one.
- ✅ **Redesigned pages:** Services, SPANA Cars, Bookings, Profile, Spare parts and the provider and seller home screens share the home page's look (dark banner with lime accents, coloured tiles).

**Maps setup:** Expo Go needs no key. It uses Google Maps on Android and Apple Maps on iPhone. For production builds, create a Google Maps Platform key with *Maps SDK for Android* enabled, restrict it to `ke.spana.app`, and set `GOOGLE_MAPS_API_KEY` in your EAS environment. `app.config.js` adds it to the build. Tracking runs while the provider's app is open; background tracking needs a development build with `expo-task-manager`.
