# LandAsset (LAM System)

A Land Asset Management system built for Codd and Associates — a web application for managing a real estate land portfolio including properties, subdivisions (lots), buyers, sales, payments, documents, and receipts.

## Stack

- Next.js 16 + React 19 + TypeScript
- Tailwind CSS 4
- Radix UI + shadcn/ui-style components
- Supabase (PostgreSQL with Row Level Security, auth)
- React Hook Form + Zod (form validation)
- Recharts (analytics charts)
- Stripe (payment receipts)
- Vercel Analytics

## Features Built

- Auth (login, sign up)
- Dashboard with portfolio analytics (properties, lots, revenue, lot status breakdown, recent sales/payments)
- Property management (CRUD, subdivisions list, status management)
- Lot/subdivision management (dimensions, registration info, owner info, status transitions)
- Sales system with payment plans: Full, Mortgage (with interest), Hold (with deadline)
- Interest calculation (daily rate, grace period, principal/interest split)
- Payment tracking with receipt generation and email sending
- Hold management with auto-expiry and recall tracking
- Document uploads per property/lot/payment
- Advanced search and filtering across lots
- Buyer database with inline creation

## Status

**What this is:** A full business management tool for a land sales company. Tracks the entire lifecycle from listing a property → subdividing into lots → selling → collecting payments → issuing receipts, all with interest calculations and document trails.

**Where it stopped:** The system is 75-85% complete. All core CRUD operations and the full payment/sales workflow are production-ready. Three secondary pages are missing: a dedicated Documents dashboard, a Stakeholders management page, and a Settings/configuration page — these are referenced in the sidebar but commented out with no routes built yet.

**Next step to resume:** Implement the Settings page (`/dashboard/settings`) to expose the interest rate and grace period configuration that currently lives in the `system_settings` Supabase table. Then build the Documents dashboard for a cross-property file audit view.

## Setup

```bash
npm install
npm run dev
```

Requires `.env` with Supabase credentials (not committed). Database migrations are in `scripts/`.
