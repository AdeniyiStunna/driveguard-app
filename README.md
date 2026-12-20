# DriveGuard — Driver Fintech MVP

DriveGuard is a mobile first financial companion for Lagos ride hailing drivers (Bolt, inDrive). Platforms display gross earnings while fuel costs and hidden commissions erode take home pay. DriveGuard calculates **True Estimated Net** and **Keep Rate** so drivers know what they actually keep.

- **Company:** DriveGuard Technologies Ltd (CAC name reserved; incorporation scheduled Jan/early Feb 2027)
- **Founder:** Bakare Sodiq Adeniyi
- **LinkedIn:** https://www.linkedin.com/in/bakare-sodiq-adeniyi/
- **X (Twitter):** https://x.com/MrStunna00
- **Live Demo:** https://react-app-source-cod-tdbr.bolt.host

---

## Tech Stack

- **Frontend:** React + Vite + TypeScript + Tailwind CSS
- **Database / API:** Supabase PostgreSQL (`pilot_data` table) via Supabase REST API
- **Retired:** SheetDB / Google Sheets API bridge (no longer used for live reads)
- **Repository:** https://github.com/AdeniyiStunna/driveguard-app

---

## Current Pilot Data (`pilot_data`)

### Francis (2026)
- **Entries tracked:** 8 (5 completed expense days + 3 gross-only pending days)
- **Completed Gross:** ₦184,951
- **Platform Fees:** ₦14,441
- **Fuel:** ₦99,829 (54.0% of completed gross)
- **Food:** ₦4,500
- **True Net:** ₦66,181
- **Aggregate Keep Rate:** 35.8% (True Net ÷ Gross across 5 completed-expense days)
- **Gross-only pending expenses:** ₦102,461 (Nov 3, Nov 4, Nov 5)

### Saheed (2024 Baseline)
- **Entries:** 3
- **Shift lengths:** 1.7h, 2.2h, 0.5h
- **Keep Rate:** 76.7%

---

## Local Setup

```bash
npm install
npm run dev
```

### Environment Variables

Create `.env` in the project root:

```env
VITE_SUPABASE_URL=https://wkllkktopenzqarrxxno.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key
```

Use only the Supabase publishable/anon key in client code. Never expose a `service_role` key.

If the build reads constants directly from `App.tsx`, set:

```ts
const SUPABASE_URL = "https://wkllkktopenzqarrxxno.supabase.co";
const SUPABASE_ANON_KEY = "your_publishable_key";
```

REST endpoint:

```text
GET /rest/v1/pilot_data?select=*&order=created_at.desc
```

Headers:
- `apikey: <SUPABASE_ANON_KEY>`
- `Authorization: Bearer <SUPABASE_ANON_KEY>`

---

## Dashboard Modes

### Real Pilot (`is_mock_trip = false`)
- Displays historical/manual logs for Francis and Saheed
- Rows with `estimated_net IS NULL` are tagged **GROSS ONLY** and excluded from Net / Keep Rate averages
- Revenue Allocation includes Platform Fees, Fuel, Food, and Other Ops against Completed Gross

### Trial Mock Trips (`is_mock_trip = true`)
- Dedicated to the 30-day Android OS background tracking trial
- When empty, displays: *“No trial mock trips logged yet. Android 30-day background trial not started.”*
- Trial rows show `AUTO`, shift length, and battery drain badge (red if >5%)

---

## 30-Day Android Background Trial Target

- **Implementation:** React Native / Android Foreground Service with persistent notification and actionable **End Shift** button
- **Battery test:** 2-hour baseline (app OFF) vs 2-hour trial (app ON)
- **Pass criterion:** Extra battery drain **≤ 5%** over 2 hours
- **Offline sync:** Local queue synced to Supabase using `client_uuid` idempotency to prevent double-counting
- **Trial fields:** `client_uuid`, `start_time`, `end_time`, `log_type`, `shift_length`, `battery_start_pct`, `battery_end_pct`, `battery_drain_pct`, `distance_km`, `device_model`, `sync_status`, `is_mock_trip`

---

## Purpose of Repository

This repository contains the live React web MVP used for pilot tracking, financial reconciliation, and trial telemetry display ahead of the React Native native build.

---

## Data Notes (Canonical)

- **Completed-expense days (Francis 2026):** Nov 2, 7, 18, 19, 20 only.
- **Aggregate Keep Rate:** True Net ÷ Gross on completed days = ₦66,181 ÷ ₦184,951 = **35.8%**.
- **Completed Gross:** ₦184,951 · **Platform Fees:** ₦14,441 (7.8%) · **Fuel:** ₦99,829 (54.0%) · **Food:** ₦4,500 (2.4%) · **Other:** ₦0 · **True Net:** ₦66,181.
- **Worst recorded day:** Nov 7 — 15.4% keep (₦38,996 gross, ₦33,000 fuel, ₦5,996 net; fuel = 84.6% of gross).
- **Best recorded days:** Nov 18–20 — 43.2%.
- **Gross-only pending (excluded from averages):** Nov 3 (₦8,300) + Nov 4 (₦69,086) + Nov 5 (₦25,075) = **₦102,461**.
- **Retired figures:** 67.8% weekly keep, 2.5% hidden fees, ₦4,500 hidden fees, 25% Bolt commission, 85% loss, 45–50% fuel — not used in pitch.
- **Definitions:** Platform fee = commission/tax deducted from platform payouts where logged (Nov 18–20). Keep Rate = True Net ÷ Gross on completed-expense rows. Gross-only day = gross logged, expenses pending.
