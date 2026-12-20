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
