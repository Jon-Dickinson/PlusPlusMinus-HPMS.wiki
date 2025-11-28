# PlusPlusMinus (City Builder / HPMS) — Wiki Home

This wiki collects high-level documentation, developer onboarding, and key notes for the PlusPlusMinus full-stack project.

Quick links
- Getting Started: ./Getting-Started.md
- Architecture: ./Architecture.md
- DB Migrations & safe deploy: ./DB-Migrations.md
- Frontend structure & conventions: ./Frontend-Structure.md
- Troubleshooting & CI notes: ./Troubleshooting.md

Short summary
PlusPlusMinus (HPMS) is a full-stack City Builder application built with Next.js (frontend), Node/Express + Prisma (backend), and PostgreSQL (Neon). This wiki expands on the README with targeted developer guidance and operational notes.

# Getting Started

This page helps developers quickly get working locally.

Prerequisites
- Node.js (16+ LTS recommended)
- npm (or pnpm / yarn)
- PostgreSQL client (optional for some helpers)

Basic steps (local dev)
1. Install dependencies (root) — many commands exist under frontend and backend:
   - frontend: `cd frontend && npm install`
   - backend: `cd backend && npm install`
2. Start backend:
   - `cd backend` then `npm run dev` (or `npm run build && npm start` for production)
3. Start frontend:
   - `cd frontend` then `npm run dev`

Environment
- Backend uses `.env` for `DATABASE_URL` and secrets.
- For local testing with migrations, ensure `DATABASE_URL` points to a dev DB.

Notes
- The project includes seeding utilities in `backend/prisma/seed.ts` and `backend/scripts/run-seed-large.ts` for large-scale testing.
- Default seeded accounts use password `Password123!` and the email format `username@example.com`.



# Architecture

High-level overview of the system components:

Frontend
- Next.js + TypeScript
- styled-components
- Vitest tests (unit + integration + performance)
- Folder layout: `pages/`, `components/`, `hooks/`, `lib/`, `tests/`

Backend
- Node.js + Express + TypeScript
- Prisma ORM + migrations & seeders
- PostgreSQL (Neon) in production

Database
- Prisma schema located at `backend/prisma/schema.prisma`
- Migrations at `backend/prisma/migrations`

Key flows
- Authentication: JWT (backed by `JWT_SECRET` env var)
- Role & hierarchy-based guards implemented in middleware
- Audit logs created by services and persisted to `PermissionQueryAudit` table

Where to look for files
- Backend: `backend/src/controllers`, `backend/src/services`, `backend/prisma`
- Frontend: `frontend/components`, `frontend/pages`, `frontend/hooks`

# Frontend Structure & Conventions

This project uses Next.js pages under `frontend/pages/` and a component library under `frontend/components`.

Conventions enforced in this repo
- Page-level React components live under `frontend/pages/<route>/index.tsx`.
- Local page styles must not live directly under `frontend/pages/*/styles.ts` — move them to `frontend/components/pages/<page>/styles.ts` to avoid Next treating them as standalone page modules.
- Small shared components go under `components/atoms`, composed UIs under `components/molecules` and larger page modules under `components/organisms`.

Testing
- Tests are in `frontend/tests` and `frontend/components/**/__tests__` using Vitest.
- Keep tests free of act() warnings — use `act()` or `waitFor()` from testing-library when causing React state updates.

Dev tips
- When moving files, update imports across `frontend/` (TS path mapping is not used for pages imports).
- Run `npm run build` and `npm test` locally before pushing changes.

# DB Migrations & Safe Deploy

Prisma migrations are stored in `backend/prisma/migrations` and should be applied carefully in production.

Recommended safe deploys (summary)
- Always backup production DB before migrating (pg_dump or cloud provider snapshot)
- This repo has a helper script `backend/tools/apply-migration.cjs` that attempts:
  1. Back up DB using `pg_dump` (requires PG client installed)
  2. Run `npx prisma migrate deploy`
  3. Verify via a short `prisma db execute` or query

If `pg_dump` is not available and you have permission to proceed, the helper supports `--force` to skip local backup — use with caution.

Notes
- Migration SQL files are committed under `backend/prisma/migrations/<timestamp>_name/migration.sql`
- The `PermissionQueryAudit` table was added via `20251126194500_add_permission_query_audit` (example) — check migrations for the exact filename prior to applying.

Rollback
- Prisma migration rollback requires manual steps (restore from backup) — keep backups before applying new migrations.



