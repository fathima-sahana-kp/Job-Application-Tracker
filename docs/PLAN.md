# Job Application Tracker Plan

## Data model
`Application`: UUID `id`; required `company` and `role` (max 100 characters each); nullable `link` (max 500, HTTP/HTTPS only), `notes` (max 1000), and `followUpDate`; required `appliedDate`; current `status` (Applied, Interview, Offer, Rejected); `createdAt`, `updatedAt`. No status history. Define schema and synthetic sample records in plain SQL: `db/schema.sql`, `db/seed.sql`.

## Pages
- `/` — application list, status counts, and status filter.
- `/applications/new` — create form.
- `/applications/[id]` — detail, edit/status update, and delete.

## Data actions
Use Next.js server actions and `pg` (node-postgres) with the pooled `DATABASE_URL`, read only on the server; no ORM. Never use the Supabase anon key or client-side database access. Enable RLS on `applications` with no public policies so the auto-generated REST API cannot read or write it. Provide create, update, delete, list, and detail operations. Validate all writes on the server; reject invalid values, including over-limit fields or non-HTTP(S) links. Public visitors can add, edit, and delete records.

## Milestones
1. **Build** — implement SQL schema/seed, Supabase PostgreSQL access, pages, CRUD, status filter, and follow-up date.
2. **Test** — use Vitest; cover every feature, validation limits/protocols, and empty/error states.
3. **Review** — check usability, server-side validation, public write behavior, and secret handling.
4. **Document** — document setup and commands; warn in the README not to enter real personal data.
5. **Ship** — configure Supabase/Vercel, set the pooled `DATABASE_URL` in `.env.local` (gitignored) and Vercel environment settings, deploy with synthetic sample data, and confirm the public demo works.
6. **Automate** — add CI for Vitest and production build; add `npm run reset-demo-data` to re-run `db/seed.sql` and restore the demo dataset.

## Definition of done for v1
- Anyone can list/filter, add, edit, and delete demo applications across the four statuses.
- Application fields and server-side validation match the data model and limits above.
- Schema and synthetic seed are plain SQL; Supabase hosted PostgreSQL access uses `pg` (node-postgres) without an ORM; `DATABASE_URL` is server-only in `.env.local` (gitignored) and Vercel environment settings.
- Vitest covers every shipped feature; tests and production build pass.
- README warns against real personal data; reset script re-runs the seed SQL.
- Vercel deployment uses Supabase hosted PostgreSQL with pooled `DATABASE_URL` read only on the server. The applications table has RLS enabled and no public policies; no Supabase anon key or client-side database access is used. Only synthetic data is present, and no secrets are committed.


