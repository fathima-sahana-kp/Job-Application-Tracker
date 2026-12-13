# Codex Evidence Pack: Job Application Tracker

Solo project for the Build with Codex one-month challenge.
Workshop date: 2026-12-04. Project started: 2026-12-13.
Repository: https://github.com/fathima-sahana-kp/Job-Application-Tracker

## Summary
| # | Stage | Date | Model | Reasoning effort | Proof |
|---|-------|------|-------|------------------|-------|
| 1 | Understand | 2026-12-13 | FILL | FILL | read-only chat, no files created |
| 2 | Plan | 2026-12-13 | 6 Luna (verify) | Medium (verify) | commit e49549d |
| 3 | Build | | | | |
| 4 | Test | | | | |
| 5 | Review | | | | |
| 6 | Document | | | | |
| 7 | Ship | | | | |
| 8 | Automate | | | | |

## Stage 1: Understand

**Prompt (read-only, no files created):**
> I want to build a Job Application Tracker as a solo project (Next.js + PostgreSQL, deploy on Vercel). Users add job applications (company, role, link, date, status, notes) and move them through Applied, Interview, Offer, Rejected. Do not write any code or create files yet. Give me: 1) the problem in 3 sentences, 2) must-have vs nice-to-have features, 3) risks and unknowns, 4) up to 5 questions you would ask me before planning.

**Codex produced:** problem statement, must-have and nice-to-have features, risks, and 5 questions.

**My decisions:** single user, no authentication in v1, no reminders but a followUpDate field, current status only, Neon PostgreSQL and Tailwind CSS. I kept v1 small because I have about three weeks.

## Stage 2: Plan

**Prompt 1:** asked Codex to create only AGENTS.md and docs/PLAN.md, with no application code.

**Codex produced:** AGENTS.md and docs/PLAN.md.

**What I reviewed and changed:** the first plan left the public write policy undecided and listed two possible database drivers. I decided the demo is writable with sample data only, chose @neondatabase/serverless with plain SQL files (no ORM), chose Vitest, and added server-side length limits and URL validation.

**Prompt 2:** asked Codex to update only AGENTS.md and docs/PLAN.md with those decisions, plus a reset-demo-data script. Codex edited only those two files.

**Proof:** commit e49549d

**Plan change (2026-12-13):** I decided not to use Neon and switched the database to Supabase (hosted PostgreSQL) with the pg driver, server-only DATABASE_URL, and RLS enabled with no public policies. Prompt: asked Codex to update only AGENTS.md and docs/PLAN.md. Commit: f983bec
## Stage 3: Build

## Stage 4: Test

## Stage 5: Review

## Stage 6: Document

## Stage 7: Ship

## Stage 8: Automate

## Model and effort choices

(Short note at the end: which model and effort I used for which kind of task, and why.)