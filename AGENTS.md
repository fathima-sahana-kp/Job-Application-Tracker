# Project Guidance

## Overview
A solo-built, publicly writable job application demo. Anyone can add, edit, and delete records. Use sample data only; the README must warn users not to enter real personal data.

## Stack
Next.js App Router, TypeScript, Tailwind CSS, Supabase hosted PostgreSQL via `pg` (node-postgres; no ORM), deployed to Vercel. Read the pooled `DATABASE_URL` only on the server. Keep schema and seed SQL in `db/schema.sql` and `db/seed.sql`. Enable RLS on `applications` with no public policies; never use the Supabase anon key or client-side database access.

## Structure
- `app/` — pages and server actions
- `components/` — reusable UI
- `lib/` — database access and validation
- `db/` — `schema.sql`, `seed.sql`
- `docs/` — project documentation
- `tests/` — Vitest feature tests

## Commands
- `npm run dev` — local development
- `npm run test` — Vitest
- `npm run build` — production build
- `npm run reset-demo-data` — re-run `db/seed.sql` to reset demo data

**Assumption:** npm scripts will be configured when the app is scaffolded; no package setup exists yet.

## Code style
Use strict TypeScript, small focused components, clear names, and Tailwind utilities. Keep SQL explicit and database access in `lib/`.

## Testing rules
Vitest tests are required for every feature. Cover validation, CRUD, status changes, follow-up dates, and key page states. Run relevant tests and the production build before shipping.

## Validation
Validate on the server and reject invalid input: company and role are required and at most 100 characters; notes are at most 1000 characters; link is at most 500 characters and must use `http` or `https` when provided.

## Data safety
Never commit `.env` files, database URLs, credentials, or other secrets. `DATABASE_URL` belongs only in gitignored `.env.local` and Vercel environment settings; read it only on the server. Use synthetic sample data only. Never enter real personal data or confidential application notes; the README must display this warning. The demo is public and writable, so anyone can change or delete its sample records. Use the reset demo data script to restore the seed.


